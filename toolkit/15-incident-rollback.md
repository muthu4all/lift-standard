---
title: "Template 15: AI incident and rollback procedure"
part: K
order: 15
stage: "Stage 10 · Monitor"
owner: "OPS (SEC for security incidents)"
summary: "What happens when an AI feature misbehaves: how it's detected and classified, when to degrade or switch it off, how pending actions are held, how to roll back to the pinned version, who is told, and how the cause is found without blaming the flag."
---

# Template 15: AI incident and rollback procedure

## Purpose
To make the first hour of an AI incident boring. The procedure is written before go-live, rehearsed, and used as the record during and after the incident.

**Stage:** 10 (written before G5). **Owner:** production support (OPS). **Security incidents:** SEC becomes accountable (Sitting 11, RACI note 3).

## Fields
| ID | Field | Type | Required | Guidance |
|---|---|---|---|---|
| incident_id | Incident ID | text | [Mandatory] | |
| opp_id | Use case ID | text | [Mandatory] | |
| detected | Detected by and when | text | [Mandatory] | Alert, sample, complaint, user report |
| kind | Kind | choice (quality / security / cost / availability / fairness / legal) | [Mandatory] | |
| severity | Severity | choice (1 / 2 / 3 / 4) | [Mandatory] | The organization's own scale |
| switch_position | Off switch position set | choice (on / degrade / off) | [Mandatory] | With the time and who set it |
| pending_actions | Pending AI actions | long text | [Conditional] | Mandatory for A3 and above: held, listed, decided by a person |
| rollback | Rollback | long text | [Mandatory] | What was rolled back (prompt, model, tool, index), to which version, when |
| legacy_ok | Legacy path confirmed working | yes/no | [Mandatory] | |
| affected | Who and what was affected | long text | [Mandatory] | Customers, records, decisions; with counts |
| remedy | Remedy for those affected | long text | [Conditional] | Mandatory where people or records were affected |
| notified | Who was told | list | [Mandatory] | Internal, regulators, customers, where required |
| cause | Cause | long text | [Mandatory] | Found in a blameless review |
| actions | Follow-up actions | list | [Mandatory] | With owners and dates |
| reenable | Re-enable decision | long text | [Mandatory] | Who decided, on what evidence (Sitting 8, R3 rule 6) |
| cost | Cost of the incident | money | [Mandatory] | Formula 9, actual |

## Instructions
1. Degrade or switch off first, investigate second. Nobody needs approval to use the off switch.
2. Hold pending actions; never drop them or let them complete silently.
3. Roll back the artifact that changed, if you know it. If not, roll back the model and prompt to the last version that passed release evaluation.
4. Confirm the legacy path works before closing the first hour.
5. Re-enabling is a decision, logged with its reason.

## Example (illustrative)
*Velmora Public Services is a fictional public agency. Every value is illustrative.*

| Field | Example |
|---|---|
| Incident ID | VPS-INC-311 |
| Use case ID | VPS-OPP-04 routing of benefit inquiries (A2: AI suggests a queue, staff confirm) |
| Detected by and when | Weekly sample, Tuesday 09:40: 14% of housing-benefit inquiries suggested to the general queue, against 2% the week before |
| Kind | quality |
| Severity | 3 |
| Off switch position set | degrade, 09:55, by the contact center operations lead: suggestions hidden, staff route by hand |
| Pending AI actions | none (A2) |
| Rollback | None needed for prompt or index (unchanged). The gateway's version check had failed open after a configuration change, and the provider's model update reached production. Pinned model version restored 11:20 |
| Legacy path confirmed working | yes, manual routing confirmed 10:05 |
| Who and what was affected | 212 inquiries routed late by up to one working day; no decisions on benefits were affected |
| Remedy for those affected | Inquiries reprioritized; 37 residents with deadlines within five days contacted by phone |
| Who was told | Service director; data protection officer (no personal-data breach); internal audit |
| Cause | Provider-side model update not caught because the version check failed open; release evaluation would have flagged the drop |
| Follow-up actions | Version check fails closed (AI platform, 2 weeks); alert on mismatch added to Template 14 (OPS, 1 week); rehearse a provider update in the next drill |
| Re-enable decision | Re-enabled Thursday by the use-case owner after release evaluation passed on the pinned version and a day of shadow suggestions matched staff routing |
| Cost of the incident | $6,800 (staff time, overtime for callbacks) |
