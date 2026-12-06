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
