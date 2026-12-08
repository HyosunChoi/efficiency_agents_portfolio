[English](README.md) | [日本語](README_JA.md) | **한국어** · [← 전체 프로젝트](../../README_KO.md)

# 콘텐츠 제작 워크플로우 — 두 AI가 만들고 검수하고, 사람이 승인한다

현업의 업무 요구를 바탕으로 설계한 Agentic Workflow 프로젝트입니다.
여기서는 설계, 구현, 실행 검증 경험을 소개합니다.

## 1. 문제

AI 도구 사이에서 프롬프트와 결과를 사람이 옮겨 붙이면 번거롭고, 검수 기준도 대화마다
달라집니다. 역할, 점검, 종료 조건을 정의한 워크플로우로 바꾸었습니다.

## 2. 워크플로우

```mermaid
flowchart TD
    Q["Natural language request"] --> V["Check scope and required decisions"]
    V -- Missing --> W(["Ask the user"])
    W --> V
    V --> P["Planning: Model A"]
    P --> AP(["Plan approval, optional"])
    AP --> M["Drafting: Model B"]
    M --> R["Review: rules and Model A"]
    R -- "Issues, up to 2 rounds" --> X["Revision: Model B"]
    X --> R
    R -- Passed --> F["Final validation and report"]
    R -- "Limit reached" --> S["Stop with unapproved draft"]
    F --> H(["Human sign-off"])
```

계획 승인은 요청에 따라 켤 수 있는 단계입니다.

## 3. 설계 포인트

| 항목 | 설계 |
|---|---|
| 역할 분리 | 원칙적으로 한 모델이 기획과 검수를, 다른 모델이 제작과 수정을 담당 |
| 이중 검수 | 규칙 검사(금지 표현, 미확인 정보, 건수)와 모델의 문맥 검수 |
| 회귀 확인 | 수정 후 이전에 해결한 문제가 다시 생겼는지 점검 |
| 결정 게이트 | 필수 결정이 없으면 추측하지 않고 멈춰서 질문 |
| 버전 승인 | 최종 확정은 특정 버전에만 유효하며, 바뀌면 무효 |
| 종료 조건 | 수정 횟수, 모델 호출 횟수, 시간 상한, 사용자 중단과 재개 |
| 안전 | 모델의 도구 사용은 차단 또는 읽기 전용, 게시·결제 기능 없음 |
| 입력 분리 | 개인 설정이 모델 입력에 섞이는 것을 실험으로 확인하고 수정 |

## 4. 시스템 아키텍처

```mermaid
flowchart LR
    U(["User"]) --> UI["Local web UI"]
    UI --> O["Orchestrator<br/>state machine and limits"]
    O --> C["Rule checks"]
    O --> A["Model adapters"]
    A --> CL["Claude Code CLI"]
    A --> CX["Codex CLI"]
    O --> FS[("Files: state, versions, approvals, logs")]
```

Python 표준 라이브러리, 로컬 웹 화면, Claude Code CLI, Codex CLI로 구성했습니다.

## 5. 가상 데이터 예시

설명을 위해 만든 가상 예시이며 실제 실행 결과가 아닙니다.

| 단계 | 예시 |
|---|---|
| 요청 | "탁상 조명을 소개하는 블로그 초안 1편 만들어줘" |
| 규칙 검사 | 근거 없는 배터리 지속시간 수치를 지적 |
| 수정 | 수치를 삭제하고 사용 방법 중심 문장으로 변경 |
| 확정 | 담당자가 수정본을 읽고 확정 |

## 6. 검증과 현재 범위

- 기획부터 검수·수정까지의 흐름을 실제 AI 모델로 실행해 검증했습니다(시험·연습 실행 포함).
- 산출물은 기획서와 글 초안입니다. 이미지·영상 제작, 게시, 성과 수집은 구현하지 않았습니다.
- 단계 전환은 코드가 통제하며, 완전 자율형 에이전트는 아닙니다.
- 콘텐츠 품질과 사업 성과는 측정하지 않았습니다.
