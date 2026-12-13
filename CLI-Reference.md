# CLI Reference (`dvt`)

`dvt` is the command line of the toolkit: *command line for Dynamics 365 and Dataverse development*. It is packed as
the .NET tool `D365Tools.Cli` (command `dvt`, AGPL-3.0-only, `net11.0`). In a project created from the template it is
a local tool and is run as:

```bash
dotnet tool run dvt -- <command> [options]
```

Every option on these pages is copied from the CLI help snapshots in
[tests/tools/D365Tools.Cli.Tests/Snapshots](https://github.com/aublue/Dynamics365Tools/tree/main/tests/tools/D365Tools.Cli.Tests/Snapshots);
`dvt <command> --help` shows the same text. Background:
[D365Tools.Cli README](https://github.com/aublue/Dynamics365Tools/blob/main/src/tools/D365Tools.Cli/README.md).

> **Live verification.** Verified by hand against Dynamics 365 CE 9.1 on-premises with Windows authentication:
> `auth profile add --kind windows`, `auth whoami`, `data export` and `data diff`. **Not** verified live yet:
> `auth login` and the OAuth kinds, `push`, `solution deploy` with the lock in a pipeline, `data import --apply`
> and Dataverse online. Everything is also tested against substitutes and in-memory services (ADR 0046, ADR 0050).
> See the [status matrix](Home#status-matrix).

## Command groups

| Command                          | Description (from `dvt --help`)                                            |
| -------------------------------- | -------------------------------------------------------------------------- |
| [`dvt auth`](CLI-dvt-auth)       | Connection profiles and sign-in.                                           |
| [`dvt gen`](CLI-dvt-gen)         | Run the code generators.                                                   |
| [`dvt new`](CLI-dvt-new)         | Scaffold new artifacts of a project made from the template.               |
| [`dvt plugin`](CLI-dvt-plugin)   | Plug-in registration.                                                      |
| [`dvt solution`](CLI-dvt-solution) | Work on unpacked solution source and solution zips.                      |
| [`dvt push`](CLI-dvt-push)       | Upload build outputs to Dev.                                               |
| [`dvt env`](CLI-dvt-env)         | Compare the repository with an environment.                                |
| [`dvt lock`](CLI-dvt-lock)       | The Dev deployment lock.                                                   |
| [`dvt data`](CLI-dvt-data)       | Configuration and reference data in the Configuration Migration format.   |

## Global options

| Option           | Meaning                                         |
| ---------------- | ----------------------------------------------- |
| `--json`         | Write machine-readable JSON instead of text.    |
| `--verbose`      | Write diagnostics to standard error.            |
| `--no-color`     | Do not use colors (also `NO_COLOR`).            |
| `-?, -h, --help` | Show help and usage information                 |
| `--version`      | Show version information (root command only)    |

## Output

- Successful state-changing commands print nothing.
- With `--json` every command writes **one JSON line** to standard output (camelCase, no null properties).
- Errors go to standard error. As text: `error <key>: <English text>`. With `--json`:
  `{"error":{"key","message","exitCode"}}`.
- Diagnostics (`--verbose`, warnings, the device code prompt) always go to standard error.
- Error texts come from the embedded catalog and never contain tokens or secrets.

## Exit codes

| Code | Meaning                                                                                                             |
| ---- | ------------------------------------------------------------------------------------------------------------------- |
| 0    | Success                                                                                                             |
| 1    | Operational error (missing profile, connection failure, generator findings, outdated manifest, env diff, data diff) |
| 2    | Usage error (invalid command line, plain secret instead of a reference)                                             |
| 3    | Authentication error (sign-in, secret, certificate, token file, token cache)                                        |
| 4    | Guard refused the operation (for example a write to a production environment)                                       |

`--check` options and the diff commands use exit code 1 to report a difference.

## Shared option groups

**Lock options** (commands that write to Dev):

| Option                            | Default              | Meaning                                                        |
| --------------------------------- | -------------------- | -------------------------------------------------------------- |
| `--lock-owner <lock-owner>`       | `DVT_LOCK_OWNER`     | The owner name for the deployment lock.                        |
| `--lock-minutes <lock-minutes>`   | `15`                 | How long the deployment lock lives at most.                    |
| `--lock-variable <lock-variable>` | `dvt_DeploymentLock` | The environment variable that stores the deployment lock.      |

**Pipeline options** (`solution deploy`, `data import`, `data diff`): any of them switches to pipeline mode, and then
all four connection options are required; profile and lock options are refused.

| Option                                          | Meaning                                                  |
| ----------------------------------------------- | -------------------------------------------------------- |
| `--environment-url <environment-url>`           | Pipeline mode: the URL of the target environment.        |
| `--tenant <tenant>`                             | Pipeline mode: the tenant id of the app registration.    |
| `--client-id <client-id>`                       | Pipeline mode: the client id of the app registration.    |
| `--federated-token-file <federated-token-file>` | Pipeline mode: the file with the federated (OIDC) token. |

**Build output options** (`solution export`, `solution deploy`, `solution mapping`, `env diff`):

| Option                                | Meaning                                                                       |
| ------------------------------------- | ----------------------------------------------------------------------------- |
| `--plugin-assembly <plugin-assembly>` | A built plug-in assembly as name=path; repeatable.                            |
| `--webresources <webresources>`       | The web resource build output folder with `registration-summary.json`.        |

## Environment guard summary

| Command                                                    | Non-`dev` profile                              |
| ---------------------------------------------------------- | ---------------------------------------------- |
| `solution deploy`, `push web`, `push plugin`, `lock ...`   | Refused (exit code 4)                          |
| `data import` (profile mode)                               | Refused; use pipeline mode for Test/Production |
| `solution export`, `env diff`, `data export`, `data diff`  | Allowed with `--allow-non-dev` (read-only)     |

Details: [Connections and Authentication](Connections-and-Authentication#environment-types-and-guards).

## Root npm scripts in this repository

These call `dvt` with the template's paths and need a `dev` profile; they are not part of `check:full`:

| Script                | Runs                                                                                                     |
| --------------------- | -------------------------------------------------------------------------------------------------------- |
| `npm run push:web`    | `dvt push web --webresources templates/dataverse-project/frontend/dist/Main/WebResources`               |
| `npm run push:plugin` | `dvt push plugin --manifest .../registration.json --assembly .../Acme.Plugins.dll`                       |
| `npm run env:diff`    | `dvt env diff --solution-folder templates/dataverse-project/solutions/Main --manifest ... --plugin-assembly ... --webresources ...` |
| `npm run gen` / `gen:check` | `dvt gen [--check] --config templates/dataverse-project/d365tools.config.json`                     |
