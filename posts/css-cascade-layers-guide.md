---
title: CSS Cascade Layers 가이드 — @layer로 specificity 전쟁 끝내기
date: 2026-12-28
tags: [CSS, Cascade Layers, 아키텍처, 프론트엔드]
description: @layer로 스타일의 우선순위를 명시적으로 설계해 !important와 선택자 경쟁 없이 CSS를 관리하는 방법을 정리합니다.
---

## 왜 Cascade Layers인가

CSS가 커지면 어느 순간 "이 스타일이 왜 안 먹지?"라는 질문을 하게 됩니다. 원인은 대부분 **명시도(specificity)** 싸움입니다. 라이브러리 스타일을 덮어쓰려고 선택자를 길게 쓰고, 그래도 안 되면 `!important`를 붙이다 보면 코드는 점점 통제 불능이 됩니다.

Cascade Layers(`@layer`)는 이 문제를 **레이어 순서**라는 새로운 축으로 해결합니다. 명시도보다 레이어 순서가 먼저 비교되므로, 낮은 명시도의 선택자도 상위 레이어에 있다면 이깁니다.

## 기본 문법

```css
/* 1. 레이어 순서를 먼저 선언 */
@layer reset, base, components, utilities;

@layer reset {
  * { margin: 0; box-sizing: border-box; }
}

@layer components {
  .button { padding: 0.5rem 1rem; background: steelblue; color: white; }
}

@layer utilities {
  .bg-red { background: crimson; }
}
```

핵심 규칙은 다음과 같습니다.

- 나중에 선언된 레이어가 앞선 레이어보다 우선합니다.
- 레이어에 속하지 않은 스타일(unlayered)은 **모든 레이어보다 우선**합니다.
- 맨 위에서 `@layer a, b, c;`로 순서만 선언해 두면 이후 파일 로딩 순서와 무관하게 우선순위가 고정됩니다.

## 명시도보다 순서가 먼저

```css
@layer components, utilities;

@layer components {
  nav ul li a.link { color: blue; } /* 명시도 높음 */
}

@layer utilities {
  .text-red { color: red; } /* 명시도 낮음 */
}
```

위 경우 `.text-red`가 이깁니다. 명시도는 같은 레이어 안에서만 비교되기 때문입니다. 유틸리티 클래스가 `!important` 없이도 컴포넌트 스타일을 덮어쓸 수 있다는 뜻입니다.

## 실전 활용 패턴

### 1. 서드파티 CSS 격리

외부 라이브러리를 가장 낮은 레이어로 가져오면 내 스타일이 항상 우선합니다.

```css
@layer vendor, app;
@import url("library.css") layer(vendor);

@layer app {
  .card { border-radius: 12px; }
}
```

### 2. 중첩 레이어

```css
@layer components {
  @layer card, modal;
}
/* 외부에서는 components.card 로 접근 */
@layer components.card {
  .card { padding: 1rem; }
}
```

### 3. 권장 레이어 구성

| 레이어 | 역할 |
| --- | --- |
| reset | 브라우저 기본 스타일 초기화 |
| tokens | 디자인 토큰, CSS 변수 |
| base | 요소 기본 스타일 |
| components | 재사용 컴포넌트 |
| utilities | 단일 목적 유틸리티 |

## 주의할 점

1. **`!important`는 순서가 반대**입니다. 중요 선언에서는 앞선 레이어가 이깁니다. 사용자 에이전트 스타일의 `!important`가 항상 우선하는 것과 같은 논리입니다.
2. unlayered 스타일이 레이어를 모두 이기므로, 기존 코드를 점진적으로 옮길 때 의도치 않은 우선순위 역전이 생길 수 있습니다.
3. 레이어 순서는 **처음 선언된 위치**로 결정됩니다. 순서 선언 줄을 파일 맨 위에 두는 습관을 들이세요.
4. DevTools의 Styles 패널에서 레이어 이름을 확인할 수 있으니 디버깅에 활용하세요.

## 마무리

Cascade Layers는 CSS에 "아키텍처"를 도입하는 가장 가벼운 방법입니다. 새 프로젝트라면 `reset → base → components → utilities` 구조로 시작하고, 기존 프로젝트라면 서드파티 CSS부터 레이어로 감싸 보세요. 명시도 계산에 쓰던 시간을 실제 디자인에 쓸 수 있게 됩니다.
