# CLI + Config — Design Spec

**Project**: phpstan-rust — A PHPStan clone in Rust
**Sub-project**: 4/?. CLI and Configuration
**Date**: 2026-06-01
**Status**: Draft

## Overview

Build the base validator: the CLI binary users run and the comprehensive configuration system that controls every aspect of analysis. Everything in the config is optional with sensible defaults. The config system also exposes a plugin API so third-party crates can register their own config sections, rule parameters, and dynamic return type extensions.

## Goals

- CLI binary `phpstan` that analyzes PHP projects
- Full `phpstan.neon` compatible config format (NEON parser)
- Support all PHPStan config parameters: level, includes, paths, excludePaths, bootstrapFiles, parameters, ignoreErrors, dynamicConstantNames, additionalConstructors, doctrine, etc.
- Plugin API to register custom config sections and rule parameters
- Error output formatters: pretty (terminal), JSON, checkstyle (CI)
- Exit codes: 0 = no errors, 1 = errors found, 2 = internal error
- CLI flags: `--level`, `--configuration`, `--memory-limit`, `--xdebug`, `--generate-baseline`, `--error-format`, `--no-progress`

## Non-Goals

- Plugin runtime loading (WASM/dynamic linking) — spec 5 handles compile-time plugins
- Baseline management — spec 6
- LSP/server mode

## Approach

Binary crate `phpstan-cli` that depends on all other crates. Config is a first-class citizen parsed into a typed `Config` struct, passed through the entire analysis pipeline.

```
phpstan-rust/
└── src/main.rs                  # Entry point
└── src/
    ├── commands/
    │   ├── analyse.rs           # analyse command
    │   ├── clear-result-cache.rs
    │   └── generate-baseline.rs
    ├── config/
    │   ├── mod.rs               # Config struct, merge logic
    │   ├── parser.rs            # NEON → Config parser
    │   ├── types.rs             # All config types
    │   ├── loader.rs            # Config resolution (cwd, dist, includes)
    │   └── plugin.rs            # Plugin config registration API
    ├── output/
    │   ├── mod.rs
    │   ├── pretty.rs
    │   ├── json.rs
    │   └── checkstyle.rs
    └── analysis/
        └── runner.rs            # Orchestrates everything
```

## Argument Parsing

```
phpstan analyse [OPTIONS] [<PATHS>...]

Options:
  -c, --configuration <FILE>       Path to config file
  -l, --level <LEVEL>              Analysis level (0-9/max), overrides config
  --memory-limit <MEMORY>          Memory limit (e.g. "512M", "2G")
  --xdebug                         Allow analysis with Xdebug enabled
  --generate-baseline [<FILE>]     Generate baseline file
  --error-format <FORMAT>          pretty | json | checkstyle
  --no-progress                    Disable progress bar
  -v, --verbose                    Verbose output
  --version                        Show version
```

## Config Model

### Full Config Struct

```rust
pub struct Config {
    pub includes: Vec<String>,              // NEON files to include
    pub level: Level,                        // 0-9 or Max
    pub paths: Vec<String>,                  // Directories/files to analyze
    pub exclude_paths: Vec<String>,          // Glob patterns to exclude
    pub bootstrap_files: Vec<PathBuf>,       // Files to require before analysis
    pub parameters: Parameters,
    pub ignore_errors: Vec<IgnoreErrorEntry>,
    pub dynamic_constant_names: HashMap<String, PhpType>,
    pub scan_files: ScanFilesConfig,
    pub tmp_dir: PathBuf,
    pub editor_url: String,
    pub editor_url_title: String,
    pub tips_of_the_day: bool,
    pub report_unmatched_ignored_errors: bool,

    // Plugin configs: any crate can register its section
    pub plugin_configs: HashMap<String, serde_json::Value>,
}
```

### Level

```rust
pub enum Level {
    L0, L1, L2, L3, L4, L5, L6, L7, L8, L9, Max,
}
```

Each level enables a progressively stricter set of rules. Level 0 = basic type checks. Max = all rules including bleeding edge.

### Ignore Errors

```rust
pub struct IgnoreErrorEntry {
    pub message: Option<String>,             // regex, delimited by #
    pub identifier: Option<String>,          // error identifier
    pub identifiers: Option<Vec<String>>,    // multiple identifiers
    pub paths: Option<Vec<String>>,          // file path globs, AND with message/identifier
    pub path: Option<String>,                // single path
    pub count: Option<usize>,                // expected count
    pub report_unmatched: Option<bool>,      // warn if this entry never matches
}
```

Supports all forms: single message regex, single identifier, multiple identifiers, with path scoping.

### Parameters

```rust
pub struct Parameters {
    // Rule behavior
    pub treat_phpdoc_types_as_certain: bool,
    pub check_missing_callable_signature: bool,
    pub check_uninitialized_properties: bool,
    pub check_benevolent_union_types: bool,
    pub report_possibly_nonexistent_general_array_offset: bool,
    pub report_possibly_nonexistent_constant_array_offset: bool,
    pub report_any_type_widening_in_var_tag: bool,
    pub check_missing_override_method_attribute: bool,
    pub report_always_true_in_last_condition: bool,
    pub check_too_wide_return_types: bool,

    // Additional constructors (for lifecycle methods not in __construct)
    pub additional_constructors: Vec<String>,

    // Doctrine config
    pub doctrine: Option<DoctrineConfig>,

    // Plugin-defined parameter sections (e.g. ergebnis, dba, type_perfect)
    pub plugin_parameters: HashMap<String, serde_json::Value>,
}

pub struct DoctrineConfig {
    pub object_manager_loader: Option<PathBuf>,  // PHP file that returns EntityManager
}
```

