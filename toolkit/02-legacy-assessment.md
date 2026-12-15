---
title: "Template 2: Legacy application assessment checklist"
part: K
order: 2
stage: "Stage 2 · Baseline"
owner: "EA"
summary: "A checklist that turns discovery into a measured baseline: the numbers that any AI benefit will later be compared against, and the technical facts that decide which integration pattern is possible."
---

# Template 2: Legacy application assessment checklist

## Purpose
To record the **baseline** (the before numbers of the before-and-after method, Sitting 10) and the technical facts that limit how AI can be plugged in. No benefit can be claimed later for a metric that has no baseline here.

**Stage:** 2, Baseline (closes at G1). **Owner:** EA, with the AO. **Reviewed by:** QA and FIN at G1.

## Fields
| ID | Field | Type | Required | Guidance |
|---|---|---|---|---|
| app_id | Application ID | text | [Mandatory] | From Template 1 |
| baseline_period | Baseline period | text | [Mandatory] | Start and end dates; at least one full business cycle |
| lead_time | Change lead time | text | [Mandatory] | Median and range, with how it was measured |
| deploy_frequency | Deployment frequency | text | [Mandatory] | |
| change_fail_rate | Change fail rate | percent | [Mandatory] | |
| recovery_time | Failed deployment recovery time | text | [Mandatory] | |
| incidents | Production incidents in the period | number | [Mandatory] | With severity breakdown |
| defects | Defects found in production | number | [Mandatory] | |
| test_automation | Share of regression tests automated | percent | [Mandatory] | "None" is a valid answer |
| maintenance_cost | Annual maintenance cost | money | [Mandatory] | Formula 7, Sitting 10 |
| apis_available | APIs or events available | yes/no | [Mandatory] | If yes, list them |
| replica_possible | Read replica or data feed possible | yes/no | [Mandatory] | |
| patterns_possible | Integration patterns possible | list | [Mandatory] | Pattern 1, 2 or 3, each with a reason |
| test_env | Test environment availability | long text | [Mandatory] | |
| obsolescence | Technical risks | long text | [Mandatory] | Unsupported versions, skill scarcity, vendor end-of-life |
| process_metrics | Business process metrics | long text | [Conditional] | Mandatory for product (P) or operations (O) use cases: cycle times, volumes, error rates of the business process |
| gaps | Metrics that couldn't be measured | long text | [Mandatory] | And what will be done about it |

## Instructions
1. Use the same definitions that will be used after go-live. Write the definition next to each number.
2. Prefer data from systems (pipeline, ticketing, monitoring) over estimates. Mark estimates as estimates.
3. Record ranges, not only averages. A month-end peak matters more than a quiet Tuesday.
4. If a metric can't be measured, say so in "gaps". G1 decides whether the use case can proceed without it.

## Example (illustrative)
*Corvalle Bank is fictional. Every value is illustrative.*

| Field | Example |
|---|---|
| Application ID | CB-0042 |
| Baseline period | 1 Jan to 30 Jun, including two quarter-ends |
| Change lead time | Median 63 days from approved request to production; range 41–102 |
| Deployment frequency | Quarterly, plus 3 emergency fixes |
| Change fail rate | 18% (4 of 22 changes needed a fix or rollback) |
| Failed deployment recovery time | Median 9 hours |
| Production incidents in the period | 3 (1 severity 2, 2 severity 3) |
| Defects found in production | 7 |
| Share of regression tests automated | 0%; manual test scripts only |
| Annual maintenance cost | $1.9 million including mainframe allocation |
| APIs or events available | No; CICS transactions and batch files only |
| Read replica or data feed possible | Yes; nightly DB2 extract already exists for reporting |
| Integration patterns possible | Pattern 1 yes (read the extract and source code); pattern 2 no (no APIs); pattern 3 later, one capability at a time |
| Test environment availability | One shared environment, booked 3–5 weeks ahead |
| Technical risks | Two knowledge holders; COBOL skills scarce locally |
| Metrics that couldn't be measured | Time spent understanding code before a change; to be sampled by asking engineers to log it for 6 weeks |
