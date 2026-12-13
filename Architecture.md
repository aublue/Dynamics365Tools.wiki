# Architecture

Dynamics365Tools has three kinds of parts:

- **Runtime** – libraries that run inside a customer project: in plug-ins (`net462`), in form scripts and PCF
  controls (browser). MIT licensed.
- **Testing** – fakes for unit tests of that runtime code (.NET and TypeScript). MIT licensed.
- **Tools** – the CLI `dvt`, the MCP servers, the generators and the libraries behind them. They run on a developer
  machine or in a pipeline. AGPL-3.0-only.

The **project template** (MIT) ties them together: a project created from it references the runtime and testing
packages and uses the tools as local .NET tools.

## Component diagram

```mermaid
flowchart LR
  subgraph Tools["Tools (AGPL-3.0-only, net11.0)"]
    CLI["D365Tools.Cli<br/>dvt"]
    MCPHost["D365Tools.Mcp.Host<br/>d365tools-mcp (stdio)"]
    MCPHttp["D365Tools.Mcp.Http<br/>d365tools-mcp-http"]
    MCP["D365Tools.Mcp<br/>tools, safeguards"]
    Browser["D365Tools.Browser<br/>headless Firefox, screenshots"]
    Conn["D365Tools.Connection<br/>profiles, sign-in, guard"]
    Gen["D365Tools.Generators<br/>i18n, early-bound C#/TS"]
    Sol["D365Tools.Solutions<br/>normalize, version, mapping"]
    Alm["D365Tools.Alm<br/>export, deploy, lock, push, diff"]
    Cfg["D365Tools.ConfigData<br/>CMT export/import/diff"]
    Reg["D365Tools.Registration<br/>plug-in manifest"]
    Scaf["D365Tools.Scaffolding<br/>dvt new"]
  end

  subgraph Runtime["Runtime (MIT)"]
    RtPlug["D365Tools.Runtime.Plugins<br/>source package"]
    RtErr["Runtime.Errors / Runtime.I18n"]
    RtVal["Runtime.Validation (Jint)"]
    Ana["D365Tools.Analyzers<br/>D365T001-015 + generator"]
    TS["@d365tools/* npm packages"]
  end

  subgraph Testing["Testing (MIT)"]
    TDot["D365Tools.Testing<br/>D365Tools.Testing.Data"]
    TTs["@d365tools/xrm-fake<br/>@d365tools/pcf-fake"]
  end

  DV[("Dataverse<br/>Online or 9.1 on-premises")]

  CLI --> Conn & Gen & Sol & Alm & Cfg & Reg & Scaf
  MCPHost --> MCP
  MCPHttp --> MCP
  MCP --> Conn
  MCP --> Sol
  MCP --> Browser
  Alm --> Sol
  Conn --> DV
  Template["Project template<br/>dotnet new dataverse-project"] --> Runtime & Testing
  Template -. local tools .-> CLI & MCPHost
```

Tools never sign in themselves: they receive a ready `DataverseConnection` from `IDataverseConnectionFactory`
(`D365Tools.Connection`), so how the token was obtained is invisible to them
([ADR 0021](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0021-authentication-separation.md)).

## Repository layout

```
src/
  runtime/       Runtime libraries for consuming projects        (MIT)
    dotnet/        D365Tools.Runtime.Plugins, .Errors, .I18n, .Validation, D365Tools.Analyzers
    ts/            @d365tools/di, errors, eslint-plugin, form-runtime, i18n, logging, validation, webapi, webresource-build
  testing/       Dataverse testing library                        (MIT)
    dotnet/        D365Tools.Testing, D365Tools.Testing.Data
    ts/            @d365tools/xrm-fake, @d365tools/pcf-fake
  tools/         MCP server, CLI, generators and their libraries  (AGPL-3.0-only)
templates/       Project template for new Dataverse projects      (MIT)
  dataverse-project/   the template itself
  packaging/           package project and overlay for D365Tools.Templates
tests/           Tests, shared validation and i18n vectors, integration tests
tools/repo-checks/   check pipelines, compliance and drift checks (TypeScript)
scripts/         entry points of the npm scripts (check, pack, sbom, mutate-changed, docs-client-api)
schemas/         JSON schemas: metadata snapshot, plug-in registration manifest, configuration data deletion list
infra/           Infrastructure as code (OpenTofu) for the hosted MCP server
container/       Container image of the hosted MCP server
docs/adr/        Architecture decision records
docs/concepts/   Larger design concepts (Kubernetes handlers)
.devcontainer/   Dev container (VS Code, Codespaces, Podman)
spikes/          Feasibility spikes and their results
```

## Runtime vs. tools vs. testing

