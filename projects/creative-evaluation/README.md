**English** | [日本語](README_JA.md) | [한국어](README_KO.md) · [← All projects](../../README.md)

# Creative Evaluation Agent — Connecting Performance Numbers with Creative Insight

An AX project undertaken to address a real operational problem. I compared how Claude and
OpenAI models analyzed real ad creatives, and applied the evaluation results to day-to-day
work.

## 1. Business problem

- Evaluation criteria are hard to apply consistently across creatives.
- Creatives with little data are easy to judge too early.
- The most efficient creative and the one that absorbs the most budget may differ.
- Performance numbers alone do not explain what in a creative drove the response.
- Before relying on AI, each model's suitability for the task has to be verified.

## 2. Approach

| Stage | Question | Method |
|---|---|---|
| Quantitative evaluation | How did it perform? | Rule engine |
| Qualitative evaluation | What does the creative contain? | Multimodal LLM |
| Model validation | Which model suits the task? | Blind benchmark |
| Integration | Does the interpretation explain the performance? | Designed, including human feedback |

Performance results are withheld from the AI so that it cannot tailor its interpretation to them.
By design, AI judgment does not change the rule engine's performance classification.

## 3. Workflow

Solid lines are implemented, dashed lines are designed, and rounded boxes are human work.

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

## 4. Evaluation framework

**Quantitative**
- Baselines are calculated from aggregated totals of comparable creatives
- Sample sufficiency is checked first; no final verdict is given when data is insufficient
- Efficiency and budget delivery are considered together
- Every verdict comes with its supporting metrics and a recommended action
- When candidates for the top creative disagree, a person decides

**Qualitative**
- Defined observation items such as opening seconds, hook type, product exposure timing, offer, demonstration, proof and call to action
- Output includes expected response, confidence, reasons and limitations

## 5. Blind model benchmark

The benchmark is designed to validate models by comparing them under identical conditions, not by impression.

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

- Both models receive the same frames, transcript and output format.
- The comparison step cannot read actual performance until both model runs finish.
- Directional hits, missed strong creatives and overestimates are reviewed separately.
- Observation accuracy, reasoning quality, hallucination and usefulness are designated for human review.

## 6. Reliability and cost control

- Output format validation, detection of missing or truncated responses, and retries for Claude responses
- Failed results are not cached, so they can be run again
- Results are reused for the same creative, model and settings
- Estimated cost is shown and approved before paid calls
- Issues found during execution (video format and size limits, missing response fields) were resolved

## 7. System architecture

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

## 8. Example with fictional data

The data below is **fictional, created for illustration**, and is not an actual result.
The “Integrated reading” item illustrates the integration stage, which is designed but not implemented.

**Tumbler video A**

- Performance: At or above baseline
- Sample: Sufficient
- AI observation: Opens with a heat retention demo
- AI expected response: High
- Integrated reading (design): Interpretation matches performance

**Tumbler image B**

- Performance: Below baseline
- Sample: Sufficient
- AI observation: Focus on color line-up, small offer text
- AI expected response: High
- Integrated reading (design): AI overestimated, needs review

**Tumbler video C**

- Performance: On hold
- Sample: Insufficient
- AI observation: Mostly usage scenes, product appears late
- AI expected response: Low
- Integrated reading (design): Collect more data

## 9. Implementation scope and use at work

| Item | Code | Actual work |
|---|---|---|
| Engine 01, performance evaluation | Implemented | |
| Engine 02, multimodal analysis | Implemented for the benchmark | Analyzed real ad creatives |
| Claude vs OpenAI blind benchmark | Implemented | Model comparison performed |
| Use of evaluation results | | Applied to day-to-day work |
| Engine 03, integrated evaluation | Not implemented (design complete) | |
| End-to-end integrated automation | Not complete | |

## 10. What is not disclosed

To protect client information and business confidentiality, real ad creatives, performance
data, model-by-model results, client information, evaluation thresholds and source code
are not published. No model accuracy or business improvement figures are claimed.
