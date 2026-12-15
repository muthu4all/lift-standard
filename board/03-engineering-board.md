---
title: "Sitting 3: choosing the engineers"
part: B
order: 3
summary: "Twelve candidate engineering roles, judged one at a time: why each is needed, what it decides, when it's mandatory, and what to do without it. The result is a small core, a bench of specialists and a list of gaps."
---

# Sitting 3: choosing the engineers

> **About this record.** The LIFT board is a *simulated* panel of constructed professional roles. This record is a structured argument, not the minutes of a real meeting.

**Quorum check.** Twelve voting members were present (CH, CTO, QA, SF, SAL, MKT, FIN, SEC, DG, OPS, BPO, PPL). AUD observed. SF, SAL and MKT voted because the decision affects every platform and process. No application was under decision, so no legacy platform owner was required.

## 1. The question

CH framed the sitting with one rule from the first deliberation: *don't add every engineer.* Each role that joins makes meetings slower and quorum harder. A role earns a seat only if the standard can't be written credibly, or a decision can't be taken responsibly, without it.

The board judged each candidate on seven points:
1. why it's needed;
2. what problems it solves;
3. what it can influence;
4. whether it's mandatory for every project;
5. whether it's needed only for certain technologies;
6. which seat it gets: permanent, advisory or project-specific;
7. what happens if the organization doesn't have the skill.

## 2. The candidates

### 2.1 Enterprise Architect (EA)
- **Why:** someone has to own the reference architecture and its integration patterns, and keep forty teams from inventing forty versions of them. *(CTO)*
- **Solves:** inconsistent integration; AI bolted directly onto databases; architecture decisions nobody recorded.
- **Influences:** pattern selection, architecture decision records, platform standards, the reference architecture itself.
- **Mandatory for all projects:** yes, as the approver of the solution design (stage 5) for anything above Low risk.
- **Technology-specific:** no.
- **Seat:** **core permanent, voting.**
- **Without the skill:** the CTO's office covers it, or a fractional architect does. A standard with no architecture owner can't stay coherent.
- **Debate:** none. Unanimous.

### 2.2 Application Development Lead (DEV)
- **Why:** the people who'll follow the engineering standard need a voice in writing it, or it'll be written for an imaginary team. *(QA, BPO)*
- **Solves:** unworkable code review rules; unrealistic expectations of coding assistants; technical debt that keeps growing unseen.
- **Influences:** the AI-enabled development standard (Part F), review rules, refactoring policy, use of coding assistants.
- **Mandatory for all projects:** yes, as the owner of how a team builds and reviews.
- **Technology-specific:** no; the lead for the affected application joins for its items.
- **Seat:** **core permanent, voting.** One standing lead, plus the lead for the application under decision.
- **Without the skill:** every organization with software has this role, perhaps under another title.
- **Debate:** **FIN** asked whether DEV and EA overlap. **CTO:** EA decides *what shape* systems take; DEV decides *how teams work*. Kept separate.

### 2.3 AI / ML Architect (AIA)
- **Why:** model selection, retrieval design, agent design and model evaluation are a distinct skill. Without it, the board can't judge whether a design is sound or whether a simpler non-AI method would do. *(CTO, QA)*
- **Solves:** unsuitable model choices; retrieval designs that leak data or retrieve the wrong things; agents given tools they don't need; AI used where rules would do.
- **Influences:** the AI enablement layer; the "is AI the right tool?" check at stage 5; evaluation methods; model routing.
- **Mandatory for all projects:** for any use case that builds AI into an application or its operations. Not for engineers' use of approved assistants alone.
- **Technology-specific:** no.
- **Seat:** **core permanent, voting.**
- **Without the skill:** a fractional or external architect, under a contract that bars them from approving their own firm's products. **FIN** insisted on that condition; agreed.
- **Debate:** **FIN** questioned a permanent seat for an organization at maturity Level 1 or 2. **CH** proposed that the seat be permanent and the person may be part-time. Agreed.

### 2.4 LLMOps / MLOps Engineer (LLMOPS)
- **Why:** models, prompts and evaluations need deployment, versioning, monitoring and cost control, just as code does.
- **Solves:** prompt changes deployed without testing; silent model version changes; costs nobody watches.
- **Influences:** the CI/CD standard for AI artifacts; evaluation pipelines; cost and performance monitoring.
- **Mandatory for all projects:** no. Needed when AI runs in production.
- **Technology-specific:** no.
- **Debate:**
  - **CTO** proposed merging this role with the DevOps/Platform Engineer while the AI estate is small, to avoid a separate team with too little to do.
  - **QA** objected that evaluation pipelines need specific skills.
  - **OPS** sided with merging: one platform team, one on-call, one set of pipelines.
  - The board agreed a merged role, the **AI Platform Engineer** (§2.6). It splits into a separate LLMOps role when any one of these split triggers fires:
    1. more than five AI use cases are in production;
    2. any self-hosted or fine-tuned model is in production;
    3. evaluation pipelines can't run within the release cadence.

    The triggers are the board's initial settings, to be revised with experience.
