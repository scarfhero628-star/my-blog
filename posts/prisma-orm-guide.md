---
title: Prisma ORM 완전 가이드 — 타입 안전한 데이터베이스 접근으로 백엔드 개발을 혁신하는 법
date: 2026-12-11
tags: [Prisma, ORM, TypeScript, 데이터베이스, 백엔드]
description: Prisma의 스키마 중심 설계와 자동 생성 타입으로 데이터베이스 쿼리를 안전하고 직관적으로 작성하는 실전 방법을 소개합니다.
---

## Prisma란 무엇인가?

Prisma는 Node.js와 TypeScript 환경을 위한 차세대 ORM(Object-Relational Mapping)입니다. 기존 ORM과 달리 **스키마 파일**을 단일 진실 공급원(Single Source of Truth)으로 삼아 데이터베이스 구조, 마이그레이션, 타입을 한 곳에서 관리합니다.

Prisma를 사용하면 다음과 같은 이점을 누릴 수 있습니다.

- **완전한 타입 안전성**: 쿼리 결과가 자동으로 TypeScript 타입으로 추론됩니다.
- **자동 완성 지원**: 에디터에서 모델 필드와 관계를 자동 완성으로 탐색할 수 있습니다.
- **직관적인 쿼리 API**: 복잡한 JOIN 없이 관계형 데이터를 간결하게 조회합니다.
- **마이그레이션 자동화**: 스키마 변경을 감지해 SQL 마이그레이션 파일을 자동 생성합니다.

---

## Prisma의 세 가지 핵심 구성 요소

Prisma는 크게 세 가지 도구로 이루어져 있습니다.

### 1. Prisma Schema

모든 것의 시작점입니다. `schema.prisma` 파일에 데이터 모델을 선언형으로 정의합니다.

```prisma
// schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id        Int      @id @default(autoincrement())
  email     String   @unique
  name      String?
  posts     Post[]
  createdAt DateTime @default(now())
}

model Post {
  id        Int      @id @default(autoincrement())
  title     String
  content   String?
  published Boolean  @default(false)
  author    User     @relation(fields: [authorId], references: [id])
  authorId  Int
  createdAt DateTime @default(now())
}
```

### 2. Prisma Migrate

스키마 변경 사항을 SQL 마이그레이션으로 변환합니다.

```bash
# 개발 환경: 마이그레이션 생성 및 적용
npx prisma migrate dev --name add-user-model

# 프로덕션 환경: 대기 중인 마이그레이션 적용
npx prisma migrate deploy
```

### 3. Prisma Client

스키마로부터 자동 생성되는 타입 안전 쿼리 클라이언트입니다.

```bash
npx prisma generate
```

---

## 설치와 초기 설정

### 패키지 설치

```bash
npm install prisma @prisma/client
npx prisma init
```

`prisma init` 명령어는 프로젝트 루트에 `prisma/schema.prisma`와 `.env` 파일을 생성합니다. `.env`에 데이터베이스 연결 URL을 설정합니다.

```env
DATABASE_URL="postgresql://user:password@localhost:5432/mydb"
```

### Prisma Client 초기화

애플리케이션 전체에서 하나의 클라이언트 인스턴스를 재사용하는 것이 좋습니다.

```typescript
// lib/prisma.ts
import { PrismaClient } from '@prisma/client'

const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined
}

export const prisma =
  globalForPrisma.prisma ??
  new PrismaClient({
    log: ['query'],
  })

if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = prisma
```

---

## 핵심 CRUD 쿼리 패턴

### 데이터 생성 (Create)

```typescript
// 단일 레코드 생성
const user = await prisma.user.create({
  data: {
    email: 'alice@example.com',
    name: 'Alice',
  },
})

// 관계 데이터와 함께 생성 (Nested Write)
const userWithPost = await prisma.user.create({
  data: {
    email: 'bob@example.com',
    name: 'Bob',
    posts: {
      create: [
        { title: '첫 번째 포스트', content: 'Prisma는 정말 편리합니다.' },
      ],
    },
  },
  include: { posts: true },
})
```

### 데이터 조회 (Read)

```typescript
// 단일 레코드 조회
const user = await prisma.user.findUnique({
  where: { email: 'alice@example.com' },
})

// 관계 포함 조회 (JOIN 불필요)
const userWithPosts = await prisma.user.findUnique({
  where: { id: 1 },
  include: {
    posts: {
      where: { published: true },
      orderBy: { createdAt: 'desc' },
    },
  },
})

// 필드 선택 (select)
const users = await prisma.user.findMany({
  select: {
    id: true,
    name: true,
    _count: { select: { posts: true } },
  },
  where: { posts: { some: { published: true } } },
})
```

