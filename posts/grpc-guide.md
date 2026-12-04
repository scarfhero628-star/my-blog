---
title: gRPC 완전 가이드 — REST를 넘어 고성능 서비스 간 통신 구현하기
date: 2026-12-04
tags: [gRPC, Protobuf, API, 백엔드, 마이크로서비스]
description: Protocol Buffers와 HTTP/2 기반의 고성능 RPC 프레임워크 gRPC의 핵심 개념과 실전 활용법을 소개합니다.
---

마이크로서비스 아키텍처가 확산되면서 서비스 간 통신 방식에 대한 고민이 깊어지고 있습니다. REST API는 직관적이고 범용적이지만, 수백 개의 서비스가 초당 수천 번 통신하는 환경에서는 성능 한계가 드러납니다. **gRPC**는 바로 이 문제를 해결하기 위해 Google이 오픈소스로 공개한 고성능 RPC(Remote Procedure Call) 프레임워크입니다.

## gRPC란 무엇인가

gRPC는 HTTP/2를 전송 프로토콜로 사용하고, **Protocol Buffers(Protobuf)** 를 인터페이스 정의 언어(IDL) 및 메시지 직렬화 포맷으로 사용합니다. 2015년 Google이 내부 시스템에서 사용하던 Stubby 프레임워크를 오픈소스화한 것이 시작입니다.

핵심 특징은 다음과 같습니다.

- **HTTP/2 기반**: 헤더 압축, 멀티플렉싱, 양방향 스트리밍을 기본 지원
- **Protobuf 직렬화**: JSON보다 작은 페이로드, 빠른 직렬화/역직렬화 속도
- **강타입 계약**: `.proto` 파일로 API 스키마를 명확히 정의
- **다언어 지원**: Go, Java, Python, Node.js, C++, Ruby 등 주요 언어 코드 자동 생성

## REST vs gRPC 비교

| 항목 | REST | gRPC |
|---|---|---|
| 프로토콜 | HTTP/1.1 | HTTP/2 |
| 데이터 포맷 | JSON (텍스트) | Protobuf (바이너리) |
| 스키마 정의 | 선택적 (OpenAPI) | 필수 (.proto) |
| 스트리밍 | 제한적 | 네이티브 지원 |
| 브라우저 지원 | 완벽 | 제한적 (gRPC-Web 필요) |
| 사람이 읽을 수 있음 | 쉬움 | 어려움 (바이너리) |

REST는 외부 공개 API나 브라우저 클라이언트와의 통신에 적합하고, gRPC는 서비스 내부 통신이나 성능이 중요한 백엔드 간 통신에 적합합니다.

## Protocol Buffers 이해하기

gRPC의 핵심은 `.proto` 파일입니다. 여기에 메시지 구조와 서비스 인터페이스를 정의하면, 프로토콜 컴파일러(`protoc`)가 대상 언어의 클라이언트/서버 코드를 자동으로 생성해 줍니다.

```protobuf
syntax = "proto3";

package user;

// 메시지 정의
message User {
  int32 id = 1;
  string name = 2;
  string email = 3;
}

message GetUserRequest {
  int32 id = 1;
}

message ListUsersRequest {
  int32 page = 1;
  int32 page_size = 2;
}

message ListUsersResponse {
  repeated User users = 1;
  int32 total = 2;
}

// 서비스 정의
service UserService {
  rpc GetUser (GetUserRequest) returns (User);
  rpc ListUsers (ListUsersRequest) returns (ListUsersResponse);
  rpc WatchUser (GetUserRequest) returns (stream User);
}
```

필드 번호(1, 2, 3...)는 Protobuf가 바이너리 직렬화 시 사용하는 태그입니다. 한 번 배포된 이후에는 번호를 변경하면 하위 호환성이 깨지므로 절대 바꾸지 않아야 합니다.

## gRPC의 네 가지 서비스 타입

gRPC는 단순한 요청-응답을 넘어 다양한 스트리밍 패턴을 지원합니다.

### 1. 단항 RPC (Unary RPC)

가장 기본적인 형태로, 클라이언트가 요청 하나를 보내고 응답 하나를 받습니다.

```protobuf
rpc GetUser (GetUserRequest) returns (User);
```

### 2. 서버 스트리밍 RPC

클라이언트가 요청 하나를 보내면 서버가 여러 메시지를 스트림으로 응답합니다. 대용량 데이터 조회나 실시간 피드에 적합합니다.

```protobuf
rpc ListLogs (LogRequest) returns (stream LogEntry);
```

### 3. 클라이언트 스트리밍 RPC

클라이언트가 여러 메시지를 스트림으로 보내고 서버가 하나의 응답을 반환합니다. 파일 업로드나 배치 데이터 전송에 활용합니다.

```protobuf
rpc UploadChunks (stream Chunk) returns (UploadResult);
```

### 4. 양방향 스트리밍 RPC

클라이언트와 서버 모두 스트림을 독립적으로 주고받습니다. 실시간 채팅, 게임, 실시간 협업 도구에 사용합니다.

