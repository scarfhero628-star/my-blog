---
title: 웹 국제화(i18n) 완전 가이드 — 다국어 지원으로 글로벌 사용자를 만족시키는 법
date: 2026-12-07
tags: [국제화, i18n, l10n, 웹 개발, 다국어]
description: 웹 앱에서 다국어와 지역화를 구현하는 i18n의 핵심 개념과 React/Next.js 환경에서의 실전 적용법을 소개합니다.
---

## 국제화(i18n)란 무엇인가?

국제화(Internationalization, i18n)는 소프트웨어를 다양한 언어와 지역에서 사용할 수 있도록 설계하는 과정입니다. 'i18n'이라는 약자는 'i'와 'n' 사이에 18개의 글자가 있다는 데서 유래했습니다. 국제화와 함께 자주 언급되는 개념으로 **지역화(Localization, l10n)**가 있는데, 이는 실제 번역과 문화적 적용을 의미합니다.

- **국제화(i18n)**: 다국어 지원을 위한 코드 구조 설계
- **지역화(l10n)**: 특정 언어/문화에 맞게 콘텐츠를 번역하고 변환하는 작업

처음부터 i18n을 고려하지 않고 개발하면, 나중에 다국어를 추가할 때 코드 전체를 뒤엎어야 하는 상황이 발생할 수 있습니다. 사용자 기반을 한국에만 한정짓지 않는다면, 초기 설계 단계부터 국제화를 염두에 두는 것이 중요합니다.

## i18n 핵심 개념

### 1. 번역 키(Translation Key)

번역 키는 UI 텍스트를 하드코딩 대신 키-값 구조로 관리하는 방식입니다. 예를 들어 `"안녕하세요"`를 직접 쓰는 대신 `t('greeting')`처럼 함수 호출로 대체합니다.

```json
// ko.json
{
  "greeting": "안녕하세요",
  "button.submit": "제출하기",
  "error.required": "이 필드는 필수입니다"
}

// en.json
{
  "greeting": "Hello",
  "button.submit": "Submit",
  "error.required": "This field is required"
}
```

### 2. 복수형 처리(Pluralization)

언어마다 복수형 규칙이 다릅니다. 영어는 단수/복수 2가지이지만, 아랍어는 6가지 복수형이 있습니다. 라이브러리는 대부분 이를 자동 처리해 줍니다.

```json
// en.json
{
  "items": "{{count}} item",
  "items_plural": "{{count}} items"
}
```

### 3. 날짜·숫자·통화 형식

같은 날짜라도 나라마다 표기 방식이 다릅니다. JavaScript의 `Intl` 객체를 활용하면 별도 라이브러리 없이도 처리할 수 있습니다.

```javascript
const date = new Date('2026-12-07');

// 한국어 날짜 형식
new Intl.DateTimeFormat('ko-KR').format(date); // "2026. 12. 7."

// 영어(미국) 날짜 형식
new Intl.DateTimeFormat('en-US').format(date); // "12/7/2026"

// 통화 형식
new Intl.NumberFormat('ko-KR', { style: 'currency', currency: 'KRW' }).format(50000); // "₩50,000"
new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD' }).format(50000); // "$50,000.00"
```

## React 환경에서 i18n 구현하기

### react-i18next 설치 및 설정

`react-i18next`는 React 생태계에서 가장 많이 사용되는 국제화 라이브러리입니다.

```bash
npm install react-i18next i18next
```

```javascript
// i18n.js
import i18n from 'i18next';
import { initReactI18next } from 'react-i18next';

i18n
  .use(initReactI18next)
  .init({
    resources: {
      ko: { translation: require('./locales/ko.json') },
      en: { translation: require('./locales/en.json') },
    },
    lng: 'ko',         // 기본 언어
    fallbackLng: 'en', // 번역 없을 때 대체 언어
    interpolation: {
      escapeValue: false, // React는 XSS를 자체 처리
    },
  });

export default i18n;
```

### 컴포넌트에서 번역 사용하기

```jsx
import { useTranslation } from 'react-i18next';

function WelcomeBanner() {
  const { t, i18n } = useTranslation();

  return (
    <div>
      <h1>{t('greeting')}</h1>
      <button onClick={() => i18n.changeLanguage('en')}>English</button>
      <button onClick={() => i18n.changeLanguage('ko')}>한국어</button>
    </div>
  );
}
```

