---
title: "Sitting 13: the red team"
part: L
order: 13
summary: "Before approving anything, the board attacked its own draft: ten members and outside advisors each took an area, fourteen hard questions were answered, the items parked earlier were settled, and fourteen changes were made to the standard. Each change is logged with its reason."
---

# Sitting 13: the red team

> **About this record.** The LIFT board is a *simulated* panel of constructed professional roles. This record is a structured argument, not the minutes of a real meeting.

**Quorum check.** 17 voting members present. The external AI red team, the independent evaluator and legal counsel took part as advisors, as did SRE, TEST, FinOps, INT, SFTA and the Legacy Platform Specialist. AUD observed and kept the change log.

## 1. How the review was run

**CH** set one rule: *nobody challenges their own work*. Each area went to people who hadn't drafted it.

| Area | Challenged by | Drafted mainly by |
|---|---|---|
| Business assumptions | SAL, MKT | CH, BPO |
| Architecture | DEV, SF, INT | EA, AIA |
| Security | External AI red team, with OPS | SEC, APPSEC |
| Quality | Independent evaluator, TEST | QA |
| Cost estimates | FinOps, CTO | FIN |
| Operational complexity | SRE, DEV | OPS, PLAT |
| Scalability | PLAT, SRE | EA |
| Adoption feasibility | PPL, BPO | CH, QA |
| Engineering requirements | Legacy Platform Specialist, TEST | DEV, AIA |
| Governance overhead | AUD (no vote), CTO | CH, DG |

Each challenger brought a finding, how serious it is, and a proposed change. The board accepted, changed or rejected each one, and **AUD logged the outcome**.

## 2. The fourteen questions

### Q1 · Is this too complicated for small projects?
- **BPO:** "A 300-person company with two AI use cases can't seat a 17-member board. If LIFT only fits large enterprises, small ones will skip it."
- **Finding:** serious. The Lite path helps per use case, but the *governance* itself doesn't scale down.
- **Change RT1, accepted 17–0:** a **LIFT Starter** profile.
  - Organizations with no High or Critical use case may run a **review group of five roles**: BPO, AO, SEC, a combined DG and compliance role, and FIN.
  - It takes the board's decisions for Low and Medium.
  - Every mandatory control, floor and gate still applies; only *who sits* changes.
  - The first High-risk use case triggers the full board for that case.

### Q2 · Will it create unnecessary bureaucracy?
- **SAL:** "Lite still means waiting for someone."
- **AUD:** "Sixteen templates and six gates will be filled in for the sake of it unless something proves they're read."
- **Change RT2, accepted 16–1 (QA against, wanting the audit sample larger):**
  - Lite-path decisions get a **service target** set by each organization, reported to the board every quarter. If it's missed, the case moves to the next standing approver automatically, never to "wait".
  - **QA audits a random sample** of Lite-path cases each quarter. QA sizes the sample, records how, and reports what it found. This settles QA's deferral from Sitting 6.
- Decision K4 (a template that never changes a decision is reviewed for removal) already answers AUD, and AUD will report on it.

### Q3 · Is it financially practical?
- **FinOps:** the standard's own overhead (board time, evaluation, platform) isn't in any business case.
- **Change RT3, accepted 17–0:** the cost of running LIFT itself is a **shared cost** allocated across use cases by the I2 key, and reported to the sponsor twice a year. If governance cost is out of proportion to measured benefit, that's a finding for the annual review. This also answers FIN's earlier deferral on the gateway cost (D2): it's a running cost in formula 1.

### Q4 · Does it need capabilities most organizations don't have?
- **PPL and PLAT:** evaluation design, adversarial testing and a control plane are rare skills.
- **Change RT4, accepted 17–0:** the standard now states, for each capability, a **minimum way to meet it**:
  - evaluation can start as a labeled spreadsheet and a script in the existing CI;
  - adversarial testing can use published community test sets before a red team is hired;
  - the control plane can be built from an existing API gateway, identity service and logging (see RT6).

  The independent red team stays mandatory only for Critical.

### Q5 · Can it work with different AI providers?
- **SF:** platform-native AI and multi-provider gateways shouldn't be forced into one shape.
- **Finding:** no change needed. Decision D2 already allows an equivalent abstraction, including a platform's own trust layer where it meets the control plane's functions. Evaluation suites are provider-neutral (Sitting 2, Q9).
- **SF's note, recorded:** vendor trust features differ by feature. In Salesforce's own architecture guidance, the Trust Layer's data masking isn't applied to agents. Each platform feature is checked against the functions, not assumed.

