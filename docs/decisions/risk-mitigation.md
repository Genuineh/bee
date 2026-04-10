---
status: active
owner: bee-core
created: 2026-03-31
updated: 2026-04-09
version: 2.0
---

# Risk Mitigation Strategies

## Decision Context

This document records the highest-impact risks for the Bee language project and the strategies adopted to contain them. These risks were identified during initial planning and revised after the v2.0 design shift toward language-level harness and compiler-as-guide architecture.

## Risk 1: Guidance Engine Correctness and Coverage

### Problem

The Guidance Engine is Bee's core differentiator. It must produce correct, relevant fix suggestions and impact analyses. If the suggestions are wrong or misleading, AI agents will lose trust in the compiler and fall back to guessing — defeating the purpose of the guidance system.

The risk has two dimensions:
- **Correctness**: A suggested fix that introduces new errors is worse than no suggestion.
- **Coverage**: If the engine only handles a narrow set of patterns, AI agents encounter unguided errors frequently enough that the guidance system feels unreliable.

### Decision

**Narrow launch, data-driven expansion.**

- At P2 launch, the Guidance Engine covers the top 15 most frequent AI error patterns (type mismatches, missing imports, borrow conflicts, unhandled Results, contract violations, effect mismatches, missing annotations, and others identified during P1).
- Each pattern has a documented trigger condition, context assembly strategy, and ranked suggestion algorithm.
- The engine never fabricates a suggestion. If no suggestion meets the confidence threshold, the output contains only the diagnosis and context — no guidance. This is preferable to a wrong suggestion.
- During P4 validation, every error encountered by AI agents is logged. Patterns that exceed a 5% frequency threshold are added to the engine before P5.

### Escalation Criteria

The engine scope should be expanded when:
1. During validation, >20% of errors receive no guidance.
2. AI agent self-correction rate drops below 80% for any error category.
3. A new error pattern exceeds 5% frequency in logged agent sessions.

### Affected Phases

- P0: Guidance protocol specification defines the schema for suggestions.
- P2: Initial engine implementation with top 15 patterns.
- P4: Validation programs stress-test the engine. Gap analysis feeds into P5.
- P5: Engine expansion based on P4 data.

---

## Risk 2: Contract System Overhead

### Problem

Contracts that are too verbose discourage use. Contracts that are too weak provide no quality improvement. The wrong balance makes contracts either a burden (AI agents spend tokens generating boilerplate) or a facade (contracts exist but catch no bugs).

Additionally, runtime assertion insertion has a performance cost. If most contracts fall back to runtime checking, the generated code carries significant overhead.

### Decision

**Contract density tied to API visibility.**

- Public functions require contracts (preconditions, postconditions, or both). The compiler enforces this.
- Internal functions may omit contracts. Inference and type signatures are sufficient.
- The contract syntax is designed to be terse: `requires x > 0`, not `#[contract(precondition = "x > 0")]`.
- The compiler attempts static verification first. Only unprovable contracts become runtime assertions.
- A `bee build --contracts=off` flag disables runtime assertions for production builds. Static checks remain.

### Measurement

Contract effectiveness is measured by:
- % of public functions with explicit contracts (target: >80%).
- % of bugs caught by contracts during P4 validation (target: catch >40% of bugs before runtime).
- Performance overhead of runtime assertions (target: <5% on stdlib benchmarks).

### Affected Phases

- P0: Contract syntax and checking strategy defined.
- P2: Contract checking implemented in `bee-ty`.
- P4: Validation programs measure contract effectiveness and overhead.

---

## Risk 3: Type Inference Complexity Explosion

### Problem

Hindley-Milner type inference with complex trait constraints can produce exponential-length inference chains. This manifests as:
- Compile times that grow super-linearly with program size.
- Confusing error messages when inference fails deep in a constraint chain.
- Pressure to add type annotations everywhere, defeating the purpose of inference.

### Decision

**Local inference, explicit boundaries.**

- Type inference operates only within function bodies.
- All public function signatures, struct fields, and trait implementations require explicit type annotations. The compiler rejects programs that omit them.
- Inside a function body, inference is unrestricted — the compiler may infer types, lifetimes, and trait constraints freely.
- This bounds the inference problem: each function is an independent inference unit. No inference chain can cross a function boundary.

### Trade-off

