---
title: "Sitting 1: the board and its charter"
part: A
order: 1
summary: "Who sits on the initial AI Transformation Board, what each member wants and fears, and the charter and quorum rules they agreed before discussing anything else."
---

# Sitting 1: the board and its charter

> **About this record.** The LIFT board is a *simulated* panel. Its members are constructed professional roles, not real people. Its meetings are a structured way of testing the standard from many points of view; they are not real consultations, and no person or organization has endorsed the result. Where members disagree, the disagreement is real to the argument and is kept in the record.

## 1. Why the board was formed first

An AI adoption standard written by engineers alone tends to answer the question "what can we automate?" An organization needs a different question answered first: "what should we change, at what cost and risk, and who decides?" So the first board has no engineering specialists. It holds the business, governance, quality, financial and operational viewpoints. It decides later, after its first deliberation, which engineers it needs (see [Sitting 3](03-engineering-board.md)).

## 2. The initial board

Eleven members were proposed. During its first deliberation ([Sitting 2](02-first-deliberation.md)) the board added one more voting member and one non-voting observer (see §2.3), so the initial board ends with twelve voting members and one observer. This record shows the charter as amended in Sitting 2.

### 2.1 Members at a glance

| Code | Role | Represents | Holds a vote |
|---|---|---|---|
| **CH** | Board Chair, Enterprise AI Transformation Leader | Enterprise outcomes, the standard itself | Yes, plus the casting vote |
| **CTO** | CIO / CTO representative | Technology strategy and the existing estate | Yes |
| **QA** | Head of Quality Assurance | Software quality and release confidence | Yes |
| **SF** | Salesforce Platform representative | Salesforce-based applications | Yes, on Salesforce matters (§4.3) |
| **SAL** | Sales Leadership representative | Revenue operations and CRM users | Yes, when sales processes are affected |
| **MKT** | Marketing Leadership representative | Campaigns, customer data use, brand | Yes, when marketing processes are affected |
| **FIN** | Finance and Commercial representative | Cost, return and contracts | Yes |
| **SEC** | Cybersecurity and Risk representative | Security, privacy and operational risk | Yes, plus a risk hold (§4.4) |
| **DG** | Data Governance and Compliance representative | Data quality, lineage, regulation | Yes, plus a risk hold (§4.4) |
| **OPS** | Application Operations and Support representative | Production support and reliability | Yes |
| **BPO** | Business Process Owner / Product Management representative | The workflow the application serves | Yes |
| **PPL** | People and Change Lead *(added in Sitting 2)* | The workforce, roles, skills and change | Yes |
| **AUD** | Internal Audit *(observer, added in Sitting 2)* | Independent assurance | No |

### 2.2 Member profiles

Each profile gives the member's background, what they're responsible for on the board, the outcome they push for, what worries them, the authority they bring and where their own interests pull against the board's.

#### CH · Board Chair, Enterprise AI Transformation Leader
- **Background:** has run large change programs across business and IT and has seen at least one well-funded AI program stall after its pilots.
- **Responsible for:** setting the board's vision and objectives, keeping discussion on enterprise outcomes, challenging assumptions, resolving conflicts, insisting on evidence, leading final approval.
- **Pushes for:** a standard the whole organization can use, adopted fast enough to matter.
- **Worries about:** a board that produces paper instead of decisions; a standard so heavy that teams route around it.
- **Authority:** convenes the board, sets the agenda, casts the deciding vote on a tie, escalates to the executive sponsor.
- **Competing interest:** the chair's program is judged on adoption, so the chair may lean toward speed over caution. The board asked the chair to state this whenever it matters.

#### CTO · CIO / CTO representative
- **Background:** owns the technology strategy and the budget for the existing application estate, much of it older than the people maintaining it.
- **Responsible for:** fit with enterprise architecture, spotting modernization opportunities, technology sustainability, making sure standards scale across projects.
- **Pushes for:** fewer platforms, reusable patterns, nothing that adds a new silo.
- **Worries about:** every team picking its own AI tools; vendor lock-in; AI pilots that leave unowned code behind.
- **Authority:** approves architecture standards and platform choices.
- **Competing interest:** existing platform contracts and in-flight programs. A standard that favors one platform would ease the CTO's job but harm the standard's neutrality.

