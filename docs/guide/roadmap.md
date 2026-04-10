---
status: active
owner: bee-core
created: 2026-03-31
updated: 2026-04-09
version: 3.0
---

# Bee Roadmap

## Overview

Bee is built in six phases. Each phase produces working, tested artifacts before the next begins. The project is driven by a single principle: **the harness is the language** — quality constraints, guided diagnostics, contracts, and testing are language-level concerns, not tool-layer patches.

P3 is the first externally demonstrable milestone (WASM + TS bindings + guided compilation) and includes a **hard validation gate**: a competitive benchmark against Rust+tools. P4–P6 proceed only if P3 demonstrates clear value.

Each phase has adoption milestones where applicable. Building a language nobody uses is failure, regardless of technical quality.

```
  P0            P1            P2                   P3            P4          P5          P6
 Design      Frontend    Types, Contracts,     Code Gen      Runtime    Toolchain   Bootstrap
                         Guidance
┌───────┐  ┌─────────┐  ┌──────────────────┐  ┌──────────┐  ┌────────┐  ┌────────┐  ┌─────────┐
│  2M   │→ │   3M    │→ │      5M          │→ │   3M     │→ │  3M    │→ │   3M   │→ │   5M    │
│       │  │         │  │                  │  │          │  │        │  │        │  │         │
│ Spec  │  │ Lexer   │  │ HIR              │  │ WASM     │  │ Async  │  │ LSP    │  │ Self-   │
│ Guide │  │ Parser  │  │ Types            │  │ Native   │  │ GC     │  │ Pkg    │  │ hosting │
│ Cntrct│  │ AST     │  │ Contracts        │  │ TS Gen   │  │ Stdlib │  │ Fmt    │  │         │
│ Tests │  │         │  │ Effects          │  │          │  │        │  │        │  │         │
│       │  │         │  │ Borrow           │  │          │  │        │  │        │  │         │
│       │  │         │  │ Guidance Engine  │  │          │  │        │  │        │  │         │
└───────┘  └─────────┘  └──────────────────┘  └──────────┘  └────────┘  └────────┘  └─────────┘
   2M         5M              10M                 13M           16M         19M         24M
                                    ▲
                             External demo
                          (guided compilation)
```

---

## Phase Details

### P0 — Language Design (2 months)

**Goal**: Produce a formal, reviewed language specification including the guidance protocol, contract system, and test-as-syntax design before writing any compiler code.

| Deliverable | Description |
|-------------|-------------|
| Syntax grammar | BNF / PEG covering all constructs — one canonical form per intent |
| Type system design | Traits, generics, inference scope, associated types |
| Ownership model | Borrow rules, lifetime scope, `unsafe` escape hatch policy |
| Contract system design | Preconditions, postconditions, invariants, effect declarations — syntax, semantics, and checking strategy |
| Guidance protocol specification | Schema for guided diagnostics, impact analysis, context provisioning, and debugging guides |
| Test-as-syntax design | Contract-based test generation, coverage reporting, performance budgets, regression markers |
| Module context contract | Structured module headers, call/dependency graph output specification |
| Error handling design | Result/Option, panic semantics, recovery strategy |
| AI conventions | Explicit style rules, diagnostic density requirements |
| Language spec | Versioned document in `docs/specs/` |

**Exit criteria**: Spec reviewed and approved. Guidance protocol schema finalised. Contract syntax settled. Effect system rules formalised. Borrow model rules formalised. All open questions in the PRD resolved or explicitly deferred with a decision deadline. Canonical corpus of 5000+ lines of idiomatic Bee code written.

---

### P1 — Language Frontend (3 months)

**Goal**: Parse any valid Bee program into a well-formed AST with full span tracking.

| Crate | Deliverable |
|-------|-------------|
| `bee-lexer` | Tokeniser with span tracking, error recovery for invalid characters |
| `bee-parser` | Recursive-descent or Pratt parser, recovery-based error reporting, snapshot-tested AST output |

**Key decisions**:
- Parser combinator vs hand-written recursive descent (recommendation: hand-written for better error messages and guidance hook points).
- AST node design: arena-allocated vs boxed (recommendation: arena for cache locality).

**Exit criteria**: Parser passes a comprehensive test suite covering all grammar productions. `insta` snapshots for every AST node type. Parser produces structured diagnostics (not strings) that are compatible with the guidance protocol schema.

---

### P2 — Type System, Contracts, Effects & Guidance Engine (5 months)

**Goal**: Type-check, contract-check, effect-check, and borrow-check real Bee programs. Ship the Guidance Engine as a first-class compiler component.