## Next.js App Router에서의 i18n

Next.js 13 이상에서는 미들웨어와 동적 라우팅을 활용해 URL 기반 언어 전환을 구현할 수 있습니다.

```
app/
  [locale]/
    page.tsx
    layout.tsx
middleware.ts
```

```typescript
// middleware.ts
import { NextRequest, NextResponse } from 'next/server';

const SUPPORTED_LOCALES = ['ko', 'en', 'ja'];
const DEFAULT_LOCALE = 'ko';

export function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl;
  const hasLocale = SUPPORTED_LOCALES.some(
    (locale) => pathname.startsWith(`/${locale}/`) || pathname === `/${locale}`
  );

  if (!hasLocale) {
    return NextResponse.redirect(
      new URL(`/${DEFAULT_LOCALE}${pathname}`, request.url)
    );
  }
}

export const config = {
  matcher: ['/((?!_next|api|favicon.ico).*)'],
};
```

## i18n 구현 시 주의사항

### 텍스트 길이 변화에 대비하기

같은 의미의 텍스트도 언어마다 길이 차이가 큽니다. 독일어는 영어보다 평균 30% 이상 길고, 아랍어는 오른쪽에서 왼쪽으로 쓰입니다(RTL). UI를 설계할 때 텍스트가 길어질 여유 공간을 미리 확보해 두어야 합니다.

```css
/* 고정 너비 대신 유연한 레이아웃 사용 */
.button {
  /* width: 120px; ← 텍스트가 넘칠 수 있음 */
  min-width: 120px;
  padding: 8px 16px;
  white-space: nowrap;
}
```

### RTL(Right-To-Left) 언어 지원

아랍어, 히브리어 등 RTL 언어는 레이아웃 방향 자체가 반대입니다. CSS `logical properties`를 사용하면 방향 전환에 유연하게 대응할 수 있습니다.

```css
/* 물리적 속성 대신 논리적 속성 사용 */
/* margin-left: 16px; → */ margin-inline-start: 16px;
/* padding-right: 8px; → */ padding-inline-end: 8px;
/* text-align: left; → */ text-align: start;
```

### SEO와 i18n

검색 엔진이 각 언어 버전을 올바르게 인덱싱하도록 `hreflang` 태그를 삽입해야 합니다.

```html
<link rel="alternate" hreflang="ko" href="https://example.com/ko/page" />
<link rel="alternate" hreflang="en" href="https://example.com/en/page" />
<link rel="alternate" hreflang="x-default" href="https://example.com/en/page" />
```

## 번역 파일 관리 전략

프로젝트가 커질수록 번역 파일 관리가 복잡해집니다. 다음 전략을 활용하면 효율적으로 관리할 수 있습니다.

### 네임스페이스 분리

```
locales/
  ko/
    common.json    ← 공통 UI 요소
    auth.json      ← 인증 관련
    dashboard.json ← 대시보드
  en/
    common.json
    auth.json
    dashboard.json
```

### 번역 관리 플랫폼 도입

규모가 커지면 외부 번역 관리 서비스(TMS, Translation Management System)를 도입하는 것이 좋습니다.

- **Locize**: react-i18next와 공식 연동 지원
- **Crowdin**: Git과 CI/CD 연동
- **Phrase**: 개발자와 번역가 협업 특화

## 정리

| 단계 | 체크리스트 |
|------|-----------|
| 설계 | 번역 키 체계 정의, 네임스페이스 구조 설계 |
| 구현 | 하드코딩 텍스트 제거, Intl API로 날짜/숫자 처리 |
| UI | 텍스트 길이 변화 대응, RTL 레이아웃 지원 |
| SEO | hreflang 태그 삽입, 각 언어별 메타데이터 설정 |
| 운영 | 번역 파일 버전 관리, TMS 도입 검토 |

다국어 지원은 처음에는 추가 작업처럼 느껴지지만, 처음부터 올바른 구조로 설계하면 이후 언어를 추가할 때 번역 파일만 추가하면 됩니다. 글로벌 사용자를 목표로 한다면 i18n은 선택이 아닌 필수입니다.
