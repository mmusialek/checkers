# [dev] tar 8 override is required for audit but incompatible with node-gyp native header download

- Team: dev
- Status: open
- Created: 2026-12-06
- Source: pnpm audit remediation (electron-wrapper)

## Title
Revisit tar 8 / node-gyp compatibility before adding native modules

## Context
All tar advisories are patched only in tar >=8.0.0, so `electron-wrapper/package.json`
now pins `pnpm.overrides.tar` to `^8.1.3`. However, `node-gyp@12.4.0` (pulled in by
`@electron/rebuild@4.2.1` via `@electron-forge/core-utils@8.0.1`) still uses tar 7's
removed stream API: `pipeline(res.body, tar.extract({...}))` in
`node-gyp/lib/install.js`. With tar 8, `tar.extract()` returns a Promise, so the
header-download path that runs on first native-module rebuild fails. This app has
zero native modules today, so `electron-forge package` succeeds and the game is
unaffected.

## Proposal
Do not force tar 7 back (that reintroduces high-severity advisories). Instead, when
a native module is introduced or node-gyp gains tar 8 support:
1. Upgrade `node-gyp`/`@electron/rebuild` to a version whose tar dependency is `>=8`.
2. If no release exists, apply a narrowly scoped `pnpm.patchedDependencies` fix to
   node-gyp's install.js (adapt the streaming extract to tar 8 `input`).
3. Re-run `pnpm package` + a real `electron-rebuild` against a trivial native module.

## Acceptance
- `pnpm why tar` shows only `>=8.0.0` and `electron-rebuild` completes for a native module.
- `pnpm audit` remains free of tar advisories.
- No app source changes.

## Links
- Advisory set: GHSA-9239-v992-p74f and related tar advisories (patched >=8.0.0)
- `electron-wrapper/package.json` override `tar: ^8.1.3`
- node-gyp `lib/install.js` streaming extract code path

## Feasibility assessment (2026-12-06)

**Verdict: BLOCKED. No released node-gyp accepts tar >=8; the upstream fix is still an open PR. A 2-line `pnpm.patchedDependencies` workaround is feasible now but unnecessary until a native module lands.**

Upstream snapshot (npm registry + GitHub, checked 2026-12-06):
- `node-gyp` 13.1.0 (latest, 2026-10) still declares `tar ^7.5.7`, and `lib/install.js` is unchanged from 12.4.0: `pipeline(res.body, …, tar.extract({…}))` (verified in both tarballs).
- nodejs/node-gyp#3395 (2026-12-04) confirms 13.1.0 resolves `tar@7.5.24` and that the Dec 2026 tar advisories are fixed only in 8.x.
- nodejs/node-gyp#3396 (open PR, updated 2026-12-06) bumps `tar` to `^8.0.2` and adapts the stream: `(source) => tar.extract({ input: source, … })`. Not merged, not released.
- `@electron/rebuild` 4.2.1 (latest, 2026-10; `main` too) pins `node-gyp ^12.2.0`; `@electron-forge/*` 8.0.1 is latest → no bump in the chain pulls a tar-8-ready node-gyp.
- tar 7 cannot be reinstated: GHSA-9239-v992-p74f (<8.0.0), GHSA-25mm-r35j-6hgm (7.5.22–<8.0.0) and GHSA-7c32-79xj-j3jp (<8.0.2) are all high severity; 8.1.3 is clean.
- Note for the eventual bump: node-gyp 13 engines are `^22.22.2 || ^24.15.0 || >=26.0.0`, which excludes the Node 25.9.0 used locally — plan Node 24/26 (or an engines override) when moving off node-gyp 12.

Re-check triggers: #3396 merged + released, then `npm view node-gyp@latest dependencies.tar` (expect `^8`), followed by an `@electron/rebuild` release allowing node-gyp 13 and a forge release. `pnpm why tar` / `pnpm audit` remain the gate.

Optional workaround if a native module lands first (~2 lines, mirrors #3396):
1. Keep `tar: ^8.1.3`; add `pnpm.patchedDependencies["node-gyp@12.4.0"]` changing only the piped call in `lib/install.js` to `(source) => tar.extract({ input: source, strip: 1, cwd: tarExtractDir, filter: isValid, onwarn })`.
2. Verify: `pnpm why tar` (only >=8), `pnpm audit` (no tar advisories), then a real `electron-rebuild`/`pnpm make` against a throwaway native module (the header-download path is the one that breaks).
3. Risk: patch must be re-validated on every node-gyp bump; zero exposure today (no native modules, packaging does not download headers).

Status recommendation: keep open; no actionable change until the node-gyp fix is released (or a native module is actually introduced).
