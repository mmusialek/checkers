# [dev] Forge 8 lockfile marks installer chain optional; clean install skips @electron/asar@3 + glob@7.2.3

- Team: dev
- Status: done (2026-12-06) — fix applied, QA-verified, committed as 07a31c4
- Created: 2026-12-06
- Source: QA re-verification of sec-deps-20261206 (`doc/ai_doc/records/qa-report-sec-deps-20261206.md`)

## Title
Clean `pnpm install --frozen-lockfile` skips `@electron/asar@3.4.1` and `glob@7.2.3`, so `pnpm make` (squirrel) fails on a fresh clone

## Context
After the forge 7 → 8 upgrade, `electron-wrapper/pnpm-lock.yaml` marks the whole legacy
installer chain `optional: true` (`'@electron/asar@3.4.1'`, `glob@7.2.3`, and
`electron-installer-common@0.10.4` are only reachable through optional maker deps).
On a clean installs pnpm lists both in `node_modules/.modules.yaml` → `"skipped"`:

```
node_modules/.modules.yaml: "skipped": ["@electron/asar@3.4.1", "glob@7.2.3", ...]
```

`electron-winstaller@5.4.4` then throws `Cannot find module 'glob'` (via
`rimraf@2.6.3`), and `require('@electron-forge/maker-squirrel')` fails — so
`pnpm make` (Windows squirrel target) breaks from a fresh clone/CI. `pnpm package`
and the packaged app are unaffected (dev deps are pruned from `app.asar`).

Control: installing `HEAD:electron-wrapper/package.json` + `HEAD:electron-wrapper/pnpm-lock.yaml`
(forge 7) into a scratch dir installs `glob@7.2.3` + `@electron/asar@3.4.1` and
`electron-winstaller` loads. `pnpm install --force` on the current tree also repairs it,
which masks the problem on the dev machine.

Observed on: Windows 11, pnpm 10.33.0, Node v25.9.0, `node-linker=hoisted`.

## Proposal
1. Make the asar-3 subtree non-optional on win32, e.g. add `@electron/asar@3.4.1` (or
   `electron-winstaller` + `electron-installer-common`) as an explicit devDependency, or
   narrow `pnpm.overrides`/`publicHoistPattern` so pnpm keeps it installed.
2. Alternatively verify on a clean CI runner whether pnpm ≥10.34 installs optional
   chains correctly; if so, pin the pnpm version in `packageManager` and document
   `pnpm install --force` as a workaround.
3. Add a smoke gate: fresh install → `node -e "require('@electron-forge/maker-squirrel')"`
   before `pnpm make`.

## Acceptance
- Clean clone + `pnpm install --frozen-lockfile` materializes `@electron/asar@3.4.1` and a glob satisfying `rimraf@2` (7.2.3) on Windows.
- `pnpm make --targets @electron-forge/maker-squirrel` succeeds from that state.
- `pnpm audit` unchanged (still only the accepted GHSA-c6wh-w8c3-cv3g moderate, or see `dev-glob7-installer-toolchain.md`).
- `pnpm package` continues to succeed and no app source changes.

## Links
- QA report: `doc/ai_doc/records/qa-report-sec-deps-20261206.md` (Finding F1)
- Sibling: `doc/backlog/open/dev-glob7-installer-toolchain.md`, `doc/backlog/open/dev-tar8-nodegyp-native-rebuild.md`
- `electron-wrapper/pnpm-lock.yaml` (`'@electron/asar@3.4.1': ... optional: true`), `electron-wrapper/.npmrc` (`node-linker=hoisted`)

## Resolution

**Reproduced** in a scratch copy (`package.json` + lockfile + config, fresh `node_modules`, shared store):
`pnpm install --frozen-lockfile` → exit 0, `skipped: ["@electron/asar@3.4.1", ..., "glob@7.2.3", ...]`,
`require('@electron-forge/maker-squirrel')` → `Cannot find module 'glob'`
(require stack: `rimraf` → `temp` → `electron-winstaller` → maker-squirrel).

**Root cause.** Forge 8 moved the per-platform installer packages into `optionalDependencies`
of the makers (`@electron-forge/maker-squirrel` → `optionalDependencies.electron-winstaller`,
same for `maker-deb` → `electron-installer-debian`, `maker-rpm` → `electron-installer-redhat`).
pnpm therefore marks every package reachable *only* through those edges `optional: true` in the
lockfile, and — because the deb/rpm branches are `os`-gated away on win32 — it ends up skipping
the shared installer subtree too (`@electron/asar@3.4.1`, `glob@7.2.3`, `commander@5`, …),
including the branch the squirrel maker actually needs.
Cross-check: electron/forge#4284 (`electron-winstaller` as optionalDependency makes resolution
unreliable) and #2656 (fix = declare the installer packages yourself).

**Fix (applied).** Declare the Windows installer explicitly in `electron-wrapper/package.json`:

```json
"devDependencies": { "...": "...", "electron-winstaller": "^5.4.4" }
```

plus a smoke gate script:

```json
"verify:makers": "node -e \"require('@electron-forge/maker-squirrel')\""
```

