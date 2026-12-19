# LIFT 1.0: the Enterprise AI Adoption and Legacy Modernization Standard
By Muthukumar Subramanian. https://muthu4all.github.io/lift-standard/ · CC BY 4.0. The board that wrote it is a simulated panel of constructed roles; following LIFT doesn't certify an organization against any external standard. Every company and number in the examples is illustrative.

---

# Foundations (§1–5)

> **LIFT 1.0 · 15 December 2026.** An open standard by Muthukumar Subramanian. The board that wrote it is a *simulated* panel of constructed roles, and its reasoning is published in the [board record](https://muthu4all.github.io/lift-standard/board/board-and-charter/). Following LIFT doesn't certify an organization against any external standard. Every company and number in the examples is illustrative.

## 1. Executive summary

Most organizations aren't building new systems for AI. They are adding AI to systems they already run: a claims platform, a CRM, a COBOL ledger, a support desk, the engineering pipeline that maintains them all. The risk sits there, and so does most of the value.

LIFT is a standard for doing that deliberately. Its name is its four phases:
- **Look:** know the application and its numbers before changing anything.
- **Identify:** find the AI opportunities worth doing, and screen out the ones that aren't.
- **Fit:** design, prove and pilot each one with controls that match its risk.
- **Tend:** run it, measure it, improve it, and retire it when it stops earning its place.

What it asks of an organization:
1. **Measure before claiming.** Every benefit is compared with a baseline, by the same definitions, with every cost included. Time saved isn't money saved unless it's shown to be.
2. **Scale weight to risk.** Four risk classes decide the controls and who approves. Small, low-risk use cases take a Lite path with less paperwork and the same checks.
3. **Keep people where consequences are.** AI never merges code, approves releases, deploys or makes high-risk production changes on its own. Anything that affects a person's outcome has a named human decision-maker and a way to contest it.
4. **Keep the old system working.** Every AI feature can be switched off without breaking the application it was added to.
5. **Record disagreement.** Decisions name one accountable role, and dissent stays in the record until the evidence settles it.

What it provides: a governance board with a charter and quorum (§7–10), a taxonomy and maturity model (§6, §11), a reference architecture with three integration patterns (§15–16), an eleven-stage lifecycle with six gates (§17), standards for engineering, quality, security, CI/CD and operations (§18–23), an economics model with nine formulas (§24), a RACI (§26), sixteen templates (§27) and a roadmap (§28).

## 2. Background and business problem

**Why now.** AI tools arrived in engineering teams and business applications faster than the rules for them. In many organizations, the first inventory of AI use is a surprise. The board treated this state, AI in use without inventory, rules or owners, as the riskiest starting point, and named it maturity Level 0 (§11).

**The problems LIFT addresses:**
1. **Claims without evidence.** Proposals promise savings that nobody measures, and released time is counted as cash.
2. **Risk without a class.** A summarize button and an agent that moves money get the same review, or none.
3. **Change that breaks the old system.** AI wired into a legacy workflow with no fallback turns a model outage into a business outage.
4. **Engineering shortcuts.** Generated code and generated tests that check each other, merged because "the AI reviewed it".
5. **Costs that grow quietly.** Usage fees, review time, evaluation upkeep and agent loops nobody budgeted.
6. **Accountability gaps.** When an AI-assisted decision goes wrong, nobody owned it.

The board's analysis of each problem area is in [Sitting 4](https://muthu4all.github.io/lift-standard/board/what-adoption-means/).

## 3. Vision and objectives

**Vision.** AI is introduced into existing applications and their lifecycle only where it measurably improves cost, quality, speed or value, at a risk the organization has chosen, with people accountable for every consequential decision.

**Objectives.** An organization following LIFT can show:
1. a complete register of AI use, each entry with an owner, a risk class and a tested off switch;
2. a baseline and a measured result for every benefit it claims;
3. controls for each use case that match its risk class;
4. a lifecycle in which every gate leaves evidence;
5. costs, including governance and human review, traced to each use case;
6. a standard that is reviewed and versioned as technology and law change.

LIFT sets **no targets** for the amount of AI in use or for maturity levels by date. The board rejected both as invitations to a race (Sitting 4).

## 4. Scope and applicability

**In scope:** AI used in the lifecycle of existing applications:
- **E · AI in engineering:** assisted development, review, testing, documentation, maintenance and modernization.
- **P · AI in the product:** features, process automation, agentic workflows, analytics and decision support inside existing applications.
- **O · AI in operations:** monitoring, incident handling, support and controlled automation.

It applies across technologies (Java, .NET, Python, PHP, mainframe, Salesforce, SAP and other ERP, monoliths, microservices, cloud and on-premises) through four layers of rules (§27.1).

**Out of scope:** the organization's general AI policy, which LIFT applies; procurement and employment law decisions, on which LIFT takes advice; research that never touches production systems or production data.

**Applicability by size.** Organizations with no High or Critical use case may use the **LIFT Starter** profile (§8.4). Everything mandatory still applies; only the governance body is smaller.

**Relationship to other standards.** LIFT is designed to work beside the organization's existing management systems and to map to recognized frameworks (Appendix D). It is not a certification scheme and creates no legal obligations; legal duties are recorded separately and always met in full (§20.3).

## 5. Guiding principles

1. **Evidence over enthusiasm.** No benefit without a baseline; no gate without evidence; thresholds recorded before testing.
2. **Proportionate weight.** Controls and approvals scale with the risk class. The checks don't disappear on the Lite path; only the paperwork does.
3. **The right tool.** Use AI only where it beats a rule, a search, a script or ordinary engineering on cost, reliability or value.
4. **People decide consequences.** AI may inform, suggest and draft. It acts only inside written limits, never without them, and never alone on high-risk production changes.
5. **The legacy path survives.** Switching AI off never breaks the application it was added to.
6. **Functions, not products.** LIFT names what must be done, not which product does it. Most functions can be met with tools an organization already has (§15.5).
7. **Start small, earn more.** One application, one use case, measured; autonomy is earned from a track record, not granted up front.
8. **One accountable role.** Every decision has one role answerable for it.
9. **Visible disagreement.** Dissent is recorded and revisited with evidence, never smoothed over.
10. **Minimum viable capability.** Each capability has a minimum way to meet it, so organizations without rare skills can still start (Sitting 13, RT4).

---

# Definitions and taxonomy (§6)

## 6. Definitions and AI adoption taxonomy

### 6.1 Requirement labels
- **[Mandatory]** must be met. A gap needs a waiver (§27.3).
- **[Recommended]** should be met; a reason is recorded if it isn't.
- **[Optional]** may be used.
- **[Conditional]** is mandatory when its stated condition holds.

### 6.2 Definitions
All terms across the Atlas now live in [one glossary](https://muthu4all.github.io/legend/glossary/).

| Term | Meaning in LIFT |
|---|---|
| **AI adoption** | Deliberate use of AI in an existing application or its lifecycle, with a named owner, a measured baseline, a risk class, a cost ceiling and an off switch that leaves the application working. Use without these is *unmanaged use*. |
| **Use case** | One AI capability applied to one purpose in one or more applications, entered in the register. |
| **Register** | The organization's list of AI use cases with owner, stage, risk class, versions and off switch. |
| **Use-case owner (UCO)** | The business role accountable for a use case's outcomes, usually the business process owner. |
| **Application owner (AO)** | The role accountable for the application the AI is added to. |
| **Legacy path** | The way the application works without the AI. |
| **Off switch** | A control with three positions, off, degrade (suggest only) and on, operable without a deployment (§20.5). |
| **Control plane** | The functions that sit between anything that asks and any AI capability or tool: identity, per-call policy, routing, limits, budgets, the off switch and audit events (§15). |
| **Held-out test set** | A labeled set the builders never tuned on, used to decide gates. |
| **Gate** | A decision point between lifecycle stages, G1–G6 (§17). |
| **Lite path** | A lighter route through the lifecycle for use cases that meet six conditions (§17.3). |
| **Cash benefit / converted capacity / released capacity** | The three kinds of benefit (§24.1). |
| **Waiver** | A recorded, time-limited exception to a mandatory rule (§27.3). |

### 6.3 Where the AI sits
**E** engineering, **P** product, **O** operations. One governance model covers all three, with an implementation standard for each (§18–23).

### 6.4 How much it may do: autonomy
| Level | Name | The AI… |
|---|---|---|
| **A0** | Inform | answers questions; produces nothing used directly |
| **A1** | Suggest | proposes; a person decides and does the work |
| **A2** | Draft | produces an artifact a person reviews and approves before it takes effect |
| **A3** | Act, bounded | acts without per-action approval, inside written limits, where every action can be undone |
| **A4** | Act, reviewed after | acts without per-action approval where some actions can't easily be undone; a person reviews afterward |

**LIFT doesn't permit AI to act without written limits.** There is no level above A4. **[Mandatory]** A step up in autonomy is approved at a gate on evidence from the use case's own record.

### 6.5 What data it touches
**D0** public · **D1** internal · **D2** confidential, including source code and security configuration · **D3** personal or regulated · **D4** special-category or highly sensitive (health, biometrics, financial credentials, data about children).

### 6.6 Whether it affects a person
- **N0:** affects no individual directly.
- **N1:** prioritizes or informs work about a person; a person makes every decision.
- **N2:** contributes to an outcome for a person, even if a person signs it off. N2 requires a named human decision-maker and a route to contest. **[Mandatory]**

### 6.7 Floors
These set a minimum risk class whatever the scoring says (§20.2). **[Mandatory]**
1. A3 or A4 with D3 or D4 → at least **High**.
2. N2 → at least **High**.
3. A4 in production on a system of record → **Critical**, unless every action is reversible within the normal correction window.

*Why: [Sitting 4](https://muthu4all.github.io/lift-standard/board/what-adoption-means/).*

---

# Governance (§7–10)

## 7. Governance board charter

### 7.1 Purpose and authority
The AI Transformation Board owns LIFT and its use. It decides whether, where and how AI is introduced into existing applications and their lifecycle, on measured evidence, at acceptable cost and risk. It can't approve anything that breaks law, regulation or contract, or overrule the organization's risk appetite; those questions go to the executive sponsor. **[Mandatory]**

### 7.2 Responsibilities
1. Maintain and version the standard. **[Mandatory]**
2. Hold the register. **[Mandatory]**
3. Decide the gates that need the board (§17.2). **[Mandatory]**
4. Delegate Low-risk approvals to a named standing approver within written limits; standing approvals expire after six months unless renewed. **[Recommended]**
5. Publish a decision log after every meeting. **[Mandatory]**
6. Review benefits against baselines and stop use cases that don't deliver. **[Mandatory]**
7. Report twice a year to the executive sponsor: use cases by stage and class, measured benefits, incidents, stopped use cases, waivers, the cost of running LIFT, and open dissent. **[Mandatory]**

### 7.3 Decision rights
| Decision | Who decides |
|---|---|
| Changes to the standard | Board, two-thirds of voting members present |
| Risk class | SEC and DG propose jointly; board confirms High and Critical |
| Gates, Low | Named standing approver |
| Gates, Medium | Board, simple majority of quorum |
| Gates, High | Board, two-thirds of quorum, no open risk hold |
| Gates, Critical | As High, then executive sponsor sign-off |
| Spend beyond a stage's cost ceiling | FIN, then the board if FIN declines |
| Operational acceptance | OPS for the receiving team, **can't be outvoted** |
| Business acceptance | BPO for the process, **can't be outvoted** |
| Emergency suspension | Any of SEC, OPS or the application owner, at once; board review within 5 working days |

### 7.4 Voting and conflict
- Positions: **Approve**, **Approve with conditions**, **Defer pending evidence**, **Reject**. Every position other than Approve states its reason. Conditions count only when written into the decision. **[Mandatory]**
- Disagreements are resolved by stating them precisely, getting evidence with an owner and a date, voting, and escalating to the sponsor only on appetite, budget or law.
- Members declare competing interests at the start of any item they touch.

### 7.5 Meetings and records
- A monthly standing meeting; gate reviews as needed; an emergency session on two members' request within two working days.
- Every decision record holds: ID and date, the quorum check, the item and its class, each member's position and reason, the result, conditions with owners and dates, dissent, and the next review date. Records are kept for the life of the use case plus the retention period. **[Mandatory]**

*Why: [Sitting 1](https://muthu4all.github.io/lift-standard/board/board-and-charter/).*

## 8. Board composition and responsibilities

### 8.1 Voting members
| Code | Role | Represents |
|---|---|---|
| CH | Chair, Enterprise AI Transformation Leader | Enterprise outcomes and the standard |
| CTO | CIO or CTO representative | Technology strategy and the estate |
| QA | Head of Quality Assurance | Quality and release confidence |
| FIN | Finance and Commercial | Cost, return and contracts |
| SEC | Cybersecurity and Risk | Security, privacy and operational risk |
| DG | Data Governance and Compliance | Data, lineage, regulation |
| OPS | Application Operations and Support | Production support and reliability |
| BPO | Business Process Owner or Product Management | The workflow the application serves |
| PPL | People and Change | Roles, skills and workforce effects (conditional, see §10.2) |
| SF | Salesforce Platform | Salesforce-based applications (conditional) |
| SAL | Sales Leadership | Sales processes and seller tools (conditional) |
| MKT | Marketing Leadership | Customer communication, consent, campaigns (conditional) |
| EA, DEV, AIA, PLAT, APPSEC | Engineering core | See §9 |

### 8.2 Observer
**AUD**, Internal Audit, observes without a vote and audits what the board decides, including the Lite-path sample, waivers, do-not-proceed decisions and the no-usage-metrics rule. **[Mandatory]**

### 8.3 The legacy platform owner
The owner of the application under decision joins as a voting member for that item. Without them, the board can't decide changes to that system. **[Mandatory]**

### 8.4 LIFT Starter
Organizations, or separately run business units, with **no High or Critical use case** may use a **review group of five roles**: BPO, AO, SEC, a combined DG and compliance role, and FIN. It takes the board's decisions for Low and Medium. All mandatory controls, floors and gates apply unchanged. The first High-risk use case brings in the full board for that case. **[Optional]** *(Sitting 13, RT1.)*

## 9. Engineering board structure

| Tier | Roles | Vote | When |
|---|---|---|---|
| **Engineering core** | EA (Enterprise Architect), DEV (Development lead), AIA (AI Architect), PLAT (AI Platform Engineer, covering LLMOps until a split trigger), APPSEC (Application Security) | Yes | Always |
| **Specialists** | DATA, TEST, SRE, INT (integration), HF (human factors), FinOps | Advise | Mandatory by trigger: DATA for retrieval, new pipelines or tuning; TEST when AI-generated tests are gate evidence; SRE from stage 8; INT for new legacy integration or write-back; HF when a user workflow changes, human review is a control, or the feature faces the public; FinOps from stage 7 |
| **Project-specific** | Salesforce Technical Architect, Legacy Platform Specialist, Legacy Knowledge Holder | Advise | For the platform or application under decision |
| **External advisors** | AI red team, legal counsel, independent evaluator, accessibility auditor | Advise | When the skill is missing or independence is needed; the red team is mandatory for Critical |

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

**Technical quorum.** Architecture approval, production readiness, deployment and CI/CD controls also need EA and APPSEC; PLAT for anything reaching production; AIA for anything that builds AI into an application or its operations; and every specialist whose trigger applies. **[Mandatory]**

*Why: [Sitting 3](https://muthu4all.github.io/lift-standard/board/engineering-board/).*

## 10. Quorum and decision-making

### 10.1 The rule
A meeting may decide an item only when **all** of these hold: **[Mandatory]**
1. at least **eight** voting members are present (in the Starter profile, all five roles);
2. every **mandatory role** is present: CH, BPO, QA, SEC, DG, FIN and OPS, plus the legacy platform owner for the item;
3. every **directly affected function** is represented (§10.2).

Named delegates count only if named in advance with the same authority.

### 10.2 Conditional members
SF when the application runs on or materially depends on Salesforce; SAL when a sales process, sales data or seller tool is affected; MKT when customer communication, consent or campaign data is affected; PPL when anyone's role, workload or performance measures change.

### 10.3 Risk holds
SEC and DG may each place a risk hold. It stops the item, names the risk and what would lift it, is reviewed at the next meeting, and is escalated to the sponsor after 30 days. It can't be outvoted, and it can't be indefinite or unexplained.

### 10.4 When a role is missing
| Missing | The board can't |
|---|---|
| CH and no named deputy | hold a valid meeting |
| BPO | approve a use case or process change for that process |
| QA | pass any gate |
| SEC | classify above Low; approve anything touching identity, secrets, external models or tool execution |
| DG | approve use of D2–D4 data or retention rules |
| FIN | approve spend, a business case or a benefit claim |
| OPS | pass readiness (G5) or deployment |
| Legacy platform owner | approve a change to that platform |
| A required conditional member | approve changes within their condition |

### 10.5 Sub-group for High reviews
Periodic G6 reviews of High use cases may be held by a **standing sub-group** of three voting members, one of whom is SEC or DG, and ratified at the next board meeting. **[Optional]** *(RT11.)*

---

# Maturity, assessment and prioritization (§11–14)

## 11. Enterprise AI adoption maturity model

<!--fig:maturity-->
```mermaid
flowchart LR
  L0[0 · Unmanaged] --> L1[1 · Sanctioned] --> L2[2 · Measured] --> L3[3 · Repeatable] --> L4[4 · Governed autonomy] --> L5[5 · Self-correcting]
```

| Level | Name | Means | Claimed when |
|---|---|---|---|
| **0** | Unmanaged | AI is used, or may be, without inventory, rules or owners | (starting point) |
| **1** | Sanctioned | People use approved tools under written rules | An approved tools list with an owner; data rules by class; a register; disclosure and review rules for engineering; an amnesty for existing use has run |
| **2** | Measured | At least one use case went through the gates and was measured | A use case through stage 10 with a benefit report against its baseline, signed by FIN |
| **3** | Repeatable | AI in several activities across several applications on shared foundations | A shared control plane; shared evaluation suites; **evaluation runs automatically in the pipeline for every change kind** (RT14); costs tagged per use case |
| **4** | Governed autonomy | AI acts (A3+) where justified, under tested controls | Every A3/A4 use case has a tested off switch, tested reviewers, a second key for irreversible actions, and a track record approved at a gate |
| **5** | Self-correcting | The portfolio is managed by evidence and the standard improves from it | Changes trigger re-evaluation automatically; stop rules run; the portfolio is reviewed on evidence. **[Optional]** (RT11) |

**Rules:** **[Mandatory]**
1. A level is claimed only with its evidence, and only for the scope where the evidence exists.
2. There are no level targets by date.
3. An organization can fall back a level when evidence lapses.
4. Levels describe capability, not the amount of AI in use.

*Why: [Sitting 4](https://muthu4all.github.io/lift-standard/board/what-adoption-means/) and [Sitting 13](https://muthu4all.github.io/lift-standard/board/red-team/).*

## 12. Legacy application assessment framework

Before any AI proposal for an application:
1. **Discovery** (Template 1): purpose, owners, users, technology, every interface including batch, data classes, change process, documentation, knowledge holders, known problems, regulatory scope. **[Mandatory]**
2. **Baseline** (Template 2): change lead time, deployment frequency, change fail rate, failed-deployment recovery time (the DORA delivery measures), incidents, defects, test automation, maintenance cost, and the business process metrics for P and O use cases, over at least one full business cycle, with each definition written beside its number. **[Mandatory]**
3. **Integration facts:** APIs, events, replicas, batch, test environments and which patterns (§16) are possible. **[Mandatory]**
4. **Data readiness** (Template 7) for any use case that reads organizational data. **[Conditional]**

**Undocumented applications.** Where documentation is missing or outdated, stage 1 includes **knowledge recovery**: AI may explain the code at A0, a knowledge holder (or, failing that, two engineers independently) confirms a sample, and characterization tests are written before any change. If no knowledge holder exists, the likelihood in the risk assessment is raised one step for any use case that changes the application. **[Mandatory]** *(RT6.)*

G1 passes when the application and its numbers are known well enough to change it.

## 13. AI opportunity identification

Each opportunity is described on one form (Template 3): the problem in business terms with baseline numbers, placement, what the AI would do, proposed autonomy, data classes, people impact, **why AI and not a rule, search or script**, success metrics with baselines, and the expected kind of benefit. **[Mandatory]**

Rules:
1. Write the problem first. A weak problem stops here.
2. Name the non-AI alternative honestly.
3. Propose the lowest autonomy that delivers the benefit.
4. Workforce effects are stated plainly and bring in PPL. **[Conditional]**
5. Ideas without a measurable outcome may be kept with an "idea" status outside the register; they can't be prioritized until they have one.

## 14. AI use case prioritization

<!--fig:priority-->
```mermaid
quadrantChart
  title Value and feasibility, after the risk gates
  x-axis Low feasibility --> High feasibility
  y-axis Low value --> High value
  quadrant-1 Do first
  quadrant-2 Prepare, then do
  quadrant-3 Drop or park
  quadrant-4 Quick help, small value
```

**Five risk gates come first.** A candidate is scored only if it passes all five: **[Mandatory]**
1. a named use-case owner;
2. DG allows its data use;
3. its risk class is within the organization's appetite for the application;
4. any floor that applies has set its class;
5. no non-AI alternative gives most of the benefit for much less cost or risk.

**Then score** value and feasibility from 1 to 5, each with a written reason, in one session with the other candidates (Template 4). Value draws on the cost and ROI estimate (Template 13). Feasibility covers data readiness, integration pattern, skills and time. Risk class doesn't change the score; it changes controls and approvers.

The output is a **prioritized AI adoption roadmap** for the application, approved at G2.

*Why: [Sitting 6](https://muthu4all.github.io/lift-standard/board/lifecycle/).*

---

# Reference architecture and integration patterns (§15–16)

## 15. Reference architecture

<!--fig:architecture-->
```mermaid
flowchart TB
  U[People: engineers, staff, customers] --> L6
  subgraph STACK[ ]
    L6[6 · Human oversight and experience]
    L5[5 · AI control plane: identity, policy, routing, limits, kill switch]
    L4[4 · AI capabilities: models, retrieval, agents, tools, prompts]
    L3[3 · Data and knowledge: sources, indexes with inherited permissions, lineage]
    L2[2 · Integration: APIs, events, replicas, batch, adapters]
    L1[1 · Existing applications and systems of record]
  end
  L6 --> L5 --> L4
  L4 --> L3
  L4 --> L5
  L5 --> L2 --> L1
  L3 --> L2
  U -. the legacy path never needs AI .-> L1
  PA[[A · Security and governance]]
  PB[[B · Lifecycle and evaluation]]
  PC[[C · Observability and economics]]
```

### 15.1 Six layers
| Layer | Purpose | Requirements |
|---|---|---|
| **1 · Existing applications** | Systems of record, unchanged by default | Unchanged unless pattern 3 applies |
| **2 · Integration and connectivity** | The only way AI reaches layer 1 | Existing APIs first **[Mandatory]**; writes only through validated paths **[Mandatory]**; open tool protocols for agents **[Conditional]** on A3+ |
| **3 · Data and knowledge** | What the AI may know | Every index inherits source permissions **[Mandatory]**; lineage recorded **[Mandatory]**; content reviewed before indexing **[Mandatory]** |
| **4 · AI capabilities** | Answers, drafts, scores or actions | Models from the approved catalog with pinned versions **[Mandatory]**; orchestration **[Conditional]** on A3+ or multi-step use |
| **5 · AI control plane** | The single enforcement point | Identity, per-call policy, routing, limits, budgets, off switch per use case, audit events **[Mandatory]** for Medium and above |
| **6 · Human oversight** | Where people check, approve, override and contest | **[Mandatory]** for A2+ and N2; feedback **[Recommended]** for A0–A1 |

### 15.2 Three planes
- **A · Security and governance:** identity, secrets, encryption, data classification, policies, the register, risk classes, a single-owner audit trail, retention. **[Mandatory]**
- **B · Lifecycle and evaluation:** source control for code, prompts, tool definitions, model configurations, permission manifests and evaluation sets; CI/CD with evaluation gates; feature flags; release records. **[Mandatory]** from the first production use case.
- **C · Observability and economics:** usage, latency, errors, quality signals, security events, cost per call, per successful task and per use case, business outcomes. **[Mandatory]** for production use.

### 15.3 Gateway and logging rules
- **A model gateway or equivalent abstraction** is: **[Mandatory]** when more than one model provider is in production use, when D3/D4 data reaches a model, or when any use case acts at A3 or above; **[Recommended]** otherwise once a second production use case exists; **[Optional]** for a single Low-risk use case on an approved tool whose enterprise controls give identity, logging, data rules and an off switch. A platform's own trust layer counts where it meets the same functions, checked feature by feature.
- **Logging.** By default, log metadata, references and hashes. Full prompt and output text is logged only for evaluation datasets with DG approval, for incidents under investigation, or where law or contract requires it. Retention follows the source data's class; personal data in logs is minimized or masked; logs stay retrievable for legal hold within their retention. **[Mandatory]**

### 15.4 Minimum viable set and build order
For a Low-risk use case on an approved tool, six things suffice: organizational sign-in; data rules allowing the classes touched; usage and cost visible; switch-off per team without side effects; a register entry; no writes to a system of record. **[Mandatory]** on the Lite path.

| Step | Build | Unlocks |
|---|---|---|
| 1 | Register, approved tools list, data rules, identity on approved tools | Level 1; Lite-path use cases |
| 2 | Source control for prompts and evaluation sets; a basic evaluation harness; usage and cost dashboards | The first measured use case (Level 2) |
| 3 | Control plane functions; off switch per use case; audit events | P and O use cases at A0–A2 |
| 4 | Retrieval with inherited permissions; lineage | Knowledge use cases on internal data |
| 5 | Permission manifests, short-lived credentials, second-key approvals, R2 runbooks | A3 use cases; operations at R2 |
| 6 | Shared evaluation suites, automatic re-evaluation, portfolio economics | Level 3 and beyond |

No step changes layer 1.

### 15.5 Functions, not products
LIFT never requires a product. Each function can usually be met with what an organization already runs; new tools are needed only when a function can't be met. *(RT8.)*

| Function | Usually met by |
|---|---|
| Identity and on-behalf-of access | The existing identity provider |
| Per-call policy, limits, rate limits | API gateway rules, or a platform's trust layer |
| Budgets and cost tags | Gateway metering plus the cloud or provider billing export |
| Audit events | The existing log pipeline and SIEM |
| Off switch | Feature flags, or a gateway route that can be disabled |
| Evaluation harness | Jobs in the existing CI, with test sets in source control |
| Register | An existing CMDB or service catalog; a spreadsheet at Level 1 |

*Why: [Sitting 5](https://muthu4all.github.io/lift-standard/board/reference-architecture/).*

## 16. Architecture integration patterns

<!--fig:patterns-->
```mermaid
flowchart LR
  subgraph P1[Pattern 1 · Sidecar]
    A1[Legacy app] -- read only --> S1[AI beside it] --> H1[Person acts in the app]
  end
  subgraph P2[Pattern 2 · APIs and events]
    A2[Legacy app] -- events --> S2[AI in the workflow] -- validated API --> A2
  end
  subgraph P3[Pattern 3 · Deeper modernization]
    A3[Legacy core] --> N3[New components with AI built in] --> A3
  end
```

| | Pattern 1 · Sidecar | Pattern 2 · APIs and events | Pattern 3 · Deeper modernization |
|---|---|---|---|
| **What** | AI beside the application reads and helps a person, who acts in the normal screens | AI takes part in the workflow and writes back through validated APIs behind flags | Parts are rebuilt incrementally with AI designed in |
| **Advantages** | No legacy change; fastest; easy to switch off | Real automation; business rules still validate writes | Removes limits that truly block value |
| **Disadvantages** | Value capped at helping people | Needs usable APIs or events; errors reach the system of record, validated | Highest cost and risk; dual running |
| **Security** | Read-only, scoped; injection can mislead only the person | Scoped short-lived service identities; per-call tool checks; second key for high impact; idempotency | New surface during dual running; migration exposure |
| **Migration** | Start here | Read-only first, then one write path at a time behind a flag with a shadow period | Characterization tests first, one capability at a time, old path kept until proven |

**Choosing a pattern:** **[Mandatory]**
1. Default to **pattern 1**.
2. **Pattern 2** needs a measured result from pattern 1 or a strong baseline case, a validated write path, and its class's controls in place. A team may start at pattern 2 when a pattern-1 phase adds nothing, for example when events already exist and the action is A1.
3. **Pattern 3** needs an assessment showing the legacy constraint is the bottleneck, a like-for-like comparison with keep-and-maintain, and board approval at stage 5 as a High-risk item.

*Dissent: SAL holds that pattern 1 first delays seller-facing automation.*

---

# The adoption lifecycle (§17)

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

Each stage is defined in full, with objective, entry criteria, activities, roles, tools, inputs, outputs, acceptance criteria, risks, approval and exit criteria, in [Sitting 6](https://muthu4all.github.io/lift-standard/board/lifecycle/). That definition is part of this standard. **[Mandatory]**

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

---

# Engineering, quality and security (§18–20)

## 18. AI-enabled software development standards

### 18.1 Rules for every activity
1. **AI never merges, approves its own changes, deploys, or changes pipelines or branch protection.** It may open pull requests. Branch protection enforcing this is **[Mandatory]** in every repository where AI agents can write.
2. **Approved tools only**, with terms that exclude training on the organization's code and data and state where data is processed and held (D2 and above). Tools can be switched off per team. **[Mandatory]**
3. **Disclosure.** Substantially AI-generated changes carry a flag (a label or commit trailer). The flag is for measurement; incident reviews treat flagged changes like any other. **[Mandatory]**
4. **Same review standard** for AI-assisted changes. An AI reviewer may be a second reviewer, never the only one. **[Mandatory]**
5. **Review sampling** by QA each quarter to catch rubber-stamping: **[Recommended]** for Medium, **[Mandatory]** for High and above.
6. **Aggregate quality.** The change fail rate and escaped defects of flagged changes are compared each quarter with unflagged ones, **by team, never by person**. If flagged changes do worse, review sampling increases for that team. **[Mandatory]** *(RT7.)*
7. **Supply chain.** AI-proposed dependencies are checked against an allow-list or package review; SAST, secret scanning and SCA run on every change; license scanning covers AI-assisted changes, and suggestions closely matching public code are flagged where tools allow. **[Mandatory]** *(RT12.)*
8. **No secrets or production data in prompts.** **[Mandatory]**
9. **Context files** describing build, test, conventions and no-go areas, without secrets. **[Recommended]**
10. **Documents AI tools read are reviewed before indexing.** **[Mandatory]**

### 18.2 Maximum autonomy by activity
| Activity | Typical AI use | Max | Mandatory human check |
|---|---|---|---|
| Requirements and analysis | Questions, gap and conflict detection, draft stories and criteria, impact suggestions | A2 | Use-case owner and QA approve stories and criteria |
| Code development | Drafts, completion, explanation, refactoring, legacy analysis | A2 | Full review before merge; knowledge holder confirms legacy explanations before they're published |
| Code review | Comments on quality, security, performance, standards, regression risk | A1 | Human reviewer decides; scanners remain the gate |
| Bug fixing | Classify, summarize logs, suggest causes and fixes, draft patches and regression tests | A2 | Engineer confirms the cause; the regression test must fail on the unfixed code |
| Testing | Draft unit, integration, API, regression, performance and security tests; synthetic data | A2 | Tests reviewed against requirements; DG confirms synthetic data holds no real personal data |
| Documentation | Code, API and architecture docs, release notes, knowledge articles, runbooks | A2 | Owner approves; runbooks tested before use |

**AI-written tests count as release evidence only if** they were reviewed against the requirement, derived from the requirement separately from the code, or shown to fail on a seeded defect. **[Mandatory]**

The full activity tables, with quality checks, risks and audit evidence per task, are in [Sitting 7](https://muthu4all.github.io/lift-standard/board/engineering-standard/) and form part of this standard.

### 18.3 Technology notes
Technology layers add platform rules, for example: Salesforce coverage rules don't replace the evidence rule above; generated Apex is reviewed for governor limits and bulk safety; mainframe translation needs behavior-equivalence tests against the original; ERP changes prefer vendor extension points, and AI-drafted core modifications are High risk.

## 19. AI-enabled quality engineering

### 19.1 Two tracks
Deterministic outputs (code, configuration, structured data) are tested exactly. Probabilistic behavior is judged statistically: a pass rate on a representative held-out set, with sample size and uncertainty, over repeated runs where outputs vary.

### 19.2 Evaluation rules **[Mandatory]**
1. Held-out test sets are versioned and kept apart from anything builders tune on.
2. Results carry their uncertainty; small samples can't pass a High or Critical gate.
3. Thresholds come from the baseline and are recorded before testing.
4. AI graders are used only after calibration against people, rechecked when either model changes.
5. Production outputs are sampled by people each review period (P and O use cases).

### 19.3 Dimensions, scaled by class
Functional and semantic correctness, reliability, reproducibility, groundedness, hallucination rate, security, bias and fairness, robustness, regression, human acceptance and accessibility. **Low** use cases evaluate functional correctness, security basics and human acceptance; the rest apply as the risk class and the use case require. *(RT11.)*

### 19.4 Testing levels
Component · integration · system · acceptance · AI evaluation · security and adversarial · performance (including cost under load) · production monitoring.

**What stays with people:** business acceptance; setting thresholds; labeling the first gold set; judging whether an AI grader is good enough; red-team judgment for High and Critical; reading production samples; every gate decision.

**Minimum way to start:** a labeled spreadsheet and a script in the existing CI; published community adversarial sets before a dedicated red team. *(RT4.)*

*Why: [Sitting 8](https://muthu4all.github.io/lift-standard/board/quality-and-security/).*

## 20. Security and risk management

### 20.1 Risks
| Risk | OWASP LLM Top 10 (2026) / Agentic Top 10 | Main LIFT control |
|---|---|---|
| Sensitive data exposure | LLM02, LLM08 | Data classes, masking, logs by reference |
| Prompt injection | LLM01, ASI01 | Read content treated as untrusted; per-call checks; second key |
| Insecure output handling | LLM10, ASI05 | Validate and encode output; generated code runs only in a sandbox |
| Excessive permissions, privilege escalation | LLM03, ASI03 | Permission manifests; least privilege; on-behalf-of identity |
| Unauthorized tool execution | ASI02 | Allow-listed tools; per-call policy |
| Poisoning of data, memory or indexes | LLM05, LLM09, ASI06 | Review before indexing; lineage; re-validation |
| Supply chain (models, packages, agents) | LLM04, ASI04 | Approved catalog; provenance; allow-lists |
| Insecure integration between components or agents | ASI07 | Authenticated, authorized calls; no implicit trust |
| Insufficient oversight, cascading failure | ASI08, ASI09, ASI10 | Tested reviewers; limits; circuit breakers; off switch |
| Runaway cost | LLM06 | Budgets and hard ceilings |
| Misinformation | LLM07 | Groundedness checks; review before publishing |
| Provider dependency and unavailability | n/a | Exit plan; provider-neutral evaluation; fail to degrade |

The OWASP lists are community guidance and change; the mapping is rechecked at every review.

### 20.2 Four risk classes
<!--fig:risk-->
```mermaid
quadrantChart
  title Base risk class
  x-axis Low likelihood --> High likelihood
  y-axis Low impact --> High impact
  quadrant-1 High or Critical
  quadrant-2 Medium or High
  quadrant-3 Low
  quadrant-4 Medium
```

1. **Base class** from impact (1 Minor to 4 Severe) and likelihood that the error gets through (1 Rare to 4 Expected), using the grid.
2. **Raise one step** for each that applies: D3/D4 data; A3/A4 autonomy; N1 used in pay, access or service levels; the error can't be undone in the normal correction window.
3. **Apply the floors** (§6.7).
4. **Record** who classified it and why. SEC and DG classify; the board confirms High and Critical. **[Mandatory]**

### 20.3 Legal duties
Legal requirements that apply, for example an EU AI Act high-risk category (whose obligations were moved by the 2026 Digital Omnibus to 2 December 2027 for Annex III systems and 2 August 2028 for Annex I systems), are recorded beside the class and met in full. **The class never lowers a legal duty.** **[Mandatory]**

### 20.4 Mandatory controls by class
| Control | Low | Medium | High | Critical |
|---|---|---|---|---|
| Register entry with owner, class and off switch; approved tools or catalog models; data rules; usage and cost monitoring | ✓ | ✓ | ✓ | ✓ |
| Threat model (one page for Medium, RT13) | | ✓ | ✓ | ✓ |
| Control plane enforcement; held-out evaluation with recorded thresholds | | ✓ | ✓ | ✓ |
| Human approval per consequential action (A2), or written limits with reversal (A3) | | ✓ | ✓ | ✓ |
| Off switch tested before G5; model-unavailability drill (RT5) | | ✓ | ✓ | ✓ |
| Provider contract checklist before G3 (RT12) | | ✓ | ✓ | ✓ |
| Adversarial testing before G5; second key for irreversible actions; tested reviewers; shadow run; contest route for N2; quarterly review | | | ✓ | ✓ |
| Independent red team with binding findings; sponsor sign-off at G2–G5 | | | | ✓ |

### 20.5 The off switch **[Mandatory]**
1. Every use case has one at the control plane, operable by OPS, SEC or the AO without a deployment.
2. Three positions: off, degrade (A1 suggestions only), on.
3. Switching off never breaks the legacy application; where a workflow depends on the AI, the fallback is designed at stage 5 and tested at G5.
4. Pending AI actions are held and listed for a person, never dropped or silently completed (A3 and above).
5. It's tested before G5 and after any change to the fallback; an untested switch counts as missing.
6. When the model is unavailable, the use case fails to degrade or off, never open (RT5).
7. Turning it back on is a logged decision made after the cause is understood.

### 20.6 People who deal with AI
Where law or policy requires, and by default for customer-facing content, people are told when content was produced by AI. MKT and DG own the policy. **[Conditional]** *(RT12.)*

*Why: [Sitting 8](https://muthu4all.github.io/lift-standard/board/quality-and-security/) and [Sitting 13](https://muthu4all.github.io/lift-standard/board/red-team/).*

---

# Delivery and operations (§21–23)

## 21. AI-aware CI/CD

<!--fig:pipeline-->
```mermaid
flowchart LR
  C1[Code change] --> G[Pipeline gates]
  C2[Prompt change] --> G
  C3[Model change] --> G
  C4[Tool or permission change] --> G
  C5[Data or index change] --> G
  G --> E{Evaluation and adversarial}
  E --> A{Approval}
  A --> R[Staged rollout]
  R -- stop condition --> B[Automatic rollback]
```

### 21.1 Everything that changes behavior goes through the pipeline
Code, prompts and context templates, model configuration (with **pinned** model identifiers and a fallback), tool definitions, permission manifests, evaluation suites and test sets, and index configuration are versioned in source control and released together under one release record. Nothing is edited in production. "Latest" is not a version. **[Mandatory]**

### 21.2 What AI may and may never do in the pipeline
AI may explain findings and failures, act as a second reviewer, draft tests and release notes, prioritize test runs, triage scan results, act as a calibrated evaluation grader, and watch canary metrics. AI may **never** suppress or close a security finding, approve or merge, change build or pipeline definitions unreviewed, add dependencies outside the allow-list, skip or delete failing tests, lower a threshold, approve a deployment, or promote a rollout past a stop condition. **[Mandatory]**

### 21.3 Eight gates
| Gate | Passes when | Applies to |
|---|---|---|
| 1 Build and test | Reproducible build; tests pass | All |
| 2 Security | No unresolved new critical or high findings; secrets clean; dependencies allowed; license scan | All |
| 3 Evaluation | Held-out evaluation meets recorded thresholds; no dimension regresses beyond tolerance | Changes to prompts, models, tools, retrieval or the code around them |
| 4 Adversarial | Injection, leakage and tool-misuse suites pass | Medium and above; every prompt, tool or permission change |
| 5 Permission diff | Manifest changes shown as a diff and approved by APPSEC (and AO for writes to a system of record) | Any permission change |
| 6 Cost | Cost per task within the G4 ceiling | Model or prompt changes |
| 7 Approval | Human approval under change management | All production releases |
| 8 Staged rollout | Canary or percentage rollout behind a flag, with automatic rollback | P and O use cases |

### 21.4 Five kinds of change
| Change | Re-evaluation | Approval |
|---|---|---|
| Application code | Evaluation suite if AI inputs, outputs or tools are touched | Normal change approval |
| Prompt | Full evaluation and adversarial suites; no prompt change is "trivial" | DEV or AIA reviewer; UCO if user-visible behavior changes |
| Model (including a provider-side update or deprecation) | Evaluation, adversarial, performance and cost | AIA + QA; board for High and Critical |
| Tool or permission | Adversarial and permission tests; risk class re-checked | APPSEC + AO; board if class or autonomy rises (a step up is a stage-5 redesign) |
| Data or index | Groundedness and retrieval evaluation; permission inheritance re-tested | DATA + DG |

Re-evaluation is automated in the pipeline before Level 3 is claimed (§11). The cost of evaluation per change is measured as part of running cost (§24).

*Why: [Sitting 9](https://muthu4all.github.io/lift-standard/board/cicd-and-operations/).*

## 22. Production deployment standards

Before G5, for every production use case: **[Mandatory]**
1. Controls for the risk class are in place, each with evidence (§20.4).
2. Release evaluation and, for Medium and above, adversarial testing have passed on the release candidate.
3. The register entry is complete with versions and the off switch.
4. Runbooks and the AI incident procedure (Template 15) exist and have been rehearsed.
5. **OPS tests the off switch itself**, and for Medium and above runs a **model-unavailability drill**. *(RT5.)*
6. Monitoring and alerts from Template 14 are live; costs are tagged; the hard budget ceiling is set.
7. Capacity and provider rate limits are checked against peak, not average.
8. Support teams are briefed; users are told what's changing and, where required, that they're dealing with AI.
9. High and Critical: a shadow run has been completed.
10. User-facing changes: accessibility tested.
11. Rollback to the pinned prior version has been tested once.
12. **OPS accepts.** Without OPS acceptance, nothing deploys.

Rollout is staged with stop conditions. Provider deprecation notices are tracked as planned model changes with a date. **[Mandatory]**

## 23. AI operations and maintenance

### 23.1 Production action levels
| Level | Examples | Approval | Evidence |
|---|---|---|---|
| **R0** Read-only investigation | Read logs, metrics, traces, tickets, runbooks | Access approved once by AO and SEC | Access log |
| **R1** Suggested change | "Restart service X", "roll back release 4.2" | None for the suggestion; the person acting follows change rules | Suggestion, reason and outcome logged |
| **R2** Low-risk reversible change | Restart a stateless service; re-queue a failed job; scale within limits | The runbook is approved under change management (OPS + AO); each run is automatic within it | Execution log, health check, rollback if any, announcement |
| **R3** High-risk modification | Configuration, data fixes, schema, security settings, deployments | **Never by AI alone.** A person executes or approves each step | Change record with the human approver |

### 23.2 Every consequential action **[Mandatory]**
- **Authorized** at the time, by the control plane, for this identity, tool and limit.
- **Traceable** to the request, inputs, component versions, the policy that allowed it and the accountable person.
- **Recoverable**: the undo is known before it runs; irreversible actions need a second key first.

### 23.3 Activities
Incident classification and priority (R1; P1 routing stays rule-based), root-cause suggestions (R0–R1), log summarization (R0, logs by reference), knowledge retrieval from reviewed articles only (R0), problem clustering (R1), ticket routing (R2 within routing rules), runbook recommendations (R1), controlled automation (R2 only), alert correlation (R1; suppression rules R2 only if pre-approved and logged).

### 23.4 Circuit breakers and budget ceilings **[Mandatory]**
- An R2 runbook that runs more often than its expected rate stops itself and pages a person.
- Each use case has a **hard budget ceiling** at the control plane, set by FIN at G4. At the ceiling it degrades automatically, as its design states, and pages the owner. Raising the ceiling is a logged FIN decision. *(RT9.)*

### 23.5 Incidents
AI incidents follow the organization's incident process plus Template 15: degrade or switch off first, hold pending actions, roll back the changed artifact, confirm the legacy path, remedy those affected, find the cause in a blameless review, and re-enable by a logged decision. SEC becomes accountable for security incidents.

---

# Economics and organization (§24–27)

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

The [calculator](https://muthu4all.github.io/lift-standard/calculator/) runs formulas 1–4 and 8.

### 24.4 Before-and-after method **[Mandatory]**
Baseline over at least one full business cycle with the same definitions; same scope, per-unit where possible; a comparison group where possible (mandatory for revenue claims); every cost included; measured at 30, 90 and 180 days (**[Recommended]**); ranges, not points; FIN signs the numbers; improvements from unrelated changes are named and excluded.

### 24.5 When AI adds cost, and when not to use it
Watch for: low volume with high fixed cost; review eating the gain; agent loops; rework; tool sprawl; price and model changes; evaluation upkeep; the wrong tool.

**Do not proceed with AI** when there's no baseline and none can be collected; a deterministic solution meets the need at lower total cost; the case needs cash but offers only released capacity; human intervention cost equals or exceeds the benefit at expected accuracy; the class's mandatory controls can't be met with positive net savings and no accepted non-financial reason; there's no named owner; or the exit cost is unacceptable. **[Mandatory]** AUD reviews a sample of do-not-proceed decisions each year.

*Why: [Sitting 10](https://muthu4all.github.io/lift-standard/board/economics/). Dissent: SAL holds the do-not-proceed list will be used to block ideas.*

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

The matrix covers sixteen roles across eleven decisions for a Medium-risk use case, with **exactly one accountable role per decision**. For other classes, the gate approvers in §17.2 apply. SEC becomes accountable during security incidents. A *material change* raises the class, autonomy or data class, changes model family or provider, or adds write access to a system of record. The full matrix and its notes are in [Sitting 11](https://muthu4all.github.io/lift-standard/board/operating-model/) and are part of this standard. **[Mandatory]**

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
[Templates 1–16](https://muthu4all.github.io/lift-standard/toolkit/application-discovery/) cover every stage, each with typed fields, instructions, an illustrative example and a JSON Schema. Approvers record one sentence on what in a template changed their view; templates that never change a decision are reviewed for removal. Fields already in the register are filled from it. **[Recommended]**

### 27.3 Waivers
A waiver states the rule, reason, compensating control, residual risk and an expiry no later than the next G6. SEC and DG approve for Low and Medium, the board for High, board and sponsor for Critical. Waivers are listed in the register and reported quarterly by AUD. A waiver can never override a legal duty, a floor or the off switch. **[Mandatory]**

*Dissent: SEC holds there should be no waivers for Critical.*

### 27.4 Contracts and unsanctioned use
- Provider terms on data use, training, retention, notice of model changes, data location and exit are checked against a contract checklist owned by FIN and DG before G3. **[Mandatory]** for Medium and above.
- **Amnesty:** existing unsanctioned AI use is registered without penalty within a window the board sets when adopting LIFT; after that, unregistered use is a finding. **[Mandatory]** *(RT12.)*

---

# Roadmap, improvement and the board's recommendation (§28–31)

## 28. Implementation roadmap

These are **planning horizons, not delivery dates**. Adapt them to size, complexity and risk.

| Horizon | Focus | Done when |
|---|---|---|
| **First 30 days** | Establish governance; assess applications; collect baselines | Board or Starter group seated with charter and quorum; amnesty opened; approved tools list and data rules published; register started; two or three candidate applications through discovery; baselines being collected |
| **Days 31–60** | Prioritize; establish the architecture; pick pilots | Opportunities scored after the five risk gates; risk classes set; build-order steps 1–2 in place; one or two pilot candidates through G2 with cost ceilings |
| **Days 61–90** | Implement and evaluate the first pilots | Proofs evaluated against pre-written criteria (G3); pilots running with comparison groups; off switch tested; first Lite-path cases flowing with the service target measured |
| **Months 4–6** | Roll out validated use cases | First G4 and G5 decisions; staged rollouts; monitoring and G6 cadence live; the first FIN-signed benefit report (Level 2 where evidence exists); first quarterly Lite-path audit |
| **Months 7–12** | Expand, standardize, optimize | Build-order steps 3–5 as use cases need them; technology layers for the stacks in use; cost of running LIFT reported; first annual review with AUD's data and the dissent list |

| Organization | Adjust |
|---|---|
| Small, or one business unit | LIFT Starter; one application; mostly Lite path; horizons may stretch |
| Mid-sized | Full board monthly; two or three applications; one shared platform step at a time |
| Large or regulated | Full board plus sub-group; layer 3 first with counsel; independent red team for any Critical case; horizons apply per division |

**Start with one application and one Low or Medium use case per unit,** not a program of many.

## 29. Continuous improvement process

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

- **Use cases** are reviewed at G6 at the cadence for their class: keep, modify (back to stage 5 and through the pipeline), suspend (off switch, fix, logged re-enable) or retire (stage 11). Reviews consider replacing part of the AI with something simpler.
- **The standard** is reviewed quarterly in its first year, then every six months. **[Mandatory]**
- **Event-triggered review** within a set period when a cited source is revised (for example, NIST's draft successor to the AI RMF, out for comment until February 2027), an applicable law changes, or a new class of incident appears. **[Mandatory]** *(RT10.)*
- **Versioning.** Major versions change mandatory rules; minor versions clarify. Each version lists what changed and why, so audit can judge practice against the version in force. **[Mandatory]**
- **The first annual review** takes up every recorded dissent with the evidence collected (§30.3).

## 30. Final board recommendations

### 30.1 Decision
The simulated board adopted LIFT 1.0 on 15 December 2026: **16 approve** (5 approve, 11 approve with conditions), **1 defers pending evidence** (SAL), **0 reject**. The members' conditions are part of the decision. Each member's position, reasons and conditions are in [Sitting 14](https://muthu4all.github.io/lift-standard/board/final-decision/).

### 30.2 Areas of agreement
1. No benefit is claimed without a baseline.
2. Weight scales with risk; mandatory checks never disappear.
3. AI never merges, approves, deploys or makes R3 changes alone.
4. The legacy path survives switching AI off.
5. Released capacity is never savings.
6. Dissent stays in the record until evidence settles it.

### 30.3 Unresolved disagreements
| Disagreement | Revisited |
|---|---|
| Speed of the sanctioned route (SAL) | After two quarters of service data |
| Two-thirds for High (SAL) | First annual review |
| Waivers on Critical (SEC) | First annual review |
| Source code on the Lite path (SEC) | First annual review |
| Level 5 and a Level 3 date (CH, QA) | First annual review |
| Number of templates (DEV) | First annual review, with AUD's data |
| Do-not-proceed list (SAL) | AUD's annual report |

### 30.4 Outstanding risks and required improvements
**Risks:** prompt injection only partly solvable; platform capacity; stale evaluation sets; law changing faster than layer 3; unsanctioned use if the sanctioned route is slow; workforce effects hidden in capacity language; a board approving its own standard.

**Improvements for the next version:** multi-agent coordination; technology layers with owners; first-year data on gate time, Lite-path service, template use and governance cost; an independent review of 1.0; an update when NIST's AI RMF successor is final.

## 31. Conclusion

LIFT asks an organization to do fewer things than its ambition suggests and to prove each one. Look at the application before changing it. Identify the uses worth the risk and the cost. Fit each one with controls that match what could go wrong. Tend it with the same evidence that justified it, and retire it when the evidence stops.

The standard is meant to be argued with. Its board disagreed in public, kept the disagreements, and named the evidence that would settle them. An organization adopting LIFT should do the same: start with one application, measure honestly, and change the standard where its own evidence says it's wrong.

---

# Appendices (A–E)

## A. Figures
| Figure | Where |
|---|---|
| Board organization | §9 |
| Lifecycle flowchart | §17 |
| Reference architecture | §15 |
| Integration patterns | §16 |
| AI-aware CI/CD pipeline | §21 |
| Maturity model | §11 |
| Prioritization matrix | §14 |
| Risk classification matrix | §20 |
| RACI matrix | §26 |
| Continuous improvement loop | §29 |

Each figure has its Mermaid source in the Markdown files of this repository.

## B. Implementation checklist
1. Executive sponsor named; board or Starter group seated; charter adopted.
2. Amnesty opened; register started.
3. Approved tools list and data rules published.
4. Branch protection stops AI merges, approvals and pipeline edits.
5. First applications through discovery and baseline (Templates 1, 2).
6. Opportunities through the five risk gates, then scored (Templates 3, 4, 5, 13).
7. Architecture decisions recorded with the off switch designed (Template 6).
8. Test and evaluation strategy with thresholds recorded before testing (Template 11).
9. Proof and pilot evaluated (Templates 8, 9); comparison group where possible.
10. Readiness and pipeline checklists passed; OPS accepts (Templates 10, 12).
11. Monitoring, incident procedure and G6 cadence live (Templates 14, 15, 16).
12. First FIN-signed benefit report; cost of running LIFT reported.
13. Quarterly Lite-path audit and waiver report.
14. First annual review against the dissent list.

## C. Relationship to other frameworks
LIFT doesn't certify anyone and isn't a substitute for any of these. It's built to sit beside them.

| Framework | Kind | How LIFT relates |
|---|---|---|
| NIST AI RMF 1.0 (AI 100-1) | Voluntary guidance | Govern → §7–10, §25; Map → §6, §12–14; Measure → §19, §24; Manage → §17, §20–23, §29 |
| NIST AI 600-1 Generative AI Profile | Guidance | Cross-checked against the risk list in §20.1 |
| NIST SP 800-218 SSDF and 800-218A | Guidance | Secure development practices behind §18 and §21 |
| ISO/IEC 42001:2023 | Certifiable management system | LIFT's governance can feed an AI management system; LIFT certifies nothing |
| ISO/IEC 23894:2023 and 42005:2025 | Guidance | Risk process (§20) and impact on people (§6.6) |
| ISO/IEC 27001:2022 (+ Amd 1:2024) | Certifiable | Security controls rely on an existing ISMS where there is one |
| ISO/IEC 5338:2023 and ISO/IEC/IEEE 12207:2026 | Guidance | The lifecycle in §17 |
| ISO/IEC 25010:2023 and 25059:2023 | Guidance | Quality dimensions in §19 |
| OWASP Top 10 for LLM Applications 2026; OWASP Top 10 for Agentic Applications | Community guidance | Risk mapping in §20.1 |
| EU AI Act as amended by Reg. (EU) 2026/1744 | Law where it applies | Recorded in layer 3; never lowered by the risk class (§20.3) |
| DORA software delivery metrics | Guidance | Baseline measures in §12 |
| Salesforce Trust Layer and Well-Architected | Vendor guidance | Salesforce technology layer only |

## D. Sources
The sources were checked on 14 December 2026 against primary or official pages where they could be reached. The table gives each source's version, status and whether it's a requirement or guidance.

| Source | Version and date | Status | Kind | How LIFT uses it |
|---|---|---|---|---|
| NIST AI 100-1, AI Risk Management Framework (AI RMF 1.0) | 1.0, 26 Jan 2023 | Final, current | Voluntary guidance | Govern, Map, Measure and Manage functions mapped to the LIFT stages |
| NIST SP 2400-101 ipd, "Super Intelligence Risk Management Framework (SI RMF 2.0)" | Initial public draft, 9 Dec 2026; comments to 8 Feb 2027 | Draft | Draft guidance; successor to AI RMF 1.0 with the same four functions | Note as a pending revision only; don't cite as a requirement. There's no "AI RMF 1.1". |
| NIST AI 600-1, Generative AI Profile | 26 Jul 2024 | Final | Guidance | Generative AI risk list, cross-checked against the risk template |
| NIST SP 800-218, SSDF 1.1 | 3 Feb 2022 (Rev. 1 / SSDF 1.2 in draft since 17 Dec 2025) | Final | Guidance (US federal suppliers self-attest) | Secure development practices in the engineering standard |
| NIST SP 800-218A, SSDF profile for generative AI and dual-use foundation models | 26 Jul 2024 | Final | Guidance | AI-specific secure development practices |
| ISO/IEC 42001:2023, AI management system | Edition 1, Dec 2023; adopted unchanged as EN ISO/IEC 42001:2026 | Published | Certifiable (certification bodies accredited to ISO/IEC 17021-1 plus ISO/IEC 42006:2025) | LIFT's governance can feed an AI management system; LIFT itself certifies nothing |
| ISO/IEC 23894:2023, AI risk management guidance | Feb 2023 | Published | Guidance | Risk process for the risk assessment |
| ISO/IEC 42005:2025, AI system impact assessment | May 2025 | Published | Guidance | Impact on people, in the risk assessment |
| ISO/IEC 42006:2025, requirements for bodies certifying AI management systems | Jul 2025 | Published | Accreditation of certification bodies | Background only |
| ISO/IEC 27001:2022 + Amd 1:2024 | Oct 2022, amended 2024 | Published | Certifiable | Security controls rely on an existing ISMS where there is one |
| ISO/IEC 27002:2022 | Feb 2022 | Published | Guidance | Control reference |
| ISO/IEC 5338:2023, AI system life cycle processes | Dec 2023 | Published | Guidance | Lifecycle stages |
| ISO/IEC/IEEE 12207:2026, software life cycle processes | Edition 2, 29 Apr 2026 (2017 edition withdrawn) | Published | Guidance | Lifecycle stages; cite 2026, not 2017 |
| ISO/IEC 25010:2023, product quality model | Nov 2023 | Published | Guidance | Quality characteristics |
| ISO/IEC 25059:2023, quality model for AI systems | Jun 2023; edition 2 at final draft since Jul 2026 | Published, revision pending | Guidance | AI quality characteristics; note the pending revision |
| ISO/IEC 22989:2022, AI concepts and terminology | Jul 2022; Amd 1 (generative AI) at final draft | Published | Guidance | Terminology |
| OWASP Top 10 for LLM Applications, 2026 edition | August 2026 | Published | Community guidance | Security risk categories (LLM01–LLM10:2026) |
| OWASP Top 10 for Agentic Applications ("2026") | 9 Dec 2025 | Published | Community guidance | Agent risk categories (ASI01–ASI10) |
| OWASP Agent Control Standard | v0.1 spec, announced Sep 2026 | Early draft | Emerging spec | Mention as emerging only |
| EU AI Act, Regulation (EU) 2024/1689, as amended by Regulation (EU) 2026/1744 (Digital Omnibus on AI) | Omnibus in force 27 Jul 2026 | Law | Legal requirement where it applies | Applies since 2 Aug 2026 for most provisions; Annex III high-risk duties from 2 Dec 2027, Annex I from 2 Aug 2028; prohibitions and AI literacy since 2 Feb 2025; a ninth prohibition since 2 Dec 2026. Dates checked on Commission and Parliament pages, not on EUR-Lex. |
| Salesforce: Einstein Trust Layer; Agentforce on the Agentforce 360 Platform; Salesforce Well-Architected (five pillars: Trust, Reliability, Operational Excellence, Resource and Cost Optimization, Fairness) | Current Dec 2026 | Vendor guidance | Vendor guidance | Salesforce-specific layer only. The data masking in the Trust Layer doesn't apply to agents (Salesforce architecture guide). |
| The TOGAF Standard, 10th Edition | 2022, Corrigendum 1 May 2025 | Current | Guidance | Architecture decision records and governance vocabulary |
| DORA software delivery metrics | dora.dev guide, Jan 2026 | Current | Guidance | Five metrics: change lead time, deployment frequency, failed deployment recovery time, change fail rate, deployment rework rate |

**Not confirmed on a primary source:**
- The CEN approval date of EN ISO/IEC 42001:2026, and whether it's cited as a harmonized standard under the AI Act (secondary sources say it isn't).
- The exact EUR-Lex text of the Omnibus, including any change to the AI literacy duty (Art. 4).
- The year DORA added deployment rework rate.
- The contents of SSDF 1.2.

## E. Red-team change log
The fourteen changes made after the red-team review (RT1–RT14), each with its reason, vote and the section where it landed, are in [Sitting 13](https://muthu4all.github.io/lift-standard/board/red-team/#4-the-change-log).