- **Seat:** **specialist** until a split trigger fires, then **core permanent.**
- **Without the skill:** the platform team learns it, with external help for the first production deployment.

### 2.5 Data Engineer / Data Architect (DATA)
- **Why:** retrieval quality, data lineage, access control on knowledge stores and data quality decide whether AI answers are right and lawful. *(DG)*
- **Solves:** knowledge bases built from stale or unauthorized documents; vector stores that ignore the source's access rules; missing lineage.
- **Influences:** the data and knowledge layer, the data readiness assessment, retrieval design (with AIA).
- **Mandatory for all projects:** no. **Mandatory when** a use case retrieves from organizational data (retrieval-augmented generation, search), builds pipelines, or trains or tunes a model.
- **Technology-specific:** no.
- **Seat:** **specialist, advisory.** Mandatory at stages 5–8 for the use cases above.
- **Without the skill:** the use case is limited to data the application already exposes through governed interfaces, until the skill is found.
- **Debate:** **DG** argued for a permanent seat. **CTO** replied that many early use cases touch no new data. DG accepted specialist status, **with a recorded condition**: DG can require DATA at any gate. Agreed.

### 2.6 DevOps / Platform Engineer → AI Platform Engineer (PLAT)
- **Why:** AI must ship through the organization's existing pipelines, environments and release controls, not around them. *(OPS, QA)*
- **Solves:** AI components deployed by hand; no rollback; prompts and model settings changed directly in production.
- **Influences:** AI-aware CI/CD (Part H), environment promotion, feature flags and kill switches, deployment and rollback, plus LLMOps duties until the split (§2.4).
- **Mandatory for all projects:** yes, for anything that reaches production.
- **Technology-specific:** no.
- **Seat:** **core permanent, voting.**
- **Without the skill:** production use cases wait. The board won't approve production deployment that bypasses a pipeline.

### 2.7 Test Automation Engineer (TEST)
- **Why:** AI-assisted test generation is likely to be one of the first and most valuable use cases. Judging generated tests needs someone who knows what a good test is. *(QA)*
- **Solves:** generated tests that only mirror the code; regression suites that grow without catching more; missing test data.
- **Influences:** the test and evaluation strategy, regression automation, test data management, AI output validation.
- **Mandatory for all projects:** no. **Mandatory at any gate where AI-generated tests are used as evidence** of quality.
- **Technology-specific:** no.
- **Seat:** **specialist, advisory**, with the gate condition above.
- **Without the skill:** AI-generated tests can't count as release evidence until reviewed by someone with test design skills.
- **Debate:**
  - **QA** argued for a permanent voting seat: "testing is where AI will be used first and trusted too soon."
  - **CTO** and **FIN** argued that QA already represents quality at the board, and a second quality seat would double-count.
  - The vote: specialist status, **9 to 3** (QA, SEC and DG for a permanent seat).
  - **QA's dissent is recorded**, to be revisited at the first annual review.

### 2.8 Site Reliability Engineer (SRE)
- **Why:** production AI needs service objectives, monitoring of quality as well as uptime, incident handling and safe degradation. *(OPS)*
- **Solves:** AI features that degrade without alarms; no fallback when a model provider is down; incidents nobody can diagnose.
- **Influences:** production readiness (stage 8), service objectives, monitoring design, incident and rollback procedures.
- **Mandatory for all projects:** no. **Mandatory from stage 8** (production readiness) onward for any use case in production.
- **Technology-specific:** no.
- **Seat:** **specialist, advisory.** Mandatory at stages 8–10.
- **Without the skill:** OPS covers it with the AI Platform Engineer. The board accepted this for Low and Medium risk only.

### 2.9 Integration Architect (INT)
- **Why:** most legacy AI work is integration: APIs, events, middleware, batch, adapters around systems that weren't designed for it. *(CTO, SF)*
- **Solves:** point-to-point connections; AI writing directly into databases; out-of-sync data between the AI side and the system of record.
- **Influences:** the integration and connectivity layer; the choice between integration patterns 1 and 2; adapter design.
- **Mandatory for all projects:** no. **Mandatory when** a use case adds a new integration to a legacy system, writes back to a system of record, or uses events or message brokers.
- **Technology-specific:** partly. The knowledge needed differs by platform (mainframe, ERP, CRM).
- **Seat:** **specialist, advisory.**
- **Without the skill:** EA covers it, plus the platform specialist (§2.11, §2.13).
- **Debate:** **CTO** proposed merging INT into the EA role. **SF** objected that EA covers breadth and integration needs depth. Kept separate as a specialist.

