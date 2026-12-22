---
title: CSS :has() 선택자 가이드 — 부모 선택자로 JavaScript 없이 상태 기반 스타일링하기
date: 2026-12-22
tags: [CSS, 선택자, ":has()", 웹 개발, 프론트엔드]
description: 오랫동안 불가능했던 부모 선택을 가능하게 한 :has()의 문법과 실전 활용 패턴, 성능 주의점을 정리합니다.
---

## :has()가 왜 중요할까?

CSS는 오랫동안 "자식은 선택해도 부모는 선택할 수 없다"는 한계를 가지고 있었습니다. 예를 들어 "이미지가 들어 있는 카드만 레이아웃을 바꾸고 싶다"거나 "체크된 입력이 있는 라벨을 강조하고 싶다"는 요구는 JavaScript로 클래스를 붙여야만 해결할 수 있었습니다.

`:has()` 의사 클래스(pseudo-class)는 이 한계를 없앴습니다. 이제 모든 주요 브라우저에서 사용할 수 있어 실무에 바로 적용할 수 있습니다.

## 기본 문법

`:has()`는 괄호 안의 상대 선택자(relative selector)와 일치하는 요소를 **가지고 있는** 요소를 선택합니다.

```css
/* 이미지를 포함한 카드 */
.card:has(img) {
  display: grid;
  grid-template-columns: 120px 1fr;
}

/* 바로 뒤에 p가 오는 h2 */
h2:has(+ p) {
  margin-bottom: 0.25rem;
}

/* 여러 조건 중 하나라도 만족 (OR) */
.form-row:has(input:invalid, select:invalid) {
  border-left: 3px solid crimson;
}
```

### 결합자 사용하기

괄호 안에서 `>`, `+`, `~` 같은 결합자를 맨 앞에 쓸 수 있습니다.

- `:has(> img)` : 자식으로 img를 가진 요소
- `:has(+ .next)` : 바로 다음 형제가 `.next`인 요소
- `:has(~ .sibling)` : 뒤따르는 형제 중 `.sibling`이 있는 요소

## 실전 패턴

### 1. 폼 상태에 따른 스타일링

체크박스가 선택된 항목을 강조하는 코드를 클래스 토글 없이 작성할 수 있습니다.

```css
.option:has(input[type="checkbox"]:checked) {
  background: #eef6ff;
  border-color: #3b82f6;
}

form:has(:invalid) button[type="submit"] {
  opacity: 0.5;
  pointer-events: none;
}
```

### 2. 모달이 열렸을 때 배경 스크롤 막기

```css
body:has(dialog[open]) {
  overflow: hidden;
}
```

### 3. 자식 개수에 따라 레이아웃 바꾸기

`:has()`와 `:nth-child()`를 조합하면 항목 개수에 반응하는 레이아웃을 만들 수 있습니다.

```css
/* 항목이 3개 이상인 목록 */
ul:has(li:nth-child(3)) {
  columns: 2;
}
```

### 4. :not()과 함께 쓰기

```css
/* 이미지가 없는 카드 */
.card:not(:has(img)) {
  padding: 2rem;
}
```

## 주의할 점

- **중첩 금지**: `:has()` 안에 `:has()`를 넣을 수 없습니다.
- **성능**: `:has()`는 DOM 변화마다 재평가될 수 있으므로 `body:has(...)`처럼 넓은 범위에 복잡한 선택자를 쓰는 것은 피하세요. 범위를 좁힌 `.card:has(> img)` 형태가 효율적입니다.
- **의사 요소 불가**: `:has(::before)` 같은 사용은 지원되지 않습니다.
- **폴백 준비**: 구형 브라우저를 고려한다면 `@supports selector(:has(a))`로 감지하세요.

```css
@supports selector(:has(*)) {
  .card:has(img) { /* 최신 스타일 */ }
}
```

## 마치며

`:has()`는 단순한 문법 추가가 아니라 "상태를 CSS가 직접 읽는다"는 새로운 사고방식을 열어 줍니다. 클래스 토글용 JavaScript를 줄이고 마크업과 스타일의 결합도를 낮출 수 있으니, 다음 프로젝트에서 폼 검증 표시나 카드 레이아웃부터 가볍게 적용해 보세요.
