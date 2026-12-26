# Autotests

<img align="right" width="85" alt="Autotest Module" src="https://github.com/user-attachments/assets/d9fe1060-da59-43b3-a72c-de27f17f6b17" />

QA Hunter includes a module of **automated regression tests**. Its goal is to verify every core module of the project so that errors are caught early.<br>The checks run automatically on every pull request to "main". They run again after the merge into "main".

The module grows step by step. Filters, storage, Telegram delivery, three parsers and the dry run pipeline are covered. The remaining parsers are planned.

**Table of Contents**

- [Goal ›](#goal)
- [Coverage Roadmap ›](#coverage-roadmap)
- [How to Run ›](#how-to-run)
- [Rules for New Tests ›](#rules-for-new-tests)

## Goal

> **Regression Protection**<br>
> Catch unintended changes in project behavior before they reach subscribers.

> **Offline Execution**<br>
> Tests never call live job boards. Network requests are mocked.

> **Current Behavior as Baseline**<br>
> Tests describe how the code works today. A passing test does not mean that a rule is final.

## Coverage Roadmap

Status as of 26 Dec 2026: 139 tests in PROD.

| Area | Module | What is verified | Tests | Status |
| :--- | :--- | :--- | :--- | :--- |
| Deduplication | "filters/deduplicate.py" | Duplicates by title with company regardless of letter case | [test_deduplicate.py ›](https://github.com/irybrepo/QA-Hunter/blob/main/tests/filters/test_deduplicate.py) | Done |
| Role matching | "filters/qa_filter.py" | QA titles pass while developer, automation and hardware titles are rejected | [test_qa_filter.py ›](https://github.com/irybrepo/QA-Hunter/blob/main/tests/filters/test_qa_filter.py) | Done |
| Freshness and dates | "filters/qa_filter.py" | 14-day boundary and supported date formats | [test_qa_filter.py ›](https://github.com/irybrepo/QA-Hunter/blob/main/tests/filters/test_qa_filter.py) | Done |
| Location | "filters/qa_filter.py" | Remote rules, office restrictions and blocked locations | [test_qa_filter.py ›](https://github.com/irybrepo/QA-Hunter/blob/main/tests/filters/test_qa_filter.py) | Done |
| Priority | "filters/qa_filter.py" | Priority flag and result order | [test_qa_filter.py ›](https://github.com/irybrepo/QA-Hunter/blob/main/tests/filters/test_qa_filter.py) | Done |
| Sent jobs history | "storage/history.py" | Retention period, old data format and corrupted file | [test_history.py ›](https://github.com/irybrepo/QA-Hunter/blob/main/tests/storage/test_history.py) | Done |
| Telegram delivery | "notifiers/telegram.py" | No repeated messages, API errors and health alerts | [test_telegram.py ›](https://github.com/irybrepo/QA-Hunter/blob/main/tests/notifiers/test_telegram.py) | Done |
| Source health | "storage/health.py" | Admin alert conditions and cooldown | [test_health.py ›](https://github.com/irybrepo/QA-Hunter/blob/main/tests/storage/test_health.py) | Done |
| RemoteOK parser | "sources/remoteok.py" | Data normalization with HTTP error handling | [test_remoteok.py ›](https://github.com/irybrepo/QA-Hunter/blob/main/tests/sources/test_remoteok.py) | Done |
| Djinni parser | "sources/djinni.py" | RSS parsing, HTTP errors and malformed XML | [test_djinni.py ›](https://github.com/irybrepo/QA-Hunter/blob/main/tests/sources/test_djinni.py) | Done |
| DOU parser | "sources/dou.py" | HTML parsing, HTTP errors and Ukrainian dates | [test_dou.py ›](https://github.com/irybrepo/QA-Hunter/blob/main/tests/sources/test_dou.py) | Done |
| Other 15 parsers | "sources/" | Vacancies are parsed from saved responses | - | Planned |
| Full pipeline | "main.py" | Dry run with all 18 sources mocked, including a failing source | [test_pipeline.py ›](https://github.com/irybrepo/QA-Hunter/blob/main/tests/test_pipeline.py) | Done |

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