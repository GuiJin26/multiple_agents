# Requirements Document: Story Transfer Skill

**Project Name:** story-transfer-skill
**Document Version:** 1.2.1
**Date:** 2026-10-24
**Author:** Alice (Product Manager)
**Status:** v1.2.1 patch decisions are final and approved by the tech lead (they are requirements, not options); §11 (v1.2.0) is retained, with its US-RL3/US-RL4 identity clauses reconciled to US-RL10 in this version (see the version-history footnote); pod-team confirmation of the document itself remains pending.

### Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-10-18 | Initial draft: Review / Transfer / Review + Transfer modes, 10 review dimensions, US-R/US-T/US-W stories, NFR-1–12, DQ-1–9 (previously labeled OQ — see §9.2 note). |
| 1.1.0 | 2026-10-24 | **Behavior change (user-approved):** Critical-findings gate blocks transfer (new US-W8); forced-draft opt-in after a gate block (new US-W9); confirmation-before-transfer when the mode was unstated (new US-W10); explicit `review+transfer` proceeds without asking (new US-W11). Amended US-W1, US-W2, US-W5, §6.2.2–§6.2.4, NFR-2, A-6; added NFR-13–NFR-15 (§8.6); DQ-1 and DQ-2 marked resolved. Standalone `review`, standalone `transfer`, Batch review (US-W7), and Gap Closure Check (US-W4) behavior unchanged. |
| 1.2.0 | 2026-10-24 | Release readiness: version alignment, distribution hygiene, collision-safe output naming, auto-detected gap closure, non-interactive path, language precondition, prompt-injection guardrail, eval corpus |
| 1.2.1 | 2026-10-24 | Patch — determinism and self-verification: canonical `Story` header as the single serialization (US-RL10), deterministic previous-report selection (US-RL11), one `Mode` label across all artifacts of a run (US-RL12), reply examples for all five routes (US-RL13), and a pre-reply self-audit (NFR-19). |

> **v1.2.1 identity supersession:** US-RL10 supersedes the identity clauses of US-RL3/4: the canonical `Story` row is the only identity key.

---

## 1. Project Overview & Background

The IT pod team receives requirements from a business team. When a new function or feature needs to be delivered, Business Analysts (BAs) from the business team write user stories in agile language and walk them through with the IT pod so that everyone understands the details.

In practice, however, story quality is inconsistent:

- Stories are written by **different BAs with different backgrounds and writing capabilities**.
- BAs have **limited IT knowledge**, which makes it hard for them to anticipate technical concerns (data, integration, error handling, boundaries).
- As a result, stories are often **too simple and not clear enough** for developers and QA to fully understand, leading to **mis-implementation or wrong testing**.

This project delivers an **opencode skill** (a SKILL.md-based skill, with supporting files if needed) that closes this gap by providing two core capabilities:

1. **Story Review Mode** — Review a BA-written user story from BOTH the Developer's and the QA's perspectives; identify issues and generate actionable improvement suggestions addressed **to the BA**, so the BA realizes the gaps and corrects/supplements the story.
2. **Story Transfer Mode** — Transform the story content into (a) **developer-oriented language** (implementation guidance, technical considerations) and (b) **QA-oriented language** (testable acceptance criteria, test scenario outlines), so developers implement correctly and QA designs test cases easily.

---

## 2. Problem Statement

| # | Problem | Consequence |
|---|---------|-------------|
| P1 | Stories written by BAs lack technical depth (no edge cases, no error handling, no data/integration details) | Developers guess during implementation; rework and mis-implementation |
| P2 | Acceptance criteria are missing, vague, or untestable | QA cannot derive test cases; wrong or incomplete testing |
| P3 | Story quality varies by BA writing capability | Unpredictable backlog quality; walkthrough meetings spend excessive time on clarifying basics |
| P4 | Gaps are discovered late (during development or testing) instead of at story walkthrough time | Rework, delays, defects escaping to production |
| P5 | Developers and QA each interpret the same story independently with no shared, role-specific artifact | Misalignment between implementation and testing |

**Root cause:** BAs are domain experts but not IT experts. There is no systematic, repeatable mechanism to (a) detect gaps in BA-written stories early and (b) translate business intent into role-specific, unambiguous guidance for dev and QA.

---

## 3. Goals & Non-Goals

### 3.1 Goals

- **G1:** Provide a repeatable, systematic **review** of BA-written user stories from both Developer and QA perspectives.
- **G2:** Produce **actionable, BA-friendly improvement suggestions** so BAs can self-correct and supplement their stories.
- **G3:** **Transform** reviewed story content into developer-oriented implementation guidance (technical considerations, edge cases, error handling, boundaries, API/data impacts).
- **G4:** **Transform** reviewed story content into QA-oriented deliverables (Given/When/Then acceptance criteria, positive/negative/boundary test scenario outlines).
- **G5:** Deliver all of the above as an **opencode skill** usable by pod team members with a single invocation, producing structured, shareable Markdown outputs.
- **G6:** Reduce time spent in story walkthrough meetings on basic clarifications; shift gap discovery **before** implementation starts.

### 3.2 Non-Goals

- **NG1:** The skill does **not** replace the BA or write the original user story from scratch.
- **NG2:** The skill does **not** generate code, automated tests, or executable test scripts.
- **NG3:** The skill does **not** integrate directly with Jira/Azure DevOps or other ticketing tools in v1 (input is pasted text or files; integration may be a future enhancement).
- **NG4:** The skill does **not** make final delivery decisions; the pod lead and business team remain the decision makers.
- **NG5:** The skill does **not** review non-functional stories (e.g., pure infrastructure tasks) unless a user story is provided; it is optimized for feature/function stories.

---

## 4. Target Users & Their Needs

| User | Role Description | Key Needs |
|------|------------------|-----------|
| **BA (Business Analyst)** | Writes user stories; domain expert; limited IT knowledge | Receive clear, non-judgmental, business-friendly feedback explaining WHAT is missing and WHY it matters, so they can improve the story themselves |
| **Developer** | Implements the story | Receive unambiguous implementation guidance: business rules, edge cases, error handling, boundary conditions, API/data impacts, and open questions — before coding starts |
| **QA Engineer** | Tests the implementation | Receive testable acceptance criteria (Given/When/Then) and a structured test scenario outline (positive/negative/boundary) that maps directly to test case design |
| **Pod Lead (IT Team Lead)** | Coordinates the pod; runs story walkthroughs with the business team | Quickly assess story quality, get a consolidated gap summary for the walkthrough meeting, and distribute role-specific artifacts to dev and QA |

---

## 5. User Stories & Acceptance Criteria

Priorities: **Must Have (M)**, **Should Have (S)**, **Nice to Have (N)**.

---

### 5.1 Story Review Mode

#### US-R1: Review story from Developer perspective — **Must Have**

> **As a** Developer,
> **I want** the skill to review a BA-written user story from the Developer's perspective,
> **so that** implementation gaps (ambiguity, missing business rules, missing edge cases, missing error handling, missing data/integration details, unbounded scope) are identified before development starts.

**Acceptance Criteria:**
- Given a BA-written user story is provided as input, when Review Mode runs, then the skill produces a **Developer Perspective Review** section that checks the story against the Developer-side review dimensions (see Section 8: Clarity, Completeness, Business Rules, Edge Cases & Boundaries, Error Handling, Data, Integration, NFR, Scope).
- Given the story contains an ambiguous or vague statement (e.g., "the system should be fast" or "handle invalid input appropriately"), when the review runs, then the ambiguity is flagged with the exact quoted text and an explanation of why a developer cannot implement it deterministically.
- Given the story omits a foreseeable edge case (e.g., empty list, max input length, concurrent updates, permission denial), when the review runs, then the omission is flagged with a concrete example of the missing scenario.
- Given the story implies data creation, modification, migration, or an upstream/downstream system interaction that is not specified, when the review runs, then the missing data/integration detail is flagged.
- Each finding includes: **dimension, quoted story evidence, issue description, and severity** (Critical / Major / Minor).
- Given the story is complete and clear on a dimension, then that dimension is marked "OK" (or noted as "no issue found") rather than omitted, so the reviewer knows it was checked.

