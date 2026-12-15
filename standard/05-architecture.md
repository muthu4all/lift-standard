---
title: "Reference architecture and integration patterns"
part: "§15–16"
order: 5
summary: "Six layers and three planes, the minimum set for small use cases, a six-step build order that never changes the legacy application, a map of functions to tools most organizations already have, and three ways to plug AI in, with pattern 1 as the default."
---

# Reference architecture and integration patterns

## 15. Reference architecture

<!--fig:architecture-->
```mermaid
flowchart TB
  U[People: engineers, staff, customers] --> L6
  subgraph STACK[ ]
    L6[6 · Human oversight and experience]
    L5[5 · AI control plane: identity, policy, routing, limits, kill switch]
    L4[4 · AI capabilities: models, retrieval, agents, tools, prompts]
    L3[3 · Data and knowledge: sources, indexes with inherited permissions, lineage]
    L2[2 · Integration: APIs, events, replicas, batch, adapters]
    L1[1 · Existing applications and systems of record]
  end
  L6 --> L5 --> L4
  L4 --> L3
  L4 --> L5
  L5 --> L2 --> L1
  L3 --> L2
  U -. the legacy path never needs AI .-> L1
  PA[[A · Security and governance]]
  PB[[B · Lifecycle and evaluation]]
  PC[[C · Observability and economics]]
```

### 15.1 Six layers
| Layer | Purpose | Requirements |
|---|---|---|
| **1 · Existing applications** | Systems of record, unchanged by default | Unchanged unless pattern 3 applies |
| **2 · Integration and connectivity** | The only way AI reaches layer 1 | Existing APIs first **[Mandatory]**; writes only through validated paths **[Mandatory]**; open tool protocols for agents **[Conditional]** on A3+ |
| **3 · Data and knowledge** | What the AI may know | Every index inherits source permissions **[Mandatory]**; lineage recorded **[Mandatory]**; content reviewed before indexing **[Mandatory]** |
| **4 · AI capabilities** | Answers, drafts, scores or actions | Models from the approved catalog with pinned versions **[Mandatory]**; orchestration **[Conditional]** on A3+ or multi-step use |
| **5 · AI control plane** | The single enforcement point | Identity, per-call policy, routing, limits, budgets, off switch per use case, audit events **[Mandatory]** for Medium and above |
| **6 · Human oversight** | Where people check, approve, override and contest | **[Mandatory]** for A2+ and N2; feedback **[Recommended]** for A0–A1 |

### 15.2 Three planes
- **A · Security and governance:** identity, secrets, encryption, data classification, policies, the register, risk classes, a single-owner audit trail, retention. **[Mandatory]**
- **B · Lifecycle and evaluation:** source control for code, prompts, tool definitions, model configurations, permission manifests and evaluation sets; CI/CD with evaluation gates; feature flags; release records. **[Mandatory]** from the first production use case.
- **C · Observability and economics:** usage, latency, errors, quality signals, security events, cost per call, per successful task and per use case, business outcomes. **[Mandatory]** for production use.

### 15.3 Gateway and logging rules
- **A model gateway or equivalent abstraction** is: **[Mandatory]** when more than one model provider is in production use, when D3/D4 data reaches a model, or when any use case acts at A3 or above; **[Recommended]** otherwise once a second production use case exists; **[Optional]** for a single Low-risk use case on an approved tool whose enterprise controls give identity, logging, data rules and an off switch. A platform's own trust layer counts where it meets the same functions, checked feature by feature.
- **Logging.** By default, log metadata, references and hashes. Full prompt and output text is logged only for evaluation datasets with DG approval, for incidents under investigation, or where law or contract requires it. Retention follows the source data's class; personal data in logs is minimized or masked; logs stay retrievable for legal hold within their retention. **[Mandatory]**

### 15.4 Minimum viable set and build order
For a Low-risk use case on an approved tool, six things suffice: organizational sign-in; data rules allowing the classes touched; usage and cost visible; switch-off per team without side effects; a register entry; no writes to a system of record. **[Mandatory]** on the Lite path.

| Step | Build | Unlocks |
|---|---|---|
| 1 | Register, approved tools list, data rules, identity on approved tools | Level 1; Lite-path use cases |
| 2 | Source control for prompts and evaluation sets; a basic evaluation harness; usage and cost dashboards | The first measured use case (Level 2) |
| 3 | Control plane functions; off switch per use case; audit events | P and O use cases at A0–A2 |
| 4 | Retrieval with inherited permissions; lineage | Knowledge use cases on internal data |
| 5 | Permission manifests, short-lived credentials, second-key approvals, R2 runbooks | A3 use cases; operations at R2 |
| 6 | Shared evaluation suites, automatic re-evaluation, portfolio economics | Level 3 and beyond |

No step changes layer 1.

### 15.5 Functions, not products
LIFT never requires a product. Each function can usually be met with what an organization already runs; new tools are needed only when a function can't be met. *(RT8.)*

| Function | Usually met by |
|---|---|
| Identity and on-behalf-of access | The existing identity provider |
| Per-call policy, limits, rate limits | API gateway rules, or a platform's trust layer |
| Budgets and cost tags | Gateway metering plus the cloud or provider billing export |
| Audit events | The existing log pipeline and SIEM |
| Off switch | Feature flags, or a gateway route that can be disabled |
| Evaluation harness | Jobs in the existing CI, with test sets in source control |
| Register | An existing CMDB or service catalog; a spreadsheet at Level 1 |

*Why: [Sitting 5](../board/05-reference-architecture.md).*

## 16. Architecture integration patterns

<!--fig:patterns-->
```mermaid
flowchart LR
  subgraph P1[Pattern 1 · Sidecar]
    A1[Legacy app] -- read only --> S1[AI beside it] --> H1[Person acts in the app]
  end
  subgraph P2[Pattern 2 · APIs and events]
    A2[Legacy app] -- events --> S2[AI in the workflow] -- validated API --> A2
  end
  subgraph P3[Pattern 3 · Deeper modernization]
    A3[Legacy core] --> N3[New components with AI built in] --> A3
  end
```

| | Pattern 1 · Sidecar | Pattern 2 · APIs and events | Pattern 3 · Deeper modernization |
|---|---|---|---|
| **What** | AI beside the application reads and helps a person, who acts in the normal screens | AI takes part in the workflow and writes back through validated APIs behind flags | Parts are rebuilt incrementally with AI designed in |
| **Advantages** | No legacy change; fastest; easy to switch off | Real automation; business rules still validate writes | Removes limits that truly block value |
| **Disadvantages** | Value capped at helping people | Needs usable APIs or events; errors reach the system of record, validated | Highest cost and risk; dual running |
| **Security** | Read-only, scoped; injection can mislead only the person | Scoped short-lived service identities; per-call tool checks; second key for high impact; idempotency | New surface during dual running; migration exposure |
| **Migration** | Start here | Read-only first, then one write path at a time behind a flag with a shadow period | Characterization tests first, one capability at a time, old path kept until proven |

**Choosing a pattern:** **[Mandatory]**
1. Default to **pattern 1**.
2. **Pattern 2** needs a measured result from pattern 1 or a strong baseline case, a validated write path, and its class's controls in place. A team may start at pattern 2 when a pattern-1 phase adds nothing, for example when events already exist and the action is A1.
3. **Pattern 3** needs an assessment showing the legacy constraint is the bottleneck, a like-for-like comparison with keep-and-maintain, and board approval at stage 5 as a High-risk item.

*Dissent: SAL holds that pattern 1 first delays seller-facing automation.*
