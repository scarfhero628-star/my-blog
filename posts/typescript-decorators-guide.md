---
title: TypeScript 데코레이터 완전 가이드 — 메타프로그래밍으로 코드를 더 선언적으로 만들기
date: 2026-12-12
tags: [TypeScript, 데코레이터, 메타프로그래밍, NestJS, 클래스]
description: TypeScript 데코레이터의 핵심 개념과 클래스·메서드·프로퍼티 데코레이터 활용법을 실전 예제와 함께 소개합니다.
---

## 데코레이터란 무엇인가?

데코레이터(Decorator)는 클래스, 메서드, 프로퍼티, 파라미터에 **선언적으로 메타데이터를 추가**하거나 동작을 수정할 수 있는 TypeScript의 고급 기능입니다. `@` 기호로 시작하는 특수한 함수로, 코드를 수정하지 않고 기능을 주입하거나 확장할 수 있어 **관심사 분리(Separation of Concerns)**를 아름답게 구현합니다.

NestJS, Angular, TypeORM 같은 프레임워크들이 데코레이터를 적극 활용하는 덕분에, 현대 TypeScript 생태계에서 데코레이터는 사실상 필수 개념이 되었습니다.

> **TypeScript 5.0+**: 2023년부터 ECMAScript 표준을 따르는 새 데코레이터 명세가 도입되었습니다. 이 글은 현재 가장 널리 쓰이는 **표준 데코레이터(TC39 Stage 3)** 를 중심으로 설명합니다.

---

## tsconfig 설정

표준 데코레이터를 사용하려면 별도 플래그가 필요 없지만, 레거시 데코레이터(`experimentalDecorators`)를 사용하는 프로젝트라면 `tsconfig.json`에서 명시해야 합니다.

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true
  }
}
```

---

## 클래스 데코레이터

클래스 데코레이터는 클래스 선언 직전에 적용되며, 클래스 생성자를 인자로 받습니다.

```typescript
function Sealed(constructor: Function) {
  Object.seal(constructor);
  Object.seal(constructor.prototype);
}

@Sealed
class BankAccount {
  balance: number = 0;
}
```

`@Sealed` 데코레이터를 붙이면 `BankAccount` 클래스와 프로토타입에 새 프로퍼티를 추가할 수 없게 됩니다.

### 클래스 데코레이터로 기능 주입하기

```typescript
function Timestamped<T extends { new(...args: any[]): {} }>(Base: T) {
  return class extends Base {
    createdAt = new Date();
  };
}

@Timestamped
class User {
  constructor(public name: string) {}
}

const user = new User('홍길동');
console.log((user as any).createdAt); // 현재 시각 출력
```

이처럼 클래스 데코레이터는 **믹스인 패턴**을 구현할 때 매우 유용합니다.

---

## 메서드 데코레이터

메서드 데코레이터는 메서드에 로깅, 성능 측정, 접근 제어 같은 횡단 관심사(Cross-Cutting Concerns)를 추가하는 데 최적입니다.

```typescript
function Log(
  target: any,
  propertyKey: string,
  descriptor: PropertyDescriptor
) {
  const original = descriptor.value;

  descriptor.value = function (...args: any[]) {
    console.log(`[${propertyKey}] 호출 — 인자:`, args);
    const result = original.apply(this, args);
    console.log(`[${propertyKey}] 반환:`, result);
    return result;
  };

  return descriptor;
}

class Calculator {
  @Log
  add(a: number, b: number): number {
    return a + b;
  }
}

const calc = new Calculator();
calc.add(3, 5);
// [add] 호출 — 인자: [3, 5]
// [add] 반환: 8
```

### 실전 패턴: 메서드 실행 시간 측정

```typescript
function Measure(
  _target: any,
  propertyKey: string,
  descriptor: PropertyDescriptor
) {
  const original = descriptor.value;

  descriptor.value = async function (...args: any[]) {
    const start = performance.now();
    const result = await original.apply(this, args);
    const elapsed = (performance.now() - start).toFixed(2);
    console.log(`⏱ ${propertyKey}: ${elapsed}ms`);
    return result;
  };

  return descriptor;
}
```

---

## 프로퍼티 데코레이터

프로퍼티 데코레이터는 클래스 프로퍼티에 적용되며, 주로 **유효성 검사**나 **직렬화 메타데이터** 등록에 활용합니다.

```typescript
const validators: Record<string, string[]> = {};

