# Commands by ecosystem

Starting points for each step of the workflow. Check flags with `--help` for the installed
version, and prefer the project's own scripts where it has them.

## npm, pnpm and Yarn

| Step | npm | pnpm | Yarn (Berry) |
|---|---|---|---|
| Outdated | `npm outdated --long` | `pnpm outdated --long` | `yarn upgrade-interactive` (read-only until you pick) |
| Tree | `npm ls --depth=0` | `pnpm ls --depth=0` | `yarn info --name-only` |
| Why is it here | `npm explain <pkg>` | `pnpm why <pkg>` | `yarn why <pkg>` |
| Advisories | `npm audit --json` | `pnpm audit --json` | `yarn npm audit --json` |
| Metadata | `npm view <pkg> versions peerDependencies engines deprecated time repository` | `pnpm view <pkg> …` | `yarn npm info <pkg> --fields …` |
| Update | `npm install <pkg>@^x` | `pnpm add <pkg>@^x` | `yarn add <pkg>@^x` |
| Transitive within range | `npm update` | `pnpm update` | `yarn up -R <pkg>` |
| Deduplicate | `npm dedupe` | `pnpm dedupe` | `yarn dedupe` |
| Clean install | `npm ci` | `pnpm install --frozen-lockfile` | `yarn install --immutable` |

- Unused dependencies: `npx knip` (also finds unused files and exports) or `npx depcheck`.
- Forced versions: `overrides` (npm), `pnpm.overrides`, `resolutions` (Yarn). Loosened peer
  checks: `legacy-peer-deps` or `strict-peer-dependencies=false` in `.npmrc`. Patches:
  `patch-package`, `pnpm patch`, `yarn patch`.
- Migration commands are often a package's own CLI: for example `npx sv migrate <migration>` for
  Svelte and SvelteKit, or a framework's codemod package. Check the migration guide.
- Monorepos: run each step per workspace (`--workspaces`, `-r`, `yarn workspaces foreach`), and
  keep shared packages on one version across workspaces.

## Swift Package Manager

- Outdated within the manifest's ranges: `swift package update --dry-run`. Updates beyond a
  range need the requirement in `Package.swift` changed; list a package's releases with
  `git ls-remote --tags <url>` or its releases page.
- Tree: `swift package show-dependencies`. Resolved versions: `Package.resolved`.
- Update: change the requirement in `Package.swift` (`from: "x.0.0"`), then
  `swift package update <name>`.
- Xcode projects keep package requirements in the project file and `Package.resolved` in the
  workspace. Change requirements through Xcode, or edit them in a text-based project format, and
  build through Xcode.
- No built-in advisory check: read each package's security advisories on its repository.
- The Swift tools version and platform deployment targets constrain what a package can require.

## Python

- uv: `uv tree --outdated`, `uv lock --upgrade` or `uv lock --upgrade-package <pkg>`, then
  `uv sync`.
- pip: `pip list --outdated`.
- Advisories: `pip-audit`. Unused: `deptry`.
- `requires-python` in `pyproject.toml` caps what can be installed.

## Cargo

- `cargo outdated` (a plugin), `cargo update` for versions within range, `cargo upgrade` (from
  `cargo-edit`) to move manifest requirements.
- Advisories: `cargo audit`. Unused: `cargo machete` or `cargo udeps`. Duplicates:
  `cargo tree -d`.
- `rust-version` in `Cargo.toml` caps the toolchain.

## Go

- `go list -u -m all` lists available updates; `go get <module>@latest`, then `go mod tidy`.
- A major version is a new module path (`/v2`), so imports change too.
- Advisories: `govulncheck ./...`.
- The `go` and `toolchain` directives in `go.mod` set the minimum Go version.
