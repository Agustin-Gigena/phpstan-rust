# PHP Parser Crate — Design Spec

**Project**: phpstan-rust — A PHPStan clone in Rust
**Sub-project**: 1/?. PHP Parser Crate
**Date**: 2026-06-01
**Status**: Draft

## Overview

Build a PHP parser crate that produces an analysis-oriented AST, wrapping the existing `php-rs-parser` (jorgsowa) Rust library. This is the foundation crate for the phpstan-rust project — everything else depends on it.

## Goals

- Parse PHP 8.1+ source code into a typed AST suitable for static analysis
- Fault-tolerant error recovery (produce partial AST on syntax errors)
- Parse PHPDoc annotations and link them to AST nodes
- Provide source spans on every node for error reporting
- Be a standalone, well-tested crate that other crates depend on

## Non-Goals (deferred)

- Type inference, scope tracking, or any analysis
- CLI tooling
- Configuration system
- PHP 7.x support (backfilled later)
- Performance optimization (arena allocation, zero-copy)

## Approach

**Wrap `php-rs-parser` as backend, define our own analysis AST.**

Rationale: Separation of concerns. The upstream parser's AST models syntax faithfully; ours models semantics for analysis. A translation layer converts between them. If the upstream parser changes or we switch parsers, our analysis code is unaffected.

## Workspace Structure

```
phpstan-rust/
├── Cargo.toml                          # workspace root
├── crates/
│   ├── php-parser/                     # THIS CRATE
│   │   ├── Cargo.toml
│   │   └── src/
│   │       ├── lib.rs                  # pub fn parse() entry point
│   │       ├── ast/
│   │       │   ├── mod.rs
│   │       │   ├── stmt.rs            # Stmt enum + statement nodes
│   │       │   ├── expr.rs            # Expr enum + expression nodes
│   │       │   ├── types.rs           # PhpType enum (named, union, generic, etc.)
│   │       │   └── phpdoc.rs          # PHPDoc data structures
│   │       ├── parser.rs              # Adapter wrapping php-rs-parser
│   │       └── error.rs               # ParseError, ParseResult
│   ├── phpstan-core/                  # future: type system + rules
│   └── phpstan-cli/                   # future: CLI
```

## Public API

```rust
/// Parse PHP source code and return an AST with any recoverable errors.
pub fn parse(source: &str, filename: &Path) -> ParseResult<File>;

pub struct ParseResult<T> {
    pub ast: T,
    pub errors: Vec<ParseError>,
}

pub struct ParseError {
    pub message: String,
    pub span: SourceSpan,
    pub kind: ErrorKind,  // SyntaxError, InternalError
}
```

## AST Design

### Core Principle

Every AST node contains all information a rule needs — no navigating to child nodes for context. A `Class` node carries its PHPDoc, attributes, methods list, property list directly.

### File

```rust
pub struct File {
    pub statements: Vec<Stmt>,
    pub errors: Vec<ParseError>,
}
```

### Statements

```rust
pub enum Stmt {
    Class(Class),
    Function(FunctionDef),
    Interface(InterfaceDef),
    Trait(TraitDef),
    Enum(EnumDef),
    Expression(Expr),
    InlineHtml(String),
    Namespace(Option<String>, Vec<Stmt>),
    Use(Vec<UseImport>),
    Const(Vec<ConstDecl>),
    Global(Vec<String>),
    Declare(Box<Stmt>),
    HackyHaltCompiler,
}
```

### Expressions

```rust
pub enum Expr {
    Variable(String),
    MethodCall { object: Box<Expr>, method: String, args: Vec<Expr> },
    StaticCall { class: Box<Expr>, method: String, args: Vec<Expr> },
    PropertyAccess { object: Box<Expr>, property: String },
    StaticPropertyAccess { class: Box<Expr>, property: String },
    FunctionCall { name: Box<Expr>, args: Vec<Expr> },
    New { class: Box<Expr>, args: Vec<Expr> },
    BinaryOp { left: Box<Expr>, op: BinaryOpKind, right: Box<Expr> },
    UnaryOp { op: UnaryOpKind, operand: Box<Expr> },
    Assign { target: Box<Expr>, value: Box<Expr> },
    AssignOp { target: Box<Expr>, op: AssignOpKind, value: Box<Expr> },
    Literal(Literal),
    Match(MatchExpr),
    Array(Vec<ArrayItem>),
    Closure(ClosureDef),
    ArrowFunction(ArrowFunctionDef),
    Ternary { cond: Box<Expr>, then: Option<Box<Expr>>, else_: Box<Expr> },
    Cast { kind: CastKind, operand: Box<Expr> },
    InstanceOf { object: Box<Expr>, class: Box<Expr> },
    NullsafeMethodCall { object: Box<Expr>, method: String, args: Vec<Expr> },
    NullsafePropertyAccess { object: Box<Expr>, property: String },
    Include { kind: IncludeKind, target: Box<Expr> },
    Yield { key: Option<Box<Expr>>, value: Option<Box<Expr>> },
    Throw(Box<Expr>),
}
```

