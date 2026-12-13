# Packaging and Releases

The runtime, the testing library, the analyzers, the tools and the project template are packages
([ADR 0051](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0051-packaging-nuget-npm-and-dotnet-new-template.md)).
**Nothing is published yet:** `npm run pack:all` writes every package and its CycloneDX SBOM to `artifacts/packages`.

## Packages

| Package                                                      | Kind                                | License       |
| ------------------------------------------------------------ | ----------------------------------- | ------------- |
| `D365Tools.Templates`                                        | `dotnet new dataverse-project`      | MIT           |
| `D365Tools.Runtime.Plugins`                                  | NuGet source package for plug-ins   | MIT           |
| `D365Tools.Runtime.Errors`, `D365Tools.Runtime.I18n`         | NuGet libraries (`net462;net11.0`)  | MIT           |
| `D365Tools.Runtime.Validation`                               | NuGet library (Jint host)           | MIT           |
| `D365Tools.Testing`, `D365Tools.Testing.Data`                | NuGet test libraries                | MIT           |
| `D365Tools.Analyzers`                                        | Roslyn analyzers (analyzer-only)    | MIT           |
| `D365Tools.Cli` (`dvt`)                                      | .NET tool                           | AGPL-3.0-only |
| `D365Tools.Mcp.Host` (`d365tools-mcp`)                       | .NET tool (MCP server, stdio)       | AGPL-3.0-only |
| `D365Tools.Mcp.Http` (`d365tools-mcp-http`)                  | .NET tool (MCP server, HTTP; needs the ASP.NET Core runtime) | AGPL-3.0-only |
| `@d365tools/*` runtime and testing packages                  | npm (ES2022, with type definitions) | MIT           |

## Versions

- **One version, one place:** `<VersionPrefix>` in
  [`Directory.Build.props`](https://github.com/aublue/Dynamics365Tools/blob/main/Directory.Build.props) (SemVer,
  currently `0.1.0`) versions every NuGet package, every npm package and the template package.
- `pack:all` stamps it into the npm manifests and the template; in-repository `package.json` files keep `0.0.0` and
  `*` ranges between workspaces.
- Projects opt in to packing (`IsPackable` is false by default). `Directory.Build.targets` packs the project's
  `README.md` and fails the pack unless `PackageLicenseExpression` matches the folder.
- The template's tool manifest pins every `d365tools.*` tool to the package version.

## `npm run pack:all`

- Writes every `.nupkg` and `.tgz` to `artifacts/packages` (gitignored) and one CycloneDX SBOM per package to
  `artifacts/packages/sbom` (`dotnet-CycloneDX` per project, `cyclonedx-npm` per workspace).
- npm packages are compiled in one TypeScript program into `dist` with declarations; the published manifest maps each
  export to `{ types, default }`, pins the own dependencies to the version, drops scripts and devDependencies, lists
  `files: ["dist"]` and sets `publishConfig: { access: "public", provenance: true }`.
- The template is staged from its git-known files: `@pack-replace` blocks swap repository references for package
  references, root files (`tsconfig.base.json`, `global.json`, `nuget.config`, `.editorconfig`) are copied in,
  `$schema` lines pointing into the repository are dropped, `*` ranges are pinned, and `templates/packaging/overlay/`
  adds `Directory.Build.props/.targets`, `Directory.Packages.props`, a root `package.json` and `.gitignore`.
- Packs run with `ContinuousIntegrationBuild=true` (deterministic paths, locked restore).
- It publishes nothing.

## `npm run pack:smoke`

Runs `pack:all`, installs the template into a private template hive, creates a project in a temporary folder outside
the repository and, with a local NuGet feed (package source mapping: `D365Tools.*` only from the feed) and local npm
tarballs, runs:

1. `npm install --prefer-offline`
2. `dotnet tool restore`
3. `npm run gen:check`
4. the plug-in build (`dotnet build backend/Plugins -c Release`) and tests (`dotnet test backend/Plugins.Tests`)
5. the registration manifest check (`dotnet tool run dvt -- plugin manifest ... --check`)
6. `typecheck`, the TypeScript tests and the web resource and PCF builds

It also checks that the created project has the dev container and that its configuration passes the check. It needs
no network when the public packages are cached, takes about a minute plus restore time, is **not** part of
`check:full`, and runs in the nightly workflow.

## Container image

The hosted MCP server is also built as a container image
([`container/Containerfile`](https://github.com/aublue/Dynamics365Tools/blob/main/container/Containerfile)):
digest-pinned SDK and distroless ASP.NET runtime base images, non-root user, no shell, labels for version, revision
and SBOM reference.

```sh
podman build -f container/Containerfile -t d365tools-mcp .
```

## Releases of projects

Releases of projects made from the template (managed solution, `release.yml`) are described in
[Solutions and ALM](Solutions-and-ALM#releasing).
