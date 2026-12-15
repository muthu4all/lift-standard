---
title: "Engineering, quality and security"
part: "§18–20"
order: 7
summary: "How AI may be used in development, what quality evaluation means when outputs vary, the risks mapped to OWASP's 2026 lists, four risk classes with mandatory controls, and the off switch."
---

# Engineering, quality and security

## 18. AI-enabled software development standards

### 18.1 Rules for every activity
1. **AI never merges, approves its own changes, deploys, or changes pipelines or branch protection.** It may open pull requests. Branch protection enforcing this is **[Mandatory]** in every repository where AI agents can write.
2. **Approved tools only**, with terms that exclude training on the organization's code and data and state where data is processed and held (D2 and above). Tools can be switched off per team. **[Mandatory]**
3. **Disclosure.** Substantially AI-generated changes carry a flag (a label or commit trailer). The flag is for measurement; incident reviews treat flagged changes like any other. **[Mandatory]**
4. **Same review standard** for AI-assisted changes. An AI reviewer may be a second reviewer, never the only one. **[Mandatory]**
5. **Review sampling** by QA each quarter to catch rubber-stamping: **[Recommended]** for Medium, **[Mandatory]** for High and above.
6. **Aggregate quality.** The change fail rate and escaped defects of flagged changes are compared each quarter with unflagged ones, **by team, never by person**. If flagged changes do worse, review sampling increases for that team. **[Mandatory]** *(RT7.)*
7. **Supply chain.** AI-proposed dependencies are checked against an allow-list or package review; SAST, secret scanning and SCA run on every change; license scanning covers AI-assisted changes, and suggestions closely matching public code are flagged where tools allow. **[Mandatory]** *(RT12.)*
8. **No secrets or production data in prompts.** **[Mandatory]**
9. **Context files** describing build, test, conventions and no-go areas, without secrets. **[Recommended]**
10. **Documents AI tools read are reviewed before indexing.** **[Mandatory]**

### 18.2 Maximum autonomy by activity
| Activity | Typical AI use | Max | Mandatory human check |
|---|---|---|---|
| Requirements and analysis | Questions, gap and conflict detection, draft stories and criteria, impact suggestions | A2 | Use-case owner and QA approve stories and criteria |
| Code development | Drafts, completion, explanation, refactoring, legacy analysis | A2 | Full review before merge; knowledge holder confirms legacy explanations before they're published |
| Code review | Comments on quality, security, performance, standards, regression risk | A1 | Human reviewer decides; scanners remain the gate |
| Bug fixing | Classify, summarize logs, suggest causes and fixes, draft patches and regression tests | A2 | Engineer confirms the cause; the regression test must fail on the unfixed code |
| Testing | Draft unit, integration, API, regression, performance and security tests; synthetic data | A2 | Tests reviewed against requirements; DG confirms synthetic data holds no real personal data |
| Documentation | Code, API and architecture docs, release notes, knowledge articles, runbooks | A2 | Owner approves; runbooks tested before use |

**AI-written tests count as release evidence only if** they were reviewed against the requirement, derived from the requirement separately from the code, or shown to fail on a seeded defect. **[Mandatory]**

The full activity tables, with quality checks, risks and audit evidence per task, are in [Sitting 7](../board/07-engineering-standard.md) and form part of this standard.

### 18.3 Technology notes
Technology layers add platform rules, for example: Salesforce coverage rules don't replace the evidence rule above; generated Apex is reviewed for governor limits and bulk safety; mainframe translation needs behavior-equivalence tests against the original; ERP changes prefer vendor extension points, and AI-drafted core modifications are High risk.

## 19. AI-enabled quality engineering

### 19.1 Two tracks
Deterministic outputs (code, configuration, structured data) are tested exactly. Probabilistic behavior is judged statistically: a pass rate on a representative held-out set, with sample size and uncertainty, over repeated runs where outputs vary.

### 19.2 Evaluation rules **[Mandatory]**
1. Held-out test sets are versioned and kept apart from anything builders tune on.
2. Results carry their uncertainty; small samples can't pass a High or Critical gate.
3. Thresholds come from the baseline and are recorded before testing.
4. AI graders are used only after calibration against people, rechecked when either model changes.
5. Production outputs are sampled by people each review period (P and O use cases).

### 19.3 Dimensions, scaled by class
Functional and semantic correctness, reliability, reproducibility, groundedness, hallucination rate, security, bias and fairness, robustness, regression, human acceptance and accessibility. **Low** use cases evaluate functional correctness, security basics and human acceptance; the rest apply as the risk class and the use case require. *(RT11.)*

### 19.4 Testing levels
Component · integration · system · acceptance · AI evaluation · security and adversarial · performance (including cost under load) · production monitoring.

**What stays with people:** business acceptance; setting thresholds; labeling the first gold set; judging whether an AI grader is good enough; red-team judgment for High and Critical; reading production samples; every gate decision.

