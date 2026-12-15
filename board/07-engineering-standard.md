---
title: "Sitting 7: AI in engineering"
part: F
order: 7
summary: "How engineers may use AI in requirements, code, review, bug fixing, testing and documentation: what it may do, how far it may go on its own, what a person must check, and what evidence must remain afterward."
---

# Sitting 7: AI in engineering

> **About this record.** The LIFT board is a *simulated* panel of constructed professional roles. This record is a structured argument, not the minutes of a real meeting.

**Quorum check.** All 17 voting members were present. The technical quorum was met. TEST and SFTA attended as advisors; SFTA because Salesforce rules are part of the item. AUD observed.

## 1. The line the board drew first

**DEV** opened with the distinction that the rest of the sitting depends on:

> *Assistance* is AI producing something a person then owns: a suggestion, a draft, an explanation. *Autonomous execution* is AI changing something by itself: merging code, closing a ticket, changing a configuration. In engineering, LIFT allows assistance at A0–A2. It doesn't allow autonomous execution on anything that reaches production.

- **AIA** asked about coding agents that work through a task, edit many files and open a pull request on their own.
- **DEV:** that's still A2. The agent drafts and a person merges. What matters is the *merge*, not how much work happened before it.

**Decision F1** *(17–0)*:
- AI tools and agents may create branches and open pull requests.
- They may **never** merge, approve their own changes, change branch protection, deploy, or change pipeline definitions without a person's approval.
- Branch protection that enforces this is **[Mandatory]** for every repository where AI agents can write.

## 2. Rules for every activity

These rules were adopted as a group (decision F2, 16–1; DEV approved with conditions, see §2.3).

### 2.1 Tools
- Use only tools on the **approved tools list** (Sitting 4, Level 1). **[Mandatory]**
- The tool's terms must exclude training on the organization's code and data, and must state where data is processed and held. **[Mandatory]** for D2 and above. Source code is D2.
- Each tool must be able to be switched off per team. **[Mandatory]**

