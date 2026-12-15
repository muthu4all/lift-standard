---
title: "Template 6: AI architecture decision record"
part: K
order: 6
stage: "Stage 5 · Design"
owner: "EA"
summary: "A short record of one design decision for an AI use case: the options considered, the integration pattern chosen, how the control plane and the off switch work, and what would make the team change its mind."
---

# Template 6: AI architecture decision record

## Purpose
To record **why** a design was chosen, so the next team, the auditor and the person on call at 3 a.m. can understand it. One record per significant decision; a use case usually has three to five.

**Stage:** 5, Design (reviewed at G3). **Owner:** EA, with the AI architect. **Reviewed by:** APPSEC, OPS and the AO.

## Fields
| ID | Field | Type | Required | Guidance |
|---|---|---|---|---|
| adr_id | Decision ID | text | [Mandatory] | |
| opp_id | Use case ID | text | [Mandatory] | |
| title | Decision | text | [Mandatory] | One line |
| status | Status | choice (proposed / accepted / superseded / rejected) | [Mandatory] | |
| context | Context | long text | [Mandatory] | The forces at play: constraints, risk class, data, volumes |
| options | Options considered | list | [Mandatory] | At least two, including a non-AI option where one is plausible |
| pattern | Integration pattern | choice (1 sidecar / 2 APIs and events / 3 deeper modernization) | [Mandatory] | Sitting 5, D5 |
| decision | Decision and reasons | long text | [Mandatory] | |
| control_plane | How calls pass through the control plane | long text | [Conditional] | Mandatory for Medium and above |
| off_switch | How the off switch works | long text | [Mandatory] | Off, degrade and on; what happens to pending actions |
| model_choice | Model and fallback | text | [Mandatory] | From the approved catalog; pinned versions |
| permissions | Permission manifest summary | long text | [Mandatory] | Tools, actions, limits, identity |
| consequences | Consequences | long text | [Mandatory] | What gets easier, what gets harder, new costs |
| revisit_when | Revisit when | long text | [Mandatory] | The conditions that would reopen the decision |
| approvers | Approved by | list | [Mandatory] | |

## Instructions
1. Write the context so someone new can follow it without the meeting.
2. Always include an option you rejected, and why.
3. The off switch section is never "N/A". If the AI can't be switched off without breaking the workflow, the design isn't finished.
4. When a decision changes, write a new record and mark the old one superseded. Don't edit history.

## Example (illustrative)
*Larkmere is fictional. Every value is illustrative.*

| Field | Example |
|---|---|
| Decision ID | LM-ADR-07-1 |
| Use case ID | LM-OPP-07 |
| Decision | Drafted replies run as a read-only sidecar in the service console |
| Status | accepted |
| Context | High class (Template 5); 24,000 cases a quarter; agents work in the Salesforce service console; the order system has a read API; knowledge articles are reviewed before publishing |
| Options considered | (a) Sidecar panel drafting replies the agent edits; (b) AI writes replies straight into the case and sends after a timer unless stopped; (c) expand static reply templates |
| Integration pattern | 1 sidecar |
| Decision and reasons | (a). Keeps the agent as the sender (A2); no write access to the case or order system; (b) is A3 with D3 and would be High by floor with weaker review; (c) reaches only 12% of cases |
| How calls pass through the control plane | The console panel calls the organization's AI gateway; the gateway checks the agent's identity and permissions, masks payment details, applies per-call limits and logs references |
| How the off switch works | Off: the panel disappears and agents use templates as before. Degrade: suggestions shown as bullet points, no full drafts. No pending actions exist because the AI never sends |
| Model and fallback | Primary and fallback models from the approved catalog, versions pinned; the fallback is evaluated on the same held-out set |
| Permission manifest summary | Read case, read order status, read approved articles; no write tools; runs as the agent's own identity |
| Consequences | Agents keep full control; benefit depends on edit time; a second record is needed if Larkmere later wants auto-send for order-status questions |
| Revisit when | Acceptance without major edit stays above the G4 threshold for two quarters, and the business asks for autonomy above A2 |
| Approved by | Enterprise Architect, AI Architect, AppSec Lead, Service Operations Lead |
