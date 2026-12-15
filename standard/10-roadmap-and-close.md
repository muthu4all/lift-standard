---
title: "Roadmap, improvement and the board's recommendation"
part: "§28–31"
order: 10
summary: "A first-year roadmap as planning horizons scaled to the organization, the continuous improvement process with versioning and event-triggered reviews, the board's final recommendation with its dissent, and the conclusion."
---

# Roadmap, improvement and the board's recommendation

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
The simulated board adopted LIFT 1.0 on 15 December 2026: **16 approve** (5 approve, 11 approve with conditions), **1 defers pending evidence** (SAL), **0 reject**. The members' conditions are part of the decision. Each member's position, reasons and conditions are in [Sitting 14](../board/14-final-decision.md).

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