#### QA · Head of Quality Assurance
- **Background:** runs testing for applications with thin automated coverage and long manual regression cycles.
- **Responsible for:** the impact of AI on quality; automated testing opportunities; defect prevention and detection; risks in AI-generated code; acceptance criteria, quality gates and quality metrics.
- **Pushes for:** evidence before release, every time, whoever or whatever wrote the change.
- **Worries about:** AI-generated tests that pass because they test the code rather than the requirement; reviewers approving AI-written changes they didn't read.
- **Authority:** owns the quality gates; can block a stage gate on quality grounds.
- **Competing interest:** AI test generation could shrink the manual testing headcount QA manages. QA declared this on day one.

#### SF · Salesforce Platform representative
- **Background:** runs a large Salesforce org with Apex, Lightning Web Components, Flows, managed packages and integrations to older back-office systems.
- **Responsible for:** AI adoption in Salesforce-based applications, covering Apex, LWC, Flows, metadata, permissions, platform limits, testing and deployment, and for saying which Salesforce practices generalize and which don't.
- **Pushes for:** using the platform's own trust and permission features before building around them.
- **Worries about:** a generic standard that ignores governor limits, the metadata deployment model and the permission model; AI features switched on in production orgs without review.
- **Authority:** owns Salesforce org standards and release approval for the platform.
- **Competing interest:** familiarity with one vendor's AI roadmap may bias SF toward that vendor's tools. The board asked SF to separate "Salesforce-specific" from "universal" in every recommendation.

#### SAL · Sales Leadership representative
- **Background:** leads a sales organization that lives in the CRM and loses time to bad data, slow quotes and duplicate records.
- **Responsible for:** sales operations improvements, CRM productivity, customer and revenue opportunities, the quality of AI-generated sales insight, and the revenue impact of unreliable software.
- **Pushes for:** visible wins for sellers within a quarter.
- **Worries about:** an AI insight that's confidently wrong in front of a customer; governance so slow that sellers adopt unapproved tools anyway.
- **Authority:** business acceptance for sales processes.
- **Competing interest:** sales targets reward speed, and a seller-facing tool that is "mostly right" may look good enough to SAL when it isn't to SEC or DG.

#### MKT · Marketing Leadership representative
- **Background:** runs campaign operations, marketing automation and the customer data used for segmentation and personalization.
- **Responsible for:** marketing automation, campaign and engagement improvements, customer data use, personalization, analytics, and marketing-related AI risks.
- **Pushes for:** faster campaign cycles and better use of the customer data the company already holds.
- **Worries about:** consent and brand damage: a generated message that's off-brand, wrong or sent to someone who opted out.
- **Authority:** business acceptance for marketing processes; brand sign-off.
- **Competing interest:** the more customer data AI can use, the better the campaigns, which pulls directly against DG's minimization duties.

#### FIN · Finance and Commercial representative
- **Background:** has seen software budgets grow with every "efficiency" program and knows how few delivered the savings in their business cases.
- **Responsible for:** feasibility and total cost of ownership, covering licensing, infrastructure, inference, integration, maintenance and training, plus expected return, cost reduction opportunities and challenging unrealistic projections.
- **Pushes for:** a before-and-after comparison everyone trusts, and a stop rule when the numbers don't come.
- **Worries about:** "hours saved" claimed as cash; usage-based AI costs that grow faster than value; contracts that make exit expensive.
- **Authority:** approves spend beyond a stage's cost ceiling; signs off business cases.
- **Competing interest:** FIN is measured on cost this year, which can undervalue quality and risk reduction that pay back later.

