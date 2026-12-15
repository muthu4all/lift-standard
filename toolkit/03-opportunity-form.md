---
title: "Template 3: AI opportunity identification form"
part: K
order: 3
stage: "Stage 3 · Opportunities"
owner: "BPO"
summary: "One page per idea: the problem in business terms, why AI and not a rule or a script, what the AI would do and how far on its own, and what success would look like in numbers that already have a baseline."
---

# Template 3: AI opportunity identification form

## Purpose
To capture an AI idea in a form the board can compare with others. It forces two questions early: *is this a problem worth solving*, and *is AI the right tool for it* (Sitting 4, §5).

**Stage:** 3, Opportunities. **Owner:** the business process owner (BPO), who usually becomes the use-case owner (UCO). Anyone may draft one. **Reviewed by:** the prioritization session (Template 4).

## Fields
| ID | Field | Type | Required | Guidance |
|---|---|---|---|---|
| opp_id | Opportunity ID | text | [Mandatory] | |
| title | Title | text | [Mandatory] | What changes, in plain words |
| app_id | Application(s) | list | [Mandatory] | From Template 1 |
| problem | Problem | long text | [Mandatory] | In business terms, with the baseline numbers from Template 2 |
| placement | Placement | choice (E / P / O) | [Mandatory] | Engineering, product or operations (Sitting 4) |
| ai_role | What the AI would do | long text | [Mandatory] | Concretely: which inputs, which outputs, who sees them |
| autonomy | Proposed autonomy | choice (A0 / A1 / A2 / A3 / A4) | [Mandatory] | Start low; step-ups come later |
| people_impact | People impact | choice (N0 / N1 / N2) | [Mandatory] | |
| data_classes | Data classes touched | choice (D0 / D1 / D2 / D3 / D4) | [Mandatory] | |
| why_ai | Why AI and not a rule, search or script | long text | [Mandatory] | Name the deterministic alternative and why it falls short |
| success_metrics | Success metrics | list | [Mandatory] | Each one must have a baseline in Template 2 |
| benefit_kind | Expected kind of benefit | choice (cash / converted capacity / released capacity / quality / mixed) | [Mandatory] | Sitting 10, I1 |
| users_affected | People who would use or be affected by it | long text | [Mandatory] | |
| workforce_effect | Effect on roles or workload | long text | [Conditional] | Mandatory if anyone's job, workload or measures change; brings in PPL |
| proposer | Proposed by | role | [Mandatory] | |

## Instructions
1. Write the problem first and the AI second. If the problem is weak, stop here.
2. Name the non-AI alternative honestly. "A rule would need maintaining" isn't enough; say why the rule can't do the job.
3. Choose the lowest autonomy that would still deliver the benefit.
4. Leave money estimates for Template 13. This form is about the problem and the fit.

## Example (illustrative)
*Larkmere is fictional. Every value is illustrative.*

| Field | Example |
|---|---|
| Opportunity ID | LM-OPP-07 |
| Title | Drafted first replies for customer service cases |
| Application(s) | Service org (Salesforce), order system, knowledge base |
| Problem | Median first reply takes 19 hours at peak; 40% of cases are order-status or return questions answered from the same sources; an overflow contractor handles peak volume |
| Placement | P |
| What the AI would do | Read the case, the order and approved knowledge articles; draft a reply in the agent's console; the agent edits and sends |
| Proposed autonomy | A2 |
| People impact | N0 |
| Data classes touched | D3 |
| Why AI and not a rule, search or script | Templates already exist but cover only 12% of cases; customers' questions vary in wording and often mix order status with a complaint |
| Success metrics | First reply time; reply acceptance without major edit; reopen rate; customer satisfaction on the case |
| Expected kind of benefit | mixed |
| People who would use or be affected by it | 160 service agents; customers writing in |
| Effect on roles or workload | No role change planned; overflow contract to be reduced if results hold; PPL informed |
| Proposed by | Head of Customer Service |