### 데이터 수정 (Update)

```typescript
// 단일 레코드 업데이트
const updated = await prisma.post.update({
  where: { id: 1 },
  data: { published: true },
})

// 조건부 업데이트 (upsert)
const upserted = await prisma.user.upsert({
  where: { email: 'carol@example.com' },
  update: { name: 'Carol Updated' },
  create: { email: 'carol@example.com', name: 'Carol' },
})
```

### 데이터 삭제 (Delete)

```typescript
// 단일 레코드 삭제
await prisma.post.delete({ where: { id: 1 } })

// 조건부 일괄 삭제
const { count } = await prisma.post.deleteMany({
  where: { published: false },
})
```

---

## 고급 기능: 트랜잭션과 집계

### 트랜잭션

여러 쿼리를 원자적으로 실행할 때 사용합니다. 하나라도 실패하면 모두 롤백됩니다.

```typescript
const [newUser, deletedPost] = await prisma.$transaction([
  prisma.user.create({ data: { email: 'dave@example.com', name: 'Dave' } }),
  prisma.post.delete({ where: { id: 5 } }),
])

// 인터랙티브 트랜잭션 (더 복잡한 로직)
await prisma.$transaction(async (tx) => {
  const sender = await tx.user.update({
    where: { id: 1 },
    data: { balance: { decrement: 100 } },
  })
  if (sender.balance < 0) throw new Error('잔액 부족')
  await tx.user.update({
    where: { id: 2 },
    data: { balance: { increment: 100 } },
  })
})
```

### 집계 쿼리

```typescript
// 집계 함수
const stats = await prisma.post.aggregate({
  _count: { id: true },
  _avg: { views: true },
  where: { published: true },
})

// 그룹화
const grouped = await prisma.post.groupBy({
  by: ['authorId'],
  _count: { id: true },
  orderBy: { _count: { id: 'desc' } },
})
```

---

## Prisma와 Next.js 연동 실전 예시

Next.js App Router에서 Prisma를 사용하는 패턴입니다.

```typescript
// app/users/page.tsx (Server Component)
import { prisma } from '@/lib/prisma'

export default async function UsersPage() {
  const users = await prisma.user.findMany({
    include: { _count: { select: { posts: true } } },
    orderBy: { createdAt: 'desc' },
  })

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>
          {user.name} — 포스트 {user._count.posts}개
        </li>
      ))}
    </ul>
  )
}
```

```typescript
// app/api/posts/route.ts (Route Handler)
import { prisma } from '@/lib/prisma'
import { NextResponse } from 'next/server'

export async function POST(request: Request) {
  const body = await request.json()
  const post = await prisma.post.create({
    data: {
      title: body.title,
      content: body.content,
      authorId: body.authorId,
    },
  })
  return NextResponse.json(post, { status: 201 })
}
```

---

## 자주 묻는 질문

### Q. Prisma와 TypeORM의 차이는?

TypeORM은 클래스 데코레이터 방식으로 모델을 정의하며 Active Record 패턴을 지원합니다. Prisma는 스키마 파일 중심의 Data Mapper 접근 방식으로, 자동 생성 타입과 직관적인 쿼리 API가 강점입니다. TypeScript 프로젝트라면 Prisma의 타입 안전성이 더 뛰어납니다.

### Q. 대용량 데이터 처리 시 주의할 점은?

`findMany` 사용 시 반드시 `take`(limit)와 `skip`(offset) 또는 커서 기반 페이지네이션을 적용하세요. 수만 건 이상의 데이터를 한 번에 가져오면 메모리 문제가 발생할 수 있습니다.

```typescript
// 커서 기반 페이지네이션
const posts = await prisma.post.findMany({
  take: 20,
  skip: cursor ? 1 : 0,
  cursor: cursor ? { id: cursor } : undefined,
  orderBy: { id: 'asc' },
})
```

---

## 마치며

Prisma는 TypeScript 생태계에서 데이터베이스를 다루는 가장 현대적인 방법 중 하나입니다. 스키마를 중심으로 타입, 마이그레이션, 쿼리가 일관성 있게 연결되어 있어 팀 전체가 데이터베이스 구조를 명확하게 공유할 수 있습니다.

처음에는 스키마 문법이 낯설 수 있지만, 한 번 익숙해지면 SQL을 직접 작성하는 것보다 훨씬 빠르고 안전하게 개발할 수 있습니다. 특히 Next.js, tRPC, Zod와 함께 사용할 때 타입 안전성이 엔드투엔드로 연결되는 경험은 개발 생산성을 크게 높여줍니다.
