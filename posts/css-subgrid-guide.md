---
title: CSS Subgrid 가이드 — 중첩된 그리드를 부모 트랙에 정렬하기
date: 2026-12-30
tags: [CSS, Subgrid, 레이아웃, 프론트엔드]
description: subgrid로 카드 같은 중첩 요소의 내부 영역을 부모 그리드 트랙에 맞춰 정렬하는 방법을 정리합니다.
---

## 왜 subgrid가 필요한가

그리드 안에 카드를 나란히 배치하면 카드마다 제목 길이와 본문 길이가 달라서 버튼의 위치가 들쭉날쭉해지기 쉽습니다. 카드 내부도 `display: grid`로 만들어도, 내부 그리드는 부모와 독립적이기 때문에 이웃 카드의 행 높이를 알지 못합니다. 예전에는 JavaScript로 높이를 맞추거나 고정 높이를 쓰는 편법이 필요했습니다.

`subgrid`는 자식 그리드가 부모 그리드의 트랙 정의를 **그대로 물려받도록** 해 주는 값입니다. 덕분에 서로 다른 카드의 제목, 본문, 버튼이 같은 행에 정렬됩니다.

## 기본 사용법

핵심은 두 가지입니다. 자식이 부모의 여러 행을 차지하도록 `grid-row: span N`을 지정하고, `grid-template-rows: subgrid`로 트랙을 상속받습니다.

```css
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 1.5rem;
}

.card {
  display: grid;
  grid-row: span 3;               /* 제목, 본문, 버튼 3개 행을 차지 */
  grid-template-rows: subgrid;    /* 부모의 행 트랙을 상속 */
  gap: 0.5rem;
}
```

```html
<div class="cards">
  <article class="card">
    <h3>짧은 제목</h3>
    <p>본문이 짧은 카드입니다.</p>
    <a href="#">더 보기</a>
  </article>
  <article class="card">
    <h3>훨씬 더 길어서 두 줄로 넘어가는 제목</h3>
    <p>본문이 긴 카드입니다. 내용이 많아도 옆 카드와 행 높이가 맞춰집니다.</p>
    <a href="#">더 보기</a>
  </article>
</div>
```

가장 긴 제목에 맞춰 모든 카드의 제목 행 높이가 같아지고, 버튼도 항상 같은 선상에 놓입니다.

## 열 방향 subgrid

행뿐 아니라 열에도 쓸 수 있습니다. 폼 레이블과 입력창을 여러 필드 그룹에 걸쳐 정렬할 때 유용합니다.

```css
.form {
  display: grid;
  grid-template-columns: [label] 10rem [input] 1fr;
  gap: 1rem;
}

.field {
  display: grid;
  grid-column: 1 / -1;
  grid-template-columns: subgrid;
}
```

이제 `.field`가 몇 개든 레이블 열 너비가 일정하게 유지됩니다.

## 알아둘 점

### gap은 따로 지정할 수 있다

subgrid는 부모의 `gap`을 기본으로 물려받지만, 자식에서 `gap`을 다시 지정하면 그 값이 우선합니다. 내부 간격만 좁히고 싶을 때 활용하세요.

### 이름 붙은 라인도 상속된다

부모가 정의한 라인 이름은 subgrid에서도 쓸 수 있고, subgrid 안에서 `[이름]`을 추가로 선언할 수도 있습니다.

### 자식 요소의 개수에 주의

`span` 값보다 자식이 많으면 암시적 행이 생겨 레이아웃이 어긋납니다. 카드 구조가 일정한지 확인하세요.

## 브라우저 지원과 폴백

subgrid는 현재 주요 최신 브라우저에서 모두 지원됩니다. 구형 환경이 걱정된다면 `@supports`로 안전하게 폴백할 수 있습니다.

```css
.card {
  display: flex;
  flex-direction: column;
}

@supports (grid-template-rows: subgrid) {
  .card {
    display: grid;
    grid-row: span 3;
    grid-template-rows: subgrid;
  }
}
```

## 정리

- subgrid는 자식 그리드가 부모의 행 또는 열 트랙을 공유하게 합니다.
- 카드 UI의 제목, 본문, 버튼 정렬 문제를 CSS만으로 해결합니다.
- `grid-row: span N`과 `grid-template-rows: subgrid`를 함께 쓰는 것이 기본 패턴입니다.
- `@supports`로 폴백을 두면 안전하게 도입할 수 있습니다.

JavaScript로 높이를 계산하던 코드가 있다면, subgrid로 바꿔 보세요. 코드가 줄고 레이아웃도 훨씬 견고해집니다.
