---
title: "Sitting 2: the first deliberation"
part: A
order: 2
summary: "Twelve questions about whether an organization needs a common AI adoption standard at all, argued from eleven points of view. What the board agreed, what it didn't, and what it couldn't decide without engineers."
---

# Sitting 2: the first deliberation

> **About this record.** The LIFT board is a *simulated* panel of constructed professional roles. This record is a structured argument, not the minutes of a real meeting. It names no real person or organization as a participant, and no statistic below comes from the board. Where a number is needed, the record says what would have to be measured.

**Quorum check.** CH, CTO, QA, SF, SAL, MKT, FIN, SEC, DG, OPS and BPO were present: eleven voting members. No legacy platform owner attended, because no single application was under decision. The board therefore restricted itself to the standard as a whole and took **no decision about any specific system** (charter §4.5).

## 1. Opening positions

CH asked each member for an unprompted answer to one question before any discussion: *should this organization adopt a common AI adoption standard, and what is the one thing it must get right?*

- **CH:** Yes. Teams are already using AI, mostly without telling anyone. A standard is how we turn that into something we can measure, defend and repeat. It must get *speed* right: if the official route is slower than the unofficial one, people take the unofficial one.
- **CTO:** Yes, but a thin one. I've watched three enterprise "frameworks" become shelfware. It must get *reuse* right: one way to integrate, one way to observe, one way to switch things off, whatever the application.
- **QA:** Yes, and it's overdue. AI is already writing code that goes into our releases. It must get *verification* right: nothing is correct because a model produced it.
- **SF:** Yes, with care. Half our business logic lives in a platform with its own limits, deployment model and permission model. It must get the *boundary* right between rules that apply everywhere and rules that only make sense on a given platform.
- **SAL:** Yes, if it's quick. My sellers need better data and faster quotes this year. It must get *time to value* right.
- **MKT:** Yes. It must get *customer data* right: consent, brand and accuracy. A wrong email to a hundred thousand people is a bad day that nobody can undo.
- **FIN:** Not yet persuaded. I've seen no business case that separates cash from "hours saved." It must get *measurement* right, or I'll be asked to fund faith.
- **SEC:** Yes, because the alternative is worse. Unmanaged AI use already exists, and it's the riskiest kind. It must get *permissions* right: no AI component should hold more access than the person it's acting for.
- **DG:** Yes. It must get *data* right: what goes to which model, where it's stored, for how long, and who can see the answer.
- **OPS:** Yes, if it includes us from the start, not at go-live. It must get *reversibility* right: every AI feature needs an off switch that leaves the application running.
- **BPO:** Yes, but I'd rename the problem. We don't have an AI problem; we have process problems. It must get *problem-first* right: start from the bottleneck, not the model.

**What CH noted:** ten yeses with conditions and one "not yet." The conditions pull in different directions: speed (CH, SAL) against verification (QA, SEC, DG), and reuse (CTO) against platform reality (SF). The rest of the sitting worked through those tensions.

## 2. The twelve questions

### Q1. Why do organizations need a common AI adoption standard?

- **CTO:** Because without one, each team re-solves the same problems: how to connect a model to an old system, how to log what it did, how to roll it back. That's waste, and each answer is a slightly different risk.
- **SEC:** Because unofficial AI use is already happening, and a standard that is quicker to follow than to avoid is the only control that scales. Banning it hasn't worked anywhere I know of.
- **FIN:** Because benefits are claimed in incompatible ways. One team counts minutes saved per ticket, another counts tickets avoided. Without a common baseline method, a portfolio view is impossible.
- **BPO** challenged: a standard could also *become* the problem: if every change needs a board, the backlog grows. **CH** answered that this is a design constraint, not an argument against: the standard must scale its weight to the risk.
- **FIN** asked who would check that a "governed" process actually ran as written. **CH** proposed inviting Internal Audit as a non-voting observer; the board agreed (charter §2.3).
- **AUD (observer, joining here):** Because "we follow a process" has to be checkable. A common standard gives audit one thing to test, not forty.