### 2.10 Application Security Engineer (APPSEC)
- **Why:** AI adds attack surfaces that need hands-on testing: prompt injection, insecure output handling, tool permission abuse, poisoned retrieval content, vulnerable generated code. *(SEC)*
- **Solves:** security reviews that check the code but not the prompts and tools; agents with excess permission; generated code with known-vulnerable patterns.
- **Influences:** threat models, security testing, tool permission boundaries, secure coding rules for AI-generated code.
- **Mandatory for all projects:** yes, for risk classification and for anything above Low risk.
- **Technology-specific:** no.
- **Seat:** **core permanent, voting.**
- **Without the skill:** external security testers for High and Critical use cases. Low and Medium proceed with SEC's review.
- **Debate:** none. Unanimous, with SEC noting that this is the one specialist the board can't do without.

### 2.11 Salesforce Technical Architect / Developer (SFTA)
- **Why:** Salesforce has its own deployment model, limits, test rules and permission model. Generic advice fails there in specific ways. *(SF)*
- **Solves:** AI-generated changes that break platform limits; automations that conflict with existing Flows; permission sets widened for an AI feature.
- **Influences:** Salesforce-specific implementation standards (technology-specific layer), Salesforce release approval.
- **Mandatory for all projects:** no. **Mandatory when** the application runs on Salesforce or depends materially on it (charter §4.3).
- **Technology-specific:** yes.
- **Seat:** **project-specific.**
- **Without the skill:** a Salesforce partner, under the same no-self-approval condition as AIA.
- **Debate:** **CTO** asked why Salesforce gets a named role and other platforms don't. The board answered by adding a general rule: **every major platform in the estate gets a project-specific technical role on the same terms** (§2.13).

### 2.12 UX / Human Factors Specialist (HF)
- **Why:** many AI controls are human ones: review, approval, override, contest. They only work if the interface makes them easy and the person has time to use them. *(BPO, PPL)*
- **Solves:** approval screens people click through; AI suggestions presented with more confidence than they deserve; inaccessible AI features.
- **Influences:** human-in-the-loop design, review and approval workflows, accessibility, user acceptance testing.
- **Mandatory for all projects:** no. **Mandatory when** a use case changes a user-facing workflow, relies on human review as a control, or faces customers or the public.
- **Technology-specific:** no.
- **Seat:** **specialist, advisory.**
- **Without the skill:** BPO and PPL run user acceptance with the actual users. The board accepted this for internal tools only.
- **Debate:** **QA** pointed out that human review is the control the board leans on most and is the one most likely to erode. This seat was argued for more strongly than expected, and the board recorded that **any control that depends on a human reviewer must be tested with real reviewers**, not assumed.

### 2.13 Roles the board added

The board found three gaps the candidate list didn't cover:

| Added role | Why | Seat |
|---|---|---|
| **Legacy Platform Specialist** (mainframe, ERP, other major platforms) | Same reasoning as SFTA: each major platform has its own limits and knowledge, often held by few people. Generalized from §2.11. | Project-specific, mandatory when the platform is affected |
| **Legacy Knowledge Holder** | For old systems, the person who knows *why* the code does what it does may not be an engineer of record; sometimes they're near retirement or a contractor. Their review is the main defense against confidently wrong AI explanations. | Project-specific, advisory; FIN to fund their time explicitly |
| **FinOps Practitioner** | AI costs are usage-based and move daily. FIN can set budgets but needs someone to watch cost per task, set alerts and attribute spend to use cases. | Specialist, attached to FIN; mandatory from stage 7 |

**External advisors**, used when the skill doesn't exist in-house or independence is needed:
- adversarial testers (AI red-teamers) for High and Critical use cases;
- legal counsel on AI regulation in each jurisdiction where the use case operates;
- an independent evaluator for vendor claims, during proof of concept;
- accessibility auditors for public-facing use cases.

Every external advisor is bound by the same condition: they may not approve their own firm's products or services.

## 3. The engineering board structure

