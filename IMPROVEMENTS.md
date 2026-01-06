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

## Feature Improvements

### 11. Complete Symbol Extraction (HIGH VALUE)

**Current Gap:** The data structures support 7 symbol types, but only `Function` is being extracted:

```rust
pub enum SymbolType {
    Function,   // ✅ Implemented
    Class,      // ❌ Not extracted
    Struct,     // ❌ Not extracted
    Variable,   // ❌ Not extracted
    Constant,   // ❌ Not extracted
    Interface,  // ❌ Not extracted
    Enum,       // ❌ Not extracted
}
```

**Impact:** LLMs are missing 70-80% of code structure understanding.

#### Priority Implementations

| Symbol Type | Language | Effort | LLM Value |
|-------------|----------|--------|-----------|
| **Classes** | Python | 2-3 hrs | HIGH - fundamental to OOP |
| **Classes** | JavaScript/TypeScript | 3-4 hrs | HIGH - ES6 classes everywhere |
| **Interfaces** | TypeScript | 3-4 hrs | CRITICAL - TS type system core |
| **Structs/Traits** | Rust | 4-5 hrs | CRITICAL - Rust's core patterns |
| **Enums** | All languages | 2-3 hrs | MEDIUM - useful for state machines |

#### Implementation Example (Python Classes)

```rust
// Add to src/parser/python.rs
const CLASS_QUERY: &str = r#"
(class_definition
  name: (identifier) @class_name
  superclasses: (argument_list)? @bases
  body: (block) @body)
"#;

// In extract_symbols():
for capture in class_captures {
    graph.add_symbol(SymbolNode {
        name: class_name.to_string(),
        symbol_type: SymbolType::Class,
        file: file_path.to_string(),
        line: node.start_position().row + 1,
        language: Language::Python,
        signature: format!("class {}", class_name),
        visibility: Visibility::Public,
    });
}
```

### 12. Complete Relationship Extraction (HIGH VALUE)

**Current Gap:** 9 relationship types defined, only 2 implemented:

```rust
pub enum RelationType {
    DirectCall,     // ✅ Implemented
    MethodCall,     // ❌ Not extracted
    DynamicCall,    // ❌ Not extracted
    Instantiation,  // ⚠️ Partial (JS only)
    Inheritance,    // ❌ Not extracted
    FieldAccess,    // ❌ Not extracted
    Assignment,     // ❌ Not extracted
    Reference,      // ❌ Not extracted
    Import,         // ❌ Not extracted
}
```

#### Priority Implementations

| Relationship | Languages | Effort | Value |
|--------------|-----------|--------|-------|
| **Inheritance** | Python (`class A(B)`), TS (`extends`), Rust (`impl Trait`) | 3-4 hrs | CRITICAL for architecture |
| **Instantiation** | Python (`obj = Class()`), Rust (`Struct {}`) | 2-3 hrs | HIGH for object tracking |
| **FieldAccess** | All (`self.x`, `this.y`, `obj.field`) | 3-4 hrs | MEDIUM for data flow |
| **Import** | All languages | 2-3 hrs | MEDIUM for dependency mapping |

### 13. New MCP Tools

#### Expose `find_by_type()` (QUICK WIN - 1 hour)

The method exists in `src/graph/mod.rs` but isn't exposed via MCP.

**Add to `find` tool parameters:**
```json
{
  "query": "auth",
  "symbol_type": "Class",  // NEW: Filter by type
  "scope": "src/"
}
```

#### New Tool: `analyze-structure` (4-5 hours)

Show class hierarchies and module organization:
```json
// Input
{ "path": "src/models/" }

// Output
{
  "hierarchy": {
    "BaseModel": {
      "children": ["User", "Product", "Order"],
      "file": "base.py"
    }
  },
  "modules": ["models", "models.user", "models.product"]
}
```

#### New Tool: `trace-data-flow` (6-8 hours)

Follow variable assignments through the codebase:
```json
// Input
{ "variable": "user_data", "file": "auth.py" }

// Output
{
  "assignments": [...],
  "usages": [...],
  "transformations": [...]
}
```

### 14. New Language Support

#### Go Support (Priority 1 - 4-5 hours)

```toml
# Add to Cargo.toml
tree-sitter-go = "0.21"
```

```rust
// Create src/parser/go.rs
// Key constructs: func, type struct, type interface, method receivers
```

**Why Go first:**
- Large DevOps/backend user base
- Tree-sitter grammar is mature
- Simpler than Java/C++

#### Java Support (Priority 2 - 6-8 hours)

```toml
tree-sitter-java = "0.21"
```

**Key constructs:** classes, interfaces, annotations, generics, inner classes

### 15. Documentation Extraction (4-5 hours)

Extract and index docstrings/comments:

```python
def authenticate(user_id: str) -> User:
    """Authenticate a user by ID.

    Args:
        user_id: The unique user identifier

    Returns:
        User object with permissions
    """
```

**Store in SymbolNode:**
```rust
pub struct SymbolNode {
    // ... existing fields
    pub documentation: Option<String>,  // NEW
    pub parameters: Vec<Parameter>,     // NEW
    pub return_type: Option<String>,    // NEW
}
```

**LLM Value:** Understanding function purpose without reading implementation.

### 16. Enhanced Impact Analysis

Current impact analysis only tracks function calls. Enhance to include:

1. **Class instantiation impacts** - changing constructor affects all `new Class()` sites
2. **Field access impacts** - renaming a field affects all `.field` accesses
3. **Interface implementation impacts** - changing interface affects all implementers
4. **Import impacts** - what breaks if you move/rename a module

**Effort:** 4-6 hours
**Value:** Much safer refactoring guidance for LLMs

---

## Feature Implementation Roadmap

### Phase 1: Foundation (Week 1-2, ~20 hours)
- [ ] Python class extraction
- [ ] TypeScript interface extraction
- [ ] Inheritance relationship extraction
- [ ] Expose `find_by_type()` in MCP

### Phase 2: Completeness (Week 3-4, ~25 hours)
- [ ] Rust struct/trait extraction
- [ ] JavaScript class extraction
- [ ] Field access relationship tracking
- [ ] Enhanced impact analysis

### Phase 3: Expansion (Month 2, ~30 hours)
- [ ] Go language support
- [ ] Documentation extraction
- [ ] `analyze-structure` MCP tool
- [ ] Import relationship tracking

### Phase 4: Polish (Month 3+)
- [ ] Java language support
- [ ] Cross-language relationships
- [ ] `trace-data-flow` MCP tool
- [ ] Web dashboard for visualization

---

## ROI Analysis

| Feature | Effort | LLM Value Multiplier |
|---------|--------|---------------------|
| Class/Struct extraction | 10-15 hrs | 2-3x better understanding |
| Inheritance relationships | 3-4 hrs | 2x better architecture insight |
| TypeScript interfaces | 3-4 hrs | Essential for TS projects |
| `find_by_type()` exposure | 1 hr | Quick win, immediate value |
| Go support | 4-5 hrs | Opens new market segment |

**Total estimated effort for 3x improvement:** ~50 hours of focused development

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
