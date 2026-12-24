<sub>QAHunterDocumentation/IssueTemplates</sub>

# Issue Templates
<img align="right" width="160" src="https://github.com/user-attachments/assets/316248df-35b7-4d5c-b43b-f485e5e1fa3c" alt="Test Documents">
Standardized ticket templates for QA Hunter repository Issues. Every bug report or engineering task is written as an actionable, self-contained specification designed for fast triage, clear scoping, and predictable delivery. <br><br>

Templates follow a flat structure focused on measurable **user or pipeline impact**, exact **module references** (`sources/`, `filters/`, `storage/`, `notifiers/`, `tests/`), **hard evidence** for defects, **verifiable acceptance criteria** for tasks.

<br>

## Bug Report Template
<br><br>
**Summary:** [ENV PROD/PR][Module] What happens + Where + When (under what condition)

**Impact:** How this affects end users, data quality, or business metrics.

**Environment:**
- Modules: path/to/file.py, path/to/module.py
- Trigger: Scheduled run / Local execution
- Source: External service or platform (if applicable)

**Preconditions:**
- System state or config required before reproducing;

**STR:**
1. Exact command or user action to trigger the flow;
2. Where to inspect logs, payload, or UI output;
3. Final verification step.

[Attach Before/After screenshot or log snippet here]

**AR:** What actually happens (with specific IDs/values).<br>
**ER:** What should happen according to requirements.

**Evidence:**
- Reference URL / ID: link or entity ID
- Timestamp: YYYY-MM-DD HH:MM UTC (if applicable)
- Mismatch: expected value vs actual output

**Notes:** Additional context, suspected module, API parameter, logic flaw to speed up debugging.

---
**Severity:** Low / Medium / High / Critical<br>
**Priority:** Low / Medium / High

<br>

## Task and Improvement Template
<br><br>
**Title:** [Area] Actionable summary of task or improvement

**Context:**
Short explanation of current gap, technical debt, or business value behind this task.

**Scope:**
- Concrete deliverable or module update;
- Second deliverable or file change;
- Verification or documentation update.

**Technical Details:**
- Architectural constraints, offline execution rules, or target directories;
- Dependencies, fixtures, or CI workflow requirements.

**Acceptance Criteria:**
1. First verifiable condition confirming task completion;
2. Second verifiable condition with expected command or output;
3. Confirmation that existing core pipeline remains unaffected.

---
**Priority:** Low / Medium / High

<br><br>

# DEFINITION OF READY / DONE
<img align="right" width="270" alt="Info" src="https://github.com/user-attachments/assets/d7557e93-9bcf-450c-8162-8464c76d9d49" />**QA Hunter** project issues/topics may use terms such as # **Definition of Ready (DoR)** and **Definition of Done (DoD)**<br>
<br>`Idea → Ready ✅ → In progress → Done ✅`<br>
**Question: can we start?**



**Contents**
- [The idea](#the-idea)
- [Definition of Ready](#definition-of-ready)
- [Definition of Done](#definition-of-done)


## Definition of Ready


- [ ] **Clear.** The title and the problem are easy to understand.
- [ ] **Scope.** We know what to change.
- [ ] **Testable.** Acceptance criteria tell us how to check the result.
- [ ] **Small.** It fits in one Pull Request.
- [ ] **Resources.** We have the people, tools and access we need.
- [ ] **Test basis.** We have the requirements to test against.
- [ ] **Test data and environment.** They are available.
- [ ] **Stable start.** Smoke tests pass on `main`.
- [ ] **Sorted.** It has a type, a priority and an owner, and it is on the Roadmap board.

For a bug, also add:

- [ ] **Steps to reproduce.**
- [ ] **Expected and actual result.**

❌ One box is empty? Dont start! Fill it first.

## Definition of Done

**Question: can we finish?**

- [ ] **It works.** All acceptance criteria are met.
- [ ] **Reviewed.** Code and documents were checked (static testing).
- [ ] **Tested.** All planned tests were run.
- [ ] **Covered.** New or changed logic has tests.
- [ ] **Regression.** Automated regression tests and GitHub Actions checks pass.
- [ ] **Defects reported.** Every found bug has an Issue.
- [ ] **No serious bugs.** No open critical or high bugs from this task.
- [ ] **No secrets.** No tokens or passwords in the code.
- [ ] **Documented.** README or Wiki is updated, if behavior changed.
- [ ] **Delivered.** The code is merged into `main` and the Issue is closed.

❌ One box is empty? The task is NOT done.
