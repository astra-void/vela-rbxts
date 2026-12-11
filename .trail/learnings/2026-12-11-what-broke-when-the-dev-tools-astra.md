---
title: "What broke when the dev tools moved up: pnpm 12, changesets 3, the napi CLI and biome 2.6"
author: Astra-void
date: 2026-12-11
branch: chore/maintenance
cost: { minutes: 29, tokens: 127495 }
id: l-350f7b11
scope: repo
status: active
src: agent
touches:
  - ".github/workflows/release.yaml"
  - package.json
  - pnpm-lock.yaml
  - ".github/workflows/bench.yaml"
  - ".github/workflows/ci.yaml"
  - ".github/workflows/roblox-specs.yaml"
  - ".changeset/config.json"
  - apps/compiler-harness/package.json
  - apps/playground/biome.json
  - apps/playground/package.json
---

## Decided

The December 2026 maintenance pass moved pnpm 10 to 12, changesets 2 to 3, vitest 4 to 5, the napi CLI 3.6 to 3.12 and biome 2.4 to 2.6, and started tracking both Cargo.lock files. Each needed one adjustment that the tools do not announce:

- pnpm 12 rejects a global flag in front of a bare script name (`pnpm -s some-script` fails with "unexpected argument '-s'"). Write `pnpm -s run some-script`, which pnpm 10 also accepts.
- changesets 3 formats the changelogs it writes with whichever formatter it detects. Here it detects biome, which refuses markdown, so `changeset version` exits 1 after it has already rewritten the manifests. `format` is set to false.
- changesets 3 exits 1 when no changeset is pending. The release workflow already refuses that case earlier, so nothing else changed.
- pnpm/action-setup needs v6 (6.1.0 or later) to install pnpm 12.
- @types/node stays on 24 because CI runs Node 24. TypeScript stays on 5.9 because roblox-ts 3 pins it. @types/vscode stays with the extension's `engines.vscode`.

## Tried and ruled out

- Reading the TS7006 flood in the compiler's typecheck as a type regression from the upgrade. The cause was an empty `index.d.ts`: after the napi CLI changes version, a cached cargo build re-expands no macros, so the CLI finds no type definitions and writes a 0-byte file. Touch a Rust source and rebuild once; later cached builds are fine.
- Running the release pack and verify steps locally. They need the binaries of all six targets, so they stop at the completeness check. Only plan and the host-target build can be run on one machine.

## Watch out

- The `pnpm` on this machine's PATH is a pnpm 12 launcher that hands over to the version in `packageManager`. A command line the launcher cannot parse fails before the handover, so a local failure does not prove the pinned version fails, and a local pass does not prove CI's directly installed version passes.
- To test a changesets upgrade, add a throwaway changeset, run `pnpm run release:version`, read the diff and reset. Do the same on the old version first so there is something to compare with.
- After removing a transitive dependency by upgrading its parent (changesets 3 dropped spawndamnit and with it cross-spawn), the matching security floor in the overrides no longer matches anything. It was left in as a floor.
- With the Cargo.lock files tracked, `cargo update` is now a deliberate change, and `cargo audit` run inside each crate directory is the only Rust advisory check: CI does not run one.

In the code:

- `.github/workflows/release.yaml`, step "Resolve release tag"
- `.changeset/config.json`, key `format`
- `packages/compiler/index.d.ts` (generated, gitignored); `touch packages/compiler/src/lib.rs` then `pnpm --filter @vela-rbxts/compiler run build`
- `scripts/release/sync-crate-versions.ts` rewrites the crate versions inside both locks
- `pnpm release:plan --tag next --dry-run`, `pnpm release:build --native-target aarch64-apple-darwin`, `pnpm release:build --lsp-target aarch64-apple-darwin`
