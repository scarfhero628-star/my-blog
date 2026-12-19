---
title: CSS 다크 모드 구현 가이드 — prefers-color-scheme과 CSS 변수로 깜빡임 없는 테마 전환 만들기
date: 2026-12-19
tags: [CSS, 다크 모드, 웹 개발, 접근성, 프론트엔드]
description: prefers-color-scheme, CSS 변수, color-scheme 속성을 조합해 시스템 설정을 따르면서 수동 전환도 지원하는 다크 모드를 구현하는 방법을 정리합니다.
---

다크 모드는 이제 "있으면 좋은 기능"이 아니라 사용자가 기본으로 기대하는 기능입니다. 하지만 단순히 배경을 검게 바꾸는 것만으로는 부족합니다. 페이지가 로드될 때 흰 화면이 번쩍이거나, 폼 요소와 스크롤바만 라이트 상태로 남는 문제가 자주 생깁니다. 이 글에서는 CSS만으로 안정적인 다크 모드를 만드는 방법을 단계별로 살펴봅니다.

## 1. 시스템 설정 따르기: prefers-color-scheme

가장 기본이 되는 미디어 쿼리는 `prefers-color-scheme`입니다. 운영체제의 테마 설정을 CSS에서 직접 읽을 수 있습니다.

```css
body {
  background: #ffffff;
  color: #1a1a1a;
}

@media (prefers-color-scheme: dark) {
  body {
    background: #121212;
    color: #e6e6e6;
  }
}
```

이 방식은 JavaScript가 필요 없고, 사용자가 OS 테마를 바꾸면 즉시 반영됩니다.

## 2. CSS 변수로 색상 토큰 관리하기

색상을 선택자마다 직접 쓰면 다크 모드 코드가 금방 중복됩니다. 색상을 변수로 정의하고, 테마에 따라 변수 값만 바꾸는 방식이 유지보수에 훨씬 유리합니다.

```css
:root {
  --bg: #ffffff;
  --surface: #f5f5f7;
  --text: #1a1a1a;
  --muted: #6b7280;
  --accent: #2563eb;
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg: #121212;
    --surface: #1e1e22;
    --text: #e6e6e6;
    --muted: #9ca3af;
    --accent: #60a5fa;
  }
}

body { background: var(--bg); color: var(--text); }
.card { background: var(--surface); }
```

### 다크 모드 색상 선택 팁

- **순수 검정(#000)과 순수 흰색(#fff)은 피합니다.** 대비가 너무 강해 눈이 피로해집니다. `#121212` 같은 어두운 회색이 좋습니다.
- **채도를 낮춥니다.** 라이트 모드의 선명한 색은 어두운 배경에서 지나치게 튀므로 한 단계 밝고 부드러운 색을 씁니다.
- **그림자 대신 표면 밝기로 깊이를 표현합니다.** 어두운 배경에서는 그림자가 잘 보이지 않습니다.
- **대비율은 WCAG 기준(본문 4.5:1 이상)을 확인합니다.**

## 3. color-scheme 속성으로 기본 UI 맞추기

직접 만든 요소는 변수로 해결되지만, 스크롤바·체크박스·`<input>` 같은 브라우저 기본 UI는 그대로 남습니다. 이때 `color-scheme` 속성을 사용합니다.

```css
:root {
  color-scheme: light dark;
}
```

HTML 쪽에도 메타 태그를 추가하면 CSS가 로드되기 전의 초기 배경까지 올바르게 처리됩니다.

```html
<meta name="color-scheme" content="light dark">
```

## 4. 수동 전환 버튼 추가하기

시스템 설정을 따르되, 사용자가 직접 테마를 고를 수 있게 하려면 `data-theme` 속성을 활용합니다.

```css
:root { --bg: #fff; --text: #1a1a1a; }

:root[data-theme="dark"] {
  --bg: #121212;
  --text: #e6e6e6;
  color-scheme: dark;
}

@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    --bg: #121212;
    --text: #e6e6e6;
  }
}
```

`:not([data-theme="light"])` 조건 덕분에 사용자가 라이트를 명시적으로 고른 경우에는 시스템 설정을 무시합니다. 전환 로직은 짧게 작성할 수 있습니다.

```javascript
const root = document.documentElement;

function setTheme(theme) {
  root.dataset.theme = theme;
  try { localStorage.setItem('theme', theme); } catch {}
}

document.querySelector('#toggle').addEventListener('click', () => {
  const isDark = getComputedStyle(root).colorScheme === 'dark';
  setTheme(isDark ? 'light' : 'dark');
});
```

## 5. 깜빡임(FOUC) 방지하기

저장된 테마를 JavaScript로 뒤늦게 적용하면, 다크 모드 사용자가 잠깐 흰 화면을 보게 됩니다. 해결책은 `<head>` 안에서 렌더링 전에 실행되는 짧은 인라인 스크립트입니다.

```html
<script>
  try {
    const saved = localStorage.getItem('theme');
    if (saved) document.documentElement.dataset.theme = saved;
  } catch {}
</script>
```

이 스크립트는 반드시 스타일시트보다 앞, `<body>`보다 먼저 위치해야 합니다.

## 6. 이미지와 부드러운 전환 처리

- 밝은 배경을 전제로 만든 로고는 `<picture>`와 `media="(prefers-color-scheme: dark)"`로 다크용 이미지를 따로 제공합니다.
- 사진은 다크 모드에서 `filter: brightness(0.9)` 정도로 살짝 낮추면 눈부심이 줄어듭니다.
- 테마 전환 시 `transition: background-color .2s, color .2s`를 주면 부드럽지만, 페이지 첫 로드에는 적용되지 않도록 주의합니다.

## 마무리 체크리스트

1. 색상은 CSS 변수로 한곳에서 관리했는가?
2. `color-scheme`을 선언해 기본 UI도 대응했는가?
3. 저장된 테마를 렌더링 전에 적용해 깜빡임을 막았는가?
4. 두 테마 모두에서 대비율을 확인했는가?

이 네 가지만 지켜도 대부분의 다크 모드 문제를 피할 수 있습니다. 작은 프로젝트부터 변수 기반으로 시작해 보세요.
