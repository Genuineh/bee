---
status: active
owner: bee-core
created: 2026-03-31
updated: 2026-04-09
version: 3.0
---

# Bee: A Language Built for AI Harness

## Thesis

The bottleneck in AI-assisted programming is not the AI's ability to generate code. It is the harness — the infrastructure that ensures generated code is correct, testable, and maintainable.

Current harnesses operate at the tool layer: linters, formatters, test runners, review checklists, RAG systems, memory banks. They patch over a fundamental mismatch: languages are designed for human hands, but AI agents have different needs. They lose context. They make choices that a human would flag immediately. They struggle with compiler errors written for human eyes.

Bee takes a different approach: **build the harness into the language itself.**

When the language enforces quality constraints, provides structural context, and actively guides the AI agent through errors and changes, the tool layer becomes thinner, more reliable, and more effective. The compiler becomes a collaborative partner — not a passive gatekeeper that rejects bad code, but an active guide that helps the AI write correct code in the first place, and recover quickly when it does not.

## Design Philosophy

### 1. Quality Through Constraint — Help AI Write Correct Code First

The primary design goal is to maximise the probability that AI-generated code is correct on the first attempt. This is achieved not by making the language more powerful, but by making it more constrained in the right places.

**One canonical way to express each intent.** Most languages offer multiple ways to do the same thing: `for` vs `while` vs `loop`, `if` vs `match`, methods vs free functions. Each carries subtle semantic differences. Bee offers exactly one construct for each semantic intent. The AI spends its capacity on logic correctness, not syntax selection correctness.

**Contracts as language syntax.** Types express shape, not intent. A function `check_age(age: u32) -> bool` does not express that `age` must be 0–150. Bee embeds preconditions, postconditions, invariants, and effect declarations into the language. The compiler checks what it can statically, inserts runtime assertions for the rest, and uses contracts to auto-generate test cases.

**Errors are unignorable.** `Result` and `Option` must be explicitly handled. But the compiler does not just reject — it explains what was not handled and suggests ranked fixes.

**Explicit boundaries, local freedom.** Public API boundaries carry explicit types, contracts, and effects. Inside a function body, the compiler infers freely. This gives the AI maximum expressiveness locally while keeping public contracts unambiguous for human reviewers.

### 2. Compiler as Collaborative Guide

Traditional compilers are adversarial: submit code, receive rejection. Bee's compiler is collaborative — it actively helps the AI agent at every stage.

**Guidance, not just diagnostics.** Every compiler response includes three layers: what is wrong (diagnosis), why it matters (context), and what to do next (guidance). Suggestions are ranked by confidence and include concrete code examples.

**Impact analysis before changes.** When an AI agent proposes modifying a struct field or function signature, the compiler can report what will break before the change is committed: affected functions, broken tests, suggested review points ranked by risk.

**Debugging guides for non-trivial errors.** For borrow checking failures, trait resolution conflicts, or lifetime issues, the compiler provides step-by-step paths: where the error originates, why the state is problematic, concrete fix strategies with trade-off analysis, and links to relevant documentation.

**Context provisioning.** When the compiler detects that an AI agent is working on a function, it proactively provides relevant context: callers, callees, related types, in-scope invariants, and recent changes to dependent code.

### 3. Testing as a Language Primitive

Tests are not a library concern in Bee. They are part of the language:

- **Contract-based test generation.** The compiler generates test skeletons from preconditions and postconditions. The AI fills in domain-specific edge cases.
- **Coverage as compiler output.** Every `bee build` reports uncovered branches and paths. No external tool required.
- **Performance budgets.** Functions declare `#[perf_budget(max_ms=50)]`. The compiler inserts instrumentation; the test framework validates automatically.
- **Regression markers.** Bug fixes carry a regression test identifier. The compiler verifies the test exists and covers the failing path.

The AI workflow becomes: write function → write contracts → compiler generates test skeleton → fill edge cases → `bee test` reports gaps.

### 4. Context as Language

Context loss is the single largest source of errors in AI-generated code. Current solutions operate at the tool layer. Bee addresses it at the language layer.

**Module headers as complete context.** Every module begins with a structured declaration block that the compiler validates: exports, dependencies, key invariants, and recent change notes. An AI agent reading only module headers has enough context to make correct integration decisions without reading implementation.

**Call and dependency graphs as compiler output.** `bee build` produces structured call graphs and dependency graphs. Not optional tools — part of the compilation contract. AI agents consume these to understand architecture without scanning source.

**Effect tracking.** Function signatures declare effects: `pure`, `io`, `allocates`, `may_panic`. An AI agent can reason about safety of calls without reading implementations.

### 5. One Canonical Form

Style debates are a tax on human attention. Bee has exactly one formatting — `bee fmt` is not configurable. Every Bee file looks identical regardless of which AI agent generated it. The formatter is part of the language specification.

### 6. Safety Without Ceremony

Bee inherits Rust's ownership and borrowing model. Memory safety is non-negotiable. But Bee simplifies where Rust's model taxes cognition without proportional safety gain:

