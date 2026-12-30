# @factiii/stack

## 1.0.2

### Patch Changes

- 0d8a149: `@factiii/auth` moved to its own repository, github.com/factiii/auth, and is no longer a hard dependency of `@factiii/stack`. The auth addon still loads `@factiii/auth` when the project has it installed, and uses its inline fallback when it does not. Installing `@factiii/stack` no longer pulls in the auth library and its dependencies.
  
  This is the last planned release. `@factiii/stack` has been unmaintained since 2026-07.

## 1.0.1

### Patch Changes

- c4518ca: 1.0.1: the first stable release. It skips 1.0.0 because npm never reuses a version number, and `@factiii/auth@1.0.0` was published once in 2026-02 and later removed. No API changes from `@factiii/auth` 0.21.2 or `@factiii/stack` 0.21.0. From here, breaking changes bump the major version.
- Updated dependencies [c4518ca]
  - @factiii/auth@1.0.1

## 0.21.0

### Patch Changes

- Updated dependencies [989a431]
  - @factiii/auth@0.21.0

## 0.20.4

### Patch Changes

- a1a3f0a: Load the AWS SDK only when an AWS code path runs.
  
  `aws-helpers.ts` imported all nine `@aws-sdk/client-*` packages at module
  scope. Every AWS scanfix file imports that helper, and `factiii/index.ts`
  imports those scanfix files to build its `fixes` array, so requiring any CLI
  command pulled the whole SDK in. That cost about 100 ms on every invocation,
  including `--help`, `ops`, `db` and `backup`, which never touch AWS.
  
  The SDK types are now `import type` — TypeScript erases those — and nine
  `*Sdk()` accessors require the real packages on first use and cache them. Call
  sites construct commands through the accessor, so the SDK loads only when a fix
  actually provisions infrastructure.
  
  `node bin/stack --help` drops from 140 ms to 50 ms, and the AWS SDK module
  count at startup drops from 24 to 0.
- Updated dependencies [5587241]
  - @factiii/auth@0.20.4

## 0.19.0

### Patch Changes

- Updated dependencies [49dbf12]
  - @factiii/auth@0.19.0

## 0.18.0

### Patch Changes

- Updated dependencies [77cbc84]
  - @factiii/auth@0.18.0

## 0.17.0

### Patch Changes

- Updated dependencies [0623769]
  - @factiii/auth@0.17.0

## 0.16.0

### Patch Changes

- Updated dependencies [32311ea]
  - @factiii/auth@0.16.0

## 0.15.0

### Patch Changes

- Updated dependencies [974d024]
  - @factiii/auth@0.15.0

## 0.14.0

### Minor Changes

- a6a619b: Add agent/scripting mode to the stack CLI, separate the vault key from the personal password, and generate main-is-production deploy workflows.

  **Agent mode** — `--json`, `--non-interactive`, and `--quiet` are now global flags usable on any command in any position (env equivalents `STACK_JSON`, `STACK_NONINTERACTIVE`, `STACK_QUIET`). In `--json` mode stdout carries exactly one result envelope and all logs move to stderr. Errors map to stable exit codes (1 FAILED, 2 NEEDS_INPUT, 3 UNREACHABLE, 4 VALIDATION), and prompts throw `NEEDS_INPUT` naming what to supply instead of hanging on stdin.

  **Vault key separation** — the vault key and the password protecting it are no longer the same string. `rekey` generates a random 256-bit vault key, re-encrypts the vault with it, and stores only the key wrapped by a local personal password; the raw key never touches disk. The `missing-vault-password-file` scanfix generates a key on fresh setup or prompts to import the shared key when an encrypted vault already exists. Personal password minimum raised from 4 to 8 characters.

  **Workflows** — `stack-cicd-prod.yml` is replaced by `stack-pr-staging.yml` (PR deploys staging) and `stack-prod.yml` (merge to main deploys prod), reflecting that main is the production branch. `WORKFLOW_VERSION` bumped to 2 so existing repos regenerate.

  `@factiii/stack` is now unmaintained — see the README. This is its final feature release. `@factiii/auth` is unchanged in this release apart from added regression tests, and bumps to stay in lockstep with its linked package.

### Patch Changes

- Updated dependencies [a6a619b]
  - @factiii/auth@0.14.0

## 0.13.0

### Patch Changes

- Updated dependencies [b89ee42]
  - @factiii/auth@0.13.0

## 0.12.1

### Patch Changes

- ef1fbbe: Simplify vault export/import to copy/paste flow. Export prints vault key to screen instead of creating encrypted bundle file. Import accepts pasted key, prompts for personal passphrase, and saves wrapped as STACKVAULT1. Removes STACKEXPORT1 format.

## 0.12.0

### Minor Changes

- ecbd72f: Dev-direct plugin execution architecture
  - Single execution context: every `npx stack` invocation runs on dev. Staging/prod scanfixes reach the server through a per-stage SSH tunnel that `runStageChain` opens and closes around each remote stage's DAG.
  - New `serverExec(stage, cmd)` — single command-routing primitive: local `execSync` for dev, `tunnelExec` for staging/prod via the cached tunnel handle.
  - `Stage` union narrowed to `'dev' | 'staging' | 'prod'`. The legacy `secrets` stage folds into `dev` (vault unlocking, key extraction, .env writing become `stage: 'dev'` fixes ordered with `requires` chains). `--secrets` flag removed from `scan` and `fix`; `deploy --secrets <action>` for vault management is unchanged.
  - `ReachVia` narrowed to `'local'` only. `canReach()` returns `{ reachable: true, via: 'local' }` or `{ reachable: false, reason }` — no more `via: 'ssh' | 'workflow' | 'api' | 'github-api'`.
  - `runStageChain` owns SSH tunnel lifecycle. The `ssh-tunnel-<stage>` scanfix and `injectStageTunnelEdges` helper are deleted.
  - `scan.ts` / `fix.ts` / `deploy.ts` delegate stage execution to `runStageChain`. The multi-pass loop and `pipeline.scanStage` / `pipeline.fixStage` delegation paths are gone.
  - `npx stack deploy --<stage>` now runs the upstream-stage fix chain (`applyFixes: true`) before touching deployment artifacts. `deploy --prod` requires staging to be reachable.
  - Lock-in tests for `STAGE_ORDER` and `ReachVia` prevent silent drift; `STANDARDS.md` rewritten to match.

