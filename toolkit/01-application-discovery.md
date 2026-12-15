---
title: "Template 1: Application discovery questionnaire"
part: K
order: 1
stage: "Stage 1 · Discovery"
owner: "AO"
summary: "Everything a team must know about an application before anyone proposes AI for it: what it does, who depends on it, how it's built and changed, and who still understands it."
---

# Template 1: Application discovery questionnaire

## Purpose
To describe an existing application well enough that the board can judge an AI proposal for it. Most failed AI projects on legacy systems fail on something nobody wrote down: a nightly batch, an undocumented consumer, or the one person who knows the rules.

**Stage:** 1, Discovery (before G1). **Owner:** application owner (AO). **Reviewed by:** EA and OPS at G1.

## Fields
| ID | Field | Type | Required | Guidance |
|---|---|---|---|---|
| app_id | Application ID | text | [Mandatory] | The ID in the organization's application inventory |
| app_name | Application name | text | [Mandatory] | |
| business_purpose | Business purpose | long text | [Mandatory] | What the business would lose if it stopped for a day, in two or three sentences |
| business_owner | Business process owner | role | [Mandatory] | A named role, not a team |
| app_owner | Application owner | role | [Mandatory] | |
| users | Users and volumes | long text | [Mandatory] | Who uses it, how many, and peak periods |
| technology | Technology stack | list | [Mandatory] | Languages, platforms, databases, hosting (cloud or on-premises) |
| age | Year first in production | number | [Optional] | |
| interfaces | Inbound and outbound interfaces | list | [Mandatory] | Every system that sends to or reads from it, including files and batch jobs |
| batch_schedule | Batch and scheduled processing | long text | [Conditional] | Mandatory if any batch runs; include timing windows |
| data_classes | Data classes held | choice (D0 / D1 / D2 / D3 / D4) | [Mandatory] | The highest class, per the LIFT taxonomy |
| system_of_record | Is it a system of record? | yes/no | [Mandatory] | Whether other systems treat its data as the truth |
| change_process | How changes are made today | long text | [Mandatory] | Source control, pipeline, test environments, release frequency |
| documentation | State of documentation | choice (current / partial / outdated / none) | [Mandatory] | |
| knowledge_holders | Knowledge holders | list | [Mandatory] | Named roles who understand the business rules, and whether they're near retirement or leaving |
| known_pain | Known problems | long text | [Mandatory] | Incidents, backlog, slow changes, costs; facts, not opinions |
| regulatory | Regulatory scope | long text | [Conditional] | Mandatory if any law or regulator applies to the application or its data |
| salesforce | Salesforce involvement | yes/no | [Mandatory] | Triggers the SF and SFTA roles |

## Instructions
1. Fill it in with the people who run the application, not from the inventory alone.
2. List every interface, including the ones "nobody uses any more". Unused interfaces are confirmed from logs, not memory.
3. Write facts about pain points, such as incident counts, backlog size and cycle times, so the baseline (Template 2) can measure them.
4. If a field can't be answered, write why. "Unknown" is a finding that goes to G1.

## Example (illustrative)
*Corvalle Bank is fictional. Every value is illustrative.*

| Field | Example |
|---|---|
| Application ID | CB-0042 |
| Application name | Deposit ledger (DLG) |
| Business purpose | Posts every deposit and withdrawal for retail accounts and produces end-of-day balances. If it stopped for a day, branch and online balances would be wrong and interest wouldn't accrue. |
| Business process owner | Head of Retail Deposit Operations |
| Application owner | Core Banking Platform Manager |
| Users and volumes | No direct users; read by 14 systems; about 2 million postings on a normal day, three times that at month-end |
| Technology stack | COBOL, CICS, VSAM files, DB2, JCL batch, on-premises mainframe |
| Year first in production | 1991 |
| Inbound and outbound interfaces | Card switch (inbound file), online banking (CICS transaction), general ledger (outbound batch file), statements (outbound), regulatory reporting (outbound), 9 others listed in the attachment |
| Batch and scheduled processing | End-of-day batch 22:00–02:30; month-end interest run adds 90 minutes |
| Data classes held | D3 |
| Is it a system of record? | Yes |
| How changes are made today | Source in a library manager; four releases a year; one shared test environment booked weeks ahead |
| State of documentation | outdated |
| Knowledge holders | Two senior engineers who know the interest rules; one plans to retire within 18 months |
| Known problems | Each interest-rule change takes about 11 weeks; 6 production incidents last year traced to batch timing |
| Regulatory scope | Banking regulator record-keeping; deposit insurance reporting; privacy law |
| Salesforce involvement | No |
