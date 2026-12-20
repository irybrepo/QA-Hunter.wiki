<sub>QAHunterDocumentation/IssueTemplates</sub>

# Issue Templates
<img align="right" width="160" src="https://github.com/user-attachments/assets/316248df-35b7-4d5c-b43b-f485e5e1fa3c" alt="Test Documents">
Standardized ticket templates for QA Hunter repository Issues. Every bug report or engineering task is written as an actionable, self-contained specification designed for fast triage, clear scoping, and predictable delivery. <br><br>

Templates follow a flat structure focused on measurable **user or pipeline impact**, exact **module references** (`sources/`, `filters/`, `storage/`, `notifiers/`, `tests/`), **hard evidence** for defects, and **verifiable acceptance criteria** for tasks.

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

<br>

<sub>[Home ›](https://github.com/irybrepo/QA-Hunter/wiki) [Repository ›](https://github.com/irybrepo) [Issues ›](https://github.com/irybrepo/QA-Hunter/issues)</sub>
