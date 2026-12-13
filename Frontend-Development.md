# Frontend Development

Form scripts and web resources for model-driven apps are written in TypeScript against the `@d365tools/*` runtime
packages (MIT), built with webpack, and tested with Vitest and `@d365tools/xrm-fake`.

Sources: [form-runtime README](https://github.com/aublue/Dynamics365Tools/blob/main/src/runtime/ts/form-runtime/README.md),
[template frontend AGENTS.md](https://github.com/aublue/Dynamics365Tools/blob/main/templates/dataverse-project/frontend/AGENTS.md),
ADRs [0018](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0018-form-script-runtime.md),
[0039](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0039-early-bound-typescript-and-forms.md),
[0040](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0040-typed-web-api-client.md),
[0042](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0042-unified-validation-runtime.md).

## `@d365tools` packages

| Package                        | Purpose                                                                                                                       |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| `@d365tools/form-runtime`      | One OnLoad entry per form, dependency injection without decorators, handlers registered, ordered and isolated by the loader   |
| `@d365tools/di`                | Tiny DI container: static `inject` token lists matched against the constructor by the type checker                            |
| `@d365tools/webapi`            | Typed Dataverse Web API client over a transport interface (`Xrm.WebApi` or PCF `context.webAPI`)                              |
| `@d365tools/i18n`              | Typed keys, per-key catalog entries, language chain and placeholder formatting                                                |
| `@d365tools/errors`            | `D365Error` with an i18n key and arguments; `formatErrorMessage` renders `text (code)`                                        |
| `@d365tools/logging`           | Logger token, null logger and buffering logger for tests                                                                      |
| `@d365tools/validation`        | Unified validation rules, run in forms and in plug-ins                                                                        |
| `@d365tools/webresource-build` | webpack configuration factories: form-script web resources, PCF bundles, validation rules bundle                              |
| `@d365tools/eslint-plugin`     | ESLint rules for form scripts                                                                                                 |
| `@d365tools/xrm-fake`          | In-memory fake of the `Xrm` client API for unit tests                                                                         |
| `@d365tools/pcf-fake`          | In-memory fake of the PCF context (see [PCF Development](PCF-Development))                                                    |

The npm packages ship ES2022 JavaScript with type definitions. Inside the repository the workspaces resolve to the
TypeScript sources; `npm run pack:all` builds the publishable tarballs.

## Typed forms

`dvt gen` generates TypeScript from the metadata snapshot (see [Metadata and Code Generation](Metadata-and-Code-Generation)):

- Per table an `as const` object with the logical name, entity set name, primary columns, `Fields` and
  `NavigationProperties`; an attribute interface; and a Web API row interface.
- Per form an `as const` object with the form id and the names of tabs, sections and controls, and a form type
  (`AccountMainForm`, `AccountQuickCreateForm`) whose `getAttribute` and `getControl` accept only names on the form.
- Choices are `as const` objects with a union type; no TypeScript `enum`.

Names not on the form do not compile; `Account.Fields.Name` replaces string literals.

## Form runtime

Each form has exactly **one entry point**. Its `onLoad` export is the only handler registered in the form editor
(event OnLoad, with "pass execution context as first parameter" enabled). The entry contains no logic:

```ts
// AccountMainForm.entry.ts
export const onLoad = createFormEntry<AccountMainFormContext>({
  scripts: [AddressScript, CreditCheckScript, OwnerScript],
  services: [bindClass(AccountServiceToken, AccountService)],
  translations: [account_creditLimitTooHigh],
});
```

A script is a small class with one task. It implements only the handlers it needs and never calls `addOnChange`,
`addOnSave` and so on itself, and never touches the global `Xrm`:

```ts
export class AddressScript implements IOnLoad<Form>, IOnSave<Form>, IOnChange<Form> {
  static readonly scriptName = "AddressScript";
  static readonly inject = [Tokens.Logger, AccountServiceToken] as const;
  constructor(
    readonly logger: ILogger,
    private readonly accounts: IAccountService,
  ) {}

  readonly onChange: FieldHandlers<Form> = [
    on([Account.Fields.Name, Account.Fields.Address1_Line1], this.updateDescription),
    on([Account.Fields.ParentAccountId], this.loadParentData, true),
    runOnLoad(on([Account.Fields.CreditLimit], this.updateLimitVisibility)),
  ];
  // onLoad, onSave, updateDescription, loadParentData ...
}
```

| Area             | Handlers                                                                                                    |
| ---------------- | ----------------------------------------------------------------------------------------------------------- |
| Form             | `onLoad` (once per form instance), `onDataLoad` (every data load), `onSave` (before saving), `onPostSave`   |
| Columns          | `onChange` (list)                                                                                           |
| Lookups          | `onPreSearch`, `onLookupTagClick` (lists)                                                                   |
| Controls         | `onOutputChange` (list)                                                                                     |
| Tabs             | `onTabStateChange` (list)                                                                                   |
| Subgrids         | `onSubgridLoad` (list)                                                                                      |
| Business process | `onPreStageChange`, `onStageChange`, `onStageSelected`, `onPreProcessStatusChange`, `onProcessStatusChange` |

Key behaviour:

- Further OnLoad events of the same form instance (after save or refresh) are ignored for registration; later data
  loads reach `onDataLoad`.
- **Order:** scripts run after the scripts they inject and after those in `static runsAfter`; otherwise in the order
  of the `scripts` list. Returned promises are awaited before the next handler starts.
- **Isolation:** a failing handler is logged with the script name and does not stop other scripts. A failure while
  starting is shown as a form notification; the form stays usable. `verifyFormEntry(config)` checks a configuration
  for cycles and missing registrations in a unit test.
- **Saving:** `context.preventDefault(error?)` cancels the save; a `D365Error` shows its translated text as a form
  notification.
- **Asynchronous OnLoad/OnSave:** the platform awaits them only when the app settings "Async onload handler" and
  "Async save handler" are enabled, and waits at most 10 seconds. A warning `formRuntime.saveSlow` is logged when all
  `onSave` handlers together exceed `saveWarningMs` (default 2000 ms).
- `setValue` does not raise OnChange; inject `Tokens.FieldWriter` and call `setAndNotify(name, value)`.
- **Commands:** command bar actions use `createCommand` with `PrimaryControl` as first parameter.
- **Logging:** through the injected `ILogger`; `ConsoleLogger` defaults to `warn`, raised with the query string
  parameter `d365tools.log=debug` or the local storage item `d365tools.log`. Every form load gets a correlation id.

Built-in DI tokens: `Tokens.Logger`, `Tokens.FormContext`, `Tokens.ExecutionContext`, `Tokens.Translator`,
`Tokens.WebApi`, `Tokens.UserSettings`, `Tokens.FieldWriter`, `Tokens.PrimaryControl`. Services are registered with
`bindClass`, `bindValue` or `bindFactory`.

## Typed Web API client

```ts
const filters = createFilters(accountTable);

const accounts = await client.retrieveMultiple(accountTable, {
  columns: ["name", "revenue", "primarycontactid"], // required
  filter: filters.and(filters.startswith("name", "Con"), filters.gt("revenue", 1000)),
  orderBy: [{ field: "name" }],
  top: 50,
  formattedValues: true,
});

const id = await client.create(accountTable, {
  name: "Contoso",
  primarycontactid: bindLookup(contactTable, contactId),
});
```

Filters: `eq ne gt lt ge le contains startswith endswith isNull isNotNull and or not`. Errors are `D365Exception`s
with `webapi.*` keys. `registerWebApi(container)` registers `WebApiTokens.Client`; in PCF register `context.webAPI`
as `WebApiTokens.Transport`.

## Unified validation

Validation rules are written **once in TypeScript**. They run in form scripts and, from the same source, in plug-ins
through [Jint](https://github.com/sebastienros/jint) (`D365Tools.Runtime.Validation`).

```ts
// account.rules.ts
export const AccountTable = defineTable("account", {
  name: "string",
  creditlimit: "number",
  revenue: "number",
  numberofemployees: "number",
});

export const accountRules = ruleSet(AccountTable, [
  required("name"),
  maxLength("name", 160),
  range("creditlimit", { min: 0, max: 50_000 }),
  when((account) => (account.revenue ?? 0) >= 1_000_000, required("numberofemployees")),
]);
```

- Combinators: `required`, `maxLength`, `range`, `pattern` (flags `i` and `m` only), `when`, `crossField`, `all`.
  Rules return failures `{ key, args, field? }`, never text.
- **Form:** `createValidationScript<AccountMainForm>(accountRules)` validates on change and on save.
- **Plug-in:** a rules entry is built with `createValidationBundleConfig` into `validation-rules.js`, embedded into
  the plug-in assembly and run with `RecordValidator` (new engine per validation, limits: 2 s, 1,000,000 statements,
  recursion 64, 32 MB, 250 ms per regular expression).
- Rule files must stay deterministic and Jint-compatible: no clock, random, `Intl`, globals, network, `async`.
  `validationRulesLintConfig()` enforces this in ESLint.
- **Parity:** shared test vectors run against the TypeScript sources, the built bundle and the .NET host.
- The plug-in sandbox smoke test is still open (ADR 0042).

Details: [@d365tools/validation](https://github.com/aublue/Dynamics365Tools/blob/main/src/runtime/ts/validation/README.md),
[D365Tools.Runtime.Validation](https://github.com/aublue/Dynamics365Tools/blob/main/src/runtime/dotnet/D365Tools.Runtime.Validation/README.md).

## i18n

- All user-visible texts and errors are keys in `i18n/<language>.json` (template: `en`, `de`). `dvt gen` generates
  one exported catalog entry per key (`defineEntry`, tree-shaken), checked placeholders, and C# keys for plug-ins.
- Fallback chain: requested language, its base languages (`de-at` then `de`), the fallback language `en`, then the
  key itself. Error messages have the format `text (code)`.
- The TypeScript language provider maps the user's `languageId` (1033 `en`, 1031 `de`, plus a few common languages).
- Add a key with `dotnet tool run dvt -- new i18n-key <dotted.key> --en "..." --de "..."`, then `npm run gen`.

Decisions: [ADR 0015](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0015-i18n.md),
[ADR 0029](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0029-i18n-runtime-behaviour.md),
[ADR 0030](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0030-i18n-generator.md).

## Web resource build

`@d365tools/webresource-build` provides the webpack configuration factories:

- One self-contained file per form, deterministic output, entries discovered automatically; no hashes in file names,
  no dynamic chunks, no source maps in production bundles.
- The build writes `registration-summary.json` (version 1) into the output folder; `dvt solution mapping`,
  `dvt push web` and `dvt solution export` read it.
- **Budgets:** 40 KB minified per form entry, 16 KB for the validation bundle.

Template commands:

```bash
npm run build --workspace frontend        # production bundles, size budgets
npm run build:dev --workspace frontend    # readable bundles with source maps, for debugging only
dotnet tool run dvt -- push web --webresources frontend/dist/Main/WebResources --dry-run
```

## ESLint rules

`@d365tools/eslint-plugin`:

| Rule                         | Reports                                                                                     | Fix                                  |
| ---------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------ |
| `no-string-attribute-access` | `getAttribute("name")`, `getControl("name")` with a string literal                          | Generated form types and constants   |
| `no-xrm-page`                | `Xrm.Page`                                                                                  | The `formContext` of the execution   |
| `no-sync-xhr`                | `request.open(method, url, false)`                                                          | Typed Web API client, `await`        |
| `no-parent-dom`              | `parent.document`, `top.document`, `window.parent`, `window.top`, `document.getElementById` | Client API through the `formContext` |

The repository also uses `@microsoft/eslint-plugin-power-apps`. `formScriptLintConfig()` of
`@d365tools/form-runtime/eslint` turns off `@typescript-eslint/unbound-method` only for form-script files, because
handler lists name methods that the loader binds.

## Testing

`@d365tools/xrm-fake` fakes the model-driven apps client API for Vitest; it implements the types from `@types/xrm`.

```ts
import { createFormContext } from "@d365tools/xrm-fake";

const form = createFormContext({
  entityName: "account",
  primaryAttribute: "name",
  attributes: {
    name: { type: "string", value: "Contoso", requiredLevel: "required" },
    creditlimit: { type: "money", value: 0 },
  },
  userSettings: { languageId: 1031 },
});
```

- A form context from a short declarative description (columns, controls, tabs, sections).
- Helpers to fire form events (OnLoad, OnSave, OnChange, PreSearch, TabStateChange, subgrid OnLoad, ...) and inspect
  notifications, filters and visibility.
- An in-memory `Xrm.WebApi` with call counting and failure injection; recording stubs for `Xrm.Navigation` and
  `Xrm.Utility`.

Test each script through its handlers and the whole form through its entry. Coverage gate: 90 %.

Details: [xrm-fake README](https://github.com/aublue/Dynamics365Tools/blob/main/src/testing/ts/xrm-fake/README.md).

## Client API coverage

[docs/client-api-coverage.md](https://github.com/aublue/Dynamics365Tools/blob/main/docs/client-api-coverage.md) is
generated (`npm run docs:client-api`) and inventories 422 members of the model-driven apps Client API. Totals:

| Column                                   | Count                     |
| ---------------------------------------- | ------------------------- |
| Documented for 9.1 on-premises           | 355 (84 %)                |
| Typed runtime (`yes` / `yes` or `partial`) | 51 / 145 (34 %)         |
| `xrm-fake` (`yes` / `yes` or `partial`)  | 223 / 261 (62 %)          |
| Tested                                   | 276 (65 %)                |

No client-side member has been verified against a real Dataverse or CRM environment yet. The document lists the top
20 gaps, for example option set filtering per control, lookup custom filters, subgrid rows and view switching, quick
view controls, business process flow navigation and custom API calls through `Xrm.WebApi.online.execute`.
