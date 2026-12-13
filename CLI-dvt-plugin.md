# CLI: `dvt plugin`

Plug-in registration.

```text
dvt plugin [command] [options]

Commands:
  manifest <assembly>  Write the registration manifest of a plug-in assembly from its registration attributes.
```

## `dvt plugin manifest <assembly>`

Write the registration manifest of a plug-in assembly from its registration attributes (`[PluginStep]`,
`[PluginImage]`, `[CustomApi]` and its parameters). `<assembly>` is the compiled plug-in assembly (`.dll`); it is
**read, never run**: it is loaded into a metadata-only load context.

| Option          | Meaning                                                                               |
| --------------- | ------------------------------------------------------------------------------------- |
| `--out <out>`   | The manifest file, for example `registration.json` (default: standard output).       |
| `--check`       | Compare with the `--out` file instead of writing; exit code 1 when it differs.        |
| `--json`, `--verbose`, `--no-color` | [Global options](CLI-Reference#global-options)                    |

The manifest format is
[`schemas/plugin-registration.schema.json`](https://github.com/aublue/Dynamics365Tools/blob/main/schemas/plugin-registration.schema.json)
([ADR 0041](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0041-plugin-registration-attributes-and-manifest.md)):
assembly (name, version, culture, public key token), plug-in types with steps and images, custom APIs with
parameters. Every list is sorted and ids are deterministic version 5 UUIDs, so equal declarations give byte-equal
files and registering the same manifest again is idempotent.

With `--check`: exit code 0 when the file is up to date, 1 when it differs or is missing.

## Examples

```bash
dotnet build backend/Plugins -f net462
dvt plugin manifest backend/Plugins/bin/Debug/net462/Acme.Plugins.dll --out backend/Plugins/registration.json
```

The check used in the template's definition of done and CI:

```bash
dotnet tool run dvt -- plugin manifest backend/Plugins/bin/Release/net462/Acme.Plugins.dll \
  --out backend/Plugins/registration.json --check
```

To register the manifest in Dev, use [`dvt push plugin`](CLI-dvt-push#dvt-push-plugin). Concepts:
[Plug-in Development](Plug-in-Development#registration-manifest).