### Types

```rust
pub enum PhpType {
    Named(String),                                    // int, string, UserClass, self
    Union(Vec<PhpType>),                             // int|string
    Intersection(Vec<PhpType>),                      // Foo&Bar
    Generic { base: Box<PhpType>, args: Vec<PhpType> }, // Collection<int, string>
    Template(String, Vec<PhpType>),                  // T of TKey
    Callable(CallableType),
    ArrayShape(Vec<(Option<String>, PhpType)>),       // array{name: string, age: int}
    Mixed,
    Never,
    Void,
    Null,
    True,
    False,
    This,                                             // @return $this
    Object(String),
    Iterable,
    Parent,
}
```

### PHPDoc

```rust
pub struct PhpDoc {
    pub description: Option<String>,
    pub params: Vec<PhpDocParam>,
    pub return_type: Option<PhpType>,
    pub var_type: Option<(Option<String>, PhpType)>,    // @var $name Type
    pub template_types: Vec<PhpDocTemplate>,
    pub extends: Option<(String, Vec<PhpType>)>,
    pub implements: Vec<(String, Vec<PhpType>)>,
    pub throws: Option<PhpType>,
    pub deprecated: Option<String>,
    pub see: Vec<String>,
}
```

### Source Spans

Every AST node implements `HasSpan`:

```rust
pub trait HasSpan {
    fn span(&self) -> SourceSpan;
}

pub struct SourceSpan {
    pub start: Position,   // line, column, offset
    pub end: Position,
}
```

## Parser Integration (3 phases)

1. **Parse**: Call `php-rs-parser::parse()` on source → get upstream AST + recoverable errors
2. **Translate**: Walk upstream AST node-by-node, emit our AST nodes
3. **Enrich**: Parse attached docblocks via `phpdoc-parser`, attach PHPDoc data to nodes

```
source.php
  │
  ▼
php-rs-parser::parse()    →  upstream AST (fault-tolerant) + errors
  │
  ▼
Adapter::translate()       →  Stmt::Class { name, methods, props, phpdoc, ... }
  │
  ▼
File { statements, errors }
```

## PHPDoc Support

Uses the `phpdoc-parser` crate from the same workspace as `php-rs-parser`.

Supported tags initially: `@param`, `@return`, `@var`, `@template`, `@extends`, `@implements`, `@throws`, `@deprecated`, `@see`, `@property`, `@method`.

Generic type syntax: `Collection<int, string>`, `array{name: string}`, `T of Foo`, `(int|string)[]`.

## Error Handling

- **ParseError**: Syntax errors from the upstream parser (recoverable). Collected in `File.errors`.
- **InternalError**: Bugs in our translation layer (unexpected node types, etc.). Panics in development, logged + skipped in release.
- **Error recovery**: The upstream parser's panic-mode recovery produces partial AST nodes. Our translation preserves partial information where possible.

## Testing Strategy

Three levels:

1. **Snapshot tests**: PHP input files → pretty-printed AST dump. Verify stable output. Use `insta` crate.
2. **Structural equivalence**: For critical features, verify our AST contains equivalent semantic info to the upstream AST.
3. **Error recovery**: PHP files with syntax errors → verify partial AST + error list.

Test sources:
- `nikic/PHP-Parser` test suite (port key test cases)
- `php-rs-parser` test suite
- Hand-written edge cases (empty file, all syntax features, error cases)

## Dependencies

- `php-rs-parser` (jorgsowa) — actual PHP parsing
- `phpdoc-parser` (jorgsowa) — PHPDoc parsing
- `insta` — snapshot testing
- `serde` — optional serialization for debugging
- `thiserror` — error types

## Initial Supported Syntax (PHP 8.1+)

| Feature | Status |
|---|---|
| Classes, abstract classes, final classes | v1 |
| Interfaces, traits | v1 |
| Enums | v1 |
| Methods, properties, constants | v1 |
| Constructor property promotion | v1 |
| Readonly properties & classes | v1 |
| Named arguments | v1 |
| Attributes (simple: `#[Attr]`, `#[Attr('value')]`, `#[Attr(arg: 1)]`) | v1 |
| Union & intersection types | v1 |
| Mixed, never, void, null, false, true | v1 |
| Match expressions | v1 |
| Arrow functions | v1 |
| Closures | v1 |
| Generators (yield) | v1 |
| Nullsafe operators (?->) | v1 |
| Enums with backed values | v1 |
| First-class callable syntax (Closure::fromCallable) | v1 |

## Future Work (next sub-projects)

1. Type system + scope analysis crate
2. Rule engine + built-in rules
3. CLI + config
4. Plugin system
5. Baseline + result cache
6. Backfill PHP 7.x syntax support
