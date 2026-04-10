---
status: draft
owner: bee-core
created: 2026-04-09
updated: 2026-04-09
version: 0.1
---

# Bee Language Syntax Draft

## Status

This is a working draft. It defines the concrete syntax for Bee's core constructs. It is not final — it exists to ground the "one canonical form per semantic intent" principle in specific choices that can be reviewed, challenged, and revised before the formal language spec.

## Design Rules

1. **One canonical form per semantic intent.** If two constructs express the same thing, one is removed.
2. **Explicit at boundaries, inferred locally.** Public signatures carry full type annotations and contracts. Function bodies rely on inference.
3. **Keywords are identifiers, not symbols.** Prefer `fn` over `λ`, `match` over `switch`, `requires` over `#[precondition(...)]`.
4. **Blocks are expressions.** Every block evaluates to its last expression. No separate statement/expression dichotomy.
5. **No semicolons for expression blocks.** Semicolons separate statements within a block. The final expression without a semicolon is the block's value.

---

## Module Structure

```
module header:
    module <name>

    use <path>           // import
    use <path> as <alias>

    export <item>        // explicit export list
    export <item>, <item>

module body:
    <items>
```

**Module header** is the structured declaration block. It must appear at the top of every `.bee` file. The compiler validates that:
- Every `use` references a valid module.
- Every `export` references a name defined in the module body.
- Dependencies are acyclic.

**Context contract** (module header extension):

```
module user_service

use db::{Database, Query}
use auth::{Session, verify}

export UserService, create_user, find_user

// Module-level invariant (compiler checks at init and on mutation of module state)
invariant db_connected: db.is_initialized()

// Change history (structured, last 3 entries)
// changed 2026-04-09: added find_user, changed create_user signature
// changed 2026-04-07: extracted session validation to auth module
// changed 2026-04-05: initial module
```

---

## Function Definition

```
fn <name>(<params>) -> <return_type>
    [requires <expr>]
    [ensures <expr>]
    [effects <effect_list>]
{
    <body>
}
```

Examples:

```
fn divide(a: f64, b: f64) -> f64
    requires b != 0.0
    ensures result.is_finite()
    effects pure
{
    a / b
}

fn create_user(db: &mut Database, name: String, age: u8) -> Result<User, UserError>
    requires name.len() > 0
    requires age <= 150
    effects io, allocates
{
    let user = User { name, age, id: db.next_id()? };
    db.insert(user.id, user)?;
    Ok(user)
}
```

**Rules:**
- Public functions require explicit return type, all parameter types, and contracts.
- Private functions may omit return type (inferred) and contracts.
- `effects pure` is the default for functions with no body-level IO or allocation.
- The `result` identifier in `ensures` refers to the function's return value.

---

## Struct Definition

```
struct <Name>
    [where <field_constraint>]
{
    <field>: <type> [where <constraint>],
    ...
}
invariant <Name>: <expr>
```

Example:

```
struct User
{
    id: u64,
    name: String where name.len() > 0,
    age: u8 where age <= 150,
    email: Option<String>,
}

invariant User: id > 0
```

**Rules:**
- Struct fields are private by default. `pub` prefix makes them accessible.
- Field-level `where` constraints are checked at construction and on mutation.
- Module-level `invariant` is checked at construction and on any mutation of any field.

---

## Enum Definition

```
enum <Name>
{
    <Variant>(<fields>),
    <Variant>,
    ...
}
```

Example:

```
enum Result<T, E>
{
    Ok(T),
    Err(E),
}

enum Option<T>
{
    Some(T),
    None,
}

enum UserError
{
    NotFound(u64),
    InvalidAge(u8),
    DatabaseError(String),
}
```

**Rules:**
- No data-less variants with hidden payloads. Every variant is explicit about what it carries.
- Enum variants are namespaced under the enum type: `UserError::NotFound(id)`.

---

## Trait Definition

```
trait <Name>
{
    fn <method_name>(<params>) -> <return_type>
        [requires <expr>]
        [ensures <expr>]
        [effects <effect_list>]
}
```

