---
title: Vela의 Vide 타깃
author: Astra-void
date: 2026-11-04
id: l-003aec39
scope: repo
status: active
touches:
  - docs/vide-support-plan.md
---

## Decided
`framework: "vide"`면 `@rbxts/vela-runtime-vide`가 emit에 들어간다 (미지정 시 tsconfig의
`jsxFactory`가 `Vide.jsx`면 추론). 토큰 → 유틸리티 파이프라인과 정적 lowering은 React와 완전히
공유되고, 갈라지는 건 반응성 seam뿐이다. 설계·검증 기록은 `docs/vide-support-plan.md` §9–11.

Vide 호스트가 React 호스트와 구조적으로 다른 지점 (2026-08-10 정리):

- **prop은 thunk 바인딩이 아니라 writer effect 하나**가 쓴다. resolution이 지금 이름 대는 걸
  인스턴스에 쓰고, 사라진 이름은 요소가 선언한 값 → 없으면 클래스 기본값으로 되돌린다. 이름 집합을
  미리 알 필요가 없어야 deferred className이 나중에 내놓는 prop·helper·`hover:`·`divide-*`가
  반영된다. 클래스 기본값은 태그당 부모 없는 프로브 인스턴스에서 읽는다.
- **핸들러와 derivable prop은 Vide에서 같은 타입(함수)**이다. 구분은 인스턴스에 그 이름이
  시그널인지 물어서만 가능하고, 같은 프로브가 답한다 — `action`과 `*Changed`(멤버 아님)까지 걸러진다.
  이걸 안 하면 선언된 prop을 읽을 때 사용자 핸들러가 실제로 호출된다.
- **자식은 부모보다 먼저 만들어진다.** 그래서 호스트가 자기 자식에게 context를 내려줄 수 없고,
  alpha를 이미 만들어진 인스턴스에 직접 쓴다(기억해둔 base 기준이라 누적되지 않음). 컴포넌트만은
  호스트 본문 안에서 실행되므로 진짜 `Vide.context` 스코프를 열 수 있다.
- **margin box는 요소 위의 인스턴스**라 사후에 못 끼운다. 컴파일러가 읽을 수 있는 곳에 `m-*`가
  있으면 `__velaMarginBox`로 미리 알려 호스트가 박스를 먼저 만든다 (`EmitTarget::needs_margin_box_hint`,
  React는 false).

**함정 (2026-11-02 Studio 실측):** 함수 자식(thunk) 안에서 rem 스케일 클래스(`w-6 h-6` 등)를 단 요소를
만들면 `Size`가 `__VelaRem.scale` thunk(반응형 prop)로 emit돼서 Vide가 "cannot create a new reactive
scope inside another reactive scope"로 죽고 **하네스 root 전체가 마운트되지 않는다.** thunk 안 프로브는
raw prop만 쓸 것. 이 결함은 Linear DEV-65로 추적 중.

남은 제약은 둘뿐: 컴포넌트 요소의 prop 이름 집합(한 번 건네받으므로 호출 시점 고정)과, 읽을 수
없는 소스에서만 나오는 `m-*`(런타임이 warn).

**Why:** Vide는 컴포넌트 본문이 한 번만 돌고 트리를 bottom-up으로 짓는다 — React 호스트의 로직을
…

## Watch out
런타임 동작 변경은 `apps/vide-harness`에 프로브를 넣고 Studio에서 실측할 것.
emit 계약만 자동 검증된다(`verify-vide-output.cjs`). 검증 절차는
vela-studio-runtime-verification, 빌드 순서 함정은 vela-rbxts-release-pipeline.

_From Claude Code's memory of this repo, last updated Nov 2._