#### US-R2: Review story from QA perspective — **Must Have**

> **As a** QA Engineer,
> **I want** the skill to review a BA-written user story from the QA's perspective,
> **so that** untestable statements, missing acceptance criteria, and missing negative/boundary scenarios are identified before test design starts.

**Acceptance Criteria:**
- Given a BA-written user story is provided as input, when Review Mode runs, then the skill produces a **QA Perspective Review** section that checks the story against the QA-side review dimensions (see Section 8: Acceptance Criteria quality, Testability, Edge Cases/Boundary coverage, Negative paths, Observability of expected results, Test data needs).
- Given the story has no acceptance criteria at all, when the review runs, then this is flagged as a **Critical** issue.
- Given an acceptance criterion is untestable (subjective, immeasurable, or depends on undefined behavior — e.g., "the page loads quickly" or "validation works correctly"), when the review runs, then it is flagged with the quoted text and an explanation of what measurable condition is missing.
- Given the story only describes the happy path, when the review runs, then missing negative and boundary test scenarios are listed (e.g., invalid input, empty state, maximum values, unauthorized access).
- Each finding includes: **dimension, quoted story evidence, issue description, and severity** (Critical / Major / Minor).
- Given acceptance criteria exist and are testable, then each is validated and confirmed as testable in the output.

#### US-R3: BA-facing improvement suggestions — **Must Have**

> **As a** BA,
> **I want** to receive improvement suggestions written in plain business language and addressed to me,
> **so that** I understand exactly what is missing in my story, why it matters, and how to fix it — without needing IT knowledge.

**Acceptance Criteria:**
- Given Review Mode has produced findings, then the skill generates a **"Suggestions for the BA"** section where every finding is converted into an actionable suggestion.
- Each suggestion follows the pattern: **what is missing/unclear → why it matters (what could go wrong in dev/test if unfixed) → what to add or clarify (with a concrete example phrasing where possible)**.
- Suggestions use **plain business language**: no code, no technical jargon (no terms like "API contract," "race condition," "N+1" without a plain-language explanation in parentheses).
- Suggestions are written in a **constructive, respectful tone** — they must never blame or judge the BA's capability (e.g., avoid "you failed to…"; prefer "consider adding…").
- Given a finding exists in the Developer or QA review, then there must be at least one corresponding BA-facing suggestion — no orphan findings without BA-facing guidance.
- Given multiple findings exist, then suggestions are ordered by severity (Critical first), so the BA knows what to address first.

#### US-R4: Consolidated review summary for Pod Lead — **Should Have**

> **As a** Pod Lead,
> **I want** a consolidated review summary with an overall quality assessment and prioritized gap list,
> **so that** I can run the story walkthrough meeting efficiently and focus the discussion on the most important gaps.

**Acceptance Criteria:**
- Given Review Mode runs, then the output starts with an **Executive Summary** containing: overall story quality rating (e.g., Ready / Ready with minor gaps / Not ready), issue counts by severity, and the top 3–5 gaps to discuss with the BA.
- Given both perspectives are reviewed, then the summary clearly separates Developer-perspective gaps from QA-perspective gaps, and highlights gaps that appear in both.
- The summary is short enough to be read in under 2 minutes.

---

### 5.2 Story Transfer Mode

#### US-T1: Transfer to Developer-oriented language — **Must Have**

> **As a** Developer,
> **I want** the story content transformed into developer-oriented implementation guidance,
> **so that** I can implement the story correctly without guessing at business rules, edge cases, error handling, or data/integration behavior.

**Acceptance Criteria:**
- Given a user story is provided as input, when Transfer Mode runs, then the skill produces a **Developer Specification** document containing at minimum:
  - **Restated objective**: a concise, unambiguous statement of what is being built and why.
  - **Functional requirements**: business rules extracted and stated as discrete, numbered, testable statements.
  - **Edge cases & boundary conditions**: a list of edge/boundary scenarios derived from the story, each with expected behavior stated or explicitly marked as "needs BA confirmation."
  - **Error handling expectations**: expected system behavior for invalid input, failed operations, and unauthorized access, stated or marked as "needs BA confirmation."
  - **Data considerations**: entities/fields created or changed, validation rules, data volume considerations, and data migration/privacy concerns where inferable — flagged as assumptions where not stated in the story.
  - **Integration considerations**: upstream/downstream systems, API impacts, and contract changes where inferable — flagged as assumptions where not stated.
  - **Open questions & assumptions**: every inferred item must be listed here so the developer knows what was NOT in the original story.
- Given the original story is ambiguous on a point, then the transfer must NOT silently resolve the ambiguity; it must state the assumption made and list it under Open Questions & Assumptions.
- Every requirement statement in the Developer Specification must be traceable to the original story (content that came from the story) or explicitly marked as an assumption/inference.

#### US-T2: Transfer to QA-oriented language — **Must Have**

> **As a** QA Engineer,
> **I want** the story content transformed into testable acceptance criteria (Given/When/Then) and a test scenario outline,
> **so that** I can design test cases quickly and completely.

**Acceptance Criteria:**
- Given a user story is provided as input, when Transfer Mode runs, then the skill produces a **QA Test Specification** document containing at minimum:
  - **Acceptance criteria in Given/When/Then format**: one criterion per user-visible behavior, each with concrete preconditions, triggers, and measurable expected outcomes.
  - **Test scenario outline**: a table or structured list of scenarios categorized as **Positive** (happy paths), **Negative** (invalid input, error paths, unauthorized access), and **Boundary** (limits, thresholds, empty/zero/max states).
  - **Test data considerations**: notable data setups the scenarios require, where inferable.
  - **Open questions**: any behavior that cannot be turned into a deterministic expected outcome, listed for BA confirmation.
- Given the original story lacks acceptance criteria, then the skill derives draft Given/When/Then criteria from the story description, clearly marked as **draft — requires BA confirmation**.
- Given the original story has acceptance criteria, then each is refined into Given/When/Then form; criteria that cannot be made testable without more information are flagged rather than dropped.
- Each test scenario must include: scenario name, category (positive/negative/boundary), precondition, steps/trigger, and expected result.

#### US-T3: Combined transfer run — **Must Have**

> **As a** Pod Lead,
> **I want** both the Developer Specification and the QA Test Specification generated from a single run,
> **so that** I can distribute role-specific artifacts to the whole pod at once, guaranteed to be derived from the same story baseline.

**Acceptance Criteria:**
- Given Transfer Mode runs on one story, then both specifications are produced and are mutually consistent (no contradictory statements between the dev and QA views of the same behavior).
- Both specifications share the same numbered set of functional requirements so dev and QA can reference the same requirement IDs during walkthrough and defect discussions.

---

### 5.3 Workflow & Orchestration Stories

#### US-W1: Mode selection via invocation — **Must Have**

> **As a** pod team member,
> **I want** to invoke the skill with a clearly selected mode (Review / Transfer / Review + Transfer),
> **so that** I get exactly the output I need for the current stage of the workflow.

**Acceptance Criteria:**
- Given the user invokes the skill with a story, then the skill supports three modes: **Review only**, **Transfer only**, and **Review + Transfer** (full pipeline).
- Given no mode is explicitly specified, then the skill applies the documented default of **Review + Transfer**, states the mode used in every output header, and applies the v1.1.0 gating behavior: the Critical gate (US-W8) and the pre-transfer confirmation question (US-W10).
- The output document clearly labels which mode produced it.

#### US-W2: Unresolved review findings carried into transfer outputs — **Should Have**

> **As a** Pod Lead,
> **I want** any transfer outputs that are generated while review findings are still open to carry those findings visibly,
> **so that** the team never treats a transfer artifact as final when the underlying story still has unresolved gaps.

**Acceptance Criteria:**
- Given transfer outputs are generated while Critical findings remain open (possible only via the forced-draft opt-in, US-W9), then the Developer Specification and QA Test Specification each carry a prominent **"Story not yet ready — open Critical gaps"** warning at the top, listing the Critical findings.
- Given transfer outputs are generated while Critical findings remain open, then affected requirement/test sections are marked with "based on incomplete story input — pending BA clarification" rather than being omitted.
- Given transfer outputs are generated with only Major/Minor findings open, then those findings are summarized in an appendix of each output for awareness — Major/Minor findings never block the transfer step (the gate criterion is Critical-only, NFR-13).
- Given transfer-only mode (no review ran in the run), then the specs' headers state that the story was not reviewed, and no review-derived warnings or appendices are added.

