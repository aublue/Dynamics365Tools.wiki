# Dev Containers

The repository and every project created from the template have a [dev container](https://containers.dev) with the
pinned toolchain. Decision: [ADR 0057](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0057-dev-containers.md).
Files: [`.devcontainer/`](https://github.com/aublue/Dynamics365Tools/tree/main/.devcontainer).

## What is inside

| Item                | Repository                                                              | Template                                           |
| ------------------- | ----------------------------------------------------------------------- | -------------------------------------------------- |
| Base image          | Digest-pinned `mcr.microsoft.com/dotnet/sdk:11.0` (same as the server build image) | Byte-identical `Containerfile`          |
| Node.js             | Exact version of the `.nvmrc` major, SHA-256 verified (amd64, arm64)    | same                                               |
| OpenTofu            | Version and checksum of the CI `infra` job, SHA-256 verified            | same                                               |
| Also                | git, curl, PowerShell (from the SDK image), `unzip`                     | same                                               |
| User                | `dev` (UID 1000, no sudo), `updateRemoteUserUID`                         | same                                               |
| Post-create         | `dotnet tool restore && npm ci`                                         | `dotnet tool restore`, then `npm ci` if `package-lock.json` exists, else `npm install` |
| Caches              | Named volumes `d365tools-nuget-packages`, `d365tools-npm-cache`          | same volumes                                       |
| `hostRequirements`  | 4 CPUs, 8 GB memory, 32 GB storage                                      | 2 CPUs, 8 GB memory, 32 GB storage                 |

Dev container features are not used, because they download tools at build time without a checksum the project
controls. The `mcr.microsoft.com/devcontainers/*` images were not chosen because they add a second base to keep
pinned; Azure Linux was not chosen because the official Node.js binaries and most VS Code server tooling target glibc
distributions with apt. Only `unzip` comes from the distribution's signed package repository.

VS Code extensions: C# (`ms-dotnettools.csharp`, Roslyn language server, without C# Dev Kit, whose license terms limit
commercial use), ESLint, Prettier, EditorConfig, Vitest and OpenTofu (the template omits ESLint and Prettier). Format
on save uses Prettier with the repository configuration, the C# formatter with `.editorconfig`, and ESLint fixes on
explicit save.

## Using it

- **VS Code:** "Dev Containers: Reopen in Container".
- **Codespaces:** create a codespace (8 GB RAM recommended).
- **Podman (rootless, also on Fedora with SELinux):** set `"dev.containers.dockerPath": "podman"` in VS Code. The
  extension adds `--userns=keep-id`; the configuration disables SELinux labelling for this container
  (`--security-opt label=disable`), so no `:Z` relabel of the checkout is needed.
- **Command line:**

  ```bash
  npx devcontainer up --workspace-folder . --docker-path podman
  npx devcontainer exec --workspace-folder . --docker-path podman npm run check:fast
  ```

  To cap memory, run `podman update --memory 8g <container>`.

The `devcontainer` CLI is pinned as a root devDependency (`@devcontainers/cli`).

## Secrets

Secrets are never part of the image. The repository container forwards these host variables when they are set:

| Variable                                                | Used for                       |
| ------------------------------------------------------- | ------------------------------ |
| `D365T_LIVE_URL`, `D365T_LIVE_USER`, `D365T_LIVE_PASSWORD` | Live smoke tests (`npm run test:live`) |
| `DVT_CLIENT_SECRET`                                     | `env:` secret reference of a profile |
| `DVT_LOCK_OWNER`                                        | Owner name of the deployment lock |
| `DVT_MCP_PROFILE`                                       | Profile of the MCP server      |

The template container forwards `DVT_CLIENT_SECRET` and `DVT_LOCK_OWNER`. Export them on the host before you open the
container; unset ones arrive empty and the tools treat empty as unset. In Codespaces, set them as Codespaces secrets.

- Connection profiles must reference secrets as `env:NAME`: there is no keyring in the container, so `keyring:NAME`
  does not work.
- Copy `~/.config/d365tools/profiles.json` into the container if you need it there; it holds no secrets.

## Token cache in the container

User sign-ins (device code, browser) need a keyring for the token cache and fail in the container with
`connection.tokenCache.keyringUnavailable`. Prefer client secret, certificate or (on-premises) Windows authentication
there. If you need a user sign-in:

```bash
export DVT_TOKEN_CACHE_UNENCRYPTED=1
```

for that shell (`1` or `true` in any case switches it on; every other value keeps it off). The CLI and the stdio
MCP server read it and log a warning; the cache is then stored unencrypted below `$XDG_CACHE_HOME/d365tools`
(`~/.cache/d365tools`) inside the container, not on a volume, and is gone when the container is removed. The dev
container configuration never sets this variable.

## Checks

`tools/repo-checks` tests that the base image is pinned and equals the server build image, matches the SDK band of
`global.json`, that Node matches `.nvmrc`, that OpenTofu version and checksum match the CI pin, that the template
`Containerfile` is identical, and that both `devcontainer.json` files build the `Containerfile`, use a non-root user,
restore tools and packages after creation and set no secret-like variable to a literal value. The nightly workflow
builds both images and runs `dotnet`, `node` and `tofu` inside them.

## Known limitations

- A git worktree checkout only works if its main repository is mounted as well, because the worktree's `.git` file
  points outside the workspace.
- The container has no memory limit of its own.
- The user token cache inside the container is either absent or unencrypted.
- The image does not contain the Linux libraries Firefox needs for the MCP screenshot tool; `capture_screenshot`
  inside the container is not verified ([ADR 0060](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0060-mcp-screenshot-tool.md)).
- The live smoke tests' optional browser variables (`D365T_LIVE_BROWSER`, `D365T_LIVE_HOST_ADDRESS`,
  `D365T_LIVE_SCREENSHOTS`) are not forwarded; only the three connection variables are.