### Patch Changes

- e43c5e2: fix: publish `@factiii/auth` as a real semver range and unblock publishing.
  - Declare the `@factiii/auth` dependency as `workspace:^` instead of `workspace:*` so the published manifest ships `^x.y.z` rather than a pinned exact version. Previously the bare workspace protocol could leak into the published manifest, forcing consumers to add a `pnpm.overrides` entry to resolve `@factiii/auth`.
  - Fix the `prepublish-check` guard, which read the on-disk `package.json` and so failed on the `workspace:` protocol on _every_ publish — including correct `pnpm publish` runs (pnpm only resolves the protocol inside the packed tarball, not on disk). The check now skips the workspace assertion when the publisher is pnpm (via `npm_config_user_agent`) and still guards against an accidental `npm publish`.

- 1b0a05e: Cross-platform fixes, vault extraction bug fix, static imports refactor
- Updated dependencies [5a53023]
  - @factiii/auth@0.12.0

## 0.11.1

### Patch Changes

- Updated dependencies [0adcf70]
  - @factiii/auth@0.11.1

## 0.11.0

### Patch Changes

- Updated dependencies [19a73ff]
  - @factiii/auth@0.11.0

## 0.10.0

### Patch Changes

- Updated dependencies [316d265]
  - @factiii/auth@0.10.0

## 0.9.0

### Minor Changes

- 630de2a: Add AWS CLI passthrough, api-query, and db-query ops commands
  - `npx stack aws --<stage> "s3 ls"` — run AWS CLI commands with stage-appropriate credentials
  - `npx stack ops api-query --<stage> --url /api/health` — query server API routes
  - `npx stack ops db-query --<stage> --dangerous --sql "SELECT ..."` — read-only SQL via SSH
  - Extract reusable SSH helpers (resolveSSHTarget, sshExecCommand) in factiii pipeline

## 0.8.0

### Minor Changes

- 7dfe209: Split @factiii/auth 2FA into clean standard and device modes, and ship Claude Code skill scanfixes from @factiii/stack.

  **@factiii/auth**
  - `createAuthRouter` now selects its router shape from `features.twoFaMode`. Default is the new `'standard'` mode (user-centric TOTP with `User.twoFaSecret` + `User.twoFaBackupCodes`). Set `features.twoFaMode: 'device'` and pass a `deviceAuth: DeviceAuthAdapter` to opt into the legacy mobile-bound flow used by factiii.
  - New exports: `StandardAuthRouter`, `DeviceAuthRouter`, `TwoFaMode`, `DeviceAuthAdapter`, `createPrismaDeviceAdapter`, `AUTH_PRISMA_MODELS_STANDARD`, `AUTH_PRISMA_MODELS_DEVICE`, `getAuthPrismaModels`. `AuthRouter` is preserved as an alias of `StandardAuthRouter`.
  - Reference Prisma schema split: `prisma/schema.prisma` is now `prisma/schema.standard.prisma` (default) and `prisma/schema.device.prisma` (legacy). Update `package.json#exports` consumers — the old `./prisma/schema.prisma` subpath has been removed.
  - `SessionWithDevice` moved from `./adapters/database` to `./adapters/deviceAuth`.
  - Restored the required `User.updatedAt` column in both schema variants — login/refresh embed `updatedAt.toISOString()` in the cookie payload, so omitting it crashes auth at runtime.
  - Drops the redundant `User.twoFaEnabled` flag in standard mode; `twoFaSecret != null` is the source of truth.

  **@factiii/stack**
  - New `claude-skills` scanfix replaces the older `prod-check-skill` scanfix, installing the `commit`, `push`, and `prod-check` Claude Code skills under `~/.claude/skills/` for factiii-pipeline repos.

### Patch Changes

- Updated dependencies [7dfe209]
  - @factiii/auth@0.8.0

## 0.7.3

### Patch Changes

- cc2ca26: add prod-check Claude Code skill scanfix, gated on `claude_skills` opt-in in `stack.local.yml`. Off by default — `~/.claude/` is the developer's personal config and stack will not write to it unless explicitly enabled. STANDARDS.md documents the new "Host-Machine Fixes" rule that any future scanfix touching the dev's home directory must follow.

## 0.7.2

### Patch Changes

- 774979b: fix: 2FA recovery now accepts email or username
- Updated dependencies [774979b]
  - @factiii/auth@0.7.2

## 0.7.1

### Patch Changes

- 3abe40e: feat(auth): add magic link authentication and session integrity checks
  - Add magic link authentication support
  - Add session integrity checks to prevent cross-database user mismatch
  - Restructure monorepo — move stack to packages/stack, align versions to 0.7.0
  - Prevent repeated SSH password prompts during scan

- Updated dependencies [3abe40e]
  - @factiii/auth@0.7.1
