---
title: View Transitions API 가이드 — 페이지 전환 애니메이션을 몇 줄로 구현하기
date: 2026-12-25
tags: [CSS, JavaScript, View Transitions, 프론트엔드]
description: View Transitions API로 DOM 변경과 페이지 이동에 부드러운 전환 효과를 적용하는 방법을 정리합니다.
---

## View Transitions API란?

화면 상태가 바뀔 때 요소가 갑자기 나타나거나 사라지면 사용자는 맥락을 잃기 쉽습니다. 과거에는 FLIP 기법이나 애니메이션 라이브러리로 이를 해결했지만, **View Transitions API**를 쓰면 브라우저가 이전 화면과 새 화면의 스냅샷을 찍어 자동으로 전환 애니메이션을 만들어 줍니다.

핵심 아이디어는 간단합니다.

1. 변경 전 화면을 스냅샷으로 캡처한다.
2. DOM을 업데이트한다.
3. 변경 후 화면과 이전 스냅샷 사이를 크로스페이드로 전환한다.

## 같은 문서 안에서의 전환 (SPA)

`document.startViewTransition()`에 DOM을 갱신하는 콜백을 넘기면 됩니다.

```js
function updateView(render) {
  if (!document.startViewTransition) {
    render(); // 미지원 브라우저에서는 즉시 갱신
    return;
  }
  document.startViewTransition(() => render());
}

updateView(() => {
  list.append(newItem);
});
```

미지원 브라우저를 위한 **점진적 향상(progressive enhancement)** 처리를 반드시 넣어 두세요.

## CSS로 전환 커스터마이징

전환 중에는 다음과 같은 의사 요소 트리가 만들어집니다.

```
::view-transition
└─ ::view-transition-group(root)
   └─ ::view-transition-image-pair(root)
      ├─ ::view-transition-old(root)
      └─ ::view-transition-new(root)
```

이 의사 요소에 일반 CSS 애니메이션을 적용할 수 있습니다.

```css
::view-transition-old(root) {
  animation: 300ms ease-out both slide-out;
}
::view-transition-new(root) {
  animation: 300ms ease-out both slide-in;
}

@keyframes slide-out { to { transform: translateX(-40px); opacity: 0; } }
@keyframes slide-in { from { transform: translateX(40px); opacity: 0; } }
```

## 특정 요소만 따로 움직이기

`view-transition-name`을 지정하면 해당 요소는 독립된 그룹으로 취급되어 위치와 크기가 자연스럽게 보간됩니다. 목록의 썸네일이 상세 화면의 큰 이미지로 이어지는 "히어로 전환"에 적합합니다.

```css
.card-thumb { view-transition-name: hero-image; }
.detail-image { view-transition-name: hero-image; }
```

### 주의할 점

- `view-transition-name`은 한 시점에 **문서 내에서 유일**해야 합니다. 목록 항목마다 필요하다면 `style="view-transition-name: item-1"`처럼 동적으로 부여하세요.
- 전환 중에는 스냅샷이 사용되므로 사용자 입력이 잠시 막힙니다. 애니메이션은 짧게(200~400ms) 유지하세요.

## 멀티 페이지(MPA) 전환

최신 브라우저에서는 CSS 한 줄로 일반 페이지 이동에도 전환을 적용할 수 있습니다. 두 페이지가 같은 출처(same-origin)여야 합니다.

```css
@view-transition {
  navigation: auto;
}
```

## 접근성 고려

움직임에 민감한 사용자를 위해 `prefers-reduced-motion`을 존중하세요.

```css
@media (prefers-reduced-motion: reduce) {
  ::view-transition-group(*),
  ::view-transition-old(*),
  ::view-transition-new(*) {
    animation: none;
  }
}
```

## 정리

- `document.startViewTransition()`으로 SPA 상태 전환을 간단히 애니메이션할 수 있다.
- `view-transition-name`으로 요소 단위의 연속적인 전환을 만든다.
- `@view-transition { navigation: auto; }`로 MPA에도 적용할 수 있다.
- 기능 감지와 `prefers-reduced-motion` 대응은 필수다.

복잡한 애니메이션 라이브러리 없이도 세련된 UX를 만들 수 있으니, 작은 인터랙션부터 도입해 보세요.
