# Type System + Reflection + Scope — Design Spec

**Project**: phpstan-rust — A PHPStan clone in Rust
**Sub-project**: 2/?. Type System, Reflection, and Scope Analysis
**Date**: 2026-06-01
**Status**: Draft

## Overview

Build the core analysis engine: a type system capable of representing all PHP types, a class/function reflection system that resolves PHP files into typed structures, and a scope analysis that tracks variable types through control flow. This is the heart of the static analyzer — everything downstream (rules, CLI, plugins) depends on this crate.

## Goals

- Define a complete type system (named types, unions, intersections, generics, callables, array shapes)
- Implement type operations: `isSuperTypeOf`, `unionWith`, `intersectWith`, `subtract`
- Implement type inference for all expression types from the parser AST
- Resolve PHP classes, interfaces, traits, enums, functions from files
- Handle inheritance (extends, implements, trait use)
- Track variable types through assignments, branches, loops, try/catch, function calls
- Provide scope merging for control flow join points
- Resolve template types from generic classes/functions

## Non-Goals

- Running rules (deferred to spec 3)
- Plugin system (spec 5)
- Performance optimization beyond basic caching
- Full PHP 7.x support

## Approach

Single crate `phpstan-core` that depends on `php-parser`. Three subsystems that interact closely:

```
phpstan-core/
├── src/
│   ├── lib.rs
│   ├── types/           # Type system
│   │   ├── mod.rs
│   │   ├── php_type.rs     # PhpType enum (defined in parser spec)
│   │   ├── operations.rs   # isSuperTypeOf, union, intersect, subtract
│   │   ├── inference.rs    # Type inference from expressions
│   │   ├── generic.rs      # Template resolution, generic type binding
│   │   └── callable.rs     # Callable type definition + resolution
│   ├── reflection/      # Class/function reflection
│   │   ├── mod.rs
│   │   ├── class_reflector.rs   # Resolve classes from files
│   │   ├── method_reflection.rs
│   │   ├── property_reflection.rs
│   │   ├── autoloader.rs        # Find PHP files for class names
│   │   └── builtin.rs           # PHP built-in type mappings
│   └── scope/           # Scope analysis
│       ├── mod.rs
│       ├── scope.rs         # MutatingScope definition
│       ├── merge.rs         # Scope joining (if/else, try/catch, loops)
│       ├── expression_scope.rs  # Expression type resolution with scope context
│       └── statement_scope.rs   # Scope mutations from statements
```

## Type System

### Core Type Operations

```rust
impl PhpType {
    /// Returns Yes/No/Maybe if this type is a supertype of `other`.
    /// Yes means other is always assignable to this.
    /// Maybe means it depends on runtime conditions (e.g., generic resolution).
    fn is_super_type_of(&self, other: &PhpType) -> Trinary;

    /// Union of two types (int|string for int + string)
    fn union(self, other: PhpType) -> PhpType;

    /// Intersection of two types (Foo&Bar)
    fn intersect(self, other: PhpType) -> PhpType;

    /// Remove `other` from this type (subtract null from ?int → int)
    fn subtract(self, other: PhpType) -> PhpType;
}
```

### Type Inference

```rust
/// Given an expression and the current scope, determine its type.
fn infer_type(expr: &Expr, scope: &Scope) -> PhpType;
```

Rules:
- Literals → `Literal int`, `Literal string`, etc.
- Variable → look up type from scope
- Binary op → combine operand types per operator
- Method call → resolve class's method return type (with generic args)
- Function call → resolve function's return type
- New → class type (with generic args if applicable)
- Ternary → union of then/else types
- Null coalesce → subtract null from LHS
- Match → union of all arm return types

### Template Resolution

```rust
/// Bind template types from concrete arguments to generic parameters.
fn resolve_templates(
    template_spec: &PhpDocTemplate,
    concrete_args: &[PhpType],
) -> HashMap<String, PhpType>;
```

For `@template T of Foo`, when a class `Bar extends GenericClass<SomeType>` is encountered, bind `T = SomeType` (and verify `SomeType is_super_type_of Foo`).

## Reflection

### Class Resolution