#### SEC · Cybersecurity and Risk representative
- **Background:** runs application security and operational risk; has handled incidents caused by over-permissioned service accounts.
- **Responsible for:** application security, data privacy risk, access control and identity, AI-generated vulnerabilities, prompt injection, data leakage, insecure tool use, supply-chain risk, security governance.
- **Pushes for:** least privilege for every AI component, especially agents that can act.
- **Worries about:** an AI component holding more permission than the person using it; untested model and package supply chains; logs that hold sensitive data.
- **Authority:** classifies security risk; can place a risk hold (§4.4).
- **Competing interest:** SEC is blamed for incidents, not for delays, so SEC may lean toward refusing. The board asked SEC to state the control that would make a "no" into a "yes".

#### DG · Data Governance and Compliance representative
- **Background:** owns data policy, data quality and the regulatory register; has answered regulators' questions about automated decisions before.
- **Responsible for:** data availability, quality, ownership and lineage; sensitive information; access and retention policy; regulatory and contractual duties; data governance for AI systems.
- **Pushes for:** knowing which data each AI component uses, why, and for how long.
- **Worries about:** source code, tickets and logs sent to external models with personal data in them; automated decisions about people without a way to contest them.
- **Authority:** approves data use; can place a risk hold (§4.4).
- **Competing interest:** like SEC, DG bears the cost of a breach and not of a delay.

#### OPS · Application Operations and Support representative
- **Background:** runs production support for dozens of applications, many with runbooks that are years out of date.
- **Responsible for:** production support, reducing tickets, incident diagnosis and resolution, monitoring and observability, reliability and continuity, and AI's impact on maintenance.
- **Pushes for:** AI that shortens incidents, and a way to switch any AI feature off without taking the application down.
- **Worries about:** being handed AI components nobody else understands at 2 AM; automated remediation that makes an incident worse.
- **Authority:** accepts (or refuses) operational ownership at production readiness.
- **Competing interest:** OPS budgets are cut when tickets fall, so OPS may undercount AI's benefit. Declared.

#### BPO · Business Process Owner / Product Management representative
- **Background:** owns the end-to-end workflow an application serves, such as order-to-cash or claims, and the backlog of changes to it.
- **Responsible for:** understanding current workflows, finding real bottlenecks, checking that AI improves the process rather than decorating it, setting business acceptance criteria.
- **Pushes for:** solving the process problem, with AI only where it is the best tool.
- **Worries about:** technology-first proposals; changes that move work to another team rather than removing it.
- **Authority:** business acceptance for the affected process; owns the use case.
- **Competing interest:** product owners are rewarded for shipping features, which can bias BPO toward visible AI features over unglamorous fixes.

#### PPL · People and Change Lead *(added in Sitting 2)*
- **Background:** HR business partner and change lead for technology programs.
- **Responsible for:** workforce impact, role changes, training and upskilling, consultation duties with staff and their representatives where those exist, adoption and change management.
- **Pushes for:** honest communication about what changes for people, and training before tools.
- **Worries about:** a standard that measures hours saved without saying what happens to the people whose hours they were; unofficial AI use spreading because the official route is slow.
- **Authority:** approves the change and training plan for any use case that changes roles.
- **Competing interest:** PPL may slow adoption to protect morale. Declared.

#### AUD · Internal Audit *(observer, added in Sitting 2)*
- **Background:** internal audit, independent of the program.
- **Responsible for:** checking that the board follows its own charter and that its evidence would satisfy an auditor.
- **Holds no vote**, so that audit stays independent of the decisions it may later examine.

### 2.3 Why two members were added

In Sitting 2, PPL was added after FIN and OPS both pointed out that every productivity claim in the board's discussion ends in a question about people: is the freed capacity redeployed, reduced or left idle? No member owned that question. AUD was added as an observer at CH's proposal, after FIN asked who would check that a "governed" process actually ran as written. A vote on AUD was considered and declined: an auditor who votes for a decision can't independently audit it.

## 3. Charter

The charter below was adopted in this sitting. The labels **[Mandatory]**, **[Recommended]**, **[Optional]** and **[Conditional]** are used throughout LIFT.

