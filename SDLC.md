<sub>[Home ›](https://github.com) / SDLC with Testing Scope</sub>

# SDLC with Testing Scope

<sub>Structured Issue-to-PR delivery lifecycle with Roadmap tracking, local pre-commit verification, and scheduled production monitoring.</sub>

**Table of Contents**

- [Lifecycle Workflow ›](#lifecycle-workflow)
- [SDLC Phase Mapping ›](#sdlc-phase-mapping)
- [In-Scope Verification ›](#in-scope-verification)
- [Out-of-Scope Boundaries ›](#out-of-scope-boundaries)

## Lifecycle Workflow

QA-Hunter enforces a strict **Issue-to-PR** trunk-based workflow tracked on [QA Hunter Roadmap ›](https://github.com). All changes flow through isolated feature branches into `main` before scheduled execution every 2 hours via [.github/workflows/hunt.yml ›](https://github.com).

```text
[QA Issue > Roadmap] > [Branch from main] > [pytest > --dry-run] > [PR > Self-Review Audit] > [Squash Merge] > [PROD OK > 2h Cron]
```

## SDLC Phase Mapping

| SDLC Stage | Engineering Activity | QA Gate > Verification Action | Artifact / Evidence |
| :--- | :--- | :--- | :--- |
| **1. Triage > Planning** | Create task in [Issues ›](https://github.com) using QA structure (`Preconditions`, `Problem Statement`, `Expected Result`, `Proposed Solution`, `Severity/Priority`) and prioritize on [QA Hunter Roadmap ›](https://github.com) | Validate acceptance criteria and boundary edge cases before implementation | Structured Issue card and Roadmap board status |
| **2. Branching > Development** | Sync `main` locally and create branch `<type>/issue-<number>-<short-name>`; block direct pushes to `main` | Execute unit tests alongside `python main.py --dry-run` locally to verify parsing and filtering without Telegram spam | Clean single-task commit and console dry-run output |
| **3. PR > Self-Review Gate** | Open single Pull Request per task linked via `Closes #<number>` | Perform Pre-Merge technical audit on changed lines inside `Files changed` tab covering boundary logic with secret hygiene | Audited PR diff and passing GitHub Actions checks |
| **4. Release > Cleanup** | Merge validated PR via **Squash and merge**, verify production run, close Issue with `PROD OK` comment, delete local branch | Confirm atomic state persistence in [storage/sent_jobs.json ›](https://github.com) and [storage/source_health.json ›](https://github.com) | Squashed commit in `main` and updated Roadmap |
| **5. Production Monitoring** | Automated scheduled runs every 2 hours (`cron: 0 */2 * * *`) | Track consecutive scraper errors via [storage/health.py ›](https://github.com) and inspect Telegram cards on macOS alongside Android | `ADMIN_CHAT_ID` health alerts and [@qahunterapi ›](https://t.me) |

---

## In-Scope Verification

### Source Parsing Layer ([sources/ ›](https://github.com))

Verify schema normalization across all 18 job platforms (`title`, `company_name`, `location`, `url`, `days_old`, `source`).<br/>
Validate fault isolation inside `fetch_safely` wrapper in [main.py ›](https://github.com) during HTTP errors or malformed responses.<br/>

### Filtering > Deduplication Layer ([filters/ ›](https://github.com))

Verify 14-day freshness threshold (`MAX_DAYS_OLD = 14`) alongside geo-restriction rules (`BLOCKED_LOCATIONS`) in [config.py ›](https://github.com).<br/>
Validate title inclusion or exclusion rules (`QA_KEYWORDS`, `EXCLUDE_TITLE_KEYWORDS`) and Mobile priority tagging.<br/>
Verify cross-platform deduplication using 12-character company plus title hash in [filters/deduplicate.py ›](https://github.com).<br/>

### State Persistence Layer ([storage/ ›](https://github.com))

Verify atomic read/write cycles alongside recovery from missing or empty JSON files in [storage/history.py ›](https://github.com).<br/>
Validate consecutive failure counters and recovery reset logic inside [storage/health.py ›](https://github.com).<br/>

### Notification > Client Layer ([notifiers/telegram.py ›](https://github.com))

Verify compact four-line card layout with market indicator (`🌍` or `🇺🇦`), normalized location (`Remote · EU`), and deduplicated source label.<br/>
Validate HTML entity escaping (`html.escape()`), disabled web page link previews, and 1.5-second batch delay.<br/>
Inspect mobile feed scannability and link behavior on Telegram Desktop (macOS) alongside Telegram Mobile (Android).<br/>

---

## Out-of-Scope Boundaries

**Live External Scraping in CI**

Exclude live HTTP requests to external job boards during PR checks to prevent rate limiting and IP bans.<br/>

**Authenticated > Paywalled Endpoints**

Exclude job listings requiring user login or CAPTCHA solving across all 18 sources.<br/>

**Third-Party Infrastructure Uptime**

Exclude external job board availability alongside Telegram Bot API server uptime from repository test pass/fail metrics.<br/>

---

<sub>[Home ›](https://github.com) • [Repository ›](https://github.com) • [Roadmap ›](https://github.com) • [Issues ›](https://github.com) • [Telegram Channel ›](https://t.me)</sub>
