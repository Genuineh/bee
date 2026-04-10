---
status: draft
owner: bee-core
created: 2026-04-09
updated: 2026-04-09
version: 0.1
---

# Borrow Model Specification

## Overview

Bee uses an ownership-based memory model inspired by Rust, with intentional simplifications. This document specifies exactly what the simplified model supports, what it does not, and where `unsafe` is the intended escape hatch.

---

## Core Rules

### Rule 1: Every value has exactly one owner

```
let s = String::from("hello");  // s owns the string
let t = s;                       // ownership moves to t; s is no longer usable
// println(s);                   // COMPILE ERROR: s was moved
```

### Rule 2: Borrowing creates temporary access without ownership transfer

```
fn length(s: &String) -> usize {  // borrows s immutably
    s.len()
}

fn main() {
    let s = String::from("hello");
    let len = length(&s);          // borrows s
    println(s);                     // s is still valid
}
```

### Rule 3: Multiple immutable borrows are allowed simultaneously

```
let s = String::from("hello");
let r1 = &s;    // immutable borrow 1
let r2 = &s;    // immutable borrow 2
let r3 = &s;    // immutable borrow 3
// r1, r2, r3 all valid simultaneously
```

### Rule 4: At most one mutable borrow is allowed at a time

```
let mut s = String::from("hello");
let r1 = &mut s;   // mutable borrow starts
// let r2 = &mut s; // COMPILE ERROR: cannot borrow mutably twice
r1.push_str(" world"); // use the mutable borrow
// r1's borrow ends here (last use)
```

### Rule 5: Mutable and immutable borrows cannot coexist

```
let mut s = String::from("hello");
let r1 = &s;         // immutable borrow
// let r2 = &mut s;  // COMPILE ERROR: cannot borrow mutably while immutably borrowed
println(r1);          // r1 last used here
let r2 = &mut s;     // OK: r1 is no longer active
```

### Rule 6: Borrows are scoped to last use (non-lexical lifetimes)

Borrows end at their last use, not at the end of the lexical scope. This matches Rust's NLL (Non-Lexical Lifetimes) behavior.

```
let mut s = String::from("hello");
let r = &s;
println(r);           // r's last use
// r is no longer active here
let r2 = &mut s;      // OK
```

---

## What Bee Supports

### Supported patterns

| Pattern | Example | Status |
|---------|---------|--------|
| Single owner, multiple `&T` readers | `let r1 = &x; let r2 = &x;` | Supported |
| Single owner, one `&mut T` writer | `let r = &mut x;` | Supported |
| Sequential borrows (after last use) | `let r1 = &x; use(r1); let r2 = &mut x;` | Supported (NLL) |
| Borrowing function parameters | `fn f(x: &String)` | Supported |
| Borrowing struct fields | `let r = &self.field` | Supported |
| Passing borrows to functions | `f(&x)` | Supported |
| Returning borrows from functions | `fn first(s: &Vec<T>) -> &T` | Supported with lifetime annotation on struct fields |

### Lifetime annotations — limited scope

Bee supports lifetime annotations only in two contexts:

1. **Struct fields that hold references:**
```
struct Parser<'a> {
    source: &'a String,
    position: usize,
}
```

2. **Function return values that borrow from parameters:**
```
fn first<'a>(items: &'a Vec<T>) -> &'a T {
    &items[0]
}
```

**No lifetime annotations on:**
- Generic trait bounds (no `T: 'a`).
- Higher-ranked trait bounds (no `for<'a>`).
- Multiple lifetime parameters on structs (no `<'a, 'b>`).
- Lifetime bounds on impl blocks (no `impl<'a> Trait for Type<'a>`).

**Rationale**: These restrictions eliminate the most complex lifetime patterns. If validation in P4 shows that multi-lifetime structs are needed frequently, the restriction can be relaxed. The initial model prioritizes comprehensibility.

---

## What Bee Does NOT Support (by design)

### No arbitrary lifetime parameters on public functions

Public functions may use lifetime annotations only in the simple form `'a` connecting a reference parameter to a reference return value. No complex lifetime relationships.

**Not supported:**
```
fn complex<'a, 'b>(x: &'a T, y: &'b T) -> &'a T  // multiple lifetimes on function
```

**Supported:**
```
fn simple<'a>(x: &'a T) -> &'a T  // single lifetime, parameter → return
```

### No static lifetime annotations

The `'static` lifetime is never written explicitly. String literals have type `String` (owned), not `&'static str`. This eliminates a common confusion point.

