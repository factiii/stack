# Security audit

Every `pnpm` override in this repo, every version that must not drop back, and **why**, so the reasons survive PR review. It also lists what to check by hand in an audit, beyond `pnpm audit`. Covers both published packages, `@factiii/auth` and `@factiii/stack`. Overrides live in the root `package.json` → `pnpm.overrides` and apply to the whole workspace.

This file describes the current state only: delete a row when its override goes. Git and the audit commit's message hold past passes and the counts.

**An override is the last resort.** Bump the parent first. Most findings are a direct dependency that is behind, and raising it retires the override.

Last pass: **2026-12-12**. Findings: 47 → 9 (all moderate, all dev-only, parked below). `pnpm audit --prod`: clean.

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
7. `pnpm build && pnpm test && pnpm typecheck && pnpm --filter @factiii/auth lint`.
8. Update this file: rows, pass date and counts.

**Don't override** when: a major version jump is needed, the package is dev-only with no exposure, or it is a direct dependency (upgrade it instead). Exceptions need a row below saying why the major is safe.

### Exposure: the line that matters

`pnpm audit --prod` is what consumers inherit. Only `dependencies` ship (`files`: `bin`, `dist`, `prisma`). devDependencies (eslint, jest, vitest, vite, tsup, prisma CLI, changesets) run only here and in CI. Treat any `--prod` finding as release-blocking. Treat a dev-only finding by what it runs on: CI and dev machines read only our own code.

## Current overrides

| Package | Floor | Source chain | Why it can't float | Exposure | Remove when |
|---|---|---|---|---|---|
| `@prisma/config>effect` | `^3.22.4` | auth (dev) → `prisma` → `@prisma/config` → effect | `@prisma/config@7.10.1` pins `effect` **exactly** at `3.20.0`. `<=3.22.0` has a ReDoS in `Schema.TemplateLiteral` (GHSA-7589-6fvf-x4pw, high). Same major. The factiii app carries the same override. | Dev: the Prisma CLI reads only our schema files | A Prisma release pins `effect >=3.22.1` |
| `esbuild` | `>=0.28.1` | auth (dev) → `tsup` → esbuild (also vite, tsx) | `tsup@8.5.1` declares `^0.27.0`, and `>=0.27.3 <0.28.1` lets the dev server read arbitrary files on Windows (GHSA-g7r4-m6w7-qqqr, low). **Forced past tsup's range** (0.x minors are majors). It's safe because tsup only calls `build()`; `pnpm build` and both test suites pass on 0.28, as they have since the 2026-09 pass. | Dev/build | tsup declares `^0.28` |

## Direct dependency floors

Ranges raised instead of overriding. A downgrade below the floor reopens the advisory. "Retires" names an override the bump made unnecessary.

| Package | Floor | Where | Why | Retires |
|---|---|---|---|---|
| `prisma`, `@prisma/client`, `@prisma/adapter-pg` | `7.10.1` | auth (dev) | Older releases pin vulnerable `deepmerge-ts` and `mysql2` exactly. | `deepmerge-ts`, `mysql2` overrides |
| `zod` | `^4.6.7` | auth (dev) | Memory exhaustion validating oversized constrained input (`<4.6.6`, high). The **peer** range stays `>=4.3.6 <5`, because consumers bring their own zod (see *Consumer notes*). | |
| `vite` | `^7.3.8` | auth (dev, e2e) | Dev-server file-access advisories (`<=7.3.6`). | |
| `vitest` | `^4.1.12` | auth (dev) | `@vitest/mocker` code injection through unauthenticated manual-mock registration, and a Windows path traversal. | |
| `react-router-dom` | `^7.18.7` | auth (dev, e2e client) | DoS, prototype pollution and XSS (`<7.18.5`). | |
| `@typescript-eslint/*` | `^8.75.0` | auth (dev) | Moves `minimatch` and `brace-expansion` off the ReDoS versions. | |
| `@changesets/cli` | `^3.2.0` | root (dev) | Older releases carry `launch-editor` (command injection) and `shell-quote` `<1.11.0` (critical, `quote()` injection). | |
| `jest`, `ts-jest` | `^30.5.2`, `^29.4.15` | stack (dev) | ts-jest's `handlebars` `<4.7.10` (critical, JS injection), and `brace-expansion`. | |
| `@aws-sdk/client-*`, `js-yaml` | `^3.1127.0`, `^4.3.2` | stack (**runtime**) | Set by the 2026-09 pass. Their ranges reach the current releases, so the lockfile carries the fixes. | |

## Floated via lockfile refresh

Fixes that landed within a range, with **no override behind them**. An unfrozen install or a regenerated lockfile can pin them old again, so re-run `pnpm audit` after either.

`fast-uri` (prisma → ajv), `source-map-js` (tsup → postcss), `cross-spawn` (eslint), `brace-expansion` (eslint, typescript-eslint), all **dev**.

## Parked

