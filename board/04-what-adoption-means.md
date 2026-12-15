---
title: "Sitting 4: what AI adoption means"
part: C
order: 4
summary: "One definition, one taxonomy built on two questions (where the AI sits and how much it may do), a maturity model rebuilt from the bottom, and six problem areas tested for whether AI, plain code or ordinary engineering is the better tool."
---

# Sitting 4: what AI adoption means

> **About this record.** The LIFT board is a *simulated* panel of constructed professional roles. This record is a structured argument, not the minutes of a real meeting. No number below comes from the board; where one is needed, the record says what to measure.

**Quorum check.** The expanded board was present: 12 business and governance members, plus the engineering core (EA, DEV, AIA, PLAT, APPSEC). AUD observed. No application was under decision. Specialists DATA, TEST and SRE attended as advisors at CH's invitation.

## 1. One definition

The first draft came from CH: *"AI adoption is the use of AI in our applications."* Every member found something wrong with it.

- **QA:** "Use" covers an engineer pasting code into a chatbot at midnight. That's AI *use*. Adoption is when the organization decides to use AI and stands behind the decision.
- **FIN:** Then a decision has to include what it costs and what it's for. Otherwise we're adopting a habit, not a capability.
- **OPS:** And it has to include how to stop. A capability you can't switch off isn't adopted; it's installed.
- **AIA:** Not only "in" the applications. Most early value will be *around* them: in how we build, test, document and run them.
- **DG:** And the definition should cover predictive models too, not only language models. A fraud score bolted onto a legacy system raises the same questions.

**Adopted definition (unanimous):**

> **AI adoption** is the deliberate use of an AI capability in the lifecycle, function or operation of an existing application. Each adoption has a named owner, a measured baseline, a risk class, a cost ceiling and a way to switch it off that leaves the application working.

"AI capability" covers generative models, predictive and classification models, retrieval systems and agents that combine them with tools. Use that lacks any of the five elements is **unmanaged use**. LIFT doesn't ban unmanaged use outright. It brings it into the register (see the maturity model, Level 0).

## 2. One framework or several?

The prompt listed eight kinds of AI adoption. The board asked whether each needs its own standard.

| Kind | Example in an existing application |
|---|---|
| AI-assisted software engineering | Coding assistants, AI code review, generated tests |
| AI-enabled application functionality | A summarize button in a claims screen; semantic search in a parts catalog |
| AI-assisted business process automation | Reading inbound documents and filling a work queue |
| AI-supported application maintenance | Explaining legacy code; drafting documentation; dependency upgrades |
| AI-driven operations | Log summarization, incident triage, runbook suggestions |
| Agentic application workflows | An agent that rebooks a shipment by calling three systems |
| AI-based analytics and decision support | A churn score shown to account managers |
| AI-based application modernization | AI-assisted code translation and refactoring |

**The debate:**
- **CTO:** One framework. Eight standards means eight committees and eight ways to say the same thing about logging.
- **SEC:** Agentic workflows aren't like the rest. They *act*. A summarize button that's wrong wastes a minute; an agent that's wrong moves money. They need their own standard.
- **AIA** disagreed with SEC's framing: "agentic" isn't a kind of application, it's a degree of autonomy. A coding assistant that opens pull requests on its own is agentic too. Treat autonomy as a dial that applies to every kind.
- **QA:** Then quality rules differ by where the AI sits, not by the eight labels. AI writing our code is checked by our pipelines. AI inside the product is checked by product tests and users. AI running operations is checked by incidents.
- **SF:** And the platform matters as a third axis. But that's the technology-specific layer the board already agreed (Sitting 2, Q10), not a separate framework.

**Decision C1:** one common governance model, three implementation standards. *(17–0; SEC approves with conditions: the autonomy dial must raise the risk class automatically, see §3.)*

| Governance (common to all) | Implementation standard | Covers |
|---|---|---|
| Register, risk classes, gates, economics, the board, the off switch | **E · AI in engineering** | Assisted software engineering, maintenance support, modernization assistance |
| | **P · AI in the product** | AI-enabled functionality, process automation, agentic workflows, analytics and decision support |
| | **O · AI in operations** | AI-driven operations and production support |

## 3. The taxonomy

Every use case in the LIFT register is described by four answers. The board kept the taxonomy short on purpose: four questions anyone can answer in a meeting.

### 3.1 Where does the AI sit?
**E** engineering, **P** product, **O** operations (§2).

### 3.2 How much may it do? (the autonomy dial)

