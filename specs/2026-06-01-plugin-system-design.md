# Plugin System — Design Spec

**Project**: phpstan-rust — A PHPStan clone in Rust
**Sub-project**: 5/?. Plugin System
**Date**: 2026-06-01
**Status**: Draft

## Overview

Build the plugin system that allows third-party developers to extend phpstan-rust with custom rules, type extensions, and dynamic return type providers. This is the key enabler for framework-specific analysis (Doctrine, Symfony, Laravel, PHPUnit).

## Goals

- Allow registering custom rules from external crates
- Support dynamic return type extensions (e.g., `Collection::first()` returns `?T` not `mixed`)
- Support type extensions (e.g., `assert()` narrowing)
- Register custom config sections via `ConfigProvider` trait (parameters, rule configs)
- Plugin discovery via config file `includes`
- Sandboxed execution (plugin errors don't crash the analyzer)
- Documented public API with stability guarantees

## Non-Goals

- Dynamic loading of `.so`/`.dll` shared libraries at runtime
- Plugin registry / marketplace
- Breaking change to the core crate structure for plugin support

## Approaches

### Approach A (Recommended): Trait-based + Config Registration

Plugins are Rust crates that implement public traits. They're registered via the config file and compiled into the binary.

**Plugin trait**:

```rust
pub trait PhpStanPlugin {
    fn name(&self) -> &'static str;
    fn get_rules(&self) -> Vec<Box<dyn Rule>>;
    fn get_dynamic_return_type_extensions(&self) -> Vec<Box<dyn DynamicReturnTypeExtension>>;
    fn get_type_extensions(&self) -> Vec<Box<dyn TypeExtension>>;
}
```

**Dynamic return type extension**:

```rust
pub trait DynamicReturnTypeExtension {
    /// Which class/method this extension applies to.
    fn class_name(&self) -> &str;
    fn method_name(&self) -> &str;

    /// Return the type for this method call given the argument types.
    fn get_type(
        &self,
        method_call: &MethodCall,
        scope: &Scope,
        reflector: &dyn ClassReflector,
    ) -> Option<PhpType>;
}
```

**Type extension** (for narrowing):

```rust
pub trait TypeExtension {
    fn can_narrow(&self, expr: &Expr, type: &PhpType) -> bool;
    fn narrow_type(&self, expr: &Expr, type: &PhpType, scope: &Scope) -> PhpType;
}
```

**Config registration**:

```toml
[plugins]
# Cargo dependency + plugin constructor
my-custom-plugin = { crate = "phpstan-doctrine", construct = "PhpstanDoctrinePlugin::new" }
```

### Approach B (Rejected): WASM plugins

Plugins compiled to WebAssembly and loaded dynamically. More flexible but far more complex, slower, and harder to debug.

### ConfigProvider Integration

Plugins can also implement `ConfigProvider` to declare custom config sections:

```rust
impl ConfigProvider for PhpstanDoctrinePlugin {
    fn config_section_name(&self) -> &'static str {
        "doctrine"
    }

    fn validate(&self, config: &serde_json::Value) -> Result<(), Vec<String>> {
        // Validate objectManagerLoader is a valid path
        // Validate entity paths exist
    }

    fn apply(&self, config: &serde_json::Value, runner: &mut AnalysisRunner) {
        // Register Doctrine-specific dynamic return type extensions
        // Set up entity class mapping
    }
}
```

When the config file contains `[parameters.doctrine]`, the plugin system routes that section to the matching `ConfigProvider` for validation and application.

## Plugin Lifecycle

1. Config parsed → plugin constructors identified
2. On startup, plugins are instantiated and registered
3. Rules are merged into the global RuleRegistry
4. Return type extensions are registered in a map by (class, method)
5. Type extensions are registered in a list checked on each narrowing event
6. Plugin errors are caught: `catch_unwind` + logged, never crash the analyzer

## Error Handling for Plugins

```rust
pub struct PluginResult<T> {
    pub value: Option<T>,
    pub error: Option<PluginError>,
}

pub enum PluginError {
    Panic(String),
    Timeout,           // future: if we add time limits
    InvalidRule(String), // rule returned garbage
}
```

If a plugin panics during rule execution, the error is logged and analysis continues. The plugin's rules are disabled for the rest of the run to avoid cascading failures.

## Testing

1. **Plugin API tests**: Create a test plugin, register it, verify rules fire
2. **Isolation tests**: Plugin panic → analyzer continues
3. **Extension tests**: Dynamic return type extension → correct type in scope
4. **Documentation tests**: Examples in plugin docs are compile-checked

## Dependencies

- `phpstan-core` — types, scope, reflection
- `phpstan-rules` — Rule trait, RuleRegistry
- `serde` — plugin config deserialization

## Future Work

- WASM plugin support (dynamic loading, sandboxed)
- Plugin version compatibility checking
- Plugin development CLI tool (`phpstan plugin new`)
- Community plugin registry
