---
status: active
owner: bee-core
created: 2026-03-31
updated: 2026-04-09
version: 3.0
---

# Cargo Workspace Structure

## Layout

```
bee/
├── Cargo.toml                  # Workspace root
├── crates/
│   ├── bee-lexer/              # P1: Lexer
│   ├── bee-parser/             # P1: Parser + AST
│   ├── bee-hir/                # P2: HIR definitions + lowering
│   ├── bee-ty/                 # P2: Type system + contracts + effects + borrow checking
│   ├── bee-guidance/           # P2: Guidance Engine (impact analysis, fix suggestions, context)
│   ├── bee-mir/                # P2/P3: Mid-level IR + coverage instrumentation
│   ├── bee-codegen-wasm/       # P3: WASM backend
│   ├── bee-codegen-llvm/       # P3: LLVM / Cranelift backend
│   ├── bee-ts-gen/             # P3: TypeScript binding generator
│   ├── bee-runtime/            # P4: Async runtime + optional GC
│   ├── bee-std/                # P4: Standard library (written in Bee)
│   ├── bee-lsp/                # P5: LSP server
│   └── bee-cli/                # P5: CLI entry point
├── tests/
│   ├── compile-tests/          # End-to-end compilation test cases
│   ├── wasm-tests/             # WASM runtime integration tests
│   └── bqb/                    # Bee Quality Benchmark (30 tasks, 6 categories)
├── examples/                   # Canonical corpus of idiomatic Bee programs
├── docs/                       # Project documentation
├── skills/                     # AI operating guides
├── README.md
├── AGENTS.md
├── CLAUDE.md
├── CHANGELOG.md
└── LICENSE
```

## Workspace Cargo.toml

```toml
[workspace]
members = ["crates/*"]
resolver = "2"

[workspace.package]
version = "0.1.0"
edition = "2024"
license = "MIT"
repository = "https://github.com/user/bee"

[workspace.dependencies]
# Serialization
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"

# Error handling
thiserror = "2"
miette = { version = "7", features = ["fancy"] }

# CLI
clap = { version = "4", features = ["derive"] }

# Testing
insta = { version = "1.39", features = ["yaml"] }

# Logging / tracing
tracing = "0.1"
tracing-subscriber = { version = "0.3", features = ["env-filter"] }

# Schemas / validation
schemars = "0.8"
```

## Crate Dependency Graph

```
bee-cli ──┬── bee-codegen-wasm ── bee-mir ── bee-ty ── bee-hir ── bee-parser ── bee-lexer
          ├── bee-codegen-llvm ── bee-mir
          ├── bee-ts-gen ── bee-ty
          ├── bee-guidance ── bee-ty ── bee-hir ── bee-mir
          └── bee-lsp ── bee-ty ── bee-guidance
```

All arrows point left-to-right (downstream depends on upstream). No circular dependencies.

## Crate Responsibilities

| Crate | Responsibility | Key Types |
|-------|---------------|-----------|
| `bee-lexer` | Tokenisation | `Token`, `TokenKind`, `Span` |
| `bee-parser` | Parsing, AST construction | `ast::Module`, `ast::Expr`, `ast::Stmt` |
| `bee-hir` | Name resolution, desugaring, macro expansion | `hir::Module`, `hir::Def` |
| `bee-ty` | Type inference, trait resolution, borrow checking, contract validation, effect checking | `typed::Module`, `Type`, `Constraint`, `Contract`, `Effect` |
| `bee-guidance` | Guidance Engine: diagnostic enrichment, impact analysis, context provisioning, debugging guides, test generation | `GuidedDiagnostic`, `ImpactAnalysis`, `FunctionContext` |
| `bee-mir` | CFG construction, coverage instrumentation, optimisation passes | `mir::Program`, `mir::BasicBlock` |
| `bee-codegen-wasm` | WASM binary emission | `WasmModule` |
| `bee-codegen-llvm` | Native code emission | target-specific objects |
| `bee-ts-gen` | `.d.ts` generation from typed API surface | TypeScript AST fragment |
| `bee-runtime` | Async executor, GC, JS interop | runtime support library |
| `bee-std` | Core types, collections, I/O | Bee source (compiled by the compiler) |
| `bee-lsp` | Language Server Protocol implementation | LSP types |
| `bee-cli` | CLI interface (`bee build`, `bee test`, `bee fmt`) | command dispatch |

## Shared Convention

- Workspace dependencies are declared in the root `Cargo.toml` and inherited with `{ workspace = true }`.
- Each crate has its own `README.md` with usage examples.
- Unit tests live next to source (`#[cfg(test)] mod tests`).
- Integration tests live in each crate's `tests/` directory.
- Snapshot tests use `insta` for AST and IR output verification.

## Phase-to-Crate Mapping

| Phase | Crates Created | Depends On |
|-------|----------------|------------|
| P1 | `bee-lexer`, `bee-parser` | — |
| P2 | `bee-hir`, `bee-ty`, `bee-guidance`, `bee-mir` | P1 crates |
| P3 | `bee-codegen-wasm`, `bee-codegen-llvm`, `bee-ts-gen` | P2 crates |
| P4 | `bee-runtime`, `bee-std` | P3 crates |
| P5 | `bee-lsp`, `bee-cli` | P2+ crates |

## Build Commands

```bash
# Format all crates
cargo fmt --all

# Build entire workspace
cargo build

# Run all tests
cargo test

# Run specific crate tests
cargo test -p bee-lexer

# Run guidance protocol conformance tests
cargo test -p bee-guidance

# Run the Bee Quality Benchmark
cargo test -p bee-cli --test bqb

# Check without building
cargo check --workspace
```

## Specification Documents

Each crate has a corresponding specification that defines its contracts before implementation begins:

| Spec | Crates it governs |
|------|-------------------|
| [language-syntax-draft.md](language-syntax-draft.md) | `bee-lexer`, `bee-parser` |
| [guidance-engine.md](guidance-engine.md) | `bee-guidance` |
| [contract-system.md](contract-system.md) | `bee-ty` (contract checking) |
| [effect-system.md](effect-system.md) | `bee-ty` (effect checking) |
| [borrow-model.md](borrow-model.md) | `bee-ty` (borrow checking) |
| [compiler-architecture.md](compiler-architecture.md) | All compiler crates |
