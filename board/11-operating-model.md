---
title: "Sitting 11: who does what"
part: J
order: 11
summary: "The operating model that runs LIFT day to day: a small central platform with delivery left in the product teams, a RACI matrix for sixteen roles across eleven decisions from proposal to retirement, and the training existing engineers need, without measuring anyone by how much AI they use."
---

# Sitting 11: who does what

> **About this record.** The LIFT board is a *simulated* panel of constructed professional roles. This record is a structured argument, not the minutes of a real meeting.

**Quorum check.** 17 voting members present. PPL led the item on training. AUD observed and asked for the RACI to be testable: "For every decision, I need to find one name in the log."

## 1. Central, federated, or both

Three models were on the table:

| Model | How it works | Strength | Weakness |
|---|---|---|---|
| **Central team** | One AI team builds every use case | Consistent controls; scarce skills in one place | Becomes the bottleneck; far from the business process |
| **Fully federated** | Every product team does its own AI | Fast; close to the work | Duplicate tools; uneven controls; nobody sees the whole estate |
| **Platform plus teams** | A small central platform runs the shared control plane, catalog and evaluation tooling; product teams build use cases on it | Controls in one place, delivery where the knowledge is | Needs clear boundaries and a platform team that serves, not gatekeeps |

- **CTO** and **EA** argued for the third model from the start.
- **DEV** worried that "platform" would turn into a queue.
- **PLAT** agreed to a service target, set by each organization and reported to the board, and to self-service for anything on the Lite path.

**Decision J1** *(17–0)*: **platform plus teams.**
- The **board** sets the standard and decides High and Critical gates.
- The **AI platform** (PLAT, with APPSEC) runs the control plane, the model catalog, cost tags, the evaluation harness and the register tooling.
- **Product teams** build, test and run their use cases on that platform, with their AO and BPO accountable.
- **Specialists** (DATA, TEST, SRE, HF, FinOps) are called by trigger (Sitting 3).

## 2. The RACI matrix

**How to read it:**
- **A** is the one role answerable for the outcome; it also does the work unless an **R** is shown.
- **R** does the work.
- **C** is consulted before the decision.
- **I** is informed after it.
- A blank means no role in that step.