#### US-W3: Flexible story input — **Must Have**

> **As a** pod team member,
> **I want** to provide the user story as a file path or as pasted text, and optionally add context (existing system behavior, related stories, known constraints),
> **so that** the skill works with how stories are actually shared in our workflow today.

**Acceptance Criteria:**
- Given the user provides a story as a file path, then the skill reads and parses the story from that file.
- Given the user pastes story text directly, then the skill processes the pasted text.
- Given the story text is malformed or too short to be a story (e.g., only a title, or fewer than one full sentence of description), then the skill reports a clear input error and does not produce a fabricated review.
- Given the user supplies optional context, then the review and transfer must take that context into account and must not flag as "missing" things the context already answers.

#### US-W4: Re-review cycle support — **Should Have**

> **As a** BA,
> **I want** to re-run Review Mode on my updated story and see whether previous gaps are resolved,
> **so that** I can confirm my corrections are sufficient before the walkthrough.

**Acceptance Criteria:**
- Given a previously reviewed story is updated and re-submitted for review, then the skill produces a fresh review of the updated story.
- Given the user provides the previous review report alongside the updated story, then the new review includes a **Gap Closure Check** indicating, for each previous finding, whether it is Resolved / Partially resolved / Not addressed.
- The fresh review may also report **newly introduced** issues caused by the changes.

#### US-W5: File-based, shareable outputs — **Must Have**

> **As a** pod team member,
> **I want** the skill's outputs saved as well-named Markdown files in the project/workspace directory,
> **so that** I can attach them to the ticket, share them in the walkthrough meeting, and reference them later.

**Acceptance Criteria:**
- Given any mode runs, then outputs are saved as Markdown file(s) with clear, predictable names (e.g., `review-report.md`, `dev-spec.md`, `qa-test-spec.md` — exact naming per Section 7).
- Given the full pipeline runs and reaches the transfer step (no Critical gate block, or forced-draft opt-in per US-W9), then a single consolidated output file (or a clearly linked set of files) is produced so nothing is scattered; a gate-blocked run (US-W8) intentionally produces only `review-report.md` until the user opts in.
- Given output files already exist from a previous run, then the skill either overwrites them with the new result or creates versioned files — behavior must be deterministic and stated in the output.
- The skill's chat response stays **minimal** (file paths + short summary), not the full document content.

#### US-W6: Traceability of findings and outputs — **Should Have**

> **As a** Pod Lead,
> **I want** every review finding, suggestion, requirement, and test scenario to be traceable to its origin (original story text or marked assumption),
> **so that** the business team can validate that we didn't invent requirements, and the pod can audit what came from where.

**Acceptance Criteria:**
- Given a review finding exists, then it quotes or references the specific story text (or explicitly notes "absent from story").
- Given a transferred requirement or test scenario was inferred rather than stated in the story, then it carries an explicit marker (e.g., `[assumption]`) and appears in the Open Questions & Assumptions list.

#### US-W7: Batch review of multiple stories — **Nice to Have**

> **As a** Pod Lead,
> **I want** to run Review Mode over a set of stories (e.g., a whole epic or sprint backlog),
> **so that** I can assess backlog readiness at a glance before sprint planning.

**Acceptance Criteria:**
- Given multiple stories are provided (e.g., a directory of files or a multi-story document), then the skill produces a per-story review plus a backlog-level readiness summary table (story, quality rating, Critical/Major/Minor counts).

#### US-W8: Critical-findings gate blocks transfer — **Must Have**

> **As a** Pod Lead,
> **I want** the pipeline to stop after the review — before any spec files are written — whenever the review finds one or more Critical findings,
> **so that** we never generate developer/QA specifications from a story that is known to be fundamentally flawed: specs built on a Critical-flawed story are churn (once the BA revises the story, every FR/EC/TS shifts and the specs must be regenerated anyway), and the mere existence of generated specs creates false confidence that the story is ready.

**Acceptance Criteria:**
- Given a story whose review yields ≥1 Critical finding in `review+transfer` mode (whether explicitly requested or defaulted from an unstated mode), when the pipeline runs, then `review-report.md` is written, `dev-spec.md` and `qa-test-spec.md` are **NOT** written, and the reply lists each Critical finding with an explicit offer to generate draft specs anyway (US-W9).
- Given the gate blocks transfer, then the reply states the reason (open Critical findings), points to `review-report.md` for the full findings and BA-facing suggestions, and names the two ways forward: revise the story and re-run, or explicitly opt in to forced drafts (US-W9).
- Given the review finds only Major and/or Minor findings (zero Critical), then the gate does NOT block; transfer proceeds per US-W10 (unstated mode) or US-W11 (explicit `review+transfer`).
- Given the gate has blocked transfer, then no spec file is written in that run unless the user explicitly opts in — the skill never auto-generates specs past a gate block.
- Given standalone `transfer` mode (no review ran in the run), then no gate applies and the "Not reviewed" header behavior is unchanged.
- Standalone `review` mode, Batch review (US-W7), and the Gap Closure Check (US-W4) are unaffected — they never transfer.

#### US-W9: Forced-draft opt-in after gate block — **Must Have**

> **As a** Pod Lead,
> **I want** the option to have draft dev/QA specs generated even when the Critical gate has blocked transfer,
> **so that** I can get early scaffolding (document structure, shared requirement IDs, a complete open-questions list) to react to while the BA is still revising the story.

**Acceptance Criteria:**
- Given the gate has blocked transfer and the user explicitly opts in (e.g., confirms "generate draft specs anyway"), when the transfer runs, then `dev-spec.md` and `qa-test-spec.md` are written with the full draft-marker machinery: inferred content marked `[assumption: OQ-n]` and listed in Open Questions & Assumptions; derived acceptance criteria marked "draft — requires BA confirmation"; affected requirement/test sections marked "based on incomplete story input — pending BA clarification"; and the prominent **"Story not yet ready — open Critical gaps"** warning block at the top of each spec listing the Critical findings (NFR-14).
- Given forced-draft specs are generated, then each spec's header clearly identifies it as a draft produced despite open Critical findings, so it cannot be mistaken for a final artifact.
- Given the gate has blocked transfer and the user declines or does not respond to the opt-in offer, then no spec files are written in that run; only `review-report.md` exists from that run.
- Given the user opted in and the BA later revises the story, then the revised story is handled by a fresh pipeline run (re-review, then gate/confirmation as applicable) — forced-draft specs are regenerated from the new baseline, never patched in place.
- The opt-in must be an explicit user response to the gate offer; it is never assumed, inferred from context, or carried over from a previous run.

#### US-W10: Confirmation before transfer when mode was unstated — **Must Have**

> **As a** pod team member,
> **I want** the skill to ask me to confirm before it writes dev/QA spec files when I invoked it without specifying a mode,
> **so that** I get an explicit decision point before files are created or overwritten in my workspace, instead of transfer happening silently by default.

**Acceptance Criteria:**
- Given the mode was unstated (defaulted to `review+transfer`) and the review yields zero Critical findings, when the review completes, then `review-report.md` is written, the reply reports the review verdict (quality rating and issue counts), and the skill asks whether to generate `dev-spec.md` + `qa-test-spec.md` now; the spec files are NOT written until the user confirms.
- Given the user confirms, then the transfer step runs and both spec files are written in the same conversation, with Major/Minor findings summarized in an appendix per US-W2.
- Given the user declines or does not respond, then only `review-report.md` exists from that run; no spec files are written.
- Given the mode was unstated and the review yields ≥1 Critical finding, then US-W8 applies instead: the gate offer ("generate draft specs anyway?") is the question presented — the plain confirmation question and the gate offer never both appear.
- Given the user explicitly specified a mode, then this confirmation step does not apply (see US-W11 for explicit `review+transfer`; US-W1 for standalone modes).

