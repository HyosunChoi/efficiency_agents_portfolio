**English** | [日本語](README_JA.md) | [한국어](README_KO.md) · [← All projects](../../README.md)

# Report Automation — Standardizing Recurring Ad Performance Reporting

An automation project used for actual reporting at work.

## 1. Business problem

Producing recurring ad and sales reports involves repeated extraction, cross-checking and
formatting, and small differences in data rules can change the numbers.

## 2. Process

```mermaid
flowchart TD
    DB[("Ads and sales database")] -- Read only --> EX["Extract"]
    EX --> CHK{"Totals match?"}
    CHK -- No --> ERR["Report failure"]
    CHK -- Yes --> XL["Fill Excel report"]
    XL --> DR["Rule-based comment drafts"]
    DR --> HM(["Owner writes actions"])
```

## 3. What I standardized

| Area | Design |
|---|---|
| Data sources | Monthly and weekly sources are kept separate and never mixed |
| Metric rules | Attribution windows and double-counting risks are documented |
| Validation | Totals are cross-checked and mismatches are reported as failures |
| Templates | The original template is left untouched; results go to a new file |
| Unknowns | Items that cannot be classified are marked for checking |
| Human work | Comments and judgments are drafted by rules; actions are written by the owner |

## 4. Deliverables

Excel reports in monthly, weekly and month-to-date formats, with campaign comparison and
keyword and product detail sheets.

## 5. Example with fictional data

Fictional figures for illustration; not actual performance.

| Campaign | Previous period | Current period | Draft judgment | Action |
|---|---|---|---|---|
| Sample campaign A | ROAS 3.1 | ROAS 3.8 | Consider expanding | (owner input) |
| Sample campaign B | ROAS 2.9 | ROAS 1.7 | Needs improvement | (owner input) |

## 6. Scope

This is rule-based automation; it does not use an LLM. Time savings and business effects
were not measured.