**Recorded:** agreement that a common standard is needed *if* its weight scales with risk. This became a design rule (see §4, decision D3).

### Q2. What problems exist in traditional legacy development and maintenance?

The board built this list together. Members added items from their own experience; none is presented as measured.

1. **Lost knowledge.** Key systems are understood by few people, some near retirement, and documentation is out of date or missing. *(CTO, OPS)*
2. **Thin test coverage.** Regression testing is manual, slow and skipped under pressure. *(QA)*
3. **Fear of change.** Teams avoid touching fragile code, so workarounds pile up around it. *(CTO, BPO)*
4. **Slow incident diagnosis.** Logs are scattered, runbooks are stale, and the same incidents recur. *(OPS)*
5. **Bad data at the edges.** Duplicates, stale records and integrations that silently drop fields. *(SAL, MKT, DG)*
6. **Hidden cost.** Maintenance spend is spread across teams, contracts and overtime, and nobody holds the total per application. *(FIN)*
7. **Platform limits.** Some platforms constrain what can be changed and how fast: governor limits, release windows, vendor upgrade cycles. *(SF)*
8. **Security debt.** Old dependencies, shared accounts and secrets in configuration files. *(SEC)*

### Q3. What are the limits of current practices?

- **QA:** Our quality gates check what we thought to test. They can't see risks nobody wrote down, and they assume a human wrote the change and understood it.
- **OPS:** Monitoring tells us *that* something broke, rarely *why*. Diagnosis depends on whoever is on call knowing the system.
- **CTO:** Modernization is all-or-nothing in most of our plans: rewrite or leave alone. We lack a middle path.
- **FIN:** Our cost tracking is per project, not per application, so we can't see what an application costs to keep alive.
- **DG:** Our data policies were written for databases and reports, not for systems that send excerpts of data to a model and get text back.

**Recorded:** current practices assume human authorship, human diagnosis and project-based costing. AI breaks the first, can help the second, and makes the third more urgent.

### Q4. Where can AI genuinely improve the lifecycle?

Members proposed areas; the board then asked of each one "what's the evidence it helps, and how would we measure it here?"

| Area | Proposed by | Board's view |
|---|---|---|
| Explaining and documenting legacy code | CTO, OPS | Strong candidate: low risk if the output is reviewed, and it attacks lost knowledge directly. Measure: onboarding time, documentation coverage, reviewer correction rate. |
| Drafting tests for untested code | QA | Strong candidate, with a caveat (Q6): tests must be checked against requirements, not just the code. Measure: coverage of agreed requirements, mutation score where feasible, defects escaping. |
| Incident triage and log summarization | OPS | Strong candidate as *read-only* assistance. Measure: time to diagnose, accuracy of suggested cause against the confirmed cause. |
| Code review assistance | QA, SEC | Useful as a second reviewer, never the only one. Measure: issues found per review, false-positive rate. |
| CRM data clean-up and suggestions | SAL, SF | Promising, but touches customer data. Measure: duplicate rate, data completeness, seller time on admin. |
| Campaign content drafting | MKT | Possible, with brand and consent checks before anything is sent. Measure: cycle time, approval rework, complaint and unsubscribe rates. |
| Requirements clarification | BPO | Plausible. Measure: rework caused by unclear requirements. |
| Modernization (code translation, refactoring) | CTO | Contested; see Q5 and Q7. |

**FIN** asked that every row carry its cost, not only its benefit. Agreed; that requirement is in the opportunity register.

### Q5. Where should AI *not* be introduced?

This produced the sharpest exchange of the sitting.

