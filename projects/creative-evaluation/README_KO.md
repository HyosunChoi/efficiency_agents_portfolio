[English](README.md) | [日本語](README_JA.md) | **한국어** · [← 전체 프로젝트](../../README_KO.md)

# 광고소재 평가 에이전트 — 성과 숫자와 소재 해석을 잇는 AX 프로젝트

실제 현업의 문제를 해결하기 위해 수행한 프로젝트입니다. 실제 광고소재를 대상으로
Claude와 OpenAI 모델의 분석 결과를 비교했고, 평가 결과를 업무에 활용했습니다.

## 1. 문제

- 소재 평가 기준을 일관되게 적용하기 어렵습니다.
- 데이터가 적은 소재를 성급하게 판단하기 쉽습니다.
- 효율이 가장 높은 소재와 예산을 크게 소화한 소재가 다를 수 있습니다.
- 성과 숫자만으로는 소재의 무엇이 반응을 만들었는지 알기 어렵습니다.
- AI에게 맡기기 전에, 어떤 모델이 이 업무에 맞는지 검증해야 합니다.

## 2. 접근

| 단계 | 질문 | 방법 |
|---|---|---|
| 정량 평가 | 성과가 어떠한가 | 규칙 엔진 |
| 정성 평가 | 소재에 무엇이 담겼는가 | 멀티모달 LLM |
| 모델 검증 | 어느 모델이 업무에 맞는가 | 블라인드 벤치마크 |
| 통합 | 해석이 성과를 설명하는가 | 설계 (사람 피드백 포함) |

성과에 맞춰 해석하는 것을 막기 위해, AI에는 성과 데이터를 제공하지 않습니다.
AI의 판단은 규칙 엔진의 성과 판정을 바꾸지 않도록 설계했습니다.

## 3. 워크플로우

실선은 구현, 점선은 설계, 둥근 상자는 사람이 하는 일입니다.

```mermaid
flowchart TD
    D["Ad performance data"] --> E1["Engine 01<br/>Rule-based performance evaluation"]
    E1 --> R["Performance report"]
    A["Images and videos"] --> P["Frame extraction and transcription"]
    P --> E2["Engine 02<br/>Multimodal analysis, blind to performance"]
    E2 --> BM["Claude vs OpenAI blind benchmark"]
    BM --> U(["Results applied to daily work"])
    R -.-> E3["Engine 03<br/>Integrate performance and AI insight"]
    E2 -.-> E3
    E3 -.-> H(["Human feedback"])
    H -.-> T["Criteria backtesting"]
```

## 4. 평가 프레임워크

**정량 평가**
- 비교 가능한 소재들의 합산값으로 기준선을 계산
- 표본의 충분성을 먼저 판단하고, 부족하면 확정 보류
- 효율과 예산 소화를 함께 고려해 분류
- 판정마다 근거 지표와 권장 조치를 출력
- 대표 우수소재 후보가 엇갈리면 사람이 결정

**정성 평가**
- 도입부, 후킹 방식, 제품 노출 시점, 혜택, 시연, 신뢰 요소, 행동 유도 등 관찰 항목 정의
- 예상 반응, 확신도, 판단 근거, 한계를 함께 출력

## 5. 블라인드 벤치마크

주관적 인상이 아닌 동일 조건의 비교로 모델을 검증하도록 설계했습니다.

```mermaid
flowchart TD
    S["Source creatives"] --> B["Copy with anonymous IDs"]
    B --> C(["Cost estimate and approval"])
    C --> O["OpenAI model"]
    C --> CL["Claude model"]
    O --> L{"Both runs finished?"}
    CL --> L
    L -- Yes --> G["Unlock actual performance"]
    G --> M["Compare predictions"]
    M --> HR(["Human quality review"])
```

- 두 모델에 같은 프레임, 음성 텍스트, 출력 형식을 제공합니다.
- 두 모델의 실행이 끝나기 전에는 비교 기능이 실제 성과를 읽지 못합니다.
- 방향 적중, 놓친 우수 소재, 과대평가를 나누어 보도록 구성했습니다.
- 관찰 정확성, 근거 품질, 환각, 업무 활용성은 사람이 평가하는 항목으로 두었습니다.

## 6. 오류 처리와 비용 통제

- 응답 형식 검증, 누락·잘림 감지, Claude 응답 재시도
- 실패한 결과는 캐시하지 않아 다시 실행 가능
- 같은 소재·모델·설정의 결과는 재사용
- 유료 호출 전에 예상 비용을 보여주고 승인
- 실행 중 확인한 문제(영상 형식·용량, 응답 항목 누락)를 보완

## 7. 시스템 아키텍처

```mermaid
flowchart TD
    subgraph IN["Inputs"]
        X["Ad data in Excel"]
        M["Images and videos"]
    end
    subgraph LOCAL["Local Python application"]
        V["Validation and matching"]
        RE["Rule engine"]
        FR["Frame and audio extraction"]
        G["Cost approval and cache"]
        CMP["Benchmark comparison"]
    end
    subgraph EXT["External AI APIs"]
        STT["Speech to text"]
        LLM["Claude and OpenAI vision models"]
    end
    X --> V --> RE --> OUT["Excel report"]
    M --> FR --> G
    G --> STT --> LLM
    G --> LLM
    LLM --> CMP
```

## 8. 가상 데이터 예시

아래는 설명을 위해 **새로 만든 가상 데이터**이며 실제 실행 결과가 아닙니다.
‘통합 해석’은 설계 단계(미구현)인 통합 평가의 예상 모습입니다.

**텀블러 영상 A**

- 성과 평가: 기준 이상
- 표본: 충분
- AI 관찰: 첫 장면에서 보온 비교 시연
- AI 예상 반응: 높음
- 통합 해석 (설계): 해석과 성과 일치

**텀블러 이미지 B**

- 성과 평가: 기준 미만
- 표본: 충분
- AI 관찰: 색상 라인업 중심, 혜택 문구 작음
- AI 예상 반응: 높음
- 통합 해석 (설계): AI 과대평가, 검토 필요

**텀블러 영상 C**

- 성과 평가: 판단 보류
- 표본: 부족
- AI 관찰: 사용 장면 위주, 제품 노출 늦음
- AI 예상 반응: 낮음
- 통합 해석 (설계): 데이터를 더 확보해 관찰

## 9. 구현 범위와 현업 활용

| 항목 | 코드 구현 | 실제 수행 |
|---|---|---|
| Engine 01 성과 평가 | 구현 | |
| Engine 02 멀티모달 분석 | 벤치마크용 구현 | 실제 광고소재 분석 |
| Claude·OpenAI 블라인드 벤치마크 | 구현 | 모델 비교 수행 |
| 평가 결과 활용 | | 현업 업무에 활용 |
| Engine 03 통합 평가 | 미구현 (설계 완료) | |
| 전체 통합 운영 자동화 | 미완료 | |

## 10. 비공개 항목

고객사 정보 보호와 업무상 기밀 유지를 위해 실제 광고소재, 광고성과 데이터, 모델별
평가 결과, 고객사 정보, 평가 임계값, 소스 코드는 공개하지 않습니다. 모델 정확도나
업무 개선 수치도 제시하지 않습니다.