AI agents must generate explicit type annotations at every public boundary. This is cheap for an AI (it knows the types) but adds visual weight for human readers. The trade-off is acceptable because explicit types at boundaries *aid* human review — the reader sees the contract without reading the implementation.

### Affected Phases

- P0: Language spec must encode the explicit-boundary rule.
- P2: `bee-ty` implements scoped inference with boundary enforcement.

---

## Risk 4: Borrow Checker Scope Creep

### Problem

Once the standard library and real programs are written in Bee, developers (AI and human) will encounter patterns that are correct but rejected by the borrow checker. The natural response is to expand the checker to handle more patterns — adding lifetime elision rules, non-lexical lifetimes, polonius-style analysis, and eventually approaching the full complexity of Rust's borrow system.

This is a trap. Each expansion adds complexity to the compiler, slows compilation, and makes error messages harder to understand — all without improving the safety guarantee (which was already sound at the simpler level).

### Decision

**Ship a simplified checker with documented escape hatches.**

- The borrow checker covers single-owner-or-borrow semantics. No arbitrary lifetime parameters on functions. Struct fields may carry explicit lifetime annotations.
- `unsafe` blocks are available for patterns the checker cannot express.
- The compiler enforces a `// SAFETY:` comment on every `unsafe` block. Code without the comment is a compile error.
- The Guidance Engine provides specific guidance for borrow errors: which borrow is active, why it conflicts, and concrete fix strategies.
- An official "Unsafe Bee Guide" document (to be written in P2) explains common patterns that require `unsafe` and the correct invariants to maintain.

### Escalation Criteria

The checker should be expanded **only** when:
1. More than 30% of stdlib functions require `unsafe`.
2. The `unsafe` blocks are clustered around a single pattern (indicating a missing language feature, not a checker limitation).
3. The expansion can be implemented without adding lifetime parameters to public APIs.

If these criteria are not met, the answer is `unsafe` + documentation.

### Affected Phases

- P0: Language spec defines the borrow model scope.
- P2: `bee-ty` implements the simplified checker. `bee-guidance` provides borrow error guidance.
- P4: Stdlib writing is the first stress test.

---

## Risk 5: Late-Stage Design Defects from Self-Hosting

### Problem

P6 (self-hosting) requires the Bee language to be expressive enough to write its own compiler. If the language design (P0) has fundamental gaps — missing features, unsound type rules, insufficient expressiveness — these gaps will surface during P6 and require changes to P0–P2 decisions, causing significant rework.

The danger is not that defects exist (they always do) but that they are discovered *late*, when the cost of change is highest.

### Decision

**Early stress testing with real programs in P4/P5.**

Before attempting self-hosting in P6, write 3–5 non-trivial programs in Bee during P4 and P5:

| Program | Tests |
|---------|-------|
| HTTP server | Async, I/O, error handling, trait dispatch, effect tracking |
| CLI tool | Argument parsing, file I/O, structured output, contracts |
| Data transformer | Generics, collections, serialisation, contract-based tests |
| Simple interpreter | Recursive data structures, pattern matching, tree walking |
| Build script | Process spawning, file system operations, dependency resolution |

Each program is chosen to exercise a different cluster of language features. Defects found here are fixed before P6 begins. The cost of change at P4 is dramatically lower than at P6.

### Tracking

- Each validation program gets a tracking entry in `docs/TODO.md`.
- Defects discovered are logged as issues and, if they require language changes, as ADRs in `docs/decisions/`.
- P6 does not start until all validation programs compile and run correctly.

### Affected Phases

- P4: Write validation programs alongside stdlib.
- P5: Continue validation with toolchain-level programs.
- P6: Begin only after validation programs pass.

---

## Summary Table

| Risk | Severity | Mitigation | Phase Impact |
|------|----------|------------|--------------|
| Guidance Engine correctness | High | Narrow launch, data-driven expansion, never fabricate | P0, P2, P4, P5 |
| Contract system overhead | High | Density tied to visibility, terse syntax, static-first | P0, P2, P4 |
| Type inference explosion | High | Local-only inference, explicit boundaries | P0, P2 |
| Borrow checker scope creep | High | Simplified model + `unsafe` escape + escalation criteria | P0, P2, P4 |
| Late design defects | High | Validation programs in P4/P5 before P6 | P4, P5, P6 |
