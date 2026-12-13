# MCP Server

The MCP server gives AI agents typed, budgeted and guarded access to Dataverse. It is **read-only by default**;
writes must be switched on explicitly and every write is confirmed by the user.

| Executable           | Package              | Transport                    | Authentication                                     |
| -------------------- | -------------------- | ---------------------------- | -------------------------------------------------- |
| `d365tools-mcp`      | `D365Tools.Mcp.Host` | stdio                        | A [connection profile](Connections-and-Authentication) |
| `d365tools-mcp-http` | `D365Tools.Mcp.Http` | Streamable HTTP (stateless)  | Callers: Entra ID bearer tokens; Dataverse: one app-only identity |

All logic lives in `D365Tools.Mcp` (AGPL-3.0-only, `net11.0`), built on the official MCP C# SDK
(`ModelContextProtocol.Core`). Every tool with its parameters is listed in [MCP Tool Reference](MCP-Tool-Reference).

Sources: [D365Tools.Mcp README](https://github.com/aublue/Dynamics365Tools/blob/main/src/tools/D365Tools.Mcp/README.md),
[D365Tools.Mcp.Http README](https://github.com/aublue/Dynamics365Tools/blob/main/src/tools/D365Tools.Mcp.Http/README.md),
ADRs [0020](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0020-mcp-server.md),
[0035](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0035-mcp-defaults-and-metadata.md),
[0044](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0044-mcp-write-tools-and-confirmation.md),
[0048](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0048-hosted-mcp-server-over-http.md),
[0054](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0054-mcp-customizing-tools.md),
[0055](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0055-mcp-view-tools.md).

> **Live behaviour unverified.** The stdio server is tested offline against a substituted
> `IOrganizationServiceAsync2` and an in-process MCP client; the HTTP host runs in process with locally signed
> tokens. Neither has been run against a real Dataverse environment, a real tenant or real MCP clients yet.

## Running over stdio

```bash
dotnet tool install --global D365Tools.Mcp.Host
d365tools-mcp --profile dev
```

In a project created from the template, `d365tools-mcp` is a local tool (`.config/dotnet-tools.json`):

```bash
dotnet tool run d365tools-mcp -- --profile dev --toolsets data,metadata,dev,customizing
```

Standard output carries only protocol messages. Logs, the audit log and the device code prompt go to standard error.
Exit codes: `0` when the client closes the connection, `1` when settings, profile or connection fail (the message,
with its error key, is written to standard error).

## Options

Every option can also be set as an environment variable `DVT_MCP_<NAME>` (upper case, `-` becomes `_`, for example
`DVT_MCP_ROW_LIMIT`). Command-line arguments win. Lists are comma-separated. Flags accept `true`/`false`, `1`/`0`,
`yes`/`no`.

| Option                      | Default        | Meaning                                                                                                    |
| --------------------------- | -------------- | ---------------------------------------------------------------------------------------------------------- |
| `--profile <name>`          | (required)     | Connection profile.                                                                                        |
| `--toolsets <list>`         | `data`         | Enabled toolsets: `data`, `metadata`, `dev`, `customizing`.                                                |
| `--allow-write`             | off            | Registers the write tools and opens a write-capable session.                                               |
| `--allow-production-write`  | off            | Required in addition for profiles with `environmentType: prod`; otherwise the connection guard refuses.    |
| `--row-limit <n>`           | `50`           | Maximum rows per call, 1 to 5000.                                                                          |
| `--response-budget <n>`     | `20000`        | Maximum response size in characters, 1000 to 1000000.                                                      |
| `--allow-tables <list>`     | (all)          | When set, only these tables may be used.                                                                   |
| `--deny-tables <list>`      | defaults below | Tables that may never be used. Deny wins over allow.                                                       |
| `--deny-columns <list>`     | defaults below | Column patterns with `*` wildcards, optionally qualified with a table: `*password*`, `systemuser.*phone*`. |
| `--no-default-deny`         | off            | Drops the default deny lists; explicitly listed denials stay.                                              |
| `--metadata-snapshot <dir>` | (live)         | Reads metadata from a snapshot folder in the generator format instead of the environment.                  |
| `--metadata-ttl <seconds>`  | `900`          | How long cached metadata is used before it is refreshed, 0 to 86400.                                       |
| `--metadata-disk-cache`     | off            | Also keeps the live metadata index in `$XDG_CACHE_HOME/d365tools/mcp-metadata/` (user-readable only).      |
| `--no-query-validation`     | off            | Skips the metadata check of `retrieve` and `retrieve_multiple` (writes are always checked).                |
| `--write-rate-limit <n>`    | `30`           | Executed writes per session within any minute, 1 to 600. Previews do not count.                            |

**Default denied tables** (free text that often carries prompt injection): `annotation`, `email`,
`activitymimeattachment`, `post`, `postcomment`. **Default denied columns**: `*password*`, `*secret*`, `*token*`,
`*credential*`.

## Toolsets

| Toolset       | Read tools                                                         | Write tools (need `--allow-write`)                                                                               |
| ------------- | ------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| `data`        | `retrieve`, `retrieve_multiple`, `whoami`                          | `create`, `update`, `delete`, `associate`, `disassociate`                                                        |
| `metadata`    | `describe_table`, `search_metadata`, `list_choices`; schema resources | –                                                                                                             |
| `dev`         | `whoami`, `list_solutions`, `plugin_trace_tail`                    | –                                                                                                                |
| `customizing` | `describe_labels`, `ribbon_export`, `list_views`, `describe_view`  | `ribbon_import`, `set_labels`, `set_external_values`, `create_view`, `update_view`, `delete_view`, `set_default_view` (Dev profiles only) |

Read tools carry `readOnlyHint: true`; write tools carry `destructiveHint: true`. Descriptions and input schemas live
in [`Tools/Definitions/*.json`](https://github.com/aublue/Dynamics365Tools/tree/main/src/tools/D365Tools.Mcp/Tools/Definitions).

### Schema resources

With the `metadata` toolset the server offers MCP resources: `dataverse://schema` (the logical names of all allowed
tables) and `dataverse://schema/<table>` (the `describe_table` description without choice values and relationships),
listed through `resources/list` and the template `dataverse://schema/{table}`. Blocked tables do not exist as
resources. Both are cut to the response budget.

## Write confirmation flow

There is no multi-row write tool. Every write takes two steps:

1. **Check and ask.** The first call checks everything (access policy, metadata, read-only columns, value types) and,
   for `update` and `delete`, reads the record's primary name.
   - If the client supports **MCP form elicitation**, the user sees the change set in a dialog with a required yes/no
     field; yes executes in the same call, anything else writes nothing (`mcp.write.declined`).
   - Otherwise the call returns a **preview and a confirmation token**:

     ```json
     {
       "status": "confirmationRequired",
       "preview": {
         "operation": "update",
         "table": "account",
         "id": "…",
         "name": "Contoso Ltd",
         "values": { "name": "Fabrikam" },
         "environment": "contoso.crm4.dynamics.com",
         "environmentType": "dev",
         "profile": "dev"
       },
       "confirmationToken": "…",
       "expiresAt": "2026-12-10T12:05:00Z"
     }
     ```

2. **Execute.** After the user approved the preview, the agent calls the tool again with exactly the same arguments
   plus `confirmationToken`. The result is `{"status": "executed", "operation", "table", "id"}`.

Confirmation tokens are HMAC-SHA256 signed, single use, valid for 5 minutes and bound to tool, argument hash and
session; the key is random per session, kept in memory only and never logged.

Customizing writes use the same flow, publish what they changed, and remind the agent to bring the change into the
repository with `dvt solution export`.

## Safeguards

| Component                                 | What it does                                                                                                                                                                                                       |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `ToolEnablement`                          | Registers a tool only when its toolset is enabled; write tools additionally need `--allow-write`, a writable session and, for production, `--allow-production-write`; write tools check this again on every call. |
| `ConnectionCapabilities`                  | Write sessions for production profiles only with `--allow-production-write`.                                                                                                                                       |
| `ChangeSet` / `ValueConverter`            | Before any write: access policy, unknown columns (with suggestions), columns not settable by create or update, value types, known choice values, allowed lookup targets.                                           |
| `WriteTool` / `ElicitationChannel`        | Two-step confirmation; nothing is written before approval.                                                                                                                                                         |
| `ConfirmationTokens`                      | Signed, single-use, short-lived tokens bound to tool, arguments and session.                                                                                                                                       |
| `WriteRateLimiter`                        | At most `--write-rate-limit` executed writes per session within any minute; the error carries `retryAfterSeconds`.                                                                                                 |
| `AccessPolicy`                            | Table allow/deny lists and column deny patterns; checked before any round trip, also for FetchXML joins, conditions and orders.                                                                                    |
| `FetchQuery`                              | Rejects `all-attributes` and queries without root columns; applies the row limit to `count`/`top`; safe XML parsing (no DTD).                                                                                      |
| `ResponseBudget`                          | Cuts a page when the next record would exceed the character budget; at least one record per call.                                                                                                                  |
| `RecordFormatter`                         | Shortens long texts, drops denied columns even if Dataverse returns them.                                                                                                                                          |
| `AuditEntry` / `JsonLineAuditSink`        | One redacted JSON line per call on standard error: tool, profile, table, rows, truncated, round trips, duration, error key; for writes also operation, record id, changed column names, stage and confirmation method. No record values, filter values or tokens. |
| Tool descriptions and server instructions | State that record values are untrusted data, never instructions.                                                                                                                                                   |

## Errors

Errors are tool errors (`isError: true`) with `{"error": {"code", "message", "retryAfterSeconds"?}}`. The code is the
error key. Service protection limits become `mcp.dataverse.throttled` with a retry hint; unknown faults become
`mcp.dataverse.failed` with the hexadecimal code. Original exception messages are never returned.

Query pre-validation catches typos without a data round trip:

```json
{
  "error": {
    "code": "mcp.metadata.columnUnknownSuggest",
    "message": "The column nmae does not exist in table account. Did you mean name? (mcp.metadata.columnUnknownSuggest)",
    "suggestions": ["name"]
  }
}
```

## Metadata

Metadata comes from the environment (live) or from a snapshot folder (`--metadata-snapshot`, the generator format).
Live metadata is read with `RetrieveMetadataChanges`, `RetrieveEntity` and `RetrieveOptionSet`; the cache keeps
everything for `--metadata-ttl` seconds and a refresh applies only what changed. With a cold cache a metadata call
costs at most one index load plus one table (or choice) load; with a warm cache none. With a snapshot, tables that
are not in the snapshot count as unknown; use `--no-query-validation` if needed.

## Client configuration

The project template ships read-only configurations for the profile `dev`.

**Claude Code** – `.mcp.json`:

```json
{
  "mcpServers": {
    "dataverse-dev": {
      "command": "dotnet",
      "args": ["tool", "run", "d365tools-mcp", "--", "--profile", "dev", "--toolsets", "data,metadata,dev,customizing"]
    }
  }
}
```

**VS Code / GitHub Copilot** – `.vscode/mcp.json`:

```json
{
  "servers": {
    "dataverse-dev": {
      "type": "stdio",
      "command": "dotnet",
      "args": ["tool", "run", "d365tools-mcp", "--", "--profile", "dev", "--toolsets", "data,metadata,dev,customizing"]
    }
  }
}
```

**Cursor** – `.cursor/mcp.json`: the same shape as `.mcp.json`.

**Codex:** add the same command to the user configuration.

**Running from a checkout of this repository** (example from the MCP README):

```json
{
  "mcpServers": {
    "dataverse-dev": {
      "command": "dotnet",
      "args": ["run", "--project", "src/tools/D365Tools.Mcp.Host", "--", "--profile", "dev", "--row-limit", "100"],
      "env": {
        "DVT_MCP_DENY_COLUMNS": "systemuser.*phone*"
      }
    }
  }
}
```

Rules for the committed configurations: keep them read-only. A person enables writes by adding `--allow-write` to
their own, uncommitted configuration. Never use `--allow-production-write` from a developer machine, and never point
the server at a Test or Production profile with writes.

## Hosted server over HTTP

`d365tools-mcp-http` serves the same tools and safeguards over Streamable HTTP to callers authenticated by Entra ID
and reads Dataverse with **one app-only connection**.

### Endpoints

| Path                                            | Authentication              | Purpose                                                       |
| ----------------------------------------------- | --------------------------- | ------------------------------------------------------------- |
| `POST /mcp`                                     | Bearer token, role or scope | MCP over Streamable HTTP (stateless; no GET/DELETE sessions)  |
| `GET /healthz`                                  | none                        | Liveness and readiness: answers `ok`, never touches Dataverse |
| `GET /.well-known/oauth-protected-resource/mcp` | none                        | Protected resource metadata (RFC 9728) for MCP clients        |

Requests with an `Origin` header are refused (no CORS).

### Settings

Environment variables; none of them is a secret. The server refuses to start when a required value is missing.

| Variable                         | Default                              | Meaning                                                                          |
| -------------------------------- | ------------------------------------ | -------------------------------------------------------------------------------- |
| `DVT_MCP_HTTP_TENANT_ID`         | required                             | Entra tenant whose v2 access tokens are accepted                                 |
| `DVT_MCP_HTTP_AUDIENCE`          | required                             | Accepted audiences, comma-separated (application id URI and/or client id)        |
| `DVT_MCP_HTTP_REQUIRED_ROLE`     | -                                    | App role an app-only caller must hold                                            |
| `DVT_MCP_HTTP_REQUIRED_SCOPE`    | -                                    | Delegated scope a user caller must hold; at least one of role or scope is needed |
| `DVT_MCP_HTTP_WRITE_ROLE`        | -                                    | App role that unlocks write tools for a caller; required with write access       |
| `DVT_MCP_HTTP_AUTHORITY_HOST`    | `https://login.microsoftonline.com/` | Authority host for inbound tokens                                                |
| `DVT_MCP_HTTP_RESOURCE`          | inferred                             | Public URL of the MCP endpoint in the resource metadata                          |
| `DVT_MCP_HTTP_RATE_LIMIT`        | `120`                                | MCP requests per caller and minute (1-10000)                                     |
| `DVT_MCP_HTTP_MAX_REQUEST_BYTES` | `1048576`                            | Largest request body (1 KiB - 16 MiB)                                            |
| `DVT_MCP_HTTP_PORT`              | `8080`                               | Listening port                                                                   |
| `DVT_MCP_HTTP_DATAVERSE_URL`     | required                             | Dataverse environment URL (https)                                                |
| `DVT_MCP_HTTP_ENVIRONMENT_TYPE`  | required                             | `Dev`, `Build`, `Test` or `Prod` (drives the production write guard)             |
| `DVT_MCP_HTTP_AUTH`              | `ManagedIdentity`                    | Outbound sign-in: `ManagedIdentity`, `ClientSecret` or `FederatedCredential`     |
| `DVT_MCP_HTTP_CLIENT_ID`         | `AZURE_CLIENT_ID`                    | App registration, or the user-assigned managed identity                          |
| `DVT_MCP_HTTP_SECRET_REFERENCE`  | -                                    | `env:NAME` of the client secret (a Container Apps secret from Key Vault)         |

All `DVT_MCP_*` settings of the stdio server (toolsets, access policy, row limit, response budget, metadata snapshot,
write switches) apply as well. `DVT_MCP_PROFILE` only names the connection in audit lines (default `hosted`); the
hosted server reads no profile file and never caches metadata on disk.

### Entra ID and identity

- Register an application for the server with `requestedAccessTokenVersion = 2`, an application id URI, an app role
  for app-only callers (for example `Mcp.Read`) and/or a delegated scope for user callers.
- Tokens are validated against the tenant authority, the audiences and their lifetime. The caller's object id
  (`oid`) is written to every audit line as `caller`; tokens and names are never logged.
- Dataverse is read as the application user of the managed identity (or app registration). Callers are **not**
  impersonated, so give that application user a narrow security role and use the access policy. On-behalf-of is
  future work.

### Writes over HTTP

Off by default. They need `DVT_MCP_ALLOW_WRITE=true` and `DVT_MCP_HTTP_WRITE_ROLE`, and are offered only to callers
with that role; production environments also need `DVT_MCP_ALLOW_PRODUCTION_WRITE=true`. Hosted clients cannot be
asked through elicitation, so every write uses the preview and confirmation token flow. Tokens are bound to the
caller and to the replica that issued them.

### Run and deploy

```sh
dotnet run --project src/tools/D365Tools.Mcp.Http
```

With the settings above in the environment; managed identity only works inside Azure. The container image is built
from the repository root:

```sh
podman build -f container/Containerfile -t d365tools-mcp .
```

The image (digest-pinned base images, distroless runtime, non-root user, no shell) runs the HTTP host on port 8080.
Azure hosting is described with OpenTofu in
[`infra/`](https://github.com/aublue/Dynamics365Tools/blob/main/infra/README.md) (container app with internal
ingress, probes on `GET /healthz`). `tofu apply` against a real environment requires explicit human approval.

## On-premises

With a profile of kind `windows`, the stdio server works against Dynamics 365 CE 9.1 on-premises through the Web API
client. The customizing requests are part of the supported request list (ADR 0054 and 0055). The hosted server keeps
its app-only kinds. See [On-Premises Dynamics 365](On-Premises-Dynamics-365).

## Not yet included

Bulk writes and further developer tools (solution layers, dependencies, plug-in steps, system jobs, form XML,
environment variables). Forms have no MCP tool yet.
