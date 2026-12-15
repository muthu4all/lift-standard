---
title: "Sitting 6: the lifecycle and its gates"
part: E
order: 6
summary: "Eleven stages from discovery to retirement, each with the same eleven fields, so a team can use it as an operating procedure. Six gates, who approves each by risk class, and the Lite path for small, low-risk use cases."
---

# Sitting 6: the lifecycle and its gates

> **About this record.** The LIFT board is a *simulated* panel of constructed professional roles. This record is a structured argument, not the minutes of a real meeting.

**Quorum check.** 17 voting members present. Technical quorum met. Specialists TEST, SRE, DATA, HF and FinOps attended as advisors. AUD observed.

## 1. What changed from the draft

The prompt proposed ten stages. The board debated them and made five changes.

1. **Retirement added as stage 11** *(OPS, FIN)*. An AI feature with no defined end keeps costing money and keeps its access. Every use case needs a way out: a decision to retire, data deletion, credential revocation and the legacy path confirmed working.
2. **Stages 8 and 9 kept separate** *(OPS, against CTO's proposal to merge them)*. Readiness is a decision; deployment is an event. Merging them lets "we're deploying Friday" overrule "we're not ready".
3. **Stages 3 and 4 kept separate, but merged on the Lite path** *(BPO, QA)*.
4. **Gates named and placed** (§2). Not every stage ends in a board gate, because that would be the bureaucracy Sitting 2 warned about.
5. **A Lite path defined** (§3), so that the weight of the process follows risk.

Roles used below:
- **UCO** is the use-case owner, a business owner named by BPO.
- **AO** is the application owner.
- **The delivery team** is the engineers who build the use case.
- All other codes are board roles (Sittings 1 and 3).

## 2. The gates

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

| Gate | After stage | The question | Low risk | Medium | High | Critical |
|---|---|---|---|---|---|---|
| **G1** | 2 | Do we know this application and its numbers well enough to change it? | AO | AO + QA | AO + QA | AO + QA |
| **G2** | 4 | Is this use case worth doing, and is its risk class right? | Standing approver | Board (majority) | Board (two-thirds, no hold) | Board (two-thirds, no hold) + sponsor |
| **G3** | 6 | Did the proof meet its acceptance criteria within its cost ceiling? | UCO + QA | UCO + QA + AIA | Board (two-thirds) | Board (two-thirds) + sponsor |
| **G4** | 7 | Did the pilot show real benefit, acceptable failure modes and acceptance by users? | UCO + QA | Board (majority) | Board (two-thirds, no hold) | Board (two-thirds, no hold) + sponsor |
| **G5** | 8 | Is it ready for production, and will OPS run it? | Checklist + OPS | OPS + QA + APPSEC | Board (two-thirds) + OPS acceptance | Board (two-thirds) + OPS acceptance + sponsor |
| **G6** | 10 (every review) | Keep, modify, suspend or retire? | UCO | UCO + FIN | Board | Board + sponsor |

Rules for every gate:
- OPS acceptance and BPO's business acceptance can't be outvoted (charter §3.4).
- SEC and DG may place a risk hold at any gate.
- Every gate decision goes in the decision log with its evidence (charter §3.9).
- A use case may move **down** a gate at any time, for example back to stage 5 after a failed proof.

## 3. The Lite path

A use case takes the Lite path only if **all six** of these hold:
1. risk class **Low**;
2. autonomy **A0–A2**;
3. data **D0–D2**;
4. people impact **N0**;
5. it uses an **approved tool or pre-approved pattern**;
6. it **writes nothing** to a system of record.

On the Lite path:
- stages 1–2 are a one-page discovery and baseline;
- stages 3–4 are one form;
- stage 5 picks a pre-approved pattern;
- stage 6 is skipped, because the pilot is the proof;
- stage 7 is a time-boxed pilot with a measurement;
- stages 8–9 are a checklist;
- stage 10 is a monthly look at usage, cost and one quality signal.

**The checks don't change. Only the paperwork does** (Sitting 2, D3). If any of the six conditions stops holding, the use case leaves the Lite path at the next gate.

**Recorded dissent:** SEC asked that D2 data (which includes source code) be excluded from the Lite path. The board kept D2 in, because coding assistants are the most common Lite case and excluding them would push them into unmanaged use. It added a condition: the approved tool's terms must exclude training on the organization's data and must state where data is held. SEC accepted with that condition.

## 4. The stages

Each stage has the same eleven fields:
1. objective;
2. entry criteria;
3. activities;
4. responsible roles;
5. tools and technology categories;
6. required inputs;
7. required outputs;
8. acceptance criteria;
9. risks;
10. approval authority;
11. exit criteria.

### Stage 1 · Application discovery (Look)
| Field | Content |
|---|---|
| **Objective** | Know what the application does, who owns it, what it's built from, what it depends on and what it costs to keep alive |
| **Entry criteria** | An application is nominated for AI adoption, by its owner or from the portfolio review |
| **Activities** | Interview AO, UCO and support; collect architecture, stack, languages, databases, integrations, deployment model, documentation; record criticality and support model; collect the total maintenance spend across teams and contracts (FIN); identify knowledge holders |
| **Responsible** | AO (accountable); delivery team (does); EA, OPS, FIN (contribute); Legacy Knowledge Holder (advises) |
| **Tools** | Architecture repositories, CMDB, repository and dependency scanners, cost reports. One option: the Atlas's [Load-Bearing](https://muthu4all.github.io/load-bearing/) scanner and Survey for the technical half. |
| **Inputs** | Application inventory entry, existing documentation, cost records |
| **Outputs** | **Application Discovery Report** (template 1) and **Legacy Application Assessment** (template 2) |
| **Acceptance** | Every section filled or marked "unknown" with a reason; owner, criticality and total maintenance spend stated |
| **Risks** | Documentation is wrong; spend is hidden in other budgets; the knowledge holder is unavailable |
| **Approval** | AO |
| **Exit** | Report accepted by AO; unknowns logged as risks |

### Stage 2 · Current-state baseline (Look)
| Field | Content |
|---|---|
| **Objective** | Measure today, the same way the "after" will be measured |
| **Entry criteria** | Stage 1 exit |
| **Activities** | Choose the metrics that matter for this application (FIN, QA, OPS); collect at least one full business cycle where possible: development effort, bug-fix effort, defect rate, incidents, time to restore, release frequency, change failure rate, deployment rework, test coverage, maintenance cost, ticket volume, technical debt indicators; record how each was measured |
| **Responsible** | AO (accountable); QA, OPS, FIN (measure); delivery team |
| **Tools** | Delivery metrics from source control and CI/CD (the five DORA software delivery metrics are a useful core), ticketing and incident systems, test coverage tools, cost reports |
| **Inputs** | Discovery report; system data |
| **Outputs** | **Current-State Baseline Report**, with each metric's definition, source, period and value |
| **Acceptance** | Each metric reproducible by someone else from its definition; the period stated; known distortions noted (a release freeze, a holiday peak) |
| **Risks** | Too short a period; metrics chosen because they'll flatter AI; data that can't be measured again the same way |
| **Approval** | AO + QA (**Gate G1**) |
| **Exit** | G1 passed |

### Stage 3 · AI opportunity identification (Identify)
| Field | Content |
|---|---|
| **Objective** | List the places where AI might help, starting from measured problems |
| **Entry criteria** | G1 passed |
| **Activities** | Workshop with UCO, AO, delivery team, OPS and users; start from the baseline's worst numbers and the bottlenecks users name; for each candidate, record: problem, current process, proposed AI intervention, the non-AI alternative, expected benefit and its measure, complexity, data needed, security risk, human involvement, estimated cost, time to value; place it in the taxonomy (E/P/O, A0–A4, D0–D4, N0–N2) |
| **Responsible** | UCO (accountable); BPO, AO, AIA, delivery team; PPL if roles change |
| **Tools** | The opportunity form; the taxonomy |
| **Inputs** | Baseline report; user and support input |
| **Outputs** | **AI Opportunity Register** entries (template 3) |
| **Acceptance** | Every candidate names a measurable outcome (Sitting 4, C6) and a non-AI alternative |
| **Risks** | Technology-first ideas; hidden people impact; double-counting the same benefit across candidates |
| **Approval** | UCO |
| **Exit** | Register entries complete |

### Stage 4 · Prioritization (Identify)
| Field | Content |
|---|---|
| **Objective** | Pick what to do first, with risk gates that a large promised saving can't buy past |
| **Entry criteria** | At least one complete register entry |
| **Activities** | Classify risk (SEC + DG, from the taxonomy floors and the risk assessment, template 5); assess data readiness (template 7); score value, savings, productivity, quality, feasibility, data readiness, operational complexity, integration effort, expected return (template 4); **apply the mandatory risk gates before ranking**; draft a roadmap |
| **Responsible** | UCO (accountable); SEC, DG (risk class); FIN (value); EA, AIA (feasibility); DATA (data readiness) |
| **Tools** | Prioritization matrix, risk assessment, data readiness assessment |
| **Inputs** | Register entries; baseline |
| **Outputs** | **Prioritized AI Adoption Roadmap**; a risk class for each candidate |
| **Acceptance** | Each selected candidate has a risk class, a cost ceiling for stages 5–7 and a named UCO |
| **Risks** | Scores gamed toward a favored idea; risk class set low to take the Lite path |
| **Approval** | **Gate G2**, by risk class (§2) |
| **Exit** | G2 passed for each selected use case |

**The mandatory risk gates in prioritization** *(decision P1, 17–0)*. A candidate can't be ranked until it passes these gates:
1. **No owner:** without a named UCO, it can't be ranked.
2. **Data not allowed:** without DG approval for its data class, it can't be ranked.
3. **Above appetite:** if its risk class exceeds the organization's appetite for this application, it can't be ranked.
4. **A floor applies:** if one of the taxonomy floors applies (Sitting 4, §3.5), the floor sets the class, whatever the score.
5. **Non-AI wins:** if a non-AI alternative gives most of the benefit for much less cost or risk, that alternative is ranked instead.

Only candidates that pass all five are scored. The score orders them; it never lifts one past a gate.

### Stage 5 · Architecture and solution design (Fit)
| Field | Content |
|---|---|
| **Objective** | Choose the simplest design that meets the need, often not a model |
| **Entry criteria** | G2 passed |
| **Activities** | Answer the "is AI the right tool?" check first (rules, search, a script or a fixed program generated once may do better; one option for that last case is the Atlas's [Compile-Once Enterprise](https://muthu4all.github.io/compile-once-enterprise/)); choose an integration pattern (Sitting 5, §4); choose hosted or self-hosted, commercial or open models from the approved catalog; decide on retrieval, agents and tools; design human approvals; define the fallback when AI is unavailable; write the vendor exit plan; write an architecture decision record (template 6) |
| **Responsible** | EA (accountable for design); AIA; INT and DATA by trigger; APPSEC (threat model); HF by trigger; procurement for any new vendor |
| **Tools** | Architecture decision records; threat modeling; the approved model and tool catalog |
| **Inputs** | Roadmap entry; risk assessment; discovery report |
| **Outputs** | **AI Solution Architecture Document** and its decision records; a threat model; an updated cost estimate |
| **Acceptance** | The non-AI option was considered and the reason for rejecting it recorded; fallback and exit plans exist; every tool the AI can call is listed with its permission |
| **Risks** | Over-engineering; a design that depends on one vendor's unique feature without an exit; missing fallback |
| **Approval** | EA for Low and Medium; board for High and Critical |
| **Exit** | Design approved |

### Stage 6 · Proof of concept (Fit)
| Field | Content |
|---|---|
| **Objective** | Test the riskiest assumption cheaply, on representative data, against the baseline |
| **Entry criteria** | Design approved; cost ceiling set |
| **Activities** | Write the hypothesis, scope, dataset, baseline comparison, evaluation method, acceptance criteria, cost ceiling, security boundaries and success and failure conditions **before** starting; build narrowly; evaluate on a held-out test set that the builders didn't tune against. When choosing between vendors, run the same evaluation for each (one option: the Atlas's [Proof Before Price](https://muthu4all.github.io/proof-before-price/)). |
| **Responsible** | UCO (accountable); delivery team; AIA; TEST for the evaluation; independent evaluator for High and Critical vendor choices |
| **Tools** | Evaluation harness; sandbox with synthetic or masked data; cost metering |
| **Inputs** | Design; test data approved by DG |
| **Outputs** | **Proof of Concept Evaluation Report** (template 8) |
| **Acceptance** | Results against the pre-written criteria, including failures; cost within ceiling; no production data outside DG's approval |
| **Risks** | Criteria moved after the results; testing on the data the system was tuned on; a demo mistaken for evidence |
| **Approval** | **Gate G3**, by risk class |
| **Exit** | G3 passed, or the use case is redesigned or stopped |

### Stage 7 · Controlled pilot (Fit)
| Field | Content |
|---|---|
| **Objective** | Measure real use, with real users, in a limited and reversible setting |
| **Entry criteria** | G3 passed (or, on the Lite path, G2) |
| **Activities** | Choose a limited user group or non-critical workflow; for P and O use cases, run in shadow first where possible; measure accuracy, reliability, user acceptance, time saved, cost (cost per successful task), security events, failure modes, human intervention and override rate, operational impact; collect user feedback; PPL runs the change plan if roles change |
| **Responsible** | UCO (accountable); delivery team; OPS; QA; FinOps; HF by trigger; PPL by trigger |
| **Tools** | Feature flags; monitoring; feedback capture; pilot approval checklist (template 9) |
| **Inputs** | Proof report; pilot plan with its own stop conditions |
| **Outputs** | **Pilot Validation Report** with benefit against baseline |
| **Acceptance** | Benefit measured against the baseline with the same definitions; failure modes listed with their handling; users' acceptance recorded, not assumed |
| **Risks** | Too short to get past the learning curve; enthusiastic pilot users who aren't representative; the novelty effect |
| **Approval** | **Gate G4**, by risk class |
| **Exit** | G4 passed, or redesign, or stop |

### Stage 8 · Production readiness (Tend)
| Field | Content |
|---|---|
| **Objective** | Decide, separately from scheduling, whether it's safe and supportable to run |
| **Entry criteria** | G4 passed |
| **Activities** | Check quality, security (including adversarial testing for High and Critical), performance, scalability, cost limits and alerts, monitoring (including quality drift), incident response, rollback and kill switch **tested**, human approvals tested with real reviewers, documentation and runbooks, compliance, operational ownership |
| **Responsible** | AO (accountable); OPS (acceptance); SRE; QA; APPSEC; DG; PLAT |
| **Tools** | AI production readiness checklist (template 10); test and evaluation strategy (template 11); CI/CD governance checklist (template 12) |
| **Inputs** | Pilot report; runbooks; monitoring design |
| **Outputs** | **AI Production Readiness Assessment** |
| **Acceptance** | Every checklist item passed or waived with a named owner and date; the kill switch test recorded; OPS has accepted operational ownership in writing |
| **Risks** | Readiness signed under schedule pressure; a kill switch that was never actually tried |
| **Approval** | **Gate G5**, by risk class |
| **Exit** | G5 passed |

### Stage 9 · Production deployment (Tend)
| Field | Content |
|---|---|
| **Objective** | Release through the existing pipelines, gradually and reversibly |
| **Entry criteria** | G5 passed |
| **Activities** | Deploy through CI/CD with evaluation gates; version and record the application code, prompts, model configuration, tool definitions and permission manifest (Part H); promote through environments; canary or staged rollout behind feature flags; confirm rollback; write audit records |
| **Responsible** | PLAT (accountable for the release); AO; OPS; QA |
| **Tools** | CI/CD; feature flags; release management; audit logging |
| **Inputs** | Readiness assessment; release plan |
| **Outputs** | **Production Deployment Record**: what versions of every artifact went live, when, to whom, and with which approvals |
| **Acceptance** | Staged rollout completed without breaching the stop conditions; rollback path still available |
| **Risks** | A prompt or model change slipping in outside the release; a rollout that skips stages under pressure |
| **Approval** | Release approval under existing change management, plus the G5 decision |
| **Exit** | Full rollout, or rollback |

### Stage 10 · Continuous monitoring and optimization (Tend)
| Field | Content |
|---|---|
| **Objective** | Keep it good, keep it affordable, and prove the benefit |
| **Entry criteria** | Deployed |
| **Activities** | Monitor quality, model performance, cost, latency, reliability, security events, user feedback, data changes, drift where applicable, AI-generated errors and business outcomes; re-evaluate on any model, prompt, tool or permission change; report benefit against baseline at each review; tune cost (routing, caching, smaller models) without dropping below the quality bar |
| **Responsible** | AO (accountable); OPS; SRE; FinOps; UCO for outcomes |
| **Tools** | Monitoring checklist (template 14); dashboards; incident and rollback procedure (template 15); continuous improvement review (template 16) |
| **Inputs** | Deployment record; baseline; service objectives |
| **Outputs** | **AI Operations and Optimization Report** at each review |
| **Acceptance** | Reviews on schedule (monthly for Lite, quarterly otherwise, plus after any incident) |
| **Risks** | Slow quality decline unnoticed; costs creeping up; reviewers trusting the AI more over time (Sitting 2, Q6) |
| **Approval** | **Gate G6** at each review |
| **Exit** | Continue, modify (back to stage 5), suspend, or retire (stage 11) |

**When the AI must be modified, suspended or rolled back** *(decision P2, 17–0)*:

| Trigger | Action |
|---|---|
| A quality measure falls below its acceptance threshold set at G4 | Modify; suspend if it doesn't recover by the date set at the review |
| A security event involving the AI component | Suspend at once (any of SEC, OPS or AO may do so); board review within 5 working days |
| Cost per successful task exceeds the ceiling set at G4 | Modify; FIN decides whether to suspend |
| A model, prompt, tool or permission change fails re-evaluation | Roll back to the last passing version |
| Measured benefit absent at the checkpoint set at G4 | The stop rule: redesign or retire |
| An outcome affecting a person (N2) is overturned on contest more often than the rate set at G4 | Suspend the autonomy step; return to A2 or lower |
| Provider discontinues or materially changes a model | Re-evaluate on the replacement; fall back if it fails |

### Stage 11 · Retire or replace (Tend)
| Field | Content |
|---|---|
| **Objective** | End the AI use case cleanly, leaving the application working and nothing behind |
| **Entry criteria** | A G6 decision to retire; or the application itself is being retired |
| **Activities** | Notify users and give them a date; switch off by flag; confirm the legacy path works; revoke credentials and tool permissions; delete or archive prompts, logs, indexes and evaluation data under retention rules; end contracts under their exit terms; record final cost and benefit; write the lessons learned |
| **Responsible** | AO (accountable); OPS; DG (data); SEC (credentials); FIN (contracts); PPL if roles change back |
| **Tools** | Retirement checklist (part of template 15) |
| **Inputs** | G6 decision; register entry; contracts |
| **Outputs** | **Retirement Record**: what was switched off, deleted, revoked and ended, and the final cost-benefit |
| **Acceptance** | No live credentials or data stores remain without an owner; the legacy path verified |
| **Risks** | Orphaned indexes and logs holding sensitive data; credentials left active; users unaware |
| **Approval** | AO + DG + SEC; board for High and Critical |
| **Exit** | Register entry closed |

## 5. Decisions
| ID | Decision | Vote |
|---|---|---|
| P1 | Five mandatory risk gates before any candidate is scored | 17–0 |
| P2 | Triggers for modifying, suspending or rolling back | 17–0 |
| P3 | Eleven stages with the eleven fields above as the standard operating procedure | 16–1 (CTO approve with conditions: review stage weight after the first year; SAL deferred: "check the Lite path is truly light in practice", sent to the red team) |
| P4 | Six gates with approvers by risk class | 17–0 |
| P5 | The Lite path and its six conditions, including D2 with the approved-tool terms | 16–1 (SEC approve with conditions; QA deferred pending a sample of Lite-path cases to audit, sent to the red team) |
