# Solutions and ALM

The repository is the single source of truth. Solutions are kept **unpacked and normalized** in the repository, built
artifacts are produced by pipelines, and only **managed** solutions leave Dev.

Decisions: [0003 repo first](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0003-repo-first.md),
[0007 managed, no patches, upgrade import](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0007-managed-solutions-upgrade-import.md),
[0008 developer solutions](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0008-solution-layout-and-developer-solutions.md) (**Proposed**),
[0009 build and deploy before export](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0009-build-and-deploy-before-export.md),
[0010 release branches and hotfixes](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0010-release-branches-and-hotfixes.md),
[0038 normalization and pack mapping](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0038-solution-source-normalization-and-pack-mapping.md),
[0046 ALM commands](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0046-alm-export-deploy-lock-push-diff.md),
[0049 template pipelines](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0049-template-pipelines.md).

> **Status.** The solution source tools are **preliminary** (verified only on self-made fixtures). The requests the
> ALM commands send – `ExportSolution`, `ImportSolutionAsync` with job polling, `PublishXml` and `ExecuteTransaction`
> – are verified against Dynamics 365 CE 9.1 on-premises by the smoke tests. The commands themselves are **not**
> verified live yet (ADR 0046): `dvt push`, deploy with the lock in a pipeline, `StageAndUpgradeAsync`, the federated
> token flow of a real pipeline, PCF registration on import and everything against Dataverse online.

## Workflow

```mermaid
flowchart LR
  subgraph Dev["Shared Dev environment"]
    DS["Developer solutions<br/>(unmanaged)"]
  end
  subgraph Repo["Repository (single source of truth)"]
    Code["Code components<br/>plug-ins, web resources, PCF"]
    Src["Unpacked, normalized<br/>solution source"]
  end
  subgraph Down["Downstream"]
    Test["Test"]
    Prod["Production"]
  end
  Code -- "build + dvt solution deploy / dvt push" --> DS
  DS -- "dvt solution export" --> Src
  Src -- "release.yml: pack managed zip once" --> Test
  Test -- "same zip, after approval" --> Prod
```

- **Developer solutions:** every developer works in their own unmanaged solution within the shared Dev environment
  (`<prefix>_dev_<branch>` in the template). The components are brought into the main solution as a reviewed source
  change (ADR 0008 is still Proposed).
- **Build first, then export:** before every export, the code components are built from the repository state and
  deployed to Dev. `dvt solution export` refuses build outputs older than their sources, and exported binaries must
  equal the build byte for byte.
- **Managed downstream:** Test and production receive only the managed zip built by the release run; no patch
  solutions, no manual imports.
- **Parallel hotfixes:** `main` for ongoing development, `release/<major>.<minor>` for hotfixes; every hotfix is
  merged back into `main`.

## Solution source tools

| Command                                | Purpose                                                                                     |
| -------------------------------------- | ------------------------------------------------------------------------------------------- |
| `dvt solution normalize <folder>`      | Normalize the XML files of an unpacked solution (UTF-8 BOM, LF, sorted attributes and `RootComponent` entries) |
| `dvt solution version <folder>`        | Set or bump the version in `Other/Solution.xml` (replaces the crashing `pac solution version`) |
| `dvt solution mapping <out-file>`      | Write the `pac solution pack --map` file so built binaries stay out of solution source      |
| `dvt solution normalize-zip <zip>`     | Make a solution zip byte-reproducible                                                       |
| `dvt solution ribbon <folder>`         | Show or check and write the ribbon of a table                                               |
| `dvt solution view <folder>`           | List and check system views of a table, or show one view                                    |

Normalization is text-level: no XML is re-serialized and element order is never changed. Volatile values
(`IntroducedVersion`, `SolutionPackageVersion`, ...) are not stripped. The first normalization of an existing solution
produces a large one-time diff. Full reference: [CLI: dvt solution](CLI-dvt-solution).

`pac` (2.16.1, a local .NET tool) is used for `pac solution pack` and `pac solution unpack` only; `dvt` runs it as
`dotnet tool run pac solution pack|unpack`.

## Dev loop

