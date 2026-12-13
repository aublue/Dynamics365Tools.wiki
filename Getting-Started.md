# Getting Started

This page covers working **on the toolkit repository** and creating a **new Dataverse project** from the template
with locally built packages. Nothing is published to NuGet or npm yet, so the local packages are the way to try the
template today.

## Prerequisites

| Tool                       | Version / source                                                                                                    | Purpose                              |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------ |
| .NET SDK 11                | [`global.json`](https://github.com/aublue/Dynamics365Tools/blob/main/global.json) (`11.0.100`, roll forward `latestFeature`) | Tools, generators, tests             |
| Node.js                    | [`.nvmrc`](https://github.com/aublue/Dynamics365Tools/blob/main/.nvmrc) (major 26; `engines.node` is `>=26`)        | TypeScript, webpack, Vitest          |
| Power Platform CLI (`pac`) | Local .NET tool in projects (`microsoft.powerapps.cli.tool` 2.16.1 in the template tool manifest)                    | Packing and unpacking solutions, PCF |
| Terraform or OpenTofu      | Optional                                                                                                            | Infrastructure                       |
| podman or Docker           | Optional                                                                                                            | [Dev Containers](Dev-Containers)     |

No Windows machine is required. Plug-ins target .NET Framework 4.6.2 and are built on Linux using reference
assemblies. On distributions that forbid SHA-1 signatures (for example Fedora), see
[Plug-in Development – Signing](Plug-in-Development#signing-on-linux).

## Option A: dev container

The repository ships a dev container with the pinned toolchain (.NET SDK of `global.json`, Node of `.nvmrc`, git,
PowerShell, OpenTofu). After creation it runs `dotnet tool restore && npm ci`.

- **VS Code:** "Dev Containers: Reopen in Container".
- **Codespaces:** create a codespace (8 GB RAM recommended).
- **Command line with Podman:**

  ```bash
  npx devcontainer up --workspace-folder . --docker-path podman
  npx devcontainer exec --workspace-folder . --docker-path podman npm run check:fast
  ```

Details, secrets and the token cache inside containers: [Dev Containers](Dev-Containers).

## Option B: local machine

```bash
git clone https://github.com/aublue/Dynamics365Tools.git
cd Dynamics365Tools
npm ci
dotnet tool restore
```

`dotnet tool restore` installs the repository's local .NET tools from
[`.config/dotnet-tools.json`](https://github.com/aublue/Dynamics365Tools/blob/main/.config/dotnet-tools.json)
(`dotnet-stryker` for mutation testing and `dotnet-CycloneDX` for SBOMs).

## First check run

```bash
npm run check:fast
```

`check:fast` runs the format check, lint, typecheck, TypeScript tests, the .NET build, `gen:check`, the .NET tests and
the compliance checks (license, SPDX, TypeScript boundary, client API coverage). It prints one summary line on success
and only the failing step's output on failure. For machine-readable results:

```bash
node scripts/check.ts fast --json
```

Before a change is done, `npm run check:full` must be green (coverage gates and mutation testing on top). See
[Quality Gates](Quality-Gates).

### Other useful scripts

All from the root [`package.json`](https://github.com/aublue/Dynamics365Tools/blob/main/package.json):

| Script                                   | What it does                                                                                                   |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `npm test`                               | TypeScript tests of all workspaces with coverage thresholds                                                    |
| `npm run lint` / `npm run format`        | ESLint / apply Prettier                                                                                        |
| `npm run typecheck`                      | `tsc` for the root and every workspace                                                                         |
| `npm run gen` / `npm run gen:check`      | Run the generators for the project template, or check that generated files are up to date                      |
| `npm run pack:all`                       | Pack every NuGet and npm package and the template into `artifacts/packages`, with one SBOM per package          |
| `npm run pack:smoke`                     | `pack:all`, then create a project from the template outside the repository and build and test it               |
| `npm run mutate:changed`                 | Mutation testing on changed files                                                                              |
| `npm run sbom`                           | Write the SBOMs                                                                                                |
| `npm run docs:client-api`                | Regenerate `docs/client-api-coverage.md` from its JSON source                                                   |
| `npm run test:live`                      | Live smoke tests against an on-premises server (skipped without the `D365T_LIVE_*` variables)                  |
| `npm run push:web` / `push:plugin` / `env:diff` | Call `dvt` with the template's paths; need a `dev` connection profile                                  |

Pass further generator options after `--`; `npm run gen -- --help` lists them.

## Creating a project with `dotnet new dataverse-project`

Once the packages are published, a project is created like this
([templates/packaging/README.md](https://github.com/aublue/Dynamics365Tools/blob/main/templates/packaging/README.md)):

```bash
dotnet new install D365Tools.Templates
dotnet new dataverse-project -o Contoso.Crm
cd Contoso.Crm
dotnet tool restore && npm install
npm run gen:check && dotnet test backend/Plugins.Tests && npm test --workspaces
```

### From local packages

Until then, build the packages yourself:

```bash
npm run pack:all
```

This writes every `.nupkg` and `.tgz` to `artifacts/packages` and one CycloneDX SBOM per package to
`artifacts/packages/sbom`. All packages share one version, `<VersionPrefix>` in
[`Directory.Build.props`](https://github.com/aublue/Dynamics365Tools/blob/main/Directory.Build.props) (currently
`0.1.0`).

Then follow what `npm run pack:smoke` does
([pack-smoke.ts](https://github.com/aublue/Dynamics365Tools/blob/main/tools/repo-checks/src/pack-smoke.ts)):

1. Install the template from the local package file:
   `dotnet new install <repo>/artifacts/packages/D365Tools.Templates.<version>.nupkg`
2. Create the project: `dotnet new dataverse-project -o <folder>`
3. Add a `nuget.config` to the project that takes `D365Tools.*` only from the local feed (package source mapping):

   ```xml
   <?xml version="1.0" encoding="utf-8"?>
   <configuration>
     <packageSources>
       <clear />
       <add key="local" value="<repo>/artifacts/packages" />
       <add key="nuget.org" value="https://api.nuget.org/v3/index.json" protocolVersion="3" />
     </packageSources>
     <packageSourceMapping>
       <packageSource key="local">
         <package pattern="D365Tools.*" />
       </packageSource>
       <packageSource key="nuget.org">
         <package pattern="*" />
       </packageSource>
     </packageSourceMapping>
   </configuration>
   ```

4. Point the `@d365tools/*` dependencies in `package.json`, `frontend/package.json` and `pcf/package.json` at the
   local tarballs in `artifacts/packages` (`file:` specs), then run `npm install`, `dotnet tool restore`,
   `npm run gen:check`, `dotnet build backend/Plugins -c Release`, `dotnet test backend/Plugins.Tests`,
   `npm run typecheck`, `npm test` and `npm run build`.

`npm run pack:smoke` runs exactly these steps in a temporary folder (about a minute plus restore time); it is not
part of `check:full` and runs nightly.

### After creating a project

- Commit the generated `packages.lock.json` files and `package-lock.json` after the first restore.
- Replace the public template key `backend/Plugins/template.snk` with your own (see
  [Plug-in Development](Plug-in-Development#signing-on-linux)).
- The sample names (`Acme`, publisher prefix `acme`) stay as they are; rename them together with the metadata
  snapshots.
- Create a connection profile for Dev (see [Connections and Authentication](Connections-and-Authentication)):

  ```bash
  dotnet tool run dvt -- auth profile add dev --url <url> --kind <kind>
  ```

Next: [Project Template](Project-Template).
