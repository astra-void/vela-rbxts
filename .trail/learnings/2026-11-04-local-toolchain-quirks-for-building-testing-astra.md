---
title: Local toolchain quirks for building/testing the vela-rbxts monorepo
author: Astra-void
date: 2026-11-04
id: l-c6ba16b2
scope: repo
status: active
touches:
  - packages/compiler/index.d.ts
---

## Decided
- Wasm builds fail on this machine because `/opt/homebrew/bin/cargo` (Homebrew rust) shadows the rustup shims in `~/.cargo/bin` on PATH, and the Homebrew sysroot has no `wasm32-unknown-unknown`. The rustup stable toolchain *does* have the target and `wasm-pack` is installed, so prefix commands with `PATH="$HOME/.cargo/bin:$PATH"` — `pnpm --filter @vela-rbxts/compiler-wasm run build` and full `pnpm test` both pass that way. Native release cross-builds use `zig` + `cargo-zigbuild` and are unaffected.
- `pnpm test` in `packages/compiler` rebuilds the napi native addon (`napi build --platform`) before vitest, so Rust changes are picked up automatically; the `.node` binary is gitignored.
- 앱(`rbxts-harness`, `playground`)의 `prebuild`는 더 이상 형제 패키지를 빌드하지 않는다 — turbo의 `^build`가 순서를 보장하고, 예전의 `pnpm --filter vela-rbxts build`는 `rm -rf dist`로 시작해서 병렬 빌드 중 다른 앱의 `dist`를 지웠다. **진입점은 루트 `pnpm build`**다. 앱만 따로 빌드하면 형제의 낡은 `dist`를 쓰게 되고, 특히 `git stash` 왕복 뒤에는 `@vela-rbxts/config` dist가 옛 상태로 남아 **emit이 조용히 달라진다**(rem 스케일러가 통째로 사라지는 식). 앱 빌드 전에 루트 `pnpm build`를 돌릴 것.
- 루트 `pnpm typecheck`의 "You cannot use modules directly under node_modules"(`@rbxts/vela-runtime-{core,vide}#build`)는 단일 turbo 실행에선 재현되지 않는다(2026-11-03 확인, `typecheck`가 자기 `build`에 의존). 같은 체크아웃에서 turbo를 **두 개 동시에** 돌리면 한쪽 postbuild가 다른 쪽 컴파일 중인 `node_modules/@rbxts`를 지워서 생긴다. 루트 build/typecheck/test는 한 번에 하나만 돌릴 것.
…

## Watch out
verify compiler changes via `cargo test` + `pnpm test` in packages/compiler and the LSP via `cargo test` in packages/lsp; run the clippy/fmt pair above before pushing; skip local wasm target checks.
- 패키지 단위 vitest는 `pnpm exec vitest run`으로 돌릴 것. `npx vitest`는 전역 v5를 집어 와서 워크스페이스 의존성을 못 찾는다. `node_modules`가 통째로 없으면 먼저 `pnpm install --frozen-lockfile`이 필요하다(2026-10-30). CLI 테스트는 `@vela-rbxts/rbxtsc-host`를 `dist`로 읽으므로 host를 고친 뒤엔 `pnpm turbo run build --filter=vela-rbxts...`를 먼저 돌려야 한다.

_From Claude Code's memory of this repo, last updated Nov 3._