### 2.2 Context
- A repository may carry a short context file for AI tools. It covers how to build and test, what must not be changed, which secrets exist and where (never the secrets themselves), and the conventions to follow. **[Recommended]**
- One way to write it: the AGENTS.md draft from the Atlas [Load-Bearing scanner](https://muthu4all.github.io/load-bearing/scanner/) and its [Handover Pack](https://muthu4all.github.io/load-bearing/handover/).

### 2.3 Disclosure
- A change that is substantially AI-generated carries a **disclosure flag**: a pull request label or commit trailer. **[Mandatory]**
- **The debate:**
  - **DEV** objected: "A flag becomes a blame label. When something breaks, people will look for the flag."
  - **QA** answered that without the flag, the board can't measure whether AI-assisted changes fail more or less often, which is open question U3 from Sitting 2.
  - **PPL** proposed the compromise, which the board adopted: the flag exists for measurement, and incident reviews are blameless toward the flag. A defect in a flagged change is analyzed like any other. **AUD** checks that this holds.
- DEV approved with that condition. SAL deferred, saying engineering rules should be judged by the engineers who follow them.

### 2.4 Review
- AI-assisted changes go through **the same review standard** as any other change: same reviewers, same checklist, same tests. **[Mandatory]**
- An AI review tool can be a **second reviewer, never the only one**. **[Mandatory]**
- **Review sampling:** each quarter, QA samples approved pull requests. It checks whether the review would have caught a seeded or later-found defect, and whether review time fell sharply after AI adoption. This catches rubber-stamping. **[Recommended]** for Medium risk, **[Mandatory]** for High and above.

### 2.5 Supply chain
- New dependencies proposed by AI are checked against an allow-list or a package review before use. Code assistants are known to suggest packages that don't exist or aren't vetted. **[Mandatory]**
- Static analysis, secret scanning and software composition analysis run on every change. **[Mandatory]**

### 2.6 Secrets and data
- No secrets, credentials or production data are pasted into prompts.
- Secret scanning runs on prompts where the tool allows it. **[Mandatory]**

## 3. The activities

Each table gives, for each task:
- what AI may appropriately do;
- the highest **autonomy** it may have (A0–A4, Sitting 4);
- the **human verification** that is mandatory;
- the **quality checks** that are mandatory;
- the main **risks**;
- the **audit evidence** that must remain afterward.

### 3.1 Requirements and analysis
| Task | Appropriate AI use | Max | Mandatory human check | Quality checks | Main risks | Evidence |
|---|---|---|---|---|---|---|
| Clarifying requirements | Ask questions, spot gaps and ambiguity | A1 | UCO answers the questions | n/a | Invented requirements | Questions and answers kept with the story |
| Writing user stories | Draft stories from notes or workshops | A2 | UCO accepts each story | Template completeness | Plausible stories nobody asked for | Story history shows the approver |
| Traceability | Suggest links from requirements to code and tests | A2 | Reviewer confirms links for regulated items | Coverage report of requirements to tests | False links that hide gaps | Traceability matrix with confirmations |
| Acceptance criteria | Draft testable criteria | A2 | UCO and QA approve | Each criterion testable | Criteria that test the implementation rather than the need | Approved criteria in the story |
| Inconsistency detection | Flag conflicting requirements | A1 | Analyst resolves | n/a | Missed conflicts treated as "none found" | List of flags and resolutions |
| Impact analysis | Suggest affected components | A1 | Developer confirms | Compared with dependency analysis tools | Missed impacts on undocumented code | Impact note in the change record |

### 3.2 Code development
| Task | Appropriate AI use | Max | Mandatory human check | Quality checks | Main risks | Evidence |
|---|---|---|---|---|---|---|
| Generating code | Draft code to a stated design | A2 | Full review before merge | Build, tests, static analysis, secret scan | Plausible but wrong logic; insecure patterns | PR with disclosure flag, reviewer, checks |
| Completing code | Inline suggestions | A2 | The author owns every accepted line | Same as above | Accepting without reading | Same as above |
| Explaining code | Explain what code does | A0 | A knowledge holder confirms before it becomes documentation | n/a | Confident wrong explanations of legacy logic | Confirmation recorded if published |
| Analyzing legacy code | Map call chains, data flows, business rules | A0 | Knowledge holder samples and confirms | Compared with static analysis where available | Missing implicit behavior (batch timing, side effects) | Analysis report with a confirmation note |
| Refactoring | Draft refactors | A2 | Review; behavior preserved | Characterization tests pass before and after | Behavior change disguised as cleanup | Before and after test results |
| Design help | Suggest options and trade-offs | A1 | Architect decides | n/a | Fashionable designs that ignore constraints | Architecture decision record names the decider |
| Dependency analysis | Explain dependencies and upgrade paths | A1 | Developer decides | Software composition analysis | Wrong version or compatibility advice | Upgrade decision in the change record |

### 3.3 Code review
| Task | Appropriate AI use | Max | Mandatory human check | Quality checks | Main risks | Evidence |
|---|---|---|---|---|---|---|
| Code quality | Comment on readability and structure | A1 | Human reviewer decides | Linters | Noise that trains people to ignore comments | Review comments |
| Security issues | Flag likely vulnerabilities | A1 | Human reviewer; APPSEC for High | SAST, SCA, secret scan remain the gate | False sense of security; misses | Scanner results plus review |
| Performance problems | Flag likely hot spots | A1 | Reviewer | Performance tests where they exist | Guesses presented as findings | Review comments |
| Coding standards | Check conventions | A1 | Reviewer | Linters are authoritative | Inconsistent with the linter | Linter results |
| Maintainability | Comment on complexity | A1 | Reviewer | Complexity metrics | Subjective noise | Review comments |
| Regression risk | Summarize what a change could affect | A1 | Reviewer and QA | Impacted tests run | A missed impact becomes "reviewed" | Summary kept with the PR |

### 3.4 Bug fixing
| Task | Appropriate AI use | Max | Mandatory human check | Quality checks | Main risks | Evidence |
|---|---|---|---|---|---|---|
| Classifying errors | Group and label errors | A2 | Spot checks by the team | Agreement rate with human labels | Misrouted critical errors | Labels with confidence; sample checks |
| Log analysis | Summarize and correlate logs | A0 | Engineer confirms the finding | n/a | Sensitive data in prompts (D3) | Log references, not copies (Sitting 5, D3) |
| Root-cause investigation | Suggest causes with evidence | A1 | Engineer confirms the cause | Reproduced where possible | Plausible wrong cause ends the investigation early | Confirmed cause in the incident or defect record |
| Fix suggestions | Propose fixes | A1 | Engineer decides | n/a | Fixing the symptom | Decision in the defect record |
| Generating patches | Draft the patch | A2 | Full review | Regression test that fails before and passes after | Patch passes a test written to fit it | Failing-then-passing test in the PR |
| Generating regression tests | Draft a test for the bug | A2 | Reviewer checks the test against the bug report | The test fails on the unfixed code | A test that can't fail | Test run on old and new code |

### 3.5 Testing
| Task | Appropriate AI use | Max | Mandatory human check | Quality checks | Main risks | Evidence |
|---|---|---|---|---|---|---|
| Unit tests | Draft tests | A2 | Reviewer checks against requirements, not just code (Sitting 4, §5.B) | Mutation score or seeded defects where feasible | Tests that mirror the code's mistakes | Coverage plus mutation or seeded-defect results |
| Integration tests | Draft scenarios and stubs | A2 | QA approves scenarios | Run in CI | Stubs that hide real behavior | Scenario approval |
| API tests | Draft from specifications | A2 | QA | Contract tests | Specs that differ from reality | Spec version recorded |
| Regression tests | Prioritize and draft | A2 | QA owns the suite | Suite runtime and flakiness tracked | Bloat; flaky tests | Suite change history |
| Performance tests | Draft scripts and load profiles | A2 | SRE approves profiles | Baseline comparison | Unrealistic load | Profile and baseline kept |
| Security tests | Draft abuse cases | A2 | APPSEC | Run with security tools | Missed classes of attack | Test catalog |
| Test data | Generate synthetic data | A2 | DG confirms no real personal data | Schema and rule validation | Synthetic data copied from real records | Generation method recorded |
| Coverage analysis | Explain gaps and suggest tests | A1 | QA decides priorities | Coverage tools are authoritative | Chasing numbers over risk | Coverage report |

**TEST's rule, adopted (F3, 17–0):** an AI-generated test counts as **release evidence** only if one of three things is true:
1. it was reviewed against the requirement;
2. it was derived from the requirement separately from the code;
3. it has been shown to fail on a seeded defect.

Until then it runs, but it doesn't count toward a gate.

### 3.6 Documentation
| Task | Appropriate AI use | Max | Mandatory human check | Quality checks | Main risks | Evidence |
|---|---|---|---|---|---|---|
| Code documentation | Draft comments and docs | A2 | Author or reviewer | Docs build | Comments that restate code or are wrong | PR review |
| API documentation | Draft from code and specs | A2 | API owner | Generated reference matches the spec | Docs drift from behavior | Spec version |
| Architecture documentation | Draft from code and decision records | A2 | EA confirms | n/a | Diagrams that show the intended, not the actual, system | Confirmation note |
| Release notes | Draft from merged changes | A2 | Release owner | Every change listed | Omissions; overclaiming | Release record |
| Knowledge base articles | Draft from resolved incidents | A2 | Knowledge owner (OPS duty, Sitting 3 §4) | Article reviewed before AI support tools may read it | Wrong articles poisoning later AI answers | Article review status |
| Operational runbooks | Draft from incidents and procedures | A2 | OPS approves; R2 runbooks also go through change management | Tested in a non-production environment | An untested runbook executed in production | Runbook approval and test record |

**OPS insisted on a rule now kept in the standard (F4, 17–0):** a document that AI support tools will read becomes an *input* to later AI decisions. Knowledge base articles and runbooks are therefore reviewed **before** they're indexed, not after. An unreviewed draft stays out of the index.

## 4. Technology-specific notes
The universal rules above hold everywhere. The board recorded the first platform notes for the technology-specific layer; each platform's project-specific member keeps them current.

### 4.1 Salesforce *(SFTA)*
- AI-generated Apex is subject to the platform's own deployment rules, including its minimum test coverage for production deployment. Coverage alone isn't evidence (F3 applies).
- Generated code must respect governor limits. Bulk-safe patterns are reviewed explicitly, because generated code that works for one record can fail for many.
- Changes to Flows and to metadata generally go through the same source-controlled pipeline as code. Direct changes in production orgs are not allowed for AI tools.
- AI integration users get least-privilege permission sets. Widening one is a permission change (Part H).
- Platform-native AI features are configured under the same register and risk class as any other use case. Their trust controls can count as the control plane where they meet its functions (Sitting 5, D2).

### 4.2 Mainframe and other legacy languages *(Legacy Platform Specialist)*
- Explanation and characterization tests come first. Translation needs behavior-equivalence tests run against the original (Sitting 4, §5.D).
- The knowledge holder confirms explanations of batch timing, file handling and side effects. AI tools tend to miss what isn't in the code.

### 4.3 ERP platforms *(Legacy Platform Specialist)*
- Prefer the vendor's extension points. AI-drafted modifications to the vendor's core objects are treated as High risk, because upgrades will collide with them.

## 5. Decisions
| ID | Decision | Vote |
|---|---|---|
| F1 | AI may open pull requests but never merge, approve, deploy or change pipelines or protection; branch protection mandatory | 17–0 |
| F2 | Rules for every activity: approved tools, context files, disclosure flag (blameless), same review standard, review sampling, supply-chain checks, no secrets in prompts | 16–1 (SAL deferred) |
| F3 | AI-generated tests count as release evidence only when reviewed against the requirement, derived independently, or shown to catch a seeded defect | 17–0 |
| F4 | Documents that AI tools will read are reviewed before indexing | 17–0 |
| F5 | The activity tables above, with the technology notes, as the engineering implementation standard (E) | 17–0 |
