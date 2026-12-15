---
title: "Template 9: AI pilot approval checklist"
part: K
order: 9
stage: "Gate G3 · before Stage 7 · Pilot"
owner: "UCO"
summary: "What must be true before real users touch an AI feature: a bounded pilot group, success and stop conditions written in advance, people trained, the off switch tested, and the legacy path untouched."
---

# Template 9: AI pilot approval checklist

## Purpose
To make sure a pilot is a **controlled experiment**, not a soft launch. A pilot has a fixed group, a fixed period, measures agreed in advance and a way to stop.

**Stage:** G3, before stage 7. **Owner:** the use-case owner (UCO). **Approved by:** the G3 approver for the risk class (Sitting 6).

## Fields
| ID | Field | Type | Required | Guidance |
|---|---|---|---|---|
| opp_id | Use case ID | text | [Mandatory] | |
| poc_ref | Proof of concept evaluation | text | [Mandatory] | Reference to Template 8 (or the Lite-path note) |
| pilot_group | Pilot group | long text | [Mandatory] | Who, how many, and how they were chosen |
| comparison | Comparison group | long text | [Recommended] | A similar group working without the AI, for the before-and-after method |
| period | Pilot period | text | [Mandatory] | Long enough to cover one business cycle |
| success | Success criteria for G4 | list | [Mandatory] | With thresholds, recorded now |
| stop | Stop conditions | list | [Mandatory] | What ends the pilot early (Sitting 6, P2) |
| training | Users trained | yes/no | [Mandatory] | Foundation path; Reviewer path where required |
| kill_switch | Off switch tested in the pilot environment | yes/no | [Mandatory] | Date and result |
| legacy_path | Legacy path unchanged and confirmed working | yes/no | [Mandatory] | |
| monitoring | Monitoring in place | list | [Mandatory] | Quality sample, cost, overrides, incidents |
| support | Support during the pilot | long text | [Mandatory] | Who users call, and response times |
| feedback | How users give feedback | text | [Mandatory] | |
| people | People-impact check done | yes/no | [Conditional] | Mandatory if PPL's trigger applies |
| decision | Decision | choice (approve / approve with conditions / reject) | [Mandatory] | |
| approvers | Approved by | list | [Mandatory] | |

## Instructions
1. Choose the pilot group so the results can be compared, not only the most enthusiastic users.
2. Write stop conditions as numbers or events, not feelings.
3. Run the off switch in the pilot environment and record the result before the first user starts.
4. Tell pilot users they're in a pilot, what's measured, and how to stop using it if it gets in their way.

## Example (illustrative)
*Larkmere is fictional. Every value is illustrative.*

| Field | Example |
|---|---|
| Use case ID | LM-OPP-07 |
| Proof of concept evaluation | LM-POC-07 (recommendation: pilot) |
| Pilot group | 25 agents from two teams, chosen by team leads to match the mix of tenure and case types |
| Comparison group | 25 agents from two similar teams, same queues, working as before |
| Pilot period | Six weeks, covering one month-end and one promotion |
| Success criteria for G4 | First reply time down at least 30% against the comparison group; acceptable without major edit at least 70%; reopen rate not worse; review time per draft under 2 minutes |
| Stop conditions | Any disclosure of another customer's data; wrong policy statements above 3% in the weekly sample; agents' satisfaction with the tool below neutral two weeks in a row |
| Users trained | yes, Foundation and Reviewer paths, with a seeded-defect exercise |
| Off switch tested in the pilot environment | yes, 2 April: off and degrade both worked; agents fell back to templates within one minute |
| Legacy path unchanged and confirmed working | yes |
| Monitoring in place | Weekly sample of 100 sent replies; cost per task; edit distance; override and reopen rates |
| Support during the pilot | AI platform on-call in office hours; issues raised in the pilot channel; response within 4 hours |
| How users give feedback | A thumbs-up/down and comment on each draft, plus a weekly 15-minute call |
| People-impact check done | yes, PPL confirmed no change to targets during the pilot |
| Decision | approve with conditions |
| Approved by | Board (two-thirds), conditions: fix the 14 contradicting articles first (Template 7) |
