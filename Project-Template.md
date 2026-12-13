# Project Template

`dotnet new dataverse-project` (package `D365Tools.Templates`, MIT) creates a Dataverse project with a signed `net462`
plug-in assembly and unit tests, form scripts and unified validation rules, a PCF control, translations, early-bound
metadata snapshots, configuration data, GitHub Actions pipelines, instructions for AI coding agents and a dev container.

Sources: [templates/dataverse-project](https://github.com/aublue/Dynamics365Tools/tree/main/templates/dataverse-project),
[README](https://github.com/aublue/Dynamics365Tools/blob/main/templates/dataverse-project/README.md),
[AGENTS.md](https://github.com/aublue/Dynamics365Tools/blob/main/templates/dataverse-project/AGENTS.md),
[packaging README](https://github.com/aublue/Dynamics365Tools/blob/main/templates/packaging/README.md).

```bash
dotnet new install D365Tools.Templates
dotnet new dataverse-project -o Contoso.Crm
cd Contoso.Crm
dotnet tool restore && npm install
npm run gen:check && dotnet test backend/Plugins.Tests && npm test --workspaces
```

Nothing is published yet; see [Getting Started](Getting-Started#from-local-packages) for local packages.

## Structure

| Path                                                | What it holds                                                                                  |
| --------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `backend/Plugins/`                                  | Signed `net462` plug-in assembly (also built for `net11.0` for the tests); `registration.json` |
| `backend/Plugins.Tests/`                            | MSTest unit tests with the Dataverse fakes; no environment needed                              |
| `backend/EarlyBound/`                               | **Generated** C# early-bound model (shared project); never edit                                |
| `backend/Plugins/Generated/`                        | **Generated** translation keys and catalog; never edit                                         |
| `frontend/forms/`                                   | Form scripts, one folder per table, one `*.entry.ts` per form                                  |
| `frontend/services/`                                | Injected services shared by form scripts                                                       |
| `frontend/validation/`                              | Unified validation rules, run in forms and in plug-ins                                         |
| `frontend/generated/earlybound/`                    | **Generated** TypeScript tables and typed forms; never edit                                    |
| `pcf/`                                              | PCF code components, one folder per control                                                    |
| `i18n/en.json`, `i18n/de.json`                      | Every text a user sees, in every language                                                      |
| `metadata/`                                         | Metadata snapshot (tables, custom APIs) the generators read                                    |
| `d365tools.config.json`                             | Which tables, custom APIs and languages are generated                                          |
| `solutions/Main/`                                   | Unpacked, normalized solution source (packed by the pipelines)                                 |
| `configdata/`                                       | Configuration data in the Configuration Migration format, plus `deletions.json`                |
| `infra/`                                            | Infrastructure as code (OpenTofu)                                                              |
| `.github/workflows/`                                | `ci.yml` (verify and pack) and `release.yml` (managed deploy to test, then production)         |
| `.config/dotnet-tools.json`                         | Local .NET tools: `dvt`, `pac`, `d365tools-mcp`                                                |
| `.mcp.json`, `.vscode/mcp.json`, `.cursor/mcp.json` | MCP server against the Dev profile, read-only                                                  |
| `.devcontainer/`                                    | Dev container with the pinned toolchain                                                        |

Reference implementations: `AccountNumberPlugin.cs` (steps on `account` create and update), `CalculateScorePlugin.cs`
(custom API `acme_CalculateScore`), `AccountMainForm.entry.ts` and `pcf/CharacterCounter/`. Start from them or from a
`dvt new` scaffold.

## Packages and tools

- **NuGet:** `D365Tools.Runtime.Plugins` (source package, compiled into the plug-in assembly), `D365Tools.Analyzers`,
  `D365Tools.Testing`, `D365Tools.Testing.Data`; versions in `Directory.Packages.props`.
- **npm:** `@d365tools/*` runtime and testing packages in `frontend/package.json` and `pcf/package.json`.
- **.NET tools** (`.config/dotnet-tools.json`): `dvt` (`d365tools.cli`), `d365tools-mcp` (`d365tools.mcp.host`) and
  `pac` (`microsoft.powerapps.cli.tool` 2.16.1).
- **Root scripts** (`package.json`): `typecheck`, `test`, `build`, `gen`, `gen:check`; workspaces `frontend` and `pcf`
  with `typecheck`, `test`, `build` and `build:dev`.

After the first restore, commit the generated `packages.lock.json` files and `package-lock.json`. Replace the public
template key `backend/Plugins/template.snk` with your own. The sample names (`Acme`, publisher prefix `acme`) are kept
as they are; rename them together with the metadata snapshots.

## Definition of done

From the template's `AGENTS.md` – a change is done when all of these pass locally (`ci.yml` runs the same gates):

```bash
npm run gen:check
dotnet build backend/Plugins -c Release -f net462 --nologo -v q   # analyzers D365T001-D365T015 and .NET rules as errors
npm run typecheck
npm run build                           # web resources, validation bundle (size budgets) and PCF bundles
npm test                                # Vitest, coverage gate 90 % (lines, branches, functions, statements)
npm run lint --if-present
dotnet test backend/Plugins.Tests --settings backend/Plugins.Tests/coverage.runsettings --collect:"XPlat Code Coverage"
dotnet tool run dvt -- plugin manifest backend/Plugins/bin/Release/net462/Acme.Plugins.dll --out backend/Plugins/registration.json --check
dotnet tool run dvt -- solution normalize solutions/Main --check
npm audit --audit-level=high
dotnet list package --vulnerable --include-transitive
```

Plus: coverage at least 90 %, mutation testing without surviving mutants on changed files (where configured),
cyclomatic complexity at most 8, every new text in every language, Conventional Commits.

## Instructions for AI coding agents

Every project ships instructions so Claude Code, GitHub Copilot, Cursor, Codex and other agents work to the same
quality bar as the team ([ADR 0058](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0058-agent-instructions-in-the-project-template.md)):

- **`AGENTS.md`** at the project root is the single source: project map, golden rules, definition of done with exact
  commands, short playbooks for the common tasks and a "never do" list (at most 400 non-blank lines). One `AGENTS.md`
  per area (`backend`, `frontend`, `pcf`, `solutions`, `configdata`, `infra`, at most 150 lines each) holds the
  details.
- **Thin adapters** only point to it: `CLAUDE.md` (imports `AGENTS.md`), `.github/copilot-instructions.md` and
  `.cursor/rules/agents.mdc`.
- **Claude Code skills** in `.claude/skills/`: `add-column`, `add-plugin`, `export-dev-changes`,
  `change-config-data`. They only order the steps of a playbook.
- **MCP wiring:** `.mcp.json`, `.vscode/mcp.json` and `.cursor/mcp.json` start `d365tools-mcp` against the profile
  `dev`, read-only, with the toolsets `data,metadata,dev,customizing`. Writes need `--allow-write` and the user's
  confirmation. See [MCP Server](MCP-Server#client-configuration).

Golden rules (summary of `AGENTS.md`):

1. The repository is the single source of truth.
2. Dev is the only environment you change, and only your own developer solution in it.
3. Never change Test or Production; they receive the managed solution that `release.yml` built.
4. Managed downstream, upgrade import, no patches.
5. Early-bound only.
6. No text literals for users; every text and error goes through a translation key.
7. No secrets anywhere; profiles hold references, pipelines use federated credentials.
8. No personal or production data in configuration data, tests, fixtures, logs or examples.
9. Generated files are never edited by hand.
10. Rules are enforced by tools; fix the cause instead of suppressing findings.

**Drift check:** `tools/repo-checks/src/agent-docs.ts` (a unit test, so part of `check:fast` and `check:full`) parses
the code spans of every agent doc and checks `dvt` commands and options against the CLI help snapshots, npm scripts
against the packed root `package.json` and the workspaces, `d365tools-mcp` options, toolsets and tool names against
the MCP server README and tool definitions, analyzer ids against the release tracking files, `@d365tools/*` names
against the npm packages, and paths against the packed template. It also checks the line limits, that the adapters
only point to `AGENTS.md`, and the MCP configurations (local tool, known options and toolsets, no write options, no
secrets). Gates the template does not wire yet (mutation testing, the complexity limit) are stated as rules, not as
commands.

## Dev container

`.devcontainer/` gives VS Code, GitHub Codespaces and the `devcontainer` CLI the pinned toolchain (.NET SDK 11, Node,
git, PowerShell, OpenTofu). After creation it runs `dotnet tool restore` and installs the npm packages (`npm ci` once
`package-lock.json` is committed, `npm install` before). `DVT_CLIENT_SECRET` and `DVT_LOCK_OWNER` are forwarded from
the host. See [Dev Containers](Dev-Containers).

## Workflows

`ci.yml` (pull request, push to `main`) verifies and packs; `release.yml` (tag `vX.Y.Z` or manual) deploys the managed
zip to `test` and then `production`. Required repository settings and rules:
[Solutions and ALM – Pipelines](Solutions-and-ALM#pipelines-in-the-template).

## How the template package is built

`templates/packaging/` holds the package project and `overlay/` (files only a standalone project needs:
`Directory.*.props`, root `package.json`, `.gitignore`). `npm run pack:all` stages `templates/dataverse-project` with
every `<!-- @pack-replace ... --> ... <!-- @pack-end -->` block swapped for its package references, `*` versions pinned
and the repository root files it needs copied in, then packs it. Any remaining relative path that leaves the template
root fails the pack. See [Packaging and Releases](Packaging-and-Releases).
