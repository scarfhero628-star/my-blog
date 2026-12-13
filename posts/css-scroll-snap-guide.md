---
title: CSS Scroll Snap 완전 가이드 — 순수 CSS로 슬라이더와 부드러운 스크롤 경험 만들기
date: 2026-12-13
tags: [CSS, Scroll Snap, 웹 개발, UX, 프론트엔드]
description: JavaScript 없이 CSS만으로 슬라이더, 풀페이지 스크롤, 카드 캐러셀을 구현하는 CSS Scroll Snap의 핵심 개념과 실전 활용법을 소개합니다.
---

## CSS Scroll Snap이란?

사용자가 스크롤을 멈췄을 때 콘텐츠가 특정 위치에 "딱 붙어" 정렬되도록 만드는 CSS 기능입니다. 예전에는 이런 동작을 구현하려면 JavaScript로 스크롤 이벤트를 감지하고, 위치를 계산하고, `scrollTo()`를 호출하는 복잡한 코드가 필요했습니다. CSS Scroll Snap을 사용하면 단 몇 줄의 CSS만으로 동일한 효과를 더 부드럽고 성능 좋게 구현할 수 있습니다.

현재 모든 주요 브라우저(Chrome, Firefox, Safari, Edge)에서 지원되며, 실무에서 바로 사용할 수 있는 수준으로 성숙해 있습니다.

---

## 핵심 속성 2가지

CSS Scroll Snap은 **컨테이너(부모)**와 **아이템(자식)** 각각에 속성을 적용하는 방식으로 동작합니다.

### 1. 컨테이너: `scroll-snap-type`

스크롤 방향과 스냅 강도를 정의합니다.

```css
.container {
  scroll-snap-type: x mandatory;
  /* 또는 */
  scroll-snap-type: y proximity;
}
```

- **방향**: `x`(가로), `y`(세로), `both`(양방향)
- **강도**:
  - `mandatory` — 스크롤이 멈추면 반드시 가장 가까운 스냅 포인트로 이동
  - `proximity` — 스냅 포인트 근처일 때만 이동, 멀리 있으면 자유 스크롤

대부분의 슬라이더나 풀페이지 스크롤에는 `mandatory`가 적합합니다. `proximity`는 긴 목록에서 중간 중간 섹션 헤더에 살짝 걸리는 느낌을 줄 때 유용합니다.

### 2. 아이템: `scroll-snap-align`

각 아이템이 스냅될 때 컨테이너 기준으로 어디에 정렬될지를 지정합니다.

```css
.item {
  scroll-snap-align: start;
  /* 또는 center, end */
}
```

- `start` — 아이템의 시작 부분이 컨테이너 시작에 맞춤 (가장 흔히 사용)
- `center` — 아이템이 가운데 정렬
- `end` — 아이템의 끝 부분이 컨테이너 끝에 맞춤

---

## 실전 예제 1: 가로 카드 슬라이더

```html
<div class="slider">
  <div class="slide">슬라이드 1</div>
  <div class="slide">슬라이드 2</div>
  <div class="slide">슬라이드 3</div>
</div>
```

```css
.slider {
  display: flex;
  overflow-x: scroll;
  scroll-snap-type: x mandatory;
  gap: 1rem;
  /* 스크롤바 숨기기 (선택) */
  scrollbar-width: none;
}

.slider::-webkit-scrollbar {
  display: none;
}

.slide {
  flex: 0 0 100%;        /* 각 슬라이드가 컨테이너 너비와 동일 */
  scroll-snap-align: start;
  background: #f0f4ff;
  border-radius: 12px;
  min-height: 300px;
}
```

이것만으로도 완전히 동작하는 터치 친화적 슬라이더가 완성됩니다. iOS Safari에서도 네이티브 모멘텀 스크롤과 함께 부드럽게 동작합니다.

---

## 실전 예제 2: 풀페이지 세로 스크롤

```css
html {
  scroll-snap-type: y mandatory;
  /* 주의: html에 적용할 경우 overflow를 scroll로 지정 */
  overflow-y: scroll;
  height: 100%;
}

section {
  height: 100vh;
  scroll-snap-align: start;
}
```

각 `<section>`이 화면 전체를 채우며, 스크롤할 때마다 다음 섹션으로 "점프"하는 풀페이지 경험을 만들 수 있습니다. 랜딩 페이지나 포트폴리오 사이트에 자주 활용됩니다.

