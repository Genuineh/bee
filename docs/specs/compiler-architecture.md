---
status: active
owner: bee-core
created: 2026-03-31
updated: 2026-04-09
version: 2.0
---

# Compiler Architecture Specification

## Overview

The Bee compiler is a multi-stage pipeline organised as independent Rust crates. Each stage has a well-defined input, output, and contract. Stages communicate through typed intermediate representations — never raw strings or unstructured data.

The pipeline includes a **Guidance Engine** as a first-class stage. This engine consumes the results of type checking, contract validation, and borrow checking to produce structured guidance: fix suggestions, impact analysis, debugging paths, and context information for AI agents.

## Pipeline Layers

```
Source (.bee)
    │
    ▼
┌──────────────────────────────┐
│  1. Lexer  (bee-lexer)       │  Tokens with spans
└──────────────────────────────┘
    │
    ▼
┌──────────────────────────────┐
│  2. Parser (bee-parser)      │  Concrete Syntax Tree → AST
└──────────────────────────────┘
    │
    ▼
┌──────────────────────────────┐
│  3. HIR Lowering (bee-hir)   │  Desugared, name-resolved HIR
└──────────────────────────────┘
    │
    ▼
┌──────────────────────────────┐
│  4. Type System (bee-ty)     │  Typed HIR + trait resolution
│     Contract Validation      │  Contract checking (static + runtime)
│     Borrow Checking          │  Ownership/borrow validation
│     Effect Checking          │  Effect annotation validation
└──────────────────────────────┘
    │
    ▼
┌──────────────────────────────┐
│  5. MIR (bee-mir)            │  Control-flow graph, optimisation
└──────────────────────────────┘
    │
    ├───────────────┬───────────────┐
    ▼               ▼               ▼
┌─────────┐  ┌───────────┐  ┌───────────┐
│  WASM   │  │  Native   │  │  TS Gen   │
│ Backend │  │  Backend  │  │ (.d.ts)   │
└─────────┘  └───────────┘  └───────────┘

┌──────────────────────────────────────────────────────┐
│  Guidance Engine (bee-guidance)                      │
│  Consumes results from stages 3-5 to produce:        │
│  - Ranked fix suggestions                            │
│  - Impact analysis for proposed changes              │
│  - Debugging guides for complex errors               │
│  - Context provisioning (callers, callees, types)    │
│  - Coverage reports and test gap analysis            │
│  - Contract-derived test skeletons                   │
└──────────────────────────────────────────────────────┘
```

The Guidance Engine is not a sequential stage in the compilation pipeline. It is a cross-cutting service that consumes typed intermediate representations from stages 3–5 and produces structured output for AI agents. It operates in two modes:

- **Inline mode**: during normal compilation, enriches every diagnostic with guidance.
- **Query mode**: answers standalone queries such as impact analysis for a proposed change, or context provisioning for a function the AI agent is about to modify.

## Stage Contracts

### Stage 1: Lexer (`bee-lexer`)

- **Input**: UTF-8 source text.
- **Output**: `Vec<Token>` where each `Token` carries a `TokenKind`, byte span, and line/column.
- **Guarantees**: Every byte of source is accounted for. Invalid characters produce `TokenKind::Error` with a diagnostic, not a panic.
- **Crate boundary**: Exposes `fn lex(source: &str) -> LexResult` and the `Token` / `TokenKind` types.

### Stage 2: Parser (`bee-parser`)

- **Input**: Token stream from lexer.
- **Output**: Abstract Syntax Tree (`ast::Module`).
- **Guarantees**: Produces a valid AST or a list of structured parse errors. Recovery-based parsing: the parser continues after an error to report as many diagnostics as possible in a single pass.
- **Crate boundary**: Exposes `fn parse(tokens: &[Token]) -> ParseResult<ast::Module>`.
- **Dependencies**: `bee-lexer`.

### Stage 3: HIR Lowering (`bee-hir`)

- **Input**: AST from parser.
- **Output**: High-level Intermediate Representation with:
  - Name resolution completed.
  - Macros expanded.
  - Syntactic sugar desugared (e.g., `for` loops → iterator calls).
  - Import resolution completed.
- **Crate boundary**: Exposes `fn lower(module: &ast::Module) -> HirResult<hir::Module>`.
- **Dependencies**: `bee-parser`.

### Stage 4: Type System, Contracts & Borrow Checking (`bee-ty`)