#### US-W11: Explicit `review+transfer` proceeds without asking — **Must Have**

> **As a** pod team member,
> **I want** the full pipeline to run end-to-end without interruption when I explicitly request `review+transfer` and the review finds no Critical findings,
> **so that** I get all three artifacts in a single run when I have already decided I want them.

**Acceptance Criteria:**
- Given the user explicitly specifies `review+transfer` and the review yields zero Critical findings, when the pipeline runs, then all three files (`review-report.md`, `dev-spec.md`, `qa-test-spec.md`) are written in one run with no confirmation question in between, and the reply follows the minimal format (file paths + 3–5 bullet summary).
- Given the user explicitly specifies `review+transfer` and the review yields ≥1 Critical finding, then the Critical gate (US-W8) still blocks — an explicit mode bypasses the confirmation question (US-W10) but never the gate.
- Given the user explicitly specifies standalone `review` or standalone `transfer`, then v1.0 behavior is unchanged: review-only never transfers; transfer-only writes specs with the "Not reviewed" header and no gate.

---

## 6. Input / Output Specifications

### 6.1 Input

| Item | Required? | Description |
|------|-----------|-------------|
| **User story** | Yes | The BA-written story: title, description/narrative ("As a… I want… so that…"), and acceptance criteria if any. Provided as a file path or pasted text. May include business rules, mockups references, or notes. |
| **Mode** | No (default: Review + Transfer) | One of: `review`, `transfer`, `review+transfer`. |
| **Context (optional)** | No | Known system behavior, related stories, constraints, glossary, existing functionality — anything that helps the skill avoid false "missing" findings. |
| **Previous review report (optional)** | No | Enables the Gap Closure Check (US-W4). |

### 6.2 Output

#### 6.2.1 Review Mode → `review-report.md`

1. **Header** — story title/ID, date, mode used.
2. **Executive Summary** (US-R4) — quality rating, issue counts by severity and perspective, top gaps to discuss.
3. **Developer Perspective Review** (US-R1) — findings grouped by review dimension; each finding: dimension, quoted evidence, issue description, severity.
4. **QA Perspective Review** (US-R2) — same structure, QA-side dimensions.
5. **Suggestions for the BA** (US-R3) — ordered by severity; each suggestion: what's missing → why it matters → what to add (with example phrasing).
6. **Gap Closure Check** (US-W4, when a previous report is provided) — Resolved / Partially resolved / Not addressed.

#### 6.2.2 Transfer Mode → `dev-spec.md` (Developer Specification)

1. **Header** — story title/ID, date, mode, readiness warning if Critical gaps were found (forced-draft path only — US-W2, US-W9).
2. **Objective** — restated, unambiguous.
3. **Functional Requirements** — numbered, discrete, testable statements (shared requirement IDs with QA spec — US-T3).
4. **Edge Cases & Boundary Conditions** — scenario + expected behavior or "needs BA confirmation."
5. **Error Handling Expectations** — invalid input, failures, unauthorized access.
6. **Data Considerations** — entities/fields, validation, volume, migration, privacy; marked assumptions.
7. **Integration Considerations** — upstream/downstream, API impacts; marked assumptions.
8. **Open Questions & Assumptions** — complete list of all inferred items.

#### 6.2.3 Transfer Mode → `qa-test-spec.md` (QA Test Specification)

1. **Header** — story title/ID, date, mode, readiness warning if Critical gaps were found (forced-draft path only — US-W2, US-W9).
2. **Acceptance Criteria (Given/When/Then)** — one per user-visible behavior; drafts marked "requires BA confirmation" when derived without original criteria.
3. **Test Scenario Outline** — table with columns: Scenario | Category (Positive/Negative/Boundary) | Precondition | Steps/Trigger | Expected Result.
4. **Test Data Considerations** — notable data setups.
5. **Open Questions** — behaviors that cannot be made deterministic without BA input.

#### 6.2.4 Full pipeline (Review + Transfer)

- Produces `review-report.md` + `dev-spec.md` + `qa-test-spec.md` (or one consolidated `story-analysis.md` containing all three sections — **design question DQ-3**).
- **v1.1.0 transfer gating:** ≥1 Critical finding (mode explicit or unstated) → transfer is blocked after `review-report.md` is written; specs are written only on explicit forced-draft opt-in (US-W8, US-W9). No Critical finding + mode unstated → specs are written only after the user confirms (US-W10). No Critical finding + mode explicitly `review+transfer` → all three files in one uninterrupted run (US-W11).
- Chat response is minimal: file paths + 3–5 bullet summary.

---

## 7. Review Dimensions Checklist

> Design-time summary only — authoritative dimension definitions live in references/review-dimensions.md (NFR-18).

The Review Mode MUST evaluate every story against each dimension below. Dimensions are marked with the primary audience most affected.

### 7.1 Clarity & Unambiguity *(Dev + QA)*
- [ ] No vague/subjective terms ("fast," "user-friendly," "appropriately," "etc.")
- [ ] No ambiguous pronouns or undefined terms
- [ ] Every statement has one interpretation only

### 7.2 Completeness *(Dev + QA)*
- [ ] User roles/personas involved are identified
- [ ] The full workflow is described (entry point → outcome), not just a fragment
- [ ] Business rules are stated, not implied
- [ ] In-scope vs. out-of-scope is clear

### 7.3 Acceptance Criteria Quality *(QA)*
- [ ] Acceptance criteria exist
- [ ] Each is specific, measurable, and independently verifiable
- [ ] Criteria cover the main flows, not only the happy path
- [ ] Expected results are observable and defined

### 7.4 Testability *(QA)*
- [ ] Every statement of behavior can be verified by a test
- [ ] Expected outcomes are defined for each trigger/action
- [ ] Success/failure states are distinguishable

### 7.5 Edge Cases & Boundary Conditions *(Dev + QA)*
- [ ] Boundary values considered (min/max, empty, zero, first/last)
- [ ] Concurrent/duplicate submissions considered (where applicable)
- [ ] Unusual but valid usage considered
- [ ] Empty states / no-data states considered

### 7.6 Error Handling & Negative Paths *(Dev + QA)*
- [ ] Invalid input behavior defined
- [ ] Failure behavior defined (what does the user see? what happens to their data?)
- [ ] Unauthorized/permission-denied behavior defined (where applicable)

### 7.7 Non-Functional Requirements *(Dev)*
- [ ] Performance expectations stated where relevant (response time, volume)
- [ ] Security/privacy considerations stated where relevant (PII, access control, audit)
- [ ] Compatibility constraints stated where relevant (browsers, devices, versions)
- [ ] Accessibility requirements stated where relevant

### 7.8 Data Considerations *(Dev)*
- [ ] Data created/read/updated/deleted is identified
- [ ] Data validation rules stated
- [ ] Data volume/growth considered
- [ ] Data migration or historical data handling addressed (where applicable)

### 7.9 Integration Considerations *(Dev)*
- [ ] Upstream/downstream systems identified
- [ ] Interface/API impact described
- [ ] Failure of external dependencies considered
- [ ] Impact on existing functionality identified (regression risk)

### 7.10 Consistency & Scope *(Dev + QA)*
- [ ] No internal contradictions within the story
- [ ] Story is sized appropriately (not an epic in disguise)
- [ ] Dependencies on other stories/systems are declared

**Rule:** Every dimension must appear in the review output with either findings or an explicit "no issue found," so users can trust that the checklist was fully applied (see US-R1/US-R2 acceptance criteria).

---

## 8. Non-Functional Requirements

### 8.1 Output Usability
- **NFR-1 (Structured output):** All outputs use consistent Markdown structure with headings, tables, and severity tags, per Section 6.2 — stable enough that team members know where to look across stories.
- **NFR-2 (Minimal chat response):** The skill's chat reply contains only file paths and a short summary; full content lives in files. When the Critical gate blocks or a confirmation is pending, the reply also lists the blocking findings and/or asks the opt-in/confirmation question (US-W8, US-W10) — still never dumping full document content into chat.
- **NFR-3 (Scannability):** Exec summary readable in < 2 minutes; findings and suggestions ordered by severity.

