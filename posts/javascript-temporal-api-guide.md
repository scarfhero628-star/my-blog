---
title: JavaScript Temporal API 가이드 — Date의 함정을 벗어나 날짜와 시간을 안전하게 다루기
date: 2026-12-21
tags: [JavaScript, Temporal, 날짜와 시간, 프론트엔드]
description: Date 객체의 고질적인 문제를 해결하는 Temporal API의 핵심 타입과 사용법을 예제로 정리합니다.
---

## 왜 Date로는 부족할까?

JavaScript의 `Date`는 1995년에 급하게 만들어진 탓에 오래된 문제를 안고 있습니다. 개발자라면 한 번쯤 아래와 같은 상황을 겪어 봤을 것입니다.

- 월(month)이 0부터 시작해서 `new Date(2026, 11, 21)`이 12월이 된다.
- 객체가 가변(mutable)이라 `setDate()` 한 번에 원본이 바뀐다.
- 시간대(time zone) 지원이 사실상 "UTC 또는 로컬" 두 가지뿐이다.
- 문자열 파싱 결과가 브라우저마다 달라질 수 있다.
- 날짜만 필요해도 항상 시각과 시간대가 따라온다.

이 문제들을 근본적으로 해결하기 위해 설계된 새 표준이 **Temporal API**입니다. 모든 객체가 불변이고, 용도별로 타입이 나뉘어 있습니다.

## 핵심 타입 한눈에 보기

### 용도에 맞는 타입 고르기

| 타입 | 의미 | 예시 |
| --- | --- | --- |
| `Temporal.PlainDate` | 시간대 없는 날짜 | 생일, 기념일 |
| `Temporal.PlainTime` | 시간대 없는 시각 | 알람 시각 |
| `Temporal.PlainDateTime` | 날짜 + 시각 | 달력 일정 |
| `Temporal.ZonedDateTime` | 시간대가 포함된 정확한 시점 | 회의 시작 시각 |
| `Temporal.Instant` | 타임스탬프 기반 절대 시점 | 로그, 이벤트 시각 |
| `Temporal.Duration` | 기간 | 3일 2시간 |

"날짜만 필요하면 `PlainDate`"처럼 의도를 타입으로 표현할 수 있다는 점이 가장 큰 장점입니다.

## 기본 사용법

### 생성과 조회

```js
const date = Temporal.PlainDate.from('2026-12-21');
console.log(date.year, date.month, date.day); // 2026 12 21 (월은 1부터!)

const now = Temporal.Now.zonedDateTimeISO('Asia/Seoul');
console.log(now.toString());
```

### 불변 연산

`add`, `subtract`, `with`는 항상 **새 객체**를 반환합니다.

```js
const start = Temporal.PlainDate.from('2026-12-21');
const next = start.add({ days: 10, months: 1 });

console.log(start.toString()); // 2026-12-21 (원본 유지)
console.log(next.toString());  // 2027-01-31
```

### 두 날짜의 차이 구하기

```js
const a = Temporal.PlainDate.from('2026-12-21');
const b = Temporal.PlainDate.from('2027-03-01');

const diff = a.until(b, { largestUnit: 'month' });
console.log(diff.toString()); // P2M8D
```

`Date`에서는 밀리초를 직접 나누며 계산해야 했던 일이 한 줄로 끝납니다.

## 시간대를 안전하게 다루기

서울에서 잡은 회의를 뉴욕 시각으로 보여 주는 예제입니다.

```js
const meeting = Temporal.ZonedDateTime.from(
  '2026-12-21T10:00:00+09:00[Asia/Seoul]'
);

const inNewYork = meeting.withTimeZone('America/New_York');
console.log(inNewYork.toString());
// 2026-12-20T20:00:00-05:00[America/New_York]
```

서머타임 전환 구간도 `ZonedDateTime`이 규칙에 맞게 처리해 주므로, "하루 더하기"가 항상 24시간이라는 가정에서 오는 버그를 줄일 수 있습니다.

## Date에서 Temporal로 옮기는 팁

1. **새 코드부터 적용한다.** 기존 코드를 한꺼번에 바꾸기보다 새 기능에서 먼저 사용합니다.
2. **경계에서만 변환한다.** `date.toTemporalInstant()`로 기존 `Date`를 변환할 수 있습니다.
3. **의도를 타입으로 표현한다.** 날짜만 필요하면 `PlainDate`, 정확한 시점이면 `Instant`를 씁니다.
4. **지원 현황을 확인한다.** 브라우저·런타임 지원 범위는 계속 바뀌므로, 필요하면 `@js-temporal/polyfill`을 사용합니다.

```js
import { Temporal } from '@js-temporal/polyfill';

const legacy = new Date();
const instant = legacy.toTemporalInstant?.() ?? Temporal.Instant.fromEpochMilliseconds(legacy.getTime());
```

## 정리

Temporal API는 불변성, 명확한 타입 구분, 제대로 된 시간대 지원이라는 세 가지 장점으로 날짜 처리의 오랜 고통을 덜어 줍니다. 처음에는 타입이 많아 낯설 수 있지만, "이 값이 날짜인가, 시점인가?"를 먼저 생각하는 습관이 생기면 버그가 눈에 띄게 줄어듭니다. 다음 프로젝트에서 날짜 계산이 필요하다면 `Date` 대신 Temporal로 시작해 보세요.
