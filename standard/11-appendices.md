---
title: "Appendices"
part: "A–E"
order: 11
summary: "The figures, an implementation checklist, how LIFT relates to NIST, ISO/IEC, OWASP and the EU AI Act, the sources checked with their versions and status, and the red-team change log."
---

# Appendices

## A. Figures
| Figure | Where |
|---|---|
| Board organization | §9 |
| Lifecycle flowchart | §17 |
| Reference architecture | §15 |
| Integration patterns | §16 |
| AI-aware CI/CD pipeline | §21 |
| Maturity model | §11 |
| Prioritization matrix | §14 |
| Risk classification matrix | §20 |
| RACI matrix | §26 |
| Continuous improvement loop | §29 |

Each figure has its Mermaid source in the Markdown files of this repository.

## B. Implementation checklist
1. Executive sponsor named; board or Starter group seated; charter adopted.
2. Amnesty opened; register started.
3. Approved tools list and data rules published.
4. Branch protection stops AI merges, approvals and pipeline edits.
5. First applications through discovery and baseline (Templates 1, 2).
6. Opportunities through the five risk gates, then scored (Templates 3, 4, 5, 13).
7. Architecture decisions recorded with the off switch designed (Template 6).
8. Test and evaluation strategy with thresholds recorded before testing (Template 11).
9. Proof and pilot evaluated (Templates 8, 9); comparison group where possible.
10. Readiness and pipeline checklists passed; OPS accepts (Templates 10, 12).
11. Monitoring, incident procedure and G6 cadence live (Templates 14, 15, 16).
12. First FIN-signed benefit report; cost of running LIFT reported.
13. Quarterly Lite-path audit and waiver report.
14. First annual review against the dissent list.

## C. Relationship to other frameworks
LIFT doesn't certify anyone and isn't a substitute for any of these. It's built to sit beside them.

| Framework | Kind | How LIFT relates |
|---|---|---|
| NIST AI RMF 1.0 (AI 100-1) | Voluntary guidance | Govern → §7–10, §25; Map → §6, §12–14; Measure → §19, §24; Manage → §17, §20–23, §29 |
| NIST AI 600-1 Generative AI Profile | Guidance | Cross-checked against the risk list in §20.1 |
| NIST SP 800-218 SSDF and 800-218A | Guidance | Secure development practices behind §18 and §21 |
| ISO/IEC 42001:2023 | Certifiable management system | LIFT's governance can feed an AI management system; LIFT certifies nothing |
| ISO/IEC 23894:2023 and 42005:2025 | Guidance | Risk process (§20) and impact on people (§6.6) |
| ISO/IEC 27001:2022 (+ Amd 1:2024) | Certifiable | Security controls rely on an existing ISMS where there is one |
| ISO/IEC 5338:2023 and ISO/IEC/IEEE 12207:2026 | Guidance | The lifecycle in §17 |
| ISO/IEC 25010:2023 and 25059:2023 | Guidance | Quality dimensions in §19 |
| OWASP Top 10 for LLM Applications 2026; OWASP Top 10 for Agentic Applications | Community guidance | Risk mapping in §20.1 |
| EU AI Act as amended by Reg. (EU) 2026/1744 | Law where it applies | Recorded in layer 3; never lowered by the risk class (§20.3) |
| DORA software delivery metrics | Guidance | Baseline measures in §12 |
| Salesforce Trust Layer and Well-Architected | Vendor guidance | Salesforce technology layer only |

## D. Sources
The sources were checked on 14 December 2026 against primary or official pages where they could be reached. The table gives each source's version, status and whether it's a requirement or guidance.

