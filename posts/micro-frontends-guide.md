---
title: 마이크로 프론트엔드 완전 가이드 — 대규모 프론트엔드를 독립 팀으로 분리하는 아키텍처 패턴
date: 2026-12-15
tags: [마이크로 프론트엔드, 프론트엔드, 아키텍처, 모듈 페더레이션, 웹 개발]
description: 모놀리식 프론트엔드의 한계를 극복하고 여러 팀이 독립적으로 개발·배포할 수 있는 마이크로 프론트엔드 아키텍처의 핵심 개념과 Module Federation 실전 적용법을 소개합니다.
---

## 마이크로 프론트엔드란?

백엔드에서 마이크로서비스가 거대한 서버 애플리케이션을 작은 단위로 분리한 것처럼, **마이크로 프론트엔드(Micro Frontends)** 는 거대한 프론트엔드 애플리케이션을 여러 팀이 독립적으로 개발·배포할 수 있는 작은 단위로 분리하는 아키텍처 패턴입니다.

e-commerce 사이트를 예로 들면 다음처럼 팀을 나눌 수 있습니다.

- **팀 A** — 상품 목록·검색 담당
- **팀 B** — 장바구니·결제 담당
- **팀 C** — 사용자 프로필·리뷰 담당

각 팀은 서로 다른 기술 스택을 선택할 수 있고, 다른 팀과 무관하게 독립적으로 배포할 수 있습니다.

---

## 모놀리식 프론트엔드의 문제점

규모가 커질수록 단일 프론트엔드 애플리케이션은 여러 문제를 낳습니다.

### 느려지는 개발 속도

```
프로젝트 규모 ↑  →  빌드 시간 ↑  →  개발 피드백 ↓  →  생산성 ↓
```

팀이 10명에서 100명으로 늘어났을 때 하나의 거대한 모노리스를 함께 수정하면:

- 코드 **충돌(conflict)** 이 잦아집니다.
- **빌드 시간**이 수십 분으로 늘어납니다.
- **배포 의존성**이 생겨 다른 팀의 코드가 준비될 때까지 기다려야 합니다.

### 기술 선택의 경직성

React 16으로 시작한 프로젝트에서 최신 기능을 도입하려면 전체 업그레이드가 필요합니다. 마이크로 프론트엔드에서는 각 팀이 독립적으로 버전을 관리할 수 있습니다.

---

## 마이크로 프론트엔드 구현 방식

### 1. iFrame 방식

가장 오래된 방법으로, 각 마이크로 앱을 `<iframe>`으로 삽입합니다.

```html
<iframe src="https://products.example.com" />
<iframe src="https://cart.example.com" />
```

**장점**: 완전한 격리, 간단한 구현
**단점**: 느린 성능, UX 제한, SEO 불리

### 2. 빌드 타임 통합

npm 패키지처럼 각 마이크로 앱을 패키지로 배포하고, 쉘 앱에서 의존성으로 가져옵니다.

```json
{
  "dependencies": {
    "@company/products-app": "^1.2.0",
    "@company/cart-app": "^2.0.1"
  }
}
```

**단점**: 하나의 마이크로 앱을 업데이트하려면 쉘 앱도 재배포해야 합니다.

### 3. 런타임 통합 — Module Federation

가장 강력하고 현대적인 방법입니다. Webpack 5의 **Module Federation** 플러그인을 사용하면 런타임에 원격 모듈을 동적으로 로드할 수 있습니다.

```js
// products/webpack.config.js
module.exports = {
  plugins: [
    new ModuleFederationPlugin({
      name: 'products',
      filename: 'remoteEntry.js',
      exposes: {
        './ProductList': './src/ProductList',
      },
    }),
  ],
};
```

```js
// shell/webpack.config.js
module.exports = {
  plugins: [
    new ModuleFederationPlugin({
      name: 'shell',
      remotes: {
        products: 'products@https://products.example.com/remoteEntry.js',
      },
    }),
  ],
};
```

```jsx
// shell/src/App.jsx
const ProductList = React.lazy(() => import('products/ProductList'));

function App() {
  return (
    <Suspense fallback={<Loading />}>
      <ProductList />
    </Suspense>
  );
}
```

