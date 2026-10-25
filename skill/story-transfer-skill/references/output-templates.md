# Output Templates

Exact Markdown templates for the skill's three output files. Follow them exactly (NFR-1) — team members must know where to look across stories. Placeholders are `{curly braces}`; blockquoted `>` lines are instructions for the generating AI and must NOT appear in the final files.

## Shared ID Scheme (US-T3, US-W6)

IDs are consistent across all three files. The FR set is **single-sourced and identical** in `dev-spec.md` and `qa-test-spec.md`; OQ IDs are shared between the two specs so dev and QA discuss the same open items.

| ID | Meaning | Lives in |
|----|---------|----------|
| `D-n` | Developer-perspective finding | review-report §2 |
| `Q-n` | QA-perspective finding | review-report §3 |
| `S-n` | BA-facing suggestion | review-report §4 |
| `FR-n` | Functional requirement (discrete, numbered, testable) | dev-spec §2; referenced by qa-test-spec |
| `EC-n` | Edge case / boundary condition | dev-spec §3 |
| `AC-n` | Acceptance criterion (Given/When/Then) | qa-test-spec §1 |
| `TS-n` | Test scenario | qa-test-spec §2 |
| `OQ-n` | Open question or assumption | dev-spec §7; subset echoed in qa-test-spec §4 |

Each template below includes this legend as a compact `*ID legend: …*` line in the file body (immediately after the header table), so first-time report readers can decode the IDs without leaving the document.

**Markers (traceability, NFR-10):**

| Marker | Meaning | Rule |
|--------|---------|------|
| `[assumption: OQ-n]` | Content inferred, not stated in the story | Must ALSO appear in dev-spec §7 Open Questions & Assumptions |
| `draft — requires BA confirmation` | Acceptance criterion derived without original criteria | Applies to every derived AC when the story had none (US-T2) |
| `based on incomplete story input — pending BA clarification` | Section affected by a Critical finding (forced-draft run, US-W9 / NFR-14) | Content stays in the doc, marked — never omitted |
| `needs BA confirmation` | Expected behavior that could not be derived from story or context | Add a matching OQ entry |
| `[proposal]` | Illustrative example wording or a suggested behavior that the BA must confirm or choose | Never presented as an agreed rule; pair with `Options` when alternatives exist |
| `[draft — unapproved]` | A rewritten criterion produced at the BA's explicit request while Critical findings are still open | Never merged into the story until the BA accepts it; the report keeps its `Not ready` rating |
| `Absent from story` | Issue is an omission, not present text | Used as story evidence for omission findings |

**Source column values** (dev-spec tables): `Story — "quote or section reference"` or `[assumption: OQ-n]`. No third option — everything is either story-sourced or an assumption (no fabrication, NFR-7).

## Quality Rating Rule

Single source of truth: the "Quality Rating Rule" in [`severity-guide.md`](severity-guide.md). Apply that deterministic mapping (finding counts → Ready / Ready with minor gaps / Not ready) to the "Quality rating" line in Template 1 §1.

---

## Template 1: `review-report.md`