### No lifetime elision rules beyond the obvious

If a function takes one `&T` parameter and returns a `&T`, the compiler infers the same lifetime. If the pattern is ambiguous, the compiler requires explicit annotation. There are no multi-parameter elision rules.

---

## `unsafe` Escape Hatch

### Syntax

```
unsafe {
    // operations not checked by the borrow checker
}
// SAFETY: The raw pointer is valid for the duration of this call because
// it was obtained from a Box that has not been dropped.
```

### Rules

1. Every `unsafe` block must be followed by a `// SAFETY:` comment explaining why the operation is sound.
2. The `// SAFETY:` comment is mandatory. Code without it is a compile error.
3. `unsafe` blocks cannot be nested (no `unsafe { unsafe { ... } }`).
4. `unsafe` functions (functions that require `unsafe` to call) are not supported in the initial design. All unsafe code is in blocks only.

### When to use `unsafe`

| Pattern | Recommended approach |
|---------|---------------------|
| FFI calls (C interop) | `unsafe` block + SAFETY comment |
| Raw pointer manipulation | `unsafe` block + SAFETY comment |
| Interior mutability without `RefCell` | Prefer `RefCell<T>`; use `unsafe` only if profiling shows bottleneck |
| Self-referential structs | Restructure or use `unsafe` with careful SAFETY justification |
| Circular data structures | Use arena allocation + indices (safe) or `unsafe` with SAFETY comment |

### Escalation criteria for expanding the checker

The borrow checker should be expanded beyond the simplified model only when ALL of the following are true:

1. More than 30% of stdlib functions require `unsafe`.
2. The `unsafe` blocks cluster around a single pattern (indicating a missing language feature, not scattered complexity).
3. The expansion can be implemented without adding multi-lifetime parameters to public APIs.

If these criteria are not met, the answer is `unsafe` + documentation.

---

## Comparison with Rust

| Feature | Rust | Bee |
|---------|------|-----|
| Multiple `&T` borrows | Yes | Yes |
| Single `&mut T` borrow | Yes | Yes |
| NLL (non-lexical lifetimes) | Yes | Yes |
| Arbitrary lifetime parameters on functions | Yes | No (single `'a` only) |
| Multiple lifetime parameters on structs | Yes | No |
| Higher-ranked trait bounds (`for<'a>`) | Yes | No |
| `T: 'a` bounds | Yes | No |
| `RefCell<T>` / interior mutability | Yes | Yes (via stdlib) |
| `Rc<T>` / `Arc<T>` | Yes | Yes (via stdlib) |
| Raw pointers | Yes | Yes (via `unsafe`) |
| `unsafe fn` | Yes | No (only `unsafe` blocks) |
| `unsafe impl` | Yes | No (only `unsafe` blocks) |

**Net difference**: Bee removes ~40% of Rust's lifetime complexity (multi-lifetime parameters, higher-ranked bounds, lifetime bounds on generics) while keeping the core ownership model intact. The trade-off is that some patterns require `unsafe` that Rust handles safely — these are documented in the Unsafe Bee Guide (P2 deliverable).

---

## Borrow Checking Algorithm

### Scope

Borrow checking operates per-function. It does not perform interprocedural analysis. Function signatures define the boundary: borrows from callers are expressed in the type signature.

### Algorithm (simplified)

```
borrow_check(function):
    for each point P in function body:
        active_borrows = borrows live at P

        if creating new &T at P:
            ensure no &mut T is active at P
            add borrow to active_borrows

        if creating new &mut T at P:
            ensure no &T or &mut T is active at P
            add borrow to active_borrows

        if using a moved value at P:
            error: use after move

        // Borrow lifetimes end at last use (NLL)
        remove borrows whose last use is before P from active_borrows
```

### Error reporting

When a borrow conflict is detected, the compiler reports:
1. The new borrow being created (type, location).
2. The conflicting existing borrow (type, location).
3. Where the existing borrow is last used.
4. The Guidance Engine enriches this with ranked fix suggestions (see `guidance-engine.md`).

---

## Guidance for Borrow Errors

The Guidance Engine provides borrow-specific guidance (see `docs/specs/guidance-engine.md`, patterns 4–6):

1. **Scope the borrow**: Show how to wrap the conflicting borrow in a block so it ends before the new borrow.
2. **Clone the value**: Show how `.clone()` releases the borrow.
3. **Restructure**: Suggest reordering operations to avoid simultaneous access.

Confidence scoring for borrow suggestions is defined in `guidance-engine.md`.
