# Plug-in Development

Plug-ins are written against the runtime `D365Tools.Runtime.Plugins`, declare their registration with attributes,
are checked by the analyzers `D365Tools.Analyzers`, and are tested on Linux with `D365Tools.Testing` and
`D365Tools.Testing.Data`. All of these are MIT licensed.

Sources: [Runtime.Plugins README](https://github.com/aublue/Dynamics365Tools/blob/main/src/runtime/dotnet/D365Tools.Runtime.Plugins/README.md),
[Analyzers README](https://github.com/aublue/Dynamics365Tools/blob/main/src/runtime/dotnet/D365Tools.Analyzers/README.md),
[template backend README](https://github.com/aublue/Dynamics365Tools/blob/main/templates/dataverse-project/backend/README.md),
ADRs [0017](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0017-plugin-attribute-registration.md),
[0037](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0037-plugin-runtime-and-test-library-tfms.md),
[0041](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0041-plugin-registration-attributes-and-manifest.md),
[0052](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0052-registration-check-source-generator.md).

## Runtime

`D365Tools.Runtime.Plugins` provides `PluginBase` with a per-execution composition root, fluent execution-context
checks (message, stage, mode, table, images, depth, re-entry, changed columns), typed accessors, keyed and translated
errors, and the registration attributes.

It is a **source package**: it ships C# sources and an MSBuild file instead of an assembly, so the runtime is compiled
into the plug-in assembly.

| Target    | What is compiled in                                                                                                   |
| --------- | --------------------------------------------------------------------------------------------------------------------- |
| `net462`  | The assembly Dataverse loads: plug-in runtime, error and translation runtime, compiler attribute polyfills. The signed assembly depends on nothing but the plug-in SDK. |
| `net11.0` | The unit-test flavour: plug-in runtime; errors and translations come from the `D365Tools.Runtime.Errors` package.     |

```xml
<ItemGroup Condition="'$(TargetFramework)' == 'net462'">
  <PackageReference Include="Microsoft.CrmSdk.CoreAssemblies" />
</ItemGroup>
<ItemGroup Condition="'$(TargetFramework)' != 'net462'">
  <PackageReference Include="Microsoft.PowerPlatform.Dataverse.Client" />
</ItemGroup>
<ItemGroup>
  <PackageReference Include="D365Tools.Runtime.Plugins" />
  <PackageReference Include="D365Tools.Analyzers" PrivateAssets="all" />
</ItemGroup>
```

The sources need `Nullable` enabled and `LangVersion` `latest`. Set `D365ToolsRuntimePolyfills` to `false` if the
project defines the nullable and `init` polyfills itself. A project from `dotnet new dataverse-project` is set up this
way.

## `PluginBase`

Registration attributes on a `partial` plug-in class are the single source of its registration. The source generator
in `D365Tools.Analyzers` derives the context check from them, and `PluginBase` runs it before `Execute`: message,
table, stage, mode and the images of the step. Only business conditions are left to the plug-in:

```csharp
[PluginStep(PluginMessage.Update, Account.EntityLogicalName, PluginStage.PreOperation,
    FilteringAttributes = new[] { Account.Fields.Name })]
[PluginImage(PluginImages.PreImage, PluginImageType.Pre, Account.Fields.Name)]
public sealed partial class AccountNamePlugin : PluginBase
{
    protected override void Execute(PluginExecution execution)
    {
        if (!execution.Context.Expect().NotReentrant().ShouldRun())
        {
            return;
        }

        Account pre = execution.Context.GetPreImage<Account>();
    }
}
```

Without attributes, the same checks are stated by hand with the fluent expectation:

```csharp
public sealed class AccountPlugin : PluginBase
{
    protected override void Execute(PluginExecution execution)
    {
        var context = execution.Context;
        context.Expect()
            .Message(PluginMessage.Update)
            .Stage(PluginStage.PreOperation)
            .Mode(PluginMode.Synchronous)
            .Entity<Account>()
            .NotReentrant()
            .HasPreImage(AccountImages.PreImage)
            .Validate();

        Account target = context.GetTarget<Account>();
        Account pre    = context.GetPreImage<Account>();
    }
}
```

- A wrong registration (message, stage, mode, table, target, images) throws a translatable error.
- Conditions such as `ChangedAny`, `ChangedAll`, `MaxDepth` and `NotReentrant` end the plug-in silently when checked
  with `ShouldRun()`:

  ```csharp
  if (!context.Expect().Entity<Account>().ChangedAny(Account.Fields.Name).ShouldRun())
  {
      return;
  }

  Account merged = context.GetMerged<Account>();       // pre-image overlaid with the target, no round trip
  execution.AsUser().Update(new Account { Id = merged.Id, Description = merged.Name });
  ```

- Accessors: `GetTarget<T>()`, `GetPreImage<T>()`, `GetPostImage<T>()`, `GetMerged<T>()`, and `GetInput<T>()` /
  `SetOutput()` for custom APIs.
- Per-execution composition root (`ConfigureServices`); organization services only for an explicit identity
  (`AsUser()`, `AsInitiatingUser()`, `AsSystem()`); structured tracing.
- Errors reach the user as translated text with the error code, in the user's language:
  `throw new D365Exception(TextKeys..., new TranslationArgument("name", value))`. Unexpected exceptions show a generic
  message with the correlation id and go to the trace log.
- In the template, plug-ins derive from `ProjectPluginBase` (which adds the project texts) instead of `PluginBase`.
- Keep business rules in plain static classes (see `ScoreRules` in the template) so they test without a context.

## Registration attributes

Declared on the class; the runtime never reads them (no reflection). Enum values are the platform numbers.

| Attribute                                     | Purpose and named properties                                                                                                                                                   |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `[PluginStep(message, table, stage, mode)]`   | A step; `[PluginStep(message, stage, mode)]` for message-only steps. Named: `ExecutionOrder` (default 1), `FilteringAttributes`, `Name`, `Description`, `AsyncAutoDelete`, `RunAs` (`CallingUser`, `System`, `User`), `RunAsUserKey`, `ConfigurationKey`. Repeatable. |
| `[PluginImage(name, PluginImageType, columns...)]` | An image (`Pre`, `Post`, `Both`); the name is also the alias. Without `Step` the image belongs to every step of the class, with `Step = "<step name>"` only to that step. Repeatable. |
| `[CustomApi(uniqueName)]`                     | The class is the API's main-operation plug-in. Named: `DisplayName`, `Description`, `BindingType`, `BoundTable`, `IsFunction`, `IsPrivate`, `AllowedStepType`, `ExecutePrivilegeName`. |
| `[CustomApiRequestParameter(name, type)]`     | Repeatable; `IsOptional`, `Table`, `DisplayName`, `Description`.                                                                                                               |
| `[CustomApiResponseProperty(name, type)]`     | Repeatable.                                                                                                                                                                    |

Use early-bound constants (`Account.EntityLogicalName`, `Account.Fields.AccountNumber`,
`...Request.ParameterNames.*`). Run-as users and unsecure configuration are named by **key** (`RunAsUserKey`,
`ConfigurationKey`), so no user id or environment value is compiled into a plug-in; the per-environment mapping of
these keys is not implemented yet (deferred in ADR 0041). Secure configuration is not declared in code.

## Generated registration check

The incremental source generator `RegistrationCheckGenerator` (in `D365Tools.Analyzers`) generates, for every
`partial` class that derives from `PluginBase` and declares `[PluginStep]` or `[CustomApi]`, an override of
`RegisteredSteps` in `<Type>.RegisteredSteps.g.cs` (C# 7.3, `<auto-generated>` header).

- `PluginBase` checks the execution context against these steps after `ConfigureServices` and before `Execute`, and
  throws `plugin.expect.step`, `plugin.expect.preImage` or `plugin.expect.postImage` on a wrong registration. Any
  declared step may match.
- A custom API is checked as its message in `MainOperation`.
- To check the context by hand instead, override `CheckRegistration` with `false`.
- Target, filtering attributes, depth, re-entrancy and changed columns stay in plug-in code as conditions.

## Analyzers

`D365Tools.Analyzers` (MIT) reports early-bound and plug-in best-practice violations. Every message names the fix.
The analyzers only react when `Microsoft.Xrm.Sdk` is referenced.

| Id       | Severity | Reports                                                                                                                                                 | Fix                                                             |
| -------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| D365T001 | Error    | `Entity` indexer, `GetAttributeValue`, `SetAttributeValue`, `Contains`, `Attributes[...]` or `new Entity(...)` with a string literal                    | Generated early-bound properties or `Fields` constants          |
| D365T002 | Error    | `InputParameters["..."]`, `PreEntityImages["..."]`, `PostEntityImages["..."]` with a string literal                                                     | `GetTarget<T>()`, `GetPreImage<T>()`, `GetPostImage<T>()`       |
| D365T003 | Error    | `new ColumnSet(true)` and `ColumnSet.AllColumns = true`                                                                                                 | Explicit columns                                                |
| D365T004 | Warning  | `IOrganizationService.Create/Update/Delete/Retrieve/Execute` inside `for`, `foreach`, `while`, `do` (not the `foreach` collection or `for` initializer) | One query, or batch the requests                                |
| D365T005 | Error    | Static fields that are neither `readonly` nor `const` in classes implementing `IPlugin`                                                                 | Stateless plug-ins; create state per execution                  |
| D365T006 | Error    | `Thread.Sleep`, `Task.Run`, `async void`, `new HttpClient()` in classes implementing `IPlugin`                                                          | Synchronous code; Custom API, service endpoint or async process |
| D365T007 | Error    | `[PluginStep]` with `PluginMode.Asynchronous` outside `PluginStage.PostOperation`                                                                       | PostOperation, or a synchronous step                            |
| D365T008 | Error    | `FilteringAttributes` on a step for another message than `Update`                                                                                       | Remove the filter, or register for `Update`                     |
| D365T009 | Error    | `[PluginImage]` the platform does not provide: pre-image on `Create`, post-image on `Delete` or before `PostOperation`                                  | Other image type, or bind the image to another step with `Step` |
| D365T010 | Error    | Step without a table for a message that works on table rows (`Create`, `Update`, `Delete`, `Assign`, `SetState`, ...)                                   | Table from the generated `EntityLogicalName`                    |
| D365T011 | Error    | Two `[PluginStep]` with the same message, table and stage on one class                                                                                  | Remove the duplicate                                            |
| D365T012 | Error    | `AsyncAutoDelete` on a synchronous step, `RunAs = User` without `RunAsUserKey` (or the other way round), a step in `MainOperation`                      | Consistent options; `[CustomApi]` for the main operation        |
| D365T013 | Error    | `[PluginImage]` whose `Step` names no step of the class, or that lists no columns                                                                       | A step `Name`; explicit columns from `Fields` constants         |
| D365T014 | Error    | Registration attributes on a class that does not implement `IPlugin`                                                                                    | Derive from `PluginBase`                                        |
| D365T015 | Error    | `[PluginStep]` or `[CustomApi]` on a `PluginBase` class that is not partial (or is generic, or nested in such a type)                                   | `partial` class, nested only in partial classes                 |

Constants and variables used as keys are allowed. Generated code (`*.g.cs`, `*.generated.cs`, files with an
`<auto-generated>` header) is not analyzed. D365T004 is a warning by default; raise it with `.editorconfig`:

```ini
[*.cs]
dotnet_diagnostic.D365T004.severity = error
```

Reference while unpublished:

```xml
<ItemGroup>
  <ProjectReference Include="path/to/D365Tools.Analyzers.csproj"
                    OutputItemType="Analyzer" ReferenceOutputAssembly="false"
                    SetTargetFramework="TargetFramework=netstandard2.0" />
</ItemGroup>
```

Analyzer ids D365T016 to D365T024 are reserved for the proposed [Kubernetes Handlers](Kubernetes-Handlers).

## Testing

### `D365Tools.Testing` – context and runner

Multi-targets `net462` and `net11.0`. Build an execution context, run the plug-in, inspect what it did:

```csharp
var target = new Account { Id = Guid.NewGuid(), Name = "Contoso" };

var context = new PluginContextBuilder()
    .Message("Update")
    .Stage(PluginStage.PreOperation)
    .Mode(ExecutionMode.Synchronous)
    .Target(target)                       // also sets PrimaryEntityName and PrimaryEntityId
    .PreImage("PreImage", new Account { Name = "Before" })
    .Build();

var service = Substitute.For<IOrganizationService>();
var result = PluginRunner.Execute<MyPlugin>(context, service, unsecureConfiguration: "a", secureConfiguration: "b");

result.ThrowIfFailed();                              // or inspect result.Exception
result.Provider.Tracing.AssertContains("updated");
```

- Defaults: post-operation, synchronous, depth 1, fresh random ids, initiating user equal to the user, creation time
  now (UTC). Parent contexts model a plug-in that triggered another operation (`ParentContext(...)`).
- `FakeServiceProvider` serves the context (every interface version), `ITracingService`,
  `IOrganizationServiceFactory`, `IServiceEndpointNotificationService` and the telemetry `ILogger`.
- Recording services: `RecordingTracingService`, `RecordingOrganizationServiceFactory`
  (`AssertRequestedForUser(id)`, `AssertRequestedForSystem()`), `RecordingNotificationService`, `RecordingLogger`.
- `PluginStage` of the test library includes `MainOperation` for custom APIs. A test file that imports both the
  runtime and the test namespaces aliases it: `using TestStage = D365Tools.Testing.PluginStage;`.

Details: [D365Tools.Testing README](https://github.com/aublue/Dynamics365Tools/blob/main/src/testing/dotnet/D365Tools.Testing/README.md).

### `D365Tools.Testing.Data` – in-memory `IOrganizationService`

Keeps rows in memory, behaves like Dataverse for the supported messages, reports faults with the documented Dataverse
error codes and counts round trips:

```csharp
var service = new InMemoryOrganizationService(new InMemoryServiceOptions { UtcNow = () => fixedTime });
service.Seed(new Account { Id = accountId, Name = "Contoso" });   // arrange; not counted as round trips

new AccountService(service).Rename(accountId, "Fabrikam");        // code under test

Assert.AreEqual("Fabrikam", service.Rows<Account>().Single().Name); // inspect; not counted
service.Diagnostics.AssertRoundtrips(1);
```

`RegisterRequestHandler` stubs other messages (for example custom APIs). Reads with `ColumnSet(true)` work but add a
warning to `Diagnostics.Warnings`. Details:
[D365Tools.Testing.Data README](https://github.com/aublue/Dynamics365Tools/blob/main/src/testing/dotnet/D365Tools.Testing.Data/README.md).

In the template, seed `usersettings.uilanguageid` (1033 English, 1031 German) to test translated errors, as
`AccountNumberPluginTests` does, and cover every branch and every error key in each language.

## Signing on Linux

Dataverse accepts only strong-name signed plug-in assemblies. `backend/Plugins/template.snk` in the template is a
**public template key** that everyone who uses the template shares; it only makes the template build. Create your own
key before you register an assembly anywhere, keep it out of public repositories and point the project at it:

```sh
dotnet build backend/Plugins -p:PluginKeyFile=/path/to/your.snk
```

(or set `PluginKeyFile` in `Plugins.csproj`). Changing the key changes the `publicKeyToken` in `registration.json`.

**OpenSSL and SHA-1:** the compiler signs with RSA-SHA1. On Linux distributions that forbid it (Fedora: error
`invalid digest`), the project sets `OPENSSL_CONF` to `Plugins/openssl-allow-sha1.cnf` for the compiler process when
the variable is not set.

## Single assembly

The `net462` assembly contains the runtime, the error and translation code and the early-bound model as source, so it
has no dependency besides the plug-in SDK and is registered as one file. Never ILMerge. Exception: the unified
validation runtime (`D365Tools.Runtime.Validation`) ships Jint and its dependencies as dependent assemblies of the
plug-in package ([ADR 0042](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0042-unified-validation-runtime.md)).

## Registration manifest

The committed `backend/Plugins/registration.json` is written from the compiled assembly:

```sh
dotnet build backend/Plugins -f net462
dvt plugin manifest backend/Plugins/bin/Debug/net462/Acme.Plugins.dll --out backend/Plugins/registration.json
```

- Format: [`schemas/plugin-registration.schema.json`](https://github.com/aublue/Dynamics365Tools/blob/main/schemas/plugin-registration.schema.json)
  (format version 1). Sorted lists, two-space indentation, LF; equal declarations give byte-equal files.
- Deterministic ids: version 5 UUIDs from `assembly:<name>`, `type:<assembly>/<type>`,
  `step:<assembly>/<type>/<message>/<table>/<stage number>`, `image:<step id>/<name>`, `customapi:<unique name>`, ...
  Mode, rank, filters and names are not part of a step id, so changing them updates the step; moving a step to
  another type, message, table or stage replaces it.
- The repository tests and CI fail while the manifest is out of date (`--check`).

See [CLI: dvt plugin](CLI-dvt-plugin).

## Push to Dev

```sh
dotnet tool run dvt -- push plugin --manifest backend/Plugins/registration.json \
  --assembly backend/Plugins/bin/Debug/net462/Acme.Plugins.dll           # plan
dotnet tool run dvt -- push plugin --manifest backend/Plugins/registration.json \
  --assembly backend/Plugins/bin/Debug/net462/Acme.Plugins.dll --apply   # execute under the lock
```

Only Dev; Test and production receive steps only through the managed solution. See
[CLI: dvt push](CLI-dvt-push#dvt-push-plugin).

## Scaffolding

```sh
dotnet tool run dvt -- new plugin <Name> --table <logical name> --message <Message>
dotnet tool run dvt -- new custom-api <unique-name>
```

Both write the class, the attribute, the expectation and a test from the reference implementations
(`AccountNumberPlugin`, `CalculateScorePlugin`). See [CLI: dvt new](CLI-dvt-new).

## Banned APIs on `net462`

[`BannedSymbols.txt`](https://github.com/aublue/Dynamics365Tools/blob/main/BannedSymbols.txt) bans APIs that .NET
Framework or the plug-in sandbox lacks (RS0030), for example `System.HashCode`, `Enumerable.ToHashSet`,
`ArgumentNullException.ThrowIfNull` (use `D365Tools.Runtime.Errors.Guard.NotNull`), `Span<T>`, module initializers and
`System.Text.Json.JsonSerializer`.
