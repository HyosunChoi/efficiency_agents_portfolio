**English** | [日本語](README_JA.md) | [한국어](README_KO.md)

# AI & AX Portfolio — Business Process Automation and Agentic Workflows

**Hyosun Choi**

My background is in data-driven business planning and digital service planning, and I am
now extending it into AI transformation (AX). These three projects show how I define an
operational problem, design the rules and workflow around it, and implement the solution
with AI coding tools.

## Projects

### [Creative Evaluation Agent](projects/creative-evaluation/README.md)

**Business question:** Which ad creative works, and why?

**What I did:** Designed a quantitative and qualitative evaluation framework, built a Python evaluation engine and multimodal AI analysis, ran a blind Claude vs OpenAI benchmark on real creatives, and applied the results at work. Also designed the integrated evaluation workflow.

### [Content Production Workflow](projects/content-workflow/README.md)

**Business question:** How can AI models draft and check content without manual hand-offs?

**What I did:** Designed an agentic workflow based on operational needs at work, then built and verified it: two AI models plan, draft, review and revise, with human approval and clear stop conditions.

### [Report Automation](projects/report-automation/README.md)

**Business question:** How can recurring ad performance reporting be standardized?

**What I did:** Standardized the process and automated data extraction, validation and rule-based Excel reporting. Used for actual reporting at work.

## My role

- **Problem definition:** analyzed day-to-day operations and identified where judgment was repetitive or inconsistent
- **Requirements and business logic:** defined requirements and turned judgment criteria into explicit rules
- **Workflow design:** decided what code, AI and people each handle, and where approval is needed
- **Implementation:** built the solutions in Python using AI coding tools, and verified the behavior

## How I design AI into a process

| Type of work | Handled by |
|---|---|
| Calculation, rule-based judgment, step transitions | Code |
| Reading images and video, writing, content review | AI |
| Judgment without agreed criteria, approvals, spending | People |

- Unknown values are flagged for checking, not guessed.
- AI output is validated before it is used.
- Paid or repeated model calls are subject to approval steps or limits.

## Scope of disclosure

To protect client information and business confidentiality, this portfolio does not
include real ad creatives, performance data, analysis results, internal evaluation
criteria or source code. Diagrams were redrawn for publication, and all example data is
fictional.
