---
title: RxJS와 반응형 프로그래밍 완전 가이드 — 비동기 데이터 스트림을 다루는 새로운 패러다임
date: 2026-12-08
tags: [RxJS, 반응형 프로그래밍, JavaScript, 비동기, Observable]
description: Observable과 연산자를 활용해 복잡한 비동기 이벤트 흐름을 선언적으로 처리하는 RxJS 반응형 프로그래밍의 핵심 개념과 실전 활용법을 소개합니다.
---

## 왜 반응형 프로그래밍인가?

현대 웹 애플리케이션은 수많은 비동기 이벤트가 뒤섞입니다. 사용자 입력, HTTP 요청, WebSocket 메시지, 타이머… 이 모든 것을 `Promise`와 `async/await`만으로 처리하다 보면 코드가 금세 복잡해집니다. 여러 스트림을 조합하거나, 이전 요청을 취소하거나, 이벤트 흐름을 변환해야 할 때는 더욱 그렇습니다.

**반응형 프로그래밍(Reactive Programming)**은 데이터를 시간에 따라 흘러가는 **스트림(Stream)**으로 바라보고, 그 스트림을 선언적으로 변환·조합·구독하는 프로그래밍 패러다임입니다. RxJS(Reactive Extensions for JavaScript)는 이 패러다임을 JavaScript에서 구현한 라이브러리로, Angular의 핵심 의존성이자 React나 Vue에서도 널리 쓰입니다.

---

## Observable — 모든 것은 스트림이다

RxJS의 핵심 단위는 **Observable**입니다. Observable은 시간에 따라 0개 이상의 값을 방출(emit)하고, 완료되거나 에러를 낼 수 있는 스트림입니다. 클릭 이벤트도, HTTP 응답도, 배열도 모두 Observable로 표현할 수 있습니다.

```javascript
import { Observable, of, from, fromEvent } from 'rxjs';

// 직접 Observable 생성
const custom$ = new Observable((subscriber) => {
  subscriber.next(1);
  subscriber.next(2);
  subscriber.complete();
});

// 단순 값 스트림
const values$ = of(10, 20, 30);

// 배열을 스트림으로
const array$ = from([1, 2, 3, 4, 5]);

// DOM 이벤트를 스트림으로
const clicks$ = fromEvent(document, 'click');
```

스트림을 소비하려면 **subscribe**를 호출합니다. `next`(값 수신), `error`(에러), `complete`(완료) 세 가지 콜백을 등록할 수 있습니다.

```javascript
values$.subscribe({
  next: (value) => console.log('값:', value),
  error: (err) => console.error('에러:', err),
  complete: () => console.log('완료'),
});
// 값: 10 → 값: 20 → 값: 30 → 완료
```

> 관례적으로 Observable 변수명 끝에 `$`를 붙여 일반 값과 구별합니다.

---

## 핵심 파이프 연산자

Observable의 진짜 힘은 **연산자(Operator)**에 있습니다. `pipe` 메서드에 연산자를 체이닝해 스트림을 자유롭게 변환할 수 있습니다.

### 변환 연산자

```javascript
import { map, filter, tap } from 'rxjs/operators';

from([1, 2, 3, 4, 5])
  .pipe(
    filter((n) => n % 2 === 0),  // 짝수만
    map((n) => n * 10),          // 10배
    tap((n) => console.log('중간 확인:', n))  // 사이드이펙트 없이 디버깅
  )
  .subscribe(console.log);
// 중간 확인: 20 → 20
// 중간 확인: 40 → 40
```

### 고차 Observable 연산자

가장 많이 헷갈리는 부분이 `mergeMap`, `switchMap`, `concatMap`의 차이입니다. 세 연산자 모두 "값을 받아 새 Observable을 반환"하지만 동시성 처리 방식이 다릅니다.

| 연산자 | 동작 |
|--------|------|
| `mergeMap` | 이전 스트림이 완료되지 않아도 새 스트림을 병렬 실행 |
| `switchMap` | 새 값이 오면 이전 스트림을 **취소**하고 새 스트림으로 전환 |
| `concatMap` | 이전 스트림이 완료된 뒤 순서대로 다음 스트림 실행 |

검색 자동완성처럼 "최신 요청만 필요한" 경우엔 `switchMap`이 정답입니다.

