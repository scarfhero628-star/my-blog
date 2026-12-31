---
title: CSS Anchor Positioning 가이드 — 툴팁과 팝오버를 CSS만으로 기준 요소에 붙이기
date: 2026-12-31
tags: [CSS, Anchor Positioning, 레이아웃, 프론트엔드]
description: anchor-name과 position-anchor로 툴팁·드롭다운을 JavaScript 계산 없이 기준 요소 옆에 배치하는 방법을 정리합니다.
---

## 왜 Anchor Positioning인가

툴팁, 드롭다운, 팝오버를 만들 때마다 우리는 `getBoundingClientRect()`로 기준 요소의 좌표를 구하고, 스크롤과 리사이즈 이벤트에 맞춰 위치를 다시 계산해 왔습니다. Floating UI 같은 라이브러리가 이를 대신해 주지만, 결국 JavaScript가 레이아웃을 따라잡는 구조라 깜빡임이나 지연이 생기기 쉽습니다.

**CSS Anchor Positioning**은 "이 요소를 저 요소에 붙여라"를 CSS로 선언하게 해 줍니다. 브라우저가 레이아웃 단계에서 직접 위치를 계산하므로 스크롤·리사이즈에도 어긋나지 않습니다.

## 기본 사용법

두 단계면 충분합니다. 기준 요소에 이름을 붙이고, 배치할 요소가 그 이름을 참조합니다.

```css
.button {
  anchor-name: --menu-anchor;
}

.menu {
  position: absolute;
  position-anchor: --menu-anchor;
  top: anchor(bottom);
  left: anchor(left);
}
```

- `anchor-name`: 기준(anchor) 요소의 이름. 반드시 `--`로 시작합니다.
- `position-anchor`: 어떤 anchor를 기준으로 삼을지 지정합니다.
- `anchor(side)`: 기준 요소의 특정 면(top, bottom, left, right 등) 좌표를 가져옵니다.

### 더 간단한 position-area

좌표를 일일이 쓰는 대신 3×3 격자 위치를 이름으로 지정할 수 있습니다.

```css
.tooltip {
  position: absolute;
  position-anchor: --menu-anchor;
  position-area: top;           /* 기준 요소의 위쪽 중앙 */
  margin-bottom: 8px;
}
```

`top`, `bottom`, `left`, `right`, `top left`, `bottom span-right` 같은 값을 쓸 수 있어 코드가 짧고 읽기 쉽습니다.

## 공간이 부족할 때: position-try

툴팁이 화면 밖으로 잘리는 문제는 늘 골칫거리였습니다. `position-try-fallbacks`를 쓰면 공간이 부족할 때 대체 위치를 자동으로 시도합니다.

```css
.tooltip {
  position-area: top;
  position-try-fallbacks: flip-block, bottom;
}
```

- `flip-block`: 위아래를 뒤집습니다.
- `flip-inline`: 좌우를 뒤집습니다.
- 직접 정의한 `@position-try` 규칙도 후보로 넣을 수 있습니다.

## Popover API와 함께 쓰기

HTML의 `popover` 속성과 결합하면 JavaScript 거의 없이 완성도 있는 메뉴를 만들 수 있습니다.

```html
<button popovertarget="menu" style="anchor-name: --trigger">메뉴</button>
<div id="menu" popover style="position-anchor: --trigger">
  <a href="/profile">프로필</a>
  <a href="/settings">설정</a>
</div>
```

```css
#menu {
  position-area: bottom span-right;
  margin: 4px 0 0;
}
```

popover는 top layer에 렌더링되어 `z-index`나 `overflow` 걱정이 없고, anchor positioning이 위치를 책임집니다.

## 실무 팁

1. **지원 여부 확인**: `@supports (anchor-name: --a)`로 감지하고, 미지원 브라우저에는 기존 방식이나 단순한 고정 위치를 폴백으로 제공하세요.
2. **이름 충돌 주의**: 목록의 각 항목에 같은 `anchor-name`을 쓰면 마지막 요소가 기준이 됩니다. 항목마다 인라인 스타일로 고유한 이름을 부여하세요.
3. **접근성 유지**: 위치만 CSS로 해결될 뿐, `aria-describedby`나 `aria-expanded` 같은 의미 전달은 여전히 직접 챙겨야 합니다.
4. **점진적 도입**: 새 프로젝트의 툴팁부터 적용해 보고, 복잡한 경우에만 라이브러리를 유지하는 식으로 천천히 옮겨 가는 것을 추천합니다.

## 마무리

Anchor Positioning은 "요소 사이의 관계"를 CSS가 직접 이해하게 만드는 기능입니다. 좌표 계산 코드가 사라지면 버그가 줄고 성능도 좋아집니다. 다음 툴팁을 만들 때는 `anchor-name` 한 줄로 시작해 보세요.
