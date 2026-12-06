# [dev] Residual glob 7 advisory in Electron installer-making toolchain

- Team: dev
- Status: resolved (pending commit)
- Created: 2026-12-06
- Source: pnpm audit remediation (electron-wrapper)

## Title
Clear glob <=14.0.5 (GHSA-c6wh-w8c3-cv3g) from maker-deb/rpm/squirrel dependencies

## Context
After the forge 8 upgrade, `pnpm audit` in `electron-wrapper` has a single residual
moderate: glob 7.2.3 (GHSA-c6wh-w8c3-cv3g, patched >=14.0.6). It is pulled only by
legacy installer tooling, not by packaging/runtime:
- `@electron/asar@3.4.1` via `electron-installer-common@0.10.4` (maker-deb/rpm) and
  `electron-winstaller@5.4.4` (maker-squirrel)
- `rimraf@2.6.3` via `temp@0.9.4` (electron-winstaller)

Forcing glob 14 onto asar 3 breaks its `util.promisify(glob)` usage; forcing asar 4
onto these consumers is untested and may break installer creation. All paths are
local/trusted build inputs and the advisory requires an attacker-controlled
brace-containing root plus the `ignore` option, so runtime exposure is nil.

## Proposal
Wait for `electron-installer-common`, `electron-winstaller`, or `temp`/`rimraf` to
support glob >=14 (or asar 4 / rimraf >=4). Then:
1. Upgrade the owning package(s) or add a narrow `pnpm.overrides` entry.
2. Verify `pnpm make` for squirrel (Windows) and deb/rpm (Linux, CI).
3. Re-run `pnpm audit`; expect zero moderate.

## Acceptance
- `pnpm audit` in `electron-wrapper` reports zero advisories.
- `pnpm make` succeeds for squirrel, deb, and rpm targets.
- No app source changes.

## Links
- Advisory: GHSA-c6wh-w8c3-cv3g / CVE-2026-144291
- `electron-wrapper/package.json` (forge 8, maker-* 8.0.1)
- Backlog sibling: `doc/backlog/open/dev-tar8-nodegyp-native-rebuild.md`

## Feasibility assessment (2026-12-06)

**Verdict: BLOCKED on upstream releases — no version bump/override set clears this. Feasible now only via a 1-package `pnpm.patchedDependencies` patch (recipe below).**

