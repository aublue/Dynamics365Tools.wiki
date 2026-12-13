# Dynamics365Tools

A toolkit for professional development with **Dynamics 365 / Microsoft Dataverse**. It runs entirely on **Linux**,
follows a strict **repository-first** approach, and gives AI agents efficient, guarded access to Dataverse through an
MCP server.

Source: <https://github.com/aublue/Dynamics365Tools> · Main README:
[README.md](https://github.com/aublue/Dynamics365Tools/blob/main/README.md)

> **Status.** The building blocks below exist in the repository and are covered by offline tests (fakes,
> substitutes, in-process hosts). Most of the parts that talk to a real Dataverse environment are marked
> **live behaviour unverified** in their own READMEs. Nothing has been published to NuGet or npm yet; the packages
> are built locally with `npm run pack:all`. See the [status matrix](#status-matrix).

## Goals

| Goal                         | What it means                                                                                                                                                                                                        | ADR                                                                                                                                                                                                                       |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Linux first**              | Development, build, tests and pipelines run without Windows. Plug-ins target .NET Framework 4.6.2 and are built on Linux with reference assemblies.                                                                    | [0004](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0004-linux-first.md)                                                                                                                                 |
| **Repository first**         | The repository is the single source of truth. Every environment can be rebuilt from it; target environments only receive build artifacts that trace back to a commit.                                                 | [0003](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0003-repo-first.md)                                                                                                                                  |
| **Early-bound only**         | No schema names as strings, neither in the backend nor in the frontend. Types are generated from a committed metadata snapshot.                                                                                        | [0011](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0011-early-bound-generator-and-snapshot.md)                                                                                                          |
| **Managed downstream**       | Only managed solutions leave Dev, imported as an upgrade. No patch solutions.                                                                                                                                          | [0007](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0007-managed-solutions-upgrade-import.md)                                                                                                            |
| **Microsoft best practices** | Plug-ins, client API, PCF, ALM and Azure follow the official guidance; checked automatically where possible (Roslyn analyzers, Power Apps ESLint rules).                                                              | [0005](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0005-microsoft-best-practices-first.md)                                                                                                              |
| **Translatable**             | All texts and error messages go through keys from i18n files.                                                                                                                                                          | [0015](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0015-i18n.md)                                                                                                                                        |
| **Quality checked by machines** | At least 90 % coverage, mutation testing without unjustified survivors, cyclomatic complexity of at most 8, license and SPDX checks.                                                                              | [0014](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0014-quality-gates.md)                                                                                                                               |
| **Efficient**                | Few round trips, lean responses, paging, metadata cache.                                                                                                                                                              | [0020](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0020-mcp-server.md)                                                                                                                                  |

## Feature overview

| Building block                | Purpose                                                                                                                                                                        | Wiki page                                                                 |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------- |
| **CLI `dvt`**                 | Connection profiles, code generation, scaffolding, solution source tools, export and Dev deploy with a lock, fast push to Dev, environment diff, configuration data (CMT format) | [CLI Reference](CLI-Reference)                                            |
| **MCP server**                | Guarded Dataverse access for AI agents over stdio (`d365tools-mcp`) or Streamable HTTP (`d365tools-mcp-http`): data, metadata, developer and customizing tools                 | [MCP Server](MCP-Server), [MCP Tool Reference](MCP-Tool-Reference)        |
| **Plug-in runtime**           | `PluginBase`, fluent context checks, registration attributes with a generated registration check, translated errors                                                            | [Plug-in Development](Plug-in-Development)                                |
| **Analyzers**                 | Roslyn rules D365T001 to D365T015 for early-bound access and plug-in best practices                                                                                             | [Plug-in Development](Plug-in-Development#analyzers)                      |
| **Frontend runtime**          | Form-script runtime with dependency injection, typed Web API client, i18n, logging, ESLint rules, webpack build                                                                 | [Frontend Development](Frontend-Development)                              |
| **Unified validation**        | Rules written once in TypeScript, run in forms and in plug-ins through Jint                                                                                                    | [Frontend Development](Frontend-Development#unified-validation)           |
| **Testing library**           | Plug-in context fakes, in-memory `IOrganizationService`, `Xrm` fake, PCF context fake                                                                                          | [Plug-in Development](Plug-in-Development#testing), [Frontend Development](Frontend-Development#testing) |
| **Code generators**           | Early-bound C# and TypeScript (tables, typed forms, custom APIs) and translation keys from a versioned snapshot                                                                  | [Metadata and Code Generation](Metadata-and-Code-Generation)              |
| **Project template**          | `dotnet new dataverse-project`: plug-ins, custom APIs, form scripts, PCF, configuration data, pipelines, agent instructions, dev container                                      | [Project Template](Project-Template)                                      |
| **On-premises support**       | Dynamics 365 CE 9.1 with Windows authentication (NTLM) over the Web API, from Linux                                                                                            | [On-Premises Dynamics 365](On-Premises-Dynamics-365)                      |

## Status matrix

Statuses are taken from the READMEs and ADRs in the repository. "Offline-tested" means unit and integration tests
against fakes, substitutes or in-process hosts; "live unverified" means the README or ADR states that it has not yet
run against a real tenant or Dataverse environment.

| Component                                                                 | State                                                                                       | Source                                                                                                                         |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Connection profiles and sign-in (`D365Tools.Connection`)                  | Implemented, offline-tested, **live unverified**                                            | [README](https://github.com/aublue/Dynamics365Tools/blob/main/src/tools/D365Tools.Connection/README.md)                       |
| CLI `dvt`                                                                 | Implemented; `auth login`/`auth whoami` **live unverified**                                 | [README](https://github.com/aublue/Dynamics365Tools/blob/main/src/tools/D365Tools.Cli/README.md)                              |
| MCP server over stdio (`d365tools-mcp`)                                   | Implemented, offline-tested, **live unverified**                                            | [README](https://github.com/aublue/Dynamics365Tools/blob/main/src/tools/D365Tools.Mcp/README.md)                              |
| Hosted MCP server over HTTP (`d365tools-mcp-http`)                        | Implemented, in-process tests, **live unverified**                                          | [README](https://github.com/aublue/Dynamics365Tools/blob/main/src/tools/D365Tools.Mcp.Http/README.md)                         |
| ALM commands (export, deploy, push, lock, env diff)                       | Implemented, ADR 0046 "Accepted (live behaviour unverified)"                                | [ADR 0046](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0046-alm-export-deploy-lock-push-diff.md)            |
| Configuration data (`dvt data`)                                           | Implemented, ADR 0050 "Accepted (live behaviour unverified)"                                | [ADR 0050](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0050-configuration-data-tool-cmt-compatible.md)      |
| Solution source tools (`normalize`, `version`, `mapping`, `normalize-zip`) | Implemented, **preliminary**: verified only on self-made fixtures                           | [ADR 0038](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0038-solution-source-normalization-and-pack-mapping.md) |
| Plug-in runtime, analyzers, registration check generator                  | Implemented and tested                                                                      | [ADR 0041](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0041-plugin-registration-attributes-and-manifest.md), [ADR 0052](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0052-registration-check-source-generator.md) |
| Unified validation (Jint)                                                 | Implemented; sandbox smoke test still open                                                  | [ADR 0042](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0042-unified-validation-runtime.md)                  |
| Form runtime and `@d365tools/*` packages                                  | Implemented; no client-side member verified against a real environment yet                  | [Client API coverage](https://github.com/aublue/Dynamics365Tools/blob/main/docs/client-api-coverage.md)                       |
| Code generators (i18n, early-bound C# and TypeScript)                     | Implemented; snapshot format designed from public documentation                             | [ADR 0031](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0031-metadata-snapshot-and-early-bound.md)           |
| On-premises 9.1 with Windows authentication                               | Implemented; opt-in live smoke tests (`npm run test:live`)                                  | [ADR 0053](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0053-on-premises-windows-authentication-over-web-api.md) |
| Project template and packaging                                            | Implemented; checked end to end by `npm run pack:smoke` (nightly); nothing published        | [ADR 0051](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0051-packaging-nuget-npm-and-dotnet-new-template.md) |
| Dev containers                                                            | Implemented; images built nightly                                                           | [ADR 0057](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0057-dev-containers.md)                              |
| Kubernetes handlers                                                       | **Proposed** – concept only, no code                                                        | [ADR 0059](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0059-kubernetes-handlers.md)                         |

## Where to start

- **New to the project:** [Getting Started](Getting-Started), then [Architecture](Architecture).
- **Starting a Dataverse project:** [Project Template](Project-Template) and [Connections and Authentication](Connections-and-Authentication).
- **Using an AI agent against Dataverse:** [MCP Server](MCP-Server).
- **Day-to-day commands:** [CLI Reference](CLI-Reference).
- **Why something is the way it is:** [Architecture Decision Records](Architecture-Decision-Records).
- **Contributing:** [Contributing](Contributing) and [Quality Gates](Quality-Gates).

## Trademarks

Microsoft, Dynamics 365, Dataverse, Power Platform, Power Apps and Power Automate are trademarks of the Microsoft
group of companies. This is an independent community project. It is not affiliated with, endorsed by or sponsored
by Microsoft.
