# QA Report — sec-deps-20261206 (forge 8 / advisory remediation re-verification)

**Plan ref:** `doc/ai_doc/records/issue-sec-deps-20261110-plan.md` (follow-up cycle; no new plan file)
**Date:** 2026-12-06 (independent re-verification, not trusting prior reports)
**Scope:** Only `electron-wrapper/package.json`, `electron-wrapper/pnpm-lock.yaml`, `src/package.json`, `src/pnpm-lock.yaml` changed. No application source reviewed.
**Environment:** Windows 11 / PowerShell, pnpm 10.33.0, Node v25.9.0, `node-linker=hoisted` (`electron-wrapper/.npmrc`).
**Method:** every claim re-executed from scratch: audits, lockfile inspection, clean `out/` regeneration, direct `require()` probes, packaged-binary launch, and a HEAD-vs-working-tree lockfile install comparison.

## Claim verification

| # | Claim | Result | Evidence |
|---|---|---|---|
| C1 | `src/` audit = 0 critical/high/moderate | **PASS** | `pnpm audit` → exit 0, "No known vulnerabilities found"; JSON metadata all zero |
| C2 | `electron-wrapper/` audit = exactly 1 moderate `glob <=14.0.5` (GHSA-c6wh-w8c3-cv3g) | **PASS** | JSON: 1 advisory, `glob`, vulnerable `<=14.0.5`, patched `>=14.0.6`, severity moderate; `pnpm audit --prod` → 0 |
| C3 | `src/` `pnpm build` + `pnpm lint` pass | **PASS** | `BUILD_EXIT=0` (`✓ 34 modules transformed`, `✓ built in 7.66s`), `LINT_EXIT=0` |
| C4 | `electron-wrapper/` `pnpm package` succeeds; artifact + binary present | **PASS** | `out/` deleted and regenerated twice; exit 0; `la-checkers-2d.exe` (235,419,648 B), `resources/app.asar` (1,825,142 B), `version` = `42.11.18` |
| C5 | Lockfile resolutions: forge 8.0.1, fuses 2.1.3, electron 42.11.18, tar 8.1.3, cross-spawn 7.1.2, minimatch 11.0.10, glob 14.0.7 in packager chain | **PASS** | All 7 `@electron-forge/*` packages + plugin packages resolve 8.0.1; `@electron/fuses@2.1.3`; `electron@42.11.18`; `tar@8.1.3`; `cross-spawn@7.1.2`; `minimatch@11.0.10`; `glob@14.0.7` nested under `@electron/asar@4.3.4` (packager chain). `glob@7.2.3` remains only in installer chain |
| C6 | No app source modified | **PASS** | `git diff --name-only` = the 4 files only; no `.ts/.js/.html/.css` in `git status`. Extra untracked: `doc/backlog/open/dev-*.md` (2), plus pre-existing 2024 files `doc/todo.txt`, `doc/tools.txt` (unrelated, left untouched) |

## Residual advisory (C2) — dependency routes

`pnpm why glob` (lockfile graph) shows exactly two glob versions; the vulnerable one is 7.2.3, reachable only through installer makers:

- `@electron/asar@3.4.1` → `electron-installer-common@0.10.4` → `electron-installer-debian@4.0.0` (maker-deb) / `electron-installer-redhat` (maker-rpm); also `electron-winstaller@5.4.4` (maker-squirrel)
- `rimraf@2.6.3` → `temp@0.9.4` → `electron-winstaller@5.4.4`
- `glob@14.0.7` (patched) is the packager/runtime chain (`@electron/asar@4.3.4` → `@electron/packager@20.3.1`)

Packaged-app check: `app.asar` (99 entries) contains **no** `glob`, `@electron/asar`, `electron-installer-*`, or `electron-winstaller` paths; its only `node_modules` payload is `electron-squirrel-startup` + `ms`. Advisory is installer-build-only. **Claim 2 confirmed.**

## Packaging + smoke

- `pnpm install --frozen-lockfile` (wrapper, src) → exit 0, "Lockfile is up to date" (lockfile ↔ package.json consistent).
- `pnpm package` from empty `out/` → exit 0, `✔ Packaging for x64 on win32`.
- `main.js` / `preload.js` → `node --check` exit 0; SHA-256 of both inside `app.asar` equals the source files (no drift).
- Packaged exe launched, alive after 8 s, no stdout/stderr, killed cleanly (window/GPU not visually inspected).
- Fuses config (`RunAsNode=false`, `OnlyLoadAppFromAsar=true`, asar-integrity on) applied; app started from asar without integrity error.

## Finding F1 (regression, filed as ticket)

**Fresh install breaks the Windows installer maker.** With the new lockfile, a clean `pnpm install --frozen-lockfile` reports `Packages: +151` and silently puts `@electron/asar@3.4.1` and `glob@7.2.3` in `node_modules/.modules.yaml` → `skipped` (both snapshots are marked `optional: true` in the new lockfile; the HEAD lockfile did not mark `@electron/asar@3.4.1` optional). Consequence: `require('electron-winstaller')` → `Cannot find module 'glob'` → `require('@electron-forge/maker-squirrel')` fails, so `pnpm make` on Windows fails from a fresh clone/CI. Control: installing `HEAD:electron-wrapper/package.json` + `HEAD:electron-wrapper/pnpm-lock.yaml` into a scratch dir yields `glob@7.2.3` + `@electron/asar@3.4.1` and `electron-winstaller` loads. Not caused by the tar/cross-spawn/minimatch overrides per se; triggered by forge 8 making the whole installer chain optional-only. `pnpm install --force` repairs the local tree, which is why the dev machine passes.
Ticket: `doc/backlog/open/dev-forge8-optional-installer-skip.md`.

## Gaps / Risks

- **R1 = F1** (above): `pnpm make` (squirrel/deb/rpm) is not covered by the acceptance gate and is currently broken on a clean install. `pnpm package` and the shipped app are unaffected.
- **R2:** `src` lint script is `eslint eslint.config.js` — it lints only the config file, not `src/**`. Pre-existing; accepted as-is for this change (claim only requires the script to exit 0).
- **R3:** `app.asar` includes packaging metadata (`node_modules/.modules.yaml`, `.pnpm/lock.yaml`) and `devDependencies` directory stubs (`@electron`, `@electron-forge`, etc. with no files). Harmless bloat/metadata leak, pre-existing forge+hoisted behavior.
- **R4:** `main.js` still calls `openDevTools()` in production (pre-existing; out of scope for a dependency change).
- **R5:** npm-style `skipped` optional subtree means `pnpm install --frozen-lockfile` over an existing tree can prune then require `--force`; CI must use a clean install to be deterministic.

## Verdict

- [x] C1 src audit clean — PASS
- [x] C2 wrapper = 1 moderate glob, installer-only, not in packaged app — PASS
- [x] C3 src build + lint — PASS
- [x] C4 package + binary + launch smoke — PASS
- [x] C5 lockfile resolutions — PASS
- [x] C6 no app source changes — PASS
- [ ] Clean-install installer toolchain (`pnpm make`) — **needs Developer** (F1, ticket filed)

**Overall: PASS on the stated claims; one regression risk (F1) requiring Developer follow-up. No application-code defects found.**
