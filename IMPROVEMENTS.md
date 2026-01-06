# CodeGraph Improvement Proposals

This document outlines recommended improvements to the CodeGraph codebase, organized by priority and category.

---

## Critical Issues

### 1. Test File Breaking Compilation

**File:** `tests/test_operations.rs`

**Problem:** This file is a cargo-script (requiring `cargo +nightly -Zscript`) placed in the `tests/` directory. Cargo treats all `.rs` files in `tests/` as integration tests, causing compilation failures:

```
error: expected one of `!` or `::`, found `[`
 --> tests/test_operations.rs:3:1
```

**Impact:** `cargo test` fails to compile, blocking all test runs.

**Solution:** Move this file to `examples/` directory where other cargo-script files live:
```bash
mv tests/test_operations.rs examples/test_operations.rs
```

---

## High Priority

### 2. Missing CI/CD Test Workflow

**Current State:** Only `.github/workflows/release.yml` exists (for building releases).

**Problem:** No automated testing on PRs or commits. Code quality regressions can go unnoticed until release time.

**Recommendation:** Add `.github/workflows/ci.yml`:
```yaml
name: CI

on:
  push:
    branches: [main, master]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
      - run: cargo fmt --check
      - run: cargo clippy -- -D warnings
      - run: cargo test

  build:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, macos-latest, windows-latest]
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
      - run: cargo build --release
```

### 3. Error Handling - Replace `.unwrap()` Calls

**Locations:** 12 instances in production code:

| File | Line | Code | Risk |
|------|------|------|------|
| `src/graph/mod.rs` | 167 | `edge_endpoints(e).unwrap()` | Medium - could panic on invalid edge |
| `src/mcp/operations.rs` | 35 | `node_weight(*node_idx).unwrap()` | Low - index validated |
| `src/mcp/server.rs` | 98, 341, 349, 365, 394, 402, 418, 446, 454, 470 | JSON serialization `.unwrap()` | Medium - could fail on unusual data |

**Recommendation:** Replace with proper error handling:
```rust
// Before
serde_json::to_string_pretty(&result).unwrap()

// After
serde_json::to_string_pretty(&result)
    .map_err(|e| anyhow::anyhow!("JSON serialization failed: {}", e))?
```

### 4. Clippy Warnings (12 warnings)

Run `cargo clippy` to see current warnings. Key fixes needed:

#### Missing Default Implementations
```rust
// Add to src/graph/mod.rs (after line 70)
impl Default for CodeGraph {
    fn default() -> Self {
        Self::new()
    }
}

// Add to src/resolver.rs (after line 22)
impl Default for FunctionResolver {
    fn default() -> Self {
        Self::new()
    }
}

// Add to src/mcp/operations.rs (after line 12)
impl Default for OperationHandler {
    fn default() -> Self {
        Self::new()
    }
}
```

#### Use `.or_default()` Instead of `.or_insert_with(Vec::new)`
```rust
// src/graph/mod.rs lines 89, 94, 99
// Before
.or_insert_with(Vec::new)

// After
.or_default()
```

#### Remove Redundant Auto-deref
```rust
// src/mcp/server.rs lines 337, 390, 442
// Before
&*graph

// After
&graph
```

#### Fix Redundant Closure
```rust
// src/mcp/server.rs line 388
// Before
.map(|s| std::path::Path::new(s))

// After
.map(std::path::Path::new)
```

#### Iterate Map Values Directly
```rust
// src/resolver.rs line 145
// Before
for (_, node_indices) in &graph.file_index {

// After
for node_indices in graph.file_index.values() {
```

#### Fix Identical If Branches
```rust
// src/parser/rust.rs lines 382-386
// The `if name.contains("::")` and `else` blocks both return `RelationType::DirectCall`
// Consider removing the redundant condition or adding different logic if intended
```

---

## Medium Priority

### 5. Dead Code - `find_by_type()` Method

**Location:** `src/graph/mod.rs`

**Status:** Mentioned in CHANGELOG v0.3.0 as a new feature but flagged by clippy as dead code.

**Options:**
1. **Use it:** Expose through MCP tools (e.g., add a `find_by_type` parameter to the `find` tool)
2. **Remove it:** If not needed, delete to reduce maintenance burden
3. **Mark as public API:** Add `#[allow(dead_code)]` with documentation for future use

**Recommendation:** Expose it in MCP tools - type-filtered searches would be valuable for LLMs.

### 6. Test Coverage Improvements

**Current State:**
- 3 integration tests (all passing when test_operations.rs is fixed)
- Python MCP tests exist but aren't run in CI
- Example scripts serve as ad-hoc tests

**Recommendations:**
1. Add unit tests for:
   - `FunctionResolver` fuzzy matching edge cases
   - `OperationHandler` error paths
   - Parser edge cases (malformed code, edge syntax)
2. Run Python tests in CI
3. Add benchmark tests for indexing performance

### 7. Unused Import Warning

**File:** `examples/test_mcp_tools.rs:3`
```rust
use codegraph::mcp::{JsonRpcRequest, JsonRpcResponse};
//                                    ^^^^^^^^^^^^^^^ unused
```

**Fix:** Remove unused import.

---

## Low Priority

### 8. Documentation Improvements

#### README Inconsistencies
- Architecture diagram shows "Function Graph" but v0.3.0 introduced "Symbol Graph"
- Some examples still reference function-only workflows

#### Missing Documentation
- No CONTRIBUTING.md with development setup instructions
- No architecture documentation for library users
- API documentation (`cargo doc`) could use more examples

### 9. Code Organization

#### Consider Module Reorganization
```
src/
├── lib.rs
├── main.rs
├── cli/
│   └── mod.rs          # CLI handling
├── graph/
│   └── mod.rs          # Core data structures
├── parser/
│   ├── mod.rs          # Parser trait + manager
│   ├── python.rs
│   ├── javascript.rs
│   ├── typescript.rs   # Could split from javascript.rs
│   └── rust.rs
├── mcp/
│   ├── mod.rs          # MCP types
│   ├── server.rs       # JSON-RPC server
│   └── operations.rs   # Business logic
└── resolver/
    └── mod.rs          # Symbol resolution
```

### 10. Performance Considerations

While the current "always rebuild" strategy is correct for simplicity, consider for very large codebases (100k+ files):

1. **Incremental indexing:** Track file hashes and only reparse changed files
2. **Parallel parsing:** Use `rayon` for parallel file processing
3. **Lazy loading:** Load graph sections on demand for huge codebases

*Note: Only implement if actual performance issues are reported - premature optimization was already correctly removed in v0.3.1.*

---

## Future Enhancements (from README roadmap)

These are already planned but worth tracking:

1. **More Languages:** Go, C++, Java, C# support
2. **Cross-language Tracking:** Calls between different languages
3. **Documentation Extraction:** Index function docstrings
4. **Live Updates:** Watch file changes and update index
5. **Metrics:** Function complexity, usage statistics
6. **Test Integration:** Map functions to their tests

---

## Quick Wins Summary

Changes that can be made immediately with minimal risk:

| Task | Effort | Impact |
|------|--------|--------|
| Move `tests/test_operations.rs` to `examples/` | 5 min | Fixes test compilation |
| Add CI workflow | 15 min | Prevents regressions |
| Fix clippy warnings | 30 min | Cleaner code |
| Remove unused import | 1 min | Cleaner build |
| Add `Default` impls | 10 min | Better API ergonomics |

---

## Commands for Verification

```bash
# Check current state
cargo clippy 2>&1 | grep -c warning   # Should be 0 after fixes
cargo test                             # Should pass after moving file
cargo fmt --check                      # Check formatting

# After fixes
cargo clippy -- -D warnings           # Treat warnings as errors
cargo test --all                       # Run all tests
cargo doc --no-deps --open            # Check documentation
```

---

*Generated: January 2026*
*CodeGraph Version: 0.3.1*
