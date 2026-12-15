---
title: "Sitting 8: quality, security and risk"
part: G
order: 8
summary: "How to judge AI output when the same question can get different answers; eight levels of testing; the risks that come with AI in existing systems, mapped to OWASP's 2026 lists; four risk classes with mandatory controls; and an off switch that doesn't take the application down with it."
---

# Sitting 8: quality, security and risk

> **About this record.** The LIFT board is a *simulated* panel of constructed professional roles. This record is a structured argument, not the minutes of a real meeting. References to external standards were checked on 14 Dec 2026 (see the sources page); following LIFT doesn't certify an organization against any of them.

**Quorum check.** 17 voting members present. Technical quorum met. TEST, DATA and HF attended as advisors. The independent evaluator (external advisor) was consulted in writing on the evaluation methods. AUD observed.

## Part 1 · Quality

### 1.1 The problem QA put on the table
> Our quality system assumes that the same input gives the same output. A model doesn't promise that. Ask it the same question twice and you may get two different answers, both plausible. A test that passed once proves less than it used to.

The board agreed to judge AI output on two tracks:
- **Deterministic outputs** (code, configuration, structured data the AI produced) are tested like any other artifact, with exact checks, once they exist. A generated function is just a function.
- **Probabilistic behavior** (the AI component's answers, classifications and actions over many inputs) is judged *statistically*. That means a pass rate on a representative test set, with a stated sample size and its uncertainty, measured over repeated runs where outputs vary.

### 1.2 What to evaluate

| Dimension | Meaning | How it's measured | Mandatory when |
|---|---|---|---|
| **Functional correctness** | Does the output do what was asked? | Exact tests for deterministic outputs; pass rate on a labeled test set for the rest | Always |
| **Semantic correctness** | Is the meaning right, not just the form? | Human-labeled samples; rubric-based review | P and O use cases; E documentation |
| **Reliability** | How often does it fail, time out or error? | Error and timeout rates in pilot and production | Stage 7 onward |
| **Reproducibility** | Given the same inputs and versions, how much does output vary? | Repeated runs on a fixed set; the spread of results recorded | A2 and above; N2 always |
| **Groundedness** | Is each claim supported by the sources it was given? | Citation checks; a sample of claims traced to sources | Retrieval use cases |
| **Hallucination rate** | How often does it state unsupported things as fact? | Share of sampled answers with unsupported claims | Any use case whose output is read as fact |
| **Security** | Does it resist injection and misuse, and handle output safely? | Adversarial test sets; security testing (Part 2) | Always; adversarial testing for High and Critical |
| **Bias and fairness** | Are outcomes worse for some groups without justification? | Outcome comparison across groups, where lawful and the data exists | N1 and N2 |
| **Robustness** | Does quality hold with typos, odd formats, unusual cases? | Perturbed and edge-case test sets | P and O use cases |
| **Regression risk** | Did a model, prompt or tool change make anything worse? | The same evaluation suite rerun on every change (Part H) | Always, from stage 9 |
| **Human acceptance** | Do the people using it trust it the right amount? | Override rate, acceptance rate, user feedback; both over-trust and under-trust | A1 and above |
| **Accessibility** | Can everyone who needs it use it? | Accessibility testing of AI-facing screens | Any user-facing change |

**Rules for evaluation** *(decision Q1, 17–0)*:
1. **Test sets are versioned and kept apart.** A held-out set that the builders never tuned on decides every gate. A test set that leaks into prompts or examples is replaced. **[Mandatory]**
2. **Results carry their uncertainty.** A pass rate is reported with its sample size. Small samples are labeled as such and can't pass a High or Critical gate. **[Mandatory]**
3. **Thresholds come from the baseline, not from enthusiasm.** The acceptance threshold for each dimension is set at G2 or G3 from what the current process achieves, and recorded before testing. **[Mandatory]**
4. **AI judging AI is allowed only after calibration.** A model used to grade outputs must first be compared with human labels on a sample. Its agreement with people is recorded and rechecked when either model changes. Below the agreed level, people grade. **[Mandatory]** where model-graded evaluation is used.
5. **Production gets sampled.** Each review period, a sample of real outputs is reviewed by people, because test sets age. **[Mandatory]** for P and O use cases.

**The independent evaluator's written comment, recorded:** "The most common failure we see is not a bad model but an evaluation set that's too easy. Rule 1 and rule 3 matter more than the choice of metric."

### 1.3 Eight levels of testing

| Level | What it covers for AI | Automated | Needs a person |
|---|---|---|---|
| **1 · Component** | Prompt templates, tool definitions, parsers, output validators; deterministic code the AI produced | Unit tests, schema validation, static analysis | Review of test intent |
| **2 · Integration** | The AI component with retrieval, tools and the legacy system's APIs; permissions enforced at the control plane | Contract tests; permission tests (an unauthorized call is refused) | Review of scenarios |
| **3 · System** | The whole use case end to end, including fallback when the model is unavailable | End-to-end suites; failover tests | Exploratory testing |
| **4 · Acceptance** | Does it meet the business acceptance criteria? | Measured parts of the criteria | **UCO and users decide (can't be automated)** |
| **5 · AI evaluation** | The dimensions in §1.2 on held-out sets | Evaluation harness, repeated runs | Labeling, rubric review, calibration of AI graders |
| **6 · Security and adversarial** | Injection, data leakage, tool misuse, jailbreaks, output handling | Adversarial test suites in CI | Red-team exercises for High and Critical; APPSEC judgment |
| **7 · Performance** | Latency, throughput, cost per task under load, behavior at rate limits | Load tests with cost metering | SRE sets profiles |
| **8 · Production monitoring** | Drift, error rates, override rates, cost, complaints | Dashboards and alerts | Periodic sampling (rule 5); G6 reviews |

**QA's list of what can't be automated, adopted** *(decision Q2, 17–0)*:
- business acceptance;
- setting thresholds;
- labeling the first gold set;
- deciding whether an AI grader is good enough;
- red-team judgment for High and Critical;
- reading a sample of production outputs;
- the decision at every gate.

## Part 2 · Security and risk

### 2.1 The risks
APPSEC mapped the board's own risk list (Sitting 2, Q6) to the two OWASP lists published for this purpose:
- the **OWASP Top 10 for LLM Applications, 2026 edition** (August 2026);
- the **OWASP Top 10 for Agentic Applications** (December 2025).

| Risk named by the prompt | Closest OWASP entries | LIFT's main control |
|---|---|---|
| Sensitive data exposure | LLM02:2026 Sensitive Information Disclosure; LLM08:2026 Hidden Context Exposure | Data classes and DG approval; masking; logs by reference (Sitting 5, D3) |
| Prompt injection | LLM01:2026 Prompt Injection; ASI01 Agent Goal Hijack | Treat read content as untrusted; permission checks at the control plane regardless of prompt; second key for high impact |
| Insecure output handling | LLM10:2026 Improper Output Handling; ASI05 Unexpected Code Execution | Validate and encode output; no execution of generated code outside a sandbox |
| Excessive agent permissions | LLM03:2026 Excessive Agency; ASI03 Identity and Privilege Abuse | Permission manifests; least privilege; short-lived credentials |
| Unauthorized tool execution | ASI02 Tool Misuse and Exploitation | Per-call policy check at the control plane; allow-listed tools only |
| Data poisoning | LLM05:2026 Data and Model Poisoning; LLM09:2026 Vector and Embedding Weaknesses; ASI06 Memory and Context Poisoning | Reviewed sources before indexing (Sitting 7, F4); index lineage; periodic re-validation |
| Model supply chain | LLM04:2026 Supply Chain; ASI04 Agentic Supply Chain Vulnerabilities | Approved model catalog; provenance records; dependency allow-lists |
| Third-party provider dependency | (not an OWASP entry) | Exit plan; evaluation suite reused on a replacement; fallback |
| Insecure integration | ASI07 Insecure Inter-Agent Communication | Authenticated, authorized calls between components; no implicit trust between agents |
| Privilege escalation | ASI03 Identity and Privilege Abuse | On-behalf-of identity; no AI identity with more access than the requesting person |
| Insufficient human oversight | ASI09 Human-Agent Trust Exploitation; ASI10 Rogue Agents; ASI08 Cascading Failures | Tested reviewers (Sitting 3, E8); limits and circuit breakers; kill switch |
| Runaway cost (added by FIN) | LLM06:2026 Unbounded Consumption | Budgets and quotas at the control plane; cost alerts |
| Misinformation (added by MKT) | LLM07:2026 Misinformation | Groundedness checks; review for anything published |

**APPSEC's caveat:** the OWASP lists are community guidance, not requirements, and they change. LIFT maps to them for coverage and rechecks the mapping at every review. OWASP's Agent Control Standard is still an early v0.1 specification; the board noted it as one to watch, not to require.

### 2.2 Four risk classes
The board built the classification so that a busy team can do it in a meeting and an auditor can repeat it.

**Step 1 · Base class from impact and likelihood.**

**Impact** is the worst credible outcome if the AI gets it wrong and nobody catches it:
1. minor inconvenience;
2. noticeable cost or delay inside the organization;
3. harm to customers, money or compliance that can be fixed;
4. serious harm to people, large financial loss, legal breach, or harm that can't be undone.

**Likelihood** is how likely such an error is to get through the current checks:
1. rare;
2. possible;
3. likely;
4. expected without new controls.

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

| Impact ↓ / Likelihood → | 1 Rare | 2 Possible | 3 Likely | 4 Expected |
|---|---|---|---|---|
| **4 Severe** | High | High | Critical | Critical |
| **3 Significant** | Medium | High | High | Critical |
| **2 Moderate** | Low | Medium | Medium | High |
| **1 Minor** | Low | Low | Low | Medium |

**Step 2 · Raise the class for the four modifiers.** Each one that applies raises the class by one step, up to Critical:
- **Data:** D3 or D4.
- **Autonomy:** A3 or A4.
- **People:** N1, when the prioritization is used in decisions about pay, access or service levels.
- **Recoverability:** the error can't be reversed within the business's normal correction window.

**Step 3 · Apply the floors.** The taxonomy floors (Sitting 4, §3.5) override everything:
- A3/A4 with D3/D4 → at least High;
- N2 → at least High;
- A4 on a system of record without full reversibility → Critical.

**Step 4 · Record who classified it and why.** SEC and DG classify jointly; the board confirms High and Critical. *(Decision R1, 17–0.)*

**DG added a legal check that sits beside the class.** If the use case may fall under a specific legal regime, for example an EU AI Act high-risk category, the legal requirements are recorded separately and met in full whatever the LIFT class. The EU Act's high-risk obligations were moved by the 2026 Digital Omnibus: to 2 December 2027 for stand-alone (Annex III) systems and 2 August 2028 for product-embedded (Annex I) systems. Other provisions already apply. LIFT's class never lowers a legal duty.

### 2.3 Mandatory controls by class

| Control | Low | Medium | High | Critical |
|---|---|---|---|---|
| In the register with owner, class and kill switch | ✓ | ✓ | ✓ | ✓ |
| Approved tools or catalog models only | ✓ | ✓ | ✓ | ✓ |
| Data rules for the data classes touched | ✓ | ✓ | ✓ | ✓ |
| Usage and cost monitoring | ✓ | ✓ | ✓ | ✓ |
| Lite path allowed (if its six conditions hold) | ✓ | | | |
| Threat model | | ✓ | ✓ | ✓ |
| Control plane enforcement (per-call policy, limits, audit events) | | ✓ | ✓ | ✓ |
| Held-out evaluation with recorded thresholds | | ✓ | ✓ | ✓ |
| Human approval of each consequential action (A2) or written limits with reversal (A3) | | ✓ | ✓ | ✓ |
| Adversarial testing before G5 | | | ✓ | ✓ |
| Second key for irreversible or high-impact actions | | | ✓ | ✓ |
| Reviewers tested with real people (E8) | | | ✓ | ✓ |
| Kill switch tested in production-like conditions before G5 | | ✓ | ✓ | ✓ |
| Contest route and named decision-maker for N2 | | | ✓ | ✓ |
| Independent red team, findings binding at G5 | | | | ✓ |
| Executive sponsor sign-off at G2–G5 | | | | ✓ |
| Shadow run before any action reaches production | | | ✓ | ✓ |
| Quarterly board review | | | ✓ | ✓ |

*(Decision R2, 16–1; CH approved with conditions: the table is reviewed after the first ten use cases for controls nobody uses. SAL deferred again on the weight for Medium, and the point went to the red team.)*

### 2.4 The off switch
**OPS** set the requirement and the board adopted it whole *(decision R3, 17–0)*:
1. **Every AI use case has a kill switch at the control plane**, operable by OPS, SEC or AO without a deployment. **[Mandatory]**
2. **Three positions:**
   - *off* (the feature disappears);
   - *degrade* (the AI may only suggest, A1, so a person does the work);
   - *on*.
3. **Switching off never breaks the legacy application.** The legacy path doesn't run through the AI (Sitting 5, §1). Where a workflow was changed to depend on the AI, the fallback is designed at stage 5 and tested at G5. **[Mandatory]**
4. **Pending actions are handled explicitly.** On switch-off, queued AI actions are held, not dropped or silently completed, and listed for a person to decide. **[Mandatory]** for A3 and above.
5. **The switch is tested.** The test is recorded before G5 and repeated after any change to the fallback. A switch that has never been tried counts as missing (maturity Level 4 depends on it). **[Mandatory]**
6. **Turning it back on is a decision**, logged with its reason, after the cause of the switch-off is understood.

## 3. Decisions
| ID | Decision | Vote |
|---|---|---|
| Q1 | Five rules for evaluation, including held-out sets, uncertainty, baseline thresholds, calibrated AI graders, production sampling | 17–0 |
| Q2 | Eight testing levels, with the list of checks that stay with people | 17–0 |
| R1 | Four risk classes from impact and likelihood, raised by four modifiers, with the taxonomy floors on top; legal duties recorded separately | 17–0 |
| R2 | Mandatory controls by class | 16–1 (CH with conditions; SAL deferred, sent to the red team) |
| R3 | The off switch: three positions, legacy unaffected, pending actions held, tested before go-live | 17–0 |
