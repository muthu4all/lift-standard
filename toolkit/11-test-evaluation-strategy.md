---
title: "Template 11: AI test and evaluation strategy"
part: K
order: 11
stage: "Stage 5 · Design"
owner: "QA"
summary: "How an AI use case will be tested at every level, which evaluation dimensions apply, where the test data comes from, what thresholds were set before testing and what will stay with people."
---

# Template 11: AI test and evaluation strategy

## Purpose
To plan testing before building, using the eight testing levels and the evaluation dimensions from Sitting 8. The strategy is what makes later results believable.

**Stage:** 5, Design (reviewed at G3). **Owner:** QA, with TEST where triggered. **Optional on the Lite path.**

## Fields
| ID | Field | Type | Required | Guidance |
|---|---|---|---|---|
| opp_id | Use case ID | text | [Mandatory] | |
| scope | What is tested | long text | [Mandatory] | The AI component, the code around it, the legacy integration |
| dimensions | Evaluation dimensions that apply | list | [Mandatory] | From the twelve in Sitting 8, with why |
| thresholds | Thresholds and the baseline they came from | list | [Mandatory] | Recorded before testing, with the date |
| levels | Plan per testing level | list | [Mandatory] | Component, integration, system, acceptance, AI evaluation, security, performance, production monitoring |
| test_data | Test data sources | long text | [Mandatory] | Held-out set, labeling, versioning |
| graders | Who or what grades | long text | [Mandatory] | Calibration plan if an AI grader is used |
| adversarial | Adversarial testing plan | long text | [Conditional] | Mandatory for Medium and above |
| regression | Regression on change | long text | [Mandatory] | Which suites run on prompt, model, tool and data changes |
| human_only | Checks that stay with people | list | [Mandatory] | Sitting 8, Q2 |
| ai_tests_evidence | How AI-written tests become evidence | long text | [Conditional] | Mandatory if AI writes tests (Sitting 7, F3) |
| environments | Test environments | long text | [Mandatory] | |
| owner | Owner | role | [Mandatory] | |

## Instructions
1. Start from the risk class and the worst credible outcome (Template 5). Test hardest where failure costs most.
2. Keep the held-out set apart from anything the builders see.
3. Name the checks that can't be automated, and who does them.
4. Plan regression for each kind of change, not only for code.

## Example (illustrative)
*Corvalle Bank is fictional. This is an engineering (E) use case: AI explains COBOL programs in the deposit ledger and drafts characterization tests before an interest-rule change. Every value is illustrative.*

| Field | Example |
|---|---|
| Use case ID | CB-OPP-02 legacy explanation and characterization tests |
| What is tested | AI explanations of 38 programs in the interest module; AI-drafted characterization tests; the harness that runs them against the test environment |
| Evaluation dimensions that apply | Semantic correctness (explanations); groundedness (each claim traced to code lines); functional correctness (tests); reproducibility; human acceptance |
| Thresholds and the baseline they came from | Recorded 10 Feb: at least 90% of sampled explanation claims confirmed by knowledge holders; every test must pass on current code and fail on at least one seeded rule change |
| Plan per testing level | Component: test harness unit tests. Integration: harness against the shared test environment. System: full interest run compared with production output for a sample month. Acceptance: knowledge holders sign the explanations. AI evaluation: claim sampling. Security: code is D2, approved tool only. Performance: n/a. Production monitoring: n/a (no production AI) |
| Test data sources | Anonymized copy of one month's accounts, prepared by DATA; seeded rule changes written by the knowledge holders |
| Who or what grades | The two knowledge holders grade explanation claims; no AI grader |
| Adversarial testing plan | Not required for Low; secret scan on prompts confirmed |
| Regression on change | Characterization suite reruns before every release of the interest module |
| Checks that stay with people | Confirming business rules; deciding which differences are bugs and which are intended |
| How AI-written tests become evidence | Each test counts only after it fails on a seeded change and a knowledge holder confirms the expected values (F3) |
| Test environments | Shared mainframe test environment, booked for three two-week windows |
| Owner | QA Lead, Core Banking |
