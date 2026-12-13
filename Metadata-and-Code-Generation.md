# Metadata and Code Generation

**Early-bound only:** no schema names as strings, neither in C# nor in TypeScript. All names come from code generated
out of a committed, versioned **metadata snapshot**. Generation needs no credentials. The generators also produce the
translation keys and catalogs from the i18n files.

Decisions: [ADR 0011](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0011-early-bound-generator-and-snapshot.md),
[ADR 0031](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0031-metadata-snapshot-and-early-bound.md),
[ADR 0039](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0039-early-bound-typescript-and-forms.md),
[ADR 0030](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0030-i18n-generator.md).
Command: [CLI: dvt gen](CLI-dvt-gen).

> The snapshot format was designed from the public Dataverse metadata documentation and `@types/xrm`, without a live
> environment. There is **no command yet that writes the snapshot from an environment**; snapshot files are
> maintained in the repository (the template's playbook reads a definition with the MCP tool `describe_table` or from
> the exported solution).

## Snapshot format

Schema: [`schemas/metadata-snapshot.schema.json`](https://github.com/aublue/Dynamics365Tools/blob/main/schemas/metadata-snapshot.schema.json).

```
metadata/
  tables/<logical name>.json   kind "table"
  optionsets.json              kind "optionSets" (global choices)
  customapis.json              kind "customApis"
```

- Every file carries `formatVersion` and `kind`. The reader rejects unknown versions, unknown properties and files
  whose name and content disagree. Files are sorted and hold no timestamps or ids.
- A **table** file holds names, primary columns, ownership, labels per LCID, columns (type, required level, length,
  precision, date behaviour, lookup targets, choice reference or local options, create/update/read validity),
  alternate keys and the three relationship lists.
- **Format version 2** adds optional `forms` (id, name, type `main` or `quickCreate`, header controls, tabs with
  sections and controls) and `navigationProperty` on relationships. The reader reads versions 1 and 2; a version 1
  file that uses forms or navigation properties is rejected.
- The reader validates names, duplicates, references and type-specific details and reports every problem with a
  stable diagnostic code before anything is generated.

Excerpt (from the template's `metadata/tables/acme_setting.json`):

```json
{
  "formatVersion": 2,
  "kind": "table",
  "logicalName": "acme_setting",
  "schemaName": "acme_Setting",
  "entitySetName": "acme_settings",
  "primaryIdAttribute": "acme_settingid",
  "primaryNameAttribute": "acme_name",
  "ownershipType": "organizationOwned",
  "displayName": { "1031": "Einstellung", "1033": "Setting" },
  "attributes": [
    {
      "logicalName": "acme_name",
      "schemaName": "acme_Name",
      "type": "string",
      "requiredLevel": "applicationRequired",
      "isValidForCreate": true,
      "isValidForUpdate": true,
      "isValidForRead": true,
      "maxLength": 100
    }
  ]
}
```

The MCP server can read the same format with `--metadata-snapshot <dir>`.

## Configuration: `d365tools.config.json`

From the project template:

```json
{
  "i18n": {
    "source": "i18n",
    "languages": ["en", "de"],
    "defaultLanguage": "en",
    "references": ["backend/Plugins/**/*.cs"],
    "csharp": {
      "output": "backend/Plugins/Generated/i18n",
      "namespace": "Acme.Texts",
      "keysClass": "TextKeys",
      "catalogClass": "TextCatalog"
    }
  },
  "earlyBound": {
    "snapshot": "metadata",
    "tables": ["account"],
    "customApis": ["acme_CalculateScore"],
    "labelLanguage": 1033,
    "csharp": {
      "output": "backend/EarlyBound",
      "namespace": "Acme.Model",
      "projectFile": "EarlyBound.projitems",
      "proxyTypesAssembly": true
    },
    "typescript": {
      "output": "frontend/generated/earlybound"
    }
  }
}
```

There is no "generate everything": tables and custom APIs are listed explicitly. Every form of a configured table is
generated when `earlyBound.typescript.output` is set.

## Generated C#

C# 7.3, no reflection, compiles against both SDK flavours (`net462` and `net11.0`).

- One partial class per table deriving from `Entity`, with name constants, nested `Fields`, `LookupTargets`,
  `Relationships` and `Keys` classes, and a `ReferenceBy<Key>` helper per alternate key. `Id` and the primary key
  column stay in sync.
- Typed properties use `GetAttributeValue<T>` and `SetAttributeValue`; a column that is valid for neither create nor
  update has no setter.
- Choice columns have a nullable enum property (a list for multi-select) and a `Raw` accessor with the SDK type.
- One request and response class per custom API with typed parameters.
- A generated `.projitems` lists the files; it is imported into exactly one assembly per process, which carries the
  generated `ProxyTypesAssembly` attribute.
- Identifiers are schema names with the first letter upper-cased; clashes get a numeric suffix.

## Generated TypeScript

- Names are the C# names, so both sides read alike.
- Choices are `as const` objects with a union type of the same name; no TypeScript `enum` (erasable, tree-shakes).
- Per table: logical name, entity set name, primary columns, `Fields`, `NavigationProperties`; an attribute interface;
  a Web API row interface (lookups as `_<column>_value`).
- Per form: form id and names of tabs, sections and controls, and a typed form context for the form runtime.

## Translation keys

- Keys have at least two dot-separated lower camelCase segments (for example `account.number.tooLong`). Keys starting
  with `public.` are a stable contract and exempt from the unused-key check.
- TypeScript: one exported `defineEntry` constant per key with `/* @__PURE__ */` annotations, so bundles contain only
  the keys they import.
- C#: a keys class with one nested static class per segment, and a catalog class whose `Instance` holds every text.
- Diagnostics (all errors; nothing is written): `generator.config.invalid`, `generator.config.notFound`,
  `generator.i18n.fileMissing`, `generator.i18n.invalidJson`, `generator.i18n.invalidValue`,
  `generator.i18n.invalidKey`, `generator.i18n.duplicateKey`, `generator.i18n.keyConflict`,
  `generator.i18n.missingTranslation`, `generator.i18n.placeholderMismatch`, `generator.i18n.unusedKey`,
  `generator.output.pathConflict`.

## Keeping generated code current

```bash
npm run gen          # regenerate after changing metadata/, d365tools.config.json or i18n/
npm run gen:check    # exit code 1 and a list of differing files when generated code is stale
```

- `check:fast` and `check:full` in this repository, and `ci.yml` in projects, run `gen:check`.
- Generated files are never edited by hand (`*.g.cs`, `backend/EarlyBound/`, `frontend/generated/`,
  `backend/Plugins/Generated/`). Change the input and regenerate.
- Each generator module deletes files in its output directory only when they carry the generated-file header.
- Generated code is MIT and not covered by the AGPL of the generators.

Golden files and a contract test project that compiles the output for `net462` and `net11.0` keep the generators
honest.