---

## 실전 예제 3: 가운데 정렬 캐러셀

좌우 카드가 살짝 보이는 "피크어보기(peek)" 디자인에는 `center` 정렬이 효과적입니다.

```css
.carousel {
  display: flex;
  overflow-x: scroll;
  scroll-snap-type: x mandatory;
  padding: 0 2rem;      /* 양쪽에 여백을 줘 옆 카드가 살짝 보임 */
}

.card {
  flex: 0 0 80%;        /* 카드가 컨테이너의 80%를 차지 */
  scroll-snap-align: center;
  margin: 0 0.5rem;
}
```

---

## 추가로 알아두면 좋은 속성

### `scroll-snap-stop`

기본적으로 빠르게 스와이프하면 여러 슬라이드를 건너뛸 수 있습니다. 한 번에 하나씩만 이동하게 강제하려면:

```css
.slide {
  scroll-snap-align: start;
  scroll-snap-stop: always; /* 기본값은 normal */
}
```

### `scroll-padding`

컨테이너에 고정 헤더(sticky header)가 있을 때, 스냅 위치가 헤더에 가려지는 문제를 방지합니다.

```css
html {
  scroll-padding-top: 60px; /* 헤더 높이만큼 오프셋 */
}
```

### `scroll-margin`

아이템 자체에 오프셋을 주는 방식으로, 특정 아이템만 스냅 위치를 조정할 때 사용합니다.

```css
.special-item {
  scroll-margin-top: 20px;
}
```

---

## JavaScript 없이 완성도 높이기: CSS만으로 현재 슬라이드 표시

`:target` 가상 선택자와 앵커 링크를 조합하면 CSS만으로 현재 슬라이드를 하이라이트할 수도 있습니다. 다만, 대부분의 실무 프로젝트에서는 현재 인덱스 표시나 "다음" 버튼 같은 UI 제어를 위해 최소한의 JavaScript를 함께 사용합니다.

```javascript
// 현재 보이는 슬라이드 감지 (Intersection Observer 조합)
const observer = new IntersectionObserver(
  (entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        // 현재 활성 슬라이드 업데이트
        updateDots(entry.target.dataset.index);
      }
    });
  },
  { threshold: 0.5 }
);

document.querySelectorAll('.slide').forEach((slide) => observer.observe(slide));
```

---

## 성능과 접근성

CSS Scroll Snap은 브라우저의 네이티브 스크롤 엔진 위에서 동작하기 때문에 JavaScript 기반 슬라이더보다 성능이 뛰어납니다. 특히 모바일에서 60fps 스크롤을 유지하면서도 GPU 가속을 활용합니다.

접근성 측면에서는 몇 가지를 주의해야 합니다:

- **키보드 탐색**: 스크롤 컨테이너에 `tabindex="0"`을 추가하면 키보드로 스크롤할 수 있습니다.
- **감소된 모션**: 사용자가 모션을 줄이도록 설정한 경우에는 `proximity`로 전환하거나 스냅을 비활성화하는 것을 고려하세요.

```css
@media (prefers-reduced-motion: reduce) {
  .slider {
    scroll-snap-type: none;
  }
}
```

---

## 언제 CSS Scroll Snap을 선택할까?

| 상황 | 추천 |
|------|------|
| 간단한 이미지 슬라이더 | CSS Scroll Snap ✅ |
| 풀페이지 랜딩 페이지 | CSS Scroll Snap ✅ |
| 자동 재생 캐러셀 | Swiper.js 같은 라이브러리 |
| 복잡한 전환 애니메이션 | 라이브러리 또는 JS |
| 무한 루프 슬라이더 | 라이브러리 |

단순한 슬라이드 경험이 필요하다면 CSS Scroll Snap이 최선의 선택입니다. 외부 라이브러리 없이 번들 크기를 줄이고, 브라우저 최적화를 그대로 활용할 수 있습니다.

---

## 정리

CSS Scroll Snap은 적은 코드로 높은 완성도의 스크롤 경험을 만드는 강력한 도구입니다. `scroll-snap-type`과 `scroll-snap-align` 두 가지 핵심 속성만 이해하면 대부분의 슬라이더와 풀페이지 스크롤을 구현할 수 있습니다. 다음 프로젝트에서 무거운 슬라이더 라이브러리를 추가하기 전에, CSS Scroll Snap으로 먼저 시도해 보세요.