Example:

```
trait Hashable
{
    fn hash(self) -> u64
        effects pure

    fn hash_eq(self, other: &Self) -> bool
        effects pure
        ensures result == (self.hash() == other.hash())
}

impl Hashable for User
{
    fn hash(self) -> u64
        effects pure
    {
        self.id.hash() ^ self.name.hash()
    }

    fn hash_eq(self, other: &Self) -> bool
        effects pure
    {
        self.id == other.id
    }
}
```

**Rules:**
- Traits can declare contracts. Implementations must satisfy them (compiler verifies).
- `impl` blocks must satisfy all trait contracts. A failing contract check is a compile error.
- No default implementations in the initial design (keeps the model simple, revisit in P5).

---

## Control Flow

### Branching: `if` / `else if` / `else`

```
if <expr> {
    <body>
} else if <expr> {
    <body>
} else {
    <body>
}
```

`if` is an expression. The last value in the taken branch is the result.

```
let category = if age < 18 {
    "minor"
} else if age < 65 {
    "adult"
} else {
    "senior"
}
```

### Pattern Matching: `match`

```
match <expr> {
    <pattern> => <expr>,
    <pattern> => { <body> },
    ...
}
```

Example:

```
match result {
    Ok(user) => format("Found: {}", user.name),
    Err(UserError::NotFound(id)) => format("User {} not found", id),
    Err(UserError::InvalidAge(age)) => format("Invalid age: {}", age),
    Err(UserError::DatabaseError(msg)) => {
        log(msg);
        "Database error"
    },
}
```

**Rules:**
- `match` must be exhaustive. The compiler enforces this.
- Guards: `pattern if guard_expr => body`
- `if` handles boolean branching. `match` handles structural decomposition. They are different semantic intents. Both exist.

### Iteration: `for`

```
for <binding> in <expr> {
    <body>
}
```

**Rules:**
- `for` is the only iteration construct. There is no `while`, `loop`, or `do-while`.
- Conditional repetition uses `for _ in std::iter::while(|| cond) { ... }` or the standard library's `iterate` function.
- Infinite loops use `for _ in std::iter::repeat() { ... }`.
- `break` and `continue` work inside `for` bodies.
- `for` can carry a label for nested break: `'outer for x in xs { for y in ys { break 'outer } }`.

**Why no `while` or `loop`:**
- `while cond { body }` is semantically identical to `for _ in while_iter(cond) { body }`.
- `loop { body }` is semantically identical to `for _ in repeat() { body }`.
- Removing them eliminates the "which loop form should I use?" decision for AI agents.
- The iterator abstraction is powerful enough to express all repetition patterns.

*Note: This is the most controversial simplification. If validation in P4 shows that `while` is needed for ergonomics, it can be added as a sugar for `for _ in while_iter(cond)`. But the initial design tests the principle.*

### Early Return with `?`

```
let user = db.find(id)?;   // propagate Err
```

**Rules:**
- `?` works on `Result<T, E>` and `Option<T>`.
- On `Ok(v)` / `Some(v)`, unwraps the value.
- On `Err(e)` / `None`, returns from the enclosing function immediately.
- The enclosing function's return type must be compatible (e.g., `Result<_, E>` where the error types match).

---

## Variable Binding

```
let <name>: <type> = <expr>;      // explicit type (required at public boundaries)
let <name> = <expr>;              // inferred type (allowed inside functions)
let mut <name> = <expr>;          // mutable binding
const <name>: <type> = <expr>;    // compile-time constant
```

**Rules:**
- `let` creates an immutable binding. `let mut` creates a mutable one.
- Shadowing is allowed: `let x = 1; let x = x + 1;`
- All `const` values must be computable at compile time.

---

## Error Handling

Bee has no exceptions. Error handling uses `Result<T, E>` and `Option<T>`.

**Constructing errors:**

