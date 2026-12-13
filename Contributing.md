# Contributing

Contributions follow the rules below. Significant decisions are recorded as
[Architecture Decision Records](Architecture-Decision-Records).

## Basics

- **English** is the project language for code, comments, docs, commit messages and texts of the tools
  ([ADR 0002](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0002-english-project-language.md)).
  User-facing texts of the runtime go through i18n keys.
- Changes are made on feature branches and merged into `main` after review. No direct commits to `main` or
  `release/*`.
- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `chore:`,
  `docs:`, `test:`, ...). One logical change per commit.
- Never bypass hooks or CI (`--no-verify`, force-push to protected branches).
- Significant decisions get a new ADR in `docs/adr/`, committed with the change it concerns.

## Quality bar

A change is done when `npm run check:full` is green:

- At least 90 % coverage per project or package; hand-written code is never excluded to reach the gate.
- Mutation testing on changed files without unjustified surviving mutants.
- Cyclomatic complexity at most 8 per method or function; an exception needs a written justification at the method.
- Analyzer and lint findings are errors; fix the cause instead of suppressing it.
- Tests check behaviour, cover every branch and every error key.
- Generated code is up to date (`gen:check`) and never edited by hand.

While working, run `npm run check:fast`. Details: [Quality Gates](Quality-Gates).

## License headers

This repository uses a split license (see [Architecture – License split](Architecture#license-split)). Every source
file carries an SPDX license header matching its folder:

| Folder                                    | Header                                     |
| ----------------------------------------- | ------------------------------------------ |
| `src/runtime/`, `src/testing/`, `templates/` | `SPDX-License-Identifier: MIT`          |
| everything else (`src/tools/`, `tools/`, `scripts/`, ...) | `SPDX-License-Identifier: AGPL-3.0-only` |

Examples:

```csharp
// SPDX-License-Identifier: MIT
```

```ts
// SPDX-License-Identifier: AGPL-3.0-only
```

The `spdx check` step of `check:fast` fails on a missing or wrong header.

## Dependencies

- Third-party code is not copied into the repository.
- New dependencies must pass the automated license check
  ([`license-matrix.yml`](https://github.com/aublue/Dynamics365Tools/blob/main/license-matrix.yml)) and the
  vulnerability audit. Pin exact versions.
- MIT parts (runtime, testing, template) must not depend on AGPL code (`ts boundary check`).

## Data and secrets

- No secrets, tokens or passwords in code, configuration, tests, logs or commit messages.
- No personal or production data in fixtures, tests or examples; test data is invented.
- Live tests (`npm run test:live`) read their connection from `D365T_LIVE_*` environment variables and must target a
  development organization only.

## Documentation

- Each package has a `README.md` (packed with the NuGet package).
- `docs/client-api-coverage.md` is generated: edit `docs/client-api-coverage.json` and run `npm run docs:client-api`.
- The agent instructions of the template are checked against the real CLI, scripts, MCP tools, analyzer ids,
  packages and paths; keep them in sync when you change any of these.
