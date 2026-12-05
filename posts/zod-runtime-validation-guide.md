---
title: Zod 완전 가이드 — 런타임 타입 검증으로 TypeScript를 더 안전하게 사용하기
date: 2026-12-05
tags: [Zod, TypeScript, 런타임 검증, 스키마, 웹 개발]
description: TypeScript의 컴파일 타임 한계를 보완하는 Zod 스키마 라이브러리로 런타임에서도 타입 안전성을 확보하는 방법을 소개합니다.
---

TypeScript를 사용하면 컴파일 시점에 타입 오류를 잡을 수 있습니다. 하지만 외부 API 응답, 사용자 입력, 환경 변수 등 **런타임에 들어오는 데이터**는 아무리 TypeScript를 써도 타입 안전성을 보장할 수 없습니다. `as unknown as MyType` 같은 타입 단언을 남발하고 있다면, 이미 위험 신호입니다. 이 문제를 해결해 주는 것이 바로 **Zod**입니다.

## Zod란 무엇인가

Zod는 TypeScript 우선으로 설계된 **스키마 선언 및 유효성 검증 라이브러리**입니다. 스키마를 한 번 선언하면, 그 스키마로부터 TypeScript 타입을 자동으로 추론해 줍니다. 즉, 타입 선언과 검증 로직을 별도로 관리할 필요가 없습니다.

```bash
npm install zod
```

### 기본 사용법

```typescript
import { z } from 'zod';

const UserSchema = z.object({
  id: z.number(),
  name: z.string().min(1),
  email: z.string().email(),
  age: z.number().min(0).max(120).optional(),
});

// 스키마에서 TypeScript 타입 자동 추론
type User = z.infer<typeof UserSchema>;

// 런타임 검증
const result = UserSchema.safeParse(apiResponse);
if (result.success) {
  console.log(result.data); // 타입이 보장된 데이터
} else {
  console.error(result.error.issues); // 구체적인 오류 메시지
}
```

`parse`와 `safeParse` 두 가지 방식을 제공합니다. `parse`는 검증 실패 시 예외를 던지고, `safeParse`는 성공 여부를 `success` 필드로 반환해 안전하게 처리할 수 있습니다.

---

## 핵심 스키마 타입

Zod는 JavaScript의 모든 기본 타입과 복합 타입을 지원합니다.

### 기본 타입

```typescript
z.string()
z.number()
z.boolean()
z.date()
z.undefined()
z.null()
z.any()
z.unknown()
```

### 문자열 검증 체이닝

```typescript
const PasswordSchema = z
  .string()
  .min(8, '비밀번호는 최소 8자 이상이어야 합니다')
  .max(100)
  .regex(/[A-Z]/, '대문자를 하나 이상 포함해야 합니다')
  .regex(/[0-9]/, '숫자를 하나 이상 포함해야 합니다');
```

### 배열과 열거형

```typescript
const TagsSchema = z.array(z.string()).min(1).max(10);

const RoleSchema = z.enum(['admin', 'editor', 'viewer']);
type Role = z.infer<typeof RoleSchema>; // "admin" | "editor" | "viewer"
```

### 유니온과 판별 유니온

```typescript
// 유니온 타입
const IdSchema = z.union([z.string(), z.number()]);

// 판별 유니온 (더 정확한 타입 추론)
const EventSchema = z.discriminatedUnion('type', [
  z.object({ type: z.literal('click'), x: z.number(), y: z.number() }),
  z.object({ type: z.literal('keydown'), key: z.string() }),
]);
```

---

## 실전 활용 패턴

### API 응답 검증

외부 API 응답을 그대로 신뢰하는 것은 위험합니다. Zod로 응답 형태를 검증하면 예상치 못한 데이터로 인한 런타임 오류를 방지할 수 있습니다.

```typescript
const PostSchema = z.object({
  id: z.number(),
  title: z.string(),
  body: z.string(),
  userId: z.number(),
});

const PostListSchema = z.array(PostSchema);

async function fetchPosts() {
  const res = await fetch('https://jsonplaceholder.typicode.com/posts');
  const data = await res.json();

  const result = PostListSchema.safeParse(data);
  if (!result.success) {
    throw new Error(`API 응답 형식 오류: ${result.error.message}`);
  }
  return result.data; // Post[] 타입이 보장됨
}
```

