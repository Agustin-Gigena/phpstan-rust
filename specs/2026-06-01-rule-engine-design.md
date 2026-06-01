# Rule Engine + Built-in Rules — Design Spec

**Project**: phpstan-rust — A PHPStan clone in Rust
**Sub-project**: 3/?. Rule Engine and Built-in Rules
**Date**: 2026-06-01
**Status**: Draft

## Overview

Build the rule framework that runs checks against the analyzed code, and port a core set of PHPStan's built-in rules. The rule engine defines how rules are registered, configured, and executed. Built-in rules detect type errors, dead code, and common PHP bugs.

## Goals

- Define a `Rule` trait that all rules implement
- Run rules against every relevant AST node with scope context
- Collect and deduplicate errors
- Support rule configuration (error level, parameters)
- Port ~30 of PHPStan's most important rules
- Provide error output as a structured list (crate-internal format)

## Non-Goals

- Config file format (deferred to spec 4)
- Plugin system for third-party rules (spec 5)
- Baseline (spec 6)
- Error output formatting for CLI (spec 4)

## Approach

Rules live in a single crate `phpstan-rules` that depends on `phpstan-core` (types, reflection, scope).

### Rule Trait

```rust
pub trait Rule {
    /// Which node types this rule applies to (for filtering).
    fn node_type(&self) -> Vec<NodeKind>;

    /// Process a node and return any errors found.
    fn process(
        &self,
        node: &Expr,        // or &Stmt, matched by node_type
        scope: &Scope,
        reflection: &dyn ClassReflector,
    ) -> Vec<RuleError>;
}

pub struct RuleError {
    pub message: String,
    pub span: SourceSpan,
    pub file: PathBuf,
    pub level: RuleLevel,  // Error, Warning, Ignore
    pub tip: Option<String>,
}
```

### Rule Registry

```rust
pub struct RuleRegistry {
    rules: Vec<Box<dyn Rule>>,
}

impl RuleRegistry {
    pub fn register<R: Rule + 'static>(&mut self, rule: R);
    pub fn add_rule_set(set: PhpStanRuleSet);
    pub fn rules_for_node(&self, kind: NodeKind) -> Vec<&dyn Rule>;
}
```

### Execution Pipeline

```
For each file in analysis set:
  1. Parse → AST
  2. Build scope through statements
  3. For each node, find matching rules
  4. Run each rule with (node, scope, reflector)
  5. Collect errors
  6. Merge with errors from other files
```

Rule sets control which group of rules to enable:

```rust
pub enum PhpStanRuleSet {
    Basic,     // Level 0: basic type checks
    Default,   // Level 5: strict checks, generics
    Maximum,   // Level 9: bleeding edge
}
```

## Built-in Rules (v1 — Level 0/1 equivalents)

### Type Check Rules
| Rule | Description |
|---|---|
| NoUnknownPropertyReflection | Accessing undefined properties |
| NoUnknownMethodReflection | Calling undefined methods |
| NoIncorrectTypeCall | Passing wrong types to functions |
| NoUnreachableStatement | Code after return/throw |
| NoAccessStaticPropertyAsNonStatic | Static property accessed via `->` |
| NoAccessNonStaticPropertyAsStatic | Non-static property accessed via `::` |
| NoReturnTypeMismatch | Returned value doesn't match declared return type |
| NoArgumentTypeMismatch | Passed argument doesn't match parameter type |
| NoAssignToVoid | Assigning result of void function |
| NoInstanceOfNonObject | `$x instanceof Foo` when `$x` is not an object type |
| NoForeachOnNonIterable | `foreach` on non-iterable expression |
| NoCallToNonFunction | Calling a non-function/closure as a function |

### Dead Code Rules
| Rule | Description |
|---|---|
| NoUnusedVariable | Variable assigned but never read |
| NoUnusedParameter | Function parameter never used (opt-in per param) |
| NoDeadCondition | Condition always true/false |
| NoEmptyCatchBlock | Catch block is empty |

### PHPDoc Rules
| Rule | Description |
|---|---|
| NoInvalidPhpDoc | PHPDoc that doesn't match the code (e.g., `@param` count mismatch) |
| NoMissingPhpDocType | Missing `@return`/`@param` where type can't be inferred |
| NoIncompatiblePhpDocType | PHPDoc type that conflicts with native type |

### Error-Suppression Rules
| Rule | Description |
|---|---|
| NoIgnoreParsingError | Errors caused by `@phpstan-ignore` on non-existent lines |

