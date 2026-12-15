---
title: "Template 7: Data readiness assessment"
part: K
order: 7
stage: "Stage 2 · Baseline, and Stage 5 · Design"
owner: "DATA + DG"
summary: "Whether the data an AI use case needs exists, is good enough, may be used for this purpose, and can be served with the permissions of the person asking, before anyone builds on it."
---

# Template 7: Data readiness assessment

## Purpose
To find data problems before they turn into AI problems. Retrieval and evaluation both depend on data that is accurate, current, allowed for the purpose and served with the right permissions.

**Stage:** 2 (first pass), 5 (confirmed). **Owner:** data engineering (DATA) with data governance (DG). **Optional on the Lite path.**

## Fields
| ID | Field | Type | Required | Guidance |
|---|---|---|---|---|
| opp_id | Use case ID | text | [Mandatory] | |
| sources | Data sources | list | [Mandatory] | Systems, files, documents, knowledge bases |
| source_owners | Owner of each source | list | [Mandatory] | |
| classes | Data class of each source | list | [Mandatory] | D0–D4 |
| purpose_ok | Use allowed for this purpose | yes/no | [Mandatory] | DG decision, with the basis (consent, contract, policy) |
| quality | Quality findings | long text | [Mandatory] | Completeness, accuracy, duplicates, staleness, with how measured |
| freshness | Freshness needed vs available | text | [Mandatory] | |
| permissions | Permission model | long text | [Mandatory] | How the AI will see only what the requesting person may see |
| lineage | Lineage recorded | yes/no | [Mandatory] | Where each item came from and when it was indexed |
| review_before_index | Content reviewed before indexing | yes/no | [Conditional] | Mandatory for documents AI tools will read (Sitting 7, F4) |
| retention | Retention and deletion | long text | [Mandatory] | Including prompts, outputs and indexes |
| eval_data | Data for evaluation | long text | [Mandatory] | Where the labeled test set will come from and who labels it |
| gaps | Gaps and remediation | long text | [Mandatory] | With owner and date |
| readiness | Readiness | choice (ready / ready with conditions / not ready) | [Mandatory] | |

## Instructions
1. List every source the AI will read, including "just the knowledge base".
2. Test the permission model with two real users of different access levels. Record the result.
3. Measure quality on a sample. Opinions about data quality aren't evidence.
4. Plan the evaluation data now. Labeling takes longer than anyone expects.

## Example (illustrative)
*Larkmere is fictional. Every value is illustrative.*

| Field | Example |
|---|---|
| Use case ID | LM-OPP-07 |
| Data sources | Service cases; order system (status, items, dates); knowledge base (returns, delivery, warranty articles) |
| Owner of each source | Head of Customer Service; Order Platform Manager; Knowledge Manager |
| Data class of each source | D3; D3; D1 |
| Use allowed for this purpose | yes, customer service under existing privacy notice; no training of provider models (contract terms checked) |
| Quality findings | 9% of knowledge articles older than their review date; 14 articles contradict the current returns policy; order status reliable |
| Freshness needed vs available | Order status: live (available via read API); articles: same day (available) |
| Permission model | Retrieval runs as the agent's identity; agents in one region see only their region's orders; tested with two agents from different regions |
| Lineage recorded | yes |
| Content reviewed before indexing | no; 14 contradicting and 41 overdue articles to be fixed first |
| Retention and deletion | Prompts and outputs stored by reference for 90 days; case text stays in the service org under its existing retention |
| Data for evaluation | 600 past cases with sent replies, sampled across case types; two senior agents label acceptability |
| Gaps and remediation | Fix contradicting articles (Knowledge Manager, before the proof starts); add review dates to the index filter |
| Readiness | ready with conditions |