- **Input**: HIR module.
- **Output**: Typed HIR with:
  - Every expression annotated with a concrete type.
  - Trait constraints resolved.
  - Borrow / ownership validity confirmed.
  - Contracts validated (statically where possible, runtime assertion plan otherwise).
  - Effect declarations validated against function bodies.
- **Type inference scope**: Local to function bodies. Public function signatures require explicit annotations (compiler-enforced).
- **Contract checking**: Preconditions are checked at call sites. Postconditions are checked at return sites. Invariants are checked at struct construction and mutation. Effect violations (e.g., IO in a `pure` function) are compile errors.
- **Crate boundary**: Exposes `fn check(module: &hir::Module) -> TyResult<typed::Module>`.
- **Dependencies**: `bee-hir`.

### Stage 5: MIR (`bee-mir`)

- **Input**: Typed HIR.
- **Output**: Mid-level IR as a control-flow graph. Optimisations applied:
  - Dead code elimination.
  - Constant folding.
  - Inlining (conservative, correctness-preserving).
  - Monomorphisation of generics.
- **Coverage instrumentation**: MIR inserts branch and path tracking nodes for coverage reporting.
- **Crate boundary**: Exposes `fn lower_to_mir(module: &typed::Module) -> MirResult<mir::Program>`.
- **Dependencies**: `bee-ty`.

### Stage 6a: WASM Backend (`bee-codegen-wasm`)

- **Input**: MIR program.
- **Output**: `.wasm` binary compatible with wasm-bindgen conventions.
- **Target**: wasm32-unknown-unknown.
- **Crate boundary**: Exposes `fn emit_wasm(program: &mir::Program) -> CodegenResult<Vec<u8>>`.
- **Dependencies**: `bee-mir`.

### Stage 6b: Native Backend (`bee-codegen-llvm`)

- **Input**: MIR program.
- **Output**: Native object file or executable via LLVM or Cranelift.
- **Crate boundary**: Exposes `fn emit_native(program: &mir::Program, target: Target) -> CodegenResult<Vec<u8>>`.
- **Dependencies**: `bee-mir`, LLVM/Cranelift bindings.

### Stage 6c: TypeScript Binding Generator (`bee-ts-gen`)

- **Input**: Typed HIR (public API surface only).
- **Output**: `.d.ts` file with TypeScript type definitions matching the WASM export surface. Contract information is included as JSDoc annotations.
- **Crate boundary**: Exposes `fn emit_ts_defs(module: &typed::Module) -> String`.
- **Dependencies**: `bee-ty`.

### Cross-Cutting: Guidance Engine (`bee-guidance`)

- **Input**: Typed HIR, MIR, diagnostics from all stages, optional proposed change.
- **Output**: Structured guidance responses (see Guidance Protocol below).
- **Modes**:
  - **Inline**: enriches compilation diagnostics with guidance.
  - **Query — Impact Analysis**: given a proposed change, reports affected functions, broken tests, risk-ranked review points.
  - **Query — Context Provisioning**: given a function or module, reports callers, callees, related types, invariants, and recent change history.
  - **Query — Debugging Guide**: given an error, produces a step-by-step debugging path with fix strategies.
  - **Query — Test Generation**: generates test skeletons from contracts, reports coverage gaps.
- **Crate boundary**: Exposes `fn enrich(diagnostics: &[Diagnostic], hir: &typed::Module) -> Vec<GuidedDiagnostic>` and query functions for each mode.
- **Dependencies**: `bee-ty`, `bee-mir`, `bee-hir`.

## Diagnostic and Guidance Protocol

### Base Diagnostic

All stages emit diagnostics as structured data:

```rust
pub struct Diagnostic {
    pub severity: Severity,     // Error, Warning, Info, Hint
    pub code: DiagnosticCode,   // Stable, versioned error code
    pub message: String,        // Human-readable summary
    pub span: Span,             // Source location
    pub labels: Vec<Label>,     // Additional annotated spans
}
```

### Guided Diagnostic

The Guidance Engine enriches diagnostics with context and actionable suggestions:

```rust
pub struct GuidedDiagnostic {
    pub diagnostic: Diagnostic,
    pub context: DiagnosticContext,
    pub guidance: Vec<GuidanceSuggestion>,
}

pub struct DiagnosticContext {
    pub affected_functions: Vec<Span>,    // Functions affected by this issue
    pub affected_tests: Vec<Span>,        // Tests that would fail
    pub related_types: Vec<TypeId>,       // Types involved
    pub module_invariants: Vec<Invariant>,// Relevant invariants
}

pub struct GuidanceSuggestion {
    pub action: SuggestionAction,         // Convert, Refactor, AddMatch, ChangeSignature, ...
    pub description: String,              // Human-readable explanation
    pub code_replacement: Option<Fix>,    // Machine-applicable code fix
    pub confidence: Confidence,           // High, Medium, Low
    pub trade_offs: Vec<String>,          // What this suggestion costs
}
```

