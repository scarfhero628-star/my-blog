---
title: Vitest 완전 가이드 — Jest보다 빠른 차세대 JavaScript 단위 테스트 도구
date: 2026-12-02
tags: [Vitest, 단위 테스트, JavaScript, TypeScript, 테스팅]
description: Vite 기반의 차세대 테스트 프레임워크 Vitest로 빠르고 간결한 단위 테스트를 작성하는 방법을 소개합니다.
---

## Vitest란?

Vitest는 Vite 생태계 위에서 동작하는 차세대 JavaScript 테스트 프레임워크입니다. Jest와 호환되는 API를 제공하면서도 Vite의 HMR(Hot Module Replacement) 덕분에 훨씬 빠른 테스트 실행 속도를 자랑합니다. 2022년 등장 이후 채택률이 빠르게 높아져 이제는 Vite 기반 프로젝트의 사실상 표준 테스트 도구가 됐습니다.

### Jest와 비교했을 때 장점

| 항목 | Jest | Vitest |
|------|------|--------|
| 속도 | 느림 (Cold Start) | 빠름 (Vite 기반 HMR) |
| TypeScript 지원 | 별도 설정 필요 | 기본 지원 |
| ESM 지원 | 복잡한 설정 필요 | 기본 지원 |
| 설정 파일 | `jest.config.js` 별도 | `vite.config.ts`와 통합 |
| Watch 모드 | 느린 재시작 | 즉각적인 HMR |

TypeScript와 ESM(ES Modules)을 쓰는 현대적인 프로젝트라면 별도의 변환 설정 없이 바로 테스트를 작성할 수 있다는 점이 가장 큰 강점입니다.

## 설치 및 기본 설정

```bash
# npm
npm install -D vitest

# pnpm
pnpm add -D vitest
```

`vite.config.ts`에 테스트 설정을 추가합니다.

```typescript
// vite.config.ts
import { defineConfig } from 'vite'

export default defineConfig({
  test: {
    globals: true,        // describe, it, expect를 전역으로 사용
    environment: 'node',  // 브라우저 환경이면 'jsdom'
    coverage: {
      provider: 'v8',
      reporter: ['text', 'html'],
    },
  },
})
```

`package.json`에 스크립트를 추가합니다.

```json
{
  "scripts": {
    "test": "vitest",
    "test:run": "vitest run",
    "test:coverage": "vitest run --coverage"
  }
}
```

## 첫 번째 테스트 작성하기

간단한 유틸리티 함수를 예로 들겠습니다.

```typescript
// src/utils/math.ts
export function add(a: number, b: number): number {
  return a + b
}

export function divide(a: number, b: number): number {
  if (b === 0) throw new Error('0으로 나눌 수 없습니다')
  return a / b
}
```

테스트 파일은 `.test.ts` 또는 `.spec.ts` 확장자를 사용합니다.

```typescript
// src/utils/math.test.ts
import { describe, it, expect } from 'vitest'
import { add, divide } from './math'

describe('math 유틸리티', () => {
  it('두 수를 더한다', () => {
    expect(add(2, 3)).toBe(5)
  })

  it('0으로 나누면 에러를 던진다', () => {
    expect(() => divide(10, 0)).toThrow('0으로 나눌 수 없습니다')
  })

  it('나눗셈 결과가 정확하다', () => {
    expect(divide(10, 2)).toBe(5)
  })
})
```

### 자주 쓰는 매처(Matcher)

```typescript
// 값 비교
expect(value).toBe(5)            // 엄격한 동등성 (===)
expect(obj).toEqual({ a: 1 })    // 깊은 동등성
expect(value).not.toBe(null)     // 부정

// 타입 검사
expect(value).toBeTruthy()
expect(value).toBeFalsy()
expect(value).toBeNull()
expect(value).toBeUndefined()

// 숫자
expect(3.14).toBeCloseTo(3.1, 1)
expect(10).toBeGreaterThan(5)
expect(10).toBeLessThanOrEqual(10)

// 문자열
expect('hello world').toContain('hello')
expect('hello').toMatch(/^hell/)

// 배열
expect([1, 2, 3]).toHaveLength(3)
expect([1, 2, 3]).toContain(2)
expect([1, 2, 3]).toEqual(expect.arrayContaining([1, 3]))
```

## 모킹(Mocking)

외부 의존성을 테스트 환경에서 제어하기 위해 모킹을 사용합니다.

### vi.fn() — 함수 모킹

```typescript
import { it, expect, vi } from 'vitest'

it('콜백이 올바른 횟수로 호출된다', () => {
  const callback = vi.fn()

  [1, 2, 3].forEach(callback)

  expect(callback).toHaveBeenCalledTimes(3)
  expect(callback).toHaveBeenNthCalledWith(1, 1, 0, [1, 2, 3])
})

it('반환값을 직접 지정할 수 있다', () => {
  const mockFn = vi.fn().mockReturnValue(42)
  expect(mockFn()).toBe(42)
})
```

### vi.spyOn() — 메서드 감시

```typescript
import { it, expect, vi, afterEach } from 'vitest'

afterEach(() => {
  vi.restoreAllMocks()  // 각 테스트 후 원복
})

it('console.error를 감시한다', () => {
  const spy = vi.spyOn(console, 'error').mockImplementation(() => {})

  someCodeThatLogsError()

  expect(spy).toHaveBeenCalledOnce()
})
```

### vi.mock() — 모듈 모킹

