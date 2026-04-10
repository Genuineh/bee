# Bee

**Bee** is a programming language where the harness is built into the language.

The compiler is not a gatekeeper that rejects bad code. It is a collaborative guide that helps AI agents write correct code, understand consequences of changes, and self-correct with ranked suggestions.

## Why Bee?

Current AI programming harnesses operate at the tool layer — linters, error parsers, context managers — patching over languages designed for human hands. Bee builds the harness into the language itself:

- **Quality through constraint.** One canonical way to express each intent. Contracts on every public API. Effects as part of function signatures. Errors are unignorable.
- **Compiler as guide.** Structured guidance for every error: what is wrong, why it matters, and what to do next — ranked by confidence. Impact analysis before changes. Context provisioning when entering unfamiliar code.
- **Testing as a language primitive.** Contract-based test generation. Coverage as compiler output. Performance budgets as declarations.
- **Context as language.** Module headers carry complete context. Call graphs and dependency graphs are standard compiler output.

## Project Status

**Phase: P0 — Language Design** (active)

See [docs/guide/roadmap.md](docs/guide/roadmap.md) for the full six-phase plan.

## Documentation

| Document | Description |
|----------|-------------|
| [docs/TODO.md](docs/TODO.md) | Current work and priority order |
| [docs/guide/roadmap.md](docs/guide/roadmap.md) | Six-phase roadmap with milestones |
| [docs/prds/bee-language.md](docs/prds/bee-language.md) | Product requirements for the Bee language |
| [docs/whitepapers/bee-vision.md](docs/whitepapers/bee-vision.md) | Vision, rationale, and design philosophy |
| [docs/specs/compiler-architecture.md](docs/specs/compiler-architecture.md) | Compiler pipeline, Guidance Engine, and contract system |
| [docs/specs/workspace-structure.md](docs/specs/workspace-structure.md) | Cargo workspace and crate layout |
| [docs/decisions/risk-mitigation.md](docs/decisions/risk-mitigation.md) | Top risk items and mitigation strategies |

## Planned Crate Layout

```
crates/
├── bee-lexer/           # Lexer
├── bee-parser/          # Parser + AST
├── bee-hir/             # HIR definitions + lowering
├── bee-ty/              # Type system + contracts + effects + borrow checking
├── bee-guidance/        # Guidance Engine (impact analysis, fix suggestions, context)
├── bee-mir/             # MIR with coverage instrumentation
├── bee-codegen-wasm/    # WASM backend
├── bee-codegen-llvm/    # LLVM / Cranelift backend
├── bee-ts-gen/          # TypeScript binding generator
├── bee-runtime/         # Async runtime + GC
├── bee-std/             # Standard library
├── bee-lsp/             # LSP server (with impact analysis + context provisioning)
└── bee-cli/             # CLI entry point (bee build / test / fmt)
```

## License

See [LICENSE](LICENSE).
