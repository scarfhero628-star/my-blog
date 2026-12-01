---
title: 도메인 주도 설계(DDD) 완전 가이드 — 비즈니스와 코드를 연결하는 소프트웨어 설계 철학
date: 2026-12-01
tags: [DDD, 도메인 주도 설계, 소프트웨어 설계, 아키텍처, 백엔드]
description: 복잡한 비즈니스 로직을 도메인 모델 중심으로 설계해 유지보수하기 쉬운 소프트웨어를 만드는 도메인 주도 설계(DDD)의 핵심 개념과 실전 활용법을 소개합니다.
---

복잡한 비즈니스 시스템을 개발하다 보면 코드가 점점 뒤엉키고, 새로운 기능을 추가할 때마다 사이드 이펙트가 발생하는 경험을 하게 됩니다. **도메인 주도 설계(Domain Driven Design, DDD)**는 이 문제를 해결하기 위한 소프트웨어 설계 철학으로, 비즈니스 도메인을 중심에 놓고 코드를 구조화합니다.

에릭 에반스(Eric Evans)가 2003년 저서 *Domain-Driven Design: Tackling Complexity in the Heart of Software*에서 체계화한 DDD는 복잡도가 높은 엔터프라이즈 소프트웨어 개발에서 특히 빛을 발합니다.

## DDD란 무엇인가?

DDD의 핵심 아이디어는 간단합니다. **소프트웨어는 비즈니스 도메인을 반영해야 한다.** 개발자는 비즈니스 전문가(도메인 전문가)와 긴밀하게 협력하고, 그들의 언어와 개념을 코드에 그대로 녹여내야 합니다.

DDD는 크게 두 가지 측면으로 나뉩니다.

- **전략적 설계(Strategic Design)**: 큰 그림에서 시스템을 어떻게 나눌지 결정
- **전술적 설계(Tactical Design)**: 각 도메인 내부를 어떻게 구현할지 결정

## 핵심 개념 1 — 유비쿼터스 언어 (Ubiquitous Language)

DDD에서 가장 중요한 개념 중 하나입니다. **팀 전체(개발자, 기획자, 도메인 전문가)가 같은 용어를 사용하는 것**을 의미합니다.

예를 들어, 쇼핑몰 시스템을 개발할 때 도메인 전문가는 "주문이 결제되었다"고 말하는데, 개발자가 코드에 `updateStatus("PAID")`라고 작성한다면 소통에 간극이 생깁니다. DDD에서는 코드도 `order.confirmPayment()`처럼 도메인 언어를 그대로 반영합니다.

```typescript
// 나쁜 예 — 기술적 용어가 도메인 언어를 가림
order.setStatus("PAID");
order.updateTimestamp(new Date());

// 좋은 예 — 유비쿼터스 언어 반영
order.confirmPayment(paidAt);
```

## 핵심 개념 2 — 바운디드 컨텍스트 (Bounded Context)

**바운디드 컨텍스트는 도메인 모델이 유효한 경계를 명시적으로 정의하는 것**입니다. 큰 시스템에서 같은 단어가 다른 의미로 사용될 수 있습니다.

예를 들어, "고객(Customer)"이라는 개념은 컨텍스트마다 다릅니다.

- **판매 컨텍스트**: 구매 이력, 등급이 중요
- **배송 컨텍스트**: 배송지 주소, 연락처가 중요
- **지원 컨텍스트**: 문의 이력, 담당자가 중요

하나의 거대한 Customer 모델을 만드는 대신 각 컨텍스트에 최적화된 모델을 따로 갖는 것이 DDD의 접근 방식입니다. 마이크로서비스 아키텍처에서 각 서비스는 자연스럽게 하나의 바운디드 컨텍스트에 대응하는 경우가 많습니다.

## 핵심 개념 3 — 전술적 설계 패턴

바운디드 컨텍스트 내부는 다음 빌딩 블록으로 구성됩니다.

### 엔티티 (Entity)

**고유 식별자(ID)로 구분되는 도메인 객체**입니다. ID가 같으면 속성이 달라도 같은 엔티티로 취급합니다.

```typescript
class Order {
  constructor(
    private readonly id: OrderId,
    private customerId: CustomerId,
    private items: OrderItem[],
    private status: OrderStatus
  ) {}

  confirmPayment(paidAt: Date): void {
    if (this.status !== OrderStatus.PENDING) {
      throw new Error('결제 대기 상태의 주문만 결제를 확인할 수 있습니다.');
    }
    this.status = OrderStatus.PAID;
    this.paidAt = paidAt;
  }
}
```

### 값 객체 (Value Object)

**속성의 조합으로 동일성을 판단하는 불변 객체**입니다. ID가 없으며, 값이 같으면 같은 객체로 취급합니다.

```typescript
class Money {
  constructor(
    private readonly amount: number,
    private readonly currency: string
  ) {
    if (amount < 0) throw new Error('금액은 0 이상이어야 합니다.');
  }

  add(other: Money): Money {
    if (this.currency !== other.currency) {
      throw new Error('다른 통화는 더할 수 없습니다.');
    }
    return new Money(this.amount + other.amount, this.currency);
  }

  equals(other: Money): boolean {
    return this.amount === other.amount && this.currency === other.currency;
  }
}
```

값 객체는 불변(immutable)이므로 `add()`처럼 새 인스턴스를 반환합니다. 이를 통해 사이드 이펙트 없는 안전한 연산이 가능합니다.

### 애그리게이트 (Aggregate)

**엔티티와 값 객체의 클러스터로, 하나의 일관성 단위로 취급되는 묶음**입니다. 외부에서 내부 객체에 직접 접근하는 대신 **루트 엔티티(Aggregate Root)**를 통해서만 접근합니다.