| Crate | Deliverable |
|-------|-------------|
| `bee-hir` | Name resolution, macro expansion, import resolution, sugar removal |
| `bee-ty` | Hindley-Milner inference (local scope), trait resolution, borrow checking, contract validation, effect checking |
| `bee-guidance` | Guidance Engine: diagnostic enrichment, impact analysis, context provisioning, debugging guides, test generation from contracts |
| `bee-mir` | Control-flow graph, coverage instrumentation, basic optimisation passes |

**Key decisions**:
- Inference scope: local (function body) only. Public boundaries require explicit types and contracts.
- Borrow checker model: simplified Rust (no arbitrary lifetimes, single-owner-or-borrow convention).
- Contract checking: static where provable, runtime assertions otherwise. No unenforced contracts.
- Guidance Engine initial scope: top 15 most frequent AI error patterns. Expand based on usage data.
- Effect system granularity: start with `pure`, `io`, `allocates`, `may_panic`. Extensible in later phases.

**Risks**:
- Guidance Engine complexity — see [risk-mitigation.md](../decisions/risk-mitigation.md).
- Contract system overhead — same document.
- Type inference complexity — same document.
- Borrow checker scope creep — same document.

**Exit criteria**: Can type-check, contract-check, and borrow-check a non-trivial program (e.g., a linked list, a trait-based plugin system). All diagnostics are guided — every error includes context and ranked fix suggestions. Impact analysis works for struct field and function signature changes. Coverage report identifies uncovered branches.

---

### P3 — Code Generation (3 months)

**Goal**: Compile Bee to WASM. Generate TypeScript bindings. First external demo with guided compilation.

| Crate | Deliverable |
|-------|-------------|
| `bee-codegen-wasm` | MIR → `.wasm` via wasm-bindgen-compatible emission |
| `bee-codegen-llvm` | MIR → native via LLVM or Cranelift (secondary priority) |
| `bee-ts-gen` | Typed HIR → `.d.ts` file matching WASM export surface, with contract info as JSDoc |

**Milestone**: A TypeScript project imports a Bee-compiled WASM module with generated type definitions. An AI agent generates Bee code, receives guided compilation feedback, and self-corrects to a working module — all without human intervention.

**Competitive benchmark (go/no-go gate)**:
- Run the Bee Quality Benchmark (BQB) against Bee (with guidance) and Rust (with clippy + rust-analyzer).
- Bee must demonstrate ≥30% improvement in first-attempt correctness (FAC).
- If the threshold is not met, reassess project direction before committing to P4.
- Results are published openly.

**Adoption milestone**: At least one AI coding tool vendor has evaluated the Bee demo.

**Exit criteria**: End-to-end test: Bee source → guided compilation → WASM → imported in TS → correct runtime output. TS types match Bee public API. Contract annotations appear in JSDoc. Coverage report is generated. Impact analysis query works for the demo program. Competitive benchmark passed.

---

### P4 — Runtime & Standard Library (3 months)

**Goal**: Provide the runtime support and core library for real applications. Stress-test the language and guidance system with non-trivial programs.

| Crate | Deliverable |
|-------|-------------|
| `bee-runtime` | Async executor, optional GC, exception handling bridge, JS interop API |
| `bee-std` | Core types (String, Vec, HashMap), I/O, networking, written in Bee |

**Key decisions**:
- GC mode: opt-in per-module or per-target.
- Async model: structured concurrency (no unstructured spawn-and-forget).
- Stdlib scope: minimal core, extended via packages.

**Validation**: Write 3–5 non-trivial programs in Bee to stress-test language design and guidance quality:

| Program | Tests |
|---------|-------|
| HTTP server | Async, I/O, error handling, trait dispatch, effect tracking |
| CLI tool | Argument parsing, file I/O, structured output, contracts |
| Data transformer | Generics, collections, serialisation, contract-based tests |
| Simple interpreter | Recursive data structures, pattern matching, tree walking |
| Build script | Process spawning, file system operations, dependency resolution |

Each validation program exercises a different cluster of language features. Defects found here are fixed before P5. Guidance Engine gaps identified here are prioritised for P5.

**Exit criteria**: Stdlib covers core types and async I/O. All validation programs compile and run correctly. Guidance Engine covers >80% of errors encountered during validation program development. Contract coverage >80% of stdlib public functions. Bee Quality Benchmark results updated with P4 data.

**Adoption milestone**: At least one external team (outside the Bee project) has written a program in Bee and provided feedback.

