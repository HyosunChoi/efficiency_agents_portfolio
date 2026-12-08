**English** | [日本語](README_JA.md) | [한국어](README_KO.md) · [← All projects](../../README.md)

# Content Production Workflow — Two AI Models Draft and Review, People Approve

An agentic workflow project designed around operational needs at work. This page covers
its design, implementation and run-based verification.

## 1. Business problem

Moving prompts and outputs between AI tools by hand is slow, and review criteria drift
from one conversation to the next. I turned the process into a workflow with defined
roles, checks and stop conditions.

## 2. Workflow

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

Plan approval is a step that can be switched on per request.

## 3. Design points

| Topic | Design |
|---|---|
| Role separation | In principle, one model plans and reviews while the other drafts and revises |
| Two-layer review | Rule checks (banned expressions, unverified claims, item count) plus a contextual model review |
| Regression check | After revision, checks whether previously fixed problems have returned |
| Decision gate | If a required decision is missing, it stops and asks instead of guessing |
| Version-bound approval | Final sign-off applies to one version; any change voids it |
| Stop conditions | Revision limit, model call limit, time limit, user stop and resume |
| Safety | Model tools are disabled or read-only; there is no publishing or payment function |
| Input isolation | Confirmed through testing that personal settings were leaking into model input, and fixed the issue |

## 4. System architecture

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

Built with the Python standard library, a local web UI, Claude Code CLI and Codex CLI.

## 5. Example with fictional data

A fictional example for illustration; not an actual run.

| Step | Example |
|---|---|
| Request | "Write one blog draft introducing a desk lamp" |
| Rule check | A battery life figure with no source is flagged |
| Revision | The figure is removed and the sentence rewritten around usage |
| Sign-off | A person reads the revised draft and confirms it |

## 6. Verification and current scope

- The flow from planning to review and revision was run and verified with real AI models, including test and practice runs.
- Output is a plan and a text draft. Image and video production, publishing and performance collection are not implemented.
- Step transitions are controlled by code; this is not a fully autonomous agent.
- Content quality and business results were not measured.
