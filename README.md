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

### Vision and Strategy

| Document | Description |
|----------|-------------|
| [docs/whitepapers/bee-vision.md](docs/whitepapers/bee-vision.md) | Vision, rationale, and design philosophy |
| [docs/whitepapers/competitive-analysis.md](docs/whitepapers/competitive-analysis.md) | Competitive analysis, WASM justification, adoption strategy, training data plan |
| [docs/prds/bee-language.md](docs/prds/bee-language.md) | Product requirements, success metrics, and benchmark methodology |

### Language Specifications

| Document | Description |
|----------|-------------|
| [docs/specs/language-syntax-draft.md](docs/specs/language-syntax-draft.md) | Syntax draft with pseudo-BNF — one canonical form per intent |
| [docs/specs/guidance-engine.md](docs/specs/guidance-engine.md) | Guidance Engine design: confidence model, error pattern catalog, impact analysis |
| [docs/specs/contract-system.md](docs/specs/contract-system.md) | Contract system: expression boundary, checking strategy, decidability, test generation |
| [docs/specs/effect-system.md](docs/specs/effect-system.md) | Effect system: inference rules, contagion rules, polymorphism |
| [docs/specs/borrow-model.md](docs/specs/borrow-model.md) | Borrow checker: formal rules, lifetime scope, unsafe escape hatches, comparison with Rust |
| [docs/specs/compiler-architecture.md](docs/specs/compiler-architecture.md) | Compiler pipeline, crate contracts, diagnostic protocol |
| [docs/specs/workspace-structure.md](docs/specs/workspace-structure.md) | Cargo workspace and crate layout |

### Planning

| Document | Description |
|----------|-------------|
| [docs/TODO.md](docs/TODO.md) | Current work and priority order |
| [docs/guide/roadmap.md](docs/guide/roadmap.md) | Six-phase roadmap with go/no-go gates and adoption milestones |
| [docs/decisions/risk-mitigation.md](docs/decisions/risk-mitigation.md) | Nine risk items with mitigation strategies |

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
