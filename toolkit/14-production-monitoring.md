---
title: "Template 14: AI production monitoring checklist"
part: K
order: 14
stage: "Stage 10 · Monitor"
owner: "OPS + SRE"
summary: "What to watch once an AI feature is live: quality from a human sample, drift, overrides, cost, latency, incidents and complaints, each with an owner, a threshold and what happens when it's crossed."
---

# Template 14: AI production monitoring checklist

## Purpose
To make sure someone notices when an AI feature gets worse, more expensive or less trusted, and that noticing leads to action. Test sets age; production sampling is how quality is known after go-live (Sitting 8, Q1 rule 5).

**Stage:** 10, Monitor (set up before G5). **Owner:** production support (OPS) with SRE and the AI platform.

## Fields
| ID | Field | Type | Required | Guidance |
|---|---|---|---|---|
| opp_id | Use case ID | text | [Mandatory] | |
| quality_sample | Human quality sample | long text | [Mandatory] | Size, frequency, who reviews |
| quality_threshold | Quality thresholds | list | [Mandatory] | The same dimensions as at release |
| drift | Drift signals | list | [Mandatory] | Input mix, output length, refusal rate, retrieval hit rate |
| overrides | Override and edit rates | text | [Conditional] | Mandatory for A1 and above |
| cost | Cost per task and total, against budget | text | [Mandatory] | |
| latency | Latency and error rates | text | [Mandatory] | |
| model_version | Model version check | yes/no | [Mandatory] | Mismatch with the pinned version alerts |
| incidents | Incident and complaint feeds | list | [Mandatory] | |
| fairness | Outcome comparison across groups | text | [Conditional] | Mandatory for N1 and N2, where lawful |
| circuit_breaker | Circuit breakers for R2 automation | yes/no | [Conditional] | Mandatory if the use case runs R2 actions |
| alerts | Alerts, owners and responses | list | [Mandatory] | For each signal: threshold, owner, first action |
| review_cadence | Review cadence | text | [Mandatory] | Feeds G6 (Template 16) |
| dashboards | Dashboards | list | [Mandatory] | |

## Instructions
1. For each signal, write the threshold and the first action before go-live.
2. Read the human sample every period, even when nothing has alerted.
3. Watch both kinds of trust failure: people accepting everything (edit rate falling to zero) and people ignoring the tool (acceptance falling).
4. Feed every finding into the next G6 review.

## Example (illustrative)
*Larkmere is fictional. Every value is illustrative.*

| Field | Example |
|---|---|
| Use case ID | LM-OPP-07 |
| Human quality sample | 100 sent replies a week, reviewed by two senior agents in rotation |
| Quality thresholds | Acceptable without major edit at least 70%; wrong policy statements at most 2%; zero disclosures |
| Drift signals | Case-type mix; draft length; share of drafts citing an article; articles older than review date reaching the index |
| Override and edit rates | Edit distance per draft; share sent with no edit (alert if above 60%, a sign of skimming) |
| Cost per task and total, against budget | Weekly; alert at 80% of the quarterly budget |
| Latency and error rates | Draft in under 6 seconds for 95% of requests; error rate under 1% |
| Model version check | yes |
| Incident and complaint feeds | Service incidents; customer complaints mentioning wrong information; agent feedback |
| Outcome comparison across groups | n/a (N0) |
| Circuit breakers for R2 automation | n/a (no R2 actions) |
| Alerts, owners and responses | Wrong-policy rate above 3%: service operations lead, switch to degrade and open an incident. Disclosure: security on-call, switch off, incident procedure. Unsent edit rate above 60%: team leads, refresher on review |
| Review cadence | Monthly operations review; quarterly G6 with the board (High) |
| Dashboards | Quality sample; cost; latency; edits and overrides |