```markdown
# Story Review Report

| | |
|---|---|
| **Story** | {canonical identity — "{title} [{ID}]" when both exist, "{title}" when only a title exists, "{filename stem}" when neither} |
| **Story fingerprint** | {first 12 hex chars of the SHA-256 of the normalized story text — see SKILL.md Step 1} |
| **Review date** | {YYYY-MM-DD} |
| **Mode** | {Review | Review + Transfer | Review + Transfer (default — confirmed) | Review + Transfer (forced draft)} |
| **Story source** | {file path or "pasted text"} |
| **Context used** | {none, or brief list of context items the user provided} |
| **Previous report** | {none | file path | review-report.md (auto-detected) — Gap Closure Check included} |
| **Story drift** | {none | {previous fingerprint} → {current fingerprint} | unknown (previous report not fingerprinted)} |
| **Output handling** | {created new file / overwrote previous run's file / created new file with suffixed name (different story already present)} |
| **Output file** | {exact filename written, e.g., review-report.md or review-report-order-cancellation-2.md} |

*ID legend: D-n = developer-perspective finding · Q-n = QA-perspective finding · S-n = suggestion for the BA*

*Owner legend: BA = the BA must decide it (belongs in the story) · PO = scope/priority decision · Tech = engineering or architecture decision (belongs in the design doc, not the story) · Business = needs a stakeholder/business answer*

> **Identity vs. version.** `Story` identifies *which* story; `Story fingerprint` identifies *which version of its text*.
> The Story row drives collision handling and previous-report matching. The fingerprint drives drift
> detection: a matching Story row with a different fingerprint means the story was revised after that
> review, and the Gap Closure Check must run (SKILL.md Step 1, NFR-20). Never omit the fingerprint row.

> In `review+transfer` mode this report is written BEFORE the gate/confirmation decision,
> so it may be the ONLY file produced in a run: when the Critical gate blocks transfer
> (US-W8) or when the user declines the confirmation (US-W10), no spec files are written
> until the user revises the story or confirms/opts in. The report never promises that
> transfer will follow.

## 1. Executive Summary

> If the `Story drift` row is anything other than `none`, OPEN this section with the drift warning
> line below, before the quality rating. Never bury it.

> ⚠️ **Story changed after the previous review** ({previous fingerprint} → {current fingerprint}).
> {N} previous finding(s) were re-checked — see §5 Gap Closure Check. Do not act on §5 of the
> older report without reading that check.

- **Quality rating:** {Ready | Ready with minor gaps | Not ready}
- **Issues found:** {C} Critical · {M} Major · {m} Minor · {u} unique · {e} echoed across perspectives
  - Developer perspective: {C} Critical · {M} Major · {m} Minor
  - QA perspective: {C} Critical · {M} Major · {m} Minor
- **Owner split:** {n} BA · {n} PO · {n} Tech · {n} Business
- **Gaps raised by both perspectives:** {exhaustive mapping — one group per root gap, `D-n, D-n / Q-n` + one line each, or "none"}
  - Echoed: {n} of {total QA} QA findings
- **Top gaps to discuss with the BA:**
  1. {one line, plain language — most severe first, `BA`-owned only}
  2. {…}
  3. {…}
  {3–5 items}

> The shared-gap list is EXHAUSTIVE, not illustrative (NFR-21). Every finding belonging to a
> multi-perspective group appears — never a representative sample. `Echoed` counts the `Q-n` IDs
> listed above; it is a count, never an estimate. The unique count is exactly
> `total findings − echoed` — publish it as an exact figure, never "approximately".
> Grouped findings share one severity (NFR-22): a mismatch inside a group is a defect to fix.

### Gate & Next Step

> Mandatory (NFR-24). The gate is cross-functional: an open Critical owned by `Tech` or `Business`
> cannot be closed by the BA, so "fix the Criticals" is never one task. Publish the split.

| | |
|---|---|
| **Unique Critical issues** | {n} — {list them once each, with their finding IDs} |
| **BA can close** | {n} — {D-n / Q-n, one line each} |
| **Blocked on `Tech`** | {n} — {D-n / Q-n, one line each; "recorded in the design doc, not the story"} |
| **Blocked on `Business` / `PO`** | {n} — {…} |
| **Criteria the BA cannot close alone** | {ACn (blocked by D-n / Q-n), … | none} |

**Ready to re-run when:** {one sentence naming exactly which story edits are needed and which
non-story records must exist first — e.g., "the state model, validity window and failure rules are
in the story, and the owning system is named in the integration design"}.

**Two ways forward:** (1) revise the story and re-run; (2) ask for a draft rewrite of the affected
criteria now — it will be marked `[draft — unapproved]` and the report keeps its current rating
until you accept it.

### Assumptions

> Mandatory (NFR-23). Every assumption THIS REVIEW relies on. An assumption that would change the
> shape of a finding must be listed — an undeclared assumption is how a review becomes confidently wrong.

| Assumption | Why it matters | Owner | Confirm by | Findings that change shape if it is wrong |
|------------|----------------|-------|------------|-------------------------------------------|
| {e.g., "a back-office configuration screen exists"} | {what the review inferred from it} | {BA} | {S-n} | {D-n, S-n} |
| **Open, not assumed** — {the choice nobody has made yet, e.g. the customer channel} | {why the review cannot proceed without it} | {PO} | {before S-n} | {D-n, S-n} |

> An assumption is inferred and unverifiable; a decision has an owner. If a suggestion asks the
> reader to choose something listed here as settled, the row belongs in the `open` form above.
> Name the findings that **change shape**, never "collapse" — they rarely disappear.

{One-sentence readiness note for the walkthrough meeting.}

## 2. Developer Perspective Review

> Report ALL 8 dimensions in this order. Each dimension gets EITHER a findings table
> OR "**No issue found.**" plus one line on why it passes. Never omit a dimension (NFR-9).
> Within a dimension, order findings Critical → Major → Minor.

### 2.1 Clarity & Unambiguity — {Issues found | No issue found}

| ID | Severity | Owner | Story AC | Story evidence | Issue |
|----|----------|-------|----------|----------------|-------|
| D-1 | Major | BA | AC2 | "the system should be fast and user-friendly" | "Fast" and "user-friendly" have no measurable definition — a developer cannot know what to build toward. |
| D-2 | Minor | Tech | — | "syncs with the reporting service" | The integration target is unnamed; routing to engineering to confirm the contract. Belongs in the integration design, not the story. |

<!-- When clean, instead write:
**No issue found.** Story language is concrete; statements have a single interpretation.
-->

> **Owner** is always one of `BA` / `PO` / `Tech` / `Business` (NFR-19), defaulted from the routing map in
> `review-dimensions.md` § Owner Routing. An override needs a stated reason in the Issue cell.
> **Story AC** is the story's own criterion label exactly as written (`AC1`, `AC2`, …), or `—` when the
> finding is not tied to a criterion. Never renumber the story's criteria — `AC-n` is reserved for the
> generated QA specification and means something different. This column is what lets the BA see which
> criterion to edit.

### 2.2 Completeness — {…}
### 2.3 Edge Cases & Boundary Conditions — {…}
### 2.4 Error Handling & Negative Paths — {…}
### 2.5 Non-Functional Requirements — {…}
### 2.6 Data Considerations — {…}
### 2.7 Integration Considerations — {…}
### 2.8 Consistency & Scope — {…}

## 3. QA Perspective Review

> Report ALL 7 dimensions in this order, same per-dimension rules as §2.

### 3.1 Clarity & Unambiguity — {…}
### 3.2 Completeness — {…}

### 3.3 Acceptance Criteria Quality — {…}

> If the story HAS acceptance criteria, include this validation table (confirm testable
> ones — don't only criticize, US-R2). If it has none, the Critical finding covers it.
> This table doubles as the BA's **remediation work order**: one row per story criterion,
> and every untestable row names the blocking finding IDs and what to add. Do NOT rewrite
> the criterion into final prose here — the BA owns the wording. A polished rewrite of an
> unready story launders unapproved requirements, which is exactly what the Critical gate
> exists to prevent.

**Acceptance criteria validation & remediation**

| Story AC | Story criterion (quoted) | Testable? | Blocking findings | What to add or clarify |
|----------|--------------------------|-----------|-------------------|------------------------|
| AC1 | "GC flag = true, AND Not register GC yet" | No | D-6, Q-7 | {the missing observable outcome or definition, in one line — not rewritten prose} |
| AC2 | "…" | Yes | — | None — testable as written. {what makes it testable} |

> Every story criterion appears exactly once, labelled with the story's own criterion label. `Blocking
> findings` lists `D-n`/`Q-n` IDs (or `—` when testable). A `No` row with no blocking ID means the QA
> finding for it is missing — fix that before writing the file.

### 3.4 Testability — {…}
### 3.5 Edge Cases & Boundary Conditions — {…}
### 3.6 Error Handling & Negative Paths — {…}
### 3.7 Consistency & Scope — {…}

## 4. Suggestions for the BA

> Plain business language. Constructive, non-judgmental. Ordered Critical → Major → Minor.
> EVERY finding from §2 and §3 must be covered by at least one suggestion — no orphans (US-R3).
> Suggestions whose owner is not `BA` are still written in plain language (NFR-4), but state
> where the answer is recorded — they are not edits to the story.

### S-0 — Definitions for the story's domain terms ({severity})

> Include `S-0` ONLY when the story leans on three or more undefined domain terms or acronyms.
> It comes first, before S-1, and every suggestion that depends on a definition carries
> `Requires: S-0`. One table usually collapses several findings that are surface symptoms.

- **Owner:** BA
- **Rewrites:** {— | ACn}
- **What's missing or unclear:** {the terms as the story writes them: "GC", "GCID", "GD ID", "GC flag"…}
- **Why it matters:** {the ambiguity each term creates, and which findings it causes}
- **What to add or clarify:** add a definitions table to the story.

| Term | Meaning | Used in |
|------|---------|---------|
| {as written} | {one-line meaning} | {ACn} |

- *Addresses: {finding IDs}*

### S-1 — {short action title} ({severity})

- **Owner:** {BA | PO | Tech | Business} — {when not BA: "recorded in the integration design, not the story" | "scope decision for the PO" | "needs a business answer before the walkthrough"}
- **Rewrites:** {ACn | ACn, ACm | — } {story-level additions use "—"}
- **Assumes:** {S-n <option> — the choice this wording only holds under; omit when there is none}
- **What's missing or unclear:** {plain language; quote the story where helpful}
- **Why it matters:** {what could go wrong in development or testing if left as-is}
- **What to add or clarify:** {concrete guidance}
  - [proposal] Example phrasing: "{a sentence the BA can adapt — confirm this reflects the intended business rule}"
  - Options (only when more than one reasonable behavior exists): A) {…} │ B) {…} │ C) {…} — choose one
- **Requires:** {S-n, when this cannot be answered correctly before another suggestion — otherwise omit}
- **Conflicts with:** {S-n — resolvable only if …} {omit when no conflict}
- *Addresses: {finding IDs, e.g., D-2, Q-1}*

> **Answer order matters.** When two suggestions answer the same underlying model (e.g., define the
> states, name the system that owns them, then define the data written), declare the dependency with
> `Requires:` instead of presenting them as independent. A flat list invites the BA to answer them out
> of order and produce contradictory requirements.
>
> **`Rewrites:` is what makes the work queue mechanical.** With it, the report can list the BA's
> queue grouped by criterion without the reader merging suggestions by hand — and a suggestion that
> rewrites nothing is visibly story-level rather than silently missing from every criterion.
>
> **Three relations, three meanings.** `Requires:` is precedence — you cannot answer this
> correctly until that is answered. `Assumes:` is conditional truth — your answer here is only
> correct if that answer went a particular way. `Conflicts with:` is mutual exclusion — both
> answers cannot be adopted. A suggestion with an `[proposal]` example that presumes one option of
> an undecided choice needs `Assumes:`, not `Requires:`: the reader can write it immediately, they
> just cannot write it *correctly* without knowing the earlier choice.
>
> **No two suggestions may be answerable into contradiction.** If S-2 lets an out-of-band action
> complete the quest while S-1 defines completion as a sequence, the conflict must be declared in
> both places. Leaving it implicit transfers a modelling decision to the reader.
>
> **[proposal] is not a decision.** Example phrasing is illustrative only. Never state an invented
> business rule as if it were agreed — offer `Options` and let the BA choose (NFR-7).

## 4b. Work Queue — {n} waves, {n} items

> Part of §4, placed after the suggestion list. Assemble from the `Rewrites:` and `Requires:` fields —
> do not ask the reader to do it. Topologically order the suggestions, respecting every `Requires:`
> edge. Group by wave, not by ID. List every suggestion exactly once; a suggestion missing from the
> queue is a defect.

| Order | Suggestion | Owner | Rewrites | Blocked by |
|-------|-----------|-------|----------|------------|
| 1 | S-0 — definitions | BA | — | — |
| 2 | S-1 — state model | BA | AC3, AC4 | S-0 |
| 2 | S-3 — name owning systems | Tech | AC4 | — |

> `Tech` rows are in the queue even though they are not the BA's edits — they block the BA's rows and
> the BA needs to know what to chase. Mark them plainly: "not yours, blocks you".

## 5. Gap Closure Check

> Include this section ONLY when a previous review report was provided or auto-detected (Step 1, US-W4/US-RL4).

### 5.1 Previous findings

| Previous finding | Severity | Status | Evidence in updated story |
|------------------|----------|--------|---------------------------|
| D-1: {short title} | Major | Resolved | "quote from the updated story that resolves it" |
| Q-2: {short title} | Critical | Partially resolved | {what was addressed + what still remains} |
| D-4: {short title} | Minor | Not addressed | Absent from story — no matching change found |

> Status values: **Resolved** / **Partially resolved** / **Not addressed**.
> Every status is backed by a quote from the updated story or an explicit absence note — never asserted without evidence.

### 5.2 Newly introduced issues

{Findings in the updated story that were not present in the previous review, with IDs and
severity — or "None — no new issues introduced by the updates."}
```