Lockfile regenerated (`pnpm install --lockfile-only`); the only lockfile delta is removal of
`optional: true` from the `electron-winstaller` branch snapshots + the new importer entry.
Rejected alternatives: forcing `glob>=14` (asar 3 / rimraf 2 API-incompatible, QA-verified);
`publicHoistPattern`/`resolution-mode` (does not change optionality); relying on `--force`
(masks, non-deterministic in CI). `electron-installer-debian`/`-redhat` are left as optional —
they are `os: [darwin, linux]` and install normally on Linux runners.

**Verification (Windows 11, pnpm 10.33.0, node v25.9.0, clean tree — no `--force`):**
- fresh copy + `pnpm install --frozen-lockfile` → exit 0; `skipped` no longer contains
  `@electron/asar@3.4.1` / `glob@7.2.3` / `electron-winstaller`; only `os`-gated deb/rpm entries remain.
- `pnpm verify:makers` → exit 0; `glob` resolves 7.2.3.
- `pnpm make` from that clean install → exit 0, `Making a squirrel distributable for win32/x64` ✔,
  `la-checkers-2d-1.0.0 Setup.exe` (145,154,560 B) + `la_checkers_2d-1.0.0-full.nupkg` (144,400,782 B).
- `pnpm package` (working tree, `out/` removed) → exit 0.
- `pnpm install --frozen-lockfile` (working tree) → "Lockfile is up to date", exit 0.
- `pnpm audit` → unchanged: 1 moderate `glob <=14.0.5` (GHSA-c6wh-w8c3-cv3g), installer-only
  (`electron-installer-debian` → `electron-installer-common` → `glob`) — the accepted residual
  documented in `dev-glob7-installer-toolchain.md`. 0 critical/high.
- No `src/` or application changes.

Follow-up (not blocking): whichever of `maker-deb`/`maker-rpm` builds run in CI on Linux should be
exercised once, since those installers stay optional and are skipped on Windows.

## Independent QA re-verification (2026-12-06)

Re-ran the fix from scratch on Windows 11 / pnpm 10.33.0 / node v25.9.0, `node-linker=hoisted`.
Did not trust the resolution notes above; all assertions below were executed live.

1. **Lockfile inspection** — `electron-wrapper/pnpm-lock.yaml`: importer devDependencies include
   `electron-winstaller: {specifier: ^5.4.4, version: 5.4.4}` (lines ~54-56). Snapshot
   `'@electron/asar@3.4.1'` (line 1005) and `glob@7.2.3` (line 1373), and the
   `electron-winstaller@5.4.4` snapshot (line 1275), carry **no** `optional: true`. The ~36 remaining
   `optional: true` flags are unrelated platform/`@electron/get` optional deps. **PASS**
2. **Clean frozen install (scratch, local `node_modules` untouched)** — copied
   `package.json` + `pnpm-lock.yaml` + `.npmrc` into
   `%TEMP%\qa-asar-verify`, then `pnpm install --frozen-lockfile` → exit 0, `Packages: +167`
   (vs `+151` before), "Done in 10.3s". `node_modules/.modules.yaml` `skipped` array = 26 entries,
   containing only deb/rpm installer tooling (`electron-installer-common@0.10.4`,
   `electron-installer-debian@4.0.0`, `electron-installer-redhat@4.0.0`, `yargs`, etc.).
   **No** `@electron/asar`, `glob`, or `electron-winstaller` in `skipped`. Top-level `glob@7.2.3`,
   `electron-winstaller@5.4.4` present; nested `electron-winstaller/node_modules/@electron/asar`
   = `3.4.1`. **PASS**
3. **Clean-env require probe** — from the scratch dir: `node -e "require('@electron-forge/maker-squirrel')"`
   → exit 0 (`maker-squirrel OK object [MakerSquirrel, __esModule, default]`), no
   `Cannot find module 'glob'`. `createRequire` from `electron-winstaller` resolves
   `@electron/asar@3.4.1` and `glob@7.2.3`; `require('electron-winstaller')` loads. **PASS**
4. **Real `electron-wrapper/` tree** — `pnpm audit --json` → 0 info/low-confirmed, **0 critical,
   0 high, 1 moderate** = `glob <=14.0.5` patched `>=14.0.6` `GHSA-c6wh-w8c3-cv3g` (unchanged).
   `pnpm package` → exit 0, `✔ Packaging for x64 on win32`. Local `node_modules` has
   `electron-winstaller@5.4.4`, nested `@electron/asar@3.4.1`, `glob@7.2.3`. **PASS**
5. **`git status` / `git diff --stat`** — tracked changes = only
   `electron-wrapper/{package.json,pnpm-lock.yaml}` + `src/{package.json,pnpm-lock.yaml}`;
   untracked = `doc/ai_doc/records/qa-report-sec-deps-20261206.md`, `doc/backlog/`, `doc/todo.txt`,
   `doc/tools.txt`. No source/`.ts/.js/.html/.css` changes; nothing outside `electron-wrapper/`,
   `src/`, `doc/`. **PASS**

Scope note: per the re-verification brief, `pnpm make` was not re-run in this pass (item 2/3 cover the
clean-install + maker-squirrel resolution that was the actual F1 failure mode); the build claim above
remains the dev's evidence. **Verdict: all 5 checks PASS — F1 closure confirmed; fix validated.**
