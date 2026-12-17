---
title: 웹 이미지 최적화 완전 가이드 — WebP·AVIF·Lazy Loading으로 페이지 속도 2배 올리기
date: 2026-12-17
tags: [이미지 최적화, 웹 성능, WebP, AVIF, Lazy Loading]
description: 현대 이미지 포맷과 로딩 전략을 활용해 웹 페이지의 LCP를 획기적으로 개선하고 대역폭을 절감하는 실전 최적화 방법을 소개합니다.
---

웹 페이지 평균 용량의 절반 이상은 이미지입니다. HTTP Archive 데이터에 따르면 2025년 기준 모바일 페이지의 중앙값 이미지 용량은 900 KB를 넘습니다. 이미지 최적화 한 번으로 LCP(Largest Contentful Paint) 점수를 크게 개선하고 사용자 이탈률을 줄일 수 있습니다.

## 왜 이미지 최적화인가

Google의 Core Web Vitals 중 LCP는 화면에서 가장 큰 콘텐츠가 렌더링되는 시간을 측정합니다. 대부분의 사이트에서 LCP 대상은 히어로 이미지입니다. LCP가 2.5초 이내여야 "Good" 등급을 받으며, 이를 넘기면 SEO 점수와 광고 수익에 직접 영향을 줍니다.

이미지 최적화로 얻을 수 있는 효과는 다음과 같습니다.

- 페이지 로딩 속도 단축 → 이탈률 감소
- 대역폭 비용 절감
- SEO 점수 향상 (Core Web Vitals)
- 모바일 데이터 요금 절약 (사용자 친화)

## 현대 이미지 포맷 비교

### JPEG vs PNG: 고전의 한계

**JPEG**는 사진에 적합하지만 손실 압축 방식이라 반복 저장 시 품질이 열화됩니다.  
**PNG**는 무손실이지만 파일 크기가 커서 사진보다는 로고·아이콘에 적합합니다.

### WebP — 범용 차세대 포맷

Google이 개발한 WebP는 JPEG 대비 약 25–34%, PNG 대비 약 26% 더 작습니다. 무손실·손실 압축을 모두 지원하며 투명도도 처리합니다.

```html
<picture>
  <source srcset="hero.webp" type="image/webp" />
  <img src="hero.jpg" alt="히어로 이미지" />
</picture>
```

브라우저가 WebP를 지원하면 `.webp`를 사용하고, 지원하지 않으면 `.jpg`로 폴백합니다.

### AVIF — 압축률 최강

AVIF는 AV1 비디오 코덱 기반의 이미지 포맷으로 WebP보다 20–50% 더 작습니다. 2024년 현재 Chrome, Firefox, Safari 최신 버전에서 모두 지원됩니다.

```html
<picture>
  <source srcset="hero.avif" type="image/avif" />
  <source srcset="hero.webp" type="image/webp" />
  <img src="hero.jpg" alt="히어로 이미지" />
</picture>
```

인코딩 시간이 길어 빌드 파이프라인에서 미리 생성해두는 것이 좋습니다.

### SVG — 아이콘과 일러스트레이션의 정답

벡터 그래픽은 어떤 해상도에서도 선명합니다. 로고, 아이콘, 간단한 일러스트레이션은 반드시 SVG를 사용하세요. 파일 크기도 래스터 포맷보다 훨씬 작습니다.

## 반응형 이미지 (srcset + sizes)

같은 이미지를 모바일과 데스크톱에 같은 크기로 보내는 것은 낭비입니다. `srcset`와 `sizes`로 뷰포트에 맞는 이미지를 선택하게 하세요.

```html
<img
  src="photo-800w.jpg"
  srcset="photo-400w.jpg 400w, photo-800w.jpg 800w, photo-1600w.jpg 1600w"
  sizes="(max-width: 600px) 100vw, (max-width: 1200px) 50vw, 800px"
  alt="반응형 사진"
/>
```

- **srcset**: 너비별로 사용할 이미지 목록
- **sizes**: 뷰포트 조건에 따라 이미지가 차지할 너비

브라우저가 DPR(Device Pixel Ratio)과 뷰포트 크기를 함께 고려해 최적 이미지를 자동으로 선택합니다.

## Lazy Loading — 보이지 않는 이미지는 나중에

스크롤해야 볼 수 있는 이미지를 최초 로드 시 불러오는 것은 불필요한 대역폭 낭비입니다.

```html
<img src="below-fold.jpg" alt="아래에 있는 이미지" loading="lazy" />
```

`loading="lazy"` 한 줄로 브라우저 네이티브 지연 로딩이 활성화됩니다. Intersection Observer 기반으로 동작하며 별도 JavaScript가 필요 없습니다.

> **주의**: 히어로 이미지 등 뷰포트 안에 처음부터 보이는 이미지에는 `loading="eager"` 또는 아무것도 쓰지 마세요. Lazy loading을 적용하면 오히려 LCP가 나빠집니다.

## 이미지 치수 명시로 레이아웃 시프트 방지

이미지에 `width`와 `height`를 명시하지 않으면 로드되면서 레이아웃이 밀립니다(CLS 악화).

```html
<img src="photo.jpg" width="800" height="600" alt="사진" style="max-width:100%; height:auto;" />
```

CSS의 `height: auto`와 조합하면 비율을 유지하면서도 레이아웃 시프트를 막을 수 있습니다.

## Next.js Image 컴포넌트 활용

Next.js를 사용한다면 `next/image`가 위 모든 최적화를 자동으로 처리합니다.

```tsx
import Image from 'next/image';

export default function Hero() {
  return (
    <Image
      src="/hero.jpg"
      alt="히어로 이미지"
      width={1200}
      height={630}
      priority          // LCP 대상 이미지에 적용
      sizes="100vw"
      placeholder="blur" // 블러 플레이스홀더
    />
  );
}
```

- WebP/AVIF 자동 변환 및 서빙
- 반응형 srcset 자동 생성
- 지연 로딩 기본 적용
- 레이아웃 시프트 방지

## 빌드 파이프라인 자동화

이미지 최적화를 수동으로 하는 것은 지속 불가능합니다. 다음 도구들로 자동화하세요.

| 도구 | 용도 |
|------|------|
| `sharp` (Node.js) | 서버사이드 리사이징·포맷 변환 |
| `squoosh-cli` | WebP·AVIF 일괄 변환 |
| `imagemin` | 빌드 시 자동 압축 |
| Cloudflare Images | CDN 기반 자동 최적화 |
| Imgix / Cloudinary | 이미지 CDN + 온디맨드 변환 |

```bash
# sharp로 WebP 일괄 변환 예시
npx sharp-cli --input "public/images/*.jpg" --output "public/images/" --format webp
```

## 체크리스트

이미지 최적화를 완료하기 전에 다음 항목을 점검하세요.

- [ ] 사진에 WebP/AVIF 포맷 적용
- [ ] `<picture>` 태그로 포맷 폴백 처리
- [ ] `srcset` + `sizes`로 반응형 이미지 적용
- [ ] 폴드 아래 이미지에 `loading="lazy"` 적용
- [ ] 히어로 이미지에 `fetchpriority="high"` 또는 `<link rel="preload">` 적용
- [ ] `width`, `height` 속성 명시
- [ ] SVG로 대체 가능한 아이콘·로고 확인
- [ ] Lighthouse로 최종 LCP, CLS 점수 확인

이미지 최적화는 투자 대비 효과가 가장 높은 웹 성능 개선 중 하나입니다. 위 단계를 순서대로 적용하면 별도 인프라 변경 없이도 페이지 속도를 크게 향상시킬 수 있습니다.
