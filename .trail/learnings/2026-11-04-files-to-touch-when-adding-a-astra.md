---
title: Files to touch when adding a new utility family to the vela-rbxts compiler
author: Astra-void
date: 2026-11-04
id: l-8ec86ca2
scope: repo
status: active
touches:
  - packages/runtime/src/index.ts
  - packages/config/src/defaults.json
  - packages/config/src/index.ts
  - packages/vela-rbxts/schema.json
---

## Decided
새 유틸리티 패밀리 추가 시 배선 지점 (2026-07-31 기준):

1. `semantic/utility.rs` — UtilityKind variant, 값 테이블 상수, `parse_utility` prefix, resolver 함수, 필요 시 `needs_config_lookup`/`is_utility_allowed_on_host`
2. `semantic/analyze.rs` — `is_known_tailwind_family`/`is_unimplemented_family` 분류에서 제거
3. `transform/runtime.rs` — lowering match arm (+PendingAxes 병합이 필요하면 flush)
3b. `transform/runtime_host.rs` — **동적 경로도 같이**: `resolveUtilityToken`에 prefix 분기, 여러 토큰이 합쳐지는 값이면 pseudo prop(`SizeX`/`PositionX`/`FontWeight`…) → `applyResolutionProp` → `applyComposed*`(정적 `PendingAxes::flush` 대응). 호스트 제한이 있으면 `TEXT_HOST_PROPS`/`IMAGE_HOST_PROPS`/`SCROLL_HOST_PROPS`에도 prop 이름 추가. 빼먹으면 `the_runtime_host_matches_every_static_utility_prefix` 테스트가 잡아준다(`UTILITY_PREFIXES` const를 순회함) — 단 prefix 문자열만 검사하므로 의미까지는 못 잡는다.
3c. 런타임 헬퍼는 `packages/runtime/src/index.ts`의 **namespace 안**에 넣는다 (`__VelaValue`/`__VelaColor`/`__VelaToken`/`__VelaLua` 등 13개). 최상위에 그냥 선언하면 Luau 200 local register 한도를 갉아먹고, `the_inlined_runtime_stays_inside_luau_s_local_register_budget`(Rust)와 harness의 register budget 체크(120)가 잡는다. namespace 간 참조는 `__VelaX.foo()`로 한정하고, namespace 최상위 `const` 초기화자에서 다른 namespace를 호출하면 안 된다(초기화 순서).
4. `diagnostics/compiler.rs` — 신규 진단 함수
5. `editor/completions.rs` — 후보 추가; `editor/hover.rs` — hover arm (exhaustive match라 빼먹으면 컴파일 에러); `editor/diagnostics.rs` — theme-key 계열이면 `candidate_keys`; 색상 패밀리면 `editor/colors.rs`의 `color_family_spec`
…

## Watch out
대량 유틸리티 추가 작업 시 이 순서대로 배선하고 vela-rbxts-build-environment대로 napi/LSP 재빌드 후 harness로 검증.

새 **테마 축**(colors/radius/spacing/fontFamily 같은)을 추가할 때는 별도 배선이 필요하다: `packages/config/src/defaults.json`(기본값) + `packages/config/src/index.ts`(타입 3곳 + emptyConfig + resolveConfig) + `packages/vela-rbxts/schema.json`(theme와 extend 양쪽) + 컴파일러 `config/model.rs`(ThemeConfig/Input/ExtendInput, camelCase는 `#[serde(rename)]`) + `config/merge.rs`. `test/transform.test.ts` 첫 테스트가 resolve된 config 전체를 `toEqual`로 비교하므로 같이 갱신해야 한다.
…

_From Claude Code's memory of this repo, last updated Aug 4._