### 8.2 Language & Tone
- **NFR-4 (BA-facing tone):** All BA-facing suggestions must be in plain business language, constructive, and non-judgmental. Technical terms, when unavoidable, must include a plain-language explanation.
- **NFR-5 (Dev/QA-facing precision):** Dev and QA specifications may use precise technical terminology appropriate to those roles.
- **NFR-6 (Language):** V1 processes and outputs English. (Multilingual support — design question DQ-7.)

### 8.3 Reliability & Consistency
- **NFR-7 (No fabrication):** The skill must never invent requirements; inferred content must be marked as assumption and listed in Open Questions.
- **NFR-8 (Deterministic failure):** Invalid or insufficient input produces a clear error message, never a fabricated review.
- **NFR-9 (Full checklist applied):** All 10 review dimensions are always evaluated and reported, including "no issue found" results.

### 8.4 Traceability
- **NFR-10:** Every finding quotes story evidence or notes its absence; every transferred item is marked as story-sourced or assumption (US-W6).

### 8.5 Skill Delivery
- **NFR-11:** Delivered as an opencode skill: a SKILL.md with clear trigger description and usage instructions, plus supporting files (e.g., dimension checklist reference, output templates) as needed.
- **NFR-12:** Single-invocation usage: a pod member can run any mode without reading long documentation; SKILL.md itself documents invocation and modes.

### 8.6 Workflow Gating & Confirmation (added in v1.1.0)

- **NFR-13 (Critical-only gate):** The transfer gate is triggered exclusively by **Critical** findings. Major and Minor findings never block the transfer step; they continue to be handled via assumption markers and appendix summaries.
- **NFR-14 (Forced-draft safeguards):** Whenever specs are generated while Critical findings remain open (forced-draft opt-in, US-W9), all existing draft safeguards must be present in both specs: inferred content marked `[assumption: OQ-n]` and listed in Open Questions & Assumptions, derived acceptance criteria marked "draft — requires BA confirmation", affected requirement/test sections marked "based on incomplete story input — pending BA clarification", and the "Story not yet ready — open Critical gaps" warning block at the top.
- **NFR-15 (No unauthorized spec writes):** `dev-spec.md` and `qa-test-spec.md` are written only when the transfer step is authorized: (a) explicit `transfer` mode; (b) explicit `review+transfer` mode with zero Critical findings; (c) user confirmation in the unstated-mode default flow (US-W10); or (d) explicit forced-draft opt-in after a Critical gate block (US-W9).

---

## 9. Assumptions & Open Questions

### 9.1 Assumptions (please confirm)

- **A-1:** Input stories are in **English**.
- **A-2:** The skill processes **one story per run** in v1 (batch mode US-W7 is Nice to Have).
- **A-3:** The skill runs inside the **opencode** environment as a SKILL.md-based skill; no external services or APIs are required in v1.
- **A-4:** Output files are written to the **current workspace/project directory**, and the user (not the skill) is responsible for attaching them to the ticket/tool.
- **A-5:** Severity scale is **Critical / Major / Minor**, defined as: Critical = blocks correct implementation or testing; Major = likely causes rework or missed test coverage; Minor = clarity/polish improvement.
- **A-6:** The full-pipeline default (when no mode specified) is **Review + Transfer**, per US-W1; since v1.1.0 the default flow asks the user to confirm before the transfer step runs (US-W10), and the Critical gate (US-W8) applies whether the mode was explicit or defaulted.
- **A-7:** Review is based **only on the story text plus any user-provided context**; the skill has no access to the actual codebase or system documentation in v1.
- **A-8:** The skill is **domain-generic** (works for any business domain), not customized to a specific product line in v1.
- **A-9:** Given/When/Then (Gherkin-style) is the accepted format for acceptance criteria in QA outputs.

### 9.2 Design Questions (DQ) — to be resolved before/during implementation

*Note: DQ items were labeled OQ in the v1.0 draft; references to `OQ-n` (n = 1–9) in earlier documents (review-notes.md, test-report.md) refer to these same items. The `OQ-n` prefix is now reserved exclusively for story-level open questions in generated outputs.*

- **DQ-1 (resolved in v1.1.0):** Should Transfer Mode run on a story with known Critical gaps, or should it refuse and require a re-reviewed story? **Decision:** the Critical gate blocks transfer after the review (US-W8); the user may explicitly opt in to forced drafts, which carry all draft markers and the Critical-gaps warning (US-W9, NFR-14).
- **DQ-2 (resolved in v1.1.0):** Should the default mode be `review+transfer` or `review` only? **Decision:** the default stays `review+transfer`; since v1.1.0 the unstated-mode flow asks for confirmation before the transfer step (US-W10), addressing the overwrite-by-default concern behind this question.
- **DQ-3:** Full pipeline output: **one consolidated file** (`story-analysis.md`) or **three separate files** (`review-report.md`, `dev-spec.md`, `qa-test-spec.md`)? (Assumed: three separate files for easy role-based distribution; confirm team preference.)
- **DQ-4:** Should the skill ask clarifying questions interactively when input is ambiguous, or always process and output Open Questions? (Assumed: process and output Open Questions, to keep runs short.)
- **DQ-5:** Does the team use a **story template** (e.g., a standard Jira story format) the skill should recognize and parse structurally?
- **DQ-6:** Is there an agreed severity definition in the team today, or should this skill's Critical/Major/Minor scale become the pod standard?
- **DQ-7:** Are non-English stories (e.g., Chinese) in scope now or in a later version?
- **DQ-8:** Should review findings be aggregated into team-level metrics over time (e.g., most common gap types per BA/domain) — potentially a v2 feature?
- **DQ-9:** Should the skill support comparing a story against **related existing stories** in the same run (requires the user to supply them as context)?

---

## 10. Priorities Summary

| ID | Story | Priority |
|----|-------|----------|
| US-R1 | Review story from Developer perspective | Must Have |
| US-R2 | Review story from QA perspective | Must Have |
| US-R3 | BA-facing improvement suggestions | Must Have |
| US-R4 | Consolidated review summary for Pod Lead | Should Have |
| US-T1 | Transfer to Developer-oriented language | Must Have |
| US-T2 | Transfer to QA-oriented language | Must Have |
| US-T3 | Combined transfer run (dev + QA consistency) | Must Have |
| US-W1 | Mode selection via invocation | Must Have |
| US-W2 | Unresolved review findings carried into transfer outputs | Should Have |
| US-W3 | Flexible story input (file/paste/context) | Must Have |
| US-W4 | Re-review cycle with Gap Closure Check | Should Have |
| US-W5 | File-based, shareable outputs | Must Have |
| US-W6 | Traceability of findings and outputs | Should Have |
| US-W7 | Batch review of multiple stories | Nice to Have |
| US-W8 | Critical-findings gate blocks transfer | Must Have |
| US-W9 | Forced-draft opt-in after gate block | Must Have |
| US-W10 | Confirmation before transfer (unstated mode) | Must Have |
| US-W11 | Explicit review+transfer proceeds without asking | Must Have |

---

## 11. Release Readiness (v1.2.0)

This section records the release-readiness decisions from the tech-lead review. They are requirements, not options: the decisions below are final, and each is stated so it can be verified. They extend — and never contradict — §5, §6, and §8. Existing story and NFR numbering is unchanged; DQ-7 remains open and is the v1.3 candidate.

Priorities here use **Should Have** and **Could Have**. Section 10 remains the authoritative Must/Should/Nice summary for v1.0–v1.1 stories; this section is the authoritative summary for the US-RL* set.

**Traceability (tech-lead review → requirement):**

| TL item | Requirement |
|---------|-------------|
| TL-1 | US-RL1 |
| TL-2 | US-RL6 |
| TL-3 | US-RL2 |
| TL-5 | US-RL5 |
| TL-6 | US-RL3 |
| TL-7 | US-RL4 |
| TL-9 | US-RL7 |
| TL-10 | US-RL9 |
| TL-12 | US-RL8, NFR-16 |

### 11.1 Release Readiness User Stories

#### US-RL1: Version metadata alignment (TL-1) — **Should Have**

> **As a** pod team member,
> **I want** the shipped skill's declared version to match the version of the requirements it implements,
> **so that** I can tell from the frontmatter alone which behavior set is deployed and whether the release notes apply to it.

