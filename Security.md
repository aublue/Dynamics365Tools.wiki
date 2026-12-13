# Security

This page collects the security-relevant design of the toolkit. Never post secrets or personal data in issues, logs or
examples.

## Secrets

- **Profiles never contain secrets.** A secret is only given as a reference: `env:NAME` (environment variable) or
  `keyring:NAME` (Linux keyring via libsecret). The profile file rejects unknown properties, so a hand-added
  `"clientSecret"` makes it invalid. It is written atomically with owner-only permissions.
- Passing a plain secret on the command line instead of a reference is a usage error (exit code 2).
- **User tokens** are cached encrypted in the Linux keyring. An unencrypted cache is only used when
  `DVT_TOKEN_CACHE_UNENCRYPTED` is `1` or `true` (opt-in, for keyring-less containers), with a warning.
- **Pipelines** use workload identity federation (GitHub OIDC tokens); the template's workflows use no repository
  secrets and remove the token file after use.
- **Dev containers** contain no secrets; host variables are forwarded by name only, and a repository check fails if
  a secret-like variable is set to a literal value.
- **Infrastructure:** no secrets in `.tf` or `.tfvars` files; managed identity is used, secrets live in Key Vault and
  are set outside OpenTofu. `tofu apply` and `tofu destroy` against a real environment require explicit human
  approval and are never run by CI.
- The hosted MCP server's settings contain no secrets; a client secret, if used, is referenced as `env:NAME`.

## Redaction

- `SecretRedactor` and `RedactingLogger` remove tokens and secrets from log text; the Dataverse client and MSAL log
  only through them. MSAL diagnostics are logged at warning and above, without PII.
- `AccessToken.ToString()` never shows the token.
- CLI error texts come from an embedded catalog and never contain tokens or secrets; identity platform details stay in
  inner exceptions for logs only.
- The MCP audit log writes one redacted JSON line per call: no record values, filter values or tokens. The hosted
  server logs the caller's object id only; tokens and names are never logged.
- MCP confirmation tokens are never logged; their signing key is random per session and kept in memory only.

## Guarded access to Dataverse

- Connections are **read-only by default**. Production writes require an explicit switch (`AllowProductionWrite`,
  `--allow-production-write`), checked before any sign-in.
- ALM write commands accept only `dev` profiles; Test and production are reached only by the release pipeline.
- The MCP server registers write tools only with `--allow-write`, confirms every write with the user, limits the
  write rate, applies table and column deny lists (by default `annotation`, `email`, `activitymimeattachment`, `post`,
  `postcomment` and columns matching `*password*`, `*secret*`, `*token*`, `*credential*`), rejects `all-attributes`
  queries and parses XML without DTDs.
- MCP tool descriptions and server instructions state that record values are untrusted data, never instructions
  (prompt-injection defence).
- The hosted MCP server refuses requests with an `Origin` header (no CORS), limits requests per caller and request
  size, and does not impersonate callers.
- `capture_screenshot` (stdio server only) always masks the columns the access policy denies and the columns given in
  `mask`, needs `--allow-production-screenshots` for `prod` profiles, is rate-limited and audited, and routes every
  request of the page through the server's authenticated client (other hosts are blocked except the icon font CDN).
  Screenshots can still show personal data the mask does not know (timeline, images, web resources, PCF controls):
  capture test data and review an image before committing it. Images are not logged
  ([ADR 0060](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0060-mcp-screenshot-tool.md)).

See [MCP Server – Safeguards](MCP-Server#safeguards) and
[Connections and Authentication](Connections-and-Authentication#environment-types-and-guards).

## Supply chain

- **Pinned versions:** exact npm devDependency versions with `package-lock.json`; central NuGet versions
  (`Directory.Packages.props`) with locked restore (`packages.lock.json`); local .NET tools with exact versions and
  `rollForward: false`.
- **Pinned actions:** GitHub Actions are pinned by commit SHA; `persist-credentials: false` on checkout; jobs run with
  `contents: read`.
- **Pinned downloads:** gitleaks, OpenTofu and Node.js in CI and the dev container are pinned by version and verified
  by SHA-256 before use.
- **Pinned images:** container base images are pinned by digest; the server image is distroless, has no shell and
  runs as a non-root user.
- **Vulnerability audit:** NuGet audit warnings `NU1900`-`NU1904` are errors; CI runs `npm audit --audit-level=high`
  for production and all dependencies.
- **Secret scanning:** gitleaks over the full git history on every push.
- **License check:** every third-party dependency must have a license allowed for its area
  ([`license-matrix.yml`](https://github.com/aublue/Dynamics365Tools/blob/main/license-matrix.yml)). Third-party code
  is not copied into the repository.
- **Dev container features** are not used, because they download tools without a checksum the project controls.

## SBOM

`npm run pack:all` writes a CycloneDX SBOM per package to `artifacts/packages/sbom` (`dotnet-CycloneDX` per .NET
project, `cyclonedx-npm` per npm workspace); `npm run sbom` runs the SBOM step on its own. The container image carries
an SBOM reference label (`io.d365tools.sbom`). npm packages are prepared for publishing with provenance
(`publishConfig.provenance: true`).

## Plug-ins

- Plug-ins must be strong-name signed. The template's `template.snk` is a **public** key that only makes the template
  build; create your own key and keep it out of public repositories.
- Analyzers forbid static mutable state, threads, `Task.Run`, `Thread.Sleep` and `new HttpClient()` in plug-ins.
- Run-as users and configuration are named by key, so no user ids or environment values are compiled into plug-ins.
- Unified validation runs rules in Jint with limits (time, statements, recursion, memory, regex time).