| Level | Name | The AI… | Example |
|---|---|---|---|
| **A0** | Inform | Answers questions; produces nothing that's used directly | Explains what a COBOL paragraph does |
| **A1** | Suggest | Proposes; a person decides and does the work | Suggests the likely cause of an incident |
| **A2** | Draft | Produces an artifact that a person reviews and approves before it takes effect | Drafts a pull request, a test, a customer reply |
| **A3** | Act, bounded | Acts without per-action approval, inside written limits, and every action can be undone | Re-queues a failed batch job under a runbook; tags tickets |
| **A4** | Act, reviewed after | Acts without per-action approval where some actions can't be easily undone; a person reviews afterward | Rebooks a shipment within a cost limit |

- **APPSEC** pressed for a sixth level, "acts without limits". The board refused to define it, because defining it would imply it's allowed. **LIFT doesn't permit AI to act without written limits.** *(Unanimous.)*
- How a use case earns a higher autonomy level from its track record is a separate question. LIFT points to the Atlas's [Proven Autonomy](https://muthu4all.github.io/proven-autonomy/) framework as one way to do it, and requires only that the step up is evidence-based and approved at a gate.

### 3.3 What data does it touch?
**D0** public; **D1** internal; **D2** confidential (including source code and security configuration); **D3** personal or regulated data; **D4** special-category or highly sensitive data (health, biometrics, financial credentials, data about children). DG noted that source code is classed **D2** by default. It holds secrets, security logic and business rules, and it often ends up in prompts.

### 3.4 Does its output affect a person?
The board resolved open question U1 from Sitting 2 here.
- **N0** affects no individual directly.
- **N1** *prioritizes or informs* work about a person, and a person makes every decision (lead scoring, ticket routing, a churn score shown to a manager).
- **N2** *contributes to an outcome* for a person (a refund denied, an account blocked, an applicant screened out, a price set), even if a person signs it off.

