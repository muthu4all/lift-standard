---
title: "Governance"
part: "§7–10"
order: 3
summary: "The AI Transformation Board: its charter and decision rights, who sits on it, the engineering core and specialists, the Starter profile for smaller organizations, and the quorum rules that stop decisions being made without the roles that matter."
---

# Governance

## 7. Governance board charter

### 7.1 Purpose and authority
The AI Transformation Board owns LIFT and its use. It decides whether, where and how AI is introduced into existing applications and their lifecycle, on measured evidence, at acceptable cost and risk. It can't approve anything that breaks law, regulation or contract, or overrule the organization's risk appetite; those questions go to the executive sponsor. **[Mandatory]**

### 7.2 Responsibilities
1. Maintain and version the standard. **[Mandatory]**
2. Hold the register. **[Mandatory]**
3. Decide the gates that need the board (§17.2). **[Mandatory]**
4. Delegate Low-risk approvals to a named standing approver within written limits; standing approvals expire after six months unless renewed. **[Recommended]**
5. Publish a decision log after every meeting. **[Mandatory]**
6. Review benefits against baselines and stop use cases that don't deliver. **[Mandatory]**
7. Report twice a year to the executive sponsor: use cases by stage and class, measured benefits, incidents, stopped use cases, waivers, the cost of running LIFT, and open dissent. **[Mandatory]**

### 7.3 Decision rights
| Decision | Who decides |
|---|---|
| Changes to the standard | Board, two-thirds of voting members present |
| Risk class | SEC and DG propose jointly; board confirms High and Critical |
| Gates, Low | Named standing approver |
| Gates, Medium | Board, simple majority of quorum |
| Gates, High | Board, two-thirds of quorum, no open risk hold |
| Gates, Critical | As High, then executive sponsor sign-off |
| Spend beyond a stage's cost ceiling | FIN, then the board if FIN declines |
| Operational acceptance | OPS for the receiving team, **can't be outvoted** |
| Business acceptance | BPO for the process, **can't be outvoted** |
| Emergency suspension | Any of SEC, OPS or the application owner, at once; board review within 5 working days |

### 7.4 Voting and conflict
- Positions: **Approve**, **Approve with conditions**, **Defer pending evidence**, **Reject**. Every position other than Approve states its reason. Conditions count only when written into the decision. **[Mandatory]**
- Disagreements are resolved by stating them precisely, getting evidence with an owner and a date, voting, and escalating to the sponsor only on appetite, budget or law.
- Members declare competing interests at the start of any item they touch.

### 7.5 Meetings and records
- A monthly standing meeting; gate reviews as needed; an emergency session on two members' request within two working days.
- Every decision record holds: ID and date, the quorum check, the item and its class, each member's position and reason, the result, conditions with owners and dates, dissent, and the next review date. Records are kept for the life of the use case plus the retention period. **[Mandatory]**

*Why: [Sitting 1](../board/01-board-and-charter.md).*

## 8. Board composition and responsibilities

### 8.1 Voting members
| Code | Role | Represents |
|---|---|---|
| CH | Chair, Enterprise AI Transformation Leader | Enterprise outcomes and the standard |
| CTO | CIO or CTO representative | Technology strategy and the estate |
| QA | Head of Quality Assurance | Quality and release confidence |
| FIN | Finance and Commercial | Cost, return and contracts |
| SEC | Cybersecurity and Risk | Security, privacy and operational risk |
| DG | Data Governance and Compliance | Data, lineage, regulation |
| OPS | Application Operations and Support | Production support and reliability |
| BPO | Business Process Owner or Product Management | The workflow the application serves |
| PPL | People and Change | Roles, skills and workforce effects (conditional, see §10.2) |
| SF | Salesforce Platform | Salesforce-based applications (conditional) |
| SAL | Sales Leadership | Sales processes and seller tools (conditional) |
| MKT | Marketing Leadership | Customer communication, consent, campaigns (conditional) |
| EA, DEV, AIA, PLAT, APPSEC | Engineering core | See §9 |

### 8.2 Observer
**AUD**, Internal Audit, observes without a vote and audits what the board decides, including the Lite-path sample, waivers, do-not-proceed decisions and the no-usage-metrics rule. **[Mandatory]**

### 8.3 The legacy platform owner
The owner of the application under decision joins as a voting member for that item. Without them, the board can't decide changes to that system. **[Mandatory]**