| Area    | Target frameworks                                  | Runs where                                       | License       |
| ------- | -------------------------------------------------- | ------------------------------------------------ | ------------- |
| Runtime | `net462` and `net11.0` (.NET); ES2022 (npm)         | Plug-in sandbox, browser (form scripts, PCF)     | MIT           |
| Testing | `net462` and `net11.0` (.NET); Vitest (TypeScript) | Unit tests of customer projects                  | MIT           |
| Tools   | `net11.0`                                          | Developer machine, CI, container (hosted MCP)    | AGPL-3.0-only |

Notes:

- The plug-in runtime is a **source package**: `D365Tools.Runtime.Plugins` compiles the plug-in, error and
  translation runtime into the signed `net462` assembly, so Dataverse loads a single assembly
  ([ADR 0037](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0037-plugin-runtime-and-test-library-tfms.md),
  [ADR 0051](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0051-packaging-nuget-npm-and-dotnet-new-template.md)).
- `net462` code may not use APIs that .NET Framework or the sandbox lacks;
  [`BannedSymbols.txt`](https://github.com/aublue/Dynamics365Tools/blob/main/BannedSymbols.txt) enforces this with
  the banned API analyzer (RS0030), for example `System.Text.Json.JsonSerializer`, `Span<T>` and `HashCode`.
- .NET 11 everywhere else ([ADR 0025](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0025-dotnet-11.md));
  tool libraries do not use `ConfigureAwait`
  ([ADR 0033](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0033-no-configureawait-in-tools.md)).
- Authentication uses MSAL.NET only; `Azure.Identity` is not used
  ([ADR 0032](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0032-msal-only-authentication.md)).

## Tool libraries

| Library                  | Used by                         | Responsibility                                                                                         |
| ------------------------ | ------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `D365Tools.Connection`   | CLI, MCP, generators            | Profiles, sign-in providers, secret resolver, token cache, environment guard, redaction, Web API client for on-premises |
| `D365Tools.Generators`   | `dvt gen`                       | i18n keys and catalogs, early-bound C# and TypeScript from the metadata snapshot                       |
| `D365Tools.Solutions`    | `dvt solution ...`, MCP customizing tools | Offline tools for unpacked solution source and zips; ribbon, view and form models (form layout resolver and ASCII map) |
| `D365Tools.Alm`          | `dvt solution export/deploy`, `push`, `env`, `lock` | Export, Dev deploy under a lock, push of web resources and plug-ins, environment diff |
| `D365Tools.ConfigData`   | `dvt data ...`                  | Configuration data in Configuration Migration (CMT) format                                             |
| `D365Tools.Registration` | `dvt plugin manifest`           | Reads registration attributes from a compiled assembly (metadata-only load) and writes the manifest    |
| `D365Tools.Scaffolding`  | `dvt new ...`                   | Plans and writes new plug-ins, custom APIs, form scripts, i18n keys and PCF controls                   |
| `D365Tools.Mcp`          | `d365tools-mcp`, `d365tools-mcp-http` | MCP tools, safeguards, formatting, error mapping                                                 |
| `D365Tools.Browser`      | `capture_screenshot` (stdio server) | Headless Firefox through Playwright on the Unified Interface: page plans, waiting, masking, language switch, image fitting, `d365tools-mcp browser install` |

## License split

| Part                                                                             | License                                                                                 |
| -------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `src/runtime/`, `src/testing/`, `templates/` and code produced by the generators | MIT ([src/runtime/LICENSE](https://github.com/aublue/Dynamics365Tools/blob/main/src/runtime/LICENSE), [src/testing/LICENSE](https://github.com/aublue/Dynamics365Tools/blob/main/src/testing/LICENSE), [templates/LICENSE](https://github.com/aublue/Dynamics365Tools/blob/main/templates/LICENSE)) |
| Everything else, in particular `src/tools/` (MCP server, CLI, generators)        | AGPL-3.0-only ([LICENSE](https://github.com/aublue/Dynamics365Tools/blob/main/LICENSE))  |

Projects built on the template, using the runtime libraries or containing generated code can be licensed freely.
Generator output is not covered by the AGPL
([ADR 0001](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0001-split-license.md)).

The split is enforced mechanically:

- Every source file carries an SPDX header matching its folder (`spdx check` in `check:fast`).
- `Directory.Build.targets` fails a pack unless `PackageLicenseExpression` matches the folder (`MIT` for
  `src/runtime`, `src/testing` and `templates`, `AGPL-3.0-only` otherwise).
- Third-party dependencies must have a license allowed for the area they are used in
  ([`license-matrix.yml`](https://github.com/aublue/Dynamics365Tools/blob/main/license-matrix.yml): areas `mit-parts`,
  `agpl-parts`, `dev-only`).

See [Quality Gates](Quality-Gates#compliance) and [Security](Security).
