---
title: "Sitting 10: what AI really costs and returns"
part: I
order: 10
summary: "One economics model for every AI use case: the full cost of ownership, the benefits that count as money and the ones that don't, nine formulas, a before-and-after method, the cases where AI adds cost, and the conditions under which a project shouldn't use AI at all."
---

# Sitting 10: what AI really costs and returns

> **About this record.** The LIFT board is a *simulated* panel of constructed professional roles. This record is a structured argument, not the minutes of a real meeting. Every number in the examples is illustrative.

**Quorum check.** 17 voting members present. FinOps attended as a specialist (its trigger applies). DATA and SRE advised. AUD observed.

## 1. The argument FIN started

**FIN** opened with a complaint the board had heard in Sitting 2:

> Every AI proposal I see says it "saves 30% of developer time". Then the budget doesn't change, nobody leaves, nothing ships faster, and the invoice from the model provider is new. Time saved isn't money saved. I want a model that says which is which.

- **CTO** pushed back: "Capacity matters even when it isn't cash. If my team clears a backlog that's blocked two releases, that's real value."
- **FIN:** "Agreed. So report it as capacity, and say what it was used for. Just don't add it to the savings line."
- **PPL** raised a different worry: "If 'converting capacity to cash' means cutting jobs, say so openly. Don't hide it inside a formula."
- **BPO** pointed out that some benefits aren't hours at all. A shorter claim cycle means customers get paid sooner and complain less.

**Decision I1** *(17–0)*: LIFT reports **three kinds of benefit, never added together**:

| Kind | What it is | How it's counted | Example (illustrative) |
|---|---|---|---|
| **Cash benefit** | Money that leaves or enters the books differently | In net savings and ROI | A contractor budget not renewed; a license retired; fewer refunds paid |
| **Converted capacity** | Hours released *and* redeployed to named work with evidence | In net savings and ROI, at the loaded rate, only for the hours shown to be redeployed | 300 test hours a quarter moved to a named regulatory project that would otherwise have needed a hire |
| **Released capacity** | Hours released with no evidence of what they became | Reported separately, **never** in net savings or ROI | "Developers spend about 15% less time on boilerplate" |

How capacity is converted is a management decision, and it's stated in the business case. Where conversion means fewer roles, the case says so plainly, and PPL reviews it before G2.

## 2. The full cost of ownership

The board split the prompt's eighteen cost items into three groups, so nobody can claim the cost of a pilot as the cost of running in production.

| Group | Items | Notes |
|---|---|---|
| **One-time** | Data preparation; integration; development; initial evaluation sets; security review and threat model; training; change management; migration of existing work | Counted in payback |
| **Running** | Model licensing; API usage and inference; GPU and compute; hosting; storage; monitoring and observability; **human review**; evaluation reruns on change (Sitting 9, H4); governance (register, board time, audits); ongoing maintenance of prompts, tools and indexes; support | Human review is often the largest running cost, and the most often left out |
| **Contingent** | Vendor dependency (price changes, deprecations); migration and exit costs; cost of AI-related failures (formula 9) | Recorded as a range with a likelihood, reviewed at every G6 |

**FinOps added three rules** *(decision I2, 17–0)*:
1. **Costs are tagged per use case** at the control plane, so inference spend can be traced to a register entry. Untagged spend is reported as a finding. **[Mandatory]** at maturity Level 2 and above.
2. **Shared costs are allocated** by a stated key (calls, tokens, or users) that doesn't change without FIN's approval. **[Mandatory]**
3. **Price assumptions are dated.** Every business case records the provider price list and its date. A price change triggers a recheck at the next G6. **[Mandatory]**

## 3. The benefits