### 8.4 LIFT Starter
Organizations, or separately run business units, with **no High or Critical use case** may use a **review group of five roles**: BPO, AO, SEC, a combined DG and compliance role, and FIN. It takes the board's decisions for Low and Medium. All mandatory controls, floors and gates apply unchanged. The first High-risk use case brings in the full board for that case. **[Optional]** *(Sitting 13, RT1.)*

## 9. Engineering board structure

| Tier | Roles | Vote | When |
|---|---|---|---|
| **Engineering core** | EA (Enterprise Architect), DEV (Development lead), AIA (AI Architect), PLAT (AI Platform Engineer, covering LLMOps until a split trigger), APPSEC (Application Security) | Yes | Always |
| **Specialists** | DATA, TEST, SRE, INT (integration), HF (human factors), FinOps | Advise | Mandatory by trigger: DATA for retrieval, new pipelines or tuning; TEST when AI-generated tests are gate evidence; SRE from stage 8; INT for new legacy integration or write-back; HF when a user workflow changes, human review is a control, or the feature faces the public; FinOps from stage 7 |
| **Project-specific** | Salesforce Technical Architect, Legacy Platform Specialist, Legacy Knowledge Holder | Advise | For the platform or application under decision |
| **External advisors** | AI red team, legal counsel, independent evaluator, accessibility auditor | Advise | When the skill is missing or independence is needed; the red team is mandatory for Critical |

<!--fig:board-->
```mermaid
flowchart TB
  SP[Executive sponsor] --> CH
  subgraph B[AI Transformation Board]
    CH[Chair]
    subgraph BUS[Business and governance · voting]
      CTO
      QA
      FIN
      SEC
      DG
      OPS
      BPO
      PPL
    end
    subgraph COND[Conditional · voting when affected]
      SF
      SAL
      MKT
      PO[Legacy platform owner]
    end
    subgraph ENG[Engineering core · voting]
      EA
      DEV
      AIA
      PLAT
      APPSEC
    end
  end
  AUD[Internal Audit · observer] -.-> B
  subgraph SPEC[Specialists · advisory, mandatory by trigger]
    DATA
    TEST
    SRE
    INT
    HF
    FINOPS[FinOps]
  end
  subgraph PROJ[Project-specific]
    SFTA
    LPS[Legacy platform specialist]
    LKH[Legacy knowledge holder]
  end
  subgraph EXT[External advisors]
    RT[AI red team]
    LAW[Legal counsel]
    EVAL[Independent evaluator]
    ACC[Accessibility audit]
  end
  SPEC --> B
  PROJ --> B
  EXT --> B
```

**Technical quorum.** Architecture approval, production readiness, deployment and CI/CD controls also need EA and APPSEC; PLAT for anything reaching production; AIA for anything that builds AI into an application or its operations; and every specialist whose trigger applies. **[Mandatory]**

*Why: [Sitting 3](../board/03-engineering-board.md).*

## 10. Quorum and decision-making

### 10.1 The rule
A meeting may decide an item only when **all** of these hold: **[Mandatory]**
1. at least **eight** voting members are present (in the Starter profile, all five roles);
2. every **mandatory role** is present: CH, BPO, QA, SEC, DG, FIN and OPS, plus the legacy platform owner for the item;
3. every **directly affected function** is represented (§10.2).

Named delegates count only if named in advance with the same authority.

### 10.2 Conditional members
SF when the application runs on or materially depends on Salesforce; SAL when a sales process, sales data or seller tool is affected; MKT when customer communication, consent or campaign data is affected; PPL when anyone's role, workload or performance measures change.

### 10.3 Risk holds
SEC and DG may each place a risk hold. It stops the item, names the risk and what would lift it, is reviewed at the next meeting, and is escalated to the sponsor after 30 days. It can't be outvoted, and it can't be indefinite or unexplained.

### 10.4 When a role is missing
| Missing | The board can't |
|---|---|
| CH and no named deputy | hold a valid meeting |
| BPO | approve a use case or process change for that process |
| QA | pass any gate |
| SEC | classify above Low; approve anything touching identity, secrets, external models or tool execution |
| DG | approve use of D2–D4 data or retention rules |
| FIN | approve spend, a business case or a benefit claim |
| OPS | pass readiness (G5) or deployment |
| Legacy platform owner | approve a change to that platform |
| A required conditional member | approve changes within their condition |

### 10.5 Sub-group for High reviews
Periodic G6 reviews of High use cases may be held by a **standing sub-group** of three voting members, one of whom is SEC or DG, and ratified at the next board meeting. **[Optional]** *(RT11.)*
