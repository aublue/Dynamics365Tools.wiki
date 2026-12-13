# Architecture Decision Records

An ADR captures one significant decision: the context, what was decided, the consequences and when to reopen it. ADRs are written in English, numbered sequentially and never deleted; a changed decision is replaced by a new ADR and the old one is marked as superseded. The index in the repository: [docs/adr/README.md](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/README.md).

Status values: **Proposed** (depends on a spike or review), **Accepted**, **Superseded**. Some accepted ADRs carry a qualifier such as *preliminary*. Which parts are verified against a real server is
listed in the [status matrix](Home#status-matrix).

| ADR | Title | Status |
| --- | ----- | ------ |
| [0001](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0001-split-license.md) | Split license: MIT for libraries, AGPL for tools | Accepted |
| [0002](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0002-english-project-language.md) | English as the project language | Accepted |
| [0003](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0003-repo-first.md) | Repository is the single source of truth | Accepted |
| [0004](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0004-linux-first.md) | Linux first, no Windows runner | Accepted |
| [0005](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0005-microsoft-best-practices-first.md) | Microsoft best practices take precedence | Accepted |
| [0006](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0006-dataverse-online-only.md) | Dataverse Online only | Accepted |
| [0007](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0007-managed-solutions-upgrade-import.md) | Managed solutions only, no patches, upgrade import | Accepted |
| [0008](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0008-solution-layout-and-developer-solutions.md) | Main solution plus per-feature developer solutions | Proposed |
| [0009](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0009-build-and-deploy-before-export.md) | Build and deploy before export | Accepted |
| [0010](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0010-release-branches-and-hotfixes.md) | Release branches and hotfix merge-back | Accepted |
| [0011](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0011-early-bound-generator-and-snapshot.md) | Early-bound only, one generator core, metadata snapshot | Accepted |
| [0012](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0012-test-stack-and-dataverse-testing-library.md) | Test stack and own Dataverse testing library | Accepted |
| [0013](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0013-test-platform-vstest-then-mtp.md) | Test platform: VSTest now, Microsoft Testing Platform after a spike | Proposed |
| [0014](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0014-quality-gates.md) | Quality gates | Accepted |
| [0015](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0015-i18n.md) | Internationalization with keys everywhere | Accepted |
| [0016](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0016-error-keys.md) | Error keys and error types | Accepted |
| [0017](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0017-plugin-attribute-registration.md) | Plug-in registration by attribute as single source | Accepted |
| [0018](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0018-form-script-runtime.md) | Form-script runtime | Accepted |
| [0019](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0019-unified-validation-via-jint.md) | Unified validation written in TypeScript, executed via Jint | Superseded by [0042](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0042-unified-validation-runtime.md) |
| [0020](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0020-mcp-server.md) | MCP server | Accepted |
| [0021](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0021-authentication-separation.md) | Authentication separated from tools | Accepted |
| [0022](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0022-opentofu.md) | OpenTofu for infrastructure | Accepted |
| [0023](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0023-github-actions-task-runner.md) | GitHub Actions only, logic in the task runner | Accepted |
| [0024](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0024-cli-name-and-trademark.md) | Project name, namespace and CLI name | Accepted |
| [0025](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0025-dotnet-11.md) | .NET 11 everywhere | Accepted |
| [0026](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0026-cmt-format-and-deletion-list.md) | Configuration data in CMT format with deletion list | Accepted |
| [0027](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0027-agent-development-model.md) | Orchestrator and worker-agent development model | Accepted |
| [0028](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0028-no-pull-requests-for-now.md) | No pull requests for now | Accepted |
| [0029](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0029-i18n-runtime-behaviour.md) | i18n runtime behaviour | Accepted |
| [0030](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0030-i18n-generator.md) | i18n generator | Accepted |
| [0031](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0031-metadata-snapshot-and-early-bound.md) | Metadata snapshot format and early-bound C# output | Accepted |
| [0032](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0032-msal-only-authentication.md) | MSAL.NET only for authentication | Accepted |
| [0033](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0033-no-configureawait-in-tools.md) | No ConfigureAwait in tool libraries | Accepted |
| [0034](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0034-analyzers-and-lint-rules.md) | Analyzers and lint rules | Accepted |
| [0035](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0035-mcp-defaults-and-metadata.md) | MCP defaults, metadata cache and schema resources | Accepted |
| [0036](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0036-build-time-tooling-dependencies.md) | Build-time tooling dependencies are dev-only | Accepted |
| [0037](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0037-plugin-runtime-and-test-library-tfms.md) | Plug-in runtime and test library target frameworks | Accepted |
| [0038](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0038-solution-source-normalization-and-pack-mapping.md) | Solution source normalization, versioning, pack mapping and zip reproducibility | Accepted (preliminary: verified only on self-made fixtures) |
| [0039](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0039-early-bound-typescript-and-forms.md) | Early-bound TypeScript and form definitions | Accepted |
| [0040](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0040-typed-web-api-client.md) | Typed Web API client over a transport interface | Accepted |
| [0041](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0041-plugin-registration-attributes-and-manifest.md) | Plug-in registration attributes and registration manifest | Accepted |
| [0042](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0042-unified-validation-runtime.md) | Unified validation runtime: TypeScript rules, JSON bundle, Jint host | Accepted |
| [0043](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0043-pcf-fake-and-reference-control.md) | PCF test fake, reference control and PCF-free Web API client | Accepted |
| [0044](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0044-mcp-write-tools-and-confirmation.md) | MCP write tools with two-step confirmation and the developer toolset | Accepted |
| [0045](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0045-scaffolding-commands.md) | Scaffolding commands: dvt new | Accepted |
| [0046](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0046-alm-export-deploy-lock-push-diff.md) | ALM commands: export, Dev deploy with lock, push, environment diff | Accepted |
| [0047](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0047-container-image-and-infrastructure.md) | Container image and OpenTofu infrastructure skeleton | Accepted |
| [0048](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0048-hosted-mcp-server-over-http.md) | Hosted MCP server over Streamable HTTP with Entra ID and app-only access | Accepted |
| [0049](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0049-template-pipelines.md) | CI/CD pipelines of the project template | Accepted |
| [0050](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0050-configuration-data-tool-cmt-compatible.md) | Configuration data tool (CMT-compatible) | Accepted |
| [0051](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0051-packaging-nuget-npm-and-dotnet-new-template.md) | Packaging: NuGet, npm, .NET tools and the dotnet new template | Accepted |
| [0052](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0052-registration-check-source-generator.md) | Registration check source generator | Accepted |
| [0053](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0053-on-premises-windows-authentication-over-web-api.md) | On-premises Dynamics 365 with Windows authentication over the Web API | Accepted |
| [0054](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0054-mcp-customizing-tools.md) | MCP customizing tools: ribbon, labels and external values | Accepted |
| [0055](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0055-mcp-view-tools.md) | MCP tools for system views | Accepted |
| [0056](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0056-mcp-form-tools.md) | MCP tools for forms, placed where the client renders them | Accepted |
| [0057](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0057-dev-containers.md) | Dev containers for the repository and the project template | Accepted |
| [0058](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0058-agent-instructions-in-the-project-template.md) | Instructions for AI coding agents in the project template | Accepted |
| [0059](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0059-kubernetes-handlers.md) | Kubernetes handlers triggered from Dataverse | Proposed |
| [0060](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0060-mcp-screenshot-tool.md) | MCP screenshot tool with a headless browser | Accepted |

## Proposed decisions

- [0008 Main solution plus per-feature developer solutions](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0008-solution-layout-and-developer-solutions.md)
- [0013 Test platform: VSTest now, Microsoft Testing Platform after a spike](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0013-test-platform-vstest-then-mtp.md)
- [0059 Kubernetes handlers triggered from Dataverse](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0059-kubernetes-handlers.md) – see [Kubernetes Handlers](Kubernetes-Handlers)

## Adding an ADR

1. Copy [0000-template.md](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0000-template.md) to the next number with a kebab-case name.
2. Fill in every section; keep it to roughly 15 to 40 lines.
3. Add a row to the index and commit it with the change it concerns.
