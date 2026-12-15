---
title: "Sitting 12: one standard, many technologies"
part: K
order: 12
summary: "How LIFT stays one standard across Java, .NET, mainframe, Salesforce, ERP, monoliths and microservices: four layers that may add rules but never remove them, a waiver process with an expiry date, and the sixteen templates that make the standard usable on a real project."
---

# Sitting 12: one standard, many technologies

> **About this record.** The LIFT board is a *simulated* panel of constructed professional roles. This record is a structured argument, not the minutes of a real meeting.

**Quorum check.** 17 voting members present. SFTA, the Legacy Platform Specialist and INT attended as advisors. AUD observed.

## 1. The question

The prompt listed twelve kinds of application:
- by language: Java, .NET, Python, PHP;
- by platform: mainframe, Salesforce, SAP and other ERP;
- by structure: monoliths, microservices, custom enterprise applications;
- by hosting: cloud and on-premises.

The question was how to serve all of them without writing twelve frameworks.

**EA** proposed the answer the board adopted, after one change from DEV:

> Most of what matters is the same everywhere: risk, gates, evaluation, the off switch, cost. What changes by technology is *how* you plug in, test and deploy. So write the common part once and let each technology add its own part, never subtract.

**DEV's change:** the technology layer must be written by people who work on that technology, not by the board. The board approves it, but it doesn't write it.

## 2. Four layers

| Layer | What it holds | Who writes it | Who approves it | May it remove a rule from the layer above? |
|---|---|---|---|---|
| **1 · Universal mandatory standards** | Taxonomy and floors; risk classes and controls; gates; evaluation rules; pipeline gates; the off switch; production action levels; the economics model; the RACI | The board | The board | n/a |
| **2 · Technology-specific implementation standards** | How layer 1 is met on a given stack: integration options, test approach, deployment constraints, platform features that count as controls | Engineers who work on that stack, with the project-specific board member | EA and APPSEC, then the board | **No.** It may add rules or show how one is met |
| **3 · Industry-specific compliance extensions** | Requirements from law, regulators and sector rules | DG with legal counsel | DG and the board | **No.** It may only add |
| **4 · Project-specific adaptations** | Thresholds, review cadences, optional template fields, local tools from the approved list | The project (AO and BPO) | The gate approver for the project's risk class | **No.** It may tighten or fill in, and anything looser needs a waiver |

*(Decision K1, 17–0.)*

### 2.1 What layer 2 covers per technology
The board set the **headings** every technology standard must answer, so they can be compared:

| Heading | Example questions | Notes from the advisors |
|---|---|---|
| **Integration** | Which of patterns 1–3 are possible? Where are the APIs, events and replicas? | Mainframe: often batch files and screen flows; replicas first. Salesforce: platform events and APIs; governor limits. ERP: vendor extension points before core changes. Microservices: events are usually already there. |
| **Code assistance** | Which tools support the language? What context file conventions apply? | Older languages get weaker assistance; more weight on explanation checks with knowledge holders. |
| **Testing** | How are characterization tests and evaluation suites run? | Mainframe: test environments are scarce; book them early. Salesforce: org-based test runs and coverage rules. |
| **Deployment** | How do prompts, models and permissions move through the pipeline? | On-premises: model hosting and update control sit with the organization; provider-side updates don't apply. Cloud: pin versions (Sitting 9, H3). |
| **Data residency** | Where can data be processed? | On-premises systems often carry rules that rule out some hosted models. |
| **Platform AI features** | Which built-in AI features exist, and which LIFT controls do they meet? | Counted as the control plane only where they meet its functions (Sitting 5, D2). |

### 2.2 What layer 3 adds
DG gave examples of the kinds of extension expected, without claiming to list every law:
- **Where the EU AI Act applies:** its high-risk obligations, with the dates set by the 2026 Digital Omnibus (Sitting 8, R1).
- **Financial services:** supervisors' model risk management expectations, and record-keeping and outsourcing rules.
- **Health:** health privacy law, for example HIPAA in the United States, and clinical safety rules where AI touches care.
- **Public sector:** transparency, procurement and appeal rights for decisions about citizens.
- **Any sector:** privacy law where personal data is processed, and accessibility law for user-facing changes.

**Legal counsel's written note, recorded:** layer 3 is maintained with counsel and reviewed whenever the law changes, not only at the annual review.

### 2.3 Waivers
**Decision K2** *(16–1; SEC against, asking for no waivers at all on Critical)*:
- A project that can't meet a mandatory rule asks for a **waiver**. The request states:
  - the rule;
  - the reason;
  - the compensating control;
  - the residual risk;
  - an **expiry date** no later than the next G6 review.
- **Who approves:**
  - SEC and DG for Low and Medium;
  - the board for High;
  - the board plus the sponsor for Critical.
- Waivers are listed in the register, and **AUD reports the list to the board every quarter**.
- Waivers can't override a legal duty, the taxonomy floors or the off switch.

SEC's dissent is recorded. The board kept waivers for Critical because a hard ban would push teams to argue their use case into a lower class instead.

## 3. The toolkit

The board adopted sixteen templates, one or more for each lifecycle stage *(decision K3, 17–0)*. Each has:
- a **purpose**;
- **typed fields**, each labeled Mandatory, Conditional or Optional;
- **instructions**;
- an **illustrative completed example** from one of three fictional organizations:
  - **Larkmere**, a retailer with a storefront and a Salesforce service org;
  - **Corvalle Bank**, with a deposit ledger written in COBOL in 1991;
  - **Velmora Public Services**, a public agency.

The field table in each template is the single source for its JSON Schema, so tools can read and check filled-in templates.

| Phase | Stage | Templates |
|---|---|---|
| **Look** | 1 Discovery · 2 Baseline | 1 Application discovery questionnaire · 2 Legacy application assessment checklist · 7 Data readiness assessment |
| **Identify** | 3 Opportunities · 4 Prioritize | 3 AI opportunity identification form · 4 AI use case prioritization matrix · 5 AI risk assessment · 13 AI cost and ROI calculator |
| **Fit** | 5 Design · 6 Proof · 7 Pilot | 6 AI architecture decision record · 11 AI test and evaluation strategy · 8 AI proof of concept evaluation · 9 AI pilot approval checklist |
| **Tend** | 8 Readiness · 9 Deploy · 10 Monitor · 11 Retire | 10 AI production readiness checklist · 12 AI CI/CD governance checklist · 14 AI production monitoring checklist · 15 AI incident and rollback procedure · 16 AI continuous improvement review |

**DEV objected:** "Sixteen forms is how a standard dies. People will fill them in to get past a gate and never read them again."

The board's answers *(decision K4, 17–0)*:
1. **On the Lite path,** templates 2, 7, 8 and 11 are optional, and the rest need only their mandatory fields.
2. **Fields already in the register** are filled in from it automatically and aren't typed twice. **[Recommended]**
3. **Each template is read at a gate,** by the approver, who records one sentence on what in it changed their view. If nothing ever does, the template is a candidate for removal at the annual review.

## 4. Decisions
| ID | Decision | Vote |
|---|---|---|
| K1 | Four layers; lower layers may add or fill in, never remove; technology layers written by practitioners | 17–0 |
| K2 | Waivers with compensating controls and an expiry date; never over a legal duty, floor or the off switch | 16–1 (SEC against for Critical) |
| K3 | Sixteen templates with typed fields, instructions and illustrative examples; schemas generated from the fields | 17–0 |
| K4 | Lighter templates on the Lite path; register auto-fill; templates that never change a decision are reviewed for removal | 17–0 |
