---
title: structuredClone 가이드 — JSON 꼼수 없이 안전하게 깊은 복사하기
date: 2027-01-01
tags: [JavaScript, structuredClone, 웹 API, 프론트엔드]
description: structuredClone으로 Date, Map, Set까지 보존하는 깊은 복사를 구현하고 한계와 대안을 정리합니다.
---

## 왜 깊은 복사가 필요한가

객체를 복사했다고 생각했는데 원본이 함께 바뀌어 버그를 겪은 적이 있을 것입니다. 스프레드 연산자(`{ ...obj }`)와 `Object.assign`은 **얕은 복사**라서 중첩된 객체는 같은 참조를 공유합니다.

```js
const original = { name: 'Kim', address: { city: 'Seoul' } };
const copy = { ...original };

copy.address.city = 'Busan';
console.log(original.address.city); // 'Busan' — 원본도 바뀜
```

## 기존 방식의 한계

오랫동안 많이 쓰인 방법은 `JSON.parse(JSON.stringify(obj))`입니다. 간단하지만 다음과 같은 문제가 있습니다.

- `Date`가 문자열로 바뀝니다.
- `Map`, `Set`이 빈 객체 `{}`가 됩니다.
- `undefined`, 함수, `Symbol` 값은 사라집니다.
- `NaN`, `Infinity`가 `null`로 바뀝니다.
- 순환 참조가 있으면 예외가 발생합니다.

## structuredClone 기본 사용법

`structuredClone()`은 모든 최신 브라우저와 Node.js 17 이상에서 쓸 수 있는 내장 함수입니다.

```js
const data = {
  created: new Date(),
  tags: new Set(['js', 'css']),
  scores: new Map([['math', 90]]),
  nested: { list: [1, 2, 3] },
};

const cloned = structuredClone(data);

console.log(cloned.created instanceof Date); // true
console.log(cloned.tags instanceof Set);     // true
cloned.nested.list.push(4);
console.log(data.nested.list);               // [1, 2, 3]
```

### 순환 참조도 처리합니다

```js
const a = { name: 'a' };
a.self = a;

const b = structuredClone(a);
console.log(b.self === b); // true — 구조가 그대로 유지됨
```

## 복사할 수 없는 것들

`structuredClone`도 만능은 아닙니다. 아래 값을 만나면 `DataCloneError`가 발생합니다.

1. **함수**: 메서드가 든 객체는 복사할 수 없습니다.
2. **DOM 노드**: 요소는 복제 대상이 아닙니다.
3. **클래스 인스턴스**: 복사는 되지만 프로토타입이 사라져 일반 객체가 됩니다.

```js
class User {
  constructor(name) { this.name = name; }
  hello() { return `hi ${this.name}`; }
}

const u = structuredClone(new User('Lee'));
console.log(u instanceof User); // false
console.log(u.hello);           // undefined
```

## 오류를 안전하게 다루기

```js
function safeClone(value) {
  try {
    return structuredClone(value);
  } catch (e) {
    if (e instanceof DOMException && e.name === 'DataCloneError') {
      console.warn('복사할 수 없는 값이 포함되어 있습니다.', e);
      return null;
    }
    throw e;
  }
}
```

## 선택 기준 정리

- **단순한 1단계 객체**: 스프레드 연산자로 충분합니다.
- **중첩 구조, Date/Map/Set 포함**: `structuredClone`을 사용합니다.
- **클래스 인스턴스나 함수 포함**: 복사 메서드를 직접 작성하거나 Lodash의 `cloneDeep` 같은 라이브러리를 고려합니다.
- **성능이 중요한 대용량 데이터**: 복사 대신 불변 갱신(immutable update)으로 바뀐 부분만 새로 만드는 방식을 검토합니다.

## 마무리

`structuredClone`은 JSON 변환 꼼수를 대체하는 표준 해법입니다. 타입을 보존하고 순환 참조도 처리하므로, 상태 관리나 Web Worker 메시지 전달 같은 곳에서 안심하고 쓸 수 있습니다. 다만 함수와 클래스 인스턴스의 한계는 기억해 두세요.