```
fn find_user(db: &Database, id: u64) -> Result<User, UserError> {
    match db.get(id) {
        Some(user) => Ok(user),
        None => Err(UserError::NotFound(id)),
    }
}
```

**Propagating errors:**

```
fn process(db: &Database, id: u64) -> Result<String, UserError> {
    let user = find_user(db, id)?;
    Ok(user.name)
}
```

**Explicit handling:**

```
match result {
    Ok(value) => { /* use value */ },
    Err(error) => { /* handle error */ },
}
```

**Rules:**
- `Result` and `Option` must be explicitly consumed. The compiler rejects code that creates a `Result` or `Option` without handling it (binding, matching, or propagating with `?`).
- No `unwrap()` in non-test code. The compiler warns on `unwrap()` outside `#[test]` blocks.
- No `try` / `catch` / `throw`.

---

## Ownership and Borrowing

```
fn take_ownership(value: String) {
    // value is moved here, caller no longer has it
}

fn borrow_value(value: &String) {
    // value is borrowed (read-only)
}

fn borrow_mut(value: &mut String) {
    // value is mutably borrowed (read-write, exclusive)
}
```

**Rules (formal spec in `docs/specs/borrow-model.md`):**
- Every value has exactly one owner.
- Any number of immutable borrows (`&T`) can exist simultaneously.
- At most one mutable borrow (`&mut T`) can exist at a time.
- A mutable borrow and any immutable borrows cannot coexist.
- Borrow checking is local to function bodies. Public function signatures use explicit lifetime annotations where needed.

---

## Contracts

Full contract system specification in `docs/specs/contract-system.md`.

**Expression boundary (summary):**
- Contracts may contain: comparisons, arithmetic, field access, method calls on `self` or parameters, `&&`, `||`, `!`.
- Contracts may NOT contain: calls to functions with `effects io`, allocation, recursion, global mutable state access.
- This restriction ensures contracts are side-effect-free and statically analyzable.
- Violation of these rules is a compile error.

---

## Effects

Full effect system specification in `docs/specs/effect-system.md`.

**Declared effects (initial set):**
- `pure` — no side effects, no IO, no allocation (beyond stack). Deterministic.
- `io` — performs IO operations.
- `allocates` — performs heap allocation.
- `may_panic` — may panic (non-recoverable abort).

**Rules (summary):**
- Effects are inferred from function body. If a function calls `io` functions, it inherits `io`.
- Explicit `effects` declaration overrides inference. Mismatch is a compile error.
- `pure` functions can only call other `pure` functions.
- Effects propagate upward: calling an `io` function makes the caller `io` unless already declared.

---

## Testing

```
#[test]
fn test_divide_success() {
    assert divide(10.0, 2.0) == 5.0
}

#[test]
fn test_divide_by_zero() {
    match divide(10.0, 0.0) {
        Err(_) => {},  // expected
        Ok(v) => panic("expected error, got {}", v),
    }
}

#[perf_budget(max_ms=0.01)]
fn test_divide_speed() {
    divide(10.0, 3.0)
}
```

**Auto-generated test skeletons from contracts:**

The compiler generates a test skeleton for every public function with contracts:

```
// For fn divide(a: f64, b: f64) -> f64 requires b != 0.0
// Compiler generates:
#[test(auto)]
fn test_divide_contract_requires() {
    // Test boundary: b == 0.0 (requires violation)
    // Test boundary: b near 0.0 (edge case)
    // Test normal: b > 0.0
    // Test normal: b < 0.0
}
```

The AI agent or human fills in the assertions. The compiler identifies uncovered contract boundaries.

---

## Visibility

```
pub fn function() { }        // public — visible to all modules
fn function() { }            // private — visible only within this module
pub struct User { }          // public struct
pub enum Error { }           // public enum
```

**Rules:**
- Default is private.
- `pub` makes an item visible to importing modules.
- No `pub(crate)` or `pub(super)` in the initial design. Two-level visibility only: public or private.

---

## Grammar Sketch (Pseudo-BNF)