```typescript
class Order {  // Aggregate Root
  private items: OrderItem[] = [];

  addItem(productId: ProductId, price: Money, quantity: number): void {
    const item = new OrderItem(productId, price, quantity);
    this.items.push(item);
  }

  getTotalPrice(): Money {
    return this.items.reduce(
      (sum, item) => sum.add(item.getSubtotal()),
      Money.zero('KRW')
    );
  }
}
```

애그리게이트 경계 내의 불변 조건(invariant)은 항상 루트를 통해 보장됩니다. 예를 들어, `Order`의 아이템 수 제한이나 최소 금액 규칙 등은 `Order` 엔티티 내부에서만 관리됩니다.

### 도메인 이벤트 (Domain Event)

**도메인 내에서 발생한 중요한 사건을 표현하는 객체**입니다. 과거 시제로 명명하며, 시스템의 다른 부분에서 이를 구독해 반응할 수 있습니다.

```typescript
class OrderPaid {
  constructor(
    public readonly orderId: string,
    public readonly customerId: string,
    public readonly totalAmount: Money,
    public readonly occurredAt: Date
  ) {}
}

class Order {
  private domainEvents: object[] = [];

  confirmPayment(paidAt: Date): void {
    if (this.status !== OrderStatus.PENDING) {
      throw new Error('결제 대기 상태의 주문만 결제를 확인할 수 있습니다.');
    }
    this.status = OrderStatus.PAID;
    this.domainEvents.push(
      new OrderPaid(this.id, this.customerId, this.getTotalPrice(), paidAt)
    );
  }

  pullDomainEvents(): object[] {
    const events = [...this.domainEvents];
    this.domainEvents = [];
    return events;
  }
}
```

도메인 이벤트는 CQRS, 이벤트 소싱 패턴과 자연스럽게 연결됩니다.

## 레이어드 아키텍처와 DDD

DDD는 흔히 다음 계층 구조와 함께 사용됩니다.

```
┌─────────────────────────┐
│  Presentation Layer     │  Controller, REST API, GraphQL
├─────────────────────────┤
│  Application Layer      │  UseCase, ApplicationService
├─────────────────────────┤
│  Domain Layer           │  Entity, ValueObject, DomainService
├─────────────────────────┤
│  Infrastructure Layer   │  Repository 구현체, DB, 외부 API
└─────────────────────────┘
```

**도메인 계층은 인프라에 의존하지 않습니다.** 도메인 계층이 Repository 인터페이스를 정의하고, 인프라 계층이 그것을 구현합니다. 이것이 클린 아키텍처와 DDD가 잘 어울리는 이유입니다.

```typescript
// 도메인 계층 — 인터페이스만 정의
interface OrderRepository {
  findById(id: OrderId): Promise<Order | null>;
  save(order: Order): Promise<void>;
}

// 인프라 계층 — 실제 구현
class PostgresOrderRepository implements OrderRepository {
  async findById(id: OrderId): Promise<Order | null> {
    const row = await this.db.query('SELECT * FROM orders WHERE id = $1', [id.value]);
    return row ? this.toDomain(row) : null;
  }
}
```

## DDD를 언제 사용해야 할까?

DDD가 항상 정답은 아닙니다. 적용하기 적합한 상황이 있습니다.

| 상황 | DDD 적합도 |
|------|-----------|
| 복잡한 비즈니스 로직 | ✅ 매우 적합 |
| 도메인 전문가와 협업 가능 | ✅ 매우 적합 |
| 장기 운영 대형 프로젝트 | ✅ 적합 |
| 단순 CRUD 애플리케이션 | ❌ 오버엔지니어링 |
| 빠른 프로토타이핑 | ❌ 너무 무거움 |

## 실전 적용 팁

DDD를 처음 도입할 때 주의할 점이 있습니다.

1. **완벽한 모델을 처음부터 만들려 하지 마세요.** 도메인 이해가 깊어질수록 모델도 발전합니다. 이를 "지속적인 리팩토링"이라고 부릅니다.
2. **이벤트 스토밍(Event Storming) 워크숍을 활용하세요.** 도메인 전문가와 개발자가 함께 도메인 이벤트를 포스트잇으로 붙이며 도메인을 탐색하는 방법입니다.
3. **작은 바운디드 컨텍스트에서 시작하세요.** 복잡도가 높은 핵심 도메인(Core Domain)부터 DDD를 적용하고 단순한 부분은 간단하게 유지하세요.
4. **기술적 완벽함보다 비즈니스 표현력을 우선하세요.** 코드는 비즈니스 의도를 명확히 드러내야 합니다.
5. **빈혈 도메인 모델(Anemic Domain Model)을 경계하세요.** 엔티티가 getter/setter만 가진 데이터 구조가 되지 않도록, 비즈니스 로직은 도메인 객체 안에 두세요.

## 마치며

DDD는 단순한 설계 패턴이 아니라 **비즈니스와 기술 사이의 간극을 줄이는 협업 방식**입니다. 처음에는 개념이 많아 복잡하게 느껴질 수 있지만, 복잡한 비즈니스 로직을 다루는 시스템에서 DDD를 제대로 적용하면 코드의 표현력과 유지보수성이 크게 향상됩니다.

다음 단계로는 에릭 에반스의 원서 *Domain-Driven Design*이나 번 버논(Vaughn Vernon)의 *Implementing Domain-Driven Design*을 추천합니다. CQRS와 이벤트 소싱을 함께 적용하면 DDD의 강점이 더욱 극대화되니, 이미 작성된 관련 포스트들도 함께 읽어보세요.