**Minimum way to start:** a labeled spreadsheet and a script in the existing CI; published community adversarial sets before a dedicated red team. *(RT4.)*

*Why: [Sitting 8](../board/08-quality-and-security.md).*

## 20. Security and risk management

### 20.1 Risks
| Risk | OWASP LLM Top 10 (2026) / Agentic Top 10 | Main LIFT control |
|---|---|---|
| Sensitive data exposure | LLM02, LLM08 | Data classes, masking, logs by reference |
| Prompt injection | LLM01, ASI01 | Read content treated as untrusted; per-call checks; second key |
| Insecure output handling | LLM10, ASI05 | Validate and encode output; generated code runs only in a sandbox |
| Excessive permissions, privilege escalation | LLM03, ASI03 | Permission manifests; least privilege; on-behalf-of identity |
| Unauthorized tool execution | ASI02 | Allow-listed tools; per-call policy |
| Poisoning of data, memory or indexes | LLM05, LLM09, ASI06 | Review before indexing; lineage; re-validation |
| Supply chain (models, packages, agents) | LLM04, ASI04 | Approved catalog; provenance; allow-lists |
| Insecure integration between components or agents | ASI07 | Authenticated, authorized calls; no implicit trust |
| Insufficient oversight, cascading failure | ASI08, ASI09, ASI10 | Tested reviewers; limits; circuit breakers; off switch |
| Runaway cost | LLM06 | Budgets and hard ceilings |
| Misinformation | LLM07 | Groundedness checks; review before publishing |
| Provider dependency and unavailability | n/a | Exit plan; provider-neutral evaluation; fail to degrade |

The OWASP lists are community guidance and change; the mapping is rechecked at every review.

### 20.2 Four risk classes
<!--fig:risk-->
```mermaid
quadrantChart
  title Base risk class
  x-axis Low likelihood --> High likelihood
  y-axis Low impact --> High impact
  quadrant-1 High or Critical
  quadrant-2 Medium or High
  quadrant-3 Low
  quadrant-4 Medium
```

1. **Base class** from impact (1 Minor to 4 Severe) and likelihood that the error gets through (1 Rare to 4 Expected), using the grid.
2. **Raise one step** for each that applies: D3/D4 data; A3/A4 autonomy; N1 used in pay, access or service levels; the error can't be undone in the normal correction window.
3. **Apply the floors** (§6.7).
4. **Record** who classified it and why. SEC and DG classify; the board confirms High and Critical. **[Mandatory]**

### 20.3 Legal duties
Legal requirements that apply, for example an EU AI Act high-risk category (whose obligations were moved by the 2026 Digital Omnibus to 2 December 2027 for Annex III systems and 2 August 2028 for Annex I systems), are recorded beside the class and met in full. **The class never lowers a legal duty.** **[Mandatory]**

### 20.4 Mandatory controls by class
| Control | Low | Medium | High | Critical |
|---|---|---|---|---|
| Register entry with owner, class and off switch; approved tools or catalog models; data rules; usage and cost monitoring | ✓ | ✓ | ✓ | ✓ |
| Threat model (one page for Medium, RT13) | | ✓ | ✓ | ✓ |
| Control plane enforcement; held-out evaluation with recorded thresholds | | ✓ | ✓ | ✓ |
| Human approval per consequential action (A2), or written limits with reversal (A3) | | ✓ | ✓ | ✓ |
| Off switch tested before G5; model-unavailability drill (RT5) | | ✓ | ✓ | ✓ |
| Provider contract checklist before G3 (RT12) | | ✓ | ✓ | ✓ |
| Adversarial testing before G5; second key for irreversible actions; tested reviewers; shadow run; contest route for N2; quarterly review | | | ✓ | ✓ |
| Independent red team with binding findings; sponsor sign-off at G2–G5 | | | | ✓ |

### 20.5 The off switch **[Mandatory]**
1. Every use case has one at the control plane, operable by OPS, SEC or the AO without a deployment.
2. Three positions: off, degrade (A1 suggestions only), on.
3. Switching off never breaks the legacy application; where a workflow depends on the AI, the fallback is designed at stage 5 and tested at G5.
4. Pending AI actions are held and listed for a person, never dropped or silently completed (A3 and above).
5. It's tested before G5 and after any change to the fallback; an untested switch counts as missing.
6. When the model is unavailable, the use case fails to degrade or off, never open (RT5).
7. Turning it back on is a logged decision made after the cause is understood.

### 20.6 People who deal with AI
Where law or policy requires, and by default for customer-facing content, people are told when content was produced by AI. MKT and DG own the policy. **[Conditional]** *(RT12.)*

*Why: [Sitting 8](../board/08-quality-and-security.md) and [Sitting 13](../board/13-red-team.md).*