**SAL** accepted this split, since lead scoring is N1. **DG** added a condition: N2 needs a named human decision-maker and a route for the affected person to contest the outcome. In some jurisdictions the law adds more. That legal check belongs in the risk assessment, not in the taxonomy. *(Decision C2: adopted 17–0, with SAL's earlier deferral withdrawn.)*

### 3.5 From the four answers to a risk class
The taxonomy feeds the risk classes defined in Part G (Low, Medium, High, Critical). The board fixed three floors now so that no later scoring can argue past them:
1. **A3 or A4** with **D3 or D4** is at least **High**.
2. **N2** is at least **High**.
3. **A4** in production on a system of record is **Critical** unless every action is reversible within the business's normal correction window.

## 4. The maturity model

### 4.1 The argument against the draft
The prompt's draft ran from "Level 0: no AI" to "Level 5: optimized". The board rebuilt it after four objections.
- **SEC:** Level 0 isn't "no AI" anywhere I know. It's AI used without anyone knowing. The bottom rung must be *unmanaged*, because that's the riskiest state, not the safest.
- **QA:** Levels become a race. An organization at Level 2 with honest numbers is in a better place than one claiming Level 4 without them. The model must reward evidence, not the volume of AI in use.
- **FIN:** Every level needs a test that can be failed. "AI integrated across multiple activities" can't be failed; "a benefit measured against a baseline and reported" can.
- **CTO:** Maturity belongs to the organization, but applications differ. A stable payroll system may rightly stay at Level 1 forever.

### 4.2 The LIFT maturity model

<!--fig:maturity-->
```mermaid
flowchart LR
  L0[0 · Unmanaged] --> L1[1 · Sanctioned] --> L2[2 · Measured] --> L3[3 · Repeatable] --> L4[4 · Governed autonomy] --> L5[5 · Self-correcting]
```

Each level's **exit criteria** are the next level's **entry criteria**. Every criterion is evidence that exists or doesn't. None is a target number; the organization sets its own targets from its baselines (Sitting 2, D2).

| Level | Name | What's true | Entry criteria | Exit criteria (evidence) |
|---|---|---|---|---|
| **0** | Unmanaged | AI is used, or may be, without inventory, rules or owners | None | 1. An inventory of AI tools and features in use, from a survey of every team and a review of expense and network records. 2. A named executive sponsor. 3. The board chartered. |
| **1** | Sanctioned | People use approved AI tools under written rules | Level 0 exits met | 1. An approved tools list with a named owner (resolves U2). 2. Data rules saying which data classes may go to which tool. 3. Training completed by the people using the tools, recorded. 4. A register of AI use cases, even if it holds only tool use. |
| **2** | Measured | At least one use case has gone through the LIFT gates and its result was measured against a baseline | Level 1 exits met | 1. At least one use case through stage 10 with a benefit report against its baseline, positive or negative. 2. At least one use case stopped or redesigned by a stop rule, or a record that none has yet hit one. 3. Cost per successful task reported for each production use case. |
| **3** | Repeatable | AI is used in several lifecycle activities across several applications, on shared foundations | Level 2 exits met | 1. A shared control plane (gateway or equivalent) in use for production AI. 2. CI/CD gates for prompts, models, tools and permissions (Part H) in at least the applications with production AI. 3. Reusable evaluation suites. 4. The Lite path used for Low-risk cases. |
| **4** | Governed autonomy | AI acts (A3 and above) where justified, under controls that have been tested | Level 3 exits met | 1. Every A3/A4 use case has a tested off switch: tested in production-like conditions, with the result recorded. 2. Human review controls tested with real reviewers (Sitting 3, E8). 3. Twice-yearly benefit and incident report to the sponsor. 4. An AI incident handled end to end under the incident procedure. |
| **5** | Self-correcting | The portfolio is managed by evidence, and the standard improves from it | Level 4 exits met | (Ongoing) 1. Model, prompt or permission changes trigger re-evaluation automatically. 2. Stop rules are exercised and their decisions recorded. 3. The standard has been revised from incident and pilot findings at least once. 4. Exit costs for main AI suppliers have been estimated and reviewed within the year. |

**Rules for using the model** *(decision C3, unanimous)*:
1. Maturity is assessed for the **organization**. Each application has a **target autonomy** (A0–A4), not a target maturity level.
2. The board sets **no level target** as a goal in itself. Levels describe capability, and moving up is justified by use cases that need it.
3. A level is claimed only with its evidence. AUD may test any claim.
4. An organization can **fall back** a level. For example, if the off switch fails its test, Level 4 is lost until it's fixed.

**Recorded dissent:** CH wanted Level 3 as a stated two-year ambition, "or nobody will fund the platform." FIN and QA opposed it as exactly the race the model is meant to avoid. CH accepted the rule but asked that the twice-yearly report show the level, so that progress is visible. That was adopted.

## 5. The six problem areas

For each area, the board asked of every candidate the same three questions. **Is AI the best tool?** Or would deterministic automation (rules, scripts, static analysis) do better, or ordinary engineering, or a mix? **What must stay with a person?** And **how would we know it worked?** No benefit size is claimed; each row names what to measure.

**Key:** AI = an AI capability; Det = deterministic automation (rules, scripts, static analysis, existing tools); Eng = conventional engineering or process change.

### 5.A Cost reduction

| Candidate | Best tool | Stays with a person | Measure |
|---|---|---|---|
| Development effort | AI (drafting) + Eng | Design decisions, review of every change | Lead time for changes; review time; rework rate |
| Bug-fixing effort | AI (triage, cause suggestions) + Det (static analysis) | Accepting a fix | Time to fix by severity; reopen rate |
| Testing spend / manual regression | Det (automation) first, AI to draft tests | Which requirements matter; accepting tests as evidence | Regression cycle time; escaped defects |
| Production support | AI (summaries, knowledge retrieval) + Det (routing rules) | Any change to production | Time to diagnose; tickets per user; repeat incidents |
| Documentation and knowledge transfer | AI (drafts) | Accuracy sign-off by a knowledge holder | Onboarding time; reviewer correction rate |
| Technical debt | Det (analysis) + AI (refactoring drafts) | Prioritization; acceptance | Debt indicators chosen per stack; change failure rate |
| Repetitive operational tasks | Det (scripts, runbooks) first; AI only where inputs vary | Approval of the runbook | Toil hours; error rate |

**FIN's warning, adopted into the record:** AI can raise cost through usage fees, review time, evaluation, rework of plausible-but-wrong output, and the platform to run it all. Every cost row must be netted against these (Part I).

### 5.B Software quality
- **AI helps** with: spotting defect patterns in review, drafting tests for untested code, finding inconsistencies in requirements, summarizing regression risk from a change, and root-cause suggestions.
- **Det does better** at: known vulnerability scanning, linting, type checking, dependency checks and coverage measurement. These are repeatable and cheap, and AI shouldn't replace them.
- **Stays with a person (QA, decision C4):**
  - accepting a test as evidence;
  - approving a release;
  - accepting a security finding as resolved;
  - judging whether documentation is correct.
- **QA's rule:** a test written by the same AI that wrote the code it tests isn't independent evidence. It counts only after a person has checked it against the requirement, or if it was derived from the requirement separately.

### 5.C Engineering productivity
- Coding assistants, code explanation, pull request summaries, review assistance, documentation drafts and requirements analysis are all **AI-appropriate at A1–A2**.
- **Automated debugging** and **automated refactoring** are A2 at most: they are drafts for review.
- **The risk the board spent longest on:** accepting AI-generated code without enough verification.
  - **DEV:** review fatigue is real. A reviewer who sees ten plausible changes a day stops reading the eleventh.
  - **APPSEC:** generated code repeats insecure patterns from its training data and suggests packages that don't exist or aren't vetted.
  - **Agreed controls (details in Part F):**
    - the same review standard for AI-generated and human-written changes;
    - a disclosure flag on AI-assisted changes, so sampling and measurement are possible;
    - dependency allow-lists;
    - static analysis on every change;
    - periodic sampling of approved reviews to catch rubber-stamping.

### 5.D Legacy modernization
| Problem | Where AI is practical | Where conventional methods remain better |
|---|---|---|
| Undocumented applications | Explaining code, drafting documentation, mapping call chains, with a knowledge holder checking | Interviews with the people who run it; reading production behavior |
| Old languages (COBOL, RPG, PL/I…) | Understanding and documenting; drafting tests that capture current behavior | Bulk translation: proven conversion tools and incremental replacement give more predictable results. AI translation only with behavior-equivalence tests run against the original. |
| Outdated frameworks | Drafting upgrade changes; explaining breaking changes | Vendor upgrade guides and tools; dependency managers |
| Missing tests | Drafting characterization tests that pin current behavior | Coverage tools; production traffic replay where allowed |
| Monoliths | Suggesting seams and boundaries | Incremental replacement (the strangler-fig approach), domain modeling with the business |
| Dependency problems | Explaining and proposing upgrades | Software composition analysis tools |
| Database constraints | Explaining schemas and queries | DBA-led change; never AI-generated changes to production schemas without the normal process |
| Integration limits | Drafting adapters | Existing integration platforms |
| Few experienced developers | Faster onboarding and code understanding | Pairing, documentation ownership, succession planning |

- **CTO's summary, adopted:** AI makes old systems easier to *understand*, *test* and *change safely*. It doesn't make it safe to *replace them in one go*.
- **EA added:** every modernization proposal is compared with *keep and maintain* at the same level of detail (Sitting 2, Q7).
- The Atlas's [Load-Bearing](https://muthu4all.github.io/load-bearing/) Survey is one way to assess an application before deciding.

### 5.E Operations and maintenance
- **AI-appropriate:** log summarization, incident classification, cause suggestions, knowledge retrieval from runbooks and past incidents, ticket analysis, and trend detection for predictive maintenance where the data supports it.
- **The board drew one line, recommendation versus execution (decision C5), with four action levels for production:**

| Level | What the AI may do in production | Approval |
|---|---|---|
| **R0** | Read-only investigation: read logs, metrics, tickets, runbooks | Access approved once, by role; logged |
| **R1** | Suggest an action, with its reason and runbook reference | None for the suggestion; the person acting follows normal change rules |
| **R2** | Execute a low-risk, reversible action that's named in an approved runbook (restart a service, re-queue a job, scale within limits) | The runbook is approved under change management; each execution is logged and announced; automatic rollback if the health check fails |
| **R3** | Execute anything else: configuration, data, schema, security settings, deployments | **Not permitted to AI alone.** A person executes, or approves each action under normal change control |

- **OPS insisted:** the R2 list is short, named and reviewed. "Low-risk" isn't a judgment the AI makes at run time.
- Details are in Part H.

### 5.F Business value
Each candidate must name a business outcome and its measure before it enters the register.

| Candidate | Business outcome to measure |
|---|---|
| Intelligent search | Time to find; search abandonment; tickets avoided |
| Business insights and decision support | Decision speed; the outcome of decisions made with the insight against a comparison group |
| Workflow optimization | Cycle time; handoffs; error rate |
| Customer support | Resolution time; repeat contacts; customer satisfaction; escalations |
| Sales intelligence | Win rate or cycle time against a comparison group (SAL agreed to a comparison group, which FIN required) |
| Marketing intelligence | Campaign cycle time; conversion against a holdout; complaints and opt-outs (MKT added those two) |
| Predictive analytics | Precision and recall against outcomes; the value of acting on a correct prediction minus the cost of acting on a wrong one |
| Knowledge management | Time to answer; answer accuracy on a test set |
| Process automation | Throughput; exception rate; cost per transaction |

**BPO's rule, adopted:** if the outcome can't be measured, the candidate stays out of the register until it can. This isn't a ban; it's a deferral.

## 6. Decisions
| ID | Decision | Vote |
|---|---|---|
| C1 | One governance model, three implementation standards (E, P, O) | 17–0 (SEC with conditions, met in C2 and §3.5) |
| C2 | The taxonomy: placement, autonomy A0–A4, data D0–D4, people N0–N2; no level beyond A4; three risk floors | 17–0 |
| C3 | The maturity model (Levels 0–5) and its four rules of use | 17–0 (CH approve with conditions: level shown in the twice-yearly report; met) |
| C4 | Acceptance of tests, releases, security closures and documentation stays with people | 17–0 |
| C5 | Production action levels R0–R3; AI never executes at R3 alone | 17–0 |
| C6 | No candidate enters the register without a measurable outcome | 16–1 (SAL deferred: worried about early-stage ideas; answered by allowing an "idea" status outside the register) |

Open for the next sitting: the reference architecture (U5, U6).