| Benefit named in the prompt | Usually counted as | Measured from |
|---|---|---|
| Reduction in developer hours | Released capacity, unless redeployment is shown | Time tracking or flow metrics, baseline vs after |
| Reduction in bug-fixing effort | Released or converted capacity | Hours per defect; defects reopened |
| Reduction in testing costs | Cash if an external testing budget falls; otherwise capacity | Test budget; test hours per release |
| Reduction in production incidents | Cash (avoided remedies, penalties, overtime) plus capacity | Incident count and severity; cost per incident |
| Reduction in maintenance expenditure | Cash where contracts or licenses change | Formula 7 |
| Reduction in support tickets | Cash if staffing or outsourcing changes; otherwise capacity | Ticket volume and handling time |
| Faster delivery | Neither by itself; value comes from what shipping earlier makes possible | Change lead time (DORA) |
| Improved quality | Reported as quality; cash only through incidents and rework avoided | Change fail rate, escaped defects |
| Increased customer satisfaction | Reported as an outcome, not as money | The organization's own survey or complaint measures |
| Additional revenue | Cash **only where demonstrable**, with a comparison group or a clear causal path | Controlled rollout or A/B test |

## 4. The nine formulas

All amounts are for a stated **period** (usually a quarter) and a stated **use case**. "Loaded rate" means the fully loaded hourly cost of the role, as FIN publishes it.

**1 · Net cost savings**
```
Net savings = (Cash benefit + Converted capacity value) − (Running cost + One-time cost ÷ amortization periods)
```
Released capacity is shown beside it, never inside it.

**2 · Return on investment** (over a stated horizon, at least 12 months for anything above Low risk)
```
ROI = (Total realized benefit − Total cost) ÷ Total cost
```
where realized benefit = cash benefit + converted capacity value, and total cost = one-time + running costs over the horizon.

**3 · Payback period**
```
Payback (months) = One-time cost ÷ (Monthly realized benefit − Monthly running cost)
```
If the denominator is zero or negative, the result is **"no payback"**, not a very large number.

**4 · Cost per successfully completed AI task**
```
Cost per successful task = (Inference + Tool and compute + Human review + Rework) ÷ Tasks accepted
```
A task counts as *accepted* when it passed review without correction, or with a correction under the threshold set at G4. Tasks that were overridden or redone don't count, but their cost stays in the numerator.

**5 · Cost per defect resolved**
```
Cost per defect = (Engineering hours × Loaded rate + AI cost for the work + Test run cost) ÷ Defects resolved and not reopened within the stated window
```

**6 · Cost per release**
```
Cost per release = (People hours across the pipeline × Loaded rate + Pipeline compute + Evaluation runs + AI cost in the pipeline) ÷ Production releases
```

**7 · Maintenance cost per application**
```
Maintenance cost per application (annual) = Support + Fixes + Infrastructure + Licenses + AI running cost attributed to the application
```

**8 · Human intervention cost**
```
Human intervention cost = (Reviews × Average review minutes + Overrides × Average correction minutes + Escalations × Average escalation minutes) ÷ 60 × Loaded rate
```
This is part of the running cost in formula 1. If it rises as the AI is used more, the use case isn't scaling; that's a G6 finding.

**9 · Cost of AI-related failures**
```
Failure cost (actual) = Σ over incidents (Detection + Response + Remediation hours × Loaded rate + Customer remedies + Penalties + Rework)
Failure cost (planning) = Σ over failure modes (Likelihood per period × Impact)
```
The planning version goes into the business case as a contingent cost; the actual version replaces it as incidents happen.

**A worked example (illustrative).** Larkmere, a fictional retailer, uses AI to draft replies to customer cases in its service org. In one quarter:

| Item | Amount |
|---|---|
| One-time cost (integration, evaluation set, training), amortized over 4 quarters | $60,000 → $15,000 a quarter |
| Inference and hosting | $9,000 |
| Human review: 24,000 drafts × 1.5 minutes ÷ 60 × $40 an hour | $24,000 |
| Governance, monitoring, evaluation reruns | $6,000 |
| **Running cost** | **$39,000** |
| Cash benefit: outsourced overflow contract reduced | $55,000 |
| Converted capacity: 400 agent hours moved to the returns backlog, shown in the queue data, × $40 | $16,000 |
| Released capacity, reported only | about 900 hours |

- Net savings = (55,000 + 16,000) − (39,000 + 15,000) = **$17,000** for the quarter.
- Payback = 60,000 ÷ ((71,000 − 39,000) ÷ 3) ≈ **5.6 months**.
- If review took 3 minutes instead of 1.5, human review would be $48,000 and net savings −$7,000. **FIN:** "That's why review minutes go in the pilot measurements, not in the slide deck."