### 3.1 Purpose
The board owns the LIFT standard and its use. It decides whether, where and how AI is introduced into the organization's existing applications and their lifecycle, on the basis of measured evidence, at an acceptable cost and risk.

### 3.2 Scope of authority
- **In scope:** AI use in the lifecycle of existing applications: assessment, design, build, test, release, operation, support, modernization and retirement. This covers AI used *by engineers* (assistants, generated code, tests, documentation), AI built *into applications* (features, agents, decision support) and AI used *to run them* (operations, support).
- **Out of scope:** the organization's general AI policy (the board applies it and may propose changes to it); procurement law and employment law decisions (the board takes advice and records it); research that never touches a production system or production data.
- **Limits:** the board can't approve anything that breaks law, regulation or contract, or overrule the organization's risk appetite. It escalates those questions to the executive sponsor.

### 3.3 Responsibilities
1. Maintain and version the LIFT standard. **[Mandatory]**
2. Hold the register of AI use cases and their stage, risk class and owner. **[Mandatory]**
3. Run the stage gates in the LIFT lifecycle that need board approval (stages 4, 7, 8 and 11, and any High or Critical use case at every gate). **[Mandatory]**
4. Delegate Low-risk approvals to a named approver under a standing approval (§3.7). **[Recommended]**
5. Publish a short decision log after every meeting. **[Mandatory]**
6. Review benefits against baselines and stop use cases that don't deliver. **[Mandatory]**

