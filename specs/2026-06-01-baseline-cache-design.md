# Baseline + Result Cache — Design Spec

**Project**: phpstan-rust — A PHPStan clone in Rust
**Sub-project**: 6/?. Baseline and Result Cache
**Date**: 2026-06-01
**Status**: Draft

## Overview

Build two features that make phpstan-rust practical for real-world projects: the baseline system (ignore existing errors so new ones can be caught) and the result cache (avoid re-analyzing unchanged files).

## Goals

### Baseline
- Generate a baseline file from current errors
- Ignore errors matched by the baseline on subsequent runs
- Report only new errors
- Support regeneration (when baseline is outdated)
- Track errors by (file, line, rule_name, message)
- CLI: `--generate-baseline` and auto-apply baseline file

### Cache
- Cache per-file analysis results (types, resolved classes, scope info)
- Detect file changes by modification time + file hash
- Invalidate cache when config changes (rule level, plugin changes)
- Store cache on disk between runs
- Support `--clear-result-cache` command

## Non-Goals

- Distributed cache (network share)
- Cross-branch cache sharing
- Automatic baseline archiving

## Approach

### Baseline

**File format** (`phpstan-baseline.neon`-like, but in our config format):

```toml
# phpstan-baseline.rson
[ignore_errors]
"src/legacy/user.php" = [
    { line = 15, rule = "NoUnknownMethodReflection", message = "Call to undefined method" },
    { line = 42, rule = "NoReturnTypeMismatch" },
]
"src/helpers/*.php" = [
    { rule = "NoUnusedVariable" },  # wildcard: all files matching pattern
]
```

**Baseline matching**:

```rust
pub struct Baseline {
    entries: Vec<BaselineEntry>,
}

pub struct BaselineEntry {
    pub pattern: GlobPattern,     // file path glob
    pub errors: Vec<BaselineError>,
}

pub struct BaselineError {
    pub line: Option<u32>,        // None = any line
    pub rule: Option<String>,     // None = any rule
    pub message: Option<String>,  // None = any message
}
```

An error is "ignored" if all specified fields match. Missing fields match anything (wildcard).

**Generation**:

```rust
fn generate_baseline(errors: &[RuleError]) -> Baseline {
    // Group errors by file, deduplicate, emit baseline entries
}

fn filter_baseline(errors: Vec<RuleError>, baseline: &Baseline) -> Vec<RuleError> {
    // Remove errors that match baseline entries
}
```

### Result Cache

**Storage**: SQLite database via `rusqlite`.

```sql
CREATE TABLE file_cache (
    file_path TEXT PRIMARY KEY,
    mod_time INTEGER NOT NULL,
    file_hash TEXT NOT NULL,
    analysis_data BLOB NOT NULL,    -- serialized scope info per file
    created_at INTEGER NOT NULL
);

CREATE TABLE config_cache (
    config_hash TEXT PRIMARY KEY,   -- hash of config + rule set
    created_at INTEGER NOT NULL
);
```

**Cache key**: `(file_path, mod_time, file_hash, config_hash)`.

**Cache hit**: If file unchanged AND config unchanged → skip analysis, use cached `analysis_data`.

**Cache miss**: Re-analyze file, store result.

**Warmup**: Analyze all files on first run; subsequent runs only analyze changed files.

**Invariant**: The cache must never produce a _different_ result — it's always safe to skip the cache. The GC cleans entries for files that no longer exist.

**Clear**: `DELETE FROM file_cache` (or remove the SQLite file entirely).

## CLI Commands

| Command | Description |
|---|---|
| `phpstan analyse --generate-baseline` | Run analysis, write baseline file |
| `phpstan analyse` | Run analysis, compare with baseline, report new errors |
| `phpstan clear-result-cache` | Delete cached analysis results |
| `phpstan analyse --no-cache` | Bypass cache for this run |

## Testing

1. **Baseline generation**: Create errors → generate baseline → verify format
2. **Baseline matching**: Baseline + errors → only new errors remain
3. **Wildcard patterns**: Glob patterns match the right files
4. **Cache hit/miss**: Modify file → analysis re-runs for that file only
5. **Config invalidation**: Change level → full re-analysis
6. **Cache consistency**: With and without cache → identical results

## Dependencies

- `rusqlite` — SQLite for result cache
- `glob` — glob pattern matching for baseline
- `sha2` / `blake3` — file hashing for cache
- `serde` — serialization of cached analysis data

## Future Work

- Cache compression
- Partial baseline regeneration (only regenerate changed file entries)
- Cache on CI (persist between pipeline runs)
- Baseline report: "X errors ignored, Y new errors"
