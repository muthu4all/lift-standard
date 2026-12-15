---
title: "Sitting 9: AI-aware CI/CD and operations"
part: H
order: 9
summary: "Where AI may help in the pipeline and where it may never decide; the gates every AI change must pass; how code, prompts, models, tools, permissions and data are versioned and why a change to each is treated differently; and how far AI may go in running production."
---

# Sitting 9: AI-aware CI/CD and operations

> **About this record.** The LIFT board is a *simulated* panel of constructed professional roles. This record is a structured argument, not the minutes of a real meeting.

**Quorum check.** 17 voting members present. Technical quorum met, with PLAT, APPSEC, EA and AIA. SRE and TEST attended as advisors (their triggers apply). AUD observed.

## 1. The point PLAT made first

> Today a release is a set of code changes. With AI, a release is also a prompt, a model version, a list of tools, a set of permissions and an evaluation suite. Any of them can change what the system does. If only the code goes through the pipeline, the pipeline is guarding one door of five.

The board agreed: **every artifact that can change an AI component's behavior is versioned, reviewed and released through the pipeline.** Nothing is edited directly in production *(decision H1, 17–0)*.

## 2. Where AI takes part in the pipeline

| Pipeline step | AI may | AI may never | Deterministic gate that stays mandatory |
|---|---|---|---|
| Source code analysis | Explain findings; suggest fixes | Suppress a finding | Static analysis (SAST), linting |
| Code review | Act as a second reviewer (Sitting 7) | Approve or merge | Required human approvals; branch protection |
| Build validation | Explain build failures | Change build definitions unreviewed | Reproducible build |
| Dependency checks | Explain risks; propose upgrades | Add dependencies outside the allow-list | Software composition analysis; allow-list |
| Unit testing | Draft tests (counted per F3) | Mark tests as skipped or delete failing tests | Test run; coverage report |
| Integration testing | Draft scenarios | Change environments' permissions | Contract and permission tests |
| Security scanning | Triage and explain results | Close findings | SAST, SCA, secret scanning, container and IaC scanning |
| Regression testing | Prioritize which tests to run first | Drop the full suite before release | Full regression before production |
| **AI evaluation** | Run as the evaluation harness's grader, once calibrated (Q1 rule 4) | Lower a threshold | Held-out evaluation against recorded thresholds |
| Test reporting | Summarize results | Summarize away a failure | Raw results kept with the release |
| Release documentation | Draft release notes | Publish without the release owner | Release record |
| Deployment approval | Summarize readiness evidence | Approve | Human approval under change management (G5 and release) |
| Post-deployment validation | Watch canary metrics and flag anomalies | Promote the rollout past a stop condition | Automated rollback on health or quality breach |

**DEV asked** whether "AI may never close a security finding" was too strict for obvious false positives. **APPSEC:** "A person closes it in one click with the AI's explanation attached. The rule costs seconds and stops a model talking itself out of a real finding." The rule stands.

## 3. The mandatory pipeline gates

For any release that includes an AI artifact *(decision H2, 17–0)*:

| Gate | Passes when | Applies to |
|---|---|---|
| **1 · Build and test** | Build reproducible; tests pass; coverage report produced | All |
| **2 · Security** | No new critical or high findings unresolved; secrets scan clean; dependencies on the allow-list | All |
| **3 · Evaluation** | The AI component's evaluation suite passes its recorded thresholds on the held-out set; no dimension regresses beyond the tolerance set at G4 | Any change to prompts, models, tools, retrieval or the code around them |
| **4 · Adversarial** | Adversarial suite passes (injection, leakage, tool misuse) | Medium and above; every prompt, tool or permission change |
| **5 · Permission diff** | Any change to the permission manifest is shown as a diff and approved by APPSEC (and AO for writes to a system of record) | Any permission change |
| **6 · Cost check** | Cost per task on the evaluation set within the ceiling set at G4 | Model or prompt changes |
| **7 · Approval** | Human approval under change management; G5 evidence attached for first release | All production releases |
| **8 · Staged rollout** | Canary or percentage rollout behind a flag; automatic rollback on stop conditions | P and O use cases |

## 4. What gets versioned, and where

| Artifact | Versioned in | Example contents |
|---|---|---|
| Application code | Source control | As today |
| **Prompts and context templates** | Source control, beside the code that uses them | System instructions, templates, few-shot examples |
| **Model configuration** | Source control | Provider, exact model identifier and version (pinned), parameters, routing rules, fallback model |
| **Tool definitions** | Source control | Tool names, schemas, the systems they call |
| **Permission manifest** | Source control | For each tool: allowed actions, limits, data classes, whether a second key is needed, the identity it runs as |
| **Evaluation suites and test sets** | Source control (large sets in a versioned data store, referenced by hash) | Cases, labels, thresholds, adversarial sets |
| **Retrieval sources and indexes** | Index configuration in source control; index builds recorded with source versions and dates | What's indexed, chunking, permission mapping |
| **Evaluation results** | Release records | Scores per dimension, sample sizes, grader calibration |
| **Release record** | Release management | The exact version of every artifact above that went live together |

**AIA's warning, adopted:** "Latest" is not a version. Model identifiers are pinned. A provider-side model update is treated as a **model change**, even when nothing in the repository changed. *(Decision H3, 17–0.)*

## 5. Five kinds of change, five treatments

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

