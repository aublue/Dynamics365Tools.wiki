# CLI: `dvt gen` (generators)

Run the code generators: translation keys and catalogs (C# and TypeScript) and the early-bound model (C# and
TypeScript, including typed forms and custom API messages) from `d365tools.config.json`. Concepts and formats:
[Metadata and Code Generation](Metadata-and-Code-Generation).

```text
dvt gen [options]
```

| Option              | Meaning                                                                                  |
| ------------------- | ---------------------------------------------------------------------------------------- |
| `--check`           | Compare instead of writing; exit code 1 when generated files differ.                     |
| `--root <root>`     | Directory with `d365tools.config.json` (default: current directory).                     |
| `--config <config>` | Configuration file to run, relative to the root; repeatable.                             |
| `--json`, `--verbose`, `--no-color` | [Global options](CLI-Reference#global-options)                           |

Behaviour:

- Diagnostics are stable codes and all are errors; generation stops and writes nothing (for example
  `generator.i18n.missingTranslation`, `generator.i18n.placeholderMismatch`, `generator.i18n.unusedKey`,
  `generator.config.notFound`).
- Each module owns its output directory and deletes files there only when they carry the generated-file header.
- `--check` exits with 1 and lists the differing files.

## Examples

In a project created from the template (root `package.json` scripts):

```bash
npm run gen          # dotnet tool run dvt -- gen --config d365tools.config.json
npm run gen:check    # dotnet tool run dvt -- gen --check --config d365tools.config.json
```

In this repository:

```bash
npm run gen
npm run gen:check
npm run gen -- --help
```

`check:fast` and `check:full` run `gen:check`. Sample configurations live in `tests/fixtures/generator/sample/`
(translations) and `tests/fixtures/generator/earlybound/` (early-bound C# and TypeScript).

## Exit codes

| Code | Meaning                                                          |
| ---- | ---------------------------------------------------------------- |
| 0    | Generated (or, with `--check`, everything up to date)            |
| 1    | Generator findings, or generated files differ (`--check`)        |
| 2    | Usage error                                                      |
