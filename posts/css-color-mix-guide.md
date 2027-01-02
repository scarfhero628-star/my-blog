---
title: CSS color-mix() 가이드 — 색상 변형을 변수 하나로 만들기
date: 2027-01-02
tags: [CSS, color-mix, 디자인 토큰, 프론트엔드]
description: color-mix()와 상대 색상 문법으로 hover, 비활성, 투명 색상을 기준 색 하나에서 계산하는 방법을 정리합니다.
---

## 왜 color-mix()인가

버튼의 hover 색, 테두리 색, 비활성 배경색을 만들려고 `--primary-dark`, `--primary-light`, `--primary-20` 같은 변수를 계속 늘려 본 적이 있을 것입니다. 기준 색이 바뀌면 파생 색을 전부 손으로 고쳐야 하죠. `color-mix()`는 두 색을 원하는 비율로 섞어 **브라우저가 파생 색을 계산**하게 해 줍니다.

## 기본 문법

```css
color: color-mix(in srgb, red 30%, blue);
```

- `in srgb`: 섞는 색 공간입니다.
- `red 30%`: 첫 번째 색의 비율입니다. 생략한 쪽은 나머지(70%)가 됩니다.
- 비율 합이 100%가 아니면 정규화되고, 합이 100% 미만이면 투명도로 반영됩니다.

## 실전 패턴

### 1. 기준 색에서 hover 색 만들기

```css
:root {
  --primary: #3b82f6;
}

.button {
  background: var(--primary);
}

.button:hover {
  /* 검정을 15% 섞어 어둡게 */
  background: color-mix(in oklab, var(--primary), black 15%);
}
```

### 2. 투명도 변형

```css
.badge {
  background: color-mix(in srgb, var(--primary) 15%, transparent);
  border: 1px solid color-mix(in srgb, var(--primary) 40%, transparent);
}
```

기준 색 하나로 배경과 테두리를 모두 파생할 수 있어 토큰 수가 크게 줄어듭니다.

### 3. 다크 모드 대응

```css
.card {
  background: color-mix(in oklab, var(--surface), var(--text) 6%);
}
```

표면 색에 텍스트 색을 살짝 섞으면 라이트·다크 양쪽에서 자연스러운 구분선과 배경이 만들어집니다.

## 색 공간 고르기

| 색 공간 | 특징 |
| --- | --- |
| `srgb` | 익숙하지만 중간 톤이 탁해질 수 있음 |
| `oklab` | 사람의 지각에 가깝게 균일하게 섞임 (추천) |
| `oklch` | 색상(hue) 축 보간, 선명한 그라데이션에 적합 |

명도를 자연스럽게 다루고 싶다면 `oklab`을 기본으로 쓰는 것이 무난합니다.

## 상대 색상 문법과 함께 쓰기

`color-mix()`가 "섞기"라면, 상대 색상(relative color)은 "한 채널만 바꾸기"입니다.

```css
.muted {
  /* 기준 색의 명도만 유지하고 채도를 낮춤 */
  color: oklch(from var(--primary) l calc(c * 0.4) h);
}
```

두 기능을 함께 쓰면 디자인 토큰을 최소한으로 유지하면서도 다양한 상태 색을 표현할 수 있습니다.

## 주의할 점

- 모든 최신 브라우저에서 지원되지만, 구형 환경을 위해 단색 폴백을 먼저 선언해 두세요.
- 상대 색상 문법은 `color-mix()`보다 지원 시기가 늦으므로 `@supports`로 분기하는 것이 안전합니다.
- 접근성을 위해 섞은 결과의 **명암비**를 반드시 확인하세요.

```css
.link {
  color: #1d4ed8; /* 폴백 */
  color: color-mix(in oklab, var(--primary), black 20%);
}
```

## 마무리

`color-mix()`는 색상 파생 규칙을 CSS 안에 선언적으로 담아 줍니다. 기준 색 하나만 바꿔도 hover, 배경, 테두리가 함께 따라오므로 디자인 토큰 관리가 훨씬 단순해집니다. 다음 프로젝트에서는 파생 색 변수를 늘리기 전에 먼저 `color-mix()`로 해결할 수 있는지 살펴보세요.
