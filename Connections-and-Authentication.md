# Connections and Authentication

All tools (CLI, stdio MCP server, generators) connect to Dataverse through **connection profiles** handled by
`D365Tools.Connection`. Profiles never contain secrets; a secret is only given as a **reference**.

Sources: [D365Tools.Connection README](https://github.com/aublue/Dynamics365Tools/blob/main/src/tools/D365Tools.Connection/README.md),
[ADR 0021](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0021-authentication-separation.md),
[ADR 0032](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0032-msal-only-authentication.md),
[ADR 0053](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0053-on-premises-windows-authentication-over-web-api.md).

> **Live verification.** The `windows` kind and its Web API client (direct managed NTLM) are verified against
> Dynamics 365 CE 9.1 on-premises by the smoke tests (WhoAmI, RetrieveVersion, metadata, CRUD, lookups, paging,
> `$batch`, ExecuteMultiple, ExecuteTransaction, associate, SetState, solution export, import and publish);
> `dvt auth profile add --kind windows` and `dvt auth whoami` were verified by hand. The OAuth kinds are unit-tested
> offline only (NSubstitute fakes, an in-process fake of the identity platform): sign-in against a real Entra tenant,
> the libsecret keyring on a desktop session, managed identity on Azure and the connection to Dataverse online have
> not been verified yet.

## Profiles

Profiles live in one JSON file, by default `$XDG_CONFIG_HOME/d365tools/profiles.json`. Manage them with
[`dvt auth profile`](CLI-dvt-auth).

```json
{
  "profiles": [
    {
      "name": "dev",
      "environmentUrl": "https://contoso-dev.crm4.dynamics.com/",
      "environmentType": "dev",
      "authentication": { "kind": "interactiveBrowser", "clientId": "<public client app id>" }
    },
    {
      "name": "ci",
      "environmentUrl": "https://contoso-build.crm4.dynamics.com/",
      "environmentType": "build",
      "authentication": {
        "kind": "clientSecret",
        "tenantId": "<tenant id>",
        "clientId": "<app id>",
        "secretReference": "env:DVT_CLIENT_SECRET"
      }
    }
  ]
}
```

- The file never contains secrets. **Unknown properties are rejected**, so a hand-added `"clientSecret"` makes the
  file invalid (`connection.profile.fileInvalid`) instead of being kept.
- The file is written atomically with owner-only permissions.

Adding the same profiles from the command line:

```bash
dvt auth profile add dev --url https://contoso-dev.crm4.dynamics.com/ --kind interactiveBrowser \
  --client-id <public client app id> --type dev
dvt auth profile add ci --url https://contoso-build.crm4.dynamics.com/ --kind clientSecret \
  --tenant-id <tenant id> --client-id <app id> --secret-reference env:DVT_CLIENT_SECRET --type build
```

## Authentication kinds

| Kind                  | Required settings                                                       | Notes                                                                                                                                                    |
| --------------------- | ----------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `clientSecret`        | `tenantId`, `clientId`, `secretReference`                               | Secret from `env:` or `keyring:`, never from the profile.                                                                                                |
| `certificate`         | `tenantId`, `clientId`, `certificatePath` or `certificateThumbprint`    | PKCS#12 file (password via `secretReference`) or the current user's `My` store.                                                                          |
| `federatedCredential` | `tenantId`, `clientId`, `tokenFilePath` or `AZURE_FEDERATED_TOKEN_FILE` | Workload identity federation; the token file (for example a GitHub Actions OIDC token written by a workflow step) is re-read for every token request.    |
| `managedIdentity`     | optional `clientId` (user-assigned)                                     | Hosted scenarios only.                                                                                                                                   |
| `usernamePassword`    | `clientId`, `username`, `secretReference`                               | **Discouraged** (ROPC): fails for accounts with MFA, federation or conditional access; MSAL marks the API obsolete. Logs a warning on every use.         |
| `interactiveBrowser`  | `clientId`                                                              | System browser with loopback redirect `http://localhost` (register it on the public client app). `tenantId` defaults to `organizations`; `username` is the login hint. |
| `deviceCode`          | `clientId`                                                              | For SSH sessions and containers; the code is shown on standard error.                                                                                    |
| `windows`             | `username` (`DOMAIN\user`), `secretReference`                           | On-premises 9.1 with NTLM from Linux (managed .NET NTLM). Uses a Web API client instead of `ServiceClient`; `http` is allowed. See [On-Premises Dynamics 365](On-Premises-Dynamics-365). |

User flows (`usernamePassword`, `interactiveBrowser`, `deviceCode`) first try the cached token (silent refresh) and
sign in only when needed; concurrent requests share one sign-in.

The environment URL must be `https`; `http` is accepted only with the `windows` kind.

## Secret references

`ISecretResolver` resolves references of two forms:

| Reference      | Source                                                        |
| -------------- | ------------------------------------------------------------- |
| `env:NAME`     | Environment variable `NAME`                                   |
| `keyring:NAME` | Linux keyring (libsecret, read through `secret-tool`)         |

Passing a plain secret instead of a reference is a usage error (exit code 2). Inside a dev container there is no
keyring, so only `env:NAME` works there.

## Token cache

User tokens are cached with `Microsoft.Identity.Client.Extensions.Msal`, **encrypted in the Linux keyring**
(libsecret, schema `dev.d365tools.tokencache`). The lock file lives in `$XDG_CACHE_HOME/d365tools`.

- Without a keyring the sign-in fails with `connection.tokenCache.keyringUnavailable`.
- An **unencrypted** cache file is used only when it is switched on explicitly. The CLI and the stdio MCP server
  switch it on only when `DVT_TOKEN_CACHE_UNENCRYPTED` is `1` or `true` (any case); every other value keeps it off.
  A warning is logged when the fallback is used.
- This opt-in is meant for keyring-less environments such as dev containers. It is never set by the dev container
  configuration. Prefer non-interactive kinds with `env:NAME` references there
  ([ADR 0057](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0057-dev-containers.md)).

```bash
export DVT_TOKEN_CACHE_UNENCRYPTED=1   # only for this shell, only where no keyring exists
dvt auth login dev
```

## Environment types and guards

Every profile has an environment type: `dev`, `build`, `test` or `prod` (default `dev`).

| Guard                                    | Behaviour                                                                                                                                                                                                                           |
| ---------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Read-only by default                     | `ConnectionRequest` is read-only unless a tool asks for a write-capable session. Tools check `ConnectionCapabilities.CanWrite` before writing.                                                                                      |
| Production writes                        | A write-capable session for a profile with `environmentType: prod` requires `AllowProductionWrite`; otherwise `connection.guard.productionWriteNotAllowed` is thrown **before any sign-in**. The MCP server exposes this as `--allow-production-write`. |
| Dev-only ALM writes                      | `dvt solution deploy`, `dvt push web`, `dvt push plugin`, `dvt lock` and `dvt data import` with a profile refuse every profile that is not of type `dev` (exit code 4, `alm.guard.environmentNotAllowed`).                       |
| Read-only ALM commands on other types    | `dvt solution export`, `dvt env diff`, `dvt data export` and `dvt data diff` accept non-Dev profiles only with `--allow-non-dev`.                                                                                                    |
| Pipeline mode                            | Test and production are reached only in pipeline mode (`--environment-url`, `--tenant`, `--client-id`, `--federated-token-file`): no profile, no prompt, no lock. Used by the template's release workflow.                         |
| MCP customizing writes                   | Only on a profile of type `dev` (`mcp.customizing.devOnly`).                                                                                                                                                                       |

## Deployment lock

The shared Dev environment is changed by one caller at a time. Writing ALM commands take a **deployment lock**:

- The lock is stored as the value row of a Dataverse **environment variable**, default schema name
  `dvt_DeploymentLock`. The definition must be created once per environment by an admin; without it every locked
  command fails with `alm.lock.variableMissing`.
- The lock has one owner (a caller-chosen name from `--lock-owner` or `DVT_LOCK_OWNER` – use a name without personal
  data), an acquisition time and an expiry (`--lock-minutes`, default 15).
- A free, expired or own lock can be taken; it is released when the command ends, also after a failure.
- `dvt lock status` shows the holder; `dvt lock release --confirm <owner>` releases a foreign lock only when the
  confirmation names the current owner.

Commands that hold the lock: `dvt solution deploy` (Dev mode), `dvt push web`, `dvt push plugin`,
`dvt data import --apply` (profile mode). See [CLI: dvt lock](CLI-dvt-lock).

## Redaction and errors

- `SecretRedactor` and `RedactingLogger` remove tokens and secrets from log text; the Dataverse client and MSAL log
  only through them.
- `AccessToken.ToString()` never shows the token.
- All errors are `D365Exception`s with keys from `ConnectionErrorKeys`. Identity platform errors become
  `connection.authentication.failed` with the MSAL error code as `{reason}`; details stay in the inner exception for
  logs only.

## Hosted MCP server

The hosted HTTP server does **not** use profiles. It authenticates callers with Entra ID and connects to Dataverse
with one app-only identity (`ManagedIdentity`, `ClientSecret` or `FederatedCredential`). See
[MCP Server – Hosted over HTTP](MCP-Server#hosted-server-over-http).