---

## Template 2: `dev-spec.md`

```markdown
# Developer Specification

| | |
|---|---|
| **Story** | {canonical identity — "{title} [{ID}]" when both exist, "{title}" when only a title exists, "{filename stem}" when neither} |
| **Story fingerprint** | {first 12 hex chars of the SHA-256 of the normalized story text — identical to the review report's value for the same story text} |
| **Date** | {YYYY-MM-DD} |
| **Mode** | {Transfer | Review + Transfer | Review + Transfer (default — confirmed) | Review + Transfer (forced draft)} |
| **Story source** | {file path or "pasted text"} |
| **Readiness** | {one of the readiness lines below} |
| **Output handling** | {created new file / overwrote previous run's file / created new file with suffixed name (different story already present)} |
| **Output file** | {exact filename written, e.g., dev-spec.md or dev-spec-order-cancellation-2.md} |

*ID legend: FR-n = functional requirement · EC-n = edge case · OQ-n = story open question/assumption · D-n/Q-n = review findings from review-report.md*

> Readiness line — choose exactly one:
> - Forced draft (Critical findings + explicit opt-in, US-W9): `Not ready — {N} open Critical gaps (see warning below)`
> - Full pipeline, no Critical: `No Critical gaps; {M} Major and {m} Minor findings — see Appendix`
> - Transfer-only: `Not reviewed — run Review mode or the full pipeline for a quality assessment`

<!-- Critical-gaps warning block — include ONLY for forced-draft runs after explicit
     user opt-in (US-W9 / NFR-14). List every Critical finding. -->

**Story not yet ready — open Critical gaps**

This specification was generated from a story with unresolved Critical findings.
Sections built on incomplete input are marked "based on incomplete story input —
pending BA clarification". Do not treat this specification as final until the BA
resolves the gaps below.

- [Critical] {D-2}: {one line}
- [Critical] {Q-1}: {one line}

## 1. Objective

{2–4 sentences: what is being built, for whom, and why — an unambiguous restatement of
the story's intent. If the objective itself is ambiguous, state the working
interpretation and mark it [assumption: OQ-n].}

## 2. Functional Requirements

> Discrete, numbered, testable statements — one requirement per row, no compound
> requirements. This ID set is SHARED with the QA Test Specification (US-T3).

| ID | Requirement | Source |
|----|-------------|--------|
| FR-1 | {single testable statement} | Story — "quote or section reference" |
| FR-2 | {single testable statement} | [assumption: OQ-1] |

## 3. Edge Cases & Boundary Conditions

> Expected behavior is stated where derivable; otherwise "needs BA confirmation" AND a
> matching OQ entry. In forced-draft runs (Critical findings + opt-in, US-W9), rows built
> on the gapped areas carry the marker "based on incomplete story input — pending BA
> clarification" instead of being omitted.

| ID | Scenario | Expected behavior | Source |
|----|----------|-------------------|--------|
| EC-1 | {e.g., customer has no orders} | {observable behavior, or "needs BA confirmation → OQ-2"} | {Story / [assumption: OQ-n]} |
| EC-2 | {e.g., double-click on submit} | {…} | {…} |

## 4. Error Handling Expectations

| Condition | Expected system behavior | Source |
|-----------|--------------------------|--------|
| Invalid input: {case} | {user-visible behavior + data outcome, or "needs BA confirmation → OQ-n"} | {…} |
| Failed operation: {case} | {…} | {…} |
| Unauthorized access: {case} | {…, or "no permission model in story → OQ-n"} | {…} |

## 5. Data Considerations

| Item | Detail | Source |
|------|--------|--------|
| Entities/fields created or changed | {…} | {…} |
| Validation rules | {…} | {…} |
| Volume/growth | {…} | {…} |
| Migration / historical data | {…, or "not applicable"} | {…} |
| Privacy (PII, access control, audit) | {…} | {…} |

## 6. Integration Considerations

| Item | Detail | Source |
|------|--------|--------|
| Upstream systems | {…} | {…} |
| Downstream systems | {…} | {…} |
| API / contract impacts | {…} | {…} |
| External dependency failure behavior | {…, or "needs BA confirmation → OQ-n"} | {…} |
| Regression risk to existing functionality | {…} | {…} |

## 7. Open Questions & Assumptions

> The COMPLETE list of every inferred item (NFR-7, US-T1). Every [assumption: OQ-n]
> marker used anywhere in this document MUST appear here; every "needs BA confirmation"
> row above MUST have an entry here. OQ IDs are shared with the QA Test Specification.

| ID | Type | Item | Impact if unresolved |
|----|------|------|----------------------|
| OQ-1 | Assumption | {the assumption made and where it is used} | {what goes wrong if the assumption is wrong} |
| OQ-2 | Open question | {the question for the BA} | {…} |

## Appendix: Review Findings (Awareness)

> Include ONLY for full-pipeline runs with NO Critical findings (US-W2).
> One-line summary of each Major/Minor finding for awareness.

| Finding | Severity | One-line summary |
|---------|----------|------------------|
| D-3 | Major | {…} |
| Q-2 | Minor | {…} |
```

