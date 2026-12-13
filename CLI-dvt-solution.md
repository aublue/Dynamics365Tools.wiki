# CLI: `dvt solution`

Work on unpacked solution source and solution zips. The offline commands live in `D365Tools.Solutions`
([ADR 0038](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0038-solution-source-normalization-and-pack-mapping.md)),
`export` and `deploy` in `D365Tools.Alm`
([ADR 0046](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0046-alm-export-deploy-lock-push-diff.md)).
Workflow: [Solutions and ALM](Solutions-and-ALM).

```text
dvt solution [command] [options]

Commands:
  normalize <folder>   Normalize the XML files of an unpacked solution (preliminary).
  version <folder>     Set or bump the solution version in Other/Solution.xml.
  mapping <out-file>   Write the pack mapping file for built plug-in assemblies and web resources.
  normalize-zip <zip>  Make a solution zip byte-reproducible.
  ribbon <folder>      Show the ribbon of a table in an unpacked solution, or check a RibbonDiffXml file and write it there.
  view <folder>        List and check the system views of a table in an unpacked solution, or show one view.
  form <folder>        List and check the forms of a table in an unpacked solution, or show the layout of one form as a map.
  export <solution>    Check the build, export a developer solution from Dev, unpack, normalize and update the repository folder.
  deploy <source>      Pack a developer solution with the build outputs and import it into Dev, holding the deployment lock; with --environment-url, import a managed zip from a pipeline.
```

