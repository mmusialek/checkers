# [dev] Residual glob 7 advisory in Electron installer-making toolchain

- Team: dev
- Status: open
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
