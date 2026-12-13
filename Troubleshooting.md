# Troubleshooting / FAQ

Only problems that are documented in the repository's READMEs and ADRs are listed here. Errors are reported with a
stable **error key**; search this page for the key.

## Sign-in and connections

| Symptom / key                                   | Cause and fix                                                                                                                                                                                                                 |
| ----------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `connection.tokenCache.keyringUnavailable`      | User sign-in (device code, browser) without a Linux keyring, typically in a container. Prefer client secret, certificate or (on-premises) Windows authentication with `env:NAME` references. If you need a user sign-in, `export DVT_TOKEN_CACHE_UNENCRYPTED=1` for that shell (the cache is then stored unencrypted). See [Dev Containers](Dev-Containers#token-cache-in-the-container). |
| `keyring:NAME` does not resolve in a container  | There is no keyring in the dev container. Use `env:NAME` and forward the variable from the host.                                                                                                                              |
| `connection.profile.fileInvalid`                | The profile file contains an unknown property, for example a hand-added `"clientSecret"`. Profiles hold only references; remove the property and use `--secret-reference`.                                                    |
| Exit code 2 when adding a profile               | A plain secret was given instead of a reference. Use `env:NAME` or `keyring:NAME`.                                                                                                                                            |
| `connection.authentication.failed`              | The identity platform rejected the sign-in; the MSAL error code is in `{reason}`. Run with `--verbose` for diagnostics on standard error.                                                                                     |
| `usernamePassword` sign-in fails                | ROPC fails for accounts with MFA, federation or conditional access, and MSAL marks the API obsolete. Use another kind.                                                                                                       |
| `interactiveBrowser` redirect fails             | Register the loopback redirect `http://localhost` on the public client app.                                                                                                                                                   |
| `connection.guard.productionWriteNotAllowed`    | A write-capable session was requested for a `prod` profile without the explicit production-write switch. This is intended; Test and production are changed by the pipeline only.                                              |

## On-premises (Windows authentication)

| Symptom / key                                   | Cause and fix                                                                                                                       |
| ----------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `connection.authentication.kindUnsupported` on `dvt auth login` | The `windows` kind has no token. Use `dvt auth whoami <profile>` to test the connection.                         |
| `connection.windows.authenticationFailed`       | The server answered 401. Check `DOMAIN\user` and the secret reference.                                                              |
| Account with an empty password cannot sign in   | .NET refuses NTLM with an empty or whitespace-only password.                                                                        |
| `connection.webApi.requestUnsupported`          | The request is not in the supported list (for example `StageAndUpgradeAsync`, which 9.1 does not offer as a Web API action). See [On-Premises Dynamics 365](On-Premises-Dynamics-365#supported-requests). |
| `http` URL rejected                             | `http` is accepted only with the `windows` kind; every other kind requires `https`.                                                 |

## ALM commands

| Symptom / key                       | Cause and fix                                                                                                                                         |
| ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Exit code 4, `alm.guard.environmentNotAllowed` | `solution deploy`, `push` and `lock` (and `data import` with a profile) run only against `dev` profiles. Read-only commands need `--allow-non-dev` for other types. |
| `alm.lock.variableMissing`          | The environment variable definition for the lock (default `dvt_DeploymentLock`) does not exist. An admin creates it once per environment.             |
| Lock held by someone else           | `dvt lock status` shows the owner. Wait for expiry (`--lock-minutes`, default 15) or, with their agreement, `dvt lock release --confirm <owner>`.      |
| `alm.export.binaryMismatch`         | An exported plug-in assembly or web resource differs from the build output: Dev holds something other than the build. Build and deploy, then export. |
| Export refuses stale build outputs  | Build outputs must exist and be newer than every file below the `--source` folders. Rebuild first.                                                     |
| `alm.deploy.notManaged`             | Pipeline-mode deploy needs a managed solution zip.                                                                                                     |
| Pipeline options refused with a profile | Any of `--environment-url`, `--tenant`, `--client-id`, `--federated-token-file` switches to pipeline mode: all four are then required and profile and lock options are refused. |
| `push plugin` refuses a step        | Steps that run as another user or use a configuration key are refused until the per-environment key mapping exists. Custom APIs are not pushed.        |
| `push web` reports a missing web resource | New web resources arrive through the solution, not through `push web`.                                                                          |
| `pac solution version` crashes on Linux | Use `dvt solution version`.                                                                                                                       |
| Large first normalization diff      | Expected once when an existing solution is normalized for the first time.                                                                              |

## Plug-ins

| Symptom / key                                   | Cause and fix                                                                                                                                                       |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Build error `invalid digest` while signing (Fedora) | The distribution forbids SHA-1 signatures. The template sets `OPENSSL_CONF` to `Plugins/openssl-allow-sha1.cnf` for the compiler process when the variable is not set; do not override it with a stricter configuration. |
| `plugin.expect.step`, `plugin.expect.preImage`, `plugin.expect.postImage` | The step is registered differently from the `[PluginStep]` / `[PluginImage]` attributes (message, table, stage, mode or images). Fix the registration, or override `CheckRegistration` with `false` to check by hand. |
| D365T015                                        | The plug-in class with registration attributes is not `partial` (or is generic or nested in a non-partial type), so the registration check cannot be generated.     |
| Manifest check fails in CI                      | `registration.json` is out of date. Rebuild for `net462` and run `dvt plugin manifest ... --out backend/Plugins/registration.json`.                                 |
| `publicKeyToken` changed in `registration.json` | Expected after changing the signing key.                                                                                                                            |
| `validation.unknownTable`                       | The validation bundle has no rules for the table.                                                                                                                   |
| `validation.scriptFailed`                       | Broken bundle, script error, exceeded limits or contract violation; `reason` has the detail. For updates, register a pre-image with every column the rules read.    |

## Generators and scaffolding

| Symptom / key                          | Cause and fix                                                                                                                      |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `gen:check` fails                      | Generated files are stale. Run `npm run gen` and commit the result.                                                                |
| `generator.i18n.missingTranslation`, `placeholderMismatch`, `unusedKey` | Add the text in every language, align placeholders with the default language, or remove the key (keys starting with `public.` are exempt from the unused check). |
| `generator.config.notFound`            | No `d365tools.config.json` in the root; pass `--root` or `--config`.                                                               |
| `scaffold.file.exists`                 | `dvt new` never overwrites files. Choose another name or remove the file.                                                          |
| `scaffold.form.entryMarkerMissing`     | The form entry lost a `// dvt:imports` or `// dvt:scripts` marker comment. Restore it.                                             |
| Exit code 2 from `dvt new`             | Naming rule violated (PascalCase names, logical table names, publisher prefix of 2 to 8 lower-case characters for custom APIs).    |

## MCP server

| Symptom / key                               | Cause and fix                                                                                                                                  |
| ------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Write tools are not listed                  | Writes need `--allow-write` (and `--allow-production-write` for `prod` profiles). Customizing writes need a `dev` profile.                       |
| `mcp.write.declined`                        | The user did not confirm the elicitation dialog; nothing was written.                                                                         |
| Confirmation token rejected                 | Tokens are single use, valid 5 minutes and bound to tool, arguments and session. Repeat the exact same arguments, or request a new preview.     |
| `mcp.customizing.devOnly`                   | Customizing writes refuse every profile that is not of type `dev`.                                                                             |
| `mcp.customizing.languageNotProvisioned`    | `set_labels` accepts only provisioned language codes.                                                                                          |
| `mcp.customizing.responseTooLarge`          | The ribbon is larger than the response budget; raise `--response-budget`.                                                                      |
| `mcp.metadata.columnUnknownSuggest`         | A column name has a typo; the error carries `suggestions`.                                                                                     |
| Unknown table with `--metadata-snapshot`    | Tables that are not in the snapshot count as unknown; add them to the snapshot or use `--no-query-validation`.                                 |
| `mcp.dataverse.throttled`                   | Service protection limits; wait `retryAfterSeconds`.                                                                                           |
| Write rate limit error                      | More than `--write-rate-limit` executed writes within a minute; the error carries `retryAfterSeconds`.                                         |
| Notes, e-mails or posts are not readable    | `annotation`, `email`, `activitymimeattachment`, `post`, `postcomment` are denied by default (prompt-injection risk). `--no-default-deny` drops the defaults. |
| `plugin_trace_tail` returns nothing         | The trace table must be allowed by the access policy (`--allow-tables`).                                                                       |
| HTTP server does not start                  | A required setting is missing (`DVT_MCP_HTTP_TENANT_ID`, `DVT_MCP_HTTP_AUDIENCE`, `DVT_MCP_HTTP_DATAVERSE_URL`, `DVT_MCP_HTTP_ENVIRONMENT_TYPE`, and a role or scope). |
| HTTP request refused from a browser         | Requests with an `Origin` header are refused (no CORS).                                                                                        |
| `customizing.form.placementFailed`          | `update_form` would not render the control at the requested position; the form was not changed. Read the layout with `describe_form` and place by `before`/`after` or the `column`/`row` it reports. |
| `mcp.customizing.form.typeNotEditable`      | `update_form` changes main, quick create and quick view forms only.                                                                            |
| `capture_screenshot` is not listed          | Enable the `screenshots` toolset (`--toolsets ...,screenshots`); the hosted HTTP server never offers it.                                      |
| `browser.firefox.notInstalled`              | Run `d365tools-mcp browser install` once.                                                                                                      |
| `browser.driver.nodeMissing`                | Install Node.js or set `DVT_BROWSER_NODE` (or `PLAYWRIGHT_NODEJS_PATH`) to its executable.                                                      |
| `browser.authentication.unsupported`        | Screenshots support on-premises profiles with Windows authentication only.                                                                     |
| `mcp.screenshot.projectRootMissing`         | `save` needs the project folder; start the server with `--project-root`.                                                                       |
| `mcp.screenshot.productionBlocked`          | Screenshots of `prod` profiles need `--allow-production-screenshots`.                                                                          |
| `mcp.screenshot.languageDevOnly`            | A `language` other than the user's switches the user setting and is allowed on `dev` profiles only.                                            |
| `browser.page.timeout`, `"stable": false`   | The page did not settle in time; raise `timeoutSeconds` (5 to 300).                                                                            |

## Frontend

| Symptom                                           | Cause and fix                                                                                                                     |
| ------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Asynchronous `onSave` does not delay or cancel the save | The platform awaits OnLoad/OnSave promises only when the app settings **Async onload handler** / **Async save handler** are enabled, and at most 10 seconds. |
| Dependent `onChange` handlers do not run after `setValue` | `setValue` does not raise OnChange. Inject `Tokens.FieldWriter` and call `setAndNotify`.                                  |
| `@typescript-eslint/unbound-method` on handler lists | False positive: the loader binds handlers. Use `formScriptLintConfig()` of `@d365tools/form-runtime/eslint`.                 |
| Build fails on bundle size                        | Budgets are 40 KB per form entry and 16 KB for the validation bundle; split or remove code instead of raising them.               |
| Code using `isOnPremises` fails in tests          | `xrm-fake` follows the `@types/xrm` name `isOnPremise` (listed as a known gap in the client API coverage).                        |
| A fake member throws `XrmFakeError` / `PcfFakeError` | The member is outside the faked subset, so a test cannot pass by accident. See the client API coverage document.               |

## Dev containers

| Symptom                                    | Cause and fix                                                                                                    |
| ------------------------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| Permission problems on Fedora / SELinux    | Set `"dev.containers.dockerPath": "podman"`; the configuration disables SELinux labelling for the container.      |
| Git worktree checkout does not work        | The worktree's `.git` file points outside the workspace; the main repository must be mounted as well.            |
| `npm ci` fails in a new project container  | Before `package-lock.json` is committed, the template's post-create command runs `npm install` instead.          |
| Container uses too much host memory        | The container has no memory limit of its own; cap it with `podman update --memory 8g <container>`. Codespaces are asked for 8 GB. |