이제 `products` 팀이 배포하면 쉘의 재배포 없이 즉시 반영됩니다.

---

## Module Federation 핵심 개념

| 개념 | 설명 |
|------|------|
| **Host(쉘)** | 원격 모듈을 소비하는 앱 |
| **Remote** | 모듈을 노출하는 앱 |
| **Shared** | 여러 앱이 공유하는 의존성(React 등) |
| **remoteEntry.js** | Remote 앱의 진입점 파일 |

### 의존성 공유 설정

```js
new ModuleFederationPlugin({
  shared: {
    react: { singleton: true, requiredVersion: '^18.0.0' },
    'react-dom': { singleton: true, requiredVersion: '^18.0.0' },
  },
})
```

`singleton: true`로 설정하면 여러 마이크로 앱이 하나의 React 인스턴스를 공유해 훅 관련 오류를 방지합니다.

---

## 팀 간 커뮤니케이션

마이크로 프론트엔드에서 팀 간 직접 함수 호출은 금물입니다. 대신 느슨하게 결합된 방식을 사용합니다.

### Custom Events 활용

```js
// 장바구니 팀: 이벤트 발행
window.dispatchEvent(new CustomEvent('cart:updated', {
  detail: { itemCount: 3 }
}));

// 헤더 팀: 이벤트 구독
window.addEventListener('cart:updated', (e) => {
  updateCartBadge(e.detail.itemCount);
});
```

### URL 기반 공유 상태

URL의 query string을 공유 상태로 활용하는 방법은 북마크 가능성과 SSR 친화성이라는 추가 이점도 가져다줍니다.

```
https://example.com/shop?category=electronics&page=2
```

여러 마이크로 앱이 URL을 읽고 쓰며 상태를 동기화합니다.

---

## 스타일 격리

여러 팀이 각자의 CSS를 작성하면 클래스명 충돌이 발생합니다. 다음 방법으로 격리합니다.

### CSS Modules

```css
/* ProductList.module.css */
.container { padding: 1rem; }
```

```jsx
import styles from './ProductList.module.css';
<div className={styles.container} />
```

### CSS-in-JS / Shadow DOM

Web Components의 Shadow DOM을 활용하면 스타일이 완전히 격리됩니다.

---

## 주의할 점

마이크로 프론트엔드가 만병통치약은 아닙니다.

1. **복잡성 증가** — 여러 배포 파이프라인과 환경 관리가 필요합니다.
2. **중복 번들** — 공유 설정이 잘못되면 같은 라이브러리가 여러 번 로드될 수 있습니다.
3. **팀 오버헤드** — 팀 간 계약(contract) 관리와 커뮤니케이션 비용이 발생합니다.
4. **초기 성능** — 여러 번의 네트워크 요청으로 첫 로딩이 늘어날 수 있습니다.

> 마이크로 프론트엔드는 **대규모 조직**에서 빛을 발합니다. 소규모 팀이라면 모노레포와 컴포넌트 라이브러리가 더 적합할 수 있습니다.

---

## 실무 도입 체크리스트

- [ ] 팀 구조와 도메인 경계가 명확히 정의되어 있는가?
- [ ] 각 팀이 독립적으로 배포할 수 있는 CI/CD 파이프라인이 준비되어 있는가?
- [ ] 디자인 토큰과 공유 컴포넌트 라이브러리가 갖춰져 있는가?
- [ ] 팀 간 계약(API, 이벤트 명세) 관리 방법이 마련되어 있는가?
- [ ] 성능 모니터링과 오류 추적이 각 마이크로 앱별로 설정되어 있는가?

---

## 마치며

마이크로 프론트엔드는 프론트엔드 세계의 조직 확장 문제를 해결하는 강력한 패턴입니다. Module Federation을 통해 런타임 통합을 구현하면 각 팀이 완전한 자율성을 갖고 빠르게 개발·배포할 수 있습니다. 다만 도입 전 조직의 규모와 팀 구조를 충분히 고려해 적합성을 먼저 판단하는 것이 중요합니다. 기술보다 사람과 프로세스의 준비가 선행되어야 마이크로 프론트엔드가 진가를 발휘합니다.
