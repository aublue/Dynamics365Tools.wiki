# Quality Gates

Quality is enforced mechanically, not by convention
([ADR 0014](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0014-quality-gates.md),
[ADR 0034](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0034-analyzers-and-lint-rules.md)).

| Gate                  | Threshold / rule                                                                                         |
| --------------------- | -------------------------------------------------------------------------------------------------------- |
| Coverage              | At least 90 % per project or package (Vitest: lines, branches, functions, statements; .NET: line rate)    |
| Mutation testing      | Stryker on changed files; no unjustified surviving mutants                                               |
| Complexity            | Cyclomatic complexity at most 8 (CA1502, [`CodeMetricsConfig.txt`](https://github.com/aublue/Dynamics365Tools/blob/main/CodeMetricsConfig.txt)) |
| Analyzers and lint    | Analyzers at latest-recommended level plus security rules; nullable enabled; ESLint and Prettier         |
| Dependencies          | Vulnerable dependencies fail the build (NuGet audit warnings `NU1900`-`NU1904` as errors; `npm audit`)   |
| Secrets               | gitleaks scan of the full history                                                                        |
| Compliance            | License matrix, SPDX headers, TypeScript boundary                                                        |
| Generated code        | `gen:check`                                                                                              |

## Check pipelines

Both run through [`scripts/check.ts`](https://github.com/aublue/Dynamics365Tools/blob/main/scripts/check.ts), which
uses the step list in
[`tools/repo-checks/src/pipelines.ts`](https://github.com/aublue/Dynamics365Tools/blob/main/tools/repo-checks/src/pipelines.ts).
They print one summary line on success and only the failing step's output on failure; `--json`
(`node scripts/check.ts fast --json`) gives machine-readable results.

### `npm run check:fast`

Use while working.

| # | Step                 | Command                                                 |
| - | -------------------- | ------------------------------------------------------- |
| 1 | format:check         | `npm run format:check` (Prettier)                       |
| 2 | lint                 | `npm run lint` (ESLint)                                 |
| 3 | typecheck            | `npm run typecheck`                                     |
| 4 | ts tests             | `npx vitest run`                                        |
| 5 | dotnet build         | `dotnet build Dynamics365Tools.slnx`                    |
| 6 | gen:check            | `npm run gen:check` (after the build, so the generator is compiled) |
| 7 | dotnet test          | `dotnet test Dynamics365Tools.slnx --no-build`          |
| 8 | license check        | license matrix against all npm and NuGet dependencies   |
| 9 | spdx check           | SPDX header of every tracked file                       |
| 10 | ts boundary check   | MIT TypeScript code (`src/runtime/ts`, `src/testing/ts`, `templates`) does not import or depend on AGPL code |
| 11 | client api coverage | `docs/client-api-coverage.md` matches its JSON source   |

### `npm run check:full`

Must be green before a change is done. Everything in `check:fast`, with these differences:

- `ts tests` becomes **`ts tests + coverage`** (`npm test`, coverage thresholds per package).
- `dotnet test` is replaced by **per-project coverage runs**: every `*.Tests.csproj` below `tests/` and `templates/`
  runs with `--collect:XPlat Code Coverage`, then the **dotnet coverage gate** asserts at least 90 % per project.
- The compliance steps run before the slow coverage and mutation steps, to fail early.
- **`mutate:changed`** runs last (Stryker.NET and StrykerJS on changed files).

### Mutation testing

`npm run mutate:changed` mutates the changed files (`dotnet-stryker` is a local tool; StrykerJS is configured in
[`stryker.config.json`](https://github.com/aublue/Dynamics365Tools/blob/main/stryker.config.json) with the Vitest
runner). Kill every survivor with a better test; only a provably equivalent mutant may be disabled, with a
justification comment. The nightly workflow runs a full mutation run (`MUTATE_BASE` empty).

## CI workflows of the repository

| Workflow      | Trigger                    | Jobs                                                                                                                       |
| ------------- | -------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `ci.yml`      | push, manual               | `check` (`npm run check:full`), `audit` (`npm audit --audit-level=high`, production and all dependencies), `secrets` (gitleaks, pinned and checksum verified, full history), `infra` (`tofu fmt -check`, `tofu init -backend=false`, `tofu validate`) |
| `nightly.yml` | daily 02:00 UTC, manual    | `full` (`check:full` with a full mutation run, then `npm run pack:smoke`), `devcontainer` (build both dev container images and run the toolchain inside) |

All actions are pinned by commit SHA and jobs run with `contents: read`.

## Compliance

- **License matrix** ([`license-matrix.yml`](https://github.com/aublue/Dynamics365Tools/blob/main/license-matrix.yml)):
  a third-party dependency is allowed if its license is listed for the area where it is used (`mit-parts`,
  `agpl-parts`, `dev-only`) and its conditions can be met. A license that is not listed fails the check.
  Build-time tooling dependencies are dev-only
  ([ADR 0036](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0036-build-time-tooling-dependencies.md)).
- **SPDX headers:** every source file carries an SPDX license header matching its folder (`MIT` or `AGPL-3.0-only`).
- **Package licenses:** a pack fails unless `PackageLicenseExpression` matches the folder.
- **Agent docs drift check:** the template's agent instructions may only name commands, options, scripts, tools,
  analyzer ids, packages and paths that exist.
- **Workflow lint:** the template's workflows are linted for pinned actions, no `pull_request_target`, minimal
  permissions and no repository secrets.

## Projects made from the template

The template's `ci.yml` runs the same kind of gates: `gen:check`, build with analyzers as errors, lint, tests with
coverage gates (.NET minimum `DOTNET_COVERAGE_MINIMUM`), `dvt plugin manifest --check`, `dvt solution normalize --check`,
vulnerability audit and secret scan. See [Project Template – Definition of done](Project-Template#definition-of-done).
