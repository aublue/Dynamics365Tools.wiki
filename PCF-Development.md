# PCF Development

PCF code components live in `pcf/` of a project made from the template, one folder per control. The reference control
is `CharacterCounter`: a text input that shows how many characters are left.

Sources: [template pcf README](https://github.com/aublue/Dynamics365Tools/blob/main/templates/dataverse-project/pcf/README.md),
[pcf-fake README](https://github.com/aublue/Dynamics365Tools/blob/main/src/testing/ts/pcf-fake/README.md),
[ADR 0043](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0043-pcf-fake-and-reference-control.md).

## Structure of a control

```
CharacterCounter/
  ControlManifest.Input.xml     manifest (version is bumped by the pipeline, not by hand)
  generated/ManifestTypes.d.ts  IInputs / IOutputs, hand-written to the shape `pac pcf` generates
  strings/*.resx                labels the manifest references (maker portal only)
  index.ts                      entry point: wires dependencies, no logic
  counter-presenter.ts          control logic; talks to the service, the view and `notifyOutputChanged`
  counter-service.ts            counting and wording, no DOM
  counter-view.ts               DOM behind `ICounterView`
  messages.ts                   texts users see (TypeScript i18n)
```

## Decisions

- **Texts** use the TypeScript i18n of the repository (`defineEntry`, typed placeholders, build-time, tree-shaken),
  like form scripts. The language comes from `context.userSettings.languageId`. The resx files only hold the labels
  the manifest references; `context.resources.getString` is not used at run time.
- **Types:** `ManifestTypes.d.ts` is written by hand because generating it needs `pac`. A test compares it with the
  manifest. Replace it with the real output when you use `pac pcf`; no code changes.
- **Build:** `npm run build` uses `createPcfConfig` of `@d365tools/webresource-build` (webpack and `ts-loader`), not
  `pcf-scripts` (custom license, heavy dependencies). Controls are found by their manifest; the output is
  `dist/<Control>/bundle.js`. The bundle ends with a small block that registers the class with
  `ComponentFramework.registerControl` when it exists. This registration contract **has not been run against a real
  environment yet**; verify it when the first control is imported into Dev.
- **Packaging** a control into a solution is not part of the template yet.
- **No `context.webAPI` in logic.** If a control needs Dataverse data, register `context.webAPI` as
  `WebApiTokens.Transport` of `@d365tools/webapi` in the entry point and inject the client.
- **Design:** no own colors or fonts; the platform theme applies. For Fluent UI components use a virtual (React)
  control later.

## Adding a control

```bash
dotnet tool run dvt -- new pcf <Namespace> <Name> --dry-run
dotnet tool run dvt -- new pcf <Namespace> <Name>
```

Or by hand: copy the folder, rename it, change `namespace`, `constructor` and the property list in the manifest, and
update `generated/ManifestTypes.d.ts` to match. Add its texts in `messages.ts` in every language.

## Testing with `@d365tools/pcf-fake`

An in-memory fake of `ComponentFramework.Context<TInputs>` and a harness that drives a control's lifecycle, designed
from `@types/powerapps-component-framework` 1.3.18. Tests use happy-dom for the DOM.

```ts
import { inputsFor, renderControl } from "@d365tools/pcf-fake";
import type { IInputs, IOutputs } from "../MyControl/generated/ManifestTypes.d.ts";

const harness = renderControl<IInputs, IOutputs>(
  MyControl,
  inputsFor<IInputs>().singleLine("value", "abc").wholeNumber("maxLength", 10),
  { userSettings: { languageId: 1031 }, strings: { greeting: "Hallo" } },
);
// init and the first updateView have run.
harness.updateInputs((inputs) => inputs.singleLine("value", "abcd")); // updateView(["value"])
harness.resize(320, 200); // updateView(["layout"])
harness.updateMode({ isControlDisabled: true }); // updateView(["mode"])
harness.outputChanges; // getOutputs() captured at every notifyOutputChanged
harness.commitOutputs(); // writes outputs into the matching inputs and renders
harness.destroy();
```

| Member         | Behaviour                                                                                                         |
| -------------- | ----------------------------------------------------------------------------------------------------------------- |
| `parameters`   | The inputs you pass; typed builders `singleLine`, `wholeNumber`, `decimal`, `twoOptions`, `optionSet`, `dateTime`, `lookup`, `dataSet`, `set`. |
| `mode`         | `isControlDisabled`, `isVisible`, `allocatedWidth/Height`, `label`; setter calls are recorded.                    |
| `userSettings` | `languageId` (default 1033), user id and name, `isRTL`, security roles, time zone offset.                         |
| `resources`    | `getString` from a map (see `parseResx`); `getResource` serves a file map.                                        |
| `formatting`   | Integer, decimal, currency and date formatting on `Intl`, dates in UTC. Others throw.                             |
| `utils`        | Scripted `getEntityMetadata`, `hasEntityPrivilege` and `lookupObjects`; every call is recorded.                   |
| `navigation`   | Recorder; confirm dialogs need scripted answers.                                                                  |
| `factory`      | `requestRender` is counted; the popup service throws.                                                             |
| `webAPI`       | In-memory store of `xrm-fake`; satisfies `IWebApiTransport` of `@d365tools/webapi`.                               |
| `client`       | Web client, online. `device` and `copilot` throw.                                                                 |

Everything outside the subset throws a `PcfFakeError`, so a test never passes by accident.

## Template commands

```bash
npm run build --workspace pcf
npm test --workspace pcf
npm run typecheck --workspace pcf
```
