# CLI: `dvt env`

Compare the repository with an environment. Design:
[ADR 0046](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0046-alm-export-deploy-lock-push-diff.md)
(not verified live yet; see the [status matrix](Home#status-matrix)).

```text
dvt env [command] [options]

Commands:
  diff  Compare solution source, registration and web resources with Dev; exit code 1 on a difference.
```

## `dvt env diff`

| Option                                | Required | Default | Meaning                                                                 |
| ------------------------------------- | -------- | ------- | ----------------------------------------------------------------------- |
| `--solution-folder <solution-folder>` | yes      |         | The unpacked developer solution.                                        |
| `--profile <profile>`                 |          | `dev`   | The connection profile.                                                 |
| `--plugin-assembly <plugin-assembly>` |          |         | A built plug-in assembly as name=path; repeatable.                      |
| `--webresources <webresources>`       |          |         | The web resource build output folder with `registration-summary.json`.  |
| `--manifest <manifest>`               |          |         | A registration manifest to compare; repeatable.                         |
| `--allow-non-dev`                     |          |         | Allow this read-only command against a non-Dev environment.             |

Behaviour: exports the solution as `dvt solution export` does into a temporary folder (no build check, nothing
written) and compares it with the repository; plans each `--manifest` (content compared when its assembly is among
`--plugin-assembly`); compares the web resource hashes. **Exit code 1 on any difference**; `--json` gives the full
difference.

```bash
dotnet tool run dvt -- env diff --solution-folder solutions/<developer solution> \
  --manifest backend/Plugins/registration.json \
  --plugin-assembly Acme.Plugins=backend/Plugins/bin/Release/net462/Acme.Plugins.dll \
  --webresources frontend/dist/Main/WebResources
```

In the template's workflow a task is finished only when `dvt env diff` reports no difference between Dev and the
repository. See [Solutions and ALM](Solutions-and-ALM#dev-loop).
