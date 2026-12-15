---
title: "Maturity, assessment and prioritization"
part: "§11–14"
order: 4
summary: "The six-level maturity model with evidence-only criteria, how to assess a legacy application and its baseline, how to identify AI opportunities, and how to prioritize them with five risk gates before any scoring."
---

# Maturity, assessment and prioritization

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

*Why: [Sitting 4](../board/04-what-adoption-means.md) and [Sitting 13](../board/13-red-team.md).*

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

*Why: [Sitting 6](../board/06-lifecycle.md).*