## Error Deduplication

Same error on same line from same rule → deduplicate. Track by `(file, line, rule_name, message)`.

## Testing

1. **Rule unit tests**: Each rule tested in isolation with synthetic AST + scope
2. **Integration tests**: Full PHP files → expected error set
3. **PHPStan equivalence tests**: Same PHP file analyzed by PHPStan and phpstan-rust → same errors
4. **Deduplication tests**: Verify duplicate errors are collapsed

## Dependencies

- `phpstan-core` — types, scope, reflection
- `php-parser` — AST NodeKind enum

## Extension Rule Sets (from user's project)

These are the PHPStan extensions actually used in the target project. Each becomes a built-in rule set within the same crate, toggled by config.

### Strict Rules (`phpstan-strict-rules`)
| Rule | Description |
|---|---|
| NoBooleanInBooleanAnd | Disallow `&&` with booleans on both sides (use `||`) |
| NoVariableCloning | Disallow cloning non-object variables |
| NoSetterOnImmutableClass | Disallow setters on readonly/immutable classes |
| NoSwitchWithTooManyCases | Disallow switch with too many cases |
| NoUnnecessaryCallback | Detect closures that are just calling a named function |
| NoUnnecessaryLazyInitialization | Detect unnecessary lazy initialization |

### Deprecation Rules (`phpstan-deprecation-rules`)
| Rule | Description |
|---|---|
| NoDeprecatedClass | Usage of deprecated class |
| NoDeprecatedMethod | Usage of deprecated method |
| NoDeprecatedProperty | Usage of deprecated property |
| NoDeprecatedConstant | Usage of deprecated constant |
| NoDeprecatedTrait | Usage of deprecated trait |
| NoDeprecatedFunction | Usage of deprecated function |

### Doctrine (`phpstan-doctrine`)
Dynamic return type extensions (not rules in the traditional sense):

| Extension | Purpose |
|---|---|
| `EntityManager::find()` → `?T` where T is the entity class | Generic return type |
| `EntityManager::getRepository()` → `EntityRepository<T>` | Typed repository |
| `Repository::findOneBy()` → `?T` | Typed query result |
| `Repository::findBy()` → `T[]` | Typed collection result |
| `QueryBuilder::getQuery()->getResult()` → `T[]` | Typed query builder result |
| Collection type mapping (`OneToMany`, `ManyToMany`) | Entity association types |
| Embedded class property types | Embeddable field types |

Entity type resolution: scan Doctrine attribute/annotation mappings (`#[Entity]`, `#[Column]`, `#[OneToMany]`, etc.) to build the entity→database type map.

### Ergebnis Rules (`ergebnis/phpstan-rules`)
| Rule | Description |
|---|---|
| NoClosureInMethod | Disallow closures inside methods |
| NoExcessiveNaming | Short variable/method naming enforcement |
| NoInvalidAssert | Disallow invalid assertions |
| NoMixedType | Disallow `mixed` type in certain positions |
| NoNullableProperty | Disallow nullable properties |
| NoUnknownType | Require all types to be known/resolvable |
| NoUnusedVariable | Stricter unused variable detection |

### DBA Rules (`staabm/phpstan-dba`)
| Rule | Description |
|---|---|
| SqlQueryAnalysis | Analyze SQL query strings for syntax errors |
| QueryResultType | Infer result set column types from SQL schema |
| PreparedStatementType | Verify prepared statement parameter types match columns |
| DatabaseSchemaReflection | Parse SQL schema files to build column type maps |

### Symplify Rules (`symplify/phpstan-rules`)
| Rule | Description |
|---|---|
| NoChainedMethodCall | Disallow chained method calls beyond N levels |
| NoComplexArrayShape | Detect overly complex array shapes |
| NoDependencyBySymbolicName | Enforce dependency direction rules |
| NoExcessiveParameterList | Disallow methods with too many parameters |
| NoNestingLevel | Disallow excessive nesting (loops/ifs) |
| NoProtectedMethodInFinalClass | Protected methods in final classes → private |
| NoTooLongVariable | Disallow excessively long variable names |

## Future Work

- Level 5+ rules (generics, array shapes, callable mismatches)
- Level 7+ rules (more strict type checks)
- Level 9 rules (bleeding edge: no mixed, strict templates)
- Custom rule sets (user-defined combinations)
- Doctrine annotation mapping support (legacy `@ORM\Column` vs PHP 8 attributes)
