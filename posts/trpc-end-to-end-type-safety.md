---
title: tRPC 완전 가이드 — 코드 생성 없이 풀스택 타입 안전성을 구현하는 법
date: 2026-12-06
tags: [tRPC, TypeScript, API, Next.js, 풀스택]
description: tRPC로 클라이언트와 서버 사이의 타입을 자동으로 공유해 런타임 오류 없는 풀스택 TypeScript 개발을 실현하는 방법을 소개합니다.
---

## tRPC란 무엇인가?

REST API나 GraphQL을 사용할 때 가장 번거로운 작업 중 하나는 **API 스펙의 타입을 클라이언트와 서버 양쪽에서 동기화**하는 것입니다. 서버에서 응답 형태를 바꾸면 클라이언트 코드가 조용히 망가지고, 이를 런타임에 가서야 발견하는 경우가 많습니다.

**tRPC(TypeScript Remote Procedure Call)** 는 이 문제를 근본적으로 해결합니다. API 스키마 파일이나 코드 생성 단계 없이, TypeScript의 타입 추론 기능만을 활용해 서버의 타입 정보를 클라이언트에서 그대로 사용할 수 있게 해줍니다.

```
서버에서 타입을 정의하면 → 클라이언트가 자동으로 추론
```

tRPC는 특히 Next.js, SvelteKit 같은 풀스택 프레임워크와 궁합이 좋으며, 별도의 API 문서 없이도 자동완성과 타입 검사가 동작합니다.

---

## 왜 tRPC를 선택해야 할까?

### REST API의 한계

```typescript
// 서버 (Express)
app.get('/user/:id', (req, res) => {
  res.json({ id: req.params.id, name: 'Alice', age: 30 });
});

// 클라이언트 — 타입이 없어서 any가 됨
const user = await fetch('/user/1').then(r => r.json());
console.log(user.nmae); // 오타인데 오류가 없음
```

REST에서는 클라이언트가 응답 타입을 직접 선언해야 하고, 서버와 불일치가 생겨도 컴파일 단계에서 잡을 수 없습니다.

### tRPC의 해법

```typescript
// 서버 router 정의
const appRouter = router({
  getUser: publicProcedure
    .input(z.object({ id: z.string() }))
    .query(({ input }) => {
      return { id: input.id, name: 'Alice', age: 30 };
    }),
});

// 클라이언트 — 타입이 자동으로 추론됨
const user = await trpc.getUser.query({ id: '1' });
console.log(user.nmae); // TS 오류: 'nmae' 프로퍼티가 없음
```

서버의 반환 타입이 클라이언트까지 자동으로 흘러내려옵니다.

---

## tRPC 핵심 개념

### 1. Router — API 엔드포인트 모음

`router()` 함수로 여러 프로시저를 하나의 라우터로 묶습니다.

```typescript
import { initTRPC } from '@trpc/server';
import { z } from 'zod';

const t = initTRPC.create();
const router = t.router;
const publicProcedure = t.procedure;

export const appRouter = router({
  hello: publicProcedure
    .input(z.object({ name: z.string() }))
    .query(({ input }) => {
      return `안녕하세요, ${input.name}님!`;
    }),

  createPost: publicProcedure
    .input(z.object({ title: z.string(), content: z.string() }))
    .mutation(({ input }) => {
      // DB 저장 로직
      return { id: '123', ...input };
    }),
});

export type AppRouter = typeof appRouter;
```

### 2. Query와 Mutation

| 종류 | 목적 | HTTP 유사 |
|------|------|-----------|
| `query` | 데이터 조회 | GET |
| `mutation` | 데이터 변경 | POST/PUT/DELETE |
| `subscription` | 실시간 구독 | WebSocket |

### 3. Input Validation — Zod 연동

tRPC는 Zod와 완벽하게 통합되어 입력값을 자동으로 검증합니다.

```typescript
const createUserProcedure = publicProcedure
  .input(z.object({
    email: z.string().email('유효한 이메일을 입력하세요'),
    age: z.number().min(14, '14세 이상이어야 합니다'),
  }))
  .mutation(({ input }) => {
    // input.email, input.age 모두 타입이 보장됨
    return createUser(input);
  });
```

### 4. Middleware — 인증/로깅 처리

