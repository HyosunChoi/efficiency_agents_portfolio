**English** | [日本語](README_JA.md) | [한국어](README_KO.md) · [← All projects](../../README.md)

# AI-based Content Production Workflow

### Multiple AI models working together with a review system for outputs

An agentic workflow project designed to make content production more efficient and its outputs more consistent.

I gave multiple AI models planning, drafting and review roles, and designed and implemented an execution system that includes iterative revision based on results and user approval.

## 1. Background and problem definition

With the previous way of using AI, a person had to pass prompts and outputs by hand at every planning, drafting and review step.

This created repetitive manual work, and it was hard to keep the working context and review criteria consistent.

The main improvement tasks were:

- Automating the hand-off of prompts and outputs between AI tools
- Defining roles and responsibilities for planning, drafting and review
- Standardizing quality review criteria for outputs
- Building an iterative revision process based on review results
- Controlling AI execution through user approval and stop conditions

To address these, I defined each AI model's role, the work procedure, review criteria, and revision and stop conditions, and connected the whole of content production into one workflow.

## 2. Agentic workflow design

I divided content production into planning, drafting, review, revision and final approval, and assigned a suitable actor to each step.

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

### How each step works

- **Request intake:** the system checks user requirements and required decisions
- **Content planning:** AI Model A plans the content and its direction according to the purpose of the request
- **Plan approval:** where needed, the user reviews and approves the plan
- **Content drafting:** AI Model B writes the draft following the planned direction
- **Review:** the system and AI Model A run rule-based checks and a contextual quality review
- **Iterative revision:** AI Model B revises the output based on the review, and it is reviewed again
- **Final approval:** the user reviews and approves the final output

The plan approval step can be applied optionally, depending on the request.

## 3. Key design and implementation elements

### Role assignment and orchestration across AI models

- Separate roles for the planning and review model and the drafting and revision model
- Model calls and step transitions managed by work state and execution conditions
- Defined inputs, outputs and hand-offs for each step

### Output review and quality control

- Rule-based checks for banned expressions, unverified information, requested item count and similar
- A two-layer review that adds contextual review by AI
- Up to two rounds of revision based on review results
- Checks whether previously resolved problems recur during revision

### User decisions and approval

- When a required condition or judgment criterion is missing, the user is asked instead of the workflow proceeding on its own
- Each approval is tied to a specific output version
- A change to the output voids the earlier approval

### AI execution control and stability

- Limits on revisions, model calls and execution time
- Defined conditions for user stop and resume
- Restricted tool permissions for AI models
- No external publishing or payment functions
- Confirmed by experiment that personal settings were entering model input, and fixed it

## 4. System architecture

I built a local web interface that receives user requests and an orchestration module that manages work state.

Each AI model runs through its own model adapter, and the system manages work state, output versions, approvals and execution records.

```mermaid
flowchart TD
    U(["User"]) --> UI["Local web UI"]
    UI --> O["Orchestrator<br/>state machine and limits"]
    O --> C["Rule checks"]
    O --> A["Model adapters"]
    A --> CL["Claude Code CLI"]
    A --> CX["Codex CLI"]
    O --> FS[("Files: state, versions, approvals, logs")]
```

### Main technologies

- Python standard library
- Local web interface
- Claude Code CLI
- Codex CLI
- State-based workflow management
- Rule-based validation and user approval

## 5. Example of the work flow

The following is a fictional case written to explain the flow. It is not an actual AI result.

| Step | Example |
|---|---|
| User request | Draft blog content introducing a desk lamp |
| Content planning | Set the structure and direction to suit a product introduction |
| Content drafting | Write a blog draft based on the plan |
| Review | Find a battery life figure with no confirmed source |
| Revision | Remove the unverified figure and refocus on how to use the product |
| User approval | Review the revised content and confirm the final output |

## 6. Implementation and verification scope

Using real AI models, I ran and verified the flow from content planning through drafting, review and iterative revision.

| Function | Status |
|---|---|
| AI-based content planning | Implemented |
| AI-based content drafting | Implemented |
| Rule-based and AI-based review | Implemented |
| Iterative revision and stop conditions | Implemented |
| User approval and version control | Implemented |
| Image and video content production | Not implemented |
| External content publishing | Not implemented |
| Post-publication performance data collection | Not implemented |

The system manages step transitions based on predefined execution conditions and rules.

It is not a fully autonomous agent, but an agentic workflow in which multiple AI models collaborate according to procedures and approval criteria defined by a person.

It was developed during my employment with the aim of applying it to company work. This portfolio focuses on the experience of design, implementation and run-based verification, and presents no record of actual adoption or quantitative business results.

## 7. Scope of disclosure

This portfolio introduces the work structure and system design approach, rewritten for publication. Internal business information, actual outputs, original prompts and source code are not disclosed.
