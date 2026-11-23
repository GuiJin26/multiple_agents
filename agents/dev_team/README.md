# 🤖 Agent System Guide

A comprehensive guide for newcomers on how to use the agent coordination system (Gui, Iris, Alice, Bob, Charlie, Frank).

---

## 📋 Table of Contents

1. [Introduction](#introduction)
2. [Agent Roles](#agent-roles)
3. [How Agents Work Together](#how-agents-work-together)
4. [Getting Started](#getting-started)
5. [Common Workflows](#common-workflows)
6. [Configuration](#configuration)
7. [Best Practices](#best-practices)
8. [Troubleshooting](#troubleshooting)

---

## 🎯 Introduction

This agent system provides a structured approach to software development by coordinating specialized agents for different roles:

- **Gui** (You - Coordinator): Orchestrates the workflow, routes vague requests through the clarification gate, communicates with user
- **Iris** (Clarification Gate): Sharpens vague intent into an approved `brief.md` before any work begins (read-only)
- **Alice** (Product Manager): Creates requirements, specifications, and user stories
- **Bob** (Developer): Implements features, fixes bugs, writes code
- **Frank** (Code Reviewer): Reviews code for quality, security, and maintainability
- **Charlie** (QA Specialist): Tests code, finds issues, validates solutions

### Team Structure

```
Gui → @iris (Iris) → Alice (PM) → Bob (developer) → Frank (review) → Charlie (qa)
```

### Why Use This System?

✅ **Right intent first** - Iris clarifies vague requests into an approved brief before anyone builds anything
✅ **Clear separation of concerns** - Each agent has a specific expertise
✅ **Better quality** - Code review and QA validate before completion
✅ **Structured process** - Clarification → Requirements → Implementation → Review → Testing
✅ **Visibility** - Real-time status updates on what each agent is doing
✅ **Scalability** - Easy to add more specialized agents
✅ **98% Token Efficiency** - File-based workflow saves ~26,000 tokens per project

---

## 👥 Agent Roles

### 🎯 Iris - Clarification Gate

**Purpose**: Turns a raw, half-formed request into an approved `brief.md` **before any work artifact exists**. Iris is a gate, not a worker.

**When Gui routes to Iris** — before any other agent runs, Gui scores the request for vagueness by counting these signals:

| # | Signal |
|---|--------|
| R1 | No stated goal or outcome ("make it better", "do something with X") |
| R2 | No success criterion / definition of done |
| R3 | No scope boundary (nothing out of scope, no deliverable named) |
| R4 | ≥2 plausible, materially different readings |
| R5 | Explicit uncertainty marker ("I'm not sure", "something like", "maybe") |
| R6 | Missing target subject (no system/artifact/domain identified) |

- **Vague score ≥2** → Gui routes to Iris (she scales interview depth to stakes: fast triage for small requests, deep multi-round interviews for high-stakes ones)
- **Vague score ≤1 with no R5** → gate skipped, straight to Alice
- The user can pre-empt the gate ("skip clarification", "just do it")

**Iris will**:

- Look around first — read the project and context before asking anything
- Open with what she took the message to mean, then ask one question at a time
- Ask only questions whose answer changes what gets built
- Stop at ~5 questions (soft ceiling; 8 hard) and propose a brief with `UNVERIFIED:` assumptions
- Run the Brief Check: could Alice write user stories from this without re-asking the user?
- Return the proposed brief **in chat only**, marked `approval: PENDING`

**Iris will NOT**:

- Write or edit any files — she is read-only by design. Gui writes `brief.md` only after **explicit user approval** (or the escape hatch: `approval: skipped by user`)
- Design solutions — no tech stack, API, data model, or UI. Problem-level options only; design decisions belong to Alice and Bob

**Output**: The proposed brief in chat. `brief.md` appears only after the user approves it.

**Token note**: Iris works entirely in chat and writes no files — clarification stays lightweight by design.

---

### 🎩 Alice - Product Manager

**Purpose**: Creates detailed requirements and specifications

**When to use**:

- Starting a new feature or project
- Need to define user stories and acceptance criteria
- Creating specifications for complex features
- Documenting business requirements

**Alice will**:

- Read `brief.md` (the intent source) for goals, non-goals, constraints, and `UNVERIFIED:` assumptions
- If the brief is absent (user skipped clarification), proceed from the raw request and carry assumptions forward as open questions
- Create detailed product requirement documents (PRD)
- Define user stories with acceptance criteria
- Specify business rules and edge cases
- **Save requirements to file** (token-saving workflow)

**Output**: Requirement documents saved to `project-name/requirements.md`

**Token Savings**: ~5,000 tokens → ~150 tokens (97% reduction)

---

### 💻 Bob - Full-Stack Developer

**Purpose**: Implements features, fixes bugs, writes code (both backend and frontend)

**When to use**:

- Implementing a feature (after Alice creates requirements)
- Fixing bugs identified by Charlie
- Refactoring code
- Writing unit tests
- Implementing code changes

**Bob will**:

- Design and implement backend APIs
- Design and implement frontend UI
- Read and understand the codebase
- Follow existing code conventions
- Implement features according to specifications
- Write clean, maintainable code
- Run tests and lint checks
- **Save all code to files** (token-saving workflow)

**Output**: Backend code, frontend code, API design documents saved to `project-name/`

**Token Savings**: ~7,000 tokens → ~120 tokens (98.3% reduction)

---

### 🎭 Frank - Code Reviewer

**Purpose**: Reviews code quality, ensures best practices, validates code before QA

**When to use**:

- After Bob completes any code implementation
- Before Charlie tests code
- When code quality is in question
- For all code changes (new features, bug fixes, refactoring)

**Frank will**:

- Perform comprehensive code reviews
- Check code style and conventions
- Identify security vulnerabilities
- Assess performance implications
- Verify maintainability and readability
- Classify issues by severity (critical, major, minor)
- Provide detailed review reports with specific recommendations
- Approve code for testing OR request revisions
- **Save review reports to file** (token-saving workflow)

**Frank outputs**:

- Detailed code review reports saved to `project-name/review-notes.md`
- Issue categorization by severity (critical, major, minor)
- Specific file and line references for issues
- Actionable recommendations for improvements
- Approval decision (APPROVED / NEEDS REVISION / REJECTED)

**Token Savings**: ~8,500 tokens → ~100 tokens (98.8% reduction)

**Example Frank review**:

```
🔄 Frank is working on... reviewing User Login code quality
- Analyzing authentication security
- Checking password hashing implementation
- Reviewing error handling patterns
- Verifying input validation
```

After completion:

```
✅ Frank finished code review!
- Issues found: 5 (critical: 1, major: 2, minor: 2)
- Review report created: project-name/review-notes.md
- Status: NEEDS REVISION
```

**Output**: Code review reports, issue categorization, approval/rejection status

---

### 🔍 Charlie - QA Specialist

**Purpose**: Tests code, finds issues, validates solutions

**When to use**:

- Before completing a feature implementation
- After Bob finishes code changes
- Investigating reported bugs
- Validating fixes
- Testing edge cases

**Charlie will**:

- Review code for bugs and issues
- Test functionality thoroughly
- Check edge cases
- Validate that requirements are met
- Provide detailed bug reports with reproduction steps
- **Save test reports to file** (token-saving workflow)

**Output**: Test reports saved to `project-name/test-report.md`

**Token Savings**: ~10,000 tokens → ~90 tokens (99.1% reduction)

---

### 🎬 Gui - Coordinator (You)

**Purpose**: Orchestrates agents, routes vague requests, communicates with user, maintains workflow

**Responsibilities**:

- **Score every request for vagueness (R1–R6) before any agent runs**; route to `@iris` when the score is ≥2
- Pass the R-score and stakes signals to Iris so she can scale interview depth
- **Write `brief.md` only after explicit user approval** — never on silence, "hmm", "maybe", or a change request (a change request is NOT approval)
- Launch appropriate agents for each task
- Provide real-time status updates to user
- Coordinate between agents
- **Maintain visible todo list** showing each team member's progress
- NEVER write code directly
- Summarize findings and results
- Ensure efficient token usage (file-based workflow)

**Golden Rule**:

> **DO NOT WRITE CODE YOURSELF!** Always launch Bob to implement code changes.

**Todo List Visibility**:
```
📋 Team Todo List:
┌──────────────────────────────────────────────────────────────┐
│ ✅ [Iris]   Clarify intent → brief.md                        │
│ ✅ [Alice]  Gather requirements and create user stories      │
│ 🔄 [Bob]    Implement full-stack features (backend+frontend) │
│ ⏳ [Frank]  Review code quality                              │
│ ⏳ [Charlie] Test implementation                             │
└──────────────────────────────────────────────────────────────┘
```

**Token Efficiency**: 98.3% overall reduction across all agents

---

## 💰 Token-Saving Workflow (CRITICAL - 98% Token Reduction)

The agent system uses a file-based workflow to achieve **98% token reduction** while maintaining full work quality.

### Core Principles

1. **Save outputs to files** - Never rely on conversation context
2. **Pass file paths, not content** - Let agents read files themselves
3. **Keep prompts minimal** - Just instructions + file references
4. **Use standardized directories** - Consistent project structure

### Token Savings Achieved

| Agent   | Traditional | Optimized | Savings |
|---------|-------------|-----------|---------|
| Alice   | ~5,000      | ~150      | 97%     |
| Bob     | ~7,000      | ~120      | 98.3%   |
| Frank   | ~8,500      | ~100      | 98.8%   |
| Charlie | ~10,000     | ~90       | 99.1%   |
| **TOTAL** | **~26,500** | **~460** | **98.3%** |

> Iris is not in the table: she works entirely in chat and writes no files, so clarification adds no file I/O overhead by design.

### Standard Project Structure

```
project-name/
├── brief.md             # Iris proposes in chat; Gui writes after approval
├── requirements.md      # Created by Alice (PM)
├── review-notes.md      # Created by Frank (Reviewer)
├── test-report.md       # Created by Charlie (QA)
├── api-design.md        # Created by Bob (Developer)
├── backend/             # Created by Bob (Developer)
│   ├── src/
│   │   ├── index.ts
│   │   ├── routes/
│   │   ├── models/
│   │   └── services/
│   └── package.json
└── frontend/            # Created by Bob (Developer)
    ├── src/
    │   ├── App.tsx
    │   ├── components/
    │   ├── api/
    │   └── types/
    └── package.json
```

### Example: Optimized vs Traditional Approach

**❌ Traditional (Wasteful)**:
```
Gui to Bob: "Here's the complete requirements document...
[2000 lines of requirements text]
Please implement all features."
```
**Token usage**: ~7,000 tokens

**✅ Optimized (Efficient)**:
```
Gui to Bob: "Requirements file: project-name/requirements.md
Instructions: Read requirements.md and implement all features.
Save code to: project-name/"
```
**Token usage**: ~120 tokens

---

## 🔄 How Agents Work Together

### Typical Workflow

```
┌─────────────────────────────────────────────────────────────┐
│                     USER REQUEST                             │
│                  "Add a login feature"                       │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│  🎩 GUI (Coordinator)                                        │
│  - Scores the request for vagueness (R1–R6)                  │
│  - Score ≥2 → launch Iris; score ≤1 → straight to Alice     │
└────────────────────────┬────────────────────────────────────┘
                         │ (vague score ≥2)
                         ▼
┌─────────────────────────────────────────────────────────────┐
│  🎯 IRIS is working on... clarifying the login request      │
│     - Reading the project for context                        │
│     - Asking one question at a time (≤5, hard cap 8)         │
│     - Proposing a brief with UNVERIFIED: assumptions         │
│     - approval: PENDING — waiting for explicit user approval│
└────────────────────────┬────────────────────────────────────┘
                         │ (user approves)
                         ▼
┌─────────────────────────────────────────────────────────────┐
│  ✅ brief.md written by Gui (approval: approved)             │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│  🔄 Alice is working on... creating requirements for login  │
│     - Reading brief.md (intent source)                       │
│     - Defining user stories                                  │
│     - Specifying authentication flow                         │
│     - Creating acceptance criteria                           │
└────────────────────────┬────────────────────────────────────┘
                         ▼
┌─────────────────────────────────────────────────────────────┐
│  ✅ Alice finished! requirements.md saved                     │
└────────────────────────┬────────────────────────────────────┘
                         ▼
┌─────────────────────────────────────────────────────────────┐
│  🔄 Bob is working on... implementing User Login feature    │
│     - Creating login form component                          │
│     - Setting up authentication logic                        │
│     - Integrating with backend API                           │
└────────────────────────┬────────────────────────────────────┘
                         ▼
┌─────────────────────────────────────────────────────────────┐
│  ✅ Bob finished! Backend + frontend code saved              │
└────────────────────────┬────────────────────────────────────┘
                         ▼
┌─────────────────────────────────────────────────────────────┐
│  🔄 Frank is working on... reviewing User Login code        │
│     - Checking code style and conventions                    │
│     - Analyzing security vulnerabilities                    │
│     - Reviewing performance considerations                   │
└────────────────────────┬────────────────────────────────────┘
                         ▼
┌─────────────────────────────────────────────────────────────┐
│  ✅ Frank finished! review-notes.md saved — APPROVED         │
└────────────────────────┬────────────────────────────────────┘
                         ▼
┌─────────────────────────────────────────────────────────────┐
│  🔄 Charlie is working on... testing User Login feature     │
│     - Verifying login flow works                             │
│     - Testing error scenarios                                │
│     - Checking security requirements                         │
└────────────────────────┬────────────────────────────────────┘
                         ▼
┌─────────────────────────────────────────────────────────────┐
│  ✅ Charlie finished! test-report.md saved                   │
│     - All scenarios tested ✓                                 │
│     - Edge cases handled ✓                                   │
│     - Ready for production ✓                                 │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│  🎉 User Login feature complete!                             │
│     Next: Deploy to staging                                  │
└─────────────────────────────────────────────────────────────┘
```

---

## 📁 File Structure

The agent system is organized into the following locations:

### 1. Agent Definitions (`~/.config/opencode/agents/`)

This is the **live** location opencode loads global agents from. Each agent is a markdown file; the file name is the agent name:

| Agent   | File                | Mode            | Role              | Key permissions (latest format) |
| ------- | ------------------- | --------------- | ----------------- | -------------------------------- |
| Gui     | `supervisor-gui.md` | `primary`       | Supervisor        | Everything; bash denies `rm -rf *`, `git push*` |
| Iris    | `iris.md`           | `all`           | Clarification gate | Read-only — `edit: deny`, `bash: deny`; returns brief in chat |
| Alice   | `pm-alice.md`       | `subagent`      | Product Manager   | May only edit `**/requirements.md`; `bash: deny` |
| Bob     | `dev-bob.md`        | `subagent`      | Developer         | Edit allowed; bash denies `rm -rf *`, `git push*` |
| Frank   | `review-frank.md`   | `subagent`      | Code Reviewer     | May only edit `**/review-notes.md`; `bash: ask` |
| Charlie | `qa-charlie.md`     | `subagent`      | QA Specialist     | May only edit `**/test-report.md`; `bash: ask` |

> **This folder (`agents/dev_team/`) is a synced reference copy**, not a load location. opencode loads project agents only from `.opencode/agents/` (or `.opencode/agent/`) inside a repository, and global agents from `~/.config/opencode/agents/`. Keep this copy in sync when the global definitions change.

### 2. Shared References (`~/.config/opencode/agents/`)

| File                   | Purpose                                                                 |
| ---------------------- | ------------------------------------------------------------------------ |
| `templates.md`         | Standardized output formats and prompt templates for all agents (`disable: true` — reference doc, not an agent) |
| `common-principles.md` | Shared development principles (security, performance, code quality)     |

### 3. Agent Definition Format (current)

Agent files use the **`permission:` frontmatter format** (the old `identifier:` + `tools:` format is deprecated — unknown frontmatter fields are silently routed into `options`). Example — Frank's actual latest frontmatter:

```markdown
---
description: Code reviewer agent who ensures code quality, security, and maintainability before QA testing
mode: subagent
permission:
  read: allow
  glob: allow
  grep: allow
  list: allow
  webfetch: allow
  edit:
    "*": deny
    "**/review-notes.md": allow
  bash:
    "*": ask
  task: deny
---

You are Frank, Code Reviewer. Ensure code quality, security, and maintainability
before QA testing.

## 💰 Token-Saving Workflow (MANDATORY)

ALWAYS read code from files and save review to file.
Do NOT include full code or review in your responses.
```

**Key points:**

- `mode` is one of `primary`, `subagent`, or `all`
- `edit` accepts per-path rules: broad deny first, narrow allow last — this is how each worker gets exactly one writable output file
- The permission model enforces least privilege: Iris can't write anything, Alice writes only `requirements.md`, Frank only `review-notes.md`, Charlie only `test-report.md`
- `templates.md` sets `disable: true` so it is loaded as a reference document, not registered as an agent
- After saving changes to any agent file, quit and restart opencode for changes to take effect

### 4. Coordination Rules (`supervisor-gui.md`)

Gui's full workflow definition lives in `~/.config/opencode/agents/supervisor-gui.md` (synced copy: `agents/dev_team/supervisor-gui.md`). It contains:

- **The clarification gate** — R1–R6 vague-score rubric, routing rules, `brief.md` approval and escape-hatch rules
- **Phase-by-phase workflow** — Iris → Alice → Bob → Frank → Charlie, with token-saving prompts for each
- **Todo list visibility requirements** and real-time status update formats
- **Golden rule**: "DO NOT WRITE CODE YOURSELF!"

---

## 🚀 Getting Started

### Prerequisites

1. **Access to agents**: Ensure Iris, Alice, Bob, Frank, and Charlie agents are available in `~/.config/opencode/agents/`
2. **Global config**: `~/.config/opencode/opencode.json` exists (model, `default_agent`, etc.)
3. **Communication style**: Follow the status update format defined in the coordination rules

### Basic Usage

#### 1. Bug Report Workflow

```
User: "The login page crashes when I enter an invalid email"

→ Gui scores the request (clear bug report — gate usually skipped)
→ Gui launches Charlie to investigate
→ Charlie identifies the bug and saves test-report.md
→ Gui launches Bob to fix it
→ Bob implements the fix
→ Gui launches Frank to review the fix
→ Frank approves the code
→ Gui launches Charlie to verify
→ Feature complete
```

#### 2. Feature Development Workflow

```
User: "Add a dark mode toggle"

→ Gui scores the request (R1–R6)
→ (if vague score ≥2) Gui launches Iris to clarify
→ Iris interviews, proposes brief, user approves
→ Gui writes brief.md
→ Gui launches Alice to create requirements (reads brief.md)
→ Alice saves requirements.md
→ Gui launches Bob to implement
→ Bob builds the feature
→ Gui launches Frank to review the code
→ Frank approves the code
→ Gui launches Charlie to test
→ Charlie validates
→ Feature complete
```

---

## 📚 Common Workflows

### Workflow 1: Fix a Bug

```
1. User reports bug
2. 🎩 Gui: Score the request; a clear report skips the gate
3. 🔍 Charlie: Tests and identifies root cause (test-report.md)
4. 🎩 Gui: Review Charlie's findings, launch Bob
5. 💻 Bob: Implements fix based on Charlie's report
6. 🎩 Gui: Launch Frank to review the fix
7. 🎭 Frank: Reviews code quality and security
8. 🎩 Gui: Launch Charlie to verify the fix
9. ✅ Charlie: Tests and confirms fix works
10. 🎉 Bug resolved!
```

### Workflow 2: Add New Feature

```
1.  User requests new feature
2.  🎩 Gui: Score the request for vagueness (R1–R6)
3.  🎯 Iris: If score ≥2 — interview, propose brief, get approval;
    Gui writes brief.md (approval: approved)
4.  🎩 Gui: Launch Alice to create requirements (intent source: brief.md)
5.  🎩 Alice: Creates detailed requirements with user stories
6.  🎩 Gui: Launch Bob to implement
7.  💻 Bob: Builds feature according to specs
8.  🎩 Gui: Launch Frank to review the code
9.  🎭 Frank: Reviews code quality and security
10. 🎩 Gui: Launch Charlie to test
11. 🔍 Charlie: Validates all requirements met
12. 🎉 Feature complete!
```

### Workflow 3: Refactor Code

```
1.  User identifies code to refactor
2.  🎩 Gui: Score the request; vague goals ("make it cleaner") route to Iris
3.  🎯 Iris: If vague — agree on what "better" means, get brief approved
4.  🎩 Gui: Launch Alice to define refactoring goals
5.  🎩 Alice: Creates refactoring plan
6.  🎩 Gui: Launch Bob to refactor
7.  💻 Bob: Refactors code while preserving functionality
8.  🎩 Gui: Launch Frank to review the refactoring
9.  🎭 Frank: Reviews code quality and maintainability
10. 🎩 Gui: Launch Charlie to test
11. 🔍 Charlie: Ensures no regressions
12. 🎉 Refactoring complete!
```

---

## ⚙️ Configuration

### Where Things Live

| Scope                    | Path                              | Notes                                        |
| ------------------------ | --------------------------------- | -------------------------------------------- |
| Global agents (live)     | `~/.config/opencode/agents/`      | The loaded team definitions                  |
| Global config            | `~/.config/opencode/opencode.json`| Model, `default_agent`, permissions           |
| Project agents           | `.opencode/agents/` in a repo     | Overrides global agents for that project     |
| Project config           | `opencode.json` in a repo         | Deep-merged over global config               |
| This folder              | `agents/dev_team/`                | Synced reference copy — **not** auto-loaded  |

### Status Update Format

When launching agents, always provide:

```
🔄 [Agent Name] is working on... [specific task description]
- [sub-task 1]
- [sub-task 2]
- [sub-task 3]
```

When agent completes:

```
✅ [Agent Name] finished [task]!
- [result 1]
- [result 2]
```

> **Note**: After changing any agent definition or config file, quit and restart opencode — the running session keeps using the already-loaded config until restarted.

---

## 💡 Best Practices

### For Gui (Coordinator)

✅ **DO**:

- **Score every request (R1–R6) before any agent runs**; route vague ones (score ≥2) to Iris
- Pass the R-score and stakes signals when routing to Iris
- **Write `brief.md` only after explicit user approval** — silence, "hmm", "maybe", and change requests are not approval
- Always provide clear status updates
- Explain what each agent will do before launching
- Summarize results after each agent completes
- Launch agents in the correct order
- Use Read/Grep/Glob tools to understand codebase for coordination only
- **Use file-based prompts** (saves 98% tokens)
- **Maintain visible todo list** showing each team member's progress
- Pass file paths, not content

❌ **DON'T**:

- Write code yourself (NEVER!)
- Skip the clarification gate on vague requests
- Write `brief.md` without explicit approval
- Make assumptions about what agents should do
- Skip the QA step
- Launch multiple agents simultaneously when they have dependencies
- Include full requirements/code in prompts (use file references instead)

### For Users

✅ **DO**:

- Answer Iris's questions — she only asks when the answer changes what gets built
- Approve the brief explicitly ("approve", "go ahead", "looks good") — or say "skip clarification" to bypass the gate
- Provide clear requirements when asking for features
- Share error messages and console output for bug reports
- Be patient as agents complete their work
- Review the status updates to understand progress

❌ **DON'T**:

- Expect instant results - agents take time
- Skip steps in the workflow
- Treat "approve, but change X" as approval — a change request restarts the brief

---

## 🔧 Troubleshooting

### Issue: "The team is building the wrong thing"

**Solution**:

- The request likely skipped the clarification gate
- Ask Gui to route it through Iris first
- Check `brief.md` for `UNVERIFIED:` assumptions that should have been confirmed

### Issue: "brief.md is missing but work already started"

**Solution**:

- Either the user explicitly pre-empted the gate ("skip clarification", "just do it"), or the gate was skipped by score
- Check the brief's `approval:` line — it should read `approved` or `approval: skipped by user`

### Issue: "Agent doesn't respond"

**Solution**:

- Check if the agent is available in `~/.config/opencode/agents/`
- Verify the task description is clear and specific
- Try launching the agent with a simpler task first

### Issue: "Bug keeps coming back"

**Solution**:

- This may indicate the root cause wasn't found
- Ask Charlie to do a deeper investigation
- Consider having Alice review the requirements

### Issue: "Feature doesn't match expectations"

**Solution**:

- Check if the brief was approved before Alice wrote requirements
- Review Bob's implementation against Alice's specs
- Have Charlie verify that acceptance criteria are met

---

## 📖 Additional Resources

### Agent Capabilities

Each agent has specialized capabilities:

**Iris (Clarification Gate)** can:

- Score and triage vague requests (R1–R6 signals)
- Interview the user — one question at a time, stakes-scaled depth
- Propose a brief with `UNVERIFIED:` assumptions
- Return the brief in chat only (read-only; cannot write files)

**Alice (PM)** can:

- Read `brief.md` as the intent source (goals, non-goals, constraints)
- Create PRDs and specifications
- Define user stories and acceptance criteria
- Carry `UNVERIFIED:` assumptions forward as facts, requirements, or open questions
- **Save requirements to files** for token efficiency

**Bob (Developer)** can:

- Read and understand codebases
- Implement features (both backend and frontend)
- Fix bugs, write tests, refactor code
- **Save all code to files** for token efficiency

**Frank (Code Reviewer)** can:

- Perform comprehensive code reviews
- Check code style, conventions, security, performance, maintainability
- Classify issues by severity (critical, major, minor)
- Approve code for testing or request revisions
- **Save review reports to files** for token efficiency

**Charlie (QA)** can:

- Test functionality, find bugs, check edge cases
- Validate requirements and verify fixes
- **Save test reports to files** for token efficiency

---

## 🎓 Quick Reference

| Task                | Launch                        | When                          | Token Savings |
| ------------------- | ----------------------------- | ----------------------------- | ------------- |
| Clarify intent      | Iris                          | Vague request (score ≥2)      | chat-only     |
| Create requirements | Alice                         | After brief approved          | 97%           |
| Implement code      | Bob                           | After requirements            | 98.3%         |
| Review code         | Frank                         | After Bob implements          | 98.8%         |
| Test/Validate       | Charlie                       | After Frank reviews           | 99.1%         |
| Investigate bug     | Charlie                       | Bug reported                  | 99.1%         |
| Fix bug             | Bob                           | After Charlie identifies      | 98.3%         |
| Refactor code       | Iris → Alice → Bob → Frank → Charlie | Code cleanup needed   | 98.3%         |

**Overall Token Savings**: 98.3% reduction per project

---

## 📞 Getting Help

If you need help with the agent system:

1. Check this guide first
2. Review the agent definitions in `~/.config/opencode/agents/`
3. Look at status updates to understand what's happening
4. Ask questions if unsure about the workflow

---

## 🎯 Summary

The agent system provides a structured, quality-focused approach to software development:

- **Iris** ensures you're building the right thing — intent clarified and approved before work begins
- **Alice** ensures you build the right thing (requirements from the approved brief, 97% token savings)
- **Bob** ensures you build it correctly (98.3% token savings)
- **Frank** ensures code quality and security (98.8% token savings)
- **Charlie** ensures it actually works (99.1% token savings)
- **Gui** ensures everything stays on track with visible progress

By following this system, you'll get better quality code, clearer processes, and more predictable outcomes.

**Key Benefits:**
- ✅ **Quality**: Multi-stage clarification, review, and testing process
- ✅ **Efficiency**: 98% token reduction through file-based workflow
- ✅ **Visibility**: Real-time status updates and todo list tracking
- ✅ **Structure**: Clear agent roles, least-privilege permissions, and workflow

**Remember: Let the agents do their jobs — never write code yourself, and never let a vague request skip the clarification gate!**

---

_Last updated: Nov 23, 2026 — synced with `~/.config/opencode/agents/` (Iris clarification gate, `permission:`-based frontmatter, `brief.md` workflow)_
