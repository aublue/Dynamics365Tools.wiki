# On-Premises Dynamics 365

Dynamics 365 Customer Engagement **9.1 on-premises** servers that only accept Windows authentication work from Linux
with the `windows` authentication kind. The tools then use the **Web API** (`api/data/v9.1/`) with the managed .NET
NTLM implementation instead of `ServiceClient`; no Kerberos setup and no `gss-ntlmssp` are needed.

Decision: [ADR 0053](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0053-on-premises-windows-authentication-over-web-api.md).
It extends [ADR 0006 (Dataverse Online only)](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0006-dataverse-online-only.md)
for this one server version and authentication method; the guard and capabilities are the same, only the connector
differs.

## Setting up a profile

```bash
export CRM_PASSWORD='...'   # or keep it in the keyring and use keyring:NAME
dvt auth profile add onprem --kind windows --url http://crm.contoso.local/contoso \
  --username 'CONTOSO\<user>' --secret-reference env:CRM_PASSWORD --type dev
dvt auth whoami onprem
```

- The URL is the **organization root**. `http` is accepted for this kind only (on-premises IIS sites often have no
  TLS); every other kind still requires `https`.
- `username` is `DOMAIN\user` (or a UPN). The password never appears in the profile; it comes from the secret
  reference.
- `dvt auth login` does not apply (there is no token; it reports `connection.authentication.kindUnsupported`).
  `dvt auth whoami` tests the connection.
- Accounts with an empty or whitespace-only password cannot sign in, because .NET refuses NTLM without a password.
- 401 responses become `connection.windows.authenticationFailed`.

## Supported requests

The request list is **closed**: it covers everything the CLI, MCP server, ALM, configuration data, registration and
metadata tools send.

| Area            | Requests                                                                                                                       |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Data            | Create, Retrieve, RetrieveMultiple (QueryExpression, QueryByAttribute and FetchXML, all sent as FetchXML), Update, Delete (optimistic concurrency via `If-Match`), Associate, Disassociate, SetState |
| Batches         | ExecuteMultiple, ExecuteTransaction                                                                                            |
| Identity        | WhoAmI, RetrieveVersion                                                                                                        |
| Metadata        | RetrieveEntity, RetrieveAllEntities, RetrieveOptionSet, RetrieveMetadataChanges                                                |
| Solutions       | ExportSolution, ImportSolution, ImportSolutionAsync, PublishXml, PublishAllXml                                                 |
| Customizing     | The requests added for the MCP customizing and view tools (ADR 0054, ADR 0055)                                                 |

Any other request fails with **`connection.webApi.requestUnsupported`** naming it – for example
`StageAndUpgradeAsync`, which 9.1 does not offer as a Web API action. So `dvt solution deploy --stage-and-upgrade`
cannot target a 9.1 server.

## How requests are mapped

- Entities map to JSON with a per-connection metadata cache (entity set, primary id, column types, lookup navigation
  properties). Lookups are written as `@odata.bind` and cleared with `DELETE .../$ref`, because 9.1 rejects a null
  bind.
- Metadata responses are read into the SDK metadata types; `RetrieveEntity` with attributes fetches the option sets of
  choice, state, status and yes/no columns in one extra `$batch`.
- **ExecuteTransaction** is one `$batch` change set (atomic). **ExecuteMultiple** runs its requests one after another
  with the SDK fault semantics (`ContinueOnError`, `ReturnResponses`), so it costs one round trip per request.
- A GET longer than 2048 characters (large FetchXML) is sent inside a `$batch`.
- Web API errors become `FaultException<OrganizationServiceFault>` with the Dataverse error code, so callers that
  inspect fault codes keep working.
- `DateOnly` columns are written as UTC date-times.

## Live smoke tests

`npm run test:live` runs the smoke tests in
[`tests/integration/D365Tools.OnPremises.Smoke`](https://github.com/aublue/Dynamics365Tools/tree/main/tests/integration/D365Tools.OnPremises.Smoke)
against a real server when these variables are set; otherwise they are skipped:

| Variable              | Meaning                    |
| --------------------- | -------------------------- |
| `D365T_LIVE_URL`      | Organization root URL      |
| `D365T_LIVE_USER`     | `DOMAIN\user`              |
| `D365T_LIVE_PASSWORD` | Password                   |

The tests **create and delete records and import a small solution**, so use a development organization only. They are
not part of `check:full`. The dev container forwards the three variables from the host.

What they cover:

| Area                    | Smoke tests                                                                                                                                                         |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Web API client          | WhoAmI and RetrieveVersion; RetrieveEntity, RetrieveMetadataChanges (index and delta), RetrieveOptionSet; CRUD with typed values; stale row version; lookups, link entities, aliased values and clearing; paging and long queries; ExecuteMultiple; ExecuteTransaction rollback; associate and disassociate; SetState; unmanaged solution export and `ImportSolutionAsync`; translated error for an unsupported request |
| MCP customizing tools   | Ribbon export and import round trip; labels in German and back; external values of local and global choices                                                         |
| MCP view tools          | Create, edit, default, copy and delete a view, then restore                                                                                                         |
| MCP form tools          | Change the main form through `update_form`; with `D365T_LIVE_BROWSER`, open it in Firefox and check that every control renders where `describe_form` says           |
| MCP `capture_screenshot` | With `D365T_LIVE_BROWSER`: record form, tab, control with mask, view with masked column, command bar, default dashboard, form in German (user language restored)     |

The MCP tests expect a prepared test table and developer solution in the organization (see the test sources). More
optional variables: `D365T_LIVE_BROWSER` (run the browser checks), `D365T_LIVE_HOST_ADDRESS` (address of the host for
labs without DNS) and `D365T_LIVE_SCREENSHOTS` (folder for screenshots, page markup and measured boxes).

## Scope and limits

- Only 9.1 with Windows authentication (NTLM or Negotiate on IIS) is covered. Claims-based (IFD/ADFS) on-premises
  servers could use the OAuth kinds instead; that is listed as a revisit point, not implemented.
- The hosted MCP server keeps its app-only kinds and does not use the `windows` kind.
- The client API coverage document lists which client-side members are documented for 9.1 (355 of 422).
