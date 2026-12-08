**English** | [日本語](README_JA.md) | [한국어](README_KO.md) · [← All projects](../../README.md)

# AI-based Ad Creative Evaluation Agent

### Building a quantitative and qualitative evaluation system and validating AI models

An AX project to standardize the judgment criteria used in ad creative evaluation and to support ad operation decisions through quantitative performance analysis and AI-based content analysis.

I designed and implemented a Python-based performance evaluation engine and multimodal AI analysis, compared how Claude and OpenAI models analyzed real ad creatives, and used the evaluation results at work.

## 1. Background and problem definition

Running ads requires analyzing the performance of many image and video creatives and repeatedly deciding whether to raise or cut budget and whether to improve a creative.

Performance metrics alone, however, do not show which elements of a creative affected customer response, and different criteria can lead to different judgments on the same creative.

The main improvement tasks were:

- Consistent evaluation criteria for ad creatives
- Reliable evaluation of creatives with insufficient data samples
- Performance evaluation that considers both ad efficiency and budget spend
- Analysis of how performance relates to content elements
- Validation of whether multimodal AI models suit ad creative evaluation

## 2. Solution strategy and system design

I divided ad creative evaluation into four areas: quantitative evaluation, qualitative evaluation, model validation and integrated evaluation.

| Area | Main purpose | Method |
|---|---|---|
| Quantitative evaluation | Judge ad performance and the reliability of the evaluation | Python-based rule engine |
| Qualitative evaluation | Analyze image and video elements and expected customer response | Multimodal LLM |
| Model validation | Compare evaluation performance and usability of AI models | Blind benchmark |
| Integrated evaluation | Interpret quantitative performance and qualitative analysis together | Designed integrated evaluation and feedback from the person in charge |

Quantitative and qualitative evaluation are designed to run independently.

To reduce the bias of AI interpreting a creative to match known results, no actual performance information is provided at the qualitative evaluation stage.

The structure is also separated so that the AI's qualitative judgment cannot arbitrarily change the rule-based quantitative result.

## 3. Evaluation workflow

I designed a step-by-step structure that analyzes performance data and image and video creatives separately, so that both results can be used together.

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

- Solid lines: implemented functions and paths in use
- Dashed lines: functions at the design stage and later connections
- Rounded boxes: work done by the person in charge

## 4. Ad creative evaluation framework

### Quantitative evaluation

I designed a rule-based evaluation system that considers performance metrics, data samples and budget spend.

- Calculate baselines from the aggregated data of comparable creatives
- Judge evaluation reliability from the sufficiency of the data sample
- Withhold a final verdict on creatives with insufficient samples
- Classify creatives considering both ad efficiency and budget spend
- Present the grounds and recommended operating direction for each result
- Leave the final decision to the person in charge when candidates for the top creative do not agree

### Qualitative evaluation

I defined the main elements of image and video creatives and designed an analysis structure using multimodal AI.

| Area | Main items |
|---|---|
| Initial attention | Opening of the content, elements that draw customer interest |
| Product delivery | Timing of product exposure, how the product and key benefits are conveyed |
| Content structure | Message, product demonstration, how the content unfolds |
| Trust and persuasion | Elements that build trust, offers and calls to action |
| Output | Expected customer response, grounds, confidence and limitations of the analysis |

## 5. Blind benchmark of AI models

To review objectively whether AI models suit the task, I designed and implemented a blind benchmark that applies the same creatives and analysis conditions.

I compared the analysis results of Claude and OpenAI models on real ad creatives, and used the evaluation results in creative analysis and ad operations at work.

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

### How the validation works

- Each model receives the same video frames, speech transcript and output format
- Actual performance information is blocked while the models analyze
- Each model's expected evaluation is compared with the verdict based on actual performance
- Directional agreement, missed strong creatives and overestimates are distinguished
- Observation accuracy, soundness of grounds, hallucination and usability are defined as evaluation items for the person in charge

## 6. AI response reliability and operating cost control

I implemented functions to manage response errors and unnecessary spending that can occur when AI models are used for work.

| Area | Implementation |
|---|---|
| Response validation | Checks output format and missing required items |
| Error handling | Retries incomplete Claude responses |
| Failure handling | Failed analyses are not stored as valid cache and can be run again |
| Duplicate call prevention | Reuses results for the same creative, model and settings |
| Cost control | Estimates cost and asks for user approval before paid API calls |
| Stability improvements | Fixed video format and size problems and missing responses found in actual runs |

## 7. System architecture

I built a Python-based system that processes performance data and unstructured content data, and connected it to external AI APIs.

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

## 8. Example of evaluation results

The following is a fictional case written to explain the evaluation structure. It is not client data or an actual model result.

The integrated reading item is a design example of the later integrated evaluation function.

**Tumbler video A**

- Quantitative result: At or above baseline
- Sample sufficiency: Sufficient
- AI content analysis: Opening compares heat retention in a demo
- Expected response: High
- Example integrated reading: Performance and AI reading agree

**Tumbler image B**

- Quantitative result: Below baseline
- Sample sufficiency: Sufficient
- AI content analysis: Built around product colors, benefits weakly conveyed
- Expected response: High
- Example integrated reading: Review possible AI overestimate

**Tumbler video C**

- Quantitative result: On hold
- Sample sufficiency: Insufficient
- AI content analysis: Built around usage scenes, product appears late
- Expected response: Low
- Example integrated reading: Re-evaluate after more data

## 9. Implementation and use at work

| Function | Implementation status | Actual execution and use |
|---|---|---|
| Engine 01: quantitative performance evaluation | Implemented | — |
| Engine 02: multimodal AI creative analysis | Implemented for the benchmark | Analyzed real ad creatives |
| Blind benchmark of AI models | Implemented | Compared Claude and OpenAI models |
| Use of creative evaluation results | Not applicable | Used in actual work |
| Engine 03: integrated quantitative and qualitative evaluation | Design complete | Code not implemented |
| Integrated automation of the whole process | Not implemented | Future development |

Through this project I separated ad creative evaluation into quantitative judgment and AI-based content analysis, and built the evaluation criteria and model validation procedure into a system.

## 10. Scope of disclosure

To protect client information and business confidentiality, real ad creatives, ad performance data, model-by-model results, internal evaluation criteria, thresholds and source code are not disclosed.

This portfolio does not present model accuracy or quantitative business improvement figures.
