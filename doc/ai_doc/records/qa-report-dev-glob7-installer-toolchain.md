# QA Report — glob 7 residual advisory (installer toolchain)

- Issue: `doc/backlog/open/dev-glob7-installer-toolchain.md`
- Date: 2026-12-06
- Environment: Windows 11, pnpm 10.33.0, Node 25.9.0
- Verdict: **PASS (with notes)** — acceptance criteria met; two risk-statement corrections recorded

## What was tested

Independent re-execution of all claimed verification (nothing taken from the developer's report).

| # | Check | Command | Result |
|---|-------|---------|--------|
| 1 | Zero advisories | `pnpm audit` (electron-wrapper) | PASS — exit 0, `advisories: {}` |
| 2 | Single glob/asar/rimraf | `pnpm why glob\|rimraf\|@electron/asar`, lockfile + node_modules scan | PASS |
| 3 | Patch scope/safety | manual read + `git apply --check` on pristine published tarball | PASS |
| 4 | Makers/package | `pnpm verify:makers`, `pnpm package` | PASS — both exit 0 |
| 5 | Clean frozen install regression | scratch copy, `pnpm install --frozen-lockfile` | PASS — exit 0, patch applied, no toolchain skips |
| 6 | End-to-end squirrel | `pnpm make` | PASS — exit 0, fresh Setup.exe |
| 7 | Change-set sanity | `git status --porcelain`, targeted diffs | PASS with one out-of-scope doc change (see Notes) |

## Evidence

### 1. Audit metadata (exact)
```
{ "actions": [], "advisories": {}, "muted": [],
  "metadata": { "vulnerabilities": { "info": 0, "low": 0, "moderate": 0,
    "high": 0, "critical": 0 },
    "dependencies": 179, "devDependencies": 0, "optionalDependencies": 0,
    "totalDependencies": 179 } }
```
Re-run after a repo `pnpm install --frozen-lockfile`: identical (exit 0).

### 2. Dependency graph
- `pnpm why glob` → `glob@14.0.7` only ("Found 1 version of glob").
- `pnpm why rimraf` → `rimraf@6.1.4` only, via `temp@0.9.4` → `electron-winstaller@5.4.4`.
- `pnpm why @electron/asar` → `@electron/asar@4.3.4` only.
- `pnpm-lock.yaml` package keys: only `glob@14.0.7`, `@electron/asar@4.3.4`, `rimraf@6.1.4`; no `glob@7`, `rimraf@2`, `asar@3` strings anywhere.
- Installed tree scan (recursive, all nested `node_modules`): one `glob` (14.0.7), one `rimraf` (6.1.4), one `@electron/asar` (4.3.4).

### 3. Patch inspection
- File: `electron-wrapper/patches/electron-installer-common@0.10.4.patch` (1149 bytes, pure ASCII).
- Two hunks only: `src/installer.js` and `src/readmetadata.js`; each drops `const { promisify } = require('util')` and replaces `promisify(require('glob'))` with `const { glob } = require('glob')`. No other edits, no binary content.
- `git apply --check` and `git apply` against a pristine `npm pack electron-installer-common@0.10.4` extract: both exit 0; resulting diff is exactly 2 insertions / 6 deletions across those two files.
- `node_modules/.pnpm_patches/electron-installer-common@0.10.4/src/{installer,readmetadata}.js` contain the patched lines (pnpm applied it during install).

### 4. Makers / package
- `pnpm verify:makers` → exit 0 (also re-run after frozen install and in scratch copy).
- `pnpm package` → exit 0, all forge steps green.

### 5. Clean frozen install (regression guard for forge 8)
- Scratch: `package.json`, `pnpm-lock.yaml`, `.npmrc` (`node-linker=hoisted`) **plus `patches/`** (mandatory — the lockfile references `patches/electron-installer-common@0.10.4.patch`; omitting it fails a frozen install).
- `pnpm install --frozen-lockfile` → exit 0, 152 packages, "Lockfile is up to date".
- Resolved: `glob@14.0.7`, `@electron/asar@4.3.4`, `rimraf@6.1.4`, `electron-winstaller@5.4.4`.
- `node_modules/.modules.yaml` → `skipped` contains only the optional deb/rpm chain (`electron-installer-debian`, `-redhat`, `electron-installer-common` + its deps); **no `glob`, `@electron/asar`, or `electron-winstaller`**.
- `pnpm verify:makers` → exit 0; `pnpm audit` → "No known vulnerabilities found".

### 6. End-to-end make
- `pnpm make` started 17:59:19, exit 0; squirrel target green.
- Fresh artifacts in `out/make/squirrel.windows/x64/`:
  - `la-checkers_2d-1.0.0-full.nupkg` 144,412,540 B @ 18:00:32
  - `la-checkers-2d-1.0.0 Setup.exe` 145,166,336 B @ 18:00:45
  - `RELEASES` @ 18:00:32
  All timestamps are after this run's start (pre-existing `out/` from 17:53 was overwritten).

### 7. Change-set
Modified: `electron-wrapper/package.json`, `electron-wrapper/pnpm-lock.yaml`,
`doc/backlog/open/dev-glob7-installer-toolchain.md`, **`doc/backlog/open/dev-tar8-nodegyp-native-rebuild.md` (not in the claimed list)**.
Untracked: `electron-wrapper/patches/` (new), `doc/todo.txt`, `doc/tools.txt`.
No changes to `src/`, `main.js`, `preload.js`, `forge.config.js`. Nothing committed.
Note: `patches/` is not git-ignored (verified `git check-ignore` → not matched), so it will be committed normally.

## Notes / corrections to the resolution write-up

1. **eic patch is inert on Windows.** `electron-installer-debian/redhat` declare `os: [darwin, linux]`, so `electron-installer-common` is skipped on win32 (both repo tree and clean install). The patch therefore cannot be exercised by `pnpm make` on Windows — the "make exercises the patched eic" statement is not accurate for this platform; only squirrel/electron-winstaller is exercised. Patch validity was verified separately (below).
2. **Isolated patch functional test** (fresh install of `electron-installer-common@0.10.4` with `glob@14.0.7` + `@electron/asar@4.3.4`, patched sources copied in): module loads; `readMetadata()` reads `package.json` from a real `app.asar` via asar 4 `extractFile`; the `*.app/Contents/Resources` glob branch resolves. `ElectronInstaller.movePackage()` runs without throwing.
3. **glob 14 backslash behaviour differs from glob 7** (doc says "same as glob 7" — incorrect). Same Windows pattern (`<dir>\*`): glob 14.0.7 → 0 matches; glob 7.2.3 → 1 match. `movePackage()` therefore silently moves nothing on Windows. Practical impact is nil because eic only runs on darwin/linux (forward slashes), but the written justification is wrong.
4. **`temp.cleanup()` is broken by the rimraf 6 override** (doc says "fire-and-forget promise instead" — incorrect). `temp@0.9.4` calls `rimraf(path, opts, cb)`; rimraf 6's CJS export is a namespace object (no callable default), so it throws `TypeError: rimraf is not a function` synchronously. `temp.cleanupSync()` still works (verified: tracked dir removed) and electron-winstaller only uses `temp.track()` / `temp.mkdir`, so `pnpm make` is unaffected. Filed: `doc/backlog/open/dev-temp-rimraf6-cleanup-api.md`.
5. `doc/ai_doc/workflow_current.md` left untouched (pipeline is idle; no active issue).

## Gaps / residual risk
- deb/rpm makers still unverified (Linux-only, cannot run here); first Linux CI `pnpm make` remains the real check.
- eic patch must be re-validated on any `electron-installer-common` bump (lockfile `patch_hash` pins it, so an upstream change breaks the patch loudly).
- `@electron/asar` 4.x is forced under `electron-winstaller` (declares `^3.2.1`); only `extractFile` is used and it worked in the real make, but this remains an unverified-surface override for future winstaller changes.

## Verdict
**PASS** — `pnpm audit` is zero across all severities; glob/rimraf/asar are singletons at the patched versions; patch is minimal and applies cleanly to the pristine package; `verify:makers`, `package`, and `make` all exit 0 with a fresh squirrel artifact; clean frozen install reproduces the tree with the patch and without skipping the packaging toolchain. Doc corrections noted above; no src changes required.
