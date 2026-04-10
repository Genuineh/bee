---
status: draft
owner: bee-core
created: 2026-04-09
updated: 2026-04-09
version: 0.1
---

# Guidance Engine Specification

## Overview

The Guidance Engine is Bee's core differentiator. It consumes typed intermediate representations (HIR, typed HIR, MIR) and produces structured guidance for AI agents: ranked fix suggestions, impact analysis, debugging paths, and context information.

This document defines the confidence model, the initial error pattern catalog, the suggestion ranking algorithm, and the operating constraints.

---

## Confidence Model

### Confidence Scale

Every suggestion carries a confidence score between 0.0 and 1.0, mapped to three tiers:

| Tier | Score Range | Meaning | How AI agents should use it |
|------|-------------|---------|---------------------------|
| **High** | ≥ 0.8 | Provably correct or near-certain. Application preserves correctness. | Apply automatically. |
| **Medium** | 0.4 – 0.79 | Likely correct but introduces a trade-off (allocation, style change, downstream effect). | Apply with review. Check trade_offs field. |
| **Low** | < 0.4 | Speculative. May require structural changes or judgment calls. | Present to human reviewer. Do not auto-apply. |

### Scoring Algorithm

Each suggestion starts at a base score determined by the error pattern, then modified by signals.

```
final_score = clamp(base_score + Σ(signal_modifier), 0.0, 1.0)
```

**Signal modifiers are additive.** Each signal is independent. The total is clamped to [0.0, 1.0].

#### Universal Signals (apply to all error types)

| Signal | Modifier | Detection |
|--------|----------|-----------|
| Suggestion matches a documented pattern in the stdlib or language guide | +0.15 | Pattern match against known idiom database |
| Suggestion modifies only the local function (no downstream effects) | +0.10 | Call graph analysis: no callers of the modified function, or all callers are in the same module |
| Suggestion modifies a public API signature | -0.20 | Signature change detected |
| Multiple callers (>3) affected by the suggested change | -0.15 | Call graph analysis |
| Suggestion introduces `unsafe` | -0.30 | AST check |

#### Type Error Signals

| Signal | Modifier | Detection |
|--------|----------|-----------|
| Direct conversion method exists on the source type (e.g., `i32.to_string()`) | +0.25 | Type method lookup |
| Conversion is lossless (e.g., `u8` → `u64`, `&T` → `&dyn Trait`) | +0.20 | Type range analysis |
| Conversion is lossy (e.g., `f64` → `i32`) | -0.25 | Type range analysis |
| Only one caller exists for the function | +0.15 | Call graph: single call site |
| Changing the parameter type resolves multiple errors in the same function | +0.10 | Multi-diagnostic correlation |

#### Borrow Error Signals

| Signal | Modifier | Detection |
|--------|----------|-----------|
| Scoping the borrow into a block resolves the conflict | +0.30 | Structural analysis: borrow lifetime ends before conflict point |
| Cloning the value resolves the conflict | +0.15 | Clone trait availability check |
| Multiple interleaved borrows involved (≥3) | -0.20 | Borrow graph complexity |
| Fix requires restructuring control flow | -0.25 | Control flow graph analysis: suggested fix changes branch structure |

#### Contract Violation Signals

| Signal | Modifier | Detection |
|--------|----------|-----------|
| Contract is provably violated by static analysis (definite bug) | +0.40 | SMT-lite checker confirms violation |
| Contract boundary condition identified (e.g., off-by-one) | +0.20 | Boundary value analysis on contract expression |
| Contract involves a function call that cannot be statically evaluated | -0.20 | AST: contract expression contains function call |
| Fix requires changing the contract itself (not the code) | -0.15 | Contract modification vs code modification |

#### Effect Violation Signals

| Signal | Modifier | Detection |
|--------|----------|-----------|
| Adding the correct effect annotation to the function signature | +0.30 | Effect inference produces the correct set |
| Removing the `pure` annotation from the function | +0.20 | Effect inference shows IO/allocation in body |
| Moving IO code to a separate function | +0.10 | Refactoring suggestion is well-scoped |

### Example: Confidence Calculation

**Error**: type mismatch — expected `String`, found `i32`, at parameter `name` in function `greet`.

**Suggestion A**: Convert using `i32.to_string()`
- Base score: 0.70 (known conversion pattern)
- Direct conversion method exists: +0.25
- Conversion is lossy (int → string is non-reversible): -0.00 (not lossy in the traditional sense, but changes semantics)
- Only one caller: +0.15
- No downstream effects: +0.10
- **Total: 1.20 → clamped to 1.0 → High**