### Impact Analysis Response

```rust
pub struct ImpactAnalysis {
    pub proposed_change: ProposedChange,
    pub affected_functions: Vec<ImpactedFunction>,
    pub affected_tests: Vec<ImpactedTest>,
    pub suggested_review_points: Vec<ReviewPoint>,
    pub risk_summary: RiskSummary,
}

pub struct ImpactedFunction {
    pub name: String,
    pub location: Span,
    pub risk: Risk,                       // High, Medium, Low
    pub reason: String,                   // Why this function is affected
}

pub struct ReviewPoint {
    pub location: Span,
    pub description: String,
    pub risk: Risk,
}
```

### Context Provisioning Response

```rust
pub struct FunctionContext {
    pub function_name: String,
    pub callers: Vec<CallSite>,           // Where this function is called
    pub callees: Vec<CallSite>,           // What this function calls
    pub related_types: Vec<TypeInfo>,     // Types used in signature and body
    pub in_scope_invariants: Vec<Invariant>,
    pub effects: Vec<Effect>,             // Declared effects
    pub contract: Option<Contract>,       // Preconditions, postconditions
}
```

Diagnostics and guidance are serialised to JSON for AI agent consumption. The schema is versioned — changes to `DiagnosticCode` variants, `GuidanceSuggestion` structure, or `ImpactAnalysis` fields are treated as breaking changes.

## Cross-Cutting Concerns

### Span Tracking

Every IR node in every stage carries a `Span` back to the original source. This ensures that diagnostics, LSP hover information, guidance context, and debugger source maps can always point to the exact source location, regardless of how many lowering passes have occurred.

### Incremental Compilation

The crate boundaries are designed to support future incremental compilation:
- Lexer and parser operate per-file.
- HIR lowering is per-module.
- Type checking is per-function with cached trait resolution.
- MIR and code generation are per-program but can be parallelised per-function.
- Guidance queries can operate on cached intermediate results.

### Query Architecture

Long-term, the compiler should adopt a demand-driven (query-based) architecture similar to rustc/salsa. Each stage becomes a set of queries with memoised results. The Guidance Engine benefits directly from this architecture — impact analysis and context provisioning are naturally query-based operations.

### Separate Compilation

Modules compile independently using only interface files (signatures + contracts). Implementation details are hidden from downstream modules. This is both a compilation performance strategy and a quality strategy — AI agents cannot accidentally depend on implementation details.

## Contract System Design

### Syntax (P0 decision)

Contracts are declared as part of function signatures:

```
fn divide(a: f64, b: f64) -> f64
    requires b != 0.0
    ensures result * b == a
    effects pure
{
    a / b
}
```

### Invariants on structs:

```
struct User {
    age: u8  where age <= 150,
    name: String  where name.len() > 0,
}
invariant User: age >= 0 && name.len() > 0
```

### Effect declarations:

```
fn read_file(path: String) -> String
    effects io, may_panic
{
    // ...
}
```

### Checking strategy

- **Static**: The compiler proves or disproves simple contracts at compile time (e.g., `b != 0.0` when `b` is a literal).
- **Runtime**: For contracts that cannot be proven statically, the compiler inserts assertion checks. Failed assertions produce structured diagnostics.
- **Test generation**: Preconditions define the input domain. The compiler generates test cases that exercise boundary conditions of each precondition.

## Phase Mapping

| Crate | Phase | Priority |
|-------|-------|----------|
| `bee-lexer` | P1 | High |
| `bee-parser` | P1 | High |
| `bee-hir` | P2 | High |
| `bee-ty` | P2 | High |
| `bee-guidance` | P2 | High |
| `bee-mir` | P2/P3 | High |
| `bee-codegen-wasm` | P3 | High |
| `bee-codegen-llvm` | P3 | Medium |
| `bee-ts-gen` | P3 | High |
| `bee-runtime` | P4 | Medium |
| `bee-std` | P4 | Medium |
| `bee-lsp` | P5 | Medium |
| `bee-cli` | P5 | Medium |
