---
status: active
owner: bee-core
created: 2026-03-31
updated: 2026-04-09
version: 3.0
---

# Bee Programming Language — Product Requirements

## Summary

Bee is a statically typed, compiled programming language where the harness is built into the language. AI agents are the primary code authors; the compiler is their collaborative partner. The language compiles to WASM and native targets, with first-class TypeScript interop, an ownership-based memory model, and built-in contracts, testing, and guidance mechanisms that eliminate the need for thick tool-side harnesses.

## Problem

Current AI programming harnesses operate at the tool layer — linters, formatters, test runners, error parsers, context managers. This creates three problems:

1. **AI agents write incorrect code too often.** Languages offer multiple ways to express the same intent. AI must choose the right syntax and implement it correctly simultaneously. Constraints are soft (lint warnings) rather than hard (compiler errors).

2. **Compiler errors are written for humans.** AI agents parse strings meant for eyeballs. They lack structured paths from error to fix. The generate→compile→fail→retry cycle is slow and unreliable.

3. **AI agents lose context constantly.** They cannot hold an entire codebase in working memory. Current context solutions (RAG, memory banks) are external to the language and fragile.

A language that enforces quality constraints, provides guided diagnostics, and embeds context into module contracts would eliminate most tool-side harness complexity.

## Users

### Primary: AI Code Agents
- Generate Bee source from natural-language specs or higher-level plans.
- Consume compiler guidance (not just diagnostics) as structured data to self-correct.
- Operate within strict contracts, effects, and ownership rules to minimise hallucinated unsafe behaviour.
- Rely on the compiler for context provisioning when entering unfamiliar modules.

### Secondary: Human Reviewers
- Read AI-generated Bee code during review, audit, or debugging.
- Need code that is self-documenting: explicit types at boundaries, contracts on every public API, no hidden control flow, deterministic formatting.
- Use compiler-provided impact analysis to understand change consequences.

### Tertiary: Library Authors (AI + Human)
- Publish Bee packages consumed by other AI agents.
- Need a stable, explicit contract surface (traits, type signatures, contracts, effects, visibility).

## Requirements

### Must Have (P0)

**Core Language**
- Static type system with traits, generics, and bounded polymorphism.
- Ownership and borrow checking (Rust-inspired, simplified where possible).
- One canonical construct per semantic intent (one loop form, one branch form, one error-propagation mechanism).
- Explicit type annotations required at all public API boundaries.
- Result/Option error handling; errors are unignorable (compiler-enforced).

**Contract System**
- Preconditions on function parameters (syntax + compiler checking).
- Postconditions on return values.
- Invariants on struct fields and module state.
- Effect declarations as part of function signatures (`pure`, `io`, `allocates`, `may_panic`).
- Compiler validates contracts statically where possible, inserts runtime assertions otherwise.

**Guidance Protocol**
- Structured, machine-readable compiler output (JSON / LSP-compatible).
- Every diagnostic includes: diagnosis, context (affected code), and ranked guidance (fix suggestions with confidence).
- Impact analysis: given a proposed change, report affected functions, broken tests, and risk-ranked review points.
- Debugging guides for non-trivial errors (borrow checking, trait resolution): origin, reason, concrete fix strategies with trade-offs.
- Context provisioning: compiler proactively provides relevant callers, callees, types, and invariants when an AI agent works on a function.
- Diagnostic schema is versioned — schema changes are breaking changes.

**Testing as Language Primitive**
- Compiler generates test skeletons from contracts.
- Coverage reported as compiler output on every build.
- Performance budget declarations (`#[perf_budget]`) with automatic instrumentation and validation.
- Regression test markers linked to bug fixes; compiler verifies test existence.

**Module Context Contract**
- Structured module header: exports, dependencies, invariants, change notes.
- Module header validated by the compiler.
- Call and dependency graphs as standard compiler output.

**Compilation**
- WASM compilation target with wasm-bindgen-compatible output.
- TypeScript `.d.ts` binding generation from Bee type signatures and contracts.
- Deterministic formatter (`bee fmt`) — one canonical style, no options.

### Should Have (P1)

- Native compilation via LLVM or Cranelift.
- Async runtime with structured concurrency.
- Package manager (`bee pkg`) with lockfile and reproducible builds.
- LSP server for IDE integration.
- Macro / metaprogramming system for code generation patterns.
- Separate compilation: each module compiles independently using only interface files.

### Nice to Have (P2)

- Optional GC mode for rapid prototyping.
- JavaScript interop API for browser/Node runtimes.
- Self-hosting (compiler written in Bee).
- REPL for interactive exploration.
- Benchmark framework (`bee bench`).

## User Stories

- As an AI agent, I want to generate Bee code from a spec so that the output compiles without ambiguity.
- As an AI agent, I want structured guidance (not just errors) so that I can self-correct with ranked suggestions instead of guessing.
- As an AI agent, I want impact analysis before making changes so that I understand consequences and avoid cascading failures.
- As an AI agent, I want the compiler to provide context (callers, callees, invariants) when I work on a function so that I do not lose situational awareness.
- As a human reviewer, I want every Bee file to look identical in formatting so that I focus on logic, not style.
- As a human reviewer, I want explicit types and contracts at module boundaries so that I understand intent without reading implementations.
- As a human reviewer, I want impact analysis from the compiler so that I can review change consequences efficiently.
- As a library author, I want trait-based contracts with effects so that downstream consumers have clear, enforceable integration points.
- As a frontend developer, I want `.d.ts` output so that I can consume Bee-compiled WASM from TypeScript seamlessly.

## Success Metrics and Measurement Plan

### Metrics

