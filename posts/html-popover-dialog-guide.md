---
title: HTML Popover와 dialog 가이드 — JavaScript 없이 모달과 팝오버 만들기
date: 2026-12-27
tags: [HTML, Popover, 접근성, 프론트엔드]
description: popover 속성과 dialog 요소로 모달, 툴팁, 메뉴를 JavaScript 최소화로 구현하고 접근성까지 챙기는 방법을 정리합니다.
---

## 왜 네이티브 팝업인가?

모달이나 드롭다운을 직접 만들면 z-index 전쟁, 포커스 가두기(focus trap), ESC 키 처리, 바깥 클릭 감지, 스크린 리더 대응까지 챙길 것이 한두 가지가 아닙니다. 최신 브라우저는 이 문제를 **`popover` 속성**과 **`<dialog>` 요소**로 기본 제공합니다. 이 글에서는 두 기능의 차이와 실전 사용법을 정리합니다.

## popover 속성 기본

버튼의 `popovertarget`에 대상 요소의 id를 연결하면 JavaScript 없이 열고 닫을 수 있습니다.

```html
<button popovertarget="menu">메뉴 열기</button>

<div id="menu" popover>
  <a href="/profile">프로필</a>
  <a href="/settings">설정</a>
</div>
```

이 요소는 **top layer**에 렌더링되므로 부모의 `overflow: hidden`이나 z-index에 영향을 받지 않습니다.

### 동작 모드

- `popover` (기본값, `auto`): 바깥 클릭이나 ESC로 닫히고, 다른 auto 팝오버가 열리면 자동으로 닫힙니다.
- `popover="manual"`: 명시적으로 닫을 때까지 유지됩니다. 토스트 알림에 적합합니다.

### 제어 옵션

`popovertargetaction`으로 `show`, `hide`, `toggle`을 지정할 수 있습니다.

```html
<button popovertarget="menu" popovertargetaction="hide">닫기</button>
```

JavaScript에서는 `showPopover()`, `hidePopover()`, `togglePopover()`를 사용합니다.

## dialog 요소로 모달 만들기

진짜 모달이 필요하다면 `<dialog>`가 정답입니다.

```html
<dialog id="confirm">
  <form method="dialog">
    <p>정말 삭제하시겠습니까?</p>
    <button value="cancel">취소</button>
    <button value="ok">삭제</button>
  </form>
</dialog>
```

```js
const dialog = document.querySelector('#confirm');
dialog.showModal();

dialog.addEventListener('close', () => {
  console.log(dialog.returnValue); // "cancel" 또는 "ok"
});
```

`showModal()`로 열면 다음이 자동으로 처리됩니다.

1. 배경 콘텐츠가 비활성화(inert)됩니다.
2. 포커스가 다이얼로그 안에 머뭅니다.
3. ESC 키로 닫을 수 있습니다.
4. 닫히면 이전에 포커스된 요소로 돌아갑니다.

`form method="dialog"`를 쓰면 제출 시 다이얼로그가 닫히고 버튼의 `value`가 `returnValue`로 전달되어 확인/취소 처리가 간단해집니다.

## 배경 스타일링

`::backdrop` 가상 요소로 뒷배경을 꾸밉니다. popover에도 동일하게 적용됩니다.

```css
dialog::backdrop {
  background: rgb(0 0 0 / 0.5);
  backdrop-filter: blur(4px);
}
```

## 언제 무엇을 쓸까?

| 상황 | 추천 |
| --- | --- |
| 확인창, 폼 입력 등 흐름을 막아야 할 때 | `<dialog>` + `showModal()` |
| 드롭다운 메뉴, 툴팁, 설명 카드 | `popover` |
| 토스트 알림 | `popover="manual"` |

## 접근성 체크리스트

- 다이얼로그에는 `aria-labelledby`로 제목을 연결하세요.
- 열고 닫는 버튼에는 목적이 드러나는 텍스트를 쓰세요.
- 닫기 수단을 항상 제공하세요. ESC만 믿지 마세요.
- popover는 모달이 아니므로 뒷배경이 비활성화되지 않는다는 점을 기억하세요.

## 마치며

`popover`와 `<dialog>`를 쓰면 수십 줄의 포커스·키보드 처리 코드를 브라우저에 맡길 수 있습니다. 라이브러리를 도입하기 전에 네이티브 기능으로 충분한지 먼저 확인해 보세요.