---

## Template 3: `qa-test-spec.md`

```markdown
# QA Test Specification

| | |
|---|---|
| **Story** | {canonical identity — "{title} [{ID}]" when both exist, "{title}" when only a title exists, "{filename stem}" when neither} |
| **Story fingerprint** | {first 12 hex chars of the SHA-256 of the normalized story text — identical to the review report's value for the same story text} |
| **Date** | {YYYY-MM-DD} |
| **Mode** | {Transfer | Review + Transfer | Review + Transfer (default — confirmed) | Review + Transfer (forced draft)} |
| **Story source** | {file path or "pasted text"} |
| **Readiness** | {same readiness-line rules as dev-spec.md} |
| **Output handling** | {created new file / overwrote previous run's file / created new file with suffixed name (different story already present)} |
| **Output file** | {exact filename written, e.g., qa-test-spec.md or qa-test-spec-order-cancellation-2.md} |

*ID legend: AC-n = acceptance criterion · TS-n = test scenario · FR-n = functional requirement (shared with dev-spec) · OQ-n = story open question/assumption · D-n/Q-n = review findings from review-report.md*

<!-- Critical-gaps warning block — same rules as dev-spec.md: include ONLY for
     forced-draft runs after explicit user opt-in (US-W9 / NFR-14), listing the
     same Critical findings (identical set, US-T3 shared baseline). -->

**Story not yet ready — open Critical gaps**

{same content and wording as the dev-spec warning block}

## 1. Acceptance Criteria (Given/When/Then)

> One criterion per user-visible behavior. Concrete preconditions, triggers, and
> MEASURABLE expected outcomes. Each AC maps to its FR ID(s).
> - Story HAD acceptance criteria → refine each into GWT form. Criteria that cannot be
>   made testable are kept and flagged — never dropped.
> - Story had NO acceptance criteria → derive draft criteria; mark EVERY one
>   "draft — requires BA confirmation" (US-T2).
> - In forced-draft runs (Critical findings + opt-in, US-W9), ACs built on gapped areas
>   carry the marker "based on incomplete story input — pending BA clarification".

**AC-1** (maps to FR-1) — {optional short title}
- **Given** {concrete precondition}
- **When** {trigger / action}
- **Then** {measurable, observable expected outcome}
- Status: {Refined from story criterion #1 | draft — requires BA confirmation}
- Notes: {e.g., what measurable condition the original wording lacked; optional}

**AC-2** (maps to FR-2) — {…}

## 2. Test Scenario Outline

> Cover all three categories: Positive (happy paths), Negative (invalid input, error
> paths, unauthorized access), Boundary (limits, thresholds, empty/zero/max states).
> Every scenario maps to at least one FR/AC. Each row includes: scenario name,
> category, precondition, steps/trigger, expected result.

| ID | Scenario | Category | Precondition | Steps/Trigger | Expected Result | Maps to |
|----|----------|----------|--------------|---------------|-----------------|---------|
| TS-1 | {name} | Positive | {…} | {…} | {…} | FR-1, AC-1 |
| TS-2 | {name} | Negative | {…} | {…} | {…} | FR-2 |
| TS-3 | {name} | Boundary | {…} | {…} | {…} | FR-1, AC-3 |

## 3. Test Data Considerations

- {Notable data setups the scenarios require, e.g., "an account with an order in each
  status: Placed, Processing, Shipped, Delivered"}
- {Mark inferred setups with [assumption: OQ-n] where not stated in the story.}

## 4. Open Questions

> Behaviors that cannot be turned into a deterministic expected outcome without BA
> input. Use the SAME OQ IDs as the Developer Specification — one shared list, this
> section shows the test-blocking subset.

| ID | Question | Blocks scenario(s) |
|----|----------|--------------------|
| OQ-2 | {…} | TS-4, TS-7 |

## Appendix: Review Findings (Awareness)

> Same rules as dev-spec.md appendix: full-pipeline runs with NO Critical findings only.

| Finding | Severity | One-line summary |
|---------|----------|------------------|
| {…} | {…} | {…} |
```