### Config Resolution

1. CLI flag `--configuration <FILE>` → that file
2. `phpstan.neon` in current directory
3. `phpstan.neon.dist` in current directory
4. Default config (level 0, cwd)

Includes are resolved recursively:
- `includes: [vendor/phpstan/phpstan/conf/bleedingEdge.neon]`
- Included files set `level`, add to `parameters`, add to `ignore_errors`, etc.
- Deep merge: later includes override earlier ones for scalar values, append for arrays

## Ignore Errors Engine

The ignore errors system runs after all rules have produced errors:

1. For each error, check all `ignore_errors` entries
2. An entry matches if ALL present fields match:
   - `message` regex matches error message (delimited by `#...#`)
   - `identifier` matches error identifier
   - `path`/`paths` glob matches error file path
   - `count` limits how many times this entry applies
3. Matched errors are suppressed
4. Unmatched errors → reported. `report_unmatched` entries → warning

```rust
pub fn filter_ignored_errors(
    errors: Vec<RuleError>,
    ignore_entries: &[IgnoreErrorEntry],
) -> Vec<RuleError>;
```

## Plugin Config API

```rust
/// Trait that plugins implement to declare their config section.
pub trait ConfigProvider {
    fn config_section_name(&self) -> &'static str;

    /// Validate plugin config after parsing.
    fn validate(&self, config: &serde_json::Value) -> Result<(), Vec<String>>;

    /// Apply config to the analysis pipeline.
    fn apply(&self, config: &serde_json::Value, runner: &mut AnalysisRunner);
}
```

Plugins register via a global registry:

```rust
pub struct ConfigPluginRegistry {
    plugins: Vec<Box<dyn ConfigProvider>>,
}

impl ConfigPluginRegistry {
    pub fn register(&mut self, plugin: impl ConfigProvider + 'static);

    /// Parse raw NEON config sections into typed plugin configs.
    pub fn apply_all(&self, raw: &HashMap<String, serde_json::Value>, runner: &mut AnalysisRunner);
}
```

This allows any plugin (e.g. `ergebnis`, `dba`) to have its own `[parameters.ergebnis]` section with validated, typed parameters.

## Includes System

Includes are the core of composability. Files included can be from:

- PHPStan core (`vendor/phpstan/phpstan/conf/bleedingEdge.neon`)
- Extension configs (`vendor/symplify/phpstan-rules/config/naming-rules.neon`)
- Project baselines (`.phpstan/phpstan-baseline.php`)

Each included file adds to `ignore_errors`, set `level`, `parameters`, etc. The merge is additive for lists, last-wins for scalars.

## Analysis Runner

```rust
pub struct AnalysisRunner {
    config: Config,
    parser: PhpParser,
    reflector: Box<dyn ClassReflector>,
    registry: RuleRegistry,
    plugins: Vec<Box<dyn PhpStanPlugin>>,
}

impl AnalysisRunner {
    pub fn run(&self, paths: &[PathBuf]) -> AnalysisResult;

    pub fn register_plugin(&mut self, plugin: impl PhpStanPlugin + 'static);
}

pub struct AnalysisResult {
    pub errors: Vec<RuleError>,
    pub files_analyzed: usize,
    pub duration: Duration,
    pub peak_memory: u64,
}
```

## Output

| Formatter | Format |
|---|---|
| Pretty | Colored table: `file:line` + `message` + `identifier` + `tip` |
| JSON | `Vec<{file, line, column, message, identifier, tip}>` |
| Checkstyle | Checkstyle XML for CI (Jenkins, GitLab) |

## Exit Codes

| Code | Meaning |
|---|---|
| 0 | No errors (or all errors match baseline) |
| 1 | New errors found |
| 2 | Internal error (config parse failure, crash) |

## CLI Flags — Full Reference

```
phpstan analyse [OPTIONS] [<PATHS>...]

  -c, --configuration <PATH>       Config file path
  -l, --level <LEVEL>              Override level (0-9, max)
  --memory-limit <MEMORY>          Memory limit (e.g. "512M", "2G")
  --xdebug                         Allow running with Xdebug
  --generate-baseline [<PATH>]     Generate baseline
  --error-format <FMT>             Output format (pretty, json, checkstyle)
  --no-progress                    Disable progress indicator
  -v, --verbose                    Log debug info
  --version                        Print version and exit
```

## Testing

1. **Config parse tests**: Real phpstan.neon files → parsed Config matches expected struct
2. **Includes resolution**: bleedingEdge.neon include → correct parameter merge
3. **Ignore errors**: Various error patterns → correct suppression
4. **Plugin config**: Register fake plugin → config section parsed + validated
5. **Formatter tests**: RuleError → expected pretty/json/checkstyle output
6. **End-to-end**: Analyze real project → matches PHPStan results

## Dependencies

- `clap` — argument parsing
- `serde` + `serde_json` — config ser/de
- `neon` — NEON config file parser (custom or php-rust/neon)
- `regex` — ignore errors message matching
- `glob` — path pattern matching
- `phpstan-core` — types, scope, reflection
- `phpstan-rules` — rule engine + built-in rules
- `php-parser` — AST
- `phpstan-plugin` — Plugin trait (spec 5)

## Future Work

- NEON → TOML/RSON conversion tool
- `phpstan init` interactive config generator
- `phpstan config:validate` command
- Watch mode
- LSP server