The prompt asked the board to distinguish changing an application, a prompt, a model and an agent's permissions. The board added a fifth: changing the data the AI reads.

| Change | Typical example | Re-evaluation required | Approval | Notes |
|---|---|---|---|---|
| **Application change** | Code around the AI component | Evaluation suite if the AI's inputs, outputs or tools are touched; otherwise normal tests | Normal change approval | As today |
| **Prompt change** | New instruction, new example, reworded template | **Full evaluation and adversarial suites** | DEV or AIA reviewer, plus UCO if behavior visible to users changes | Small wording changes can change behavior a lot; no "trivial" prompt changes |
| **Model change** | New model version, new provider, provider-side update, routing change | **Full evaluation, adversarial, performance and cost** | AIA + QA; board for High and Critical | Treated like a new dependency version with behavior change; rollback to the pinned prior model must remain available |
| **Tool or permission change** | A new tool, a wider limit, write access added | **Adversarial suite plus permission tests**; the risk class is re-checked | APPSEC + AO; board if the risk class or autonomy level rises | The change most likely to raise risk. An autonomy step up (A2 → A3) is a stage-5 redesign and goes through G3–G5 again |
| **Data or index change** | New sources indexed, re-chunking, a refreshed knowledge base | Groundedness and retrieval evaluation; permission inheritance re-tested | DATA + DG | Poisoned or unreviewed sources are a known attack path (F4) |

*(Decision H4, 16–1; CTO approved with conditions: re-evaluation must be automated before Level 3, or prompt changes will queue for days. FIN deferred, asking for the evaluation cost per change to be measured.)*

## 6. AI in production maintenance

### 6.1 The activities
| Activity | AI role | Action level (Sitting 4, C5) | Controls |
|---|---|---|---|
| Incident classification | Classify and set initial priority | R1 (priority suggested; on-call confirms for P1/P2) | Agreement rate with on-call decisions tracked |
| Root-cause analysis | Suggest causes with evidence links | R0–R1 | Confirmed cause recorded by a person |
| Log summarization | Summarize across sources | R0 | Logs read by reference; masking for D3 |
| Knowledge-base retrieval | Find relevant runbooks, past incidents, fixes | R0 | Only reviewed articles indexed (F4) |
| Problem management | Cluster recurring incidents; propose problem records | R1 | Problem manager accepts |
| Ticket routing | Route to queues | R2 within routing rules (a misroute is reversible) | Misroute rate tracked; P1 routing stays rule-based |
| Runbook recommendations | Suggest the runbook and its parameters | R1 | Runbook ID and reason shown |
| Controlled operational automation | Execute named, approved, reversible runbook steps | R2 only | See §6.2 |
| Monitoring and alert analysis | Correlate alerts; suppress duplicates; explain | R1 (suppression rules R2 only if pre-approved and logged) | Suppressed alerts listed for review |

### 6.2 Approval levels for production actions
The board adopted the four levels from Sitting 4 as the production standard *(decision H5, 17–0)*:

| Level | Examples | Approval | Required evidence |
|---|---|---|---|
| **R0 · Read-only investigation** | Read logs, metrics, traces, tickets, runbooks | Role-based access approved once by AO and SEC | Access log |
| **R1 · Suggested change** | "Restart service X", "roll back release 4.2", "increase pool size" | None for the suggestion; the person acting follows normal change rules | Suggestion, reason and outcome logged with the incident |
| **R2 · Low-risk reversible change** | Restart a stateless service; re-queue a failed job; scale within approved limits; clear a named cache | The **runbook** is approved under change management (OPS + AO); each execution is automatic within it | Execution log: who or what triggered it, inputs, result, health check, rollback if any; an announcement in the incident channel |
| **R3 · High-risk production modification** | Configuration, data fixes, schema changes, security settings, deployments, anything not in an R2 runbook | **Not permitted to AI alone.** A person executes, or approves each step under normal change control | Change record with the human approver |

**Three properties every consequential action must have** *(decision H6, 17–0)*:
1. **Authorized:** the action was allowed for this identity, this tool and these limits *at the time*, checked at the control plane, not assumed.
2. **Traceable:** a record links the action to the request, the inputs, the AI component's versions (§4), the policy that allowed it and the person accountable.
3. **Recoverable:** the undo is known before the action runs: reversal, compensation, or, for irreversible actions, a second key beforehand.

**OPS added the circuit breaker, adopted:** an R2 runbook that has run more often than its expected rate in a time window stops itself and pages a person. An automation that keeps fixing the same thing is hiding a problem.

The Atlas's [Agent Motifs](https://muthu4all.github.io/agent-motifs/) show several of these controls as small reusable patterns: Two-Key Action, Replayable Receipt, Fallback Ladder and Shadow Run. They're one way to implement them.

## 7. Decisions
| ID | Decision | Vote |
|---|---|---|
| H1 | Every artifact that changes AI behavior goes through the pipeline; nothing edited in production | 17–0 |
| H2 | Eight mandatory pipeline gates for releases with AI artifacts | 17–0 |
| H3 | What's versioned and where; model identifiers pinned; provider-side updates are model changes | 17–0 |
| H4 | Five kinds of change, each with its re-evaluation and approval | 16–1 (CTO with conditions; FIN deferred, cost of evaluation to be measured) |
| H5 | Production action levels R0–R3 with approvals and evidence | 17–0 |
| H6 | Every consequential action authorized, traceable and recoverable; R2 circuit breaker | 17–0 |