**Suggestion B**: Change parameter type from `String` to `i32`
- Base score: 0.40 (signature change is risky)
- Modifies public API: -0.20
- Multiple callers affected (assume 5): -0.15
- Lossy conversion (if callers pass strings): -0.25
- **Total: -0.20 → clamped to 0.0 → filtered out (below threshold)**

The engine would only present Suggestion A.

---

## Error Pattern Catalog

The initial engine covers 15 error patterns. Each pattern has: trigger condition, base score, suggestion templates, and context assembly rules.

### Pattern 1: Type Mismatch

**Trigger**: `expected T, found U` from type checker.

**Context assembly**: the function, the parameter or return position, all callers, all call sites, available conversion methods on both types.

**Suggestion templates**:
1. Convert value at the error site (if conversion method exists).
2. Change the parameter/return type (if few callers).
3. Implement the missing trait (if U nearly satisfies the expected trait).

### Pattern 2: Unhandled Result / Option

**Trigger**: `Result<T, E>` or `Option<T>` value created but not consumed.

**Context assembly**: the expression producing the Result/Option, the function's return type, the error type.

**Suggestion templates**:
1. Add `?` to propagate (if function returns compatible Result).
2. Add `match` to handle explicitly.
3. Add `.unwrap_or(default)` (only in test context).

### Pattern 3: Missing Type Annotation at Boundary

**Trigger**: public function parameter or return type omitted.

**Context assembly**: the inferred type, the function body (brief summary), the module.

**Suggestion templates**:
1. Insert the inferred type annotation (confidence: 0.90 — the compiler knows the type).

### Pattern 4: Borrow Conflict — Active Immutable Borrow

**Trigger**: cannot take `&mut T` because `&T` is still active.

**Context assembly**: where the immutable borrow originates, where it is last used, the mutable borrow site.

**Suggestion templates**:
1. Scope the immutable borrow into a block.
2. Clone the value before the mutable borrow.
3. Restructure to avoid simultaneous access.

### Pattern 5: Borrow Conflict — Active Mutable Borrow

**Trigger**: cannot take `&T` or `&mut T` because `&mut T` is still active.

**Context assembly**: where the mutable borrow originates, where it is last used.

**Suggestion templates**:
1. Scope the mutable borrow into a block.
2. Release the mutable borrow before accessing again.

### Pattern 6: Use After Move

**Trigger**: value used after being moved to another owner.

**Context assembly**: the move site, the use site, whether the type implements Clone.

**Suggestion templates**:
1. Clone before the move.
2. Borrow instead of move (if the receiving function accepts `&T`).
3. Reorder statements (if the move can happen after the use).

### Pattern 7: Trait Not Implemented

**Trigger**: type `T` does not implement required trait `Tr`.

**Context assembly**: the type definition, the trait requirements, available impl blocks, fields that could satisfy the trait.

**Suggestion templates**:
1. Generate an `impl Tr for T` skeleton with all required methods.
2. Use a different type that implements `Tr`.
3. Add a `where T: Tr` constraint to the generic function (if in generic context).

### Pattern 8: Contract Precondition Violation at Call Site

**Trigger**: function called with arguments that may violate a `requires` clause.

**Context assembly**: the call site, the precondition expression, the argument values or ranges.

**Suggestion templates**:
1. Add a check before the call site.
2. Adjust the argument expression.
3. Relax the precondition (if the AI agent is the function author).

### Pattern 9: Contract Postcondition Not Satisfiable

**Trigger**: function body does not satisfy its `ensures` clause.

**Context assembly**: the postcondition, the return expression, control flow paths.

**Suggestion templates**:
1. Fix the return expression to satisfy the postcondition.
2. Add the missing case in a match arm.
3. Adjust the postcondition (if it is too strict).

### Pattern 10: Effect Violation — IO in Pure Function

**Trigger**: function declared `effects pure` but body performs IO.

**Context assembly**: the IO call site, the function declaration.

**Suggestion templates**:
1. Change effect declaration to include `io`.
2. Extract IO into a separate function and call it from an impure wrapper.

### Pattern 11: Effect Violation — Impure Call in Pure Context

**Trigger**: function declared `effects pure` calls an impure function.

**Context assembly**: the impure callee, its effect set, the call chain.

**Suggestion templates**:
1. Update the caller's effect declaration to include the callee's effects.
2. Replace the impure call with a pure alternative.

### Pattern 12: Unresolved Import

**Trigger**: `use` path does not resolve to a valid module or item.

**Context assembly**: available modules, similarly-named items, the module's dependencies.

**Suggestion templates**:
1. Suggest the correct path (fuzzy match on module/item names).
2. Suggest adding the module as a dependency.

### Pattern 13: Non-Exhaustive Match

**Trigger**: `match` expression does not cover all variants.

**Context assembly**: the enum type, the covered variants, the missing variants.

