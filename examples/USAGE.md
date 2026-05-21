# 사용 예시

## 1. 새 프로젝트에 AI-DLC 적용하기

```bash
# 프로젝트 디렉토리 생성
mkdir my-project && cd my-project

# AI-DLC 템플릿 복사
cp /path/to/ai-dlc-claude-code/CLAUDE.md .
cp -r /path/to/ai-dlc-claude-code/.aidlc-rule-details .

# Claude Code 실행
claude
```

Claude Code에서:
```
"TODO 앱을 만들어줘. React + FastAPI + PostgreSQL로. AI-DLC 프로세스를 따라서 진행해."
```

## 2. 기존 프로젝트에 AI-DLC 적용하기

```bash
cd existing-project

# CLAUDE.md만 복사 (간단 버전)
cp /path/to/ai-dlc-claude-code/CLAUDE.md .

# Claude Code 실행
claude
```

Claude Code에서:
```
"이 프로젝트에 사용자 인증 기능을 추가해줘. AI-DLC 프로세스를 따라서 진행해."
```

## 3. 세션 이어받기

```
"aidlc-docs/aidlc-state.md를 읽고 이전 진행 상태를 확인한 후 이어서 진행해."
```

## 4. 빠른 진행 (간단한 작업)

```
"간단한 버그 수정이야. AI-DLC minimal로 빠르게 진행해. User Stories, Application Design은 스킵해."
```

## 5. 실제 진행 흐름 예시

```
You: "실시간 채팅 앱을 만들어줘. WebSocket + React + Node.js"

Claude: [Workspace Detection 실행]
        "Greenfield 프로젝트입니다. Requirements Analysis를 시작합니다."
        [질문 파일 생성]
        "aidlc-docs/inception/requirements/requirement-verification-questions.md에 
         8개 질문을 생성했습니다. 답변해 주세요."

You: [질문 파일에 답변 작성]
     "답변 완료"

Claude: [답변 분석 → 요구사항 문서 생성]
        "Requirements Analysis 완료. Approve & Continue?"

You: "Approve & Continue"

Claude: [Workflow Planning 실행]
        "실행 계획: Application Design + Units Generation + Code Generation + Build"
        "Approve & Continue?"

You: "Approve & Continue"

Claude: [Application Design → Code Generation → Build]
        ...
```
