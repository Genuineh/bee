---
status: draft
owner: bee-core
created: 2026-04-09
updated: 2026-04-09
version: 0.1
---

# Contract System Specification

## Overview

Bee's contract system attaches preconditions, postconditions, and invariants to functions, structs, and modules. Contracts are part of the language syntax, checked by the compiler (statically where possible, via runtime assertions otherwise), and used to auto-generate test skeletons.

---

## Contract Types

### Preconditions (`requires`)

Checked at function entry. Must hold for every call.

```
fn sqrt(x: f64) -> f64
    requires x >= 0.0
    effects pure
{
    // ...
}
```

### Postconditions (`ensures`)

Checked at function exit. The identifier `result` refers to the return value.

```
fn abs(x: i32) -> i32
    ensures result >= 0
    ensures result == x || result == -x
    effects pure
{
    if x < 0 { -x } else { x }
}
```

### Field Invariants

Checked at struct construction and at every mutation of the field.

```
struct BankAccount {
    pub balance: i64 where balance >= 0,
    owner: String where owner.len() > 0,
}
```

### Struct Invariants

Checked at struct construction and at every mutation of any field.

```
struct Date {
    year: i32,
    month: u8 where month >= 1 && month <= 12,
    day: u8 where day >= 1 && day <= 31,
}

invariant Date: day <= days_in_month(month, year)
```

### Module Invariants

Checked at module initialization and at every mutation of module-level state.

```
module connection_pool

invariant pool_size: connections.len() <= max_pool_size
```

---

## Expression Capability Boundary

### What CAN appear in contract expressions

| Construct | Example | Reason |
|-----------|---------|--------|
| Arithmetic operators | `x + y`, `x * 2` | Pure, no side effects |
| Comparison operators | `x > 0`, `a == b` | Pure, no side effects |
| Boolean operators | `x > 0 && y > 0` | Pure, no side effects |
| Field access | `self.balance`, `user.age` | Read-only, no side effects |
| Method calls on parameters | `name.len()`, `list.is_empty()` | Allowed if the method is `pure` |
| Enum variant checks | `result.is_ok()`, `opt.is_some()` | Pure by construction |
| Const references | `MAX_SIZE` | Compile-time known |
| `result` (in `ensures`) | `result > 0` | Refers to return value |
| `old(expr)` (in `ensures`) | `result > old(self.balance)` | Captures pre-state value |

### What CANNOT appear in contract expressions

| Construct | Reason |
|-----------|--------|
| Calls to functions with `effects io` | IO is a side effect |
| Calls to functions with `effects allocates` | Allocation is a side effect |
| Calls to functions with `effects may_panic` | Panic is a side effect |
| Recursion (direct or indirect) | Undecidable in general |
| Mutable global state access | Side effect |
| `&mut` references | Mutation is a side effect |
| `print`, `log`, or any IO operation | Side effect |
| Function pointers or closures | Cannot statically verify purity |

### Enforcement

The compiler checks that every expression in a contract clause satisfies these rules. Violation is a compile error, not a warning.

If a method is called in a contract, the compiler verifies the method is declared `effects pure`. If the method's purity cannot be confirmed, the call is rejected.

---

## Checking Strategy

### Static Checking

The compiler attempts to verify contracts at compile time using a layered approach:

**Layer 1: Constant folding.** If both sides of a comparison are compile-time constants, verify directly.

```
fn example(x: i32)
    requires x > 0
{
    example(5);   // OK: 5 > 0 is provable
    example(-1);  // COMPILE ERROR: -1 > 0 is provably false
    example(y);   // Cannot prove or disprove → runtime assertion inserted
}
```

**Layer 2: Range analysis.** Track value ranges through assignments and arithmetic. If a contract can be proven from known ranges, no runtime assertion needed.

```
fn double_and_add(x: u8) -> u16
    requires x <= 100
    ensures result <= 200
{
    // Compiler tracks: x in [0, 100]
    // x as u16 in [0, 100]
    // x * 2 in [0, 200]
    // No runtime assertion needed for ensures
    (x as u16) * 2
}
```

**Layer 3: Simple symbolic reasoning.** Track equalities and inequalities through assignments and conditionals.

```
fn process(input: i32) -> i32
    requires input > 0
    ensures result > 0
{
    let x = input + 1;
    // Compiler knows: x = input + 1, input > 0, therefore x > 1 > 0
    // No runtime assertion needed
    x
}
```

**Layer 4: SMT-lite.** For more complex constraints (e.g., `ensures result * b == a` for division), the compiler invokes a bounded SMT solver with a timeout. If the solver proves the contract, no runtime assertion. If the solver times out, fall back to runtime assertion.

