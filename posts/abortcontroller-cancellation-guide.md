---
title: AbortController 가이드 — fetch 요청과 비동기 작업을 안전하게 취소하기
date: 2026-12-26
tags: [JavaScript, AbortController, 비동기, 프론트엔드]
description: AbortController와 AbortSignal로 fetch, 이벤트 리스너, 타임아웃을 깔끔하게 취소하고 경쟁 상태를 막는 방법을 정리합니다.
---

## 왜 취소가 필요할까?

검색창에 글자를 입력할 때마다 API를 호출한다고 생각해 봅시다. 사용자가 빠르게 타이핑하면 요청이 여러 개 동시에 날아가고, 늦게 보낸 요청의 응답이 먼저 도착하면 **오래된 결과가 최신 결과를 덮어쓰는 경쟁 상태(race condition)**가 생깁니다. 컴포넌트가 사라진 뒤에 도착한 응답이 상태를 갱신하려 해서 경고가 나기도 합니다.

Promise 자체에는 취소 기능이 없습니다. 이를 표준 방식으로 해결하는 도구가 **AbortController**입니다.

## 기본 사용법

컨트롤러를 만들고, 그 `signal`을 취소 가능한 API에 넘긴 뒤, 필요할 때 `abort()`를 호출합니다.

```js
const controller = new AbortController();

fetch('/api/search?q=css', { signal: controller.signal })
  .then((res) => res.json())
  .then(console.log)
  .catch((err) => {
    if (err.name === 'AbortError') {
      console.log('요청이 취소되었습니다.');
    } else {
      throw err;
    }
  });

// 나중에 취소
controller.abort();
```

취소된 `fetch`는 `AbortError`로 reject됩니다. 이는 실제 오류가 아니므로 **반드시 구분해서 처리**해야 합니다.

## 검색 자동완성에서 이전 요청 취소하기

새 요청을 보내기 전에 이전 요청을 취소하면 경쟁 상태가 사라집니다.

```js
let controller;

async function search(query) {
  controller?.abort();
  controller = new AbortController();

  try {
    const res = await fetch(`/api/search?q=${encodeURIComponent(query)}`, {
      signal: controller.signal,
    });
    render(await res.json());
  } catch (err) {
    if (err.name !== 'AbortError') showError(err);
  }
}
```

## 타임아웃 처리

직접 타이머를 만들 필요 없이 정적 메서드를 쓰면 됩니다.

- `AbortSignal.timeout(ms)`: 지정한 시간이 지나면 자동으로 취소되는 시그널 (`TimeoutError`)
- `AbortSignal.any([a, b])`: 여러 시그널 중 하나라도 취소되면 취소되는 시그널

```js
const userController = new AbortController();

const signal = AbortSignal.any([
  userController.signal,
  AbortSignal.timeout(5000),
]);

const res = await fetch('/api/report', { signal });
```

사용자의 취소 버튼과 5초 타임아웃을 동시에 지원하는 코드입니다.

## 이벤트 리스너 한 번에 해제하기

`addEventListener`에도 `signal` 옵션을 줄 수 있습니다. 같은 시그널을 공유하면 `removeEventListener` 없이 한 번에 모두 해제됩니다.

```js
const controller = new AbortController();
const { signal } = controller;

window.addEventListener('resize', onResize, { signal });
window.addEventListener('scroll', onScroll, { signal });
document.addEventListener('keydown', onKey, { signal });

// 정리할 때 한 줄이면 끝
controller.abort();
```

React의 `useEffect` 정리 함수에서 특히 유용합니다.

## 내 함수에서 취소 지원하기

직접 만든 비동기 함수도 `signal`을 받도록 설계할 수 있습니다.

```js
function sleep(ms, { signal } = {}) {
  return new Promise((resolve, reject) => {
    signal?.throwIfAborted();
    const id = setTimeout(resolve, ms);
    signal?.addEventListener('abort', () => {
      clearTimeout(id);
      reject(signal.reason);
    }, { once: true });
  });
}
```

### 알아두면 좋은 점

- 한 번 `abort()`된 컨트롤러는 재사용할 수 없으므로 요청마다 새로 만드세요.
- `abort(reason)`으로 취소 사유를 전달하면 `signal.reason`으로 확인할 수 있습니다.
- 서버에는 이미 요청이 도달했을 수 있습니다. 취소는 **클라이언트의 대기를 끝낼 뿐**, 서버 작업을 되돌리지 않습니다.

## 마무리

AbortController는 fetch뿐 아니라 이벤트 리스너, 스트림, Node.js의 여러 API에서도 쓰이는 범용 취소 규약입니다. 이전 요청 취소, 타임아웃, 정리 작업 세 가지만 습관으로 만들어도 비동기 코드의 버그가 눈에 띄게 줄어듭니다.