---

## Consistency Requirements Before Writing Files (US-T3)

1. The FR set in `dev-spec.md` §2 and referenced in `qa-test-spec.md` is identical — same IDs, same meanings.
2. The Critical-gaps warning block lists the SAME Critical findings in both specs.
3. No statement in one spec may contradict the other spec's description of the same behavior. Cross-check before writing; if a contradiction is found, resolve it against the story text (or mark as assumption).
4. OQ IDs are shared: an item appearing in both specs keeps one ID.
5. Every output header labels the mode that produced it (US-W1), states whether the file was created or overwritten (US-W5), and records the exact filename written — including the suffixed name when a collision forced one (US-RL3).
6. The `Story` row is the identical canonical form in all three files (US-RL10), the `Story fingerprint` row is identical across all three files written from the same story text (NFR-20), and the `Mode` row is identical across all three files written in a run (US-RL12).
7. Every `D-n`/`Q-n` finding and every `S-n` suggestion carries an owner from `BA` / `PO` / `Tech` / `Business`; the Executive Summary's `Owner split` counts match the findings (NFR-19).
8. Every story acceptance criterion appears exactly once in the §3.3 remediation table, and the `Echoed:` count equals the number of `Q-n` IDs in the shared-gap mapping (NFR-21).
9. Every multi-perspective group in the shared-gap mapping carries ONE severity across its rows — no issue is Critical from one perspective and Major from the other (NFR-22).
10. Every suggestion carries `Rewrites:` (`ACn`, `ACn, ACm`, or `—`), every `Requires:` edge is acyclic, every contradiction between suggestions is declared with `Conflicts with:`, and the Work Queue lists every suggestion exactly once in an order that respects every `Requires:` edge (NFR-22).
11. The Gate & Next Step block splits the unique Criticals by owner, names the criteria that cannot be closed by editing the story alone, states the re-run condition, and offers the draft rewrite without writing it. The Assumptions block names every load-bearing review assumption, its owner and confirmation point, and the findings that change shape if it is wrong (NFR-23, NFR-24).
12. Every number outside a table (executive summary, owner split, action load, gate, work-queue header, gap-closure delta) was recomputed from the rows and agrees with them; no count is inherited from a previous draft (NFR-25).
13. The document contains no internal identifiers (`NFR-n`, step numbers, mode vocabulary); every reference resolves inside the document (NFR-26).
14. Every suggestion that presumes an undecided option carries `Assumes:`; every `Assumes:` target exists; no Assumptions row is in fact a decision a suggestion asks the reader to make (NFR-22, NFR-23).
