---
title: "How to run vela's rbxts-harness inside Roblox Studio and measure runtime behaviour via MCP"
author: Astra-void
date: 2026-11-04
id: l-94b48da3
scope: repo
status: active
touches:
  - packages/runtime/out/init.luau
  - packages/runtime/src/index.ts
---

## Decided
Runtime (not emitted-Luau) verification of the vela runtime host works like this:

1. `pnpm --filter rbxts-harness run build`, then `rojo serve default.project.json --port 34872` from `apps/rbxts-harness`.
2. The user must click Connect in Studio's Rojo plugin — MCP `screen_capture`/`user_mouse_input` only reach the game viewport and play mode, never Studio's plugin UI.
3. `start_stop_play(true)`, then `execute_luau` with `datamodel_type: "Client"` against `Players.LocalPlayer.PlayerGui.ScreenGui`.
4. Rojo syncs into the Edit datamodel only, so after a rebuild you must stop and restart play for changes to appear.
5. `_G` persists across `execute_luau` calls, so arm a `RunService.RenderStepped` sampler into `_G`, fire `user_mouse_input` in a separate call, then read `_G` back.

6. 프로브가 뷰포트 밖(App.tsx 리스트가 화면보다 김)이면 마우스가 못 닿는다 — `GetGuiObjectsAtPosition`으로 먼저 확인하고, 앞 형제들의 `Visible`을 잠깐 false로 두면 UIListLayout이 보이지 않는 자식을 건너뛰어 대상이 위로 올라온다(React가 관리하지 않는 prop이라 리렌더에도 유지됨). 끝나면 복구할 것.
7. 헬퍼 인스턴스(UIStroke 등) 핸들을 변수에 잡아두고 재사용하면 안 된다 — 리렌더로 교체되면 낡은 인스턴스를 읽어 "값이 안 돌아왔다"는 오판이 나온다. 샘플 때마다 `FindFirstChildOfClass`로 다시 찾을 것.

8. 뷰포트 의존 동작(rem 등)은 `workspace.CurrentCamera = nil`로 강제할 수 없다 — 시그널이 deferred라 엔진이 같은 배치 안에서 카메라를 되돌리고, 중간 값이 프레임에 남지 않는다. 실제 창 리사이즈만이 신뢰할 수 있는 트리거다. 대신 현재 뷰포트에서 렌더된 값이 `리터럴 × ratio`와 맞는지 계산해서 대조하면 파이프라인 전체를 증명할 수 있다.
…

## Watch out
Studio play mode runs ~15 fps, so a 0.15s transition is too short to distinguish a tween from a snap — use `duration-1000 ease-linear` probes for timing claims. See vela-rbxts-build-environment for the PATH fix builds need.

_From Claude Code's memory of this repo, last updated Oct 31._
