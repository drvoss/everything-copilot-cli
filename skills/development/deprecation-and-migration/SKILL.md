---
name: deprecation-and-migration
license: MIT
description: Use when removing old APIs, migrating to new patterns, or cleaning up legacy code — treats code as liability and follows a structured removal process
metadata:
  category: development
  agent_type: general-purpose
---

# Deprecation and Migration

## When to Use

- API/함수를 제거하거나 교체할 때
- 라이브러리 또는 패턴을 마이그레이션할 때
- 레거시 코드를 점진적으로 제거할 때
- Breaking change를 포함한 메이저 버전 릴리즈 준비

> 코드는 자산이 아닌 **부채**다. 유지해야 할 코드가 많을수록 비용이 증가한다.

## Prerequisites

- 현재 사용처 파악 (`grep -rn "deprecated_api"`)
- 대체 API 또는 패턴 준비됨
- 영향 받는 팀/소비자 파악

## Workflow

### 0. 조직의 마이그레이션 규칙부터 읽는다

목표 버전, 허용·금지 기술, 인증 방식, 단계화 원칙처럼 조직이 이미 정한 것이 있으면 에이전트의 분석
결과보다 그것이 우선한다. 규칙을 저장소의 정해진 곳(예: `.github/modernize/rulebook/*.md`,
`docs/migration-standards.md`)에 마크다운으로 두고, 계획을 세우기 전에 읽는다. 분석이 다른 선택을
권하면 규칙을 따르고, 그 충돌을 계획에 적어 사람이 규칙을 바꿀지 판단하게 한다.
`microsoft/github-copilot-modernization` (MIT) 의 rulebook 방식에서 개념을 가져왔다.

### 1. 사용처 파악 및 영향 분석

```bash
# 제거할 심볼의 모든 사용처 찾기
grep -rn "oldFunction\|OldClass\|OLD_CONSTANT" src/ --include="*.ts"

# 외부 소비자 확인 (공개 npm 패키지인 경우)
# npm 레지스트리에서 역의존성 확인
open https://www.npmjs.com/package/your-package-name?activeTab=dependents
# 또는 GitHub에서 usage 검색
gh search code "from 'your-package-name'" --limit 20
```

### 2. 3단계 Deprecation 프로세스

#### Phase 1: 경고 추가 (Soft Deprecation)

```typescript
/** @deprecated Use `newFunction()` instead. Will be removed in v3.0. */
export function oldFunction() {
  console.warn('[Deprecated] oldFunction() will be removed in v3.0. Use newFunction() instead.');
  return newFunction();
}
```

#### Phase 2: 마이그레이션 가이드 작성

CHANGELOG와 문서에 기록:

```markdown
## Migration Guide: v2 → v3

### `oldFunction()` → `newFunction()`
Before: `oldFunction(arg1, arg2)`
After: `newFunction({ param1: arg1, param2: arg2 })`
```

#### Phase 3: 제거 (Hard Removal)

메이저 버전 업에서만 제거. 제거 전 마지막 확인:

```bash
# 코드베이스 내 잔여 사용처 없는지 확인
grep -rn "oldFunction" src/ tests/
# 결과: 0건이어야 제거 가능
```

### 3. Strangler Fig 패턴 (점진적 마이그레이션)

전면 교체 대신 신구 코드가 공존하며 점진적으로 전환:

```text
Old System ─┐
            ├─→ Router/Adapter ─→ New System (새 요청)
Old System ←┘                  (기존 요청은 old로)
```

Copilot의 `session-management` 스킬로 마이그레이션 진행 상황 추적:

```sql
INSERT INTO todos (id, title, status) VALUES ('migrate-user-service', 'Migrate UserService to new auth', 'in_progress');
```

### 3-A. 데이터베이스 스키마·데이터 이전 — expand / contract

스키마 변경은 옛 버전과 새 버전의 애플리케이션이 동시에 돌아가는 동안에도 깨지지 않아야 한다.
한 배포에서 컬럼을 바꾸고 지우지 말고, 단계마다 따로 배포한다:

1. **Expand** — 새 컬럼·테이블을 추가한다(nullable 이거나 기본값이 있게). 그래도 옛 코드가 깨질 수
   있다 — 컬럼 순서에 기대는 `INSERT`·`SELECT *`, ORM 의 스키마 캐시, 테이블을 다시 쓰거나 오래 잠그는
   DDL 을 스테이징에서 옛 버전으로 확인한다
2. **Dual write** — 새 코드가 옛 위치와 새 위치에 모두 쓴다. 같은 DB 면 한 트랜잭션으로 묶고, 저장소가
   다르면 outbox·CDC 와 멱등 재시도로 한쪽만 성공한 쓰기를 메운다. 읽기는 아직 옛 위치에서
