---
status: draft
owner: bee-core
created: 2026-04-09
updated: 2026-04-09
version: 0.1
---

# Effect System Specification

## Overview

Bee's effect system tracks side effects at the function level. Every function has an effect set — either declared explicitly or inferred by the compiler. Effects propagate upward through the call graph and are part of the public API contract.

---

## Effect Definitions

### `pure`

A pure function:
- Has no observable side effects. Calling it twice with the same arguments produces the same result.
- Performs no IO (no file, network, console, or system access).
- Performs no heap allocation. Stack allocation is allowed.
- Does not call any non-pure function.
- Does not read or write mutable global state.
- Does not panic (panics are observable side effects).

**Formal**: `f` is pure if for all `a`, `f(a) = f(a)` (referential transparency) and evaluating `f(a)` performs no observable interaction with the outside world.

**Practical exceptions for `pure`**:
- Internal heap allocation that is invisible to the caller (e.g., a `HashMap` temporarily allocated inside a pure function and not returned). *This is deferred to P5 — initially, pure means zero allocation. Relaxing this requires a "pure but allocates" effect which may be added based on P4 validation.*

### `io`

The function performs input/output operations:
- File system access.
- Network communication.
- Console/stdout output.
- System calls.
- Foreign function interface (FFI) calls.

### `allocates`

The function performs heap allocation:
- Creating `String`, `Vec`, `HashMap`, or any heap-backed collection.
- Boxing values (`Box<T>`).
- Cloning heap-allocated types.

### `may_panic`

The function may abort execution without returning:
- Explicit `panic()` calls.
- Array index out of bounds.
- Integer overflow in debug builds (configurable).
- Division by zero for integer types.

**Note**: `may_panic` is tracked separately because panics bypass the error handling system. AI agents need to know which callsites can crash.

---

## Effect Set Algebra

A function's effect set is the union of all effects in its body, including transitively through all callees.

```
effects(f) = declared_effects(f) ∪ ⋃{ effects(g) | g is called by f }
```

If `declared_effects(f)` is provided explicitly, the compiler verifies:

```
declared_effects(f) ⊇ inferred_effects(f)
```

If the declared set is a strict superset of the inferred set, the compiler emits a hint: "function declares effects {io} but only {pure} is inferred. Remove the unnecessary declaration."

If the declared set is a proper subset (missing effects), the compiler emits an error.

---

## Inference Rules

### Default

If no `effects` clause is provided, the compiler infers the effect set from the function body.

```
fn double(x: i32) -> i32 {
    x * 2
}
// inferred: pure (no calls, no allocation, no IO)
```

```
fn greet(name: String) -> String {
    format("Hello, {}", name)
}
// inferred: allocates (format creates a new String)
```

```
fn read_config(path: String) -> String {
    fs::read_to_string(path)?
}
// inferred: io, allocates, may_panic
```

### Inference from callees

```
fn process(db: &Database) -> Result<Report, Error> {
    let data = db.query("SELECT *")?;    // io, allocates
    let report = analyze(data);           // pure
    write_report(&report, "/tmp/out")?;   // io
    Ok(report)
}
// inferred: io, allocates (union of callee effects)
```

### Inference from operations

| Operation | Inferred Effect |
|-----------|----------------|
| Arithmetic on stack types (`i32`, `f64`, `bool`) | pure |
| Field access (`x.field`) | pure |
| Method call on `self` | effects of the method |
| Heap allocation (`String::new()`, `Vec::new()`) | allocates |
| IO operation (`print()`, `fs::read()`) | io, allocates |
| Index into array (`arr[i]`) | may_panic (bounds check) |
| Division (`a / b` for integers) | may_panic (div-by-zero) |
| Panic (`panic()`) | may_panic |

---

## Contagion Rules

Effects propagate upward through the call graph. This is mandatory — there is no way to "absorb" or "hide" effects.

### Rule 1: Caller inherits all callee effects

```
fn caller() {
    callee_io();    // io
    callee_pure();  // pure
}
// caller effects: io (union of {io} and {} = {io})
```

### Rule 2: Trait methods propagate effects through impl

```
trait Processor {
    fn process(self, data: &Data) -> Result<Output, Error>
        effects io;  // trait declares io
}

impl Processor for MyProcessor {
    fn process(self, data: &Data) -> Result<Output, Error> {
        // body must be compatible with io
    }
}

fn use_processor(p: impl Processor, data: &Data) -> Result<Output, Error> {
    p.process(data)?  // inherits io from trait method
}
// use_processor effects: io
```