```rust
pub trait ClassReflector {
    /// Get a class by its fully-qualified name.
    fn reflect_class(&self, name: &str) -> Result<ClassReflection, ReflectError>;

    /// Get a function by name.
    fn reflect_function(&self, name: &str) -> Result<FunctionReflection, ReflectError>;

    /// Get a constant by name.
    fn reflect_constant(&self, name: &str) -> Result<ConstantReflection, ReflectError>;
}
```

```rust
pub struct ClassReflection {
    pub name: String,           // Fully qualified
    pub filename: PathBuf,
    pub kind: ClassKind,        // Class, Interface, Trait, Enum
    pub ancestors: Vec<ClassReflection>,  // Parents, interfaces, traits (resolved)
    pub template_types: Vec<PhpDocTemplate>,
    pub methods: Vec<MethodReflection>,
    pub properties: Vec<PropertyReflection>,
    pub constants: Vec<ConstantReflection>,
    pub phpdoc: Option<PhpDoc>,
}
```

### Autoloader

```rust
pub struct Autoloader {
    /// Directories to scan for PHP files
    analyze_dirs: Vec<PathBuf>,
    /// Class → file mapping cache
    class_map: RefCell<HashMap<String, PathBuf>>,
}
```

The autoloader scans configured directories for `.php` files and builds a class → file mapping by parsing namespace + class declarations (not executing PHP). Uses the parser crate to cheaply extract class names from files.

## Scope Analysis

### MutatingScope

```rust
pub struct Scope {
    /// Variable → type map
    variables: HashMap<String, PhpType>,
    /// Current `$this` type (if inside a class method)
    this_type: Option<PhpType>,
    /// Current class scope for `self`, `static`, `parent`
    class_reflection: Option<Arc<ClassReflection>>,
    /// Template type bindings from the current generic context
    template_types: HashMap<String, PhpType>,
    /// Available function/method type overrides from PHPDoc
    phpdoc_types: HashMap<String, PhpType>,
    /// Whether we're in a `void` context (return type = never matters)
    in_void_context: bool,
}
```

### Scope Mutation per Statement

| Statement | Scope Effect |
|---|---|
| `$x = expr` | Assign inferred type of `expr` to `$x` |
| `$x ??= expr` | Union existing type of `$x` with inferred type of `expr` |
| `unset($x)` | Remove `$x` from scope |
| `if (cond)` | Narrow types based on `cond` (type narrowing) |
| `if ($x instanceof Foo)` | Narrow `$x` to `Foo` in true branch |
| `foreach ($arr as $k => $v)` | Add `$k`, `$v` with element types from `$arr` |
| `try { } catch (E $e) { }` | Add `$e` with caught exception type |
| Function call | Apply `@param` type overrides, handle `@template` resolution |

### Scope Merging

After control flow branches (if/else, match, try/catch, ternary), scopes must be merged. The merge rules:

- Variables present in all branches → union of their types
- Variables missing in some branches → union with `null` (or remove if `set`-like)
- `never` branch type → the other branch wins (never absorbs in unions)

## Edge Cases

- **Cyclic inheritance**: Detect and error on `class A extends B` + `class B extends A`
- **Trait method conflicts**: Resolve via precedence rules (explicit `insteadof`)
- **Magic methods**: `__call` → the type is `mixed` unless `@method` PHPDoc is present
- **Dynamic properties**: `@property` PHPDoc annotations provide types; otherwise `mixed`
- **First-class callable**: `$fn = $this->method(...)` → type is a callable bound to the method
- **Enum cases**: Each case is a singleton of the enum type (type = enum class, not string/int)

## Testing

1. **Type operation tests**: Unit tests for isSuperTypeOf, union, intersect, subtract with all type combinations
2. **Inference tests**: Expression → expected type, with scope context
3. **Reflection tests**: Parse sample PHP class files → verify resolved ClassReflection
4. **Scope tests**: PHP snippets → expected variable types at each point
5. **Edge case tests**: Cyclic inheritance, trait conflicts, magic methods, generics

## Dependencies

- `php-parser` (our crate) — AST for inference and reflection
- `im` (or `im-rc`) — persistent data structures for efficient scope branching

## Future Work

- Full property hook support (PHP 8.4)
- Type-algebra optimization (canonicalize unions: `int|int` → `int`)
- Lazy class resolution (only parse files when the class is first needed)
- Cross-file analysis (analyze vendored code for better type info)