```typescript
const isAuthed = t.middleware(({ ctx, next }) => {
  if (!ctx.user) throw new TRPCError({ code: 'UNAUTHORIZED' });
  return next({ ctx: { user: ctx.user } });
});

const protectedProcedure = t.procedure.use(isAuthed);

export const postRouter = router({
  deletePost: protectedProcedure
    .input(z.object({ id: z.string() }))
    .mutation(({ ctx, input }) => {
      // ctx.user가 항상 존재함이 보장됨
      return deletePost(input.id, ctx.user.id);
    }),
});
```

---

## Next.js에서 tRPC 설정하기

### 패키지 설치

```bash
npm install @trpc/server @trpc/client @trpc/react-query @tanstack/react-query zod
```

### 서버 설정 (`src/server/trpc.ts`)

```typescript
import { initTRPC, TRPCError } from '@trpc/server';
import { type CreateNextContextOptions } from '@trpc/server/adapters/next';

export const createTRPCContext = (opts: CreateNextContextOptions) => {
  const { req } = opts;
  const session = getSession(req); // 세션 추출
  return { session };
};

const t = initTRPC.context<typeof createTRPCContext>().create();

export const router = t.router;
export const publicProcedure = t.procedure;
export const protectedProcedure = t.procedure.use(({ ctx, next }) => {
  if (!ctx.session) throw new TRPCError({ code: 'UNAUTHORIZED' });
  return next({ ctx: { session: ctx.session } });
});
```

### API 핸들러 (`src/pages/api/trpc/[trpc].ts`)

```typescript
import { createNextApiHandler } from '@trpc/server/adapters/next';
import { appRouter } from '~/server/routers/_app';
import { createTRPCContext } from '~/server/trpc';

export default createNextApiHandler({
  router: appRouter,
  createContext: createTRPCContext,
});
```

### 클라이언트 설정 (`src/utils/trpc.ts`)

```typescript
import { createTRPCReact } from '@trpc/react-query';
import type { AppRouter } from '~/server/routers/_app';

export const trpc = createTRPCReact<AppRouter>();
```

### React 컴포넌트에서 사용

```typescript
export default function PostList() {
  const { data: posts, isLoading } = trpc.post.list.useQuery();
  const createPost = trpc.post.create.useMutation({
    onSuccess: () => utils.post.list.invalidate(),
  });

  if (isLoading) return <div>로딩 중...</div>;

  return (
    <ul>
      {posts?.map(post => (
        <li key={post.id}>{post.title}</li>
      ))}
    </ul>
  );
}
```

---

## tRPC의 장단점

### 장점

- **제로 코드 생성**: 스키마 파일이나 빌드 단계 없이 타입이 자동 공유됩니다.
- **뛰어난 DX**: 자동완성, 타입 오류, 리팩토링이 서버-클라이언트 경계를 넘어 동작합니다.
- **React Query 통합**: 캐싱, 낙관적 업데이트, 재검증을 그대로 활용할 수 있습니다.
- **경량**: REST나 GraphQL 대비 보일러플레이트가 훨씬 적습니다.

### 단점

- **TypeScript 전용**: JavaScript 프로젝트에서는 사용할 수 없습니다.
- **단일 저장소 최적**: 클라이언트와 서버가 같은 저장소에 있어야 타입을 공유하기 쉽습니다.
- **외부 클라이언트 지원 부족**: 모바일 앱이나 서드파티 클라이언트가 많다면 OpenAPI가 더 적합합니다.

---

## tRPC vs GraphQL — 언제 무엇을 쓸까?

| 기준 | tRPC | GraphQL |
|------|------|---------|
| 풀스택 TypeScript | 최적 | 가능하지만 설정 복잡 |
| 외부 클라이언트 | 불편 | 적합 |
| 팀 규모 | 소·중규모 | 중·대규모 |
| 학습 곡선 | 낮음 | 높음 |
| 유연성 | 중간 | 매우 높음 |

---

## 마치며

tRPC는 TypeScript 풀스택 프로젝트에서 **API 타입 불일치로 인한 런타임 오류를 근본적으로 없애주는** 강력한 도구입니다. Next.js나 SvelteKit 기반의 중소 규모 프로젝트라면 REST API 대신 tRPC를 적극적으로 고려해 볼 만합니다.

서버의 변경이 클라이언트 오류로 즉시 연결되는 경험은, 한 번 익숙해지면 다시 돌아가기 힘든 개발 경험을 선사합니다.
