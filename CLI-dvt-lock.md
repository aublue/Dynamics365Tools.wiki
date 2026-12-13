# CLI: `dvt lock`

The Dev deployment lock. Concept: [Connections and Authentication – Deployment lock](Connections-and-Authentication#deployment-lock).
Only `dev` profiles are accepted (exit code 4 otherwise).

```text
dvt lock [command] [options]

Commands:
  status   Show who holds the deployment lock.
  release  Release the deployment lock of any owner; --confirm must name the current owner.
```

## `dvt lock status`

| Option                            | Default              | Meaning                                                   |
| --------------------------------- | -------------------- | --------------------------------------------------------- |
| `--profile <profile>`             | `dev`                | The connection profile.                                   |
| `--lock-variable <lock-variable>` | `dvt_DeploymentLock` | The environment variable that stores the deployment lock. |

```bash
dotnet tool run dvt -- lock status
```

## `dvt lock release`

Release the deployment lock of any owner; `--confirm` must name the current owner.

| Option                            | Required | Default              | Meaning                                                   |
| --------------------------------- | -------- | -------------------- | --------------------------------------------------------- |
| `--confirm <confirm>`             | yes      |                      | The current owner of the lock, as confirmation.           |
| `--profile <profile>`             |          | `dev`                | The connection profile.                                   |
| `--lock-variable <lock-variable>` |          | `dvt_DeploymentLock` | The environment variable that stores the deployment lock. |

```bash
dotnet tool run dvt -- lock release --confirm <owner>
```

Release someone else's lock only when they agreed.

## How the lock is stored

The lock is the value row of the environment variable named by `--lock-variable`. The definition must exist once per
environment (created by an admin); without it every locked command fails with `alm.lock.variableMissing`. The value
row exists only while the lock is held; replace and delete use optimistic concurrency. Whether
`environmentvariablevalue` supports optimistic concurrency against a real environment is listed as unverified in
[ADR 0046](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0046-alm-export-deploy-lock-push-diff.md);
if it does not, the lock fails closed.
