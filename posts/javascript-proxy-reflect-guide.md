---
title: JavaScript Proxy와 Reflect 가이드 — 객체 접근을 가로채 검증·로깅·반응형 상태 만들기
date: 2026-12-20
tags: [JavaScript, Proxy, Reflect, 메타프로그래밍, 프론트엔드]
description: Proxy와 Reflect로 객체의 읽기·쓰기를 가로채 검증, 로깅, 반응형 상태 관리를 구현하는 방법을 예제 중심으로 정리합니다.
---

## Proxy란 무엇인가

`Proxy`는 객체를 감싸서 프로퍼티 읽기, 쓰기, 삭제, 함수 호출 같은 기본 동작을 가로채고 원하는 방식으로 바꿀 수 있게 해 주는 ES2015 기능입니다. Vue 3의 반응형 시스템, MobX, Immer 같은 라이브러리가 내부적으로 사용하는 핵심 기술이기도 합니다.

기본 구조는 단순합니다. 대상 객체(target)와 가로챌 동작을 정의한 핸들러(handler)를 넘기면 됩니다.

```js
const target = { name: 'Kim', age: 30 };

const proxy = new Proxy(target, {
  get(obj, prop, receiver) {
    console.log(`읽기: ${String(prop)}`);
    return Reflect.get(obj, prop, receiver);
  },
});

proxy.name; // 읽기: name
```

## Reflect와 함께 쓰는 이유

`Reflect`는 객체의 기본 동작을 함수 형태로 노출하는 내장 객체입니다. 핸들러 안에서 원래 동작을 그대로 수행하고 싶을 때 `Reflect`의 같은 이름 메서드를 호출하면 됩니다.

- 트랩과 `Reflect` 메서드의 시그니처가 1:1로 대응되어 실수가 줄어듭니다.
- `Reflect.set`은 성공 여부를 boolean으로 반환해 strict 모드에서 안전합니다.
- getter/setter에서 `this`가 올바르게 `receiver`로 연결됩니다.

## 실전 활용 예제

### 1. 입력값 검증

```js
const validator = {
  set(obj, prop, value) {
    if (prop === 'age' && (!Number.isInteger(value) || value < 0)) {
      throw new TypeError('age는 0 이상의 정수여야 합니다.');
    }
    return Reflect.set(obj, prop, value);
  },
};

const user = new Proxy({}, validator);
user.age = 25;   // 정상
user.age = -1;   // TypeError
```

### 2. 존재하지 않는 프로퍼티 방어

오타로 인한 `undefined` 버그를 일찍 발견하고 싶을 때 유용합니다.

```js
const strict = (obj) =>
  new Proxy(obj, {
    get(target, prop, receiver) {
      if (!(prop in target)) {
        throw new ReferenceError(`알 수 없는 프로퍼티: ${String(prop)}`);
      }
      return Reflect.get(target, prop, receiver);
    },
  });
```

### 3. 간단한 반응형 상태

```js
function reactive(state, onChange) {
  return new Proxy(state, {
    set(target, prop, value, receiver) {
      const old = target[prop];
      const ok = Reflect.set(target, prop, value, receiver);
      if (old !== value) onChange(prop, value, old);
      return ok;
    },
  });
}

const state = reactive({ count: 0 }, (key, value) => {
  console.log(`${key} → ${value}`);
});

state.count++; // count → 1
```

중첩 객체까지 감지하려면 `get` 트랩에서 객체 값을 다시 `reactive`로 감싸 주면 됩니다. Vue 3가 사용하는 방식과 같은 원리입니다.

## 자주 쓰는 트랩

| 트랩 | 가로채는 동작 |
| --- | --- |
| `get` | 프로퍼티 읽기 |
| `set` | 프로퍼티 쓰기 |
| `has` | `in` 연산자 |
| `deleteProperty` | `delete` 연산자 |
| `ownKeys` | `Object.keys` 등 열거 |
| `apply` | 함수 호출 |

## 주의할 점

1. **성능 비용**: 모든 접근이 핸들러를 거치므로 뜨거운 반복문 안에서는 신중하게 사용하세요.
2. **동일성 문제**: `proxy !== target`입니다. `Map`, `Set`, `Date` 같은 내부 슬롯을 가진 객체는 메서드 호출 시 `this` 바인딩 문제가 생길 수 있습니다.
3. **불변 조건(invariant)**: 설정 불가능한 프로퍼티는 트랩에서 다른 값을 반환하면 TypeError가 납니다.
4. **디버깅 난이도**: 마법 같은 동작은 팀원에게 놀라움을 줍니다. 꼭 필요한 곳에만 쓰고 문서화하세요.

## 마치며

Proxy는 강력하지만 남용하기 쉬운 도구입니다. 검증, 로깅, 기본값 제공, 반응형 상태처럼 "객체 접근 자체"가 관심사일 때 가장 빛납니다. 먼저 작은 `get`/`set` 트랩으로 시작해 감을 익힌 뒤, 라이브러리 내부가 어떻게 동작하는지 읽어 보면 이해가 훨씬 깊어집니다.