From [solutions/AGENTS.md](https://github.com/aublue/Dynamics365Tools/blob/main/templates/dataverse-project/solutions/AGENTS.md)
of the template:

```bash
dotnet tool run dvt -- auth whoami dev                       # the profile points at Dev
dotnet tool run dvt -- lock status                           # who holds the deployment lock
dotnet tool run dvt -- solution deploy solutions/<developer solution> --plugin-assembly Acme.Plugins=backend/Plugins/bin/Release/net462/Acme.Plugins.dll --webresources frontend/dist/Main/WebResources
dotnet tool run dvt -- solution export <developer solution> --out solutions/<developer solution> --plugin-assembly Acme.Plugins=backend/Plugins/bin/Release/net462/Acme.Plugins.dll --webresources frontend/dist/Main/WebResources --source backend --source frontend
dotnet tool run dvt -- env diff --solution-folder solutions/<developer solution> --manifest backend/Plugins/registration.json --plugin-assembly Acme.Plugins=backend/Plugins/bin/Release/net462/Acme.Plugins.dll --webresources frontend/dist/Main/WebResources
dotnet tool run dvt -- solution normalize solutions/Main --check
```

1. Build and deploy before you export.
2. Deployments to Dev (`dvt solution deploy`, `dvt push web`, `dvt push plugin`, `dvt data import --apply`) take the
   deployment lock. Set `DVT_LOCK_OWNER` to a name without personal data.
3. Export right after every change in Dev (maker portal or MCP customizing tools), review the diff of the unpacked XML
   like code, and commit it with the code change.
4. Keep `dvt solution normalize solutions/Main --check` green.
5. Before you finish: `dvt env diff` reports no difference between Dev and the repository.

Rules: never edit unpacked XML to change a customization (change Dev and export); never commit solution zips or a
solution version; never "publish all" in the shared Dev environment; use environment variables and connection
references instead of environment-specific values.

## Versioning

Versions come from the pipeline only. The release workflow computes `X.Y.Z.<run number>` and sets it with
`dvt solution version --set` in its checkout; nobody commits a solution version.

## Pipelines in the template

Two GitHub Actions workflows in `.github/workflows/` of the project template
([README](https://github.com/aublue/Dynamics365Tools/blob/main/templates/dataverse-project/README.md#pipelines)):

| Workflow      | Trigger                                   | What it does                                                                                                                                                                                                                                                                                                |
| ------------- | ----------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ci.yml`      | pull request, push to `main`              | restore, `gen:check`, build, lint, tests with coverage gates, `dvt plugin manifest --check`, `dvt solution normalize --check`, vulnerability audit, secret scan, `dvt solution mapping`, `pac solution pack` (unmanaged and managed), `dvt solution normalize-zip`, upload of the zips. It deploys nothing. |
| `release.yml` | tag `vX.Y.Z` or manual run with a version | computes `X.Y.Z.<run number>`, sets it with `dvt solution version --set` (in the checkout only), builds and packs the **managed** zip once, then deploys that same zip to `test` and, after that succeeded, to `production`.                                                                                |

Rules the pipelines enforce:

- All actions are pinned by commit SHA, no workflow uses `pull_request_target`, every job declares minimal
  `permissions`, and no workflow uses repository secrets. `tools/repo-checks` lints these rules.
- **Import is an upgrade:** `dvt solution deploy ... --stage-and-upgrade` imports the new version as a holding
  solution and applies the upgrade, so components removed from the solution are removed in the target.
- **The same artifact is deployed everywhere;** its SHA-256 is verified before each deployment.
- The workflow requests the GitHub OIDC token itself, writes it to a private file in `RUNNER_TEMP` and removes it
  afterwards.

### Required repository settings

1. **Environments** `test` and `production` with required reviewers (for `production`, at least one person who did
   not start the run, and "Prevent self-review"). Limit deployment branches and tags to `main` and `v*`.
2. **Variables** per environment (not secrets): `D365_ENVIRONMENT_URL`, `D365_TENANT_ID`, `D365_CLIENT_ID`.
3. **Federated credentials:** one Microsoft Entra app registration per environment, with a federated credential of
   type "GitHub Actions" and subject `repo:<owner>/<repo>:environment:test` (respectively `:environment:production`),
   issuer `https://token.actions.githubusercontent.com`, audience `api://AzureADTokenExchange`. Register the app as an
   application user in the Dataverse environment with a security role that may import solutions. There is no client
   secret, so nothing can leak or expire.
4. **Branch protection** on `main`: require the `ci` checks (`verify`, `secrets`).
5. **Actions settings:** workflow permissions default to read-only; allow only pinned actions of the used owners.

### Releasing

1. Merge to `main` with a green `ci`.
2. Tag `vX.Y.Z` (or start `release` manually with the version). The run builds, then waits for the reviewers of
   `test`.
3. After the test deployment is verified, the reviewers of `production` approve the second job.

Configuration data is imported right after the solution in each deploy job; see
[Configuration Data](Configuration-Data#pipelines).

## Environment diff

`dvt env diff` exports the developer solution into a temporary folder and compares it with the repository, plans the
registration manifests and compares web resource hashes. Exit code 1 on any difference. See
[CLI: dvt env](CLI-dvt-env).
