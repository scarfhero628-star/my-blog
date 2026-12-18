---
title: Conventional Commits와 시맨틱 버저닝 가이드 — 커밋 메시지로 릴리스와 체인지로그를 자동화하기
date: 2026-12-18
tags: [Git, Conventional Commits, 시맨틱 버저닝, 릴리스 자동화]
description: 커밋 메시지 규칙 하나로 버전 번호 결정과 체인지로그 생성, 릴리스까지 자동화하는 방법을 정리합니다.
---

"fix", "수정", "asdf", "최종_진짜최종". 한 번쯤 `git log`를 열어 보고 한숨을 쉰 적이 있다면, 커밋 메시지에 규칙이 필요한 시점입니다. 규칙이 생기면 사람이 읽기 좋아질 뿐 아니라 **도구가 읽을 수 있게** 되고, 그 순간부터 버전 관리와 릴리스 노트를 자동화할 수 있습니다.

## Conventional Commits란?

Conventional Commits는 커밋 메시지를 일정한 구조로 작성하자는 가벼운 명세입니다.

```text
<type>(<scope>): <description>

[body]

[footer]
```

### 자주 쓰는 type

- `feat`: 사용자에게 보이는 새 기능 추가
- `fix`: 버그 수정
- `docs`: 문서만 변경
- `refactor`: 동작 변화 없는 코드 구조 개선
- `perf`: 성능 개선
- `test`: 테스트 추가·수정
- `chore`: 빌드 설정, 의존성 등 잡다한 작업

### 실제 예시

```text
feat(auth): 소셜 로그인에 Kakao 지원 추가

fix(cart): 수량이 0일 때 결제 버튼이 활성화되던 문제 수정

feat(api)!: 응답 필드 user_name을 username으로 변경

BREAKING CHANGE: 클라이언트는 username 필드를 사용해야 합니다.
```

`!`를 붙이거나 footer에 `BREAKING CHANGE:`를 쓰면 하위 호환이 깨지는 변경임을 표시합니다.

## 시맨틱 버저닝(SemVer) 복습

시맨틱 버저닝은 `MAJOR.MINOR.PATCH` 세 숫자로 변경의 성격을 전달합니다.

| 변경 종류 | 올리는 자리 | 예시 |
| --- | --- | --- |
| 호환되지 않는 API 변경 | MAJOR | 1.4.2 → 2.0.0 |
| 하위 호환되는 기능 추가 | MINOR | 1.4.2 → 1.5.0 |
| 하위 호환되는 버그 수정 | PATCH | 1.4.2 → 1.4.3 |

두 규칙은 자연스럽게 맞물립니다. `fix`는 PATCH, `feat`는 MINOR, `BREAKING CHANGE`는 MAJOR에 대응합니다. 즉 커밋 메시지만 보면 **다음 버전 번호가 기계적으로 결정**됩니다.

## 규칙을 강제하는 도구

사람의 의지에만 맡기면 규칙은 금방 무너집니다. 훅으로 강제하세요.

### commitlint + Husky

```bash
npm install -D @commitlint/cli @commitlint/config-conventional husky
npx husky init
echo "export default { extends: ['@commitlint/config-conventional'] };" > commitlint.config.js
echo "npx --no -- commitlint --edit \$1" > .husky/commit-msg
```

이제 형식에 맞지 않는 커밋은 로컬에서 바로 거부됩니다. CI에서도 같은 검사를 돌리면 PR 단위로 안전망이 생깁니다.

## 릴리스 자동화

### 체인지로그 생성

`release-please`나 `semantic-release`, `changesets` 같은 도구는 마지막 릴리스 이후의 커밋을 분석해 다음 작업을 대신합니다.

1. 커밋 타입을 보고 다음 버전 번호를 계산
2. `CHANGELOG.md`를 type별로 묶어 자동 작성
3. Git 태그와 GitHub Release 생성
4. 필요하면 npm 등 레지스트리에 배포

### GitHub Actions 예시

```yaml
name: release
on:
  push:
    branches: [main]
permissions:
  contents: write
  pull-requests: write
jobs:
  release-please:
    runs-on: ubuntu-latest
    steps:
      - uses: googleapis/release-please-action@v4
        with:
          release-type: node
```

main에 머지될 때마다 릴리스 PR이 자동으로 만들어지고, 이 PR을 머지하면 태그와 릴리스가 생성됩니다.

## 도입 시 흔한 실수

- **type을 남발한다**: 모든 것을 `chore`로 쓰면 체인지로그가 비어 보입니다. 사용자 영향이 있으면 `feat`/`fix`를 쓰세요.
- **한 커밋에 여러 변경을 섞는다**: 기능과 리팩터링은 커밋을 나누세요. 버전 계산이 정확해집니다.
- **Squash merge를 간과한다**: squash 머지를 쓴다면 PR 제목이 곧 커밋 메시지입니다. PR 제목 검사를 CI에 추가하세요.
- **BREAKING CHANGE를 숨긴다**: 호환성 파괴는 반드시 명시해야 소비자가 MAJOR 업그레이드를 준비할 수 있습니다.

## 팀에 정착시키는 팁

1. 처음부터 완벽을 요구하지 말고 `feat`, `fix`, `docs`, `chore` 네 가지로 시작합니다.
2. 커밋 템플릿(`git config commit.template`)을 공유해 진입 장벽을 낮춥니다.
3. 첫 자동 릴리스 노트를 팀에 보여 주세요. 눈에 보이는 이득이 규칙을 지키게 만드는 가장 강력한 동기입니다.

## 마무리

Conventional Commits는 "커밋 메시지를 예쁘게 쓰자"는 취향의 문제가 아닙니다. 커밋 이력을 **기계가 해석 가능한 데이터**로 만들어 버전 결정, 체인지로그, 릴리스를 자동화하는 기반입니다. 오늘 작업하는 저장소에 commitlint 하나만 먼저 붙여 보세요. 다음 릴리스가 훨씬 가벼워질 것입니다.
