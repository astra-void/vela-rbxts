---
title: "How to verify vela-rbxts in a clean consumer project from local tarballs, and the pnpm…"
author: Astra-void
date: 2026-11-04
id: l-f6807318
scope: repo
status: active
touches:
  - package.json
  - pnpm-workspace.yaml
  - packages/rbxtsc-host/src/runtime-install.ts
  - scripts/release/utils/packed-consumer.ts
---

## Decided
레포 밖 클린 프로젝트로 소비자 경로를 검증하는 방법 (2026-08-10 확립):

1. 워크스페이스 패키지를 스테이징 복사본으로 만들어 `workspace:*` 범위를 로컬 버전으로 치환한 뒤 `npm pack --ignore-scripts`. 대상: types, config, ir, core, compiler, rbxtsc-host, runtime-core, runtime, runtime-vide, vela-rbxts.
2. `@vela-rbxts/compiler`는 `files`에 `compiler.darwin-arm64.node`를 추가하고 `optionalDependencies`를 지운다 — napi `index.js`가 로컬 `.node`를 먼저 찾으므로 npm에 이미 올라간 구버전 플랫폼 패키지를 끌어오지 않는다.
3. 클린 프로젝트는 **npm**으로 설치하고 package.json `overrides`로 모든 `@vela-rbxts/*`·`@rbxts/vela-*`를 tarball에 고정한다. pnpm v11은 package.json의 `pnpm.overrides`를 더 이상 읽지 않으니(경고만 뜨고 무시) pnpm으로 할 거면 `pnpm-workspace.yaml`의 `overrides`를 써야 한다.
4. `rojo build default.project.json -o place.rbxlx` 후 `<string name="Name">` 를 훑으면 어떤 모듈이 실제로 플레이스에 실리는지 확인된다 — 런타임 require 해결을 Studio 없이 증명하는 가장 싼 방법.

**Why:** 런타임을 core/react/vide로 쪼개면서 `@rbxts/vela-runtime-core`가 **전이 @rbxts 의존성**이 됐다. pnpm 기본(isolated) 링커에서는 `node_modules/@rbxts`에 직접 의존성만 심볼릭 링크로 놓이므로 core가 빠지고, 컴파일은 통과하지만 플레이 시 `TS.getModule`이 "Could not find module: vela-runtime-core"로 죽는다. main 시절 런타임의 유일한 전이 @rbxts 의존성은 README가 직접 설치시키는 `@rbxts/services`뿐이라 이 함정이 없었다.
…

## Watch out
소비자 문서는 npm/hoisted 전제를 명시하거나 core를 직접 설치 목록에 넣어야 한다. 검증 시엔 npm(플랫) 경로와 pnpm 기본 경로를 둘 다 돌려서 차이를 본다. vela-studio-runtime-verification은 그다음 단계(실제 렌더 확인), vela-rbxts-release-pipeline은 실제 배포 경로.

_From Claude Code's memory of this repo, last updated Nov 3._
