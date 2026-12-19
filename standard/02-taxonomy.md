---
title: "Definitions and taxonomy"
part: "§6"
order: 2
summary: "The words LIFT uses and the four questions that describe any AI use case: where the AI sits, how much it may do, what data it touches and whether it affects a person, plus the three floors no score can argue past."
---

# Definitions and taxonomy

## 6. Definitions and AI adoption taxonomy

### 6.1 Requirement labels
- **[Mandatory]** must be met. A gap needs a waiver (§27.3).
- **[Recommended]** should be met; a reason is recorded if it isn't.
- **[Optional]** may be used.
- **[Conditional]** is mandatory when its stated condition holds.

### 6.2 Definitions
All terms across the Atlas now live in [one glossary](https://muthu4all.github.io/legend/glossary/).

| Term | Meaning in LIFT |
|---|---|
| **AI adoption** | Deliberate use of AI in an existing application or its lifecycle, with a named owner, a measured baseline, a risk class, a cost ceiling and an off switch that leaves the application working. Use without these is *unmanaged use*. |
| **Use case** | One AI capability applied to one purpose in one or more applications, entered in the register. |
| **Register** | The organization's list of AI use cases with owner, stage, risk class, versions and off switch. |
| **Use-case owner (UCO)** | The business role accountable for a use case's outcomes, usually the business process owner. |
| **Application owner (AO)** | The role accountable for the application the AI is added to. |
| **Legacy path** | The way the application works without the AI. |
| **Off switch** | A control with three positions, off, degrade (suggest only) and on, operable without a deployment (§20.5). |
| **Control plane** | The functions that sit between anything that asks and any AI capability or tool: identity, per-call policy, routing, limits, budgets, the off switch and audit events (§15). |
| **Held-out test set** | A labeled set the builders never tuned on, used to decide gates. |
| **Gate** | A decision point between lifecycle stages, G1–G6 (§17). |
| **Lite path** | A lighter route through the lifecycle for use cases that meet six conditions (§17.3). |
| **Cash benefit / converted capacity / released capacity** | The three kinds of benefit (§24.1). |
| **Waiver** | A recorded, time-limited exception to a mandatory rule (§27.3). |

### 6.3 Where the AI sits
**E** engineering, **P** product, **O** operations. One governance model covers all three, with an implementation standard for each (§18–23).

### 6.4 How much it may do: autonomy
| Level | Name | The AI… |
|---|---|---|
| **A0** | Inform | answers questions; produces nothing used directly |
| **A1** | Suggest | proposes; a person decides and does the work |
| **A2** | Draft | produces an artifact a person reviews and approves before it takes effect |
| **A3** | Act, bounded | acts without per-action approval, inside written limits, where every action can be undone |
| **A4** | Act, reviewed after | acts without per-action approval where some actions can't easily be undone; a person reviews afterward |

**LIFT doesn't permit AI to act without written limits.** There is no level above A4. **[Mandatory]** A step up in autonomy is approved at a gate on evidence from the use case's own record.

### 6.5 What data it touches
**D0** public · **D1** internal · **D2** confidential, including source code and security configuration · **D3** personal or regulated · **D4** special-category or highly sensitive (health, biometrics, financial credentials, data about children).

### 6.6 Whether it affects a person
- **N0:** affects no individual directly.
- **N1:** prioritizes or informs work about a person; a person makes every decision.
- **N2:** contributes to an outcome for a person, even if a person signs it off. N2 requires a named human decision-maker and a route to contest. **[Mandatory]**

### 6.7 Floors
These set a minimum risk class whatever the scoring says (§20.2). **[Mandatory]**
1. A3 or A4 with D3 or D4 → at least **High**.
2. N2 → at least **High**.
3. A4 in production on a system of record → **Critical**, unless every action is reversible within the normal correction window.

*Why: [Sitting 4](../board/04-what-adoption-means.md).*