There is exactly one **A** per row *(AUD's test)*. The matrix shows the default for a **Medium**-risk use case. For other classes, the gate approvers in [Sitting 6](06-lifecycle.md) apply, and the co-signatures they require aren't repeated here.

**Role codes:**

| Code | Role |
|---|---|
| ES | Executive sponsor |
| BRD | AI transformation board |
| EA | Enterprise architecture |
| BPO | Business process owner |
| AO | Application owner |
| DEV | Development team |
| QE | Quality engineering |
| AIE | AI engineering (AI architect and AI platform) |
| DAT | Data engineering |
| DOP | DevOps |
| SRE | Site reliability engineering |
| SEC | Cybersecurity (including application security) |
| DG | Data governance |
| FIN | Finance |
| CMP | Compliance |
| OPS | Production support |

<!--fig:raci-->
```mermaid
flowchart LR
  P[Propose: BPO] --> AP[Approve: Board]
  AP --> M[Select model: AIE]
  M --> AR[Approve architecture: EA]
  AR --> D[Develop: AO]
  D --> V[Validate: QE]
  V --> RL[Release: OPS]
  RL --> MO[Monitor: OPS]
  MO --> IN[Incidents: OPS]
  MO --> CH[Material change: Board]
  MO --> RT[Retire: AO]
```

| Decision | ES | BRD | EA | BPO | AO | DEV | QE | AIE | DAT | DOP | SRE | SEC | DG | FIN | CMP | OPS |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **Propose a use case** | | I | C | **A** | R | C | | C | C | | | | | C | | C |
| **Approve a use case** (G2) | I | **A** | C | R | C | | C | C | C | | | C | C | C | C | C |
| **Select the model** | | I | C | I | C | C | C | **A** | C | | | C | C | C | | |
| **Approve the architecture** | | I | **A** | I | C | C | C | R | C | C | C | C | C | | | C |
| **Develop the solution** | | | C | C | **A** | R | C | R | R | R | C | C | | | | I |
| **Validate its behavior** | | I | | C | C | R | **A** | R | C | | C | R | C | | C | C |
| **Approve production release** (G5) | I | C | I | C | C | I | C | I | | R | C | C | C | I | C | **A** |
| **Monitor it** | | I | | C | C | I | C | R | C | R | R | R | C | C | | **A** |
| **Handle incidents** | I | I | | C | C | R | | R | | R | R | R | C | | C | **A** |
| **Approve material changes** | I | **A** | C | C | R | C | C | R | C | C | C | C | C | C | C | C |
| **Retire it** | I | C | C | C | **A** | R | I | R | R | R | I | R | C | I | C | R |

**Notes the board attached:**
1. **Release:** for Medium, OPS is accountable, and QA and APPSEC co-sign the gate. For High and Critical, the board is accountable and OPS acceptance can't be outvoted.
2. **Material change** means any change that:
   - raises the risk class, the autonomy level or the data class;
   - changes the model family or the provider;
   - adds a tool with write access to a system of record.

   Other changes follow the change table in [Sitting 9](09-cicd-and-operations.md).
3. **Incidents:** SEC becomes accountable when an incident is a security incident. That's the one place where the **A** moves during an event, and it's written into the incident procedure (Template 15).
4. **Compliance** and **data governance** are separate rows on purpose. In many organizations one person covers both. The matrix still records them separately, so the log shows which hat was worn.
5. **Executive sponsor:** informed at every stage for Medium. For Critical, the sponsor co-signs G2–G5 (Sitting 8, R2).
6. **Salesforce use cases:** SF and SFTA are consulted on the model, architecture, development and release rows. Their trigger is in the charter.

*(Decision J2, 17–0.)*

## 3. Training existing engineers

**PPL** framed the item:

> The fastest way to make AI adoption fail is to tell people they're being measured on how much AI they use. You'll get usage. You won't get quality.

**Decision J3** *(17–0)*: **No individual is measured, ranked or rewarded by volume of AI use.** **[Mandatory]** Teams are measured by the outcomes in the business case and by quality (Sitting 8). PPL and AUD check this once a year.

### 3.1 Learning paths
Each organization sets the time; the board set the content and what each path must prove.

| Path | Who | Content | Shows it by |
|---|---|---|---|
| **Foundation** | Every engineer, tester and analyst who uses AI tools | How models work and fail; data classes and what never goes in a prompt; the approved tools; disclosure; review rules (Sitting 7); the off switch | A short practical check, repeated when the tool list or rules change **[Mandatory]** before tool access |
| **Reviewer** | Anyone who approves AI-assisted changes or AI outputs | Spotting plausible-but-wrong output; reviewing tests against requirements; seeded-defect exercises; over-trust and under-trust | Passing a review exercise with seeded defects **[Mandatory]** for reviewers of High and Critical use cases (Sitting 3, E8) |
| **AI engineering** | AI architects, AI platform engineers, developers building AI features | Evaluation design; retrieval and permissions; tool design and permission manifests; cost control; prompt and model versioning | A reviewed piece of work on a real use case **[Recommended]** |
| **Security** | APPSEC and security engineers | The OWASP LLM and agentic risks; adversarial testing; control plane policies | Running an adversarial test set **[Mandatory]** for APPSEC on High and Critical |
| **Operations** | OPS, SRE, DevOps | AI incidents; kill switch drills; R0–R3 levels; reading evaluation and cost dashboards | A kill switch drill **[Mandatory]** before supporting an A3 use case |
| **Leaders and owners** | BPO, AO, managers | What AI can and can't do; the economics model; their accountability; the people-impact rules | A completed business case reviewed by FIN **[Recommended]** |
| **Legacy knowledge** | Engineers on mainframe, ERP and long-lived custom systems | Using AI to explain and test legacy code; confirming explanations with knowledge holders | A characterization test set for a real module **[Recommended]** |

### 3.2 New and changing roles
The board noted roles that are emerging and whose titles are still settling: the AI platform engineer, the AgentOps engineer, the context engineer and the forward deployed engineer. **PPL's rules** *(decision J4, 16–1; FIN against, asking for the cost of new roles to go through the economics model first)*:
1. Existing engineers get the first chance at new roles, with the learning paths above as the route. **[Recommended]**
2. A role is created only when its work is shown to exist across at least two use cases. Otherwise the work stays inside current roles. **[Recommended]**
3. Role changes that affect someone's job, workload or performance measures bring PPL in as a voting member (charter, conditional members). **[Mandatory]**

FIN's dissent is recorded. The board's answer: any new role in a business case is a cost line under formula 1, like any other.

## 4. Decisions
| ID | Decision | Vote |
|---|---|---|
| J1 | Platform plus teams: board sets the standard, a central platform runs shared controls, product teams deliver | 17–0 |
| J2 | The RACI matrix, one A per decision, with its six notes | 17–0 |
| J3 | Nobody is measured by volume of AI use; seven learning paths with what each must prove | 17–0 |
| J4 | Rules for new and changing roles | 16–1 (FIN against; new roles costed in the economics model) |
