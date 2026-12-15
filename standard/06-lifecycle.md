---
title: "The adoption lifecycle"
part: "§17"
order: 6
summary: "Eleven stages in four phases, six gates with approvers by risk class, the Lite path with its service target and audit, mandatory risk gates before ranking, and the triggers that modify, suspend or roll back an AI feature."
---

# The adoption lifecycle

## 17. Standard AI adoption lifecycle

<!--fig:lifecycle-->
```mermaid
flowchart LR
  S1[1 Discovery] --> S2[2 Baseline] --> G1{G1}
  G1 --> S3[3 Opportunities] --> S4[4 Prioritization] --> G2{G2}
  G2 --> S5[5 Design] --> S6[6 Proof of concept] --> G3{G3}
  G3 --> S7[7 Pilot] --> G4{G4}
  G4 --> S8[8 Readiness] --> G5{G5}
  G5 --> S9[9 Deployment] --> S10[10 Monitor and optimize]
  S10 --> G6{G6 periodic}
  G6 -- continue --> S10
  G6 -- modify --> S5
  G6 -- retire --> S11[11 Retire]
```

### 17.1 Stages
| Phase | Stage | Output | Template |
|---|---|---|---|
| **Look** | 1 Discovery | Application profile (with knowledge recovery where undocumented) | 1, 7 |
| | 2 Baseline | Baseline with definitions; integration facts | 2 |
| **Identify** | 3 Opportunities | Opportunity forms | 3 |
| | 4 Prioritize | Risk classes; prioritized roadmap | 4, 5, 13 |
| **Fit** | 5 Design | Architecture decisions; test and evaluation strategy; thresholds recorded | 6, 11 |
| | 6 Proof | Proof of concept evaluation against pre-written criteria | 8 |
| | 7 Pilot | Pilot validation report against the baseline and a comparison group where possible | 9 |
| **Tend** | 8 Readiness | Readiness checklist; OPS acceptance | 10, 12 |
| | 9 Deploy | Staged rollout; release record | 12 |
| | 10 Monitor | Monitoring; periodic review | 14, 15, 16 |
| | 11 Retire | Data deleted, credentials revoked, legacy path confirmed | 16 |

Each stage is defined in full, with objective, entry criteria, activities, roles, tools, inputs, outputs, acceptance criteria, risks, approval and exit criteria, in [Sitting 6](../board/06-lifecycle.md). That definition is part of this standard. **[Mandatory]**

### 17.2 Gates
| Gate | After | Question | Low | Medium | High | Critical |
|---|---|---|---|---|---|---|
| **G1** | 2 | Do we know this application and its numbers? | AO | AO + QA | AO + QA | AO + QA |
| **G2** | 4 | Worth doing, and is the class right? | Standing approver | Board (majority) | Board (⅔, no hold) | Board (⅔, no hold) + sponsor |
| **G3** | 6 | Did the proof meet its criteria within its ceiling? | UCO + QA | UCO + QA + AIA | Board (⅔) | Board (⅔) + sponsor |
| **G4** | 7 | Real benefit, acceptable failures, accepted by users? | UCO + QA | Board (majority) | Board (⅔, no hold) | Board (⅔, no hold) + sponsor |
| **G5** | 8 | Ready, and will OPS run it? | Checklist + OPS | OPS + QA + APPSEC | Board (⅔) + OPS acceptance | Board (⅔) + OPS acceptance + sponsor |
| **G6** | 10, periodic | Keep, modify, suspend or retire? | UCO | UCO + FIN | Board (or sub-group, §10.5) | Board + sponsor |

Every gate decision goes in the decision log with its evidence. A use case may move back a gate at any time. **[Mandatory]**

### 17.3 The Lite path
A use case takes the Lite path only if **all six** hold: risk class Low; autonomy A0–A2; data D0–D2 (with approved-tool terms that exclude training on the organization's data and state where data is held); people impact N0; an approved tool or pre-approved pattern; no writes to a system of record. **[Mandatory]**

On the Lite path, stages 1–2 are one page, 3–4 one form, stage 5 picks a pre-approved pattern, stage 6 is skipped, stage 7 is a time-boxed measured pilot, 8–9 a checklist, and stage 10 a monthly look at usage, cost and one quality signal. Templates 2, 7, 8 and 11 are optional, the rest need only mandatory fields. **The checks don't change; only the paperwork does.**

- **Service target.** Lite-path decisions are made within a service target the organization sets and reports quarterly; when it's missed, the case moves to the next standing approver automatically. **[Mandatory]** *(RT2.)*
- **Audit.** QA audits a random sample of Lite-path cases each quarter and reports the findings. **[Mandatory]** *(RT2.)*
- If any condition stops holding, the use case leaves the Lite path at the next gate.

*Dissent: SEC holds that D2 (source code) should be excluded from the Lite path.*

### 17.4 Risk gates before ranking
The five risk gates in §14 are applied before any candidate is scored at stage 4. **[Mandatory]**

### 17.5 Modify, suspend or roll back
| Trigger | Action |
|---|---|
| A quality measure below its G4 threshold | Modify; suspend if it doesn't recover by the set date |
| A security event involving the AI component | Suspend at once; board review within 5 working days |
| Cost per successful task above the G4 ceiling, or the hard budget ceiling reached | Automatic degrade at the ceiling (§23.4); modify; FIN decides on suspension |
| A model, prompt, tool or permission change fails re-evaluation | Roll back to the last passing version |
| Benefit absent at the G4 checkpoint | Redesign or retire |
| N2 outcomes overturned on contest above the G4 rate | Suspend the autonomy step; return to A2 or lower |
| The provider discontinues, deprecates or materially changes a model, or it becomes unavailable | Fail to degrade or off; re-evaluate the replacement; fall back if it fails (RT5) |
