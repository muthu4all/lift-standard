---
title: "Template 10: AI production readiness checklist"
part: K
order: 10
stage: "Stage 8 · Readiness (closes at G5)"
owner: "OPS"
summary: "The checklist operations signs before an AI feature goes live: controls for its risk class in place, evaluation passed, runbooks and on-call ready, costs tagged, and the off switch tested by the people who will use it."
---

# Template 10: AI production readiness checklist

## Purpose
To make sure the people who will run the feature agree they can run it. OPS acceptance can't be outvoted (charter §3.4). This checklist is how OPS decides.

**Stage:** 8, Readiness (closes at G5). **Owner:** production support (OPS). **Approved by:** the G5 approver for the risk class.

## Fields
| ID | Field | Type | Required | Guidance |
|---|---|---|---|---|
| opp_id | Use case ID | text | [Mandatory] | |
| risk_class | Confirmed risk class | choice (Low / Medium / High / Critical) | [Mandatory] | |
| controls_done | Mandatory controls for the class in place | yes/no | [Mandatory] | Each control listed with its evidence |
| pilot_result | G4 result | text | [Mandatory] | Reference and outcome |
| eval_passed | Release evaluation passed | yes/no | [Mandatory] | Pipeline gates 3 and 4 (Sitting 9, H2) |
| register | Register entry complete | yes/no | [Mandatory] | Owner, class, versions, kill switch |
| runbooks | Runbooks written and tested | yes/no | [Mandatory] | Including the incident procedure (Template 15) |
| on_call | On-call arrangements | long text | [Mandatory] | Who, when, escalation |
| kill_switch | Off switch tested by OPS | yes/no | [Mandatory] | Date, who, result |
| monitoring | Monitoring and alerts live | yes/no | [Mandatory] | From Template 14 |
| cost_tags | Costs tagged to the use case | yes/no | [Mandatory] | |
| capacity | Capacity and rate limits checked | yes/no | [Mandatory] | Including provider quotas at peak |
| rollout | Rollout plan | long text | [Mandatory] | Staged, with stop conditions |
| support_ready | Support teams briefed | yes/no | [Mandatory] | Including what to tell users |
| shadow | Shadow run completed | yes/no | [Conditional] | Mandatory for High and Critical |
| accessibility | Accessibility tested | yes/no | [Conditional] | Mandatory for user-facing changes |
| ops_accepts | OPS accepts | yes/no | [Mandatory] | |
| approvers | Approved by | list | [Mandatory] | |

## Instructions
1. Every "yes" needs evidence: a link, a test record or a log entry.
2. OPS runs the off switch test itself. A demonstration by the build team doesn't count.
3. Check provider rate limits against peak volume, not average.
4. If OPS doesn't accept, the release doesn't happen. Record the reasons and what would change the answer.

## Example (illustrative)
*Larkmere is fictional. Every value is illustrative.*

| Field | Example |
|---|---|
| Use case ID | LM-OPP-07 |
| Confirmed risk class | High |
| Mandatory controls for the class in place | yes, 12 controls listed with evidence links |
| G4 result | Pilot met all four criteria; first reply time down 41% against comparison (illustrative) |
| Release evaluation passed | yes, gates 3 and 4 green on release 1.0 |
| Register entry complete | yes |
| Runbooks written and tested | yes, three runbooks; incident procedure LM-INC-07 rehearsed |
| On-call arrangements | Service operations first line; AI platform second line in business hours; vendor support contract for the gateway |
| Off switch tested by OPS | yes, 28 May by the service operations lead: off in 40 seconds, degrade in 35 |
| Monitoring and alerts live | yes |
| Costs tagged to the use case | yes |
| Capacity and rate limits checked | yes, peak of 900 drafts an hour against a quota of 3,000 |
| Rollout plan | 25% of agents for two weeks, then 60%, then all; stop conditions as in the pilot |
| Support teams briefed | yes |
| Shadow run completed | yes, two weeks drafting silently for 40 agents, sampled daily |
| Accessibility tested | yes, console panel tested with a screen reader and keyboard only |
| OPS accepts | yes |
| Approved by | Board (two-thirds) with OPS acceptance |