| Metric | Target | Phase | Measurement Method |
|--------|--------|-------|--------------------|
| Compile-to-WASM with TS bindings | Working demo | P3 | End-to-end integration test |
| AI agent first-attempt correctness | ≥70% of generated functions compile and pass tests without revision | P4 | Benchmark suite (see below) |
| AI agent self-correction rate | ≥90% of diagnostics resolved using compiler guidance alone | P4 | Benchmark suite (see below) |
| Human readability score | Reviewers rate generated code ≥4/5 for clarity | P4 | Survey (see below) |
| Build reproducibility | 100% deterministic builds from lockfile | P5 | Automated: build twice, diff output |
| Contract coverage | >80% of public functions have explicit contracts | P4 | Compiler metric: `bee build --stats` |
| Test coverage from contracts | >60% of test cases auto-generated from contract specifications | P4 | Compiler metric: `bee test --coverage` |
| Guidance acceptance rate | >80% of High-confidence suggestions accepted by AI agents | P4 | Benchmark suite (see below) |
| Competitive advantage | Bee ≥30% better than Rust+tools on first-attempt correctness | P3 | Competitive benchmark (see below) |

### Benchmark Suite

**Bee Quality Benchmark (BQB)** — a repeatable test suite for measuring AI agent performance.

**Composition**:
- 30 programming tasks across 6 categories (5 tasks each):
  - Data structure manipulation (linked list, BST, hashmap operations).
  - String processing (parsing, formatting, validation).
  - File I/O (read, write, transform).
  - Async operations (HTTP handler, concurrent processing).
  - Generic algorithms (sort, search, transform with trait bounds).
  - Error handling (Result chains, recovery, logging).
- Each task has: a natural-language spec, a reference implementation, a test suite, and expected contracts.
- Tasks range from trivial (5-line function) to moderate (50-line module with traits and generics).

**Models tested**:
- At least 2 LLM models (e.g., Claude Sonnet, GPT-4o) using the same prompt template.
- Each model attempts each task 3 times. Report median.

**Metrics computed**:
- **First-attempt correctness (FAC)**: % of tasks where the first compilation succeeds and all tests pass.
- **Compile-fix cycles (CFC)**: average number of compile→fix cycles until all tests pass.
- **Guidance utilization (GU)**: % of compile-fix cycles where the AI agent applied a High-confidence guidance suggestion.
- **Total time to correct (TTC)**: wall-clock time from first prompt to all tests passing.

**Baseline**: The same 30 tasks are also attempted in Rust (with clippy + rust-analyzer). The Bee/Rust FAC ratio is the competitive advantage metric.

**Publishing**: The BQB is open-source. Results are published at P3 and updated at each subsequent phase.

### Human Readability Survey

**Method**: 10 human reviewers (engineers with Rust or systems programming experience) each review 10 AI-generated programs (5 in Bee, 5 in Rust). Reviewers do not know which language they are rating.

**Rating dimensions** (1–5 scale):
- Can you understand the intent without reading implementation?
- Are the API contracts clear from signatures alone?
- Is the control flow obvious?
- Would you trust deploying this code?

**Target**: Bee scores ≥4/5 average across all dimensions, and ≥0.5 points higher than Rust on "intent without implementation".

### Competitive Benchmark

Run at P3 exit. Compare Bee (with guidance) vs Rust (with clippy + rust-analyzer) on the BQB.

**Go/no-go gate**: Bee must demonstrate ≥30% improvement in FAC. If the threshold is not met, the project direction is reassessed before committing to P4.

## Timeline

| Phase | Duration | Cumulative | Key Milestone |
|-------|----------|------------|---------------|
| P0 Language Design | 2 months | 2M | Formal spec + guidance protocol + contract design |
| P1 Language Frontend | 3 months | 5M | Lexer + Parser + AST passing test suite |
| P2 Type System, Contracts & HIR | 5 months | 10M | Type inference + contracts + borrow checking + guidance engine |
| P3 Code Generation | 3 months | 13M | **WASM + TS bindings + guided compilation demo** |
| P4 Runtime & Stdlib | 3 months | 16M | Async runtime + stdlib + validation programs |
| P5 Toolchain | 3 months | 19M | LSP + package manager + test framework |
| P6 Self-Hosting | 5 months | 24M | Compiler bootstrapped in Bee |

## Open Questions

1. How far should borrow checking go before diminishing returns? (Full Rust vs. simplified subset)
2. What is the precise syntax for contract declarations? (Attribute-based vs. inline syntax)
3. Should the Guidance Engine operate during compilation only, or also as a separate query mode for impact analysis?
4. Should Bee support a REPL, or is batch compilation sufficient for AI agents?
5. What is the macro hygiene model — procedural macros, declarative macros, or both?
6. Should the GC mode be a separate compilation target or a runtime flag?
7. How should AI agents discover and consume Bee packages — registry, embedding, or workspace convention?
8. What is the minimum set of error patterns the Guidance Engine must cover at P2 launch?

## Acceptance Criteria

- [ ] Language specification document approved and versioned.
- [ ] Guidance protocol specification approved and versioned.
- [ ] Contract language specification approved and versioned.
- [ ] Compiler can parse, type-check, contract-check, and emit WASM for a non-trivial program.
- [ ] Compiler produces structured guidance for every error, including ranked fix suggestions.
- [ ] Compiler provides impact analysis for proposed changes.
- [ ] TypeScript project can import Bee-compiled WASM with generated `.d.ts`.
- [ ] AI agent can generate, compile, and self-correct a Bee program using only compiler guidance.
- [ ] Contract-based test generation covers >60% of test cases for sample programs.
- [ ] Human reviewer can read generated code and understand intent from contracts alone.
- [ ] `bee fmt` produces identical output for any valid program.
- [ ] All public APIs require explicit type annotations and contract declarations (compiler-enforced).