```protobuf
rpc Chat (stream ChatMessage) returns (stream ChatMessage);
```

## Node.js로 gRPC 서버/클라이언트 구현하기

### 패키지 설치

```bash
npm install @grpc/grpc-js @grpc/proto-loader
```

### 서버 구현

```javascript
const grpc = require('@grpc/grpc-js');
const protoLoader = require('@grpc/proto-loader');
const path = require('path');

const PROTO_PATH = path.join(__dirname, 'user.proto');
const packageDef = protoLoader.loadSync(PROTO_PATH, {
  keepCase: true,
  longs: String,
  enums: String,
  defaults: true,
  oneofs: true,
});
const userProto = grpc.loadPackageDefinition(packageDef).user;

// 서비스 메서드 구현
const users = new Map([
  [1, { id: 1, name: '홍길동', email: 'hong@example.com' }],
  [2, { id: 2, name: '김철수', email: 'kim@example.com' }],
]);

function getUser(call, callback) {
  const user = users.get(call.request.id);
  if (!user) {
    return callback({
      code: grpc.status.NOT_FOUND,
      message: `User ${call.request.id} not found`,
    });
  }
  callback(null, user);
}

function listUsers(call, callback) {
  const all = Array.from(users.values());
  callback(null, { users: all, total: all.length });
}

// 서버 시작
const server = new grpc.Server();
server.addService(userProto.UserService.service, { getUser, listUsers });
server.bindAsync('0.0.0.0:50051', grpc.ServerCredentials.createInsecure(), () => {
  console.log('gRPC server running on port 50051');
});
```

### 클라이언트 구현

```javascript
const grpc = require('@grpc/grpc-js');
const protoLoader = require('@grpc/proto-loader');

const packageDef = protoLoader.loadSync('./user.proto', { keepCase: true });
const userProto = grpc.loadPackageDefinition(packageDef).user;

const client = new userProto.UserService(
  'localhost:50051',
  grpc.credentials.createInsecure()
);

// 단항 RPC 호출
client.getUser({ id: 1 }, (err, response) => {
  if (err) {
    console.error('Error:', err.message);
    return;
  }
  console.log('User:', response);
  // { id: 1, name: '홍길동', email: 'hong@example.com' }
});
```

## gRPC 에러 핸들링

gRPC는 HTTP 상태 코드 대신 자체적인 상태 코드 체계를 사용합니다.

| 코드 | 의미 |
|---|---|
| `OK` (0) | 성공 |
| `CANCELLED` (1) | 클라이언트가 요청 취소 |
| `NOT_FOUND` (5) | 리소스 없음 |
| `ALREADY_EXISTS` (6) | 중복 생성 시도 |
| `UNAUTHENTICATED` (16) | 인증 실패 |
| `PERMISSION_DENIED` (7) | 권한 부족 |
| `INTERNAL` (13) | 서버 내부 오류 |

서버에서는 콜백의 첫 번째 인자로 에러 객체를 반환하고, 클라이언트에서는 `err.code`와 `err.message`로 처리합니다.

## gRPC-Web: 브라우저 지원

gRPC는 HTTP/2 트레일러를 사용하는데, 브라우저는 이를 직접 처리하지 못합니다. 이를 해결하기 위해 **gRPC-Web** 과 Envoy Proxy를 조합하거나, **Connect** 프레임워크를 사용합니다.

```
브라우저 ──(gRPC-Web/HTTP1.1)──▶ Envoy Proxy ──(gRPC/HTTP2)──▶ gRPC 서버
```

Connect는 Buf 팀이 만든 현대적인 대안으로, 브라우저와 Node.js 모두에서 gRPC, gRPC-Web, Connect 프로토콜을 단일 코드로 지원합니다.

## gRPC를 도입해야 할 때

### 적합한 경우
- 마이크로서비스 간 내부 통신 (특히 고빈도, 저지연이 중요할 때)
- 엄격한 API 계약이 필요한 다국어 환경 (Go 서버 ↔ Python 클라이언트 등)
- 실시간 양방향 스트리밍이 필요한 서비스
- 대용량 데이터를 효율적으로 전송해야 할 때

### 적합하지 않은 경우
- 외부 공개 API (REST나 GraphQL이 훨씬 친숙하고 도구가 풍부함)
- 단순한 CRUD 서비스
- 브라우저를 직접 클라이언트로 사용하는 경우 (추가 설정 필요)

## 마치며

gRPC는 성능이 중요한 서비스 간 통신에서 REST의 강력한 대안입니다. Protocol Buffers의 엄격한 타입 정의는 대규모 팀에서 API 계약을 명확히 하고 코드 생성 자동화의 이점을 줍니다. HTTP/2 기반의 멀티플렉싱과 스트리밍은 WebSocket보다 구조화된 방식으로 실시간 기능을 구현할 수 있게 해줍니다.

마이크로서비스 아키텍처를 운영하고 있거나, 서비스 간 통신 성능에 병목이 느껴진다면 gRPC 도입을 진지하게 검토해 볼 만합니다.
