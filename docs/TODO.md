# TODO

## Current Priorities

### P0 — Language Design
- **Status**: In Progress
- **Started**: 2026-03-31
- **Priority**: High
- **Description**: Define Bee's complete language specification, including the guidance protocol, contract system, and test-as-syntax design. Every decision is evaluated against the core principle: the harness is the language.
- **Deliverables**:
  - [ ] Core syntax grammar (BNF / PEG) — one canonical form per semantic intent
  - [ ] Type system design (traits, generics, inference scope)
  - [ ] Ownership and borrow model specification
  - [ ] Contract system design (preconditions, postconditions, invariants, effects)
  - [ ] Guidance protocol specification (schema for guided diagnostics, impact analysis, context provisioning, debugging guides)
  - [ ] Test-as-syntax design (contract-based test generation, coverage reporting, performance budgets, regression markers)
  - [ ] Module context contract (structured module headers, call/dependency graph output)
  - [ ] Error handling design (Result/Option, panics, recovery)
  - [ ] AI-authoring conventions (explicit style, diagnostic density)
  - [ ] Language spec document in `docs/specs/`
- **Related**: [docs/prds/bee-language.md](prds/bee-language.md), [docs/whitepapers/bee-vision.md](whitepapers/bee-vision.md)

---

## Backlog

### P1 — Language Frontend (Lexer + Parser + AST)
- **Status**: Pending
- **Priority**: High
- **Description**: Implement lexer, parser, and AST in `bee-lexer` and `bee-parser` crates. Full span tracking, structured diagnostics compatible with guidance protocol schema.
- **Depends on**: P0

### P2 — Type System, Contracts, Effects & Guidance Engine
- **Status**: Pending
- **Priority**: High
- **Description**: Implement HIR lowering, type inference, contract checking, effect checking, borrow checking, and the Guidance Engine in `bee-hir`, `bee-ty`, `bee-guidance`, and `bee-mir` crates.
- **Depends on**: P1

### P3 — Code Generation (WASM + Native + TS Bindings)
- **Status**: Pending
- **Priority**: High
- **Description**: WASM backend via wasm-bindgen, native backend via LLVM/Cranelift, TS type-definition generator with contract annotations. Milestone: compile real code to WASM with guided compilation feedback.
- **Depends on**: P2

### P4 — Runtime, Standard Library & Validation
- **Status**: Pending
- **Priority**: Medium
- **Description**: Async runtime, optional GC, exception handling, JS interop API. Standard library written in Bee. 3–5 validation programs to stress-test language and guidance quality.
- **Depends on**: P3

### P5 — Toolchain & Ecosystem
- **Status**: Pending
- **Priority**: Medium
- **Description**: Package manager, LSP server (with impact analysis and context provisioning), formatter, test framework, WASM bundler integration. Guidance Engine expansion based on P4 data.
- **Depends on**: P4

### P6 — Self-Hosting (Bootstrap)
- **Status**: Pending
- **Priority**: Low
- **Description**: Rewrite the Bee compiler in Bee. Full bootstrap cycle.
- **Depends on**: P5

---

## Infrastructure

### Cargo Workspace Setup
- **Status**: Pending
- **Priority**: High
- **Description**: Initialize the Cargo workspace with placeholder crates for each phase, including `bee-guidance`. See [docs/specs/workspace-structure.md](specs/workspace-structure.md).

### CI / Test Harness
- **Status**: Pending
- **Priority**: Medium
- **Description**: GitHub Actions for `cargo fmt --all`, `cargo build`, `cargo test`. Compile-test and WASM integration test suites. Guidance protocol conformance tests.

---

## Completed

*(none yet)*