---

### P5 — Toolchain & Ecosystem (3 months)

**Goal**: Full AI agent workflow from project creation to publishing. The compiler as collaborative partner throughout.

| Crate | Deliverable |
|-------|-------------|
| `bee-lsp` | LSP server: diagnostics, hover, go-to-definition, completions, impact analysis, context provisioning |
| `bee-cli` | `bee build`, `bee test`, `bee fmt`, `bee pkg` commands |

**Additional deliverables**:
- Package manager with lockfile and reproducible builds.
- Test framework (`bee test`) with structured output and coverage enforcement.
- WASM bundler integration (compatible with existing JS toolchains).
- Guidance Engine expansion: add patterns discovered during P4 validation.

**Exit criteria**: AI agent can: create a project, add dependencies, write code with contracts, receive guided compilation feedback, run auto-generated and hand-written tests, review impact analysis, and publish a package — entirely through CLI commands and structured output. The tool-layer harness required is minimal.

**Adoption milestone**: Bee is a supported language in at least one AI coding tool (beta).

---

### P6 — Self-Hosting / Bootstrap (5 months)

**Goal**: Rewrite the Bee compiler in Bee. Full bootstrap cycle.

**Approach**:
1. Port `bee-lexer` and `bee-parser` to Bee first (smallest, most self-contained).
2. Build up through `bee-hir`, `bee-ty`, and `bee-guidance`.
3. Final milestone: Bee-in-Bee compiler produces identical output to Rust-in-Rust compiler.

**Risk mitigation**: P4 validation programs will have already exposed most design defects. Guidance Engine quality will be validated against real AI agent usage. Remaining issues found during bootstrap are documented as ADRs in `docs/decisions/`.

**Exit criteria**: `bee build` can compile the Bee compiler from Bee source. Output is bit-for-bit identical to the Rust bootstrap compiler. The Bee-in-Bee compiler produces the same guided diagnostics as the Rust compiler.

---

## Timeline Summary

| Phase | Duration | Cumulative | Crates | Key Milestone | Go/No-Go Gate |
|-------|----------|------------|--------|---------------|---------------|
| P0 | 2–3M | 2–3M | — | Language spec + guidance protocol + contracts + corpus | — |
| P1 | 3–4M | 5–7M | `bee-lexer`, `bee-parser` | Full parser test suite | — |
| P2 | 5–8M | 10–15M | `bee-hir`, `bee-ty`, `bee-guidance`, `bee-mir` | Type + contracts + borrow + guidance | Reassess Guidance Engine feasibility |
| P3 | 3–4M | 13–19M | `bee-codegen-wasm`, `bee-codegen-llvm`, `bee-ts-gen` | **WASM + TS + guided compilation + competitive benchmark** | **≥30% FAC improvement over Rust** |
| P4 | 3–5M | 16–24M | `bee-runtime`, `bee-std` | Runtime + stdlib + validation + BQB | External user feedback |
| P5 | 3–4M | 19–28M | `bee-lsp`, `bee-cli` | Full toolchain + AI tool integration | AI tool beta |
| P6 | 5–8M | 24–36M | (ports) | Self-hosting | — |

Total: 24–36 months (2–3 person team). Durations are realistic ranges, not commitments. P3 is the critical validation gate — the project direction is reassessed if the competitive benchmark does not demonstrate clear value.

## Related Documents

- [docs/prds/bee-language.md](../prds/bee-language.md) — Product requirements
- [docs/whitepapers/bee-vision.md](../whitepapers/bee-vision.md) — Vision and philosophy
- [docs/whitepapers/competitive-analysis.md](../whitepapers/competitive-analysis.md) — Competitive analysis and adoption strategy
- [docs/specs/compiler-architecture.md](../specs/compiler-architecture.md) — Technical architecture
- [docs/specs/language-syntax-draft.md](../specs/language-syntax-draft.md) — Syntax draft with pseudo-BNF
- [docs/specs/guidance-engine.md](../specs/guidance-engine.md) — Guidance Engine design and confidence model
- [docs/specs/effect-system.md](../specs/effect-system.md) — Effect system rules
- [docs/specs/contract-system.md](../specs/contract-system.md) — Contract system and expression boundary
- [docs/specs/borrow-model.md](../specs/borrow-model.md) — Borrow checker formal model
- [docs/specs/workspace-structure.md](../specs/workspace-structure.md) — Cargo workspace layout
- [docs/decisions/risk-mitigation.md](../decisions/risk-mitigation.md) — Risk analysis
