<sub>QAHunterDocumentation/BugReports</sub>

# Bug Reports
<img align="right" width="160" src="https://github.com/user-attachments/assets/316248df-35b7-4d5c-b43b-f485e5e1fa3c" alt="Test Documents">
Standardized defect reporting template for QA Hunter repository Issues. Every bug report is written as an actionable, self-contained specification designed for fast human triage and deterministic AI-assisted debugging. 

Reports follow a flat structure focused on four core principles: clear **What + Where + When** scoping in the summary, measurable **user or pipeline impact**, exact **module references** (`sources/`, `filters/`, `storage/`, `notifiers/`), and **hard evidence** (logs, timestamps, or Before/After visuals) to eliminate back-and-forth before fixing.


<br>

## Structure:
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

**AR:** What actually happens (with specific IDs/values).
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

<sub>[Home ›](https://github.com/irybrepo/QA-Hunter/wiki) [Repository ›](https://github.com/irybrepo) [Issues ›](https://github.com/irybrepo/QA-Hunter/issues)</sub>