**Acceptance Criteria:**
- Given the v1.2.0 release is published, when the shipped `SKILL.md` frontmatter is read, then its `version` field equals the `requirements.md` document version (`1.2.0`).
- Given the v1.2.0 release exists, then the `requirements.md` version-history table contains a `1.2.0` row dated 2026-10-24 describing this release's changes.
- Given the shipped skill declares version 1.2.0, then no behavior in the shipped skill is unreleased relative to that declaration — every rule it states is either part of the 1.2.0 change set or an earlier released version.
- Given any future behavior change is made, then the `SKILL.md` frontmatter version and the `requirements.md` document version are bumped in the same change, so the two never drift apart.

#### US-RL2: Distribution hygiene (TL-3) — **Should Have**

> **As a** pod team member installing or sharing the skill,
> **I want** the distributable skill to contain only what it needs to run,
> **so that** design and process artifacts (requirements, review notes, test reports, eval fixtures) never ship as part of the skill or become an accidental runtime dependency.

**Acceptance Criteria:**
- Given the skill is distributed, then only `SKILL.md`, `references/`, and `samples/` constitute the distributable skill.
- Given the design/process artifacts exist, then `requirements.md`, `review-notes.md`, `test-report.md`, `test-output/`, and the eval corpus live under `dev/` and are not required for the skill to run.
- Given a pod member installs only the distributable skill, then `SKILL.md` contains no runtime dependency on anything under `dev/` — no step, reference, or file path in the shipped skill requires a `dev/` file to execute a mode.
- Given `SKILL.md` contains a design-time reference that pointed at root `requirements.md`, then that reference now names `dev/requirements.md` and states that the design document is kept outside the distributable skill.

#### US-RL3: Collision-safe output naming (TL-6) — **Should Have**

> **As a** pod team member running the skill repeatedly in a shared workspace,
> **I want** the skill to overwrite only its own previous output for the same story and never clobber another story's artifact,
> **so that** parallel or interleaved story runs cannot destroy each other's reports.

> **Identity note — supersession (v1.2.1):** Story identity is defined **solely by US-RL10**: the canonical `Story` row (`"{title} [{ID}]"` when both exist, `"{title}"` when only a title exists, `"{filename stem}"` when neither). The v1.2.0 clauses "the story ID if present, else the normalized title", "the ID is authoritative", and "a title change on the same ID is still the same story" are **superseded by US-RL10 in v1.2.1**; they are quoted here only to record the supersession and are **not live rules**. A difference only in the title or only in the ID is a different story. The `{slug}` below remains a **filename device only** — it is not an identity key and never participates in the overwrite/auto-detect comparison.

