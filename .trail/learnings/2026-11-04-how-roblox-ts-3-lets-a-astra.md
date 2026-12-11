---
title: "How roblox-ts 3 lets a broken Vela build pass, and how to reproduce it against ARCANUM…"
author: Astra-void
date: 2026-11-04
id: l-f5ff2b08
scope: repo
status: active
touches:
  - scripts/harness/verify-fail-closed.cjs
---

## Decided
roblox-ts 3.0.0 behaviors that decided the fail-closed design (verified 2026-11-02):

- A transform plugin that **throws while loading** (e.g. the napi compiler cannot load) is caught by `createTransformerList` and reported as a *warning* ("Transformer `vela-rbxts/transformer` was not found"); the build exits 0 with raw `className` in the Luau. Simulate with `NAPI_RS_NATIVE_LIBRARY_PATH=/nonexistent.node` (the napi loader does not fall back when it is set).
- Error diagnostics added through `context.addDiagnostic` **do** fail rbxtsc (exit 1, no Luau).
- Incremental builds only transform changed files, so a config that broke after the last build went unreported. But `compileFiles` always runs and TS `transformNodes` calls every transformer factory with a context even for zero files, so a build-level check in the context factory still runs.
- A valid config edit under an incremental build leaves unchanged files lowered against the old theme (documented limitation, no fix).

ARCANUM (`~/Desktop/Workspace/rojo/arcanum`) is **not a git repo**, so verify in a scratchpad copy: `cp -R`, pack Vela with ARCANUM's own `scripts/vendor/pack.mjs` into `vendor/vela`, then `pnpm install --fix-lockfile` (plain install trusts the same-version integrity and skips). Aruna's default build uses a cached incremental stage in the OS temp dir; `--no-cache` is a fresh one. Its `scripts/check-ui-styles.mjs` fails on any Vela diagnostic.
…

## Watch out
keep `vela-rbxts/transformer` loading the host lazily and the per-build config check in `createVelaProgramTransformer`; the harness `scripts/harness/verify-fail-closed.cjs` exercises all three real-build cases. See vela-clean-consumer-verification for the general tarball recipe.

_From Claude Code's memory of this repo, last updated Nov 2._
