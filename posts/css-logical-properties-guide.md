---
title: CSS 논리 속성 가이드 — left/right 대신 inline/block으로 다국어 레이아웃 만들기
date: 2026-12-24
tags: [CSS, 논리 속성, 국제화, 프론트엔드]
description: margin-left 같은 물리 속성 대신 margin-inline-start 같은 논리 속성을 써서 RTL과 세로쓰기까지 대응하는 방법을 정리합니다.
---

## 왜 논리 속성인가?

우리는 오랫동안 `margin-left`, `padding-right`, `border-top`처럼 **물리적인 방향**으로 스타일을 작성해 왔습니다. 하지만 아랍어나 히브리어처럼 오른쪽에서 왼쪽으로 쓰는(RTL) 언어, 또는 일본어·중국어의 세로쓰기 환경에서는 "왼쪽"이라는 기준이 더 이상 의미 있는 시작점이 아닙니다.

CSS 논리 속성(Logical Properties)은 화면의 물리적 방향이 아니라 **글쓰기 방향**을 기준으로 레이아웃을 표현합니다. 한 번 작성하면 언어 방향이 바뀌어도 레이아웃이 자연스럽게 따라갑니다.

## 핵심 개념: inline과 block

논리 속성은 두 개의 축을 기준으로 합니다.

- **inline 축**: 글자가 흐르는 방향 (한국어·영어에서는 가로)
- **block 축**: 문단이 쌓이는 방향 (한국어·영어에서는 세로)

각 축에는 시작(start)과 끝(end)이 있습니다.

| 물리 속성 | 논리 속성 (LTR 가로쓰기 기준) |
| --- | --- |
| `margin-left` | `margin-inline-start` |
| `margin-right` | `margin-inline-end` |
| `padding-top` | `padding-block-start` |
| `padding-bottom` | `padding-block-end` |
| `width` | `inline-size` |
| `height` | `block-size` |
| `left` / `right` | `inset-inline-start` / `inset-inline-end` |
| `text-align: left` | `text-align: start` |

## 실전 예제

### 아이콘이 있는 버튼

```css
/* 이전: RTL에서는 아이콘 간격이 반대로 어긋남 */
.btn-icon {
  margin-right: 8px;
}

/* 이후: 방향이 바뀌어도 아이콘과 텍스트 사이 간격 유지 */
.btn-icon {
  margin-inline-end: 8px;
}
```

### 축약 속성

두 값을 한 번에 지정하는 축약형도 있어 코드가 짧아집니다.

```css
.card {
  padding-inline: 16px;   /* 좌우(시작/끝) 모두 */
  padding-block: 12px;    /* 상하(시작/끝) 모두 */
  margin-block: 0 24px;   /* 위 0, 아래 24px */
  border-inline-start: 4px solid royalblue;
}
```

### 위치 지정과 크기

```css
.tooltip {
  position: absolute;
  inset-block-start: 100%;
  inset-inline-start: 0;
  max-inline-size: 30ch;
}
```

## 방향을 바꿔 테스트하기

HTML의 `dir` 속성이나 CSS `direction`만 바꿔도 논리 속성으로 작성한 레이아웃이 즉시 뒤집힙니다.

```html
<html lang="ar" dir="rtl">
```

세로쓰기는 `writing-mode`로 확인할 수 있습니다.

```css
.vertical {
  writing-mode: vertical-rl;
}
```

이때 `inline-size`는 세로 방향 길이가 되고, `block-size`는 가로 방향 길이가 됩니다. 이 점이 `width`/`height`와의 가장 큰 차이입니다.

## 도입 시 주의할 점

1. **모든 것을 바꿀 필요는 없습니다.** 방향과 무관한 요소(예: 고정된 그림자 방향)는 물리 속성이 더 적합할 수 있습니다.
2. **`float: left`는 `float: inline-start`로** 바꿀 수 있고, `clear`도 마찬가지입니다.
3. **지원 범위**: 주요 최신 브라우저에서 널리 지원되므로 대부분의 프로젝트에서 바로 사용할 수 있습니다. 필요하면 `@supports`로 폴백을 둡니다.
4. **점진적 마이그레이션**: 새 컴포넌트부터 논리 속성을 쓰고, 린트 규칙(예: stylelint의 `liberty/use-logical-spec`)으로 일관성을 유지하세요.

## 마치며

논리 속성은 "왼쪽/오른쪽"이라는 가정을 "시작/끝"으로 바꾸는 작은 습관입니다. 지금 당장 다국어 지원이 필요 없더라도, 새로 작성하는 CSS에 논리 속성을 쓰면 나중에 RTL이나 세로쓰기를 지원해야 할 때 수정 비용을 크게 줄일 수 있습니다.