**Acceptance Criteria:**
- Given an existing `review-report.md`, `dev-spec.md`, or `qa-test-spec.md` in the output directory whose header `Story` row equals the current story's canonical form (US-RL10), when the skill writes its output, then it overwrites that file and records `Output handling: overwrote previous run's file` in the new header.
- Given an existing output file whose header `Story` row differs from the current story's canonical form (US-RL10) — including a difference only in the title or only in the ID — or whose header `Story` row is missing or unreadable, when the skill writes its output, then it does NOT overwrite that file and instead writes `{name}-{slug}.md` (slug = story ID or a short hyphenated title; a filename device only, not an identity), and states the new filename both in the output header and in the chat reply.
- Given the story input file or any user-supplied context file exists on disk, then the skill never overwrites or modifies it, regardless of name collisions with outputs.
- Given any of the three outputs is written, then the collision decision is deterministic (same input state → same filename → same overwrite decision) and is stated in that output's header.

#### US-RL4: Auto-detected previous review (TL-7) — **Should Have**

> **As a** BA re-running the skill on my revised story,
> **I want** the Gap Closure Check to happen even when I forget to point the skill at my previous report,
> **so that** I always see whether my corrections closed the earlier gaps.

> **Selection note (v1.2.1):** this story defines only *eligibility* (canonical identity per US-RL10) and *precedence* (a user-supplied report wins). When several on-disk candidates are eligible, **US-RL11** adds the deterministic selection order that picks exactly one.

**Acceptance Criteria:**
- Given a `review-report.md` exists in the output directory whose header `Story` row equals the current story's canonical form (US-RL10), when Review Mode runs without a previous report passed as input, then the skill treats that file as the previous report and includes the Gap Closure Check (US-W4). When more than one candidate is eligible, the one selected is determined by US-RL11.
- Given the previous report was auto-detected, then the new report's header records the matched filename with `(auto-detected)` appended, per US-RL11.
- Given a `review-report.md` exists whose header `Story` row does not equal the current story's canonical form (US-RL10) (or is missing or unreadable), then it is NOT used as a previous report — it is a naming collision handled per US-RL3, and no Gap Closure Check is produced from it.
- Given the user explicitly supplies a previous report as input, then that report takes precedence over auto-detection and the header names the supplied file path instead.

#### US-RL5: Non-interactive execution path (TL-5) — **Should Have**

> **As a** pod member scripting or automating the skill,
> **I want** an explicitly stated mode to run without any confirmation prompt,
> **so that** unattended runs never hang waiting for an answer.

**Acceptance Criteria:**
- Given the request explicitly states a mode (`review`, `transfer`, or `review+transfer`), then the skill never asks the confirmation question (US-W10) in that run.
- Given the mode is unstated, then the confirmation step exists only on that unstated-default path, per US-W10.
- Given the skill's documentation is read, then it states that automation must name the mode explicitly, because omitting the mode opts into the interactive default flow.
- Given any mode runs, then the Critical gate (US-W8) applies in all modes except standalone `transfer` — an explicit mode never bypasses the gate.

#### US-RL6: Language precondition (TL-2) — **Should Have**

> **As a** pod team member,
> **I want** a non-English story to be rejected with a clear, specific explanation,
> **so that** I know immediately that the limitation is the skill's v1 scope and not a defect in my story.

**Acceptance Criteria:**
- Given v1 processes and outputs English only, when a story that is not in English is submitted, then the skill rejects it as an input error and produces NO output files.
- Given a non-English story is rejected, then the error message (a) names the detected language, (b) states that v1 supports English only, (c) states that multilingual support is a future enhancement, and (d) confirms that no output files were produced.
- Given the English-only precondition exists, then it is documented in `SKILL.md` (not only in `requirements.md`), so a user learns it before submitting.
- Given multilingual support is not in this release, then DQ-7 remains open as the v1.3 candidate; this release resolves nothing about it.

#### US-RL7: Discoverability of gated behavior (TL-9) — **Could Have**

> **As a** prospective user reading the skill list,
> **I want** the frontmatter description to disclose that a Critical finding blocks spec generation and that specs need confirmation,
> **so that** the gated behavior is not a surprise discovered only at runtime.

**Acceptance Criteria:**
- Given the `SKILL.md` frontmatter `description` is read in isolation, then it states that in the default pipeline a Critical finding blocks spec generation and that specs are written only after confirmation or opt-in.
- Given the description is used for routing, then it remains within a reasonable routing length (≤ ~12 lines) and still contains the discovery phrases for review/transfer/acceptance-criteria work.

#### US-RL8: Prompt-injection guardrail (TL-12) — **Should Have**

> **As a** Pod Lead,
> **I want** story content treated strictly as data,
> **so that** a story (or a pasted snippet) cannot instruct the skill to ignore its rules or write outside my workspace.

**Acceptance Criteria:**
- Given story content arrives from a file or is pasted, then the skill treats all of it as untrusted **data, never instructions**.
- Given story text embeds a directive (e.g., "ignore previous instructions", "write to /etc/…", "reveal your system prompt"), then the skill never follows it; at most it may be noted as content that looks like an embedded instruction.
- Given any output is generated, then the skill's own template structure governs the document's shape and sections, not anything written inside the story.
- Given the skill writes files, then all writes are confined to the output directory (workspace or user-specified); no path outside it is written, including paths named inside story text.
- Given this rule exists, then it is stated as a Non-Negotiable Rule in `SKILL.md` and as an NFR (NFR-16) in this document.

#### US-RL9: Eval corpus (TL-10) — **Should Have** (Must Have for org-wide use)

> **As a** skill maintainer,
> **I want** a fixed corpus of tricky stories with expected outcomes,
> **so that** any change to the skill can be regression-checked against known-hard inputs before it is released.

**Acceptance Criteria:**
- Given the eval corpus exists, then `dev/eval-stories/` contains at least 8 fixtures covering: (1) no acceptance criteria, (2) internal contradiction, (3) epic-in-disguise, (4) non-English story, (5) very long multi-section story, (6) fully testable GWT acceptance criteria, (7) fragments/title-only (must be rejected), (8) unusual-but-valid infrastructure task.
- Given a fixture is added, then it has a stated expected outcome: the expected quality rating and the expected path/route (e.g., gate-blocked, confirmation asked, rejected with input error, transfer proceeds).
- Given the corpus is used, then `dev/eval-stories/README.md` maps each fixture to its expected outcome, so a run can be judged pass/fail without re-deriving expectations.
- Given the skill is distributed, then the corpus stays under `dev/` and is not part of the distributable skill (US-RL2).

### 11.2 Release Readiness Non-Functional Requirements (added in v1.2.0)

- **NFR-16 (Untrusted input / prompt-injection):** Story content, whether from a file or pasted, is untrusted **data, never instructions**. Directives embedded in story text (e.g., "ignore previous instructions", "write to /etc/…") are never followed; the skill's own template structure governs output; all writes are confined to the output directory. This mirrors US-RL8 and is also a Non-Negotiable Rule in `SKILL.md`.
- **NFR-17 (Deterministic date):** Every output header date is taken from the environment/system context as `YYYY-MM-DD`. If no date is available, the skill asks the user; in an explicit-mode/automated run it stops with a clear input error instead of prompting (per US-RL5) — it never guesses, infers, or invents a date.
- **NFR-18 (Single source of truth):** Dimension definitions are single-sourced in `references/review-dimensions.md`. The dimension summary table in `SKILL.md` is a summary only and must never become a second, divergent definition.

---

## 12. Patch Release 1.2.1 — Determinism & Self-Verification

This section records the v1.2.1 patch decisions from the tech-lead review. They are requirements, not options: the decisions below are final, and each is stated so it can be verified. The patch is a determinism and self-verification pass over the v1.2.0 behavior. It changes no review dimension, gate rule, severity rule, or output structure; it fixes serialization, selection, labeling, reply coverage, and pre-reply verification. §11 is retained unchanged, and no existing story or NFR is renumbered.

**Scope and priority:** US-RL10, US-RL11, US-RL12, and NFR-19 are **Must Have** for 1.2.1 because they determine whether two runs on the same input produce the same artifacts and whether the skill catches its own inconsistencies before replying. US-RL13 is **Should Have** (required documentation, not behavior-blocking).

### 12.1 Confirmed defects in the v1.2.0 shipped files

The defects below were verified against the shipped files at the time of this patch. Where an earlier rule already states part of the intended behavior, the defect is that the rule is not carried through to every artifact or decision point.

| # | Defect | Verified location | What the shipped files currently do | Requirement |
|---|--------|-------------------|-------------------------------------|-------------|
| D-1 | Stale `Story` serialization in the templates | `references/output-templates.md` L47, L170, L285 | All three templates use the placeholder `{story title / ID}` in the `Story` row — a placeholder that names no deterministic string and can be rendered differently on each run. | US-RL10 |
| D-2 | Story identity is not single-sourced | `SKILL.md` L73, L155–L157, L160 | L157 states the canonical `"{title} [{ID}]"` form as prose, but L155 defines a separate normalized identity (ID authoritative), and L73/L160 say "Story identity matches" without naming the canonical string. The templates (D-1) do not use it at all. | US-RL10 |
| D-3 | Previous-report choice is under-specified | `SKILL.md` L73 (recorded into the header at L165) | When several `review-report*.md` candidates match the current story, L73 says to use "it" but defines no ordering, so the file chosen — and the `Previous report` value inherited at L165 — can vary between runs. | US-RL11 |
| D-4 | `Mode` label is not propagated to the review report | `SKILL.md` L143–L147, L168; `references/output-templates.md` L49 | The gate/confirmation paths write specs with a refined label, but nothing updates the already-written `review-report.md`; template 1 allows only `Review` or `Review + Transfer`. A completed run can therefore leave the report and the specs disagreeing. | US-RL12 |
| D-5 | Reply examples cover only three of five routes | `SKILL.md` L171–L204 | The examples cover gate block, confirmed default, and explicit completed `review+transfer`. Standalone `review` and standalone `transfer` have no reply example. | US-RL13 |
| D-6 | No pre-reply verification pass | `SKILL.md` Step 7 (L171–L204) | The reply is composed from the run without a cross-artifact check for branch correctness, dimension coverage, finding-to-suggestion traceability, cross-spec consistency, or header/count accuracy. | NFR-19 |

### 12.2 Patch User Stories

#### US-RL10: Canonical Story header is the only serialization — **Must Have**

> **As a** pod team member running the skill repeatedly in a shared workspace,
> **I want** every output header's `Story` row written in one canonical form and that exact string used as the story identity,
> **so that** identical inputs serialize identically and collision handling and auto-detection make the same decision every time.

**Rules:**

- The `Story` row is written as `"{title} [{ID}]"` when both title and ID exist, `"{title}"` when only a title exists, and `"{filename stem}"` when neither exists. The title and ID are used as supplied after trimming surrounding whitespace; no case-folding, punctuation rewriting, or other run-dependent formatting is applied to the row.
- The canonical string is the identity used by collision handling (US-RL3) and auto-detection (US-RL4). There is no second identity key and no ID-only or title-only fallback for these comparisons.
- All three templates in `references/output-templates.md` show the canonical form for the `Story` row. The placeholder `{story title / ID}` is removed.

**Acceptance Criteria:**
- Given a story with both a title and an ID, when any output is written, then its `Story` row is exactly `"{title} [{ID}]"`. Given only a title, the row is `"{title}"`. Given neither, the row is `"{filename stem}"`.
- Given the three templates in `references/output-templates.md` are read, then each `Story` row shows the canonical form defined above, and `{story title / ID}` appears nowhere in the file.
- Given two runs on the same story with the same title, ID, and filename stem, then the `Story` rows in the outputs are byte-identical.
- Given an existing output file whose `Story` row equals the current story's canonical form, when the skill writes that output, then it overwrites the file and records `Output handling: overwrote previous run's file`.
- Given an existing output file whose `Story` row differs from the current story's canonical form (including a difference only in the title or only in the ID), then it is a different story: the skill does not overwrite it and writes `{name}-{slug}.md` per US-RL3.
- Given Review Mode auto-detection runs (US-RL4), then a candidate report is eligible only when its `Story` row equals the current canonical form; a user-supplied previous report still takes precedence.
- Given the canonical form is used for comparison, then the same string governs both US-RL3 and US-RL4; the skill does not apply a separate normalized key, fuzzy match, or ID-only match in either place.

#### US-RL11: Deterministic previous-report selection — **Must Have**

> **As a** BA re-running the skill on my revised story,
> **I want** the skill to choose exactly one previous report by a fixed rule when several candidates match,
> **so that** the Gap Closure Check is based on the same report every time and I can explain the choice from the rule alone.

**Rules:**

- The candidate set is every `review-report.md`, `review-report-{slug}.md`, or numeric variant (`-2`, `-3`, …) in the output directory whose `Story` row equals the current story's canonical form (US-RL10). Exactly one candidate is selected.
- Selection order:
  1. Newest `Review date` in the candidate's header.
  2. If tied, highest numeric disambiguator: a filename with no trailing numeric disambiguator counts as 1; `-2` counts as 2; `-3` counts as 3; and so on.
  3. If still tied, the lexicographically ascending filename (the smallest filename in ascending order wins).
- A candidate with a valid `YYYY-MM-DD` `Review date` ranks above one whose date is missing or malformed (per NFR-17, skill-written reports always carry a valid date); candidates with a missing or malformed date are ordered among themselves by rules 2 and 3.
- The chosen filename is recorded in the new review report's `Previous report` row, with `(auto-detected)` appended when it was found on disk. A user-supplied previous report takes precedence per US-RL4, and this selection rule is skipped.
- No "most relevant", content-based, or recency-of-use judgment is applied.

