---
title: "Foundations"
part: "§1–5"
order: 1
summary: "What LIFT is for, the problem it solves, what it aims at, where it applies and the principles behind every rule. Start here if you read nothing else."
---

# Foundations

> **LIFT 1.0 · 15 December 2026.** An open standard by Muthukumar Subramanian. The board that wrote it is a *simulated* panel of constructed roles, and its reasoning is published in the [board record](../board/01-board-and-charter.md). Following LIFT doesn't certify an organization against any external standard. Every company and number in the examples is illustrative.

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

The board's analysis of each problem area is in [Sitting 4](../board/04-what-adoption-means.md).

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