### Runtime Checking

For contracts that cannot be statically verified, the compiler inserts assertion checks:

- **Preconditions**: checked at function entry, before the body executes.
- **Postconditions**: checked at every return point.
- **Field invariants**: checked at struct construction and after field mutation.
- **Struct invariants**: checked at struct construction and after any field mutation.

Runtime assertion failure produces a structured diagnostic with:
- The contract that was violated.
- The actual values at the point of violation.
- The source location of the contract declaration.
- A debugging guide explaining how to investigate.

### Build Modes

```
bee build                    // static checks + runtime assertions
bee build --release          // static checks only (runtime assertions removed)
bee build --contracts=off    // skip contract checking entirely (not recommended)
```

`--release` removes runtime assertions but preserves static checks. Contracts that were proven statically remain enforced. Only the runtime assertions are removed.

---

## Decidability Analysis

### Decidable (always provable or disprovable at compile time)

- Constant expressions: `requires x > 5` where `x` is a literal.
- Range constraints: `requires x >= 0` where `x` is `u8` (always true by type).
- Simple equalities: `requires x == y` where both are parameters tracked through assignments.

### Semi-decidable (provable if true, may time out if false)

- Nonlinear arithmetic: `ensures result * b == a`.
- Multi-variable constraints: `requires a + b > c && a * b < d`.
- The SMT-lite solver runs with a per-contract timeout (default: 100ms).

### Undecidable (always fall back to runtime)

- Contracts involving `old()` expressions that depend on complex state.
- Contracts with many variables and nonlinear relationships.
- Any contract where the solver times out.

### Practical implications

- The compiler never blocks on contract verification. If it cannot prove a contract within the timeout, it inserts a runtime assertion and continues.
- The contract system is sound: if a contract is statically proven, it is guaranteed to hold. If it falls back to runtime, it is checked dynamically.
- False positives (statically proven contracts that are actually violated) are not possible by construction — the static checker is conservative.

---

## Auto-Test Generation

### From Preconditions

The compiler generates boundary test cases from each `requires` clause:

For `requires x > 0`:
- Test `x = 0` (boundary: should fail precondition).
- Test `x = 1` (minimum valid value).
- Test `x = MAX_VALUE` (maximum valid value).
- Test `x = typical_value` (representative case).

For `requires x >= 0 && x <= 100`:
- Test `x = -1` (below range).
- Test `x = 0` (lower boundary).
- Test `x = 50` (mid-range).
- Test `x = 100` (upper boundary).
- Test `x = 101` (above range).

### From Postconditions

The compiler generates assertion templates from `ensures` clauses:

For `ensures result > 0`:
```
#[test(auto)]
fn test_process_result_positive() {
    let result = process(valid_input);
    assert result > 0  // from ensures
}
```

### Skeleton format

Auto-generated tests appear as:

```
#[test(auto)]
fn test_<function>_contract_<index>() {
    // Boundary: <description>
    // TODO: fill in assertions
    let result = <function>(<boundary_args>);
    // assert <postcondition_check>
}
```

The AI agent or human fills in the actual test logic. The compiler reports which auto-generated tests are still incomplete.

---

## Interaction with Guidance Engine

When a contract violation is detected, the Guidance Engine provides:

1. **At call site (precondition)**: Which argument violates the precondition, the expected range, and the actual value or expression.
2. **At return site (postcondition)**: Which return value violates the postcondition, the contract expression, and suggested fixes.
3. **At construction (field invariant)**: Which field value violates the invariant, the constraint, and suggested validation before construction.

The confidence model for contract violations:
- **Statically proven violation (definite bug)**: confidence 0.95 (High).
- **Boundary condition identified**: confidence 0.70 (Medium-High).
- **Runtime assertion failure**: confidence 0.85 (High — the failure actually occurred).

---

## Summary

| Aspect | Decision |
|--------|----------|
| Expression boundary | Pure expressions only. No IO, no allocation, no recursion, no mutable globals. |
| Static checking | Layered: constant folding → range analysis → symbolic reasoning → SMT-lite (100ms timeout). |
| Runtime checking | Assertions inserted for unprovable contracts. Removed in `--release`. |
| Decidability | Sound (no false positives). Semi-decidable for nonlinear constraints. Timeout → runtime fallback. |
| Test generation | Boundary cases from preconditions. Assertion templates from postconditions. |
| Required on public APIs | Yes. The compiler enforces contracts on all public functions. |
| Optional on private functions | Yes. Private functions may omit contracts. |
