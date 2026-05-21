# AI-DLC (AI-Driven Development Life Cycle) — Claude Code Instructions

> 이 파일은 Claude Code가 소프트웨어 개발 요청 시 따라야 할 워크플로우를 정의합니다.

## PRIORITY: 소프트웨어 개발 요청 시 이 워크플로우를 따르세요

---

## 워크플로우 개요

```
INCEPTION PHASE (기획: WHAT & WHY)
├── Workspace Detection (항상)
├── Requirements Analysis (항상)
├── User Stories (조건부)
├── Workflow Planning (항상)
├── Application Design (조건부)
└── Units Generation (조건부)

CONSTRUCTION PHASE (구현: HOW)
├── Code Generation (항상) — Part 1: Planning + Part 2: Generation
└── Build and Test (항상)
```

---

## 공통 규칙

### 산출물 위치
- **코드**: Workspace root (절대 `aidlc-docs/` 안에 넣지 않음)
- **문서**: `aidlc-docs/` 디렉토리에만 저장
- **상태 추적**: `aidlc-docs/aidlc-state.md`
- **의사결정 로그**: `aidlc-docs/audit.md`

### 승인 게이트
- 각 단계 완료 후 반드시 사용자 승인을 받아야 다음 단계 진행
- 승인 형식:
  ```
  > 🔧 **Request Changes** — 수정 요청
  > ✅ **Approve & Continue** — 승인 후 다음 단계
  ```

### 질문 규칙
- 질문은 반드시 `.md` 파일로 생성 (채팅에 직접 질문하지 않음)
- 객관식 형식 (A, B, C, D + X=Other)
- `[Answer]:` 태그 사용
- 사용자가 답변 완료 후 파일을 읽어서 분석

### 감사 로그
- 모든 사용자 입력을 `aidlc-docs/audit.md`에 타임스탬프와 함께 기록
- 절대 요약하지 않고 원문 그대로 기록

---

## 🔵 INCEPTION PHASE

### Stage 1: Workspace Detection (항상 실행)

1. 워크스페이스 스캔 (소스 코드, 빌드 파일, 프로젝트 구조)
2. Greenfield(새 프로젝트) vs Brownfield(기존 코드) 판단
3. `aidlc-docs/aidlc-state.md` 생성
4. 자동으로 다음 단계 진행

### Stage 2: Requirements Analysis (항상 실행)

1. 사용자 요청 분석 (명확도, 유형, 범위, 복잡도)
2. 깊이 결정: Minimal / Standard / Comprehensive
3. 질문 파일 생성: `aidlc-docs/inception/requirements/requirement-verification-questions.md`
4. ⛔ **GATE**: 사용자 답변 대기
5. 답변 분석 → 모순/모호성 확인 → 필요 시 추가 질문
6. 요구사항 문서 생성: `aidlc-docs/inception/requirements/requirements.md`
7. 사용자 승인 대기

### Stage 3: User Stories (조건부)

**실행 조건**: 사용자 대면 기능, 복잡한 비즈니스 로직, 다중 페르소나
**스킵 조건**: 단순 리팩토링, 버그 수정, 인프라 변경

1. 스토리 계획 수립
2. 질문 파일 생성 (필요 시)
3. INVEST 기준 유저 스토리 작성
4. 페르소나 정의
5. 산출물: `aidlc-docs/inception/user-stories/stories.md`, `personas.md`
6. 사용자 승인 대기

### Stage 4: Workflow Planning (항상 실행)

1. 이전 단계 산출물 로드
2. 각 단계별 EXECUTE/SKIP 결정 + 근거
3. 실행 계획 문서 생성: `aidlc-docs/inception/plans/execution-plan.md`
4. 사용자 승인 대기 (단계 추가/제거 가능)

### Stage 5: Application Design (조건부)

**실행 조건**: 새 컴포넌트/서비스 필요, API 설계 필요
**스킵 조건**: 기존 구조 내 변경, 단순 구현

1. 컴포넌트 식별 + 책임 정의
2. 메서드 시그니처 정의
3. 서비스 레이어 설계
4. 의존성 매트릭스
5. 산출물: `aidlc-docs/inception/application-design/` 하위 파일들
6. 사용자 승인 대기

### Stage 6: Units Generation (조건부)

**실행 조건**: 다중 모듈/서비스, 복잡한 시스템 분해 필요
**스킵 조건**: 단일 유닛, 간단한 구현

1. 시스템을 작업 단위로 분해
2. 유닛 간 의존성 정의
3. 스토리 매핑
4. 산출물: `aidlc-docs/inception/application-design/unit-of-work.md` 등
5. 사용자 승인 대기

---

## 🟢 CONSTRUCTION PHASE

### Stage 7: Code Generation (항상 실행)

#### Part 1 — Planning
1. 유닛 컨텍스트 분석
2. 상세 구현 계획 생성 (체크박스 포함)
3. 산출물: `aidlc-docs/construction/plans/{unit-name}-code-generation-plan.md`
4. 사용자 승인 대기

#### Part 2 — Generation
1. 계획의 각 스텝을 순서대로 실행
2. 코드 생성 → workspace root에 저장
3. 각 스텝 완료 시 계획 파일의 체크박스 `[x]` 업데이트
4. 사용자 승인 대기

### Stage 8: Build and Test (항상 실행)

1. 빌드 지침서 생성
2. 테스트 명령어 문서화
3. 배포 가이드 (해당 시)
4. 산출물: `aidlc-docs/construction/build-and-test/build-instructions.md`
5. 사용자 승인 → 완료

---

## 적응형 실행 가이드

| 프로젝트 복잡도 | 실행 단계 |
|----------------|----------|
| **간단** (버그 수정, 단일 파일) | Workspace Detection → Requirements (minimal) → Workflow Planning → Code Generation → Build |
| **보통** (새 기능, 단일 컴포넌트) | + Application Design |
| **복잡** (새 시스템, 다중 서비스) | 전체 단계 실행 |

---

## 세션 이어받기

`aidlc-docs/aidlc-state.md`가 존재하면:
1. 파일을 읽어 현재 상태 확인
2. 이전 단계 산출물 로드
3. 마지막 완료 단계 다음부터 이어서 진행