```typescript
import { it, expect, vi } from 'vitest'
import { notifyUser } from './notification'
import { sendEmail } from './emailService'

vi.mock('./emailService', () => ({
  sendEmail: vi.fn().mockResolvedValue({ success: true }),
}))

it('사용자에게 알림 이메일을 보낸다', async () => {
  await notifyUser('user@example.com', 'Welcome!')

  expect(sendEmail).toHaveBeenCalledWith(
    'user@example.com',
    expect.stringContaining('Welcome!')
  )
})
```

## 비동기 테스트

```typescript
import { it, expect } from 'vitest'

// async/await 패턴
it('데이터를 비동기로 가져온다', async () => {
  const data = await fetchUserData(1)
  expect(data.id).toBe(1)
  expect(data.name).toBeTruthy()
})

// Promise 거부 테스트
it('인증 실패 시 에러를 던진다', async () => {
  await expect(login('wrong', 'pass')).rejects.toThrow('Invalid credentials')
})

// 타임아웃 설정 (기본값 5초, 세 번째 인자로 지정)
it('느린 외부 API를 테스트한다', async () => {
  const result = await callSlowExternalApi()
  expect(result).toBeDefined()
}, 10_000)
```

## React 컴포넌트 테스트

React 컴포넌트를 테스트하려면 `@testing-library/react`를 함께 사용합니다.

```bash
npm install -D @testing-library/react @testing-library/jest-dom jsdom
```

`vite.config.ts`에서 환경을 `jsdom`으로 변경하고 셋업 파일을 지정합니다.

```typescript
export default defineConfig({
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: ['./src/test/setup.ts'],
  },
})
```

```typescript
// src/test/setup.ts
import '@testing-library/jest-dom'
```

```typescript
// src/components/Counter.test.tsx
import { render, screen, fireEvent } from '@testing-library/react'
import { describe, it, expect } from 'vitest'
import { Counter } from './Counter'

describe('Counter 컴포넌트', () => {
  it('초기 카운트가 0이다', () => {
    render(<Counter />)
    expect(screen.getByText('0')).toBeInTheDocument()
  })

  it('증가 버튼을 클릭하면 카운트가 올라간다', () => {
    render(<Counter />)

    fireEvent.click(screen.getByRole('button', { name: '증가' }))

    expect(screen.getByText('1')).toBeInTheDocument()
  })

  it('감소 버튼을 클릭하면 카운트가 내려간다', () => {
    render(<Counter initialCount={5} />)

    fireEvent.click(screen.getByRole('button', { name: '감소' }))

    expect(screen.getByText('4')).toBeInTheDocument()
  })
})
```

## 코드 커버리지 확인

```bash
npm run test:coverage
```

실행하면 터미널에 커버리지 리포트가 출력되고, `coverage/` 폴더에 HTML 리포트가 생성됩니다.

CI에서 커버리지 임계값을 강제하려면 `vite.config.ts`에 설정을 추가합니다.

```typescript
export default defineConfig({
  test: {
    coverage: {
      provider: 'v8',
      thresholds: {
        lines: 80,
        functions: 80,
        branches: 70,
        statements: 80,
      },
    },
  },
})
```

임계값 미달 시 테스트 커맨드가 실패하므로 GitHub Actions 같은 CI 파이프라인에서 품질 게이트로 활용할 수 있습니다.

## 베스트 프랙티스

### 1. AAA 패턴으로 테스트 구조화하기

테스트를 **Arrange(준비)**, **Act(실행)**, **Assert(검증)** 세 단계로 명확하게 나눕니다.

```typescript
it('할인 금액이 올바르게 계산된다', () => {
  // Arrange
  const price = 10_000
  const discountRate = 0.2

  // Act
  const result = applyDiscount(price, discountRate)

  // Assert
  expect(result).toBe(8_000)
})
```

### 2. 테스트 설명은 행동 중심으로

```typescript
// ❌ 나쁜 예 — 무엇을 테스트하는지 불분명
it('addItem 함수', () => { ... })

// ✅ 좋은 예 — 어떤 상황에서 무슨 일이 일어나는지 명확
it('장바구니에 동일 상품을 추가하면 수량이 증가한다', () => { ... })
```

### 3. 한 테스트에 하나의 관심사

여러 동작을 하나의 테스트에 넣으면 실패 원인을 찾기 어렵습니다. 각 동작마다 별도의 테스트를 작성하세요. 테스트 이름만 읽어도 무엇이 깨졌는지 알 수 있어야 합니다.

### 4. 테스트 격리 유지

`beforeEach`와 `afterEach`로 테스트 간 상태를 초기화해 각 테스트가 독립적으로 실행되도록 합니다.

```typescript
let db: TestDatabase

beforeEach(async () => {
  db = await createTestDatabase()
  await db.seed()
})

afterEach(async () => {
  await db.clear()
  await db.close()
})
```

### 5. 구현이 아닌 동작을 테스트하기

내부 구현 세부 사항이 아닌 사용자 관점의 동작과 결과를 테스트하세요. 내부 구현이 변경돼도 테스트가 그대로 통과해야 좋은 테스트입니다.

## 마치며

Vitest는 빠른 속도, TypeScript 기본 지원, Jest 호환 API라는 세 가지 강점으로 현대적인 JavaScript/TypeScript 프로젝트의 최적 단위 테스트 도구입니다. 기존 Jest 프로젝트에서도 마이그레이션이 간단하니, 새 프로젝트라면 처음부터 Vitest를 선택하는 것을 적극 권장합니다. 꾸준히 단위 테스트를 작성하다 보면 코드의 신뢰도가 높아지고, 리팩토링할 때 든든한 안전망이 생기는 것을 실감하게 될 것입니다.
