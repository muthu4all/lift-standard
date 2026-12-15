---
title: "Template 5: AI risk assessment"
part: K
order: 5
stage: "Stage 4 · Prioritize, revisited at 5 and every G6"
owner: "SEC + DG"
summary: "The four-step classification from Sitting 8 on one page: base class from impact and likelihood, the modifiers, the floors, then the threats that apply and the controls that become mandatory."
---

# Template 5: AI risk assessment

## Purpose
To give each use case a **risk class** that a different assessor would reach again from the same facts, and to list the controls that class makes mandatory. The class decides the approver at every gate.

**Stage:** 4 (provisional), confirmed at 5, revisited at every G6 and on any material change. **Owner:** SEC and DG jointly. **Confirmed by:** the board for High and Critical.

## Fields
| ID | Field | Type | Required | Guidance |
|---|---|---|---|---|
| opp_id | Use case ID | text | [Mandatory] | |
| worst_outcome | Worst credible outcome | long text | [Mandatory] | If the AI is wrong and nobody catches it |
| impact | Impact | choice (1 Minor / 2 Moderate / 3 Significant / 4 Severe) | [Mandatory] | Sitting 8, R1 |
| likelihood | Likelihood the error gets through | choice (1 Rare / 2 Possible / 3 Likely / 4 Expected) | [Mandatory] | Given the checks that exist today or are designed |
| base_class | Base class | choice (Low / Medium / High / Critical) | [Mandatory] | From the grid |
| mod_data | Modifier · data D3 or D4 | yes/no | [Mandatory] | |
| mod_autonomy | Modifier · autonomy A3 or A4 | yes/no | [Mandatory] | |
| mod_people | Modifier · N1 in pay, access or service levels | yes/no | [Mandatory] | |
| mod_recovery | Modifier · can't be undone in the correction window | yes/no | [Mandatory] | |
| floors | Floors that apply | list | [Mandatory] | "None" is a valid answer |
| final_class | Final class | choice (Low / Medium / High / Critical) | [Mandatory] | |
| legal_regimes | Legal regimes that apply | long text | [Mandatory] | Recorded separately; the class never lowers a legal duty |
| threats | Threats that apply | list | [Mandatory] | With OWASP LLM 2026 or Agentic IDs where they fit |
| controls | Mandatory controls for the class | list | [Mandatory] | From the controls table in Sitting 8, R2 |
| residual | Residual risk and who accepts it | long text | [Mandatory] | |
| assessors | Assessed by | list | [Mandatory] | SEC and DG roles, and the date |

## Instructions
1. Write the worst credible outcome first, in one or two sentences. The rest follows from it.
2. Judge likelihood against the checks that will really exist. "A person reviews every draft" counts only if the review is designed and staffed.
3. Apply each modifier separately and say why.
4. Floors override the result. Write them down even when they don't change it.
5. List legal duties apart from the class. A Low class can still carry a legal duty.

## Example (illustrative)
*Larkmere is fictional. Every value is illustrative.*

| Field | Example |
|---|---|
| Use case ID | LM-OPP-07 drafted first replies |
| Worst credible outcome | A reply promises a refund or delivery date that policy doesn't allow, or reveals another customer's order details, and the agent sends it unchanged |
| Impact | 3 Significant |
| Likelihood the error gets through | 1 Rare (every draft is reviewed and sent by an agent; design and staffing confirmed) |
| Base class | Medium |
| Modifier · data D3 or D4 | yes (customer names, addresses, order history) |
| Modifier · autonomy A3 or A4 | no (A2) |
| Modifier · N1 in pay, access or service levels | no |
| Modifier · can't be undone in the correction window | no |
| Floors that apply | None |
| Final class | High |
| Legal regimes that apply | Privacy law in the countries where Larkmere sells; consumer protection rules on promises made to customers |
| Threats that apply | Prompt injection in the customer's message (LLM01, ASI01); disclosure of another customer's data (LLM02); wrong policy statements (LLM07); over-trust by agents (ASI09) |
| Mandatory controls for the class | Threat model; control plane with per-call policy; held-out evaluation; adversarial testing before G5; tested reviewers; kill switch test; shadow run; quarterly board review |
| Residual risk and who accepts it | A wrong draft sent by an agent who skims; accepted by the Head of Customer Service with a weekly sample of sent replies |
| Assessed by | Security Risk Lead and Data Governance Lead |
