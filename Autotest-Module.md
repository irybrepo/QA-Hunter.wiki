# Autotests

<img align="right" width="120" alt="Autotest Module" src="https://github.com/user-attachments/assets/d9fe1060-da59-43b3-a72c-de27f17f6b17" />
QA Hunter includes a module of automated regression tests. Its goal is to verify every core module of the project so that errors are caught early.<br>The checks run automatically on every pull request to "main". They run again after the merge into "main".

The module grows step by step, filtering logic is covered first. The remaining areas are planned.

**Table of Contents**

- [Purpose ›](#purpose)
- [Coverage Roadmap ›](#coverage-roadmap)
- [How to Run ›](#how-to-run)
- [Rules for New Tests ›](#rules-for-new-tests)

## Purpose

> **Regression Protection**<br>
> Catch unintended changes in project behavior before they reach subscribers.

> **Offline Execution**<br>
> Tests never call live job boards. Network requests are mocked.

> **Current Behavior as Baseline**<br>
> Tests describe how the code works today. A passing test does not mean that a rule is final.

## Coverage Roadmap

Status as of 23 Dec 2026: 30 tests on "main".

<img width="860" alt="image" src="https://github.com/user-attachments/assets/094833bf-f83d-42c1-852e-1080103cc5aa" />


| Area | Module | What is verified | Status |
| :--- | :--- | :--- | :--- |
| Deduplication | "filters/deduplicate.py" | Duplicates by title with company regardless of letter case | Done |
| Role matching | "filters/qa_filter.py" | QA titles pass while developer or automation titles are rejected | Done |
| Freshness | "filters/qa_filter.py" | 14-day boundary for job age | Done |
| Location | "filters/qa_filter.py" | Remote rules with office restrictions | Done |
| RemoteOK parser | "sources/remoteok.py" | Data normalization with HTTP error handling | Done |
| Sent jobs history | "storage/history.py" | Saved history prevents repeated alerts | Planned |
| Telegram delivery | "notifiers/telegram.py" | Messages are delivered without repeats | Planned |
| Source health | "storage/health.py" | Admin alerts appear when a source breaks | Planned |
| Other 17 parsers | "sources/" | Vacancies are parsed from saved responses | Planned |
| Full pipeline | "main.py" | Modules work together in a dry run | Planned |

## How to Run

~~~bash
pip install -r requirements-dev.txt
pytest -v
~~~

GitHub Actions runs the same suite through [tests.yml ›](https://github.com/irybrepo/QA-Hunter/blob/main/.github/workflows/tests.yml). The scheduled scraper in "hunt.yml" does not run tests.

## Rules for New Tests

> **Location**<br>
> Mirror the source structure inside "tests/". For example, tests for "storage/" belong in "tests/storage/".

> **Isolation**<br>
> Mock all network calls. Use "tmp_path" for files so that real history stays unchanged.

> **Stable Dates**<br>
> Calculate dates relative to the current time when testing freshness.

> **Meaningful Checks**<br>
> A test should fail if the rule it covers is removed.

> **Status Updates**<br>
> Change "Planned" to "Done" after the related pull request is merged.

<hr>

<sub>[Home ›](https://github.com/irybrepo/QA-Hunter/wiki) &nbsp;&nbsp;&nbsp; [Test Strategy ›](https://github.com/irybrepo/QA-Hunter/wiki/Test-Strategy) &nbsp;&nbsp;&nbsp; [Issues ›](https://github.com/irybrepo/QA-Hunter/issues)</sub>