function Required(target: any, propertyKey: string) {
  const className = target.constructor.name;
  if (!validators[className]) validators[className] = [];
  validators[className].push(propertyKey);
}

function validate(obj: any): boolean {
  const rules = validators[obj.constructor.name] ?? [];
  return rules.every(key => obj[key] !== undefined && obj[key] !== null && obj[key] !== '');
}

class CreateUserDto {
  @Required
  name!: string;

  @Required
  email!: string;

  age?: number;
}

const dto = new CreateUserDto();
dto.name = '홍길동';
// dto.email 미설정

console.log(validate(dto)); // false
```

---

## 파라미터 데코레이터

파라미터 데코레이터는 주로 DI(의존성 주입) 컨테이너에서 메타데이터를 등록할 때 사용합니다. NestJS의 `@Body()`, `@Param()` 같은 API 파라미터 추출 로직이 이 방식으로 구현됩니다.

```typescript
function Query(target: any, methodName: string, parameterIndex: number) {
  const existing = Reflect.getMetadata('query:params', target, methodName) ?? [];
  Reflect.defineMetadata('query:params', [...existing, parameterIndex], target, methodName);
}
```

---

## NestJS에서 데코레이터 실전 활용

NestJS는 데코레이터를 통해 라우팅, 의존성 주입, 미들웨어를 선언적으로 구성합니다.

```typescript
import { Controller, Get, Post, Body, Param } from '@nestjs/common';

@Controller('users')
export class UserController {
  constructor(private readonly userService: UserService) {}

  @Get()
  findAll() {
    return this.userService.findAll();
  }

  @Get(':id')
  findOne(@Param('id') id: string) {
    return this.userService.findOne(+id);
  }

  @Post()
  create(@Body() dto: CreateUserDto) {
    return this.userService.create(dto);
  }
}
```

`@Controller`, `@Get`, `@Post`, `@Param`, `@Body` 모두 데코레이터입니다. 비즈니스 로직 없이 선언만으로 HTTP 라우팅이 완성됩니다.

---

## 데코레이터 조합하기

여러 데코레이터를 쌓을 때는 **아래에서 위로** 평가됩니다.

```typescript
@Log        // 2번째로 실행
@Measure    // 1번째로 실행
method() {}
```

---

## 데코레이터를 써야 할 때와 쓰지 말아야 할 때

### 적합한 사용처
- **로깅/모니터링**: 메서드 호출 추적
- **접근 제어**: 권한 검사 (`@Roles('admin')`)
- **캐싱**: 메서드 결과 메모이제이션
- **유효성 검사**: DTO 프로퍼티 검증
- **직렬화**: JSON 변환 규칙 등록

### 주의해야 할 상황
- 단순한 유틸리티 함수를 데코레이터로 감싸는 오버엔지니어링
- 데코레이터 내부에서 비즈니스 로직 처리
- 너무 많은 데코레이터 중첩으로 인한 가독성 저하

---

## 마치며

TypeScript 데코레이터는 **반복되는 횡단 관심사를 한 곳에 모으고**, 클래스와 메서드를 더 선언적으로 표현할 수 있게 해줍니다. NestJS나 TypeORM을 사용한다면 이미 데코레이터를 쓰고 있을 가능성이 높습니다. 직접 커스텀 데코레이터를 만들어 보면 프레임워크 내부 동작 원리도 더 잘 이해할 수 있습니다.

관심사 분리와 DRY 원칙을 지키면서도 코드를 깔끔하게 유지하고 싶다면, 데코레이터는 TypeScript 개발자의 무기 중 가장 강력한 것 중 하나입니다.
