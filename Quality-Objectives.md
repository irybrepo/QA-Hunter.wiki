<sub>[Home ›](https://github.com "QA-Hunter Wiki Home") / Core Quality Objectives</sub>

# Core Quality Objectives

Measurable quality standards with direct architectural links and verification scenarios for automated QA job aggregator.

**Table of Contents**

- [Quality Pillars ›](#quality-pillars)
- [Module Verification Matrix ›](#module-verification-matrix)
- [Testing Scope Boundaries ›](#testing-scope-boundaries)

## Quality Pillars

### 1. Zero Duplicate Spam

Prevent repeat job alerts across scheduled runs in [.github/workflows/hunt.yml ›](https://github.com/irybrepo/QA-Hunter/blob/main/.github/workflows/hunt.yml).

* **Target Metric:** 0 duplicate posts in [@qahunterapi ›](https://t.me "QA Hunter Telegram Channel") channel.
* **Architecture Link:** [filters/deduplicate.py ›](https://github.com/irybrepo/QA-Hunter/blob/main/filters/deduplicate.py) with hash persistence in [storage/history.py ›](https://github.com/irybrepo/QA-Hunter/blob/main/storage/history.py) and [storage/sent_jobs.json ›](https://github.com "QA-Hunter sent_jobs.json").
* **Verification Scenarios:**

Deduplicate cross-platform job reposts using 12-character company plus title hash.<br/>
Recover cleanly when [storage/sent_jobs.json ›](https://github.com/irybrepo/QA-Hunter/blob/main/storage/sent_jobs.json) is empty or missing.<br/>
Persist sent job hashes immediately after confirmed Telegram API response.<br/>

---

### 2. Parser Fault Isolation

Ensure single platform errors never interrupt execution across remaining 17 sources.

* **Target Metric:** 100% pipeline survival during individual scraper timeouts or HTTP failures.
* **Architecture Link:** `fetch_safely` wrapper in [main.py ›](https://github.com/irybrepo/QA-Hunter/blob/main/main.py) covering 18 modules inside [sources/ ›](https://github.com/irybrepo/QA-Hunter/tree/main/sources).
* **Verification Scenarios:**

Catch network timeouts alongside HTTP 403 or 500 errors per single source.<br/>
Sanitize and truncate raw exception strings up to 200 characters.<br/>
Track consecutive source failures inside [storage/source_health.json ›](https://github.com/irybrepo/QA-Hunter/blob/main/storage/source_health.json).<br/>

---

### 3. Strict Filter Precision

Deliver only relevant remote Manual or Mobile QA roles posted within 14-day window.

* **Target Metric:** 100% exclusion of geo-restricted roles alongside expired listings older than 14 days.
* **Architecture Link:** [filters/qa_filter.py ›](https://github.com/irybrepo/QA-Hunter/blob/main/filters/qa_filter.py) with rules inside [config.py ›](https://github.com/irybrepo/QA-Hunter/blob/main/config.py).
* **Verification Scenarios:**

Validate exact 14-day freshness boundary (`MAX_DAYS_OLD = 14`: accept 14 days, reject 15 days).<br/>
Reject geo-blocked locations (`BLOCKED_LOCATIONS`) restricting applicants from Ukraine.<br/>
Exclude automation or non-IT titles (`EXCLUDE_TITLE_KEYWORDS`) while boosting Mobile QA roles.<br/>

---

### 4. Alert Delivery Reliability

Guarantee valid HTML message formatting alongside instant admin alerts when parsers fail.

* **Target Metric:** 100% valid Telegram Bot API payloads with rate-limit protection.
* **Architecture Link:** [notifiers/telegram.py ›](https://github.com/irybrepo/QA-Hunter/blob/main/notifiers/telegram.py) with health evaluation in [storage/health.py ›](https://github.com/irybrepo/QA-Hunter/blob/main/storage/health.py).
* **Verification Scenarios:**

Enforce 1.5-second delay between batch messages to avoid Telegram API rate limits.<br/>
Route instant **health alert** to `ADMIN_CHAT_ID` when any scraper logs runtime error.<br/>

## Module Verification Matrix

| Module | Quality Objective | Primary Test Focus |
| :--- | :--- | :--- |
| **[sources/ ›](https://github.com/irybrepo/QA-Hunter/tree/main/sources)** | Accurate data extraction | Static HTML or JSON fixture parsing, schema consistency, timeout handling |
| **[filters/ ›](https://github.com/irybrepo/QA-Hunter/tree/main/filters)** | High signal-to-noise ratio | 14-day boundary values, strict geo-location checks, title matching |
| **[storage/ ›](https://github.com/irybrepo/QA-Hunter/tree/main/storage)** | Reliable state persistence | JSON read/write integrity, duplicate hash lookup, empty state initialization |
| **[notifiers/ ›](https://github.com/irybrepo/QA-Hunter/tree/main/notifiers")** | Clean client presentation | HTML payload structure, entity escaping, health alert routing |
| **[main.py ›](https://github.com/irybrepo/QA-Hunter/blob/main/main.py")** | End-to-end orchestration | Sequential scraping flow, fault isolation, dry-run validation |

## Testing Scope Boundaries

**Automated Verification (CI Gate)**

Execute unit tests with static fixtures inside GitHub Actions on every pull request before merge. Cover parser selectors, date math, deduplication logic, Telegram payload builders.<br/>
Block live scraping against external job boards during CI pull request checks to prevent IP bans. Exclude third-party Telegram server uptime from repository test metrics.

**Manual Verification (Client Check)**

Inspect rendered job cards inside Telegram desktop client on macOS alongside mobile client on Android. Verify link previews, text wrapping, emoji alignment, notification behavior.


---

<sub>[Home ›](https://github.com/irybrepo/QA-Hunter/wiki") • [Repository ›](https://github.com/irybrepo/qa-hunter") • [Issues ›](https://github.com/irybrepo/QA-Hunter/issues) • [Telegram Channel ›](https://t.me/qahunterapi)</sub>