| Source | Version and date | Status | Kind | How LIFT uses it |
|---|---|---|---|---|
| NIST AI 100-1, AI Risk Management Framework (AI RMF 1.0) | 1.0, 26 Jan 2023 | Final, current | Voluntary guidance | Govern, Map, Measure and Manage functions mapped to the LIFT stages |
| NIST SP 2400-101 ipd, "Super Intelligence Risk Management Framework (SI RMF 2.0)" | Initial public draft, 9 Dec 2026; comments to 8 Feb 2027 | Draft | Draft guidance; successor to AI RMF 1.0 with the same four functions | Note as a pending revision only; don't cite as a requirement. There's no "AI RMF 1.1". |
| NIST AI 600-1, Generative AI Profile | 26 Jul 2024 | Final | Guidance | Generative AI risk list, cross-checked against the risk template |
| NIST SP 800-218, SSDF 1.1 | 3 Feb 2022 (Rev. 1 / SSDF 1.2 in draft since 17 Dec 2025) | Final | Guidance (US federal suppliers self-attest) | Secure development practices in the engineering standard |
| NIST SP 800-218A, SSDF profile for generative AI and dual-use foundation models | 26 Jul 2024 | Final | Guidance | AI-specific secure development practices |
| ISO/IEC 42001:2023, AI management system | Edition 1, Dec 2023; adopted unchanged as EN ISO/IEC 42001:2026 | Published | Certifiable (certification bodies accredited to ISO/IEC 17021-1 plus ISO/IEC 42006:2025) | LIFT's governance can feed an AI management system; LIFT itself certifies nothing |
| ISO/IEC 23894:2023, AI risk management guidance | Feb 2023 | Published | Guidance | Risk process for the risk assessment |
| ISO/IEC 42005:2025, AI system impact assessment | May 2025 | Published | Guidance | Impact on people, in the risk assessment |
| ISO/IEC 42006:2025, requirements for bodies certifying AI management systems | Jul 2025 | Published | Accreditation of certification bodies | Background only |
| ISO/IEC 27001:2022 + Amd 1:2024 | Oct 2022, amended 2024 | Published | Certifiable | Security controls rely on an existing ISMS where there is one |
| ISO/IEC 27002:2022 | Feb 2022 | Published | Guidance | Control reference |
| ISO/IEC 5338:2023, AI system life cycle processes | Dec 2023 | Published | Guidance | Lifecycle stages |
| ISO/IEC/IEEE 12207:2026, software life cycle processes | Edition 2, 29 Apr 2026 (2017 edition withdrawn) | Published | Guidance | Lifecycle stages; cite 2026, not 2017 |
| ISO/IEC 25010:2023, product quality model | Nov 2023 | Published | Guidance | Quality characteristics |
| ISO/IEC 25059:2023, quality model for AI systems | Jun 2023; edition 2 at final draft since Jul 2026 | Published, revision pending | Guidance | AI quality characteristics; note the pending revision |
| ISO/IEC 22989:2022, AI concepts and terminology | Jul 2022; Amd 1 (generative AI) at final draft | Published | Guidance | Terminology |
| OWASP Top 10 for LLM Applications, 2026 edition | August 2026 | Published | Community guidance | Security risk categories (LLM01–LLM10:2026) |
| OWASP Top 10 for Agentic Applications ("2026") | 9 Dec 2025 | Published | Community guidance | Agent risk categories (ASI01–ASI10) |
| OWASP Agent Control Standard | v0.1 spec, announced Sep 2026 | Early draft | Emerging spec | Mention as emerging only |
| EU AI Act, Regulation (EU) 2024/1689, as amended by Regulation (EU) 2026/1744 (Digital Omnibus on AI) | Omnibus in force 27 Jul 2026 | Law | Legal requirement where it applies | Applies since 2 Aug 2026 for most provisions; Annex III high-risk duties from 2 Dec 2027, Annex I from 2 Aug 2028; prohibitions and AI literacy since 2 Feb 2025; a ninth prohibition since 2 Dec 2026. Dates checked on Commission and Parliament pages, not on EUR-Lex. |
| Salesforce: Einstein Trust Layer; Agentforce on the Agentforce 360 Platform; Salesforce Well-Architected (five pillars: Trust, Reliability, Operational Excellence, Resource and Cost Optimization, Fairness) | Current Dec 2026 | Vendor guidance | Vendor guidance | Salesforce-specific layer only. The data masking in the Trust Layer doesn't apply to agents (Salesforce architecture guide). |
| The TOGAF Standard, 10th Edition | 2022, Corrigendum 1 May 2025 | Current | Guidance | Architecture decision records and governance vocabulary |
| DORA software delivery metrics | dora.dev guide, Jan 2026 | Current | Guidance | Five metrics: change lead time, deployment frequency, failed deployment recovery time, change fail rate, deployment rework rate |

**Not confirmed on a primary source:**
- The CEN approval date of EN ISO/IEC 42001:2026, and whether it's cited as a harmonized standard under the AI Act (secondary sources say it isn't).
- The exact EUR-Lex text of the Omnibus, including any change to the AI literacy duty (Art. 4).
- The year DORA added deployment rework rate.
- The contents of SSDF 1.2.

## E. Red-team change log
The fourteen changes made after the red-team review (RT1–RT14), each with its reason, vote and the section where it landed, are in [Sitting 13](../board/13-red-team.md#4-the-change-log).
