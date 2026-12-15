---
title: "Template 16: AI continuous improvement review"
part: K
order: 16
stage: "Gate G6 · every review in Stage 10"
owner: "UCO"
summary: "The periodic review that decides whether an AI use case is kept, changed, suspended or retired: results against the business case, quality and incidents, cost, people's experience, risk class still right, and the decision with its reasons."
---

# Template 16: AI continuous improvement review

## Purpose
To keep every live AI use case **earning its place**. G6 is where results are compared with the business case, where the risk class is checked again, and where use cases are retired when they stop paying their way.

**Stage:** G6, at the cadence set for the risk class. **Owner:** the use-case owner (UCO). **Approved by:** the G6 approver for the risk class (Sitting 6).

<!--fig:improve-->
```mermaid
flowchart LR
  M[Monitor: samples, cost, incidents] --> R[G6 review]
  R -- keep --> M
  R -- modify --> D[Back to stage 5 design]
  D --> P[Pipeline: re-evaluate and release]
  P --> M
  R -- suspend --> S[Off switch, fix, re-enable decision]
  S --> M
  R -- retire --> X[Stage 11 retire]
```

## Fields
| ID | Field | Type | Required | Guidance |
|---|---|---|---|---|
| opp_id | Use case ID | text | [Mandatory] | |
| period | Review period | text | [Mandatory] | |
| outcomes | Outcomes against the business case | list | [Mandatory] | Each success metric: baseline, target, actual |
| economics | Economics update | text | [Mandatory] | Template 13 with production data |
| quality | Quality and incidents | long text | [Mandatory] | From Template 14 and Template 15 |
| people | Users' experience | long text | [Mandatory] | Feedback, trust signals, workload effects |
| risk_recheck | Risk class still right | yes/no | [Mandatory] | Template 5 revisited |
| waivers | Open waivers | list | [Conditional] | Mandatory if any exist; each renewed or closed |
| changes | Changes since the last review | list | [Mandatory] | Prompts, models, tools, data, with their evaluations |
| improvements | Improvement options | list | [Mandatory] | Including "less AI" where a rule now does the job |
| decision | Decision | choice (keep / modify / suspend / retire) | [Mandatory] | |
| reasons | Reasons | long text | [Mandatory] | |
| next_review | Next review | text | [Mandatory] | |
| approvers | Approved by | list | [Mandatory] | |

## Instructions
1. Compare with the business case, not with last quarter's hopes.
2. Check the risk class again. Use cases drift: new data, new users, new autonomy.
3. Consider replacing part of the AI with something simpler. Improvement sometimes means less AI.
4. A "retire" decision starts stage 11: data deletion, credential revocation and the legacy path confirmed.

## Example (illustrative)
*Larkmere is fictional. Every value is illustrative.*

| Field | Example |
|---|---|
| Use case ID | LM-OPP-07 |
| Review period | Second quarter after go-live |
| Outcomes against the business case | First reply time: baseline 19 h, target 13 h, actual 10.5 h. Acceptable without major edit: target 70%, actual 74%. Reopen rate: baseline 8%, actual 7.6% |
| Economics update | Net savings $13,800 for the quarter (review took 1.7 minutes, not 1.5, adding $3,200); payback now 6.3 months |
| Quality and incidents | One severity-3 incident (outdated warranty article indexed); no disclosures; wrong-policy rate 1.2% |
| Users' experience | Agents rate the tool positively; newer agents edit less than senior ones, so a reviewer refresher was given to the newest group |
| Risk class still right | yes (High) |
| Open waivers | none |
| Changes since the last review | Prompt v1.3 (passed gates 3 and 4); index filter for review dates |
| Improvement options | Order-status questions answered by a deterministic template filled from the order API, removing AI from 30% of cases |
| Decision | modify |
| Reasons | The deterministic template is cheaper and more reliable for order status; AI stays for mixed and complaint cases |
| Next review | Next quarter |
| Approved by | Board (High), with FIN |
