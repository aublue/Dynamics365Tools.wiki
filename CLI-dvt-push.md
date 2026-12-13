# CLI: `dvt push`

Upload build outputs to Dev. Both subcommands run only against `dev` profiles (exit code 4 otherwise) and hold the
[deployment lock](Connections-and-Authentication#deployment-lock) while writing. Design:
[ADR 0046](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0046-alm-export-deploy-lock-push-diff.md)
(**not verified live** yet; see the [status matrix](Home#status-matrix)).

```text
dvt push [command] [options]

Commands:
  web     Upload and publish the changed web resources of a build.
  plugin  Update a plug-in assembly and sync its steps from the manifest (dry run unless --apply).
```

## `dvt push web`

Upload and publish the changed web resources of a build.

| Option                            | Required | Default              | Meaning                                                                 |
| --------------------------------- | -------- | -------------------- | ----------------------------------------------------------------------- |
| `--webresources <webresources>`   | yes      |                      | The web resource build output folder with `registration-summary.json`.  |
| `--profile <profile>`             |          | `dev`                | The connection profile.                                                 |
| `--dry-run`                       |          |                      | Only compare; upload nothing.                                           |
| `--lock-owner <lock-owner>`       |          | `DVT_LOCK_OWNER`     | The owner name for the deployment lock.                                 |
| `--lock-minutes <lock-minutes>`   |          | `15`                 | How long the deployment lock lives at most.                             |
| `--lock-variable <lock-variable>` |          | `dvt_DeploymentLock` | The environment variable that stores the deployment lock.               |

Behaviour: reads `registration-summary.json`, compares the SHA-256 of each built file with the content in Dev (one
query), uploads only changed web resources and publishes exactly those with `PublishXml`. Web resources missing in
Dev are an error: they arrive through the solution.

```bash
dotnet tool run dvt -- push web --webresources frontend/dist/Main/WebResources --dry-run
dotnet tool run dvt -- push web --webresources frontend/dist/Main/WebResources
```

## `dvt push plugin`

Update a plug-in assembly and sync its steps from the manifest (dry run unless `--apply`).

| Option                            | Required | Default              | Meaning                                                                 |
| --------------------------------- | -------- | -------------------- | ----------------------------------------------------------------------- |
| `--manifest <manifest>`           | yes      |                      | The registration manifest (`registration.json`).                       |
| `--assembly <assembly>`           | yes      |                      | The built plug-in assembly.                                             |
| `--profile <profile>`             |          | `dev`                | The connection profile.                                                 |
| `--apply`                         |          |                      | Execute the plan; without it the plan is only shown.                    |
| `--lock-owner <lock-owner>`       |          | `DVT_LOCK_OWNER`     | The owner name for the deployment lock.                                 |
| `--lock-minutes <lock-minutes>`   |          | `15`                 | How long the deployment lock lives at most.                             |
| `--lock-variable <lock-variable>` |          | `dvt_DeploymentLock` | The environment variable that stores the deployment lock.               |

Behaviour:

- The desired state comes from the manifest and the built assembly (whose name must match); the actual state from at
  most four queries.
- Records are created and updated with the manifest's deterministic ids; an assembly with the same name and another
  id is a conflict.
- Steps and images not in the manifest are deleted; assemblies and plug-in types are never deleted.
- The plan runs as one `ExecuteTransaction`.
- Steps that run as another user or use a configuration key are refused until the per-environment key mapping
  exists. Custom APIs are not pushed.

```bash
dotnet tool run dvt -- push plugin --manifest backend/Plugins/registration.json \
  --assembly backend/Plugins/bin/Debug/net462/Acme.Plugins.dll
dotnet tool run dvt -- push plugin --manifest backend/Plugins/registration.json \
  --assembly backend/Plugins/bin/Debug/net462/Acme.Plugins.dll --apply
```

Test and production never receive pushes; they get steps only through the managed solution.