> **Preliminary.** The offline solution tools were verified only on self-made fixtures (a minimal solution unpacked
> by pac 2.16.1 and hand-made variants). Review the first normalization diff of a real export with care.
> The requests behind `export` and `deploy` (solution export, `ImportSolutionAsync`, publish) are verified against
> Dynamics 365 CE 9.1 on-premises by the smoke tests; `deploy` with the lock in a pipeline and every path against
> Dataverse online are **not** verified live yet (see the [status matrix](Home#status-matrix)).

## Offline commands

### `dvt solution normalize <folder>`

Normalize the XML files of an unpacked solution (preliminary).

| Option    | Meaning                                                 |
| --------- | ------------------------------------------------------- |
| `--check` | Report only; exit code 1 when a file would change.      |

Rules, applied to every `*.xml` file below the folder (other files are never touched):

1. UTF-8 with byte order mark. Other encodings are an error.
2. LF line endings.
3. No whitespace after the last markup.
4. Attributes inside a tag sorted by name (ordinal); namespace declarations stay first.
5. `RootComponent` entries sorted by type, then schema name or id.

Nothing else changes: no values, no element order, no `<a></a>` to `<a />`, no stripping of volatile values. The
command is idempotent.

```bash
dotnet tool run dvt -- solution normalize solutions/Main --check
```

### `dvt solution version <folder>`

Set or bump the solution version in `Other/Solution.xml` (edits only the `<Version>` element, as text; keeps BOM and
line endings). It replaces `pac solution version`, which crashes on Linux.

| Option                                | Meaning                                   |
| ------------------------------------- | ----------------------------------------- |
| `--set <set>`                         | Set the version, `x.y.z.w`.               |
| `--bump <build\|major\|minor\|revision>` | Increase major, minor, build or revision. Bumping resets the lower parts. |

In projects, versions come from the release pipeline only; nobody commits a solution version.

### `dvt solution mapping <out-file>`

Write the pack mapping file (`pac solution pack --map`) for built plug-in assemblies and web resources, so built
binaries stay out of solution source.

| Option                                | Required | Meaning                                                                  |
| ------------------------------------- | -------- | ------------------------------------------------------------------------ |
| `--solution-folder <solution-folder>` | yes      | The unpacked solution folder.                                            |
| `--plugin-assembly <plugin-assembly>` |          | A built plug-in assembly as name=path; repeatable.                       |
| `--webresources <webresources>`       |          | The web resource build output folder with `registration-summary.json`.   |

One `FileToFile` directive per plug-in assembly and web resource, plug-ins first, each group ordered by name; targets
are relative to the solution folder (forward slashes only). Web resources are read from `registration-summary.json`
version 1.

### `dvt solution normalize-zip <zip>`

Make a solution zip byte-reproducible: entry times set to 1980-01-01 00:00, entries ordered (ordinal by name,
`[Content_Types].xml` last), entry attributes fixed; content unchanged.

| Option    | Meaning                                            |
| --------- | -------------------------------------------------- |
| `--check` | Report only; exit code 1 when a file would change. |

### `dvt solution ribbon <folder>`

Show the ribbon of a table in an unpacked solution, or check a RibbonDiffXml file and write it there.

| Option            | Required | Meaning                                                |
| ----------------- | -------- | ------------------------------------------------------ |
| `--table <table>` | yes      | The table logical name.                                |
| `--set <set>`     |          | A RibbonDiffXml file to check and write into the folder. |
| `--check`         |          | Report only; exit code 1 when a file would change.     |

```bash
dotnet tool run dvt -- solution ribbon solutions/Main --table account --check
```

### `dvt solution view <folder>`

List and check the system views of a table in an unpacked solution (structure only, no metadata), or show one view.

| Option            | Required | Meaning                                |
| ----------------- | -------- | -------------------------------------- |
| `--table <table>` | yes      | The table logical name.                |
| `--view <view>`   |          | The id or name of one view to show.    |

```bash
dotnet tool run dvt -- solution view solutions/Main --table account
```

### `dvt solution form <folder>`

List and check the forms of a table in an unpacked solution, or show the layout of one form as a map. It reads
`Entities/<table>/FormXml/<type>/*.xml`, lists the forms with their problems (duplicate ids and cells the client
never renders; there is no metadata offline) and fails when one has a problem, or prints the ASCII map of one form
in the format of the MCP tool [`describe_form`](MCP-Tool-Reference#describe_form) (ADR 0056).

| Option            | Required | Meaning                                |
| ----------------- | -------- | -------------------------------------- |
| `--table <table>` | yes      | The table logical name.                |
| `--form <form>`   |          | The id or name of one form to show.    |

```bash
dotnet tool run dvt -- solution form solutions/Main --table account
dotnet tool run dvt -- solution form solutions/Main --table account --form "Account"
```

## Commands against Dev

### `dvt solution export <solution>`

Check the build, export a developer solution from Dev, unpack, normalize and update the repository folder.
`<solution>` is the unique name of the developer solution.

| Option                                | Required | Default | Meaning                                                                 |
| ------------------------------------- | -------- | ------- | ----------------------------------------------------------------------- |
| `--out <out>`                         | yes      |         | The unpacked solution folder in the repository.                         |
| `--profile <profile>`                 |          | `dev`   | The connection profile.                                                 |
| `--plugin-assembly <plugin-assembly>` |          |         | A built plug-in assembly as name=path; repeatable.                      |
| `--webresources <webresources>`       |          |         | The web resource build output folder with `registration-summary.json`.  |
| `--source <source>`                   |          |         | A source folder the build outputs must be newer than; repeatable.       |
| `--allow-non-dev`                     |          |         | Allow this read-only command against a non-Dev environment.             |

Steps: build freshness check (every build output must exist and be newer than every file below the `--source`
folders), export of the unmanaged and managed solution, unpack (`--packagetype Both`), normalization, removal of
binaries the pack mapping replaces (they must equal the build output byte for byte, otherwise
`alm.export.binaryMismatch`), then the folder is made equal to the result and the added, changed and removed files
are printed.

```bash
dotnet tool run dvt -- solution export <developer solution> --out solutions/<developer solution> \
  --plugin-assembly Acme.Plugins=backend/Plugins/bin/Release/net462/Acme.Plugins.dll \
  --webresources frontend/dist/Main/WebResources --source backend --source frontend
```

### `dvt solution deploy <source>`

Pack a developer solution with the build outputs and import it into Dev, holding the deployment lock; with
`--environment-url`, import a managed zip from a pipeline. `<source>` is the unpacked developer solution; in pipeline
mode the managed solution zip.

| Option                                          | Default              | Meaning                                                                 |
| ----------------------------------------------- | -------------------- | ----------------------------------------------------------------------- |
| `--profile <profile>`                           | `dev`                | The connection profile.                                                 |
| `--plugin-assembly <plugin-assembly>`           |                      | A built plug-in assembly as name=path; repeatable.                      |
| `--webresources <webresources>`                 |                      | The web resource build output folder with `registration-summary.json`.  |
| `--lock-owner <lock-owner>`                     | `DVT_LOCK_OWNER`     | The owner name for the deployment lock.                                 |
| `--lock-minutes <lock-minutes>`                 | `15`                 | How long the deployment lock lives at most.                             |
| `--lock-variable <lock-variable>`               | `dvt_DeploymentLock` | The environment variable that stores the deployment lock.               |
| `--environment-url <environment-url>`           |                      | Pipeline mode: the URL of the target environment.                       |
| `--tenant <tenant>`                             |                      | Pipeline mode: the tenant id of the app registration.                   |
| `--client-id <client-id>`                       |                      | Pipeline mode: the client id of the app registration.                   |
| `--federated-token-file <federated-token-file>` |                      | Pipeline mode: the file with the federated (OIDC) token.                |
| `--stage-and-upgrade`                           |                      | Pipeline mode: import the managed zip with stage and upgrade.           |

**Dev mode** (default): only `dev` profiles (exit code 4 otherwise). The folder is packed unmanaged with a generated
mapping file, the lock is taken, `ImportSolutionAsync` runs and the system job is polled every 5 seconds for at most
30 minutes. Nothing is published afterwards, because "publish all" would also publish other developers' work.

```bash
dotnet tool run dvt -- solution deploy solutions/<developer solution> \
  --plugin-assembly Acme.Plugins=backend/Plugins/bin/Release/net462/Acme.Plugins.dll \
  --webresources frontend/dist/Main/WebResources
```

**Pipeline mode**: any pipeline option switches to it, and then all four connection options are required; profile,
build output and lock options are refused. The zip must be a managed solution (`alm.deploy.notManaged` otherwise).
`--stage-and-upgrade` uses `StageAndUpgradeAsync`, otherwise `ImportSolutionAsync`. No lock.

```bash
dvt solution deploy <managed zip> --environment-url <url> --tenant <id> --client-id <id> \
  --federated-token-file <path> --stage-and-upgrade
```

`StageAndUpgradeAsync` is not available against on-premises 9.1 over the Web API
(`connection.webApi.requestUnsupported`).

## Exit codes

| Code | Meaning in `solution`                                                       |
| ---- | --------------------------------------------------------------------------- |
| 0    | Success                                                                     |
| 1    | `--check` found a change, or an operational error                           |
| 2    | Usage error                                                                 |
| 3    | Authentication error                                                        |
| 4    | Guard refused (`deploy` with a non-`dev` profile, `export` without `--allow-non-dev`) |
