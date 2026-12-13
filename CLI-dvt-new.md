# CLI: `dvt new` (scaffolding)

Scaffold new artifacts of a project made from the template. Library: `D365Tools.Scaffolding`; design:
[ADR 0045](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0045-scaffolding-commands.md).

```text
dvt new [command] [options]

Commands:
  plugin <name>                      Add a plug-in class with its step attribute, expectation and test.
  custom-api <unique-name>           Add the plug-in class and test of a custom API from the metadata snapshot.
  form-script <table> <form> <name>  Add a form script with a test and register it in the form entry.
  i18n-key <key>                     Add a translation key to every language file.
  pcf <namespace> <name>             Add a PCF control skeleton.
```

## Common options

Every subcommand takes these:

| Option          | Meaning                                                                                          |
| --------------- | ------------------------------------------------------------------------------------------------ |
| `--dry-run`     | Print the planned file operations and write nothing.                                             |
| `--root <root>` | Directory with `d365tools.config.json` (default: found upwards from the current directory).      |
| `--json`        | Write the operations as one JSON line.                                                           |

Rules that apply to all subcommands:

- **Existing files are never overwritten** (`scaffold.file.exists`). Editing is limited to the form entry and the
  i18n files.
- Nothing is written while planning, so `--dry-run` prints exactly what a real run does, and a failing plan leaves no
  partial result.
- Plug-in, script, form and control names are PascalCase; tables are logical names; custom APIs need a publisher
  prefix (2 to 8 lower-case characters, underscore). Violations are usage errors (exit code 2); other keyed errors
  exit with 1.
- Early-bound first: the table of a plug-in must be in `earlyBound.tables`; a custom API must be in
  `earlyBound.customApis` and in the snapshot.

## `dvt new plugin <name>`

Add a plug-in class with its step attribute, expectation and test. `<name>` is the PascalCase name of the plug-in;
`Plugin` is appended.

| Option                | Required | Default        | Meaning                                                                      |
| --------------------- | -------- | -------------- | ---------------------------------------------------------------------------- |
| `--table <table>`     | yes      |                | Logical name of the table.                                                   |
| `--message <message>` | yes      |                | Message of the step: `Create`, `Update`, `Upsert`, `Assign`, `Delete`, `SetState`. |
| `--stage <stage>`     |          | `PreOperation` | Stage: `PreValidation`, `PreOperation` or `PostOperation`.                   |
| `--mode <mode>`       |          | `Synchronous`  | Mode: `Synchronous` or `Asynchronous` (PostOperation only).                  |

```bash
dotnet tool run dvt -- new plugin AccountName --table account --message Update --dry-run
```

## `dvt new custom-api <unique-name>`

Add the plug-in class and test of a custom API from the metadata snapshot. `<unique-name>` is the unique name with
publisher prefix, for example `acme_CalculateScore`; it must be in the metadata snapshot and the configuration.

| Option                          | Meaning                     |
| ------------------------------- | --------------------------- |
| `--display-name <display-name>` | Display name of the API.    |
| `--description <description>`   | Description of the API.     |

```bash
dotnet tool run dvt -- new custom-api acme_CalculateScore
```

## `dvt new form-script <table> <form> <name>`

Add a form script with a test and register it in the form entry.

| Argument  | Meaning                                                                       |
| --------- | ----------------------------------------------------------------------------- |
| `<table>` | Logical name of the table; it names the folder.                               |
| `<form>`  | PascalCase name of the generated form type, for example `AccountMainForm`.    |
| `<name>`  | PascalCase name of the script; `Script` is appended.                          |

The command edits `<Form>.entry.ts` at the marker comments `// dvt:imports` (the import is added above it) and
`// dvt:scripts` (the script is added above it in the `scripts` list). If a marker is missing the command fails
(`scaffold.form.entryMarkerMissing`) and changes nothing. A missing entry is created with both markers. The generated
form type must exist.

```bash
dotnet tool run dvt -- new form-script account AccountMainForm CreditCheck --dry-run
```

## `dvt new i18n-key <key>`

Add a translation key to every language file. `<key>` is the dotted key, for example `account.number.tooLong`.

| Option      | Meaning        |
| ----------- | -------------- |
| `--en <en>` | English text.  |
| `--de <de>` | German text.   |

A text is required for each configured language; placeholders must equal those of the default language. New entries
are inserted in sorted position.

```bash
dotnet tool run dvt -- new i18n-key account.number.tooLong --en "..." --de "..."
npm run gen
```

## `dvt new pcf <namespace> <name>`

Add a PCF control skeleton shaped like the reference control (manifest, entry point, service, tokens, TypeScript
messages, resx labels, manifest types and a test).

| Argument      | Meaning                                                 |
| ------------- | ------------------------------------------------------- |
| `<namespace>` | PascalCase namespace of the control, for example `Acme`. |
| `<name>`      | PascalCase name of the control.                         |

```bash
dotnet tool run dvt -- new pcf Acme CharacterCounter --dry-run
```

See also [Plug-in Development](Plug-in-Development), [Frontend Development](Frontend-Development),
[PCF Development](PCF-Development).
