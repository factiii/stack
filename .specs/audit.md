# Security audit

Every `pnpm` override in this repo, every version that must not drop back, and **why**, so the reasons survive PR review. It also lists what to check by hand in an audit, beyond `pnpm audit`. Covers `@factiii/stack`. `@factiii/auth` moved to github.com/factiii/auth on 2026-12-29 and keeps its own copy of this file. Overrides live in the root `package.json` → `pnpm.overrides` and apply to the whole workspace.

This file describes the current state only: delete a row when its override goes. Git and the audit commit's message hold past passes and the counts.

**An override is the last resort.** Bump the parent first. Most findings are a direct dependency that is behind, and raising it retires the override.

Last pass: **2026-12-15**. Findings: 9 → **0**. `pnpm audit --prod`: clean. eslint 10 and two jest-only overrides cleared the parked findings; tsup 9 retired the esbuild override. CI fails on any finding, and Dependabot opens weekly update PRs.

## Process

**Always worth running**, even when `pnpm-lock.yaml` is unchanged. New advisories get published against versions already in the lockfile.

Fast path: `pnpm audit` and `pnpm audit --prod`. If neither shows anything beyond the Parked list below, the pass is done.

Full pass:
1. Remove ALL overrides from the root `package.json`.
2. `pnpm install --no-frozen-lockfile`, then `pnpm update -r` (latest within each declared range).
3. **Revert any range `pnpm update -r` raised in a published package's `dependencies` or `peerDependencies`** unless the raise is the security fix. Those ranges are what consumers install; don't change them for nothing. Raised `devDependencies` floors can stay.
4. `pnpm audit` — note what is still vulnerable. For each finding: `pnpm why <pkg>`, or read the paths in `pnpm audit --json`.
5. Fix in this order: bump the direct dependency (a raised range, recorded under *Direct dependency floors*); else a **scoped** override (`"parent>pkg"`) for a same-major bump; else park it.
6. `pnpm install && pnpm audit && pnpm audit --prod`.
7. `pnpm build && pnpm test && pnpm typecheck`.
8. Update this file: rows, pass date and counts.

**Don't override** when: a major version jump is needed, the package is dev-only with no exposure, or it is a direct dependency (upgrade it instead). Exceptions need a row below saying why the major is safe.

### Exposure: the line that matters

`pnpm audit --prod` is what consumers inherit. Only `dependencies` ship (`files`: `bin`, `dist`, `prisma`). devDependencies (eslint, jest, vitest, vite, tsup, prisma CLI, changesets) run only here and in CI. Treat any `--prod` finding as release-blocking. Treat a dev-only finding by what it runs on: CI and dev machines read only our own code.

## Current overrides

| Package | Floor | Source chain | Why it can't float | Exposure | Remove when |
|---|---|---|---|---|---|
| `glob@<14.0.6` | `^14.0.6` | stack (dev) → `jest` → `@jest/reporters`, `jest-runtime`, `jest-config`, and `babel-plugin-istanbul` → `test-exclude` → glob | jest 30.5 declares `glob ^13`, and `test-exclude@7.0.2` (via `babel-plugin-istanbul@8`) declares `^10`. Below `14.0.6`: absolute `ignore` patterns bypassed (GHSA-c6wh-w8c3-cv3g), `ignore` without the brace-expansion limit (GHSA-qxr8-q827-836c), AbortSignal bypass (GHSA-3g3m-2fjr-6pw4), all moderate. **A major past jest's range.** It's safe because jest calls only `glob`/`globSync` with the same options, which 14 keeps; all 151 stack tests are found and pass, and `jest --coverage` (reporters, istanbul, test-exclude) runs. A range override rather than one per parent, because four jest packages pull it. glob 7, 10 and 13 are otherwise gone from the tree. | Dev: test runner over our own files | jest declares `glob >=14.0.6` |
| `test-exclude>minimatch` | `^11.0.8` | stack (dev) → jest → `babel-plugin-istanbul` → `test-exclude` → minimatch | `test-exclude@7.0.2` declares `^10.2.2`. Below `11.0.8`: ReDoS through glob parts (GHSA-g3hv-75wg-m249) and `escape()` mismatches (GHSA-c859-jr93-m5j4), moderate. Major past its range; it only matches coverage include/exclude patterns, and `jest --coverage` runs. | Dev: coverage only | test-exclude declares `minimatch >=11.0.8` |

## Direct dependency floors

Ranges raised instead of overriding. A downgrade below the floor reopens the advisory. "Retires" names an override the bump made unnecessary.

| Package | Floor | Where | Why | Retires |
|---|---|---|---|---|
| `@changesets/cli` | `^3.2.0` | root (dev) | Older releases carry `launch-editor` (command injection) and `shell-quote` `<1.11.0` (critical, `quote()` injection). | |
| `jest`, `ts-jest` | `^30.5.2`, `^29.4.15` | stack (dev) | ts-jest's `handlebars` `<4.7.10` (critical, JS injection), and `brace-expansion`. | |
| `@aws-sdk/client-*`, `js-yaml` | `^3.1127.0`, `^4.3.2` | stack (**runtime**) | Set by the 2026-09 pass. Their ranges reach the current releases, so the lockfile carries the fixes. | |

## Floated via lockfile refresh

Fixes that landed within a range, with **no override behind them**. An unfrozen install or a regenerated lockfile can pin them old again, so re-run `pnpm audit` after either.

None for `@factiii/stack`. The auth entries moved with the package.

## Parked

None. Park a finding here only when no fix exists without a breaking change, with its path and why it can wait.

## What to check beyond `pnpm audit`

Properties an audit checks still hold. The `@factiii/auth` list moved with the package.

- **@factiii/stack runtime**: it runs on dev machines and servers with AWS, SSH and vault credentials. Check that its `dependencies` stay minimal and `pnpm audit --prod` stays clean. Secrets are only ever read from Ansible Vault or `~/.ssh/{stage}_deploy_key`, never logged.
- **Automatic watch.** CI runs `pnpm audit` on every PR, and any finding fails it. `.github/dependabot.yml` opens weekly PRs for npm and GitHub Actions. A Dependabot PR to a dependency the packages ship needs a changeset before it releases anything.

## Open findings

Found in an audit and not fixed yet. Each needs a decision and its own PR. Delete the row when it's fixed.

| Found | Where | Finding | Suggested fix |
|---|---|---|---|
| 2026-12-15 | repo settings | Dependabot **security alerts** and security updates are off, and so is secret scanning (`gh api repos/factiii/stack` → `security_and_analysis`). The weekly version PRs work without them, but an advisory against a version we hold raises nothing until the next PR's CI. | Turn on Dependabot alerts and security updates, and secret scanning with push protection, in the repo's Settings → Code security. |