- Local inference, explicit boundaries.
- `unsafe` blocks require a `// SAFETY:` comment enforced by the compiler.
- Simplified lifetime model — most functions operate under single-owner-or-borrow convention without annotation.

### 7. WASM-First, Multi-Target

Bee compiles to WebAssembly as its primary target. WASM runs everywhere and provides a sandboxed, portable execution model aligned with AI-generated code deployment: deploy a module, trust the sandbox, iterate fast.

Native compilation (LLVM / Cranelift) is secondary. A TypeScript binding generator ensures Bee modules integrate into the TypeScript ecosystem.

## The AI-Native Workflow

```
Spec (natural language)
  │
  ▼
AI Agent → generates Bee source with contracts
  │
  ▼
bee build
  │
  ├─ compiler provides guidance for errors:
  │    diagnosis → context → ranked fix suggestions
  │         │
  │         ▼
  │    AI agent applies top suggestion → recompile
  │
  └─ success → .wasm + .d.ts + coverage report + call graph
                  │
                  ▼
              TypeScript project imports module
                  │
                  ▼
              Deploy to browser / edge / server
```

The key loop — generate, compile, receive guided feedback, self-correct — is Bee's primary design target. Every language decision is evaluated against: *Does this help the AI produce correct code faster, with fewer tooling layers?*

## Why Not Extend an Existing Language?

**Rust** is the closest ancestor, but its compiler is a gatekeeper. Retrofitting a guidance engine, contract system, and test primitives into rustc would require changes to every layer. The tooling layer (clippy, rust-analyzer) provides some of this, but as separate, uncoordinated systems that the AI agent must learn to orchestrate.

**Go** chose simplicity by removing features. Bee needs contracts, effects, and structured guidance — features Go deliberately excludes.

**TypeScript** lacks sound static types. Contracts and effects cannot be enforced in a gradually typed system.

## Architecture Overview

The compiler pipeline includes a **Guidance Engine** as a first-class stage:

```
Language Frontend (syntax, type system, contracts, effects, error handling)
        │
        ▼
Compiler Core (lexing, parsing, type inference, borrow checking, optimisation)
        │
        ▼
Guidance Engine (impact analysis, fix suggestions, debugging paths, context provisioning)
        │
        ▼
Code Generation (WASM backend, native backend, TS binding generator)
        │
        ▼
Runtime & Standard Library (async runtime, optional GC, JS interop)
        │
        ▼
Toolchain & Ecosystem (package manager, LSP, formatter, test framework)
```

See [docs/specs/compiler-architecture.md](../specs/compiler-architecture.md) for the full specification.

## Risk Awareness

Nine risks can stall the project:

1. **Guidance Engine complexity** — Generating correct, ranked fix suggestions requires deep semantic understanding. Mitigation: start with a narrow set of high-frequency error patterns, expand incrementally based on real AI agent usage data.
2. **Contract system overhead** — Contracts that are too verbose discourage use; contracts that are too weak provide no value. Mitigation: design contracts around the 10 most common bug categories in AI-generated code, validate with real programs in P4.
3. **Type inference complexity explosion** — Hindley-Milner with complex trait constraints can produce exponential inference chains. Mitigation: local inference only, explicit annotations at boundaries.
4. **Borrow checker scope creep** — Pressure to support every safe Rust pattern. Mitigation: document `unsafe` escape hatches early, resist expanding the checker beyond the core model.
5. **Late-stage design defects** — Self-hosting (P6) discovers fundamental issues in P0–P2 decisions. Mitigation: write non-trivial Bee programs in P4/P5 to stress-test the design before bootstrap.
6. **Competitive timeline** — Tool-layer solutions for AI coding are improving rapidly. Mitigation: hard validation gate at P3 with competitive benchmark against Rust+tools.
7. **LLM training data cold start** — No existing LLM has Bee training data. Mitigation: bundled canonical corpus, LSP context injection, AI tool vendor partnerships.
8. **Resource and timeline risk** — 24–36 month scope for 2–3 people. Mitigation: phase-gated commitment with go/no-go gates at P2 and P3.
9. **Adoption risk** — Technically excellent language with no users. Mitigation: adoption milestones as phase exit criteria.

See [docs/decisions/risk-mitigation.md](../decisions/risk-mitigation.md) for detailed strategies. See [docs/whitepapers/competitive-analysis.md](competitive-analysis.md) for competitive landscape and adoption strategy.

## What Success Looks Like

**At month 12 (end of P3):** An AI agent generates a Bee module, compiles it to WASM, and a TypeScript project imports it. The compiler provides structured guidance for every error during generation.

**At month 17 (end of P5):** The toolchain is complete. AI agents operate a full workflow: create project, write code with contracts, receive compiler-guided fixes, run auto-generated tests, publish — with the compiler as an active collaborator at every step.

**Long-term:** Bee becomes the standard compilation target for AI code generation — not because it is the most feature-rich language, but because it is the language where AI agents produce the highest-quality code with the least tooling overhead. The harness is the language.