### 3.4 Decision rights
| Decision | Who decides |
|---|---|
| Changes to the LIFT standard | Board vote, two-thirds of voting members present |
| A use case's risk class | SEC and DG jointly propose; board confirms for High and Critical |
| Stage-gate approval, Low risk | Named approver under the standing approval |
| Stage-gate approval, Medium risk | Board vote, simple majority of quorum |
| Stage-gate approval, High risk | Board vote, two-thirds of quorum, no open risk hold |
| Stage-gate approval, Critical risk | Board vote, two-thirds of quorum, no open risk hold, then executive sponsor sign-off |
| Spend beyond a stage's cost ceiling | FIN, then the board if FIN declines |
| Operational ownership at production readiness | OPS for the receiving team (can't be outvoted) |
| Business acceptance | BPO for the process (can't be outvoted) |
| Suspending an AI feature in an emergency | Any of SEC, OPS or the application owner, at once; the board reviews within 5 working days |

Two acceptances can't be outvoted: OPS can't be made to run what it hasn't accepted, and BPO can't be made to accept a process change it hasn't accepted. Either can be escalated to the executive sponsor.

### 3.5 Voting
- One vote per voting member. CH votes and casts the deciding vote on a tie.
- Conditional members (SF, SAL, MKT) vote only on items within their condition (§4.3).
- A member may vote **Approve**, **Approve with conditions**, **Defer pending evidence** or **Reject**. Each vote other than Approve must state its reason in one or two sentences.
- "Approve with conditions" counts toward approval only if the conditions are written into the decision.
- "Defer pending evidence" counts as not yet approving. If deferrals plus rejections block a majority, the item returns with the evidence named in the deferrals.

### 3.6 Conflict resolution
1. **State the disagreement precisely**: what each side believes and what evidence would change their mind.
2. **Get the evidence**, by a time-boxed spike, a measurement or a pilot, with an owner and a date.
3. **Vote** under §3.5.
4. **Escalate** to the executive sponsor only when the disagreement is about risk appetite, budget or law, not about facts.

Members declare competing interests (§2.2) at the start of any item they touch. The minutes record that they did.

### 3.7 Meeting structure
- **Monthly standing meeting:** register review, gate decisions, benefit reviews, standard changes.
- **Gate reviews:** scheduled as needed for High and Critical items.
- **Standing approval:** the board may let a named approver pass Low-risk gates between meetings, inside written limits (risk class, data class, cost ceiling). Every standing approval expires after 6 months unless renewed. **[Recommended]**
- **Emergency session:** any two voting members can call one within 2 working days.

### 3.8 Accountability
- The board as a whole is accountable for the standard. Named owners are accountable for each use case: the business owner (BPO's delegate) and the application owner.
- Every decision names the owner of each condition and its due date.
- The board reports twice a year to the executive sponsor: use cases by stage and risk, measured benefits against baselines, incidents, stopped use cases, and open dissent.

### 3.9 Documentation
Every decision record holds:
- an ID and date;
- the quorum check (who was present, and which mandatory roles were missing);
- the item and its risk class;
- each member's position and reason;
- the result;
- the conditions with their owners and dates;
- the dissent;
- the next review date.

Records are kept for the life of the use case plus the organization's retention period. **[Mandatory]**

### 3.10 Review frequency
- The standard is reviewed quarterly in its first year, then every six months.
- Any voting member can trigger an earlier review. So can AUD, or a Critical incident involving AI.
- Each review produces a version note (see the versioning rules in the Continuous Improvement section of the standard).

## 4. Quorum

The board rejected a head-count quorum. A meeting with eight members present but no security representative can't responsibly classify risk, however many people are in the room.

### 4.1 The rule
A meeting is quorate for a decision only when **all** of these hold:
1. **At least eight voting members** are present (in person or remote, with the vote recorded).
2. **Every mandatory role** for that decision is present: CH, BPO, QA, SEC, DG, FIN and OPS, plus the **owner of the legacy platform** the decision touches (who joins for that item as a voting member).
3. **Every directly affected business function** is represented (§4.3).

Delegates count only if named in advance in the decision log, with the same authority as the member.

### 4.2 The legacy platform owner
The owner of the application under decision isn't a standing board member, since there are too many applications for that. They join as a voting member for the items about their system. Without them the board can't decide anything that changes that system.

### 4.3 Conditional members
| Member | Mandatory when |
|---|---|
| **SF** | The application runs on Salesforce, or depends on it materially (it reads or writes Salesforce data in the workflow, or Salesforce is a system of record for the process) |
| **SAL** | A sales process, sales data or seller-facing tool is affected |
| **MKT** | A marketing process, customer communication, consent or campaign data is affected |
| **PPL** | The use case changes anyone's role, workload or performance measures |

### 4.4 Risk holds
SEC and DG may each place a **risk hold** on an item. A hold:
- stops the item at its current stage;
- must name the specific risk and the control or evidence that would lift it;
- is reviewed at the next meeting, and is escalated to the executive sponsor if it's still open after 30 days.

A hold can't be outvoted, but it can't be indefinite or unexplained either.

### 4.5 When a mandatory role is missing
The meeting may still discuss anything, but it can't decide the items in the right-hand column:

| Missing | The board can't |
|---|---|
| CH (and no named deputy) | Hold a valid meeting |
| BPO for the process | Accept a process change or approve a use case for that process |
| QA | Pass any stage gate |
| SEC | Classify risk above Low; approve anything touching identity, secrets, external models or tool execution |
| DG | Approve any use of personal, confidential or regulated data; approve retention rules |
| FIN | Approve spend, a business case, or a benefit claim |
| OPS | Pass production readiness (stage 8) or deployment (stage 9) |
| The legacy platform owner | Approve any change to that platform |
| SF (when required) | Approve anything that changes the Salesforce org or its data flows |
| SAL or MKT (when required) | Accept changes to their processes |
| PPL (when required) | Approve a use case that changes roles or performance measures |

The minutes list the decisions that couldn't be made and why. **[Mandatory]**

## 5. What this sitting decided
1. The charter above was adopted unanimously, with the changes from Sitting 2 (PPL, AUD) folded in.
2. Quorum is role-based, not numeric alone (§4).
3. Risk holds exist, but expire into escalation (§4.4).
4. Standing approvals for Low risk are recommended, not mandatory, so small organizations can start with the board deciding everything.

**Recorded dissent:** SAL argued that two-thirds for High-risk items is "a recipe for never." The board kept it, noting that two-thirds of a quorum isn't two-thirds of the board. SAL's view is kept for the first review of the standard.