| Package | Severity | Path | Why parked |
|---|---|---|---|
| `glob` 10 / 13, `minimatch` 9 / 10 | moderate ×8 | stack (dev) → `jest` → `@jest/core` → `@jest/reporters` / `babel-plugin-istanbul` → `test-exclude` → glob → minimatch | Fixes exist only in `glob >=14.0.6` and `minimatch >=11.0.8`, majors that jest's packages don't declare. Test runner only, over our own files. Re-check when jest moves. |
| `glob` 7 | moderate | auth (dev) → `eslint@8` → `file-entry-cache` → `flat-cache` → `rimraf` → glob | eslint 8 is end-of-life. The fix is eslint 9+ with flat config, a separate change. Lint only. |

## Consumer notes

What apps using these packages need to know. The factiii app is the main one.

- **zod is a peer.** `@factiii/auth`'s validators run on the app's zod copy. Apps should be on `>=4.6.6` (factiii: `4.6.7`). Don't raise the peer floor just to push this, because that breaks installs. Do raise it if a fix needs zod API changes.
- **SimpleWebAuthn major.** `@factiii/auth` declares `@simplewebauthn/server ^13.3.3`, and the factiii app overrides it to `^14.1.0` (`@factiii/auth>@simplewebauthn/server`) so there's one copy. Moving auth to `^14` retires that override, but v14 needs Node `>=22` and auth's `engines` says `>=18`. Decide both together.
- `@factiii/auth` is an **exact pin** in factiii's `apps/server/package.json`. Read the CHANGELOG before bumping.

## What to check beyond `pnpm audit`

The security properties of `@factiii/auth`. Changes to any of these need a review and a test. An audit checks each one still holds.

- **JWT**: `verify` pins `algorithms: ['HS256']` (`src/utilities/jwt.ts`), so no `none` and no algorithm confusion. The secret comes from config, never a default.
- **Secret comparisons** (OTPs, codes, signed cookies) use `crypto.timingSafeEqual`, never `===`.
- **Passwords**: bcryptjs, 10 rounds by default (`src/utilities/password.ts`). Don't lower it.
- **TOTP**: SHA1, 6 digits, 30 s, ±1 step. New secrets are 160 bits (32 Base32 characters). Older 80-bit (16-character) secrets must keep verifying, because users' authenticator apps hold them. The otpauth URL sets no `algorithm`/`digits`/`period`, so apps use those defaults. `tests/totpCompat.test.ts` (PR #50) holds this against an independent RFC 6238 implementation. Any change to `src/utilities/totp.ts` or to `totp-generator` must keep it passing.
- **2FA recovery**: the emailed 2FA reset stays (Jon's call: don't lock people out). `twoFaReset` needs the password and sends a 6-digit code to the account's email, valid for `tokenSettings.otpValidityMs` (15 min). Since 1.0.2, both steps refuse an account whose email isn't confirmed when `features.emailVerification` is on (a password reset confirms it). The package doesn't limit attempts at `twoFaResetVerify`, so **the app must rate-limit it** (see *Open findings*). Don't add a path that skips the password or the email.
- **Password reset**: a used link confirms the email, because the link only goes to that inbox. Reset tokens are single-use and expire (`tokenSettings.passwordResetExpiryMs`), and every session is revoked on reset. An app that changes a user's email must call `passwordReset.deleteAllByUserId`, or an old link could confirm the new address.
- **Cookies**: the auth cookie is `HttpOnly` with explicit `SameSite`. The client cookie is not HttpOnly and holds no secret, only HMAC-signed metadata. Apps must set `cookieSettings.domain`.
- **Answers that leak accounts**: password reset and email sign-in give one answer for every address (PR #48). Login says `Invalid credentials.` for an unknown user or a wrong password, but not for deactivated, banned or passwordless accounts, and `twoFaResetVerify` doesn't either (see *Open findings*). Any new unauthenticated procedure must give one answer.
- **@factiii/stack runtime**: it runs on dev machines and servers with AWS, SSH and vault credentials. Check that its `dependencies` stay minimal and `pnpm audit --prod` stays clean. Secrets are only ever read from Ansible Vault or `~/.ssh/{stage}_deploy_key`, never logged.
- **No automatic watch.** This repo has no Dependabot config and CI runs no `pnpm audit`, so nothing alerts between manual passes (see *Open findings*).

## Open findings

Found in an audit and not fixed yet. Each needs a decision and its own PR. Delete the row when it's fixed.

| Found | Where | Finding | Suggested fix |
|---|---|---|---|
| 2026-12-12 | `src/procedures/twoFa/shared.ts` `twoFaResetVerify` | No attempt limit on the 6-digit reset code. During its 15 minutes, only the app's rate limiter stops guessing, and the attacker already needs the password to trigger it. | Cap attempts per code (for example, delete the OTP after 5 wrong guesses), or document the rate limit apps must apply. |
| 2026-12-12 | same | Unknown username answers `NOT_FOUND "User not found"`, and a wrong code answers `FORBIDDEN "Invalid or expired OTP"`, so the reply shows which usernames exist. | Give one answer for both. |
| 2026-12-12 | `src/procedures/base.ts` `login` | Before the password check, login answers "deactivated", "banned" or "This account uses Google sign-in". So without a password, anyone can learn that an account exists, its status, and its provider. The provider hint may be deliberate UX. | Decide: move the status checks after `comparePassword`, and keep or drop the provider hint knowingly. |
| 2026-12-12 | repo | No Dependabot and no `pnpm audit` in CI. | `.github/dependabot.yml`, or `pnpm audit --prod` in `ci.yml`. |