### Q6 · What happens when a model becomes unavailable?
- **SRE:** "The off switch covers *we* turning it off. What about the provider turning it off: an outage, a deprecation, an account suspension?"
- **Change RT5, accepted 17–0:**
  - For Medium and above, the design states what happens when the model is unavailable. The default is to **fail to *degrade* or *off*, never to fail open**.
  - Where a fallback model is used, it's evaluated on the same held-out set before it's allowed to serve.
  - A **model-unavailability drill** is added to G5 for Medium and above.
  - **Deprecation notices** from providers are tracked as model changes with a planned date.

### Q7 · Can it work with applications that have no documentation?
- **Legacy Platform Specialist:** "Template 1 assumes someone can answer the questions. On half of the systems I've worked on, nobody can."
- **Change RT6, accepted 17–0:** a **knowledge recovery** step inside stage 1 for undocumented applications.
  - AI may explain the code at A0. A knowledge holder, or failing that two engineers independently, confirm a sample.
  - Characterization tests come before any change.
  - If **no knowledge holder exists**, the likelihood in the risk assessment is raised one step for any use case that changes the application.

### Q8 · How does it handle incorrect AI-generated code?
- **TEST:** mostly covered by F1–F3 (same review, no AI merges, tests count only with evidence).
- **Finding:** one gap. Nothing checks whether AI-assisted code *in aggregate* fails more often, which was open question U3.
- **Change RT7, accepted 16–1 (DEV approve with conditions: the measure is reported by team, never by person):** the change fail rate and escaped defects of changes with the disclosure flag are compared each quarter with those without. If flagged changes do worse, review sampling increases for that team.

### Q9 · What happens when AI introduces a production defect?
- **OPS:** the normal incident process applies, plus Template 15 for AI components.
- **Finding:** no new rule. The board made one clarification: a defect in an AI-assisted change is handled like any other defect. The disclosure flag is used only for the RT7 measure, never in the incident review's findings about people (F2 condition).

### Q10 · Can an organization adopt this without replacing its tools?
- **CTO:** "If people read 'control plane' as 'buy a product', LIFT becomes a sales pitch."
- **Change RT8, accepted 17–0:** the standard now speaks of **functions, not products**, throughout. A table maps each function to what organizations usually already have:
  - identity → the existing identity provider;
  - policy → API gateway rules;
  - audit events → existing log pipeline;
  - evaluation → CI jobs;
  - register → an existing CMDB or a spreadsheet at Level 1.

  New tools are needed only when a function can't be met.

### Q11 · What happens when AI usage increases costs?
- **FinOps:** monitoring sees it after the fact.
- **Change RT9, accepted 17–0:** each use case has a **hard budget ceiling** at the control plane, set by FIN at G4. At the ceiling, the use case **degrades automatically** to A1 suggestions or off, as its design states, and pages the owner. FIN can raise the ceiling, and the change is logged. This also covers runaway agent loops (Sitting 10, §6).

