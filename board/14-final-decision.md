---
title: "Sitting 14: the final decision"
part: L
order: 14
summary: "Each of the seventeen voting members states a final position, with reasons, conditions, outstanding risks and required improvements. Sixteen approve, eleven of them with conditions; Sales defers pending evidence. The standard is adopted as version 1.0, with its disagreements kept in the record."
---

# Sitting 14: the final decision

> **About this record.** The LIFT board is a *simulated* panel of constructed professional roles. This record is a structured argument, not the minutes of a real meeting. No real person or organization approved LIFT.

**Quorum check.** 17 voting members present, all mandatory roles included. AUD observed.

**The rule CH read out first:** "Nobody changes their position to make the tally look better. If you have a condition, state it. If you're not convinced, say so."

## 1. The tally

| Position | Members | Count |
|---|---|---|
| **Approve** | CH, OPS, EA, AIA, APPSEC | 5 |
| **Approve with conditions** | CTO, QA, SF, MKT, FIN, SEC, DG, BPO, PPL, DEV, PLAT | 11 |
| **Defer pending evidence** | SAL | 1 |
| **Reject** | none | 0 |

Sixteen of seventeen approve in some form, above the two-thirds the charter requires. **LIFT is adopted as version 1.0.** The conditions below are part of the decision: each has an owner and is checked at the first annual review.

<!--fig:board-->
```mermaid
flowchart TB
  S[Executive sponsor] --> B[AI Transformation Board]
  B --- V[Business and governance]
  B --- E[Engineering core]
  B -.- A[Internal Audit, observer]
  B --- SP[Specialists by trigger]
```

## 2. Each member's final position

### CH · Board Chair — **Approve**
- **Reasons:** the standard scales its weight to risk, measures before it claims, and keeps its disagreements visible.
- **Outstanding risk:** the board becomes a bottleneck despite the sub-group and the Starter profile.
- **Required improvement:** a first-year report on time spent at each gate.
- **Dissent kept:** wanted Level 5 kept as a goal and a stated Level 3 ambition; outvoted on both.

### CTO · Technology — **Approve with conditions**
- **Conditions:** the functions-not-products table (RT8) stays in every version, and the evaluation automation in Level 3's entry criteria (RT14) is funded before anyone claims Level 3.
- **Outstanding risk:** the platform team can't keep up with demand.
- **Mandatory controls insisted on:** pinned model versions; provider updates treated as model changes.

### QA · Quality — **Approve with conditions**
- **Conditions:** the quarterly Lite-path audit (RT2) starts in the first quarter; TEST's status is revisited at the first annual review.
- **Outstanding risk:** evaluation sets get stale and too easy.
- **Dissent kept:** wanted a larger audit sample than the board set, and Level 5 kept as a goal.

### SF · Salesforce Platform — **Approve with conditions**
- **Condition:** each Salesforce release is checked for changes to platform AI features, and each feature that counts as part of the control plane is checked against its functions again. SF noted again that the Trust Layer's masking doesn't apply to agents in Salesforce's current guidance.
- **Outstanding risk:** platform features change faster than the technology layer is updated.

### SAL · Sales — **Defer pending evidence**
- **Reasons:**
  - "I don't oppose the standard. I don't yet believe it will be quick enough for sellers. The Lite path service target is a promise, not evidence."
  - "My dissents on pattern 1 first, the two-thirds rule and the do-not-proceed list stand."
- **Evidence that would change the position:** two quarters of Lite-path service data meeting the target, and at least one seller-facing use case through G4 within a period SAL will judge reasonable.
- **Outstanding risk:** sellers adopt unsanctioned tools because the sanctioned route is slow.

### MKT · Marketing — **Approve with conditions**
- **Condition:** the AI disclosure rule for customer-facing content (RT12) has an owner and a written policy before the first P use case that generates customer content reaches G5.
- **Outstanding risk:** consent rules for using customer data in AI vary by market.

### FIN · Finance — **Approve with conditions**
- **Conditions:**
  - the cost of running LIFT (RT3) is reported from the first half-year;
  - the evaluation cost per change is measured during the first year;
  - new roles are costed in formula 1.
- **Outstanding risk:** released capacity is quietly presented as savings in slide decks, outside the template.
- **Mandatory controls insisted on:** FIN signs the numbers; hard budget ceilings (RT9).

### SEC · Cybersecurity — **Approve with conditions**
- **Conditions:** adversarial test sets are refreshed against the current OWASP lists at every event-triggered review, and a waiver register is reported quarterly.
- **Dissent kept:** no waivers for Critical; source code (D2) off the Lite path; a one-page threat model isn't enough for Medium.
- **Outstanding risk:** prompt injection through content the AI reads remains only partly solvable; controls limit the damage rather than prevent every attack.

### DG · Data Governance and Compliance — **Approve with conditions**
- **Conditions:**
  - layer 3 is maintained with counsel;
  - the EU AI Act dates are rechecked at every event-triggered review, given the 2026 amendments;
  - the legal-hold rule (RT12) is tested once in the first year.
- **Outstanding risk:** a use case that crosses jurisdictions picks up duties nobody listed.

### OPS · Operations — **Approve**
- **Reasons:**
  - OPS acceptance can't be outvoted;
  - the off switch is tested before go-live;
  - model unavailability now has a drill (RT5).
