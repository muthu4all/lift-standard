---
title: "Delivery and operations"
part: "§21–23"
order: 8
summary: "An AI-aware pipeline that guards prompts, models, tools, permissions and data as well as code; what production deployment requires; and how far AI may go in running production, from read-only investigation to bounded, reversible automation."
---

# Delivery and operations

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

*Why: [Sitting 9](../board/09-cicd-and-operations.md).*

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
