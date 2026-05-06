# ⚖️ Kozen Module: ETL MongoDB - Kafka — Disclaimer and Usage Policy

---

## 📦 Open Source Distribution

`@kozen/etl-mk` is distributed under the **Apache License 2.0**. You are free to use,
modify, and distribute this software subject to the terms of that licence. The full licence
text is included in the `LICENSE` file at the root of the repository.

---

## 🎯 Purpose and Vision

Kozen ETL MongoDB - Kafka aims to eliminate the infrastructure boilerplate that engineers
write repeatedly when connecting MongoDB change streams to Kafka topics, or Kafka messages
to MongoDB collections. The module provides a stable, tested, IoC-native integration layer
so teams can focus on business logic instead of plumbing.

---

## 🌟 Officially Maintained Modules

The following modules are maintained under the Kozen ecosystem:

| Module | Description |
|---|---|
| [`@kozen/engine`](https://github.com/kozen-labs/engine) | Kozen Task Execution Framework: CLI, MCP, IoC container |
| [`@kozen/trigger`](https://github.com/kozen-labs/trigger) | Self-hosted MongoDB change stream triggers |
| [`@kozen/secret`](https://github.com/kozen-labs/secret) | AWS + MongoDB CSFLE secret management |
| [`@kozen/iam-rectification`](https://github.com/kozen-labs/iam-rectification) | MongoDB IAM role and permission validation |
| [`@kozen/etl-mk`](https://github.com/kozen-labs/etl-mk) | Bi-directional MongoDB ↔ Kafka ETL pipeline |

---

## 🤝 Contributions

Contributions are welcome. Please read the branch model and pull request requirements below
before opening a PR. All contributions must follow the code standards described on this page.

### Branch model

| Branch | Purpose |
|---|---|
| `main` | Stable releases; tagged and published to npm |
| `develop` | Integration branch; all PRs target this branch |
| `feat/*` | New features |
| `fix/*` | Bug fixes |
| `chore/*` | Maintenance (deps, build, docs) |

Create branches from `develop`. Open PRs against `develop`. Only the maintainer merges
`develop` → `main` for a release.

### Pull request requirements

- All PRs must pass `tsc --noEmit` before merge.
- All PRs must pass `npm test` (once a test suite exists).
- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/):
  `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`.
- PR description must state what changed and why. Link the related issue if one exists.

### Code standards

- Language: TypeScript, strict mode.
- OOP first; composition over inheritance; no class hierarchy deeper than two levels.
- Dependency injection through the Kozen IoC container. Never use `new ServiceClass()` inside
  business logic.
- JSDoc on all public classes and methods: one line, WHY not WHAT, no usage examples in
  JSDoc comments (put examples in `src/docs/etl-mk.txt`).
- No hardcoded secrets, connection strings, or environment-specific values in source.

### Environment variable naming

All module-specific variables use the `KOZEN_ETL_` prefix followed by the pipeline direction:

```
KOZEN_ETL_MK_*   MongoDB → Kafka pipeline
KOZEN_ETL_KM_*   Kafka → MongoDB pipeline
KOZEN_ETL_*      Shared / common
```

### Publishing checklist

1. Bump version: `npm version patch|minor|major`
2. Build and verify: `npm run build && npm pack --dry-run`
   Confirm `dist/docs/etl-mk.txt` and `cfg/` are included; `src/` is not.
3. Merge `develop` → `main`, push the version tag.
4. `npm publish` from a clean `main` checkout.

---

## ⚠️ Liability Disclaimer

This software is provided "as is", without warranty of any kind, express or implied,
including but not limited to warranties of merchantability, fitness for a particular
purpose, and non-infringement. In no event shall the authors or copyright holders be
liable for any claim, damages, or other liability arising from the use of this software.

Use of this module in production environments is at the user's own risk. The authors
recommend thorough testing in non-production environments before deployment.

---

## 📚 Final Notes

- **Issues:** [github.com/kozen-labs/etl-mk/issues](https://github.com/kozen-labs/etl-mk/issues)
- **Repository:** [github.com/kozen-labs/etl-mk](https://github.com/kozen-labs/etl-mk)
- **npm:** [npmjs.com/package/@kozen/etl-mk](https://www.npmjs.com/package/@kozen/etl-mk)

---

← Previous: [Agentic Mode](https://github.com/kozen-labs/etl-mk/wiki/Agentic) | Next: — →
