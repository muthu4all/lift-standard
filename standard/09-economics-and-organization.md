---
title: "Economics and organization"
part: "§24–27"
order: 9
summary: "The cost and ROI framework with nine formulas, the operating model, the RACI matrix and training, and the toolkit: sixteen templates, four layers of rules across technologies, and waivers."
---

# Economics and organization

## 24. Cost and ROI framework

### 24.1 Three kinds of benefit, never added together **[Mandatory]**
- **Cash benefit:** money that moves differently in the books.
- **Converted capacity:** hours released *and* redeployed to named work with evidence, valued at the loaded rate.
- **Released capacity:** hours released without that evidence. Reported, never counted in savings or ROI.

How capacity is converted is a management decision stated in the business case. Where it means fewer roles, the case says so plainly and PPL reviews it before G2.

### 24.2 Total cost of ownership
- **One-time:** data preparation, integration, development, evaluation sets, security review, training, change management, migration.
- **Running:** licenses, API usage and inference, compute, hosting, storage, monitoring, **human review**, evaluation reruns, governance, maintenance of prompts, tools and indexes, support.
- **Contingent:** vendor price change and deprecation, migration and exit, failures (formula 9), as ranges with likelihood.
- **The cost of running LIFT itself** is a shared cost allocated by the same key and reported to the sponsor. *(RT3.)*

Costs are tagged per use case at the control plane from Level 2; allocation keys change only with FIN's approval; price assumptions are dated. **[Mandatory]**

### 24.3 The nine formulas
1. **Net savings** = (Cash benefit + Converted capacity value) − (Running cost + One-time cost ÷ amortization periods)
2. **ROI** = (Total realized benefit − Total cost) ÷ Total cost, over a stated horizon of at least 12 months above Low risk
3. **Payback** = One-time cost ÷ (Monthly realized benefit − Monthly running cost); "no payback" if the denominator isn't positive
4. **Cost per successful task** = (Inference + Tool and compute + Human review + Rework) ÷ Tasks accepted
5. **Cost per defect resolved** = (Engineering hours × Loaded rate + AI cost + Test run cost) ÷ Defects resolved and not reopened in the window
6. **Cost per release** = (Pipeline people hours × Loaded rate + Pipeline compute + Evaluation runs + AI cost) ÷ Production releases
7. **Maintenance cost per application** (annual) = Support + Fixes + Infrastructure + Licenses + Attributed AI running cost
8. **Human intervention cost** = (Reviews × Review minutes + Overrides × Correction minutes + Escalations × Escalation minutes) ÷ 60 × Loaded rate
9. **Cost of AI-related failures** = Σ incidents (Detection + Response + Remediation hours × Loaded rate + Remedies + Penalties + Rework); for planning, Σ failure modes (Likelihood × Impact)

The [calculator](../../calculator/) runs formulas 1–4 and 8.

### 24.4 Before-and-after method **[Mandatory]**
Baseline over at least one full business cycle with the same definitions; same scope, per-unit where possible; a comparison group where possible (mandatory for revenue claims); every cost included; measured at 30, 90 and 180 days (**[Recommended]**); ranges, not points; FIN signs the numbers; improvements from unrelated changes are named and excluded.

### 24.5 When AI adds cost, and when not to use it
Watch for: low volume with high fixed cost; review eating the gain; agent loops; rework; tool sprawl; price and model changes; evaluation upkeep; the wrong tool.

**Do not proceed with AI** when there's no baseline and none can be collected; a deterministic solution meets the need at lower total cost; the case needs cash but offers only released capacity; human intervention cost equals or exceeds the benefit at expected accuracy; the class's mandatory controls can't be met with positive net savings and no accepted non-financial reason; there's no named owner; or the exit cost is unacceptable. **[Mandatory]** AUD reviews a sample of do-not-proceed decisions each year.

*Why: [Sitting 10](../board/10-economics.md). Dissent: SAL holds the do-not-proceed list will be used to block ideas.*

## 25. Organizational operating model

**Platform plus teams.** The board sets the standard and decides High and Critical gates. A small AI platform team (PLAT with APPSEC) runs the control plane, model catalog, cost tags, evaluation harness and register tooling, with a service target and self-service for the Lite path. Product teams build, test and run use cases on it, with their AO and UCO accountable. Specialists join by trigger. **[Recommended]**

**People rules:** **[Mandatory]**
- Nobody is measured, ranked or rewarded by volume of AI use. AUD checks this annually.
- Role changes that affect someone's job, workload or measures bring PPL in as a voting member.

**Training.** Seven learning paths, each with a practical demonstration: Foundation (before tool access, **[Mandatory]**), Reviewer (**[Mandatory]** for High and Critical reviewers, with seeded-defect exercises), AI engineering, Security (**[Mandatory]** for APPSEC on High and Critical), Operations (a kill-switch drill before supporting A3, **[Mandatory]**), Leaders and owners, and Legacy knowledge. Organizations set the time; the content and what each path must prove are fixed. Where the EU AI Act's AI-literacy provision applies, layer 3 covers it.

**New roles** (AI platform engineer, AgentOps engineer, context engineer, forward deployed engineer; titles still settling) are created when their work exists across at least two use cases, offered first to existing engineers, and costed in formula 1. **[Recommended]**

## 26. RACI matrix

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

The matrix covers sixteen roles across eleven decisions for a Medium-risk use case, with **exactly one accountable role per decision**. For other classes, the gate approvers in §17.2 apply. SEC becomes accountable during security incidents. A *material change* raises the class, autonomy or data class, changes model family or provider, or adds write access to a system of record. The full matrix and its notes are in [Sitting 11](../board/11-operating-model.md) and are part of this standard. **[Mandatory]**

## 27. Reusable templates and checklists

### 27.1 Four layers of rules
| Layer | Holds | Written by | May remove rules above? |
|---|---|---|---|
| 1 Universal | This standard | The board | n/a |
| 2 Technology | How a stack meets layer 1: integration, code assistance, testing, deployment, data residency, platform AI features | Practitioners on that stack, approved by EA, APPSEC and the board | No |
| 3 Industry | Law, regulators and sector rules, maintained with counsel | DG | No |
| 4 Project | Thresholds, cadences, optional fields, local tools | AO and UCO, approved by the gate approver | No; anything looser needs a waiver |

Each technology layer names an owner and a review date. **[Mandatory]**

### 27.2 The sixteen templates
[Templates 1–16](../toolkit/01-application-discovery.md) cover every stage, each with typed fields, instructions, an illustrative example and a JSON Schema. Approvers record one sentence on what in a template changed their view; templates that never change a decision are reviewed for removal. Fields already in the register are filled from it. **[Recommended]**

### 27.3 Waivers
A waiver states the rule, reason, compensating control, residual risk and an expiry no later than the next G6. SEC and DG approve for Low and Medium, the board for High, board and sponsor for Critical. Waivers are listed in the register and reported quarterly by AUD. A waiver can never override a legal duty, a floor or the off switch. **[Mandatory]**

*Dissent: SEC holds there should be no waivers for Critical.*

### 27.4 Contracts and unsanctioned use
- Provider terms on data use, training, retention, notice of model changes, data location and exit are checked against a contract checklist owned by FIN and DG before G3. **[Mandatory]** for Medium and above.
- **Amnesty:** existing unsanctioned AI use is registered without penalty within a window the board sets when adopting LIFT; after that, unregistered use is a finding. **[Mandatory]** *(RT12.)*
