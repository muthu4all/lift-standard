---
title: "Template 13: AI cost and ROI calculator"
part: K
order: 13
stage: "Stage 4 · Prioritize, Stage 7 · Pilot, Stage 10 · Monitor"
owner: "FIN"
summary: "The business case in numbers, using the nine formulas from Sitting 10: full cost of ownership, benefits split into cash, converted capacity and released capacity, payback, the cost-increase checks and the do-not-proceed conditions."
---

# Template 13: AI cost and ROI calculator

## Purpose
To make every business case comparable and honest. Estimated at stage 4, replaced with pilot data at stage 7, and with production data at each G6. FIN signs the numbers; the use-case owner doesn't sign their own (Sitting 10, I3).

**Stage:** 4 (estimate), 7 (pilot), 10 (actuals). **Owner:** FIN, with the UCO. The [ROI calculator](../../calculator/) runs the same formulas in the browser.

## Fields
| ID | Field | Type | Required | Guidance |
|---|---|---|---|---|
| opp_id | Use case ID | text | [Mandatory] | |
| basis | Basis | choice (estimate / pilot / production) | [Mandatory] | |
| period | Period and horizon | text | [Mandatory] | Usually a quarter, over at least 12 months |
| one_time | One-time cost | money | [Mandatory] | Data preparation, integration, development, evaluation sets, security review, training, change management |
| amortization | Amortization periods | number | [Mandatory] | |
| running | Running cost per period | money | [Mandatory] | Including human review, evaluation reruns and governance |
| review_cost | Human intervention cost per period | money | [Mandatory] | Formula 8 |
| contingent | Contingent costs | long text | [Mandatory] | Vendor change, exit, failures (formula 9), as ranges |
| price_date | Provider price list and date | text | [Mandatory] | |
| cash_benefit | Cash benefit per period | money | [Mandatory] | With evidence |
| converted | Converted capacity value per period | money | [Mandatory] | Only hours shown to be redeployed, at the loaded rate |
| released | Released capacity per period | text | [Mandatory] | Hours, reported only |
| net_savings | Net savings per period | money | [Mandatory] | Formula 1 |
| roi | ROI over the horizon | percent | [Mandatory] | Formula 2 |
| payback | Payback period | text | [Mandatory] | Formula 3; "no payback" if benefit doesn't exceed running cost |
| unit_costs | Unit costs | list | [Conditional] | Formulas 4–7, whichever apply |
| sensitivity | Sensitivity | long text | [Mandatory] | The one assumption that would turn the result negative |
| cost_checks | Cost-increase checks | list | [Mandatory] | The eight situations in Sitting 10, §6 |
| do_not_proceed | Do-not-proceed conditions | list | [Mandatory] | The seven in Sitting 10, I4; each "clear" or "applies" |
| signed | Signed by FIN | role | [Mandatory] | |

## Instructions
1. Fill in costs before benefits.
2. Put review minutes from the pilot, not from the vendor's demo, into human intervention cost.
3. Never add released capacity to net savings or ROI.
4. Find the one assumption that flips the result, and say how it will be watched.
5. If any do-not-proceed condition applies, the decision is "do not proceed" unless the board accepts a written non-financial reason.

## Example (illustrative)
*Larkmere is fictional. The numbers match the worked example in Sitting 10 and are illustrative.*

| Field | Example |
|---|---|
| Use case ID | LM-OPP-07 |
| Basis | pilot |
| Period and horizon | One quarter; 12-month horizon |
| One-time cost | $60,000 |
| Amortization periods | 4 |
| Running cost per period | $39,000 |
| Human intervention cost per period | $24,000 (24,000 drafts × 1.5 minutes × $40 an hour) |
| Contingent costs | Provider price rise of 20–50%: $1,800–4,500 a quarter; switching provider: $15,000–25,000 one-time; failures: expected $2,000 a quarter from wrong-policy replies |
| Provider price list and date | Price list dated 1 March |
| Cash benefit per period | $55,000 (overflow contract reduced, signed change to the contract) |
| Converted capacity value per period | $16,000 (400 hours moved to the returns backlog, shown in queue data) |
| Released capacity per period | About 900 hours, reported only |
| Net savings per period | $17,000 |
| ROI over the horizon | 31% (benefit $284,000, cost $216,000) |
| Payback period | 5.6 months |
| Unit costs | Cost per successful task (formula 4): 18,240 of 24,000 drafts accepted; about $1.81 including review, $0.49 excluding it |
| Sensitivity | Review time: at 3 minutes per draft, net savings become −$7,000 a quarter. Watched weekly in the monitoring sample |
| Cost-increase checks | Low volume: clear; review eats the gain: watched; agent loops: n/a (single call); rework: watched; tool sprawl: clear; price change: dated; evaluation upkeep: budgeted; wrong tool: clear (templates reach 12–18%) |
| Do-not-proceed conditions | All seven clear |
| Signed by FIN | Finance Business Partner, Customer Operations |