<!--fig:board-->
```mermaid
flowchart TB
  SP[Executive sponsor] --> CH
  subgraph B[AI Transformation Board]
    CH[Chair]
    subgraph BUS[Business and governance · voting]
      CTO
      QA
      FIN
      SEC
      DG
      OPS
      BPO
      PPL
    end
    subgraph COND[Conditional · voting when affected]
      SF
      SAL
      MKT
      PO[Legacy platform owner]
    end
    subgraph ENG[Engineering core · voting]
      EA
      DEV
      AIA
      PLAT
      APPSEC
    end
  end
  AUD[Internal Audit · observer] -.-> B
  subgraph SPEC[Specialists · advisory, mandatory by trigger]
    DATA
    TEST
    SRE
    INT
    HF
    FINOPS[FinOps]
  end
  subgraph PROJ[Project-specific]
    SFTA
    LPS[Legacy platform specialist]
    LKH[Legacy knowledge holder]
  end
  subgraph EXT[External advisors]
    RT[AI red team]
    LAW[Legal counsel]
    EVAL[Independent evaluator]
    ACC[Accessibility audit]
  end
  SPEC --> B
  PROJ --> B
  EXT --> B
```

| Tier | Members | Votes | When present |
|---|---|---|---|
| **1. Core permanent engineering** | EA, DEV (standing lead + the lead for the affected application), AIA, PLAT, APPSEC | Yes, on all items | Every meeting |
| **2. Specialist engineering** | DATA, TEST, SRE, INT, HF, FinOps | No; advise | When their trigger applies (below) |
| **3. Project-specific engineering** | SFTA, Legacy Platform Specialist, Legacy Knowledge Holder | SFTA and the platform specialist vote on their platform's items; the knowledge holder advises | When their platform or system is affected |
| **4. External advisors** | AI red team, legal counsel, independent evaluator, accessibility auditor | No | When the skill is missing or independence is required |

### 3.1 Specialist triggers
| Specialist | Mandatory when |
|---|---|
| DATA | Retrieval from organizational data, new pipelines, training or tuning |
| TEST | AI-generated tests are used as evidence at a gate |
| SRE | Any use case at stage 8 or later |
| INT | New integration to a legacy system, write-back to a system of record, or event/broker use |
| HF | A user-facing workflow changes, human review is a control, or the feature faces customers or the public |
| FinOps | Any use case from stage 7 (pilot) onward |
| LLMOps (split from PLAT) | A split trigger in §2.4 fires |

### 3.2 Technical quorum
Business quorum (charter §4) still applies. For **technical decisions** (architecture approval, production readiness, deployment, CI/CD controls) the meeting also needs:
- **EA** and **APPSEC**;
- **PLAT** for anything reaching production;
- **AIA** for anything that builds AI into an application or its operations;
- every specialist whose trigger applies.

A specialist who is required but absent blocks the decisions in their area, in the same way as charter §4.5.

## 4. Is this enough?

CH asked each member whether important expertise was still missing. The answers, kept as raised:

- **SEC:** Identity and access management deserves its own voice once agents act with delegated permissions. *For now, APPSEC covers it; revisit at maturity Level 3.*
- **DG:** Privacy engineering, especially for logs, retention and deletion in AI stores. *DATA plus DG cover it; flagged as a likely future specialist.*
- **OPS:** Knowledge management. Runbooks and knowledge bases are what AI support tools read, and nobody owns them. *Assigned to OPS as an explicit duty, not a new role.*
- **PPL:** Learning design for upskilling. *Covered under the operating model (Part J), not the board.*
- **QA:** The dissent from §2.7 stands.
- **FIN:** Procurement. AI contracts need exit and data terms. *Procurement is consulted at stage 5 for any new vendor, not seated.*

**Assessment, as recorded:**
- The structure is **sufficient to write the standard and to govern Low to High risk use cases**.
- For **Critical** use cases it depends on external advisors, which is acceptable only if their findings are binding at the gate.
- The board will **revisit its composition** at the first annual review, or when the organization reaches maturity Level 3, whichever is sooner.

## 5. Decisions

| ID | Decision | Vote |
|---|---|---|
| E1 | Seat EA, DEV, AIA, PLAT and APPSEC as core permanent voting members | 12–0 |
| E2 | Merge LLMOps into the AI Platform Engineer role until a split trigger fires (§2.4) | 10–2 (QA and DG deferred pending evidence on evaluation workload) |
| E3 | DATA, TEST, SRE, INT, HF and FinOps are specialists, mandatory by trigger (§3.1) | 9–3 for TEST's status (QA, SEC, DG dissent); the rest 12–0 |
| E4 | Every major platform gets a project-specific technical role on SFTA's terms | 12–0 |
| E5 | Add the Legacy Knowledge Holder role, with funded time | 12–0 (FIN approve with conditions: funded per use case, not as a standing cost) |
| E6 | Technical quorum as in §3.2 | 12–0 |
| E7 | External advisors may not approve their own firm's products | 12–0 |
| E8 | Any control that depends on a human reviewer must be tested with real reviewers | 12–0 |

The expanded board takes up the definition of AI adoption, the maturity model and the reference architecture in the next sittings.
