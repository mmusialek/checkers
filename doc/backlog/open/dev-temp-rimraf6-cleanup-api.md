# [dev] `temp.cleanup()` throws under the rimraf 6 override

- Team: dev
- Status: open
- Created: 2026-12-06
- Source: QA verification of `doc/backlog/open/dev-glob7-installer-toolchain.md`

## Title
`temp@0.9.4` async `cleanup()` is broken by `temp>rimraf: ^6.1.4`

## Context
To clear the glob 7 advisory, `electron-wrapper/package.json` overrides `temp>rimraf` to `^6.1.4`.
`temp@0.9.4` calls rimraf with the v3 callback signature:
`rimraf(path, { maxBusyTries: 6 }, callback)`. rimraf 6's CJS export is a namespace object
(`{ rimraf, rimrafSync, sync, ... }`, no callable default), so `require('rimraf')` is an object and
`temp.cleanup()` fails immediately with:

```
TypeError: rimraf is not a function
  at cleanupDirs (node_modules/temp/lib/temp.js:222:5)
```

Verified on Windows, pnpm 10.33.0, Node 25.9.0. `temp.cleanupSync()` is unaffected
(it uses `rimraf.sync`, which exists in v6) — confirmed by deleting a tracked dir.

The current forge chain is unaffected: `electron-winstaller@5.4.4` only uses `temp.track()` and
`promisify(temp.mkdir)` and relies on the exit-time sync cleanup, and `pnpm make` passes. The
risk is latent: any consumer (or future `electron-winstaller`/`electron-squirrel-startup`
version) that calls `temp.cleanup()` will throw, and the resolution write-up in
`dev-glob7-installer-toolchain.md` incorrectly describes the failure mode as a
"fire-and-forget promise".

## Proposal
1. Prefer removing the `temp>` override as soon as `electron-winstaller` 6.x (asar 4, no `temp`)
   is released and `@electron/forge` accepts it — then drop the rimraf override entirely.
2. Until then, keep the override (audit must stay at zero) and correct the residual-risk wording
   in `dev-glob7-installer-toolchain.md` to "async `cleanup()` throws `TypeError: rimraf is not a
   function`; only `cleanupSync()` works".
3. If a hard fix is ever needed: `pnpm.patchedDependencies` for `temp@0.9.4` calling
   `require('rimraf').rimraf` and returning the promise, or pin `rimraf@^3.0.2` if a clean
   advisory-free version exists at that time (recheck `pnpm audit`).

## Acceptance
- `node -e "const t=require('temp'); t.track(); t.mkdirSync('x'); t.cleanup(()=>console.log('cb'))"`
  removes the dir and invokes the callback (or the override is gone because `temp` left the tree).
- `pnpm audit` remains at zero advisories.
- `pnpm make` (squirrel) still exits 0.

## Links
- `doc/ai_doc/records/qa-report-dev-glob7-installer-toolchain.md`
- `doc/backlog/open/dev-glob7-installer-toolchain.md`
- `electron-wrapper/package.json` (`pnpm.overrides["temp>rimraf"]`)
