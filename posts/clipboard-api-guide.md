---
title: Clipboard API 가이드 — 복사·붙여넣기를 안전하고 현대적으로 구현하기
date: 2026-12-29
tags: [JavaScript, Clipboard API, 웹 API, 프론트엔드]
description: navigator.clipboard로 텍스트와 이미지를 복사·붙여넣기하고 권한과 폴백까지 다루는 방법을 정리합니다.
---

## 들어가며

"코드 복사" 버튼, 링크 공유, 이미지 붙여넣기 업로드까지, 복사와 붙여넣기는 거의 모든 웹 앱에 등장하는 기능입니다. 예전에는 숨겨진 `textarea`를 만들고 `document.execCommand('copy')`를 호출하는 방식이 일반적이었지만, 이 방식은 이미 폐기(deprecated) 되었습니다. 이제는 비동기 **Clipboard API**를 사용하는 것이 표준입니다.

## 기본: 텍스트 복사하기

`navigator.clipboard.writeText()`는 Promise를 반환합니다.

```js
async function copyText(text) {
  try {
    await navigator.clipboard.writeText(text);
    return true;
  } catch (err) {
    console.error('복사 실패:', err);
    return false;
  }
}

button.addEventListener('click', async () => {
  const ok = await copyText(codeBlock.textContent);
  button.textContent = ok ? '복사됨!' : '실패';
});
```

### 사용 조건

- **보안 컨텍스트(HTTPS 또는 localhost)** 에서만 동작합니다.
- 대부분의 브라우저에서 **사용자 제스처(클릭 등)** 안에서 호출해야 합니다.
- 문서가 포커스를 가지고 있어야 합니다.

## 텍스트 읽기(붙여넣기)

`readText()`는 클립보드 내용을 읽기 때문에 민감한 정보가 노출될 수 있어 권한 요청이 필요합니다.

```js
async function pasteText() {
  try {
    return await navigator.clipboard.readText();
  } catch (err) {
    // 권한 거부 또는 포커스 없음
    return '';
  }
}
```

권한 상태는 Permissions API로 미리 확인할 수 있지만, 브라우저마다 지원 범위가 다릅니다. 읽기는 항상 실패할 수 있다고 가정하고 설계하세요.

## 이미지와 리치 콘텐츠 다루기

텍스트 외의 데이터는 `ClipboardItem`으로 다룹니다.

```js
async function copyImage(url) {
  const blob = await (await fetch(url)).blob();
  await navigator.clipboard.write([
    new ClipboardItem({ [blob.type]: blob }),
  ]);
}
```

여러 형식을 동시에 넣을 수도 있습니다. 예를 들어 HTML과 일반 텍스트를 함께 제공하면 붙여넣는 쪽이 적절한 형식을 고릅니다.

```js
const html = '<b>굵은 글씨</b>';
const text = '굵은 글씨';
await navigator.clipboard.write([
  new ClipboardItem({
    'text/html': new Blob([html], { type: 'text/html' }),
    'text/plain': new Blob([text], { type: 'text/plain' }),
  }),
]);
```

## paste 이벤트로 이미지 업로드 받기

권한 팝업 없이 붙여넣기를 처리하려면 `paste` 이벤트를 쓰는 것이 가장 간단합니다. 사용자가 직접 붙여넣는 행위이므로 별도 권한이 필요 없습니다.

```js
editor.addEventListener('paste', (e) => {
  const files = [...e.clipboardData.files];
  const image = files.find((f) => f.type.startsWith('image/'));
  if (image) {
    e.preventDefault();
    uploadImage(image);
  }
});
```

## 폴백과 실전 팁

1. **기능 감지**: `if (navigator.clipboard?.writeText)`로 지원 여부를 확인합니다.
2. **폴백**: 구형 환경에서는 선택 후 `execCommand('copy')`를 마지막 수단으로 둘 수 있습니다.
3. **피드백**: 복사 성공 여부를 토스트나 버튼 텍스트로 반드시 알려 주세요.
4. **접근성**: 복사 결과를 `aria-live` 영역으로 스크린 리더에도 전달하면 좋습니다.
5. **민감 정보 주의**: 비밀번호나 토큰을 클립보드에 오래 남기지 않도록 안내하세요.

## 마무리

Clipboard API는 간단해 보이지만 권한, 보안 컨텍스트, 포커스 같은 조건이 얽혀 있습니다. 쓰기는 클릭 핸들러에서, 붙여넣기는 `paste` 이벤트로 처리하고, 실패 가능성을 항상 UI에서 다루는 것이 안정적인 구현의 핵심입니다.
