# Contributing Policy

## Branch model

| Branch | Purpose |
|---|---|
| `main` | Stable releases — tagged and published to npm |
| `develop` | Integration branch — all PRs target this branch |
| `feat/*` | New features |
| `fix/*` | Bug fixes |
| `chore/*` | Maintenance (deps, build, docs) |

Create branches from `develop`. Open PRs against `develop`. Only the maintainer merges `develop` → `main` for a release.

## Pull request requirements

- All PRs must pass `tsc --noEmit` before merge.
- All PRs must pass `npm test` (once a test suite exists — see [issue](https://github.com/kozen-labs/etl-mk/issues)).
- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`.
- PR description must state what changed and why. Link the related issue if one exists.

## Code standards

- Language: TypeScript, strict mode.
- OOP first; composition over inheritance; no class hierarchy deeper than two levels.
- Dependency injection through the Kozen IoC container — never `new ServiceClass()` inside business logic.
- JSDoc on all public classes and methods: one line, WHY not WHAT, no usage examples in comments (put examples in `src/docs/etl-mk.txt`).
- No hardcoded secrets, connection strings, or environment-specific values in source.

## Environment variable naming

All module-specific variables use the prefix `KOZEN_ETL_` followed by the pipeline prefix:

```
KOZEN_ETL_MK_*   MongoDB → Kafka pipeline
KOZEN_ETL_KM_*   Kafka → MongoDB pipeline
KOZEN_ETL_*      Shared / common
```

## Publishing

1. Bump version with `npm version patch|minor|major`.
2. Run `npm run build` and `npm pack --dry-run` to verify `dist/docs/etl-mk.txt` is included and `src/` is not.
3. Merge `develop` → `main` and push the version tag.
4. `npm publish` from a clean `main` checkout.
