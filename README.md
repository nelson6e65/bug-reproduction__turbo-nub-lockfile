# Reproduction: Turborepo looks for legacy `lock.yaml`, but nub writes `nub.lock`

Minimal reproduction for a Turborepo bug: in a nub-detected project
(`packageManager: "nub@…"`), Turborepo resolves nub's native lockfile by the
legacy filename `lock.yaml`, while current [nub](https://nubjs.com) releases
write `nub.lock` (a rename-only transform of `pnpm-lock.yaml` v9).

## Steps

```sh
nub install                      # installs turbo@2.10.7-canary.1; nub.lock is committed
nub exec turbo prune @repo/web
```

## Actual

```text
  `-> Lockfile not found at <repo>/package-lock.json

  x Cannot prune without parsed lockfile.
```

`turbo info` reports `Package manager: nub`, but with only `nub.lock` on disk the
underlying-lockfile resolution (bun → pnpm → yarn → npm) matches nothing and
defaults to npm.

## Control: rename the same file to the legacy name

```sh
cp nub.lock lock.yaml
nub exec turbo prune @repo/web
# Generating pruned monorepo for @repo/web
#  - Added @repo/ui
#  - Added @repo/web
```

The content is unchanged — only the filename resolution fails.