### 환경 변수 검증

서버 시작 시점에 환경 변수를 검증하면, 설정 누락으로 인한 오류를 조기에 발견할 수 있습니다.

```typescript
const EnvSchema = z.object({
  DATABASE_URL: z.string().url(),
  PORT: z.string().transform(Number).pipe(z.number().int().positive()),
  NODE_ENV: z.enum(['development', 'production', 'test']),
  JWT_SECRET: z.string().min(32),
});

// 앱 초기화 시 한 번만 실행
export const env = EnvSchema.parse(process.env);
```

### 폼 입력 검증

React Hook Form 같은 폼 라이브러리와도 쉽게 연동할 수 있습니다.

```typescript
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';

const SignupSchema = z
  .object({
    email: z.string().email('올바른 이메일을 입력하세요'),
    password: z.string().min(8, '비밀번호는 최소 8자 이상이어야 합니다'),
    confirmPassword: z.string(),
  })
  .refine((data) => data.password === data.confirmPassword, {
    message: '비밀번호가 일치하지 않습니다',
    path: ['confirmPassword'],
  });

type SignupForm = z.infer<typeof SignupSchema>;

function SignupPage() {
  const { register, handleSubmit, formState: { errors } } = useForm<SignupForm>({
    resolver: zodResolver(SignupSchema),
  });

  // ...
}
```

---

## 고급 기능

### transform — 데이터 변환

검증과 동시에 데이터를 변환할 수 있습니다.

```typescript
const DateStringSchema = z
  .string()
  .datetime()
  .transform((str) => new Date(str));

type DateResult = z.infer<typeof DateStringSchema>; // Date 타입으로 추론
```

### 스키마 재사용과 확장

```typescript
const BaseEntitySchema = z.object({
  id: z.string().uuid(),
  createdAt: z.string().datetime(),
  updatedAt: z.string().datetime(),
});

const ProductSchema = BaseEntitySchema.extend({
  name: z.string(),
  price: z.number().positive(),
  category: z.enum(['electronics', 'clothing', 'food']),
});
```

### .superRefine — 복잡한 교차 필드 검증

```typescript
const BookingSchema = z
  .object({
    checkIn: z.date(),
    checkOut: z.date(),
  })
  .superRefine(({ checkIn, checkOut }, ctx) => {
    if (checkOut <= checkIn) {
      ctx.addIssue({
        code: z.ZodIssueCode.custom,
        message: '체크아웃 날짜는 체크인 날짜 이후여야 합니다',
        path: ['checkOut'],
      });
    }
  });
```

---

## 왜 Zod인가 — 대안과 비교

| 라이브러리 | TypeScript 타입 추론 | 번들 크기 | 에코시스템 |
|---|---|---|---|
| **Zod** | 완벽 지원 | ~13KB | 매우 풍부 |
| Joi | 부분 지원 | ~44KB | 성숙 |
| Yup | 부분 지원 | ~19KB | 풍부 |
| Valibot | 완벽 지원 | ~1KB | 성장 중 |

Zod의 가장 큰 장점은 **스키마 → 타입 자동 추론**입니다. 타입과 검증 로직을 한 곳에서 관리해 유지보수 비용을 크게 줄여 줍니다.

---

## 정리

- TypeScript는 컴파일 타임 타입 안전성을 제공하지만, 런타임 데이터는 보장하지 못합니다.
- Zod는 스키마로부터 TypeScript 타입을 자동으로 추론해 **한 번의 선언으로 두 가지 역할**을 수행합니다.
- API 응답, 환경 변수, 폼 입력 등 외부에서 들어오는 모든 데이터에 적용하면 런타임 오류를 대폭 줄일 수 있습니다.
- React Hook Form, tRPC, Next.js 등 현대적인 도구들과 긴밀하게 통합되어 있어 현업 프로젝트에 바로 도입하기 쉽습니다.

TypeScript 프로젝트에서 `as` 타입 단언이나 `any` 타입이 자주 등장한다면, Zod 도입을 진지하게 고려해 보세요. 런타임의 불확실성을 제거하면 코드에 대한 신뢰도가 한 단계 올라갑니다.