- **SEC** proposed a list of no-go areas: autonomous changes to production, anything holding payment or identity credentials, and anything making final decisions about people.
- **SAL** objected that "final decisions about people" would ban lead scoring.
- **DG** distinguished *prioritizing work for a person to act on* (lead scoring, ticket routing) from *deciding an outcome that affects a person* (denying a refund, blocking an account, rejecting an applicant). The first is in scope with controls; the second needs a named human decision-maker and a way for the affected person to contest it.
- **QA** added: anywhere a deterministic rule already works and is tested. Replacing a correct rule with a probabilistic model adds risk and cost and gains nothing.
- **CTO** added: anywhere the organization can't explain the decision to a regulator, auditor or customer afterward.
- **FIN** added: anywhere the cost per transaction exceeds the value per transaction at expected volume.

**Recorded as a working rule:** AI isn't introduced where:
- a tested deterministic method already meets the need;
- an outcome about a person would be decided without a named human decision-maker and a route to contest it;
- it would hold standing credentials for payments, identity or production change;
- its decisions can't be reconstructed afterward;
- its expected cost exceeds its expected value.

**SAL dissented** on the scope of the second item until "outcome" was defined. The definition goes to the engineering board and DG (open question U1).

### Q6. What risks arise when AI is embedded in existing systems?

Each member named the risk they'd lose sleep over:

- **QA:** *Plausible wrongness.* Generated code that compiles, passes generated tests and is still wrong, because the same misunderstanding shaped both.
- **SEC:** *Excessive agency.* An AI component that can call tools with broad permissions, steered by text it read in a ticket, an email or a web page (prompt injection).
- **DG:** *Leakage.* Sensitive data copied into prompts, logs, vector stores and vendor systems, outside the controls on the original database.
- **OPS:** *Opaque failure.* An AI feature misbehaving in ways monitoring doesn't see: a slow drift in quality rather than an error.
- **FIN:** *Runaway cost.* Usage-based pricing that grows with adoption, retries and longer prompts, without a ceiling.
- **CTO:** *Lock-in.* Prompts, tools and evaluations written for one provider, which make switching expensive.
- **SF:** *Platform mismatch.* AI-generated changes that ignore platform limits, deployment rules or the permission model, and fail only at scale.
- **MKT:** *Brand and consent.* Content that's off-brand, inaccurate or sent to people who didn't agree to it.
- **BPO:** *Process drift.* People trusting the AI's output and quietly stopping the checks they used to do.
- **SAL:** *Silent abandonment.* Users ignoring a tool that doesn't help, while the license keeps running.

**Recorded:** the board kept all ten as categories for the risk assessment template, to be merged with recognized external risk lists (open question U4).

### Q7. How can organizations preserve their existing investments?

- **CTO:** By treating the legacy system as the system of record and adding AI *around* it first: reading through existing interfaces, writing back through existing validated paths. Deep change comes later, if evidence supports it.
- **OPS:** By keeping the legacy path working when the AI is off. If disabling the AI breaks the application, we haven't preserved anything.
- **QA:** By building the missing regression tests before changing anything, even with AI help, so that the investment is protected by evidence rather than by fear.
- **FIN:** By comparing every modernization proposal with "keep and maintain" at the same level of detail. Replacement is often presented with optimistic costs against a pessimistic status quo.
- **SF:** Platform investments include configuration, data and trained users, not only code. Those are preserved by using the platform's own extension points.

**Recorded:** a design principle that LIFT prefers *incremental, reversible, around-the-edges* integration, and treats replacement as an option requiring a like-for-like comparison. **Agreed unanimously.**

### Q8. How can AI adoption remain technology-independent?

- **CTO:** Standardize the *interfaces and evidence*, not the products: what a model gateway must do, what must be logged, how evaluation runs. Let teams pick products that meet those.
- **SEC:** But some independence costs security. Every extra provider is another contract, another data flow, another set of keys. Independence isn't free.
- **SF:** Platform-native AI features can be the safest option inside that platform, because they inherit its permission model. Independence shouldn't mean refusing them; it should mean being able to leave.
- **FIN:** Then measure independence as an *exit cost*, estimated before adoption and revisited every year.