- **Outstanding risk:** on-call teams get AI alerts without the context to act on them.
- **Required improvement:** runbooks for every High use case reviewed after their first real incident.

### BPO · Business Process Owner — **Approve with conditions**
- **Condition:** the Starter profile (RT1) is offered to business units that run separately, not only to small companies.
- **Outstanding risk:** business owners treat the use-case owner role as a signature rather than accountability.

### PPL · People and Change — **Approve with conditions**
- **Condition:** AUD checks every year that nobody is measured by volume of AI use (J3), and reports any case found.
- **Outstanding risk:** workforce effects described as "capacity conversion" without the plain statement the business case requires.

### EA · Enterprise Architecture — **Approve**
- **Reasons:** one standard with four layers, and functions not products.
- **Outstanding risk:** technology-layer documents written once and never updated.
- **Required improvement:** each technology layer names an owner and a review date.

### DEV · Development — **Approve with conditions**
- **Conditions:**
  - the disclosure flag stays blameless;
  - the RT7 comparison is reported by team, never by person;
  - templates that never change a decision are removed at the first annual review (K4).
- **Dissent kept:** sixteen templates are still too many for most teams.

### AIA · AI Architect — **Approve**
- **Reasons:** evaluation rules with held-out sets, calibrated graders and pre-recorded thresholds are the core of the standard, and they survived the red team.
- **Outstanding risk:** multi-agent systems will need rules this version only touches (ASI07, ASI08).
- **Required improvement:** a section on multi-agent coordination in version 1.1 or 2.0.

### PLAT · AI Platform Engineer — **Approve with conditions**
- **Condition:** the platform is staffed to meet the service target before the Lite path is promised to teams.
- **Outstanding risk:** the platform becomes the queue DEV warned about in Sitting 11.

### APPSEC · Application Security — **Approve**
- **Reasons:** permission manifests, permission diffs in the pipeline and the per-call policy at the control plane cover the agentic risks the board could foresee.
- **Outstanding risk:** tools change their permissions in updates without notice.
- **Required improvement:** permission manifests are compared with what the tool actually does, at each release.

### AUD · Internal Audit (observer, no vote) — **Statement**
- "The standard is auditable: every decision has one accountable role, every gate leaves evidence, and dissent is recorded."
- "I will audit, in the first year:
  - the Lite-path sample;
  - the waiver register;
  - the 'do not proceed' decisions;
  - the no-usage-metrics rule;
  - whether templates are read."
- "I note that the board approved its own standard. An independent review of version 1.0 by people who weren't on it would strengthen it."

## 3. What the board recorded

### 3.1 Final recommendation
Adopt LIFT version 1.0, with the conditions above, starting with the [roadmap](../standard/10-roadmap-and-close.md). Begin with one application and one Low or Medium use case per participating unit, not with a program of many.

### 3.2 Areas of agreement
1. AI adoption is measured against a baseline or it isn't claimed.
2. Weight scales with risk, but mandatory checks don't disappear on the Lite path.
3. AI never merges, approves, deploys or makes R3 production changes on its own.
4. The legacy path survives switching the AI off.
5. Released capacity is never counted as savings.
6. Dissent is recorded, and the standard is reviewed against it.

### 3.3 Unresolved disagreements
| Disagreement | Positions | Where it's revisited |
|---|---|---|
| Speed of the sanctioned route | SAL: too slow for sellers. Most: proportionate, with the service target | After two quarters of service data |
| Two-thirds for High | SAL: too slow. Others: proportionate | First annual review |
| Waivers on Critical | SEC: none. Majority: allowed with expiry | First annual review |
| Source code on the Lite path | SEC: exclude. Majority: include with approved-tool terms | First annual review |
| Level 5 and a Level 3 date | CH, QA: keep as goals. Majority: optional, no dates | First annual review |
| Number of templates | DEV: too many. Majority: keep, prune by use | First annual review, with AUD's data |
| Do-not-proceed list | SAL: will be used to kill ideas. Majority: needed, with AUD's sample | AUD's annual report |

### 3.4 Mandatory controls the board singled out
The board named the controls it regards as the minimum for any use case at Medium or above, whatever else is tailored:
- the register entry;
- the risk class with its floors;
- the off switch, tested;
- held-out evaluation with recorded thresholds;
- the control plane functions;
- human approval of consequential actions;
- pinned versions;
- FIN-signed numbers;
- one accountable role per decision.

### 3.5 Outstanding risks
1. Prompt injection through content the AI reads, only partly solvable.
2. Platform capacity becoming the bottleneck.
3. Stale evaluation sets.
4. Law changing faster than layer 3.
5. Unsanctioned use if the sanctioned route is slow.
6. Workforce effects hidden in capacity language.
7. The board approving its own standard without independent review.

### 3.6 Required improvements for the next version
1. Multi-agent coordination (AIA).
2. A technology layer for each stack in use, with owners (EA).
3. First-year data on gate time, Lite-path service, template use and governance cost (CH, AUD, FIN).
4. An independent review of version 1.0 (AUD).
5. An update for NIST's AI RMF successor once it's final (DG).

## 4. Decision
| ID | Decision | Vote |
|---|---|---|
| L1 | The red-team changes RT1–RT14 | As logged in Sitting 13 |
| L2 | Adopt LIFT version 1.0 with the members' conditions as part of the decision | 16 approve (5 approve, 11 with conditions), 1 defer (SAL), 0 reject |