### Rule 3: Generic functions inherit effects from bounds

```
fn transform<T: Processor>(item: T) -> Output {
    item.process(&data)?
}
// effects: at minimum io (from T: Processor bound)
```

If `T` has no effect bounds, the function's effects are unknown until monomorphisation. In this case, the compiler requires an explicit effect declaration on the generic function:

```
fn map<T, U>(items: Vec<T>, f: fn(T) -> U) -> Vec<U>
    effects pure  // explicit declaration required for generics without effect bounds
{
    // ...
}
```

### Rule 4: `pure` is the strictest effect

A function declared `pure` can only call other `pure` functions. Any non-pure call is a compile error.

```
fn pure_function(x: i32) -> i32
    effects pure
{
    print(x);  // COMPILE ERROR: print has effect {io}, pure does not permit io
    x * 2
}
```

---

## Effect Polymorphism

### Problem

A generic function `map<T, U>(items: Vec<T>, f: fn(T) -> U) -> Vec<U>` should be `pure` when `f` is pure, and `io` when `f` performs IO. Without effect polymorphism, `map` must conservatively declare all possible effects, losing precision.

### Solution (P5 scope)

Effect polymorphism uses effect variables. The function's effects are parameterized by the effects of its generic parameters.

```
fn map<T, U, eff E>(items: Vec<T>, f: fn(T) -> U [effects E]) -> Vec<U>
    effects allocates, E
{
    // E is resolved at monomorphisation
    let mut result = Vec::new();  // allocates
    for item in items {
        result.push(f(item));     // effects E
    }
    result
}
```

**P2 scope**: No effect polymorphism. Generic functions must explicitly declare their effects. If a generic function calls a generic parameter's methods, it must declare the maximum effect set. This is imprecise but implementable.

**P5 scope**: Introduce effect variables and polymorphic effect inference. This is deferred because it adds significant complexity to the type checker.

---

## Effect Checking Algorithm

```
check_effects(function):
    inferred = empty_effect_set

    for each statement in function.body:
        match statement:
            Call(callee, args):
                inferred = inferred ∪ callee.effects
            Allocation:
                inferred = inferred ∪ {allocates}
            IOOperation:
                inferred = inferred ∪ {io}
            PanicPossible:
                inferred = inferred ∪ {may_panic}

    if function.declared_effects:
        if function.declared_effects is not a superset of inferred:
            error("declared effects {function.declared_effects} do not include inferred effects {inferred}")
            // Guidance Engine provides: the specific missing effects and the call sites that introduced them
        if function.declared_effects is a strict superset of inferred:
            hint("declared effects include {excess} but these are not needed")
    else:
        // No declaration: inferred effects become the function's public effect set
        function.effects = inferred
```

---

## Interaction with Other Systems

### Effect + Contract

Contracts in `requires` and `ensures` clauses must be `pure`. The compiler enforces this:

```
fn process(data: &Data) -> Result<Output, Error>
    requires data.is_valid()   // is_valid must be pure
    effects io
{
    // ...
}
```

If `is_valid()` has effects other than `pure`, this is a compile error. The Guidance Engine suggests: "contract predicates must be pure. Mark `is_valid()` as `effects pure` or extract the check."

### Effect + Borrow Checker

Effects do not interact directly with the borrow checker. A `pure` function can take `&mut` parameters (mutation of a local mutable reference is side-effect-free from the caller's perspective).

### Effect + Guidance Engine

When the effect checker reports a violation, the Guidance Engine:
1. Identifies the call site that introduced the unexpected effect.
2. Traces the effect back through the call chain.
3. Suggests either updating the declaration or replacing the offending call.

---

## Summary

| Aspect | P2 (initial) | P5 (expanded) |
|--------|-------------|---------------|
| Effect set | {pure, io, allocates, may_panic} | Extensible via traits |
| Inference | Automatic from body analysis | Automatic with effect variables |
| Polymorphism | None — explicit declaration for generics | Effect variables for generic parameters |
| Internal allocation | Counts as `allocates` | Possible "allocates_internal" distinction |
| Custom effects | Not supported | Trait-based effect definitions |