**Recorded:** LIFT will define capabilities and evidence, not products. Platform-native AI is allowed when it meets the same evidence requirements and has a documented exit path. **SEC's reservation** about the cost of multiple providers was noted for the engineering board.

### Q9. How can organizations avoid vendor lock-in?

Members agreed on five practical defenses; the board marked them as candidate requirements, to be tested by the engineering board:
1. Keep prompts, tool definitions, evaluation sets and test data in the organization's own source control, in plain formats.
2. Route model calls through an internal gateway or abstraction where volume justifies it, so providers can be switched behind it.
3. Keep evaluation suites provider-neutral, so a replacement model can be tested against the same bar.
4. Prefer open, documented integration protocols over proprietary connectors where both exist.
5. Write exit terms into contracts: data return, deletion and notice periods.

**CTO cautioned** that a gateway for a single low-volume use case is over-engineering. The rule must be conditional on scale (open question U5).

### Q10. How can the framework adapt to different projects?

- **BPO** and **SAL** pushed for a *Lite path*: a small, low-risk use case (for example, code explanation for a team, using approved tools, with no production data) shouldn't go through ten documented stages.
- **QA** agreed on fewer documents but not on fewer checks: the Lite path still needs a baseline and a measurement.
- **SEC** and **DG** agreed, provided the Lite path is defined by risk class and data class, not by the project's size or its sponsor's seniority.
- **CTO:** separate universal rules from technology-specific and industry-specific ones, so a mainframe team and a Salesforce team share the core and differ only where they must.

**Recorded:** LIFT will have three layers of rules: universal, technology-specific and industry-specific. Project adaptation is recorded rather than improvised, and weight scales with risk. The Lite path is to be designed and then tested by the red team.

### Q11. How can financial benefits be demonstrated?

**FIN** set out the conditions, and the board debated each:
1. **A baseline before any change**, measured the same way as the "after." *Agreed.*
2. **Total cost, not license cost:** integration, review time, evaluation, monitoring, training and exit. *Agreed.*
3. **Capacity isn't cash.** Hours saved count as financial benefit only when the organization shows what it did with them: avoided hiring, reduced contractor spend, more delivered work of known value. *Debated.*
   - **SAL** argued that more selling time *is* value.
   - **FIN** replied: only if it produces more sales, and that can be measured.
   - **PPL**, invited in at this point, said the board must also say what happens to the people whose hours are saved, or the measurement will be resisted.
   - The board added PPL as a voting member here (charter §2.3).
4. **A stop rule.** If the measured benefit doesn't appear by an agreed checkpoint, the use case is stopped or redesigned. *Agreed.* **SAL** asked that the checkpoint be long enough to get past the learning curve. *Agreed in principle; duration to be set per use case.*

### Q12. How should the framework evolve as AI changes?

- **CTO:** Version the standard, and keep technology-specific guidance out of the core, so a new model generation changes an appendix rather than the standard.
- **QA:** Re-evaluate production use cases when the underlying model changes, even if "nothing changed" in our code.
- **SEC:** Track external risk lists and regulation, and review the controls when they change.
- **AUD** (observer): each version must say what changed and why, so audit can compare practice against the version in force at the time.

**Recorded:** a quarterly review in year one, a version note for every change, and a mandatory re-evaluation trigger on model, prompt or permission changes (to be specified in CI/CD).

## 3. The record

### 3.1 Areas of agreement
1. A common standard is needed, and its weight must scale with risk.
2. The standard is problem-first: every use case starts from a measured business or engineering problem.
3. AI output is never presumed correct. Verification is part of every use case.
4. Incremental, reversible integration around existing systems is the default; replacement needs a like-for-like comparison.
5. Every AI feature has an off switch that leaves the underlying application working.
6. The standard defines capabilities and evidence, not products.
7. Benefits need a baseline, total cost and a stop rule. Capacity freed isn't cash until shown to be.