```javascript
import { fromEvent } from 'rxjs';
import { debounceTime, distinctUntilChanged, switchMap, map } from 'rxjs/operators';
import { ajax } from 'rxjs/ajax';

const searchInput = document.getElementById('search');

fromEvent(searchInput, 'input').pipe(
  map((e) => e.target.value),
  debounceTime(300),          // 300ms 동안 입력이 없을 때 실행
  distinctUntilChanged(),     // 이전 값과 같으면 무시
  switchMap((query) =>        // 이전 요청 취소 후 새 요청
    ajax.getJSON(`/api/search?q=${query}`)
  )
).subscribe((results) => {
  renderResults(results);
});
```

이 짧은 코드가 처리하는 일을 직접 구현하면 훨씬 복잡해집니다. 디바운스 타이머 관리, 이전 `fetch` 취소(`AbortController`), 중복 요청 제거를 모두 직접 짜야 합니다. RxJS는 이를 선언적으로 해결합니다.

---

## 에러 처리와 재시도

RxJS는 에러 처리도 스트림 수준에서 우아하게 처리합니다.

```javascript
import { catchError, retry, of } from 'rxjs';

fetchData$.pipe(
  retry(3),                     // 에러 시 최대 3회 재시도
  catchError((err) => {
    console.error('최종 에러:', err);
    return of([]);              // 빈 배열 스트림으로 대체
  })
).subscribe(renderData);
```

---

## Subject — 옵저버와 옵저버블의 역할 동시에

**Subject**는 직접 값을 주입할 수 있는 특수한 Observable입니다. 여러 컴포넌트 간의 이벤트 버스로 활용하기 좋습니다.

```javascript
import { Subject, BehaviorSubject } from 'rxjs';

// 일반 Subject: 구독 이후 발행된 값만 수신
const event$ = new Subject();

// BehaviorSubject: 초깃값 보유, 구독 즉시 최신 값 수신
const currentUser$ = new BehaviorSubject(null);

currentUser$.subscribe((user) => console.log('현재 사용자:', user));
currentUser$.next({ id: 1, name: '홍길동' });
// 현재 사용자: null → 현재 사용자: { id: 1, name: '홍길동' }
```

---

## 메모리 누수 방지 — 구독 해제

Observable을 구독하면 반드시 나중에 **unsubscribe**를 호출해야 합니다. 그렇지 않으면 메모리 누수가 발생합니다.

```javascript
// Subscription 객체를 받아서 나중에 해제
const subscription = clicks$.subscribe(handler);

// 컴포넌트 언마운트 시 해제
subscription.unsubscribe();
```

여러 구독을 한꺼번에 관리할 때는 `takeUntil` 연산자가 편리합니다.

```javascript
import { Subject, takeUntil } from 'rxjs';

const destroy$ = new Subject<void>();

interval(1000).pipe(
  takeUntil(destroy$)   // destroy$에 값이 오면 자동 구독 해제
).subscribe(console.log);

// 컴포넌트 언마운트 시
destroy$.next();
destroy$.complete();
```

---

## RxJS를 사용해야 할 때

RxJS가 모든 비동기 상황의 정답은 아닙니다. 아래 체크리스트로 판단하세요.

**RxJS가 빛나는 상황**
- 여러 비동기 소스를 조합해야 할 때 (`combineLatest`, `forkJoin`, `zip`)
- 이벤트 흐름을 변환·필터·디바운스해야 할 때
- 실시간 데이터(WebSocket, SSE)를 다룰 때
- Angular 등 RxJS를 기본으로 쓰는 프레임워크 환경

**단순한 `async/await`로 충분한 상황**
- 단발성 HTTP 요청 하나
- 간단한 비동기 흐름

복잡한 비동기 오케스트레이션 앞에서 `Promise` 체인이 뒤엉키기 시작했다면, 그때가 RxJS를 도입할 타이밍입니다.

---

## 마무리

RxJS의 학습 곡선은 가파르지만 핵심 개념은 단순합니다. **Observable(스트림)** + **Operator(변환)** + **Subscribe(소비)**. 이 세 가지를 익히면 복잡한 비동기 로직을 짧고 명확한 선언적 코드로 표현할 수 있게 됩니다. 특히 연산자들의 쓰임새를 익숙하게 만드는 것이 RxJS 숙달의 핵심이니, 작은 프로젝트부터 적용해 보는 것을 추천합니다.