**Suggestion templates**:
1. Add match arms for the missing variants.
2. Add a wildcard `_` arm (with caveat about losing exhaustiveness checking).

### Pattern 14: Missing Export

**Trigger**: item referenced in `export` list but not defined in the module.

**Context assembly**: the export list, defined items, similarly-named items.

**Suggestion templates**:
1. Fix the export name (fuzzy match).
2. Remove the export entry.
3. Define the missing item.

### Pattern 15: Struct Field Constraint Violation at Construction

**Trigger**: struct literal provides a value that violates a `where` constraint on a field.

**Context assembly**: the field, the constraint, the provided value.

**Suggestion templates**:
1. Validate or transform the value before construction.
2. Adjust the constraint (if the AI agent is the struct author).

---

## Impact Analysis

### Trigger

The AI agent submits a proposed change (e.g., modify struct field type, change function signature, add/remove a trait method).

### Algorithm

```
impact_analysis(proposed_change):
    directly_affected = find_references(proposed_change.target)
    transitively_affected = traverse_call_graph(directly_affected, max_depth=3)
    affected_tests = filter(transitively_affected, is_test_function)

    for each item in transitively_affected:
        risk = assess_risk(item, proposed_change)
        // High: type signature change or contract change
        // Medium: internal logic change
        // Low: formatting or comment change

    return ImpactAnalysis {
        proposed_change,
        affected_functions: transitively_affected,
        affected_tests,
        suggested_review_points: sort_by_risk(transitively_affected),
        risk_summary: aggregate_risk(transitively_affected),
    }
```

### Risk Assessment Rules

| Change Type | Risk Level | Reason |
|-------------|-----------|--------|
| Public function signature change | High | All callers must be updated |
| Struct field type change | High | Construction and access patterns affected |
| Contract addition/ modification | High | May break existing callers |
| Trait method addition | Medium | All implementations must be updated |
| Private function change | Low | Scope limited to module |
| Effect declaration change | Medium | Callers' effect inference may change |

---

## Context Provisioning

### Trigger

The AI agent begins editing a function or enters a module. The LSP or CLI queries the Guidance Engine for context.

### Response Structure

```
FunctionContext {
    function: the target function,
    callers: all call sites (module, function, line),
    callees: all functions called from the target (with their contracts and effects),
    related_types: types used in signature and body (with their fields and invariants),
    module_invariants: invariants in scope from the enclosing module,
    available_traits: traits implemented by the related types,
    recent_changes: last 3 changes affecting this function or its dependencies,
}
```

### Complexity Budget

Context provisioning must complete in < 10ms for any function in a project of up to 100k LOC. This is achieved by:
- Pre-computing call graphs and type indexes during compilation.
- Caching context responses keyed by function + dependency hash.
- Limiting `callees` depth to 2 levels (direct calls and their calls).

---

## Debugging Guide Generation

### Trigger

An error occurs that the AI agent has failed to resolve after 2 compilation attempts.

### Response Structure

```
DebuggingGuide {
    error: the original diagnostic,
    origin: where the problematic state originates (with source location),
    explanation: step-by-step explanation of why the state is problematic,
    fix_strategies: ordered list of {
        description: what to do,
        example: code showing the fix,
        trade_offs: what this costs,
        confidence: score,
    },
    related_docs: links to language documentation for the relevant concept,
}
```

### Generation Rules

1. The guide traces the error from its manifestation point back to its origin through the IR layers.
2. Each fix strategy must include a concrete code example. No abstract descriptions without code.
3. Trade-offs must mention: performance cost, API visibility changes, and test coverage impact.
4. The guide is generated at most once per error per compilation session. Repeated failures escalate to "suggest human review" after 4 attempts.

---

## Operating Constraints

1. **Never fabricate.** If no suggestion meets the 0.4 confidence threshold, output only the diagnosis and context. An absent suggestion is always preferable to a wrong one.
2. **No side effects.** The Guidance Engine is read-only. It never modifies source code, only suggests modifications.
3. **Bounded computation.** Each guidance response must complete in < 100ms. Complex impact analyses that exceed this budget return partial results with a "truncated" flag.
4. **Versioned schema.** The output schema is part of the compiler's public API. Changes require a deprecation cycle.
5. **Deterministic.** Given the same input (source code + proposed change), the engine always produces the same output. No randomness in suggestions or ordering.

---

## Expansion Strategy

The initial 15 patterns are the P2 launch set. Expansion is data-driven:

1. During P4 validation, all unguided errors are logged with frequency counts.
2. Any pattern exceeding 5% frequency is added to the engine before P5.
3. Any pattern that receives a wrong suggestion (AI agent reports failure) is flagged for algorithm revision.
4. New patterns are added as separate modules in `bee-guidance/src/patterns/` with their own tests.