## 5. The before-and-after method

Adopted as the only accepted way to claim a benefit *(decision I3, 17–0)*:

1. **Baseline first.** Measured at stage 2, over at least one full business cycle (a month-end, a release cycle, a seasonal peak where relevant), with the same metric definitions that will be used afterward. **[Mandatory]**
2. **Same scope.** Before and after cover the same work, adjusted for volume. Per-unit metrics (cost per task, per defect, per release) are preferred over totals. **[Mandatory]**
3. **A comparison where possible.** A staggered rollout, a control team or an A/B split. Where none is possible, the case says so and the confidence is marked lower. **[Recommended]**; **[Mandatory]** for revenue claims.
4. **Every cost included.** Governance, review and evaluation costs are part of "after". **[Mandatory]**
5. **Measured three times.** At 30, 90 and 180 days after go-live, because early results are often flattered by attention and later ones by habit. **[Recommended]**
6. **Ranges, not points.** Results are reported with their uncertainty and the sample behind them. **[Mandatory]**
7. **FIN signs the numbers;** the use-case owner doesn't sign their own. **[Mandatory]** for Medium and above.
8. **No borrowing.** Improvements from unrelated changes in the same period (a new process, a new hire, a quieter season) are named and excluded. **[Mandatory]**

## 6. When AI adds cost instead

The board listed the situations it expects to see. Each became a check in the business case (Template 13):

1. **Low volume, high fixed cost.** Governance, evaluation and monitoring cost about the same for 100 tasks as for 100,000.
2. **Review eats the gain.** The output needs so much checking that reviewing takes as long as doing.
3. **Agent loops.** Multi-step agents that call models many times per task can multiply inference cost. Without per-task limits (Sitting 5, control plane), cost grows faster than value.
4. **Rework.** Wrong outputs that get through cost more to fix later than the task would have cost to do right.
5. **Tool sprawl.** Several teams buying overlapping AI tools.
6. **Price and model changes.** A provider raises prices or retires a model, and re-evaluation and migration follow.
7. **Upkeep of the evaluation.** Test sets, graders and indexes need care that nobody budgeted.
8. **The wrong tool.** A rule, a search index or a script would have done the job more cheaply and more reliably (Sitting 4, §5).

## 7. When not to use AI

**Decision I4** *(16–1; SAL against: "This list will be used to kill every idea in committee")*. A project should **not proceed with AI** when any of these holds, and the reason is recorded at G2 or G3:

1. There's **no baseline**, and none can be collected within the discovery window.
2. A **deterministic solution** meets the need at a lower total cost of ownership with acceptable quality.
3. The business case needs cash, but the benefits are **only released capacity**.
4. At the accuracy expected from the proof of concept, **human intervention cost** (formula 8) is equal to or greater than the benefit.
5. The **mandatory controls** for its risk class can't be met at a cost that leaves net savings positive over the horizon, and there's no non-financial reason the board accepts in writing (a safety or legal need, for example).
6. There's **no named owner** for the use case or the application.
7. The **exit cost** is unacceptable: the use case would lock the organization into one provider with no tested way to switch.

**SAL's dissent is recorded.** The board's answer: every "do not proceed" is logged with its reason, and AUD reviews a sample each year to check the list isn't being used to block work that should go ahead.

## 8. Decisions
| ID | Decision | Vote |
|---|---|---|
| I1 | Three kinds of benefit (cash, converted capacity, released capacity), never added together; workforce effects stated openly | 17–0 |
| I2 | Full cost of ownership in three groups; per-use-case cost tags; allocation keys; dated price assumptions | 17–0 |
| I3 | Before-and-after method in eight rules; FIN signs the numbers | 17–0 |
| I4 | Seven conditions under which a project doesn't proceed with AI | 16–1 (SAL against; AUD to review a sample each year) |
| I5 | The nine formulas as the common model, with the calculator and Template 13 as their tools | 17–0 |

The [ROI calculator](../../calculator/) runs these formulas in the browser with the Larkmere numbers as a starting point.
