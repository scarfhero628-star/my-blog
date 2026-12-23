---
title: Intersection Observer 가이드 — 스크롤 이벤트 없이 요소의 가시성 감지하기
date: 2026-12-23
tags: [JavaScript, Intersection Observer, 웹 성능, 프론트엔드]
description: scroll 이벤트 대신 Intersection Observer로 지연 로딩, 무한 스크롤, 스크롤 애니메이션을 효율적으로 구현하는 방법을 정리합니다.
---

## 왜 Intersection Observer인가?

스크롤 위치에 따라 무언가를 하고 싶을 때 가장 먼저 떠오르는 방법은 `scroll` 이벤트에 핸들러를 거는 것입니다. 하지만 이 방식은 매 스크롤마다 호출되고, 안에서 `getBoundingClientRect()`를 부르면 강제 리플로우까지 일으켜 메인 스레드를 쉽게 막습니다.

**Intersection Observer**는 브라우저가 "요소가 뷰포트(또는 특정 조상 요소)와 얼마나 겹치는지"를 비동기로 알려 주는 API입니다. 메인 스레드를 점유하지 않고, 쓰로틀링이나 디바운스를 직접 구현할 필요도 없습니다.

## 기본 사용법

```js
const observer = new IntersectionObserver((entries) => {
  entries.forEach((entry) => {
    if (entry.isIntersecting) {
      console.log('화면에 보임:', entry.target);
    }
  });
}, {
  root: null,        // null이면 뷰포트 기준
  rootMargin: '0px', // 감지 영역을 확장/축소
  threshold: 0.5,    // 요소의 50%가 보일 때 콜백 실행
});

observer.observe(document.querySelector('.target'));
```

### 옵션 이해하기

- **root**: 교차 기준이 되는 요소. 기본값은 브라우저 뷰포트입니다.
- **rootMargin**: CSS margin과 같은 문법으로 감지 영역을 넓히거나 좁힙니다. `'200px'`이면 화면에 들어오기 200px 전에 미리 감지합니다.
- **threshold**: 콜백을 호출할 가시 비율입니다. `[0, 0.25, 0.5, 0.75, 1]`처럼 배열도 가능합니다.

## 실전 패턴 1: 이미지 지연 로딩

네이티브 `loading="lazy"`로 충분한 경우가 많지만, 배경 이미지나 세밀한 제어가 필요하면 직접 구현합니다.

```js
const imgObserver = new IntersectionObserver((entries, obs) => {
  entries.forEach(({ target, isIntersecting }) => {
    if (!isIntersecting) return;
    target.src = target.dataset.src;
    obs.unobserve(target); // 한 번만 로드하면 감시 해제
  });
}, { rootMargin: '200px' });

document.querySelectorAll('img[data-src]').forEach((img) => imgObserver.observe(img));
```

## 실전 패턴 2: 무한 스크롤

목록 맨 아래에 보이지 않는 "센티널" 요소를 두고, 그 요소가 보이면 다음 페이지를 불러옵니다.

```js
const sentinel = document.querySelector('#sentinel');
let loading = false;

new IntersectionObserver(async ([entry]) => {
  if (!entry.isIntersecting || loading) return;
  loading = true;
  await loadNextPage();
  loading = false;
}, { rootMargin: '400px' }).observe(sentinel);
```

## 실전 패턴 3: 스크롤 진입 애니메이션

관찰자는 클래스만 토글하고, 애니메이션 자체는 CSS가 담당하게 하면 역할이 깔끔하게 나뉩니다.

```css
.reveal { opacity: 0; transform: translateY(24px); transition: .6s; }
.reveal.visible { opacity: 1; transform: none; }
```

```js
const io = new IntersectionObserver((entries) => {
  entries.forEach((e) => e.isIntersecting && e.target.classList.add('visible'));
}, { threshold: 0.2 });
document.querySelectorAll('.reveal').forEach((el) => io.observe(el));
```

## 주의할 점

1. **메모리 관리**: 더 이상 필요 없는 요소는 `unobserve()`, 컴포넌트가 사라질 때는 `disconnect()`를 호출하세요. React에서는 `useEffect`의 cleanup에서 처리합니다.
2. **초기 콜백**: `observe()` 직후에도 콜백이 한 번 호출되므로 `isIntersecting` 확인을 빼먹지 마세요.
3. **큰 요소의 threshold**: 뷰포트보다 큰 요소는 `threshold: 1`을 만족할 수 없습니다. 이럴 땐 낮은 비율을 쓰세요.
4. **접근성**: 애니메이션은 `prefers-reduced-motion` 설정을 존중하세요.

## 마무리

Intersection Observer는 "보이는지 알고 싶다"는 흔한 요구를 가장 저렴한 비용으로 해결해 줍니다. 지금 코드에 `scroll` 이벤트 리스너가 남아 있다면, 하나만 골라 이 API로 바꿔 보세요. 코드는 짧아지고 스크롤은 더 부드러워질 것입니다.