### 3.2 Areas of disagreement
| # | Disagreement | Positions | Status |
|---|---|---|---|
| X1 | Speed versus verification for low-risk tools | CH, SAL: approve approved tools for teams quickly. QA, SEC: even Low risk needs a baseline and review rules. | Narrowed: Lite path with fewer documents, same checks. To red team. |
| X2 | Scope of "decisions about people" | SAL: too broad, would catch lead scoring. DG: prioritizing work differs from deciding outcomes. | Open: definition needed (U1). |
| X3 | How far to go for vendor independence | CTO, FIN: measure exit cost; gateway at scale. SEC: each provider adds risk. SF: platform-native AI can be safest. | Open, to the engineering board (U5). |
| X4 | Whether saved selling time counts as benefit | SAL: yes. FIN: only when converted into measurable revenue or cost. | FIN's rule adopted; SAL's dissent recorded. |
| X5 | Two-thirds majority for High-risk items | SAL: too slow. Others: proportionate. | Kept; review after the first year. |

### 3.3 Unresolved questions
- **U1:** a working definition of an "outcome affecting a person", and of the human role it needs.
- **U2:** what counts as an *approved tool* for engineers, and who maintains that list.
- **U3:** how to measure AI-generated code quality separately from human-written code, and whether to try.
- **U4:** which external risk lists and standards to align with, and how (sources must be verified, not assumed).
- **U5:** when a model gateway or abstraction layer is required.
- **U6:** where logs of prompts and outputs may be stored, for how long, and whether they may contain personal data.

### 3.4 Assumptions to validate
- **A1:** that AI-drafted documentation of legacy code is accurate enough to save reviewer time. *Validate by comparing reviewed drafts with expert-written documents on a sample.*
- **A2:** that AI-drafted tests find defects that existing tests miss. *Validate with mutation testing or seeded defects.*
- **A3:** that engineers will review AI output carefully under deadline pressure. *Validate by sampling reviews and measuring defects that escape.*
- **A4:** that usage costs stay predictable as adoption grows. *Validate with cost per successful task tracked from the pilot onward.*
- **A5:** that users will adopt the tools at all. *Validate with usage and retention, not licenses issued.*

### 3.5 Risks needing investigation
Prompt injection through tickets, emails and documents read by AI; sensitive data in prompts and logs; generated code with known-vulnerable patterns or dependencies; cost growth; vendor discontinuation of a model in use; erosion of human review over time; platform-specific failures at scale.

### 3.6 Decisions made in this sitting
| ID | Decision | Vote |
|---|---|---|
| D1 | Adopt the charter, amended to add PPL (voting) and AUD (observer) | Unanimous |
| D2 | Adopt the seven agreements in §3.1 as LIFT's draft guiding principles | Unanimous; FIN "approve with conditions": principle 7 must carry formulas (Part I) |
| D3 | Weight scales with risk: a Lite path will be designed for Low-risk use cases | 10 approve, QA and SEC approve with conditions (same checks, fewer documents) |
| D4 | The working "no-go" rule from Q5 stands until U1 is resolved | 11 approve, SAL defers pending U1 |
| D5 | Requirements are labeled Mandatory, Recommended, Optional or Conditional | Unanimous |
| D6 | Convene a third sitting to decide which engineering specialists join | Unanimous |

### 3.7 Decisions that need technical specialists
- The reference architecture and its integration patterns.
- Gateway and abstraction rules (U5) and the logging design (U6).
- The method for evaluating AI output (U3, A1, A2).
- CI/CD controls for prompts, models, tools and permissions.
- Security controls for tool execution and prompt injection.
- Platform-specific rules: Salesforce, mainframe, ERP.

These went to [Sitting 3](03-engineering-board.md).
