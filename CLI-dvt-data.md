# CLI: `dvt data`

Configuration and reference data in the Configuration Migration (CMT) format. A Linux replacement for the Windows
tool that reads and writes the same files. Library: `D365Tools.ConfigData`. Concepts and file formats:
[Configuration Data](Configuration-Data).

> **Live verification.** `export` and `diff` were verified by hand against Dynamics 365 CE 9.1 on-premises (Windows
> authentication). `import --apply` and Dataverse online are **not** verified live yet. Everything is also tested
> against the in-memory organization service and self-made reference files; the Windows tool has not been used
> (ADR 0050).

```text
dvt data [command] [options]

Commands:
  export   Export the records the schema selects from Dev into data.xml.
  import   Import data.xml and the deletion list into Dev (dry run unless --apply); with --environment-url, import from a pipeline.
  diff     Compare the data with the environment; exit code 1 on a difference.
  convert  Write the data of a folder or zip, normalized, into another folder or zip.
```

## Data options

Shared by all subcommands (`--deletions` not by `convert`):

| Option                   | Default                                          | Meaning                                                                                  |
| ------------------------ | ------------------------------------------------ | ---------------------------------------------------------------------------------------- |
| `--data <data>`          | `configdata`                                     | The folder with `data_schema.xml` and `data.xml`, or a Configuration Migration zip.     |
| `--schema <schema>`      | `data_schema.xml` of the folder or zip           | The schema file.                                                                         |
| `--deletions <deletions>` | `deletions.json` of the folder, when it exists  | The deletion list.                                                                       |

## `dvt data export`

Export the records the schema selects from Dev into a deterministic `data.xml`.

| Option                | Default | Meaning                                                      |
| --------------------- | ------- | ------------------------------------------------------------ |
| data options          |         | see above                                                    |
| `--profile <profile>` | `dev`   | The connection profile.                                      |
| `--allow-non-dev`     |         | Allow this read-only command against a non-Dev environment.  |

```bash
dotnet tool run dvt -- data export --profile dev
```

## `dvt data import`

Import `data.xml` and the deletion list into Dev (dry run unless `--apply`); with `--environment-url`, import from a
pipeline.

| Option                                          | Default              | Meaning                                                   |
| ----------------------------------------------- | -------------------- | --------------------------------------------------------- |
| data options                                    |                      | see above                                                 |
| `--profile <profile>`                           | `dev`                | The connection profile.                                   |
| `--apply`                                       |                      | Execute the plan; without it the plan is only shown.      |
| `--batch-size <batch-size>`                     | `200`                | Requests per `ExecuteMultiple` batch (1 to 1000).         |
| `--lock-owner <lock-owner>`                     | `DVT_LOCK_OWNER`     | The owner name for the deployment lock.                   |
| `--lock-minutes <lock-minutes>`                 | `15`                 | How long the deployment lock lives at most.               |
| `--lock-variable <lock-variable>`               | `dvt_DeploymentLock` | The environment variable that stores the deployment lock. |
| `--environment-url <environment-url>`           |                      | Pipeline mode: the URL of the target environment.         |
| `--tenant <tenant>`                             |                      | Pipeline mode: the tenant id of the app registration.     |
| `--client-id <client-id>`                       |                      | Pipeline mode: the client id of the app registration.     |
| `--federated-token-file <federated-token-file>` |                      | Pipeline mode: the file with the federated (OIDC) token.  |

- **Profile mode:** only against Dev; holds the deployment lock while writing.
- **Pipeline mode:** reaches Test and production with a federated credential; profile and lock options are refused.
- Records match by id, then by their `updateCompare` fields; the import plans creates, updates, associations and the
  deactivations and deletions of the deletion list, and runs them with `--apply` in `ExecuteMultiple` batches.
  Records only in the environment are reported and kept.

```bash
dotnet tool run dvt -- data import --profile dev            # show the plan
dotnet tool run dvt -- data import --profile dev --apply    # run it under the deployment lock

# Pipeline step (release workflow), right after the solution import
dotnet tool run dvt -- data import --apply --data configdata \
  --environment-url "$D365_ENVIRONMENT_URL" --tenant "$D365_TENANT_ID" --client-id "$D365_CLIENT_ID" \
  --federated-token-file "$token_file"
```

## `dvt data diff`

Compare the data with the environment; **exit code 1** when an import would change anything or the environment has
extra records.

| Option                | Default | Meaning                                                      |
| --------------------- | ------- | ------------------------------------------------------------ |
| data options          |         | see above                                                    |
| `--profile <profile>` | `dev`   | The connection profile.                                      |
| `--allow-non-dev`     |         | Allow this read-only command against a non-Dev environment.  |
| pipeline options      |         | `--environment-url`, `--tenant`, `--client-id`, `--federated-token-file` |

```bash
dotnet tool run dvt -- data diff --profile dev
```

## `dvt data convert`

Write the data of a folder or zip, normalized, into another folder or zip. No connection.

| Option              | Required | Default                                | Meaning                                                                              |
| ------------------- | -------- | -------------------------------------- | ------------------------------------------------------------------------------------ |
| `--data <data>`     |          | `configdata`                           | The folder with `data_schema.xml` and `data.xml`, or a Configuration Migration zip. |
| `--schema <schema>` |          | `data_schema.xml` of the folder or zip | The schema file.                                                                     |
| `--out <out>`       | yes      |                                        | The folder or zip to write.                                                          |

```bash
dotnet tool run dvt -- data convert --data configdata --out data.zip    # write a CMT zip
dotnet tool run dvt -- data convert --data data.zip --out configdata    # read one back
```

The deletion list is not part of a CMT zip.
