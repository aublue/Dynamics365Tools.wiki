# CLI: `dvt auth`

Connection profiles and sign-in. Profiles never contain secrets; a secret is only given as a reference
(`env:NAME` or `keyring:NAME`). Concepts: [Connections and Authentication](Connections-and-Authentication).

```text
dvt auth [command] [options]

Commands:
  profile           Manage connection profiles (no secrets are stored).
  login <profile>   Sign in with a profile and cache the token.
  whoami <profile>  Run WhoAmI against the environment of a profile.
```

All commands accept the [global options](CLI-Reference#global-options) `--json`, `--verbose`, `--no-color`.

> **Live verification.** `auth profile add --kind windows` and `auth whoami` were verified by hand against Dynamics
> 365 CE 9.1 on-premises. `auth login` and the OAuth kinds against Dataverse online are unit-tested with substitutes
> only.

## `dvt auth profile`

Manage connection profiles (no secrets are stored).

| Subcommand      | Description                                                        |
| --------------- | ------------------------------------------------------------------ |
| `list`          | List the connection profiles.                                      |
| `show <name>`   | Show one connection profile.                                       |
| `add <name>`    | Add a connection profile; secrets are given as references only.    |
| `remove <name>` | Remove a connection profile.                                       |

### `dvt auth profile list`

List the connection profiles. No arguments; only the global options.

### `dvt auth profile show <name>`

Show one connection profile. `<name>` is the profile name.

### `dvt auth profile remove <name>`

Remove a connection profile. `<name>` is the profile name.

### `dvt auth profile add <name>`

| Option                                                    | Required | Default | Meaning                                                                                  |
| --------------------------------------------------------- | -------- | ------- | ---------------------------------------------------------------------------------------- |
| `--url <url>`                                             | yes      |         | The environment URL (https; http only with the windows kind for on-premises servers).    |
| `--type <build\|dev\|prod\|test>`                         |          | `dev`   | The environment type.                                                                    |
| `--kind <kind>`                                           | yes      |         | The authentication kind: `certificate`, `clientSecret`, `deviceCode`, `federatedCredential`, `interactiveBrowser`, `managedIdentity`, `usernamePassword`, `windows`. |
| `--tenant-id <tenant-id>`                                 |          |         | The tenant ID.                                                                           |
| `--client-id <client-id>`                                 |          |         | The application (client) ID.                                                             |
| `--certificate-thumbprint <certificate-thumbprint>`       |          |         | The certificate thumbprint.                                                              |
| `--certificate-path <certificate-path>`                   |          |         | The PKCS#12 certificate file.                                                            |
| `--username <username>`                                   |          |         | The user name or login hint; `DOMAIN\user` for the windows kind.                         |
| `--secret-reference <secret-reference>`                   |          |         | Where the secret is read from: `env:NAME` or `keyring:NAME`. Never the secret itself.    |
| `--token-file <token-file>`                               |          |         | The federated token file.                                                                |
| `--force`                                                 |          |         | Replace an existing profile.                                                             |

Which settings each kind needs is listed in
[Connections and Authentication – Authentication kinds](Connections-and-Authentication#authentication-kinds).

Examples:

```bash
# Interactive browser sign-in against Dev
dvt auth profile add dev --url https://contoso-dev.crm4.dynamics.com/ --kind interactiveBrowser \
  --client-id <public client app id>

# Client secret from an environment variable, for a build environment
dvt auth profile add ci --url https://contoso-build.crm4.dynamics.com/ --type build --kind clientSecret \
  --tenant-id <tenant id> --client-id <app id> --secret-reference env:DVT_CLIENT_SECRET

# On-premises 9.1 with Windows authentication (see On-Premises Dynamics 365)
export CRM_PASSWORD='...'   # or keep it in the keyring and use keyring:NAME
dvt auth profile add onprem --kind windows --url http://crm.contoso.local/contoso \
  --username 'CONTOSO\<user>' --secret-reference env:CRM_PASSWORD --type dev
```

## `dvt auth login <profile>`

Sign in with a profile and cache the token. Applies to the user flows; tokens are cached in the keyring (see
[Token cache](Connections-and-Authentication#token-cache)). For the `windows` kind there is no token, so `login`
reports `connection.authentication.kindUnsupported`; use `whoami` to test the connection.

```bash
dvt auth login dev
```

## `dvt auth whoami <profile>`

Run WhoAmI against the environment of a profile (read-only). This is the connection test for every kind, including
`windows`.

```bash
dvt auth whoami dev
dvt auth whoami dev --json
```

## Exit codes

| Code | Typical cause in `auth`                                                    |
| ---- | -------------------------------------------------------------------------- |
| 1    | Missing profile, connection failure                                        |
| 2    | Invalid command line, plain secret instead of a reference                  |
| 3    | Sign-in, secret, certificate, token file or token cache failure            |