```
module       ::= module_header module_body
module_header ::= 'module' IDENT use_stmt* export_stmt* invariant_decl* change_note*
module_body   ::= item*

use_stmt      ::= 'use' path ('as' IDENT)?
export_stmt   ::= 'export' export_item (',' export_item)*
path          ::= IDENT ('::' IDENT)*

item          ::= fn_def | struct_def | enum_def | trait_def | impl_def | const_def

fn_def        ::= 'fn' IDENT '(' params ')' ('->' type)? contract_clause* effect_clause? block
params        ::= (param (',' param)*)?
param         ::= ('pub'? 'mut'? IDENT ':' type) | 'self' | '&self' | '&mut self'

contract_clause ::= 'requires' expr | 'ensures' expr
effect_clause   ::= 'effects' effect (',' effect)*
effect           ::= 'pure' | 'io' | 'allocates' | 'may_panic'

struct_def   ::= 'struct' IDENT '{' field_list '}' invariant_decl*
field_list   ::= (field (',' field)*)?
field        ::= ('pub'? IDENT ':' type ('where' expr)?)

enum_def     ::= 'enum' IDENT '{' variant_list '}'
variant_list ::= (variant (',' variant)*)?
variant      ::= IDENT ('(' type_list ')')?

trait_def    ::= 'trait' IDENT '{' trait_fn* '}'
trait_fn     ::= 'fn' IDENT '(' params ')' ('->' type)? contract_clause* effect_clause?
impl_def     ::= 'impl' IDENT 'for' type '{' fn_def* '}'

block        ::= '{' stmt* expr? '}'
stmt         ::= let_stmt | expr_stmt | for_stmt | if_stmt | match_stmt | return_stmt | break_stmt | continue_stmt
let_stmt     ::= 'let' ('mut'? IDENT (':' type)?) '=' expr ';'

if_stmt      ::= 'if' expr block ('else' 'if' expr block)* ('else' block)?
match_stmt   ::= 'match' expr '{' match_arm (',' match_arm)* '}'
match_arm    ::= pattern ('if' expr)? '=>' (expr | block)
for_stmt     ::= IDENT ':'? 'for' pattern 'in' expr block

return_stmt  ::= 'return' expr? ';'
break_stmt   ::= 'break' IDENT? expr? ';'
continue_stmt ::= 'continue' IDENT? ';'

type         ::= IDENT | type '::' IDENT | '(' type_list ')' | '&' type | '&mut' type | type '<' type_list '>'
type_list    ::= (type (',' type)*)?

expr         ::= literal | IDENT | expr '.' IDENT | expr '(' arg_list ')' | expr op expr | unary_op expr | block | if_stmt | match_stmt | expr '?' | '(' expr ')'
arg_list     ::= (expr (',' expr)*)?
literal      ::= INT | FLOAT | STRING | BOOL
op           ::= '+' | '-' | '*' | '/' | '==' | '!=' | '<' | '>' | '<=' | '>=' | '&&' | '||'
unary_op     ::= '!' | '-' | '&'
pattern      ::= '_' | IDENT | IDENT '(' pattern_list ')' | literal | pattern 'if' expr
pattern_list ::= (pattern (',' pattern)*)?

invariant_decl ::= 'invariant' IDENT ':' expr
change_note    ::= '//' 'changed' DATE ':' TEXT

const_def    ::= 'const' IDENT ':' type '=' expr ';'
```

---

## Open Design Questions

1. **For vs while.** Removing `while` is the strongest test of "one canonical form". If P4 validation shows this is a persistent friction point, add `while` as sugar.
2. **Enum variant fields named or positional.** Current draft uses positional. Named fields in variants (like Rust) can be added.
3. **Generic constraints syntax.** `fn foo<T: Hashable>(...)` or `fn foo<T>(...) where T: Hashable`? Both express the same intent — pick one.
4. **Async syntax.** Deferred to P4. Likely `async fn` with `await` keyword.
5. **Macro syntax.** Deferred to P5. Not needed for P0–P3.
