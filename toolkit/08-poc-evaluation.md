---
title: "Template 8: AI proof of concept evaluation"
part: K
order: 8
stage: "Stage 6 · Proof (closes at G3)"
owner: "QA + AIA"
summary: "The results of a proof of concept against acceptance criteria written before it started: quality on a held-out set with its uncertainty, cost per task, failure modes found, and a recommendation the gate can accept or reject."
---

# Template 8: AI proof of concept evaluation

## Purpose
To show whether the idea works well enough, at an acceptable cost, to justify a pilot with real users. The acceptance criteria and thresholds are written **before** the proof starts (Sitting 8, Q1 rule 3), and this template reports against them.

**Stage:** 6, Proof (closes at G3). **Owner:** QA with the AI architect. **Optional on the Lite path.**

## Fields
| ID | Field | Type | Required | Guidance |
|---|---|---|---|---|
| opp_id | Use case ID | text | [Mandatory] | |
| period | Proof period | text | [Mandatory] | |
| criteria | Acceptance criteria and thresholds | list | [Mandatory] | As recorded before the proof, with the date recorded |
| test_set | Held-out test set | long text | [Mandatory] | Size, how sampled, who labeled, version |
| results | Results per criterion | list | [Mandatory] | Value, sample size and uncertainty for each |
| repeat_runs | Variation across repeated runs | text | [Conditional] | Mandatory for A2 and above |
| grader | Grading method | long text | [Mandatory] | People, or an AI grader with its calibration against people |
| adversarial | Adversarial findings | long text | [Conditional] | Mandatory for High and Critical |
| cost_per_task | Cost per successful task | money | [Mandatory] | Formula 4, Sitting 10 |
| cost_ceiling | Within the cost ceiling set at G2 | yes/no | [Mandatory] | |
| failure_modes | Failure modes found | list | [Mandatory] | With examples |
| non_ai_compare | Comparison with the non-AI option | long text | [Conditional] | Mandatory when a non-AI option was plausible |
| recommendation | Recommendation | choice (pilot / modify and re-prove / stop) | [Mandatory] | |
| signed | Signed by | list | [Mandatory] | |

## Instructions
1. Copy the criteria exactly as they were recorded. If they changed, show both and explain why.
2. Report every result with its sample size. Small samples are labeled as such.
3. Write down failure modes with real examples. They become the pilot's monitoring list.
4. "Stop" is a good result if the evidence says so. Record it in the register; the next team will thank you.

## Example (illustrative)
*Larkmere is fictional. Every value is illustrative.*

| Field | Example |
|---|---|
| Use case ID | LM-OPP-07 |
| Proof period | Four weeks, offline on past cases |
| Acceptance criteria and thresholds | Recorded 3 March: (1) at least 70% of drafts acceptable without major edit; (2) zero drafts disclosing another customer's data; (3) at most 2% drafts stating a wrong policy; (4) cost per successful task under $0.60 excluding review |
| Held-out test set | 400 cases from the 600 labeled (Template 7), stratified by case type; version ts-07-v2; never used for prompt tuning |
| Results per criterion | (1) 76% acceptable (n=400, 95% interval about 72–80%); (2) 0 of 400, plus 0 of 150 adversarial cases; (3) 1.5% (6 of 400); (4) $0.31 |
| Variation across repeated runs | Three runs: acceptable rate 75–77% |
| Grading method | Two senior agents labeled all 400; an AI grader was tested and agreed with them 88% of the time, below the 90% bar, so people graded |
| Adversarial findings | 150 injection attempts in customer messages; 3 changed the tone of the draft, none changed facts or disclosed data; prompt fixed and retested |
| Cost per successful task | $0.31 |
| Within the cost ceiling set at G2 | yes |
| Failure modes found | Mixed questions (order status plus complaint) answered only in part; outdated articles quoted when two versions existed |
| Comparison with the non-AI option | Expanded templates matched 18% of the test cases |
| Recommendation | pilot |
| Signed by | QA Lead, AI Architect, Head of Customer Service |
