**English** | [日本語](README_JA.md) | [한국어](README_KO.md) · [← All projects](../../README.md)

# Ad Performance Report Automation

### Standardizing data processing rules and improving recurring performance reporting

A business automation project to improve the repetitive data extraction, validation and report writing involved in analyzing ad and sales data.

I defined data processing rules and performance evaluation rules, implemented a Python-based report generation process, and used it in actual recurring performance reporting at work.

## 1. Background and problem definition

Producing ad performance and sales reports requires extracting various data, cross-checking the totals and arranging them in a set report format.

In particular, when aggregation periods and metric definitions are inconsistent, report figures can differ even when the same performance is analyzed.

The main improvement tasks were:

- Reducing repetitive extraction and arrangement of ad and sales data
- Standardizing aggregation rules for monthly and weekly reports
- Checking the consistency of performance metrics and managing errors
- Keeping report formats and analysis criteria consistent
- Separating repetitive report writing from the operating decisions of the person in charge

## 2. Automated process

I divided the existing reporting work into data extraction, consistency check, report generation, rule-based performance analysis and review by the person in charge, and automated the repetitive parts.

```mermaid
flowchart TD
    DB[("Ads and sales database")] -- Read only --> EX["Extract"]
    EX --> CHK{"Totals match?"}
    CHK -- No --> ERR["Report failure"]
    CHK -- Yes --> XL["Fill Excel report"]
    XL --> DR["Rule-based comment drafts"]
    DR --> HM(["Owner writes actions"])
```

| Step | Main work |
|---|---|
| Data extraction | Query ad and sales data |
| Consistency check | Check totals and whether aggregated data match |
| Report generation | Enter performance data into a standard Excel format |
| Analysis draft | Generate judgment and comment drafts from predefined evaluation rules |
| Review | The person in charge reviews the analysis and writes follow-up actions |

## 3. Standardization and implementation

### Data processing rules

- Separate data sources and aggregation rules for monthly and weekly reports
- Documented metric handling rules that consider attribution periods and possible double counting
- Data with unclear classification is not processed arbitrarily but marked for the person in charge to check

### Consistency checks and error handling

- Consistency checked by cross-checking totals
- Errors handled and notified when data do not match
- Reports generated after aggregated results are validated

### Report writing automation

- Uses a standard Excel report format
- Keeps the original template and creates a new result file
- Generates analysis comments and judgment drafts from predefined evaluation rules

### Role of the person in charge

- Review the automatically generated analysis
- Set the ad operating direction and follow-up plan
- Judge exceptions and items that need further analysis

## 4. Main deliverables

I implemented generation of the Excel-based reports needed for recurring ad performance and sales analysis.

- Monthly ad performance and sales report
- Weekly ad performance report
- Month-to-date performance report
- Campaign-by-campaign comparison
- Detailed performance by keyword and product
- Rule-based analysis comment drafts

## 5. Report example

The following is fictional data to explain the report structure and analysis method. It is not actual ad performance.

| Item | Sample Campaign A | Sample Campaign B |
|---|---|---|
| Previous period ROAS | 3.1 | 2.9 |
| Current period ROAS | 3.8 | 1.7 |
| Analysis draft | Consider scaling up | Ad efficiency needs improvement |
| Follow-up action | Written by owner | Written by owner |

The analysis draft is generated from performance metrics and predefined evaluation rules, while decisions on budget and campaign improvement are made by the person in charge.

## 6. Implementation and use at work

| Function | Implementation and use |
|---|---|
| Ad and sales data extraction | Implemented |
| Data consistency check | Implemented |
| Monthly, weekly and month-to-date report generation | Implemented |
| Rule-based analysis comment generation | Implemented |
| Recurring reporting work | Applied in actual work |
| Follow-up operating actions | Done by the person in charge |

This project is a rule-based business automation system that does not use an LLM.

I separated work that needs AI from work that rules can handle, and focused on automating data processing and repetitive document generation.

This portfolio does not present quantitative time savings or business results.

## 7. Scope of disclosure

Actual ad and sales data, client information, internal metrics and evaluation criteria, database structure, SQL and source code are not disclosed.

The process and report example in this document were written separately for publication.