Upstream snapshot (npm registry + GitHub, checked 2026-12-06):
- `electron-installer-common` 0.10.4 (latest, 2025-01) → `glob ^7.1.4`, `@electron/asar ^3.2.5`. No newer release. `main` is already migrated (asar `^4.2.0`, glob removed, ESM, Node >=22.12; asar-4 commit 2026-07-20) but **unpublished** (`0.0.0-development` since v0.10.4).
- `electron-installer-debian` / `-redhat` 4.0.0 (2026-06) → `electron-installer-common ^0.10.3` (still glob 7); both are latest.
- `electron-winstaller` 5.4.4 (latest, 2026-07) → `@electron/asar ^3.2.1` + `temp ^0.9.0`. `main` has asar 4 (PR #622, merged 2026-09-23) and no `temp`, ESM/Node >=22.12, but there is **no 6.x release**; `@electron-forge/maker-squirrel` 8.0.1 pins `electron-winstaller ^5.3.0`, so a future 6.x also needs a forge bump (latest forge is 8.0.1).
- `temp` 0.9.4 (2020, latest/unmaintained) → `rimraf ~2.6.2` → glob 7. `rimraf` 6.1.4 is the first release on `glob ^14.0.3` (4.x/5.x/6.0–6.1.3 pull glob 9/10/11, all still affected).
- `@electron/asar` 4.3.4 (2026-11) → `glob ^14.0.2`; both consumers only call sync `asar.extractFile()` (signature/return unchanged in v4 — verified against the real `out/.../resources/app.asar`).
- glob 7 is EOL: 7.2.3 is the final 7.x; the fix landed only in 14.0.6 (ESM line). No 7.x backport exists.

Why overrides alone cannot work:
- Forcing `glob@14` under `electron-installer-common` breaks at import: `promisify(require('glob'))` throws `TypeError: The "original" argument must be of type function` (14.x CJS export is a namespace, not a callable). Verified locally; the same call is also why an eic patch is unavoidable.

Escape hatch if audit-zero is mandatory (feasible now, small patch to an unmaintained package):
1. `pnpm.overrides`: `"@electron/asar": "^4.3.4"`, `"electron-installer-common>glob": "^14.0.7"`, `"temp>rimraf": "^6.1.4"`.
2. `pnpm.patchedDependencies["electron-installer-common@0.10.4"]`: one line in `src/installer.js:10` and `src/readmetadata.js:7` → `const { glob } = require('glob')` (both call sites already `await`, no callback API).
3. Verify: `pnpm audit` = 0; `pnpm make` squirrel on Windows; deb/rpm on Linux CI; `pnpm package`.
   Risks: eic patch must be re-reviewed on any bump; `temp`+rimraf 6 loses async `temp.cleanup()` (electron-winstaller only uses `temp.track()`/`temp.mkdir`; exit-time `cleanupSync` verified working); deb/rpm code paths cannot be exercised on Windows (Linux CI only).
   Alternative: keep the residual and record it via `pnpm.auditConfig.ignoreGhsas` — changes the current zero-advisory acceptance criterion (owner decision, not a fix).

Status recommendation: keep open. Re-check triggers: `npm view electron-installer-common version` > 0.10.4; `npm view electron-winstaller version` >= 6 **and** a maker-squirrel/forge release that accepts it.

## Resolution (2026-12-06)

Implemented the feasibility-assessment escape hatch (patch + overrides). Audit is now clean.

**Changes (all in `electron-wrapper/`, no app source touched):**
1. `patches/electron-installer-common@0.10.4.patch` (new, via `pnpm patch`): replaces
   `const glob = promisify(require('glob'))` with `const { glob } = require('glob')` in
   `src/installer.js` and `src/readmetadata.js`, and drops the then-unused `util.promisify`
   import in both files. Registered through `pnpm.patchedDependencies`. Both call sites were
   already `await`-ed, so the glob 14 async API is a drop-in.
2. `pnpm.overrides` added: `"@electron/asar": "^4.3.4"`, `"electron-installer-common>glob": "^14.0.7"`,
   `"temp>rimraf": "^6.1.4"`.
3. `pnpm-lock.yaml` regenerated (`pnpm install`): glob 7.2.3 gone, single `glob@14.0.7` and single
   `@electron/asar@4.3.4` in the graph; `electron-winstaller@5.4.4` stays non-optional;
   `electron-installer-common` stays `optional: true` exactly as before (maker-deb/rpm optional chain).

**Verification evidence:**
- `pnpm audit` in `electron-wrapper`: `No known vulnerabilities found` (exit 0) — was 1 moderate.
- `pnpm why glob` → only `glob@14.0.7` remains; no glob <14.0.6 anywhere.
- `pnpm why @electron/asar` → only `@electron/asar@4.3.4` (previously 3.4.1 nested + 4.3.4).
- `pnpm why rimraf` → only `rimraf@6.1.4` (via `temp@0.9.4`).
- `pnpm verify:makers` → exit 0 in the working tree and after a clean frozen install.
- `pnpm package` → exit 0. `pnpm make` → exit 0;
  `out/make/squirrel.windows/x64/la-checkers-2d-1.0.0 Setup.exe` produced (~145 MB), which
  exercises electron-winstaller → asar 4 `extractFile` + `temp`/`rimraf` end-to-end.
- Clean frozen install in a scratch copy (`package.json` + `pnpm-lock.yaml` + `.npmrc` + `patches/`,
  `pnpm install --frozen-lockfile`): patch applied, no skipped glob/asar/electron-winstaller,
  `glob@14.0.7` / `@electron/asar@4.3.4` / `rimraf@6.1.4` / `electron-winstaller@5.4.4` resolved,
  `pnpm verify:makers` exit 0, `pnpm audit` exit 0.
- `temp@0.9.4` + `rimraf@6.1.4`: `temp.track()` + `temp.mkdirSync()` and exit-time cleanup
  (`cleanupSync` → `rimrafSync`) verified to remove the tracked dir.
- Patched `electron-installer-common` exercised in an isolated scratch install with
  `glob@14.0.7` + `@electron/asar@4.3.4`: module loads, `readMetadata()` reads
  `package.json` out of a real `app.asar` via asar 4 `extractFile`, the
  `*.app/Contents/Resources` glob branch resolves, and `ElectronInstaller#movePackage()`
  globs and moves matching files.

**Residual risks / follow-ups:**
- The eic patch must be re-checked on any `electron-installer-common` bump (bump to a release with
  asar 4 + ESM would make it obsolete; remove patch + `patchedDependencies` then).
- deb/rpm makers cannot be exercised on Windows (eic is `os`-restricted and not installed there);
  first Linux CI `pnpm make` is the real end-to-end check for `electron-installer-debian/redhat`.
- glob 14 treats `\` as an escape in patterns, so backslash patterns don't match (same as glob 7);
  eic only runs on Linux where `path.join` yields `/`, so no behavioral change.
- `temp`'s callback-style `cleanup()` is not supported by rimraf 6 (fire-and-forget promise instead);
  electron-winstaller never calls it — it only uses `temp.track()`/`temp.mkdir` and relies on the
  exit-time `cleanupSync` path that was verified above.

Nothing committed yet.

## QA verification (2026-12-06)

Independently re-run on Windows (pnpm 10.33.0, Node 25.9.0); full evidence in
`doc/ai_doc/records/qa-report-dev-glob7-installer-toolchain.md`. **Verdict: PASS.**

- `pnpm audit`: 0 advisories, all severities (179 deps). `pnpm why glob` / `rimraf` / `@electron/asar`:
  single `glob@14.0.7`, `rimraf@6.1.4` (via `temp@0.9.4`), `@electron/asar@4.3.4`; no 7.x/2.x/3.x anywhere.
- Patch applies cleanly (`git apply --check`) to the pristine `electron-installer-common@0.10.4`
  tarball and touches only the two glob lines. With `glob@14.0.7` + `@electron/asar@4.3.4` installed,
  patched `readMetadata()` and `movePackage()` run (asar 4 `extractFile` verified on a real `app.asar`).
- `pnpm verify:makers`, `pnpm package`, `pnpm make` → exit 0; fresh
  `out/make/squirrel.windows/x64/la-checkers-2d-1.0.0 Setup.exe` (145 MB) produced this run.
- Clean frozen install (scratch, incl. `patches/`) → exit 0; skips limited to the optional
  deb/rpm chain; no glob/asar/electron-winstaller skipped; `verify:makers` + `audit` pass there too.
- Two corrections to the notes above: (a) glob 14 does **not** behave like glob 7 for backslash
  patterns — `<dir>\*` matches 0 with glob 14.0.7 and 1 with glob 7.2.3, so `movePackage()` moves
  nothing on Windows; harmless because eic only runs on darwin/linux. (b) `temp.cleanup()` does not
  become a "fire-and-forget promise"; it throws `TypeError: rimraf is not a function` (rimraf 6 has
  no callable default export). `cleanupSync()` works and is the only path the toolchain uses.
  Follow-up filed: `doc/backlog/open/dev-temp-rimraf6-cleanup-api.md`.
- Out of claimed scope: `doc/backlog/open/dev-tar8-nodegyp-native-rebuild.md` also has an uncommitted
  feasibility-assessment section (docs only, no code).
