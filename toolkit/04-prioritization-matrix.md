---
title: "Template 4: AI use case prioritization matrix"
part: K
order: 4
stage: "Stage 4 · Prioritize"
owner: "BPO"
summary: "Five risk gates every idea must pass before it's scored, then a simple value-by-feasibility score with written reasons, so the board can compare ideas without a big saving buying its way past a hard risk."
---

# Template 4: AI use case prioritization matrix

## Purpose
To rank opportunities in a way the board can defend. The five risk gates (Sitting 6, P1) come **first**: an idea that fails one isn't scored, however large its benefit.

**Stage:** 4, Prioritize (closes at G2). **Owner:** the use-case owner (UCO), often the BPO, with EA, FIN, SEC and DG. **Reviewed by:** the G2 approver for the risk class.

<!--fig:priority-->
```mermaid
quadrantChart
  title Value and feasibility, after the risk gates
  x-axis Low feasibility --> High feasibility
  y-axis Low value --> High value
  quadrant-1 Do first
  quadrant-2 Prepare, then do
  quadrant-3 Drop or park
  quadrant-4 Quick help, small value
```

## Fields
| ID | Field | Type | Required | Guidance |
|---|---|---|---|---|
| opp_id | Opportunity ID | text | [Mandatory] | From Template 3 |
| gate_owner | Gate 1 · Named use-case owner | yes/no | [Mandatory] | A named UCO who accepts accountability |
| gate_data | Gate 2 · Data use allowed | yes/no | [Mandatory] | DG approves this data class for this purpose |
| gate_appetite | Gate 3 · Within risk appetite | yes/no | [Mandatory] | The risk class is within the organization's appetite for this application |
| gate_floor | Gate 4 · Floors applied | yes/no | [Mandatory] | Yes once any taxonomy floor that applies has set the class (Sitting 4, §3.5) |
| gate_non_ai | Gate 5 · No better non-AI alternative | yes/no | [Mandatory] | No rule, search or script gives most of the benefit for much less cost or risk |
| value_score | Value score (1–5) | number | [Conditional] | Only if all five gates are yes |
| value_reason | Value reason | long text | [Conditional] | Why that score, with numbers from Templates 2 and 13 |
| feasibility_score | Feasibility score (1–5) | number | [Conditional] | Data readiness, integration pattern, skills, time |
| feasibility_reason | Feasibility reason | long text | [Conditional] | |
| risk_class | Provisional risk class | choice (Low / Medium / High / Critical) | [Mandatory] | From Template 5 |
| quadrant | Quadrant | choice (do first / prepare, then do / quick help / drop or park) | [Conditional] | |
| decision | Decision | choice (proceed / prepare / park / reject) | [Mandatory] | |
| decided_by | Decided by | role | [Mandatory] | The G2 approver for the risk class |
| dissent | Dissent | long text | [Optional] | Recorded if any approver disagreed |

## Instructions
1. Answer the five gates first, with evidence (Sitting 6, P1). Any "no" stops scoring; the decision is "prepare" (fix the gap) or "reject".
2. Score value and feasibility from 1 to 5 against the definitions the board publishes. Always write the reason; a score without a reason isn't accepted at G2.
3. Score ideas together in one session, so they're compared with each other, not each with a hope.
4. Risk class doesn't change the score. It changes the controls and the approver.

## Example (illustrative)
*Larkmere is fictional. Three ideas from one session; every value is illustrative.*

| Field | LM-OPP-07 drafted replies | LM-OPP-03 refund approvals by AI | LM-OPP-11 test generation for the storefront |
|---|---|---|---|
| Gate 1 · Named use-case owner | yes | yes | yes |
| Gate 2 · Data use allowed | yes | yes | yes |
| Gate 3 · Within risk appetite | yes | **no**: refusing a refund is N2, so High by floor, and Larkmere's appetite excludes AI refusals until a contest route exists | yes |
| Gate 4 · Floors applied | yes | yes (N2 floor → High) | yes |
| Gate 5 · No better non-AI alternative | yes | yes | yes |
| Value score (1–5) | 4 | not scored | 3 |
| Value reason | Overflow contract cost and first-reply time at peak | | Regression testing takes 3 days per release |
| Feasibility score (1–5) | 4 | not scored | 4 |
| Feasibility reason | Pattern 1 in the service console; approved articles exist | | Existing test framework; code is D2 |
| Provisional risk class | High | High | Medium |
| Quadrant | do first | | do first |
| Decision | proceed | prepare (design the contest route, then return) | proceed |
| Decided by | Board (two-thirds) | Board | Board (majority) |
| Dissent | SAL: wanted refund approvals first | | |