3. **Backfill** — 기존 행을 작은 묶음으로 옮긴다. 다시 실행해도 같은 결과가 되게(멱등) 하고,
   진행 지점(watermark)을 기록해 중단 뒤 이어서 할 수 있게 한다. 옛 위치에만 쓰는 버전이 아직 돌고
   있으면 시작하지 않는다 — 그 쓰기는 새 위치에 생기지 않는다. 예외는 CDC 가 삭제를 포함한 옛 위치의
   변경을 모두 옮기고, CDC 와 backfill 이 같은 키를 다툴 때 더 최신 변경이 이기는 구성뿐이다. dual
   write 가 이미 쓴 새 값은 덮어쓰지 않는다 — 조회한 뒤 따로 쓰지 말고 한 문장의 조건부 쓰기
   (`INSERT … ON CONFLICT DO NOTHING`, 또는 원본 버전을 쓰기 조건에서 비교)로 한다. 지워진 행은
   새 위치에 같은 고유 키의 삭제 표시 행으로 남겨 그 조건부 쓰기가 되살리지 않게 한다(버전 비교라면
   삭제 표시도 같은 쓰기 조건에 넣는다)
4. **검증** — 쓰기가 계속되는 동안의 단순 개수 비교는 맞지 않는다. watermark 이전 범위나 일관된
   스냅샷을 기준으로 옛/새 위치의 행 수와 체크섬(또는 표본 비교)을 대조한다
5. **Read cutover** — 읽기를 새 위치로 옮긴다. outbox·CDC 로 옮기고 있다면 먼저 따라잡았음을 증명한다:
   옛 위치에 표시용 쓰기를 하나 남기고(또는 현재 로그 위치를 기록하고) 새 위치가 그 지점을 지났는지,
   실패 큐가 비었는지 확인한다. "지연이 보통 짧다" 는 증명이 아니다. 문제가 생기면 읽기만 되돌린다
6. **Contract** — 옛 코드가 더는 배포돼 있지 않음을 확인한 뒤 옛 컬럼·쓰기 경로를 지운다

되돌리는 순서도 정해 둔다. 옛 위치에만 쓰는 버전을 다시 배포하려면 **읽기를 먼저 옛 위치로 되돌린다.**
순서가 바뀌면 새 위치를 읽는 사용자에게 그 뒤의 쓰기가 보이지 않는다.

시작 전에 백업 복원을 한 번 연습한다. Contract 단계는 되돌릴 수 없으므로, 그 전까지는 이전 버전
애플리케이션으로 롤백할 수 있어야 한다.

### 4. 완전 제거 체크리스트

```bash
# 1. 모든 사용처 제거 확인
grep -rn "oldPattern" . --include="*.{ts,js,py}"

# 2. 테스트 파일도 확인
grep -rn "oldPattern" tests/

# 3. 문서에서도 제거
grep -rn "oldPattern" docs/ README.md

# 4. 마이그레이션 완료 후 어댑터/wrapper 제거
```

## Common Rationalizations

| Rationalization | Reality |
|----------------|---------|
| "혹시 모르니 deprecated 코드를 남겨두겠다" | 남겨둔 코드는 유지보수 대상이 된다. 제거하거나 명시적으로 tombstone 처리한다. |
| "사용처를 다 찾을 수 없어서 못 지운다" | `grep`과 IDE로 정확히 찾을 수 있다. 찾을 수 없다면 동적 호출이다 — 이것도 문서화해야 한다. |
| "한 번에 전부 바꾸겠다" | 큰 마이그레이션은 실패한다. Strangler Fig로 점진적으로 전환한다. |
| "하위 호환성을 영원히 유지해야 한다" | 하위 호환성에는 비용이 있다. Breaking change를 두려워하지 않는다. Semantic versioning이 있다. |

## Red Flags

- `@deprecated` 주석만 있고 언제 제거하는지 없음
- 제거 예정 코드가 수년간 남아있음
- 마이그레이션 가이드 없는 breaking change
- 제거 전 `grep`으로 잔여 사용처 확인 안 함

## Verification

- [ ] 제거된 API의 모든 사용처가 마이그레이션됨
- [ ] `grep -rn "removed_symbol"` 결과 0건
- [ ] CHANGELOG에 breaking change 기록됨
- [ ] 마이그레이션 가이드가 문서에 포함됨
- [ ] 마이그레이션 후 전체 테스트 통과

## Tips

- `refactor-clean` 스킬과 함께 사용: 제거 후 남은 dead code 정리
- `add-to-changelog` 스킬로 마이그레이션 가이드를 CHANGELOG에 자동 추가
- 공개 라이브러리라면 deprecation warning을 최소 1 메이저 버전 동안 유지한다