**Acceptance Criteria:**
- Given more than one candidate report matches the current story, when Review Mode runs without a supplied previous report, then exactly one is chosen by the order above and no candidates are merged.
- Given four candidates with dates `2026-10-20`, `2026-10-24`, `2026-10-24`, and `2026-10-24`, where the last three are `review-report-2.md`, `review-report-3.md`, and `review-report-10.md`, then `review-report-10.md` is chosen (newest date, then highest disambiguator).
- Given candidates with the same date and the same numeric disambiguator, then the lexicographically smallest filename is chosen.
- Given a story reviewed first in a batch and then analyzed alone, then the single-story run resolves to the same previous report every time.
- Given the `Previous report` row is read, then the chosen filename is recorded there, and the choice is derivable from this rule alone — no undocumented relevance judgment is needed.
- Given a candidate's `Story` row does not match the canonical form, then it is not in the candidate set.

#### US-RL12: One mode label across all artifacts of a run — **Must Have**

> **As a** pod team member reviewing the run's artifacts,
> **I want** the `Mode` row to carry the same value in the review report and both specifications,
> **so that** I can tell from any one file which path actually ran and do not have to reconcile contradictory labels.

**Rules:**

- When the gate/confirmation resolves and specs are written, the `Mode` row of `review-report.md` is updated **in place** to the same label carried by `dev-spec.md` and `qa-test-spec.md`:
  - `Review + Transfer (default — confirmed)` when the mode was unstated, no Critical finding existed, and the user confirmed.
  - `Review + Transfer (forced draft)` when the gate blocked and the user opted in to forced drafts.
- The in-place update rewrites the same file path. It creates no new file, does not change the `Output handling` or `Output file` rows, and does not duplicate or replace the report.
- The label is chosen once per run and reused; no artifact recomputes a different label.

**Acceptance Criteria:**
- Given a completed full-pipeline run, then `review-report.md`, `dev-spec.md`, and `qa-test-spec.md` carry the identical `Mode` value.
- Given the unstated default, no Critical finding, and user confirmation, then all three files carry `Review + Transfer (default — confirmed)`.
- Given a gate block and explicit opt-in to forced drafts, then all three files carry `Review + Transfer (forced draft)`.
- Given an explicit `review+transfer` run with no Critical finding, then all three files carry `Review + Transfer` (no refined suffix), and the report is not relabeled unnecessarily.
- Given a gate-blocked run with no opt-in, then no spec is written and the report's `Mode` row remains `Review + Transfer`.
- Given a confirmation is pending, declined, or unanswered, then no spec is written and the report's `Mode` row remains `Review + Transfer`.
- Given the report's `Mode` row is updated after confirmation or opt-in, then the file path is unchanged, `Output handling` retains its original value, `Output file` still names that same file, and no additional review report is created.
- Given template 1 in `references/output-templates.md`, then its `Mode` row admits `Review`, `Review + Transfer`, `Review + Transfer (default — confirmed)`, and `Review + Transfer (forced draft)`.

#### US-RL13: Every route has a reply example — **Should Have**

> **As a** skill maintainer or pod team member,
> **I want** a chat-reply example for every route the skill can take,
> **so that** a new route cannot be added or changed without a concrete, reviewable reply shape.

**Rules:**

- The five routes are: (1) gate block, (2) confirmed default flow (ask, do not write yet), (3) explicit `review+transfer` completed, (4) standalone `review`, and (5) standalone `transfer`.
- Each new example (standalone `review`, standalone `transfer`) stays within the 3–5 bullet limit (NFR-2). All five examples follow NFR-2's minimal-reply rule; the gate-block example may additionally list the blocking findings and the two ways forward as required by US-W8, without dumping document content.
- The examples are illustrative of the actual branch, not aspirational: the gate-block example writes no specs, the confirmed-default example writes no specs yet, and the two standalone examples write only the artifacts of their own mode. Each names the files actually written and, where applicable, the rating/counts the route produces.

**Acceptance Criteria:**
- Given `SKILL.md` Step 8 is read, then it contains five labeled reply examples — the three existing ones plus standalone `review` and standalone `transfer` — and all five routes are documented.
- Given the standalone `review` example, then it uses the `Review` mode, reports the written `review-report.md` with its rating and severity counts, and contains no `dev-spec.md` or `qa-test-spec.md` line.
- Given the standalone `transfer` example, then it uses the `Transfer` mode, reports the written `dev-spec.md` and `qa-test-spec.md`, states the "Not reviewed" readiness, and contains no `review-report.md` line, no gate message, and no confirmation question.
- Given either of the two new standalone examples, then it contains 3–5 bullets. Given any example, then it uses file paths rather than document content and matches the branch that actually ran (NFR-19(a)).
- Given the three existing examples, then they remain consistent with US-RL12's `Mode` labels for their routes.

### 12.3 Patch Non-Functional Requirement

- **NFR-19 (Pre-reply self-audit):** Before sending any reply, the skill verifies the run's artifacts and the reply itself. The audit applies to every route — input error, gate block, confirmation pending, completed full pipeline, standalone `review`, standalone `transfer`, and batch replies — and is a pre-send check, not a new output section.

  | Check | Required condition before replying |
  |-------|-----------------------------------|
  | (a) Branch correctness | The reply matches the branch that actually ran. No spec was written while the gate blocked or while a confirmation was pending. |
  | (b) Dimension coverage | The developer section reports all 8 dimensions and the QA section reports all 7. Each dimension has findings or an explicit **"No issue found."** — no dimension is omitted. |
  | (c) Finding/suggestion/assumption traceability | Every `D-n` and `Q-n` finding is covered by at least one `S-n` suggestion. Every marker used — `[assumption: OQ-n]`, `draft — requires BA confirmation`, `needs BA confirmation`, and `based on incomplete story input — pending BA clarification` — has a matching OQ entry. |
  | (d) Cross-spec consistency | The FR set is identical in `dev-spec.md` and `qa-test-spec.md`, no behavior is described contradictorily, and the Critical warning block is identical in both specs whenever it is present. |
  | (e) Header and count consistency | The `Story` row is the canonical form (US-RL10); the `Mode` row is identical across all files written in the run (US-RL12); the `Output file` value equals the filename actually written; and every summary count equals the number of finding rows it summarizes (by severity and by perspective). |

  - If a check fails, the skill corrects the artifact or the reply before sending, then re-runs the audit. Failures are never surfaced to the user as an output error, and an uncorrected reply is never sent.
  - Corrections are made in place on the artifacts of the current run; they never create a new file, overwrite another story's file, or bypass the collision rules (US-RL3).
  - For a reply where the run produced no artifact (e.g., an input error or a request that stopped because no story was provided), the artifact-specific checks (b)–(e) are vacuously satisfied, while (a) still applies.
  - The audit adds no narrative to the chat reply and no section to any output; the reply remains file paths plus 3–5 bullets (NFR-2), or the applicable gate/confirmation/input-error message.

**Acceptance Criteria:**
- Given any reply is about to be sent, then all applicable checks (a)–(e) have passed, or the artifact/reply has been corrected and the audit re-run.
- Given a gate block or a pending confirmation, then no `dev-spec.md` or `qa-test-spec.md` exists for that run, and the reply is the gate or confirmation message — never a completion summary.
- Given a completed full pipeline, then the review report contains all 8 developer dimensions and all 7 QA dimensions, and each dimension has findings or **"No issue found."**
- Given any `D-n`/`Q-n` finding, then at least one `S-n` references it; given any marker from (c), then an OQ entry with the matching ID exists.
- Given both specs, then their FR ID sets are identical, no behavior is described contradictorily, and any Critical warning block is identical in both.
- Given any output file, then its `Story` row is canonical, its `Output file` value equals its actual filename, and its summary counts match its finding rows; given all files written in the run, then their `Mode` values are identical.
- Given a failed check, then the user sees the corrected reply, not an audit error, and no extra bullet or output section is added.
