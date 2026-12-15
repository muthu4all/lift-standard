---
title: "Template 12: AI CI/CD governance checklist"
part: K
order: 12
stage: "Stage 8 · Readiness and Stage 9 · Deploy, then every release"
owner: "DOP + APPSEC"
summary: "A checklist for the pipeline that ships an AI feature: every artifact that can change behavior versioned, the eight gates wired in, branch protection on, permission changes shown as diffs, and rollback to the pinned prior version tested."
---

# Template 12: AI CI/CD governance checklist

## Purpose
To check that the pipeline guards every door, not just the code (Sitting 9). It's completed once when the pipeline is set up and confirmed on each release.

**Stage:** 8 (set up), 9 and every release (confirmed). **Owner:** DevOps with APPSEC.

## Fields
| ID | Field | Type | Required | Guidance |
|---|---|---|---|---|
| opp_id | Use case ID | text | [Mandatory] | |
| repo | Repository and pipeline | text | [Mandatory] | |
| versioned | Artifacts under version control | list | [Mandatory] | Code, prompts, model configuration, tool definitions, permission manifest, evaluation suites, index configuration |
| models_pinned | Model versions pinned | yes/no | [Mandatory] | No "latest" |
| branch_protection | Branch protection stops AI merges, approvals and pipeline edits | yes/no | [Mandatory] | Sitting 7, F1 |
| gate_build | Gate 1 · build and test | yes/no | [Mandatory] | |
| gate_security | Gate 2 · security scans | yes/no | [Mandatory] | SAST, SCA, secrets, containers, IaC |
| gate_eval | Gate 3 · evaluation suite | yes/no | [Mandatory] | |
| gate_adversarial | Gate 4 · adversarial suite | yes/no | [Conditional] | Mandatory for Medium and above |
| gate_permissions | Gate 5 · permission diff approval | yes/no | [Mandatory] | |
| gate_cost | Gate 6 · cost check | yes/no | [Mandatory] | |
| gate_approval | Gate 7 · human approval | yes/no | [Mandatory] | |
| gate_rollout | Gate 8 · staged rollout with automatic rollback | yes/no | [Conditional] | Mandatory for P and O use cases |
| change_kinds | Change kinds mapped to their re-evaluation | yes/no | [Mandatory] | Sitting 9, H4 |
| provider_updates | Provider-side model updates detected | long text | [Mandatory] | How the team learns that a hosted model changed |
| rollback_tested | Rollback to the pinned prior version tested | yes/no | [Mandatory] | Date and result |
| release_record | Release record lists every artifact version | yes/no | [Mandatory] | |

## Instructions
1. Check the pipeline, not the documentation of the pipeline. Open the configuration.
2. Try to merge an AI-authored pull request without human approval in a test repository. It must fail.
3. Make a permission change in a branch and confirm the diff reaches APPSEC.
4. Roll back to the prior model version once before go-live.

## Example (illustrative)
*Larkmere is fictional. Every value is illustrative.*

| Field | Example |
|---|---|
| Use case ID | LM-OPP-07 |
| Repository and pipeline | service-assist repository; organization CI pipeline with the AI evaluation stage |
| Artifacts under version control | Panel code; prompt templates; model configuration; tool definitions (3 read tools); permission manifest; evaluation suite ts-07-v3; adversarial set adv-07-v2; index configuration |
| Model versions pinned | yes |
| Branch protection stops AI merges, approvals and pipeline edits | yes, tested 20 May |
| Gate 1 · build and test | yes |
| Gate 2 · security scans | yes |
| Gate 3 · evaluation suite | yes, thresholds from the pilot |
| Gate 4 · adversarial suite | yes |
| Gate 5 · permission diff approval | yes, routed to AppSec |
| Gate 6 · cost check | yes, ceiling $0.60 per successful task excluding review |
| Gate 7 · human approval | yes, change advisory approval |
| Gate 8 · staged rollout with automatic rollback | yes, feature flag by agent group; rollback on wrong-policy rate above 3% |
| Change kinds mapped to their re-evaluation | yes |
| Provider-side model updates detected | Gateway compares the model version reported in each response with the pinned version; a mismatch alerts the AI platform and blocks the call |
| Rollback to the pinned prior version tested | yes, 22 May, completed in 6 minutes |
| Release record lists every artifact version | yes |
