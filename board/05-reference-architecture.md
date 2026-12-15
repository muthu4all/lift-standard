---
title: "Sitting 5: the reference architecture"
part: D
order: 5
summary: "The seven-layer draft, attacked from every side. What was missing, what overlapped, what was over-built. The improved architecture of six layers and three planes, the three ways to plug AI into an existing system, and how to move between them without a rewrite."
---

# Sitting 5: the reference architecture

> **About this record.** The LIFT board is a *simulated* panel of constructed professional roles. This record is a structured argument, not the minutes of a real meeting.

**Quorum check.** 17 voting members present (12 business and governance, 5 engineering core). Technical quorum met: EA, APPSEC, PLAT and AIA present. Specialists INT, DATA and SRE attended, because their triggers apply to the architecture as a whole. AUD observed.

## 1. The rule the architecture must keep

EA opened with the constraints from earlier sittings, which the architecture has to honor:
1. **No dependency on one AI provider, cloud, language or database** (Sitting 2, Q8).
2. **The existing application keeps working when AI is switched off** (Sitting 2, §3.1 principle 5).
3. **No direct changes to production databases or core logic** without a documented justification and the normal change process (the prompt's own rule, adopted).
4. **Incremental adoption:** any layer can start small and grow, and none needs replacing the application.

## 2. The draft, attacked

EA presented the seven draft layers:
1. existing applications;
2. integration and connectivity;
3. AI enablement;
4. enterprise data and knowledge;
5. security and governance;
6. lifecycle and engineering;
7. observability and economics.

CH then asked each member to find one thing wrong with them.

### 2.1 Missing layers
- **HF (advisor) and BPO:** there's no place for **people**. Review screens, approval steps, override buttons, the way a customer contests an AI decision, the feedback a user gives: these are where most controls live (Sitting 3, E8), and the draft hides them inside "security and governance".
- **APPSEC:** there's no single **enforcement point**. "Policy enforcement" sits in layer 5 and "tool execution" in layer 3, so in the draft nobody actually stands between an agent and the tool it calls. Something must check each call: who is asking, for whom, with which permission, within which limit.
- **QA and AIA:** **evaluation** is missing as a first-class concern. Test sets, evaluation suites and their results decide whether anything ships, and evaluation needs a home that outlives any one model.

### 2.2 Overlapping responsibilities
| Overlap | Resolution |
|---|---|
| Audit trails appear in layer 5 (governance) and layer 7 (observability) | **One owner:** the audit trail belongs to governance. Observability feeds it but doesn't define it. *(DG, AUD)* |
| Prompt management sits in layer 3, versioning in layer 6 | Prompts, tool definitions and evaluation sets are **source-controlled artifacts** (lifecycle). The runtime only reads released versions. *(PLAT)* |
| Retrieval indexes appear in both layer 3 (vector databases) and layer 4 (knowledge) | An index is **data**. It lives in the data and knowledge layer and inherits the access rules of the documents it came from. *(DATA, DG)* |
| Model routing (layer 3) and cost control (layer 7) | Routing is enforced at the enforcement point, while cost is measured and budgeted in observability and economics. *(FIN, PLAT)* |

### 2.3 Unnecessary complexity
- **CTO:** vector databases, agent orchestration, model routing and fine-tuning appear in the draft as if every use case needs them. Most early use cases need none of them. A team that explains legacy code with an approved assistant needs identity, data rules, logging and an off switch.
- **Decision D1:** every component is labeled **Mandatory**, **Recommended** or **Conditional**, and the architecture states a **minimum viable set** (§3.3). *(17–0)*

### 2.4 Bottlenecks
- **SRE:** a central gateway becomes a single point of failure for every AI feature. That's acceptable only if (a) the legacy path never runs through it, and (b) it fails safely.
  - **Read and suggest** features degrade: the AI feature disappears and the application carries on.
  - **Action-taking** features fail closed: no action without the check.
- **FIN:** a central team that must approve every new model or tool becomes a queue. The answer is pre-approved patterns and catalog entries (Part J), not a bigger team.

### 2.5 Security weaknesses
**APPSEC** listed five:
1. **Retrieval that bypasses source permissions.** A user asks the assistant and gets content from a document they couldn't open. *Control:* indexes carry source permissions, and retrieval filters by the asking user's identity, not the service's.
2. **Prompt injection through content the AI reads,** such as tickets, emails, web pages and documents. *Control:* treat all retrieved and user-supplied content as untrusted; tools are permission-checked at the enforcement point whatever the prompt says; high-impact actions need a second key.
3. **Standing credentials for tools.** *Control:* short-lived, scoped credentials issued per call or per session, on behalf of the user where possible.
4. **Output handled as code.** AI output inserted into queries, commands or web pages unchecked. *Control:* validate and encode output like any untrusted input.
5. **Logs that become a second copy of sensitive data.** *Control:* log references and hashes by default; full prompts only where DG approves, with retention limits (resolves U6, below).

These map to the OWASP Top 10 for LLM Applications (2026 edition) and the OWASP Top 10 for Agentic Applications. The full mapping is in the security part of the standard.

### 2.6 Integration challenges
- **INT:** legacy systems rarely have clean APIs. The integration layer must allow, in order of preference:
  1. existing APIs;
  2. events or message queues;
  3. read replicas or reporting copies;
  4. file and batch exchange;
  5. screen-level automation, as a last resort and labeled as fragile.
- **Write-back** goes only through the system of record's own validated paths (its API, its transaction, its business rules), never around them.
- **SF:** on platforms like Salesforce, "the validated path" means the platform's own APIs and automation, respecting its limits and permission model. A permission set widened for an AI integration user is a change that needs approval like any other.

### 2.7 Scalability and vendor dependency
- **AIA:** model choice changes faster than anything else in the stack. Keep provider-specific code behind one interface.
- **The gateway question (U5) was settled here.** A model gateway or equivalent abstraction is:
  - **Mandatory** when any of these holds: more than one model provider is in production use; D3/D4 data reaches a model; any use case acts at A3 or above.
  - **Recommended** otherwise, once a second production use case exists.
  - **Optional** for a single, Low-risk use case on an approved tool, where the tool's enterprise controls give identity, logging, data rules and an off switch.
  *(Decision D2, 16–1; CTO approve with conditions: "equivalent abstraction" includes a platform's own trust layer if it meets the same functions. FIN deferred, asking for its cost to be shown in the economics model first. Answered in Part I.)*
- **Logging (U6) was settled too.** By default, log metadata, references and hashes. Full prompt and output text is logged only:
  - for evaluation datasets with DG approval;
  - for incidents under investigation;
  - where law or contract requires it.

  Retention follows the source data's class, and personal data in logs is minimized or masked. *(Decision D3, 17–0.)*

## 3. The improved architecture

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

Six layers carry a request; three planes cut across all of them.

### 3.1 The six layers

| Layer | Purpose | Components | Labels |
|---|---|---|---|
| **1 · Existing applications** | The systems of record. Unchanged by default. | Monoliths, microservices, ERP, CRM (including Salesforce), mainframe, custom applications, their databases and workflows | Unchanged by LIFT unless pattern 3 applies |
| **2 · Integration and connectivity** | The only way AI reaches layer 1 | APIs (REST, GraphQL, SOAP), events and brokers, read replicas and reporting copies, batch and file exchange, adapters, existing workflow engines, open tool protocols for agents | Existing APIs **Mandatory** as first choice; write-back through validated paths **Mandatory**; screen automation **Conditional** (last resort, labeled fragile) |
| **3 · Data and knowledge** | What the AI may know, with permissions and lineage intact | Documentation, source code, schemas, API docs, runbooks, incident history, requirements, business rules, test cases; indexes built from them; lineage records | Source permissions inherited by every index **Mandatory**; vector stores **Conditional** on retrieval use cases; lineage **Mandatory** for D3/D4 |
| **4 · AI capabilities** | Producing answers, drafts, scores or actions | Hosted or self-hosted models (generative and predictive); retrieval; agent orchestration; tool definitions; context assembly; versioned prompts | Models **Mandatory** to be from the approved catalog; orchestration **Conditional** on A3+ or multi-step use cases; fine-tuning **Conditional**, needing AIA and DG approval |
| **5 · AI control plane** | The single enforcement point between anything that asks and any AI capability or tool | Authentication and authorization; policy checks per call (data class, tool permission, autonomy level, limits); model routing; quotas and budgets; rate limits; kill switch per use case; audit events | Functions **Mandatory** for every production use case; a dedicated gateway product follows decision D2 |
| **6 · Human oversight and experience** | Where people see, check, approve, override and contest | Review and approval screens; confidence and source display; override and undo; feedback; the contest route for people affected (N2); accessibility | **Mandatory** for A2+ and for N2; **Conditional** (feedback only) for A0–A1 |

### 3.2 The three planes

| Plane | Purpose | Components | Labels |
|---|---|---|---|
| **A · Security and governance** | Who may do what, proven afterward | Identity and access, secrets management, encryption, data classification, policy definitions (enforced in layer 5), the use-case register, risk classes, **the audit trail (single owner)**, retention | All **Mandatory**; the register and audit trail from Level 1 of the maturity model |
| **B · Lifecycle and evaluation** | Every AI artifact built, tested and released like code | Source control for code, prompts, tool definitions, model configurations, permission manifests and evaluation sets; CI/CD with evaluation gates; environments; feature flags; release records | Source control and release records **Mandatory**; automated evaluation gates **Mandatory** from stage 9 for P and O use cases |
| **C · Observability and economics** | Knowing whether it works and what it costs | Usage, latency, error rates; quality signals (evaluation drift, user feedback, override rate); security events; cost per call, per successful task and per use case; business outcome metrics | Usage, cost and error monitoring **Mandatory** for production; quality drift **Mandatory** for P and O; business outcomes **Mandatory** from stage 10 |

### 3.3 The minimum viable set
For a **Low-risk** use case on an approved tool (the Lite path), the architecture can be met by the tool's own enterprise controls plus the organization's existing identity and logging, as long as these six hold:
1. Users sign in with organizational identity.
2. Data rules allow the data classes the use case touches.
3. Usage and cost are visible.
4. The feature can be switched off per team without side effects.
5. The use case is in the register.
6. Nothing writes to a system of record.

*(Decision D4, 17–0.)*

### 3.4 Implementing it incrementally
**PLAT's sequence, adopted:**

| Step | What gets built | Unlocks |
|---|---|---|
| 1 | Register, approved tools list, data rules, identity on approved tools | Maturity Level 1, Lite path use cases |
| 2 | Source control for prompts and evaluation sets; a basic evaluation harness; usage and cost dashboards | First measured use case (Level 2) |
| 3 | Control plane functions for production use cases (in a gateway or a platform's trust layer); kill switch per use case; audit events | Product and operations use cases at A0–A2 |
| 4 | Retrieval with inherited permissions; lineage | Knowledge and search use cases on internal data |
| 5 | Tool permission manifests, short-lived credentials, second-key approvals, R2 runbooks | A3 use cases, operations at R2 |
| 6 | Shared evaluation suites, automatic re-evaluation on model change, portfolio economics | Level 3 and beyond |

No step changes layer 1.

## 4. Three ways to plug AI into an existing application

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

### Pattern 1 · Non-invasive sidecar
**The AI sits beside the application, reads from it, and gives its output to a person, who acts through the application's normal screens.** Nothing in the application changes.

| | |
|---|---|
| **Advantages** | No change to the legacy code; fastest to start; easy to switch off; lowest risk; works on systems nobody dares touch |
| **Disadvantages** | No automation of the action itself; value is capped at helping people; can drift out of sync if it reads stale copies; adds a second screen |
| **Use cases** | Code explanation and documentation; incident summaries; knowledge assistants over runbooks; suggested replies; a CRM assistant that drafts notes a seller pastes |
| **Cost** | Lowest build cost; running cost is mostly usage fees and review time; no change to legacy testing |
| **Security** | Read access only: scope it to the use case; the copy it reads must keep source permissions; output goes to a person, so injection risk is limited to misleading that person |
| **Migration** | Start here for most use cases. Move to pattern 2 only when a measured result shows that the person's manual step is the bottleneck and the action is safe to automate at A2–A3 |

### Pattern 2 · AI in the workflow through APIs and events
**The AI takes part in the process.** It listens to events or is called by the application, and it writes back through the application's validated APIs, behind feature flags.

| | |
|---|---|
| **Advantages** | Real automation; the application's business rules still validate every write; can be scoped per event type; reversible by flag |
| **Disadvantages** | Needs usable APIs or events (many legacy systems lack them); more testing; errors reach the system of record, though validated |
| **Use cases** | Classifying and routing inbound documents into work queues; enriching records; drafting and, after approval, posting responses; agent workflows that call several systems |
| **Cost** | Moderate: adapters, testing, the control plane, evaluation in CI/CD; possible API work on the legacy side |
| **Security** | Write access via service identities: scoped per action, short-lived, logged; tools checked at the control plane on every call; second key for high-impact actions; idempotency to prevent duplicate actions |
| **Migration** | Begin read-only (pattern 1) on the same data, then add one write path at a time behind a flag with a shadow period (the AI decides, but people's decisions are what's applied and compared). The Atlas's [Agent Motifs](https://muthu4all.github.io/agent-motifs/) document shadow runs, second keys and fallback ladders. |

### Pattern 3 · Deeper AI-enabled modernization
**Parts of the application are rebuilt, often with AI assistance, and the new components have AI capabilities designed in.** The legacy core is replaced piece by piece, not all at once.

| | |
|---|---|
| **Advantages** | Removes legacy limits where they truly block value; new components are testable and observable by design; AI can be native rather than bolted on |
| **Disadvantages** | Highest cost and risk; long timelines; dual running; behavior-equivalence must be proven; the team must understand the old system deeply |
| **Use cases** | When a survey shows that the application's foundations block required change; when the platform is end-of-life; when patterns 1–2 have proved the value and the legacy constraint is the measured bottleneck |
| **Cost** | Highest: build, migration, dual running, retraining; compare with *keep and maintain* at the same detail (Sitting 2, Q7) |
| **Security** | A new attack surface while old and new run side by side; data migration exposure; the opportunity to remove old security debt |
| **Migration** | Incremental replacement around the old core: characterization tests first, one capability at a time, traffic shifted gradually, the old path kept until the new one is proven. AI assists with understanding, tests and drafts. Proven conversion tools and engineering judgment do the heavy lifting. |

### 4.1 Choosing a pattern
1. **Default to pattern 1.**
2. **Pattern 2** needs: a measured result from pattern 1 or a strong baseline case; a validated write path; a risk class with its controls in place.
3. **Pattern 3** needs: an assessment showing the legacy constraint is the bottleneck; a like-for-like comparison with keep-and-maintain; board approval at stage 5 as a High-risk item.

*(Decision D5, 16–1. CTO approve with conditions: a team may start at pattern 2 when a pattern-1 phase adds nothing, for example when the application already exposes events and the action is A1. SAL dissented: "Pattern 1 first will make sellers wait for automation that the CRM could do today." The board kept the default and allowed CTO's exception.)*

## 5. Decisions
| ID | Decision | Vote |
|---|---|---|
| D1 | Every component labeled Mandatory, Recommended, Optional or Conditional; a minimum viable set stated | 17–0 |
| D2 | When a model gateway or equivalent abstraction is required (resolves U5) | 16–1 (FIN deferred pending the cost model; CTO with conditions) |
| D3 | Logging by references and hashes by default; full text only by exception (resolves U6) | 17–0 |
| D4 | The improved architecture: six layers, three planes, minimum viable set, six-step build order | 17–0 |
| D5 | Three integration patterns, pattern 1 by default, with the rules for moving up | 16–1 (SAL dissent recorded) |