### Q12 · Will it still be useful when AI technology changes?
- **AIA:** model names, OWASP numbering and laws will change within a year.
- **Change RT10, accepted 17–0:**
  - the standard is **versioned**: major for changed mandatory rules, minor for clarifications;
  - each version lists what changed;
  - besides the annual review, an **event-triggered review** is required within a set period when any of these happens:
    - a source the standard cites is revised (NIST's draft successor to the AI RMF is already out for comment);
    - a law that applies changes;
    - the board sees a new class of incident.
  - Rules name functions and risks, never products.

### Q13 · Which recommendations are too ambitious?
The board went through its own list and agreed on three *(RT11, 15–2; CH and QA against the first point)*:
1. **Maturity Level 5** (self-correcting) is now **[Optional]**. Most organizations will never need it, and presenting it as the top of a ladder invites the race the board wanted to avoid. *(CH and QA wanted it kept as a goal. Their dissent is recorded.)*
2. **Quarterly board review of every High use case** doesn't scale. It's now done by a **standing sub-group** of three voting members, with SEC or DG always one of them, and ratified by the board.
3. **Twelve evaluation dimensions** are now explicitly scaled by class. A Low use case evaluates functional correctness, security basics and human acceptance only.

### Q14 · Which critical activities have been overlooked?
The challengers found five *(RT12, 17–0)*:
1. **Contracts and procurement.** The provider's terms on data use, training, retention, notice of model changes, data location and exit must be checked before G3. FIN and DG own a contract checklist, added to Template 6's consequences and Template 13's contingent costs.
2. **Unsanctioned AI use.** Teams already use AI tools without approval. LIFT adds an **amnesty route**: existing use is registered without penalty within a set window. After that, unregistered use is a finding.
3. **Telling people they're dealing with AI.** Where law or policy requires it, and as a default for customer-facing content, people are told when content was produced by AI. MKT and DG own it.
4. **Generated code and licensing.** Code suggestions that closely match public code are flagged by tools where available, and license scanning covers AI-assisted changes.
5. **Records and legal hold.** AI interaction logs kept by reference (D3) must still be retrievable for legal hold and investigations within their retention period.

Two further points were raised and **not** adopted:
- **Environmental reporting** of energy use was made **[Optional]**, where providers publish the data. **SEC** and **FIN** found no reliable way to require it.
- **Mandatory AI literacy training for all staff** was left to layer 3, because whether it's a legal duty depends on the jurisdiction. Where the EU AI Act's AI-literacy provision applies, layer 3 covers it.

## 3. Items parked earlier, settled here

| Item | From | Outcome |
|---|---|---|
| Is the Lite path really light? | SAL, Sitting 6 (P3) | RT2: service target, reported quarterly; SAL to judge after the first two quarters |
| Audit sample of Lite-path cases | QA, Sitting 6 (P5) | RT2: QA's random sample each quarter |
| Cost of the gateway | FIN, Sitting 5 (D2) | RT3: a running cost in formula 1 |
| Weight of Medium controls | SAL, Sitting 8 (R2) | **Partly accepted (RT13, 16–1, SEC against):** a one-page threat model is enough for Medium; the kill switch test stays mandatory |
| Cost of re-evaluation per change | FIN, Sitting 9 (H4) | RT3 and RT14 |
| Re-evaluation automated before Level 3 | CTO, Sitting 9 (H4) | **RT14, 17–0:** "Evaluation suites run automatically in the pipeline for every change kind" added to Level 3's entry criteria |
| Two-thirds majority for High | SAL, Sitting 2 (X5) | Kept; first-year review stands |
| Waivers on Critical | SEC, Sitting 12 (K2) | Kept; SEC's dissent stands |
| A Level 3 target date | CH, Sitting 4 | Not adopted; CH's dissent stands |
| TEST as a standing role | QA, Sitting 3 (E3) | Kept as a specialist; revisit at the first annual review |

All six open questions from Sitting 2 had been answered before this sitting:
- U1 in Sitting 4 (C2);
- U2 in Sittings 4 and 7;
- U3 by the disclosure flag and now RT7;
- U4 by the OWASP mapping in Sitting 8;
- U5 in Sitting 5 (D2);
- U6 in Sitting 5 (D3).

## 4. The change log

AUD's log. Every change below is in the compiled standard, at the section shown.

| ID | Change | Why | Vote | Standard section |
|---|---|---|---|---|
| RT1 | LIFT Starter: a five-role review group where nothing is High or Critical | Small organizations couldn't seat the board | 17–0 | §8, §10 |
| RT2 | Lite-path service target; QA's quarterly random audit | Waiting and rubber-stamping | 16–1 | §17 |
| RT3 | Cost of running LIFT allocated and reported | Governance cost was invisible | 17–0 | §24 |
| RT4 | A minimum way to meet each capability | Rare skills | 17–0 | §5, §19, §20 |
| RT5 | Fail to degrade or off on model unavailability; fallback evaluated; drill at G5; deprecations tracked | Provider outages and retirements | 17–0 | §20, §22 |
| RT6 | Knowledge recovery for undocumented applications; likelihood raised with no knowledge holder | Missing documentation | 17–0 | §12 |
| RT7 | Flagged vs unflagged changes compared quarterly, by team | Aggregate code quality unmeasured (U3) | 16–1 | §18 |
| RT8 | Functions, not products; a map to existing tools | Fear of forced purchases | 17–0 | §15 |
| RT9 | Hard budget ceiling with automatic degrade | Cost seen too late | 17–0 | §23, §24 |
| RT10 | Versioning and event-triggered review | Technology and law change | 17–0 | §29 |
| RT11 | Level 5 optional; High reviews by a sub-group; evaluation scaled by class | Too ambitious | 15–2 | §11, §19, §29 |
| RT12 | Contracts, amnesty for unsanctioned use, AI disclosure to people, code licensing, legal hold | Overlooked activities | 17–0 | §18, §20, §22, §24 |
| RT13 | One-page threat model for Medium | Medium controls too heavy | 16–1 | §20 |
| RT14 | Automated re-evaluation in Level 3's entry criteria | Prompt changes would queue | 17–0 | §11, §21 |
