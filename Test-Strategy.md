# Test Strategy
<img align="right" width="280" src="https://github.com/user-attachments/assets/316248df-35b7-4d5c-b43b-f485e5e1fa3c" alt="Test Strategy Documents">

Quality architecture protecting job seekers from missed opportunities, wasted CI minutes, duplicate spam in QA Hunter.

**Table of Contents**

- [Business Impact with Quality Boundaries ›](#business-impact-with-quality-boundaries)
- [Risk-Driven Quality Architecture ›](#risk-driven-quality-architecture)
- [Data Contracts with Fixture Testing ›](#data-contracts-with-fixture-testing)
- [Shift-Left Verification Workflow ›](#shift-left-verification-workflow)
- [Shift-Right Observability ›](#shift-right-observability)
- [Delivery Quality Criteria ›](#delivery-quality-criteria)

## Business Impact with Quality Boundaries

> **Early Applicant Advantage**<br>
> Deliver fresh QA roles within 2-hour scheduled runs because delayed alerts cost candidates early hiring opportunities.

> **CI Resource Protection**<br>
> Prevent hanging HTTP requests inside concurrent scrapers from burning GitHub Actions minutes.

> **Offline CI Boundaries**<br>
> Exclude live external board requests from automated pull request pipelines to prevent IP blocks plus flaky builds.

## Risk-Driven Quality Architecture

> **Contract Verification Over Unit Volume**<br>
> Prioritize HTML alongside JSON snapshot tests across 18 platforms inside `sources/` because external layout drift poses higher risk than internal math.

> **Strict Precision Filtering**<br>
> Enforce remote work rules plus 14-day freshness limits inside `filters/` to block office traps from reaching subscribers.

> **Stateful Deduplication Integrity**<br>
> Verify persistent job IDs inside `storage/` across repeated runs to guarantee zero duplicate spam in Telegram.

> **End-to-End Pipeline Confidence**<br>
> Trace published vacancies from raw source markup through filtering into clean Telegram cards without silent drops.

## Data Contracts with Fixture Testing

> **Schema Boundary Enforcement**<br>
> Require valid title, apply URL, location, publication date fields before accepting any parsed record into memory.

> **Deterministic Offline Snapshots**<br>
> Execute `pytest` suites against saved HTML alongside JSON fixtures to keep CI checks under 30 seconds.

> **Isolated State Execution**<br>
> Run stateful deduplication tests inside temporary `pytest` directories (`tmp_path`) to prevent mutating production history files.

> **Equivalence Partitioning for Locations**<br>
> Classify raw location strings into valid remote tags plus strict office exclusions using edge-case datasets.

> **Fault Injection Scenarios**<br>
> Simulate HTTP timeouts alongside malformed markup inside `fetch_safely()` to confirm single source failures never crash pipelines.

## Shift-Left Verification Workflow

> **Local Feature Branch Validation**<br>
> Run `pytest` suites plus local dry runs on macOS branches to verify parser fixes before opening pull requests.

> **AI-Assisted Edge Case Generation**<br>
> Generate synthetic HTML traps alongside tricky date formats using AI tools while enforcing deterministic `pytest` assertions.

> **CI Quality Gate with Squash Merge**<br>
> Block pull request merges inside GitHub Actions YAML workflows on any test failure before applying squash merge into `main`.

## Shift-Right Observability

> **Runtime Isolation with Zero-Yield Tracking**<br>
> Monitor consecutive parser exceptions alongside zero-yield empty runs inside `storage/source_health.json` during 2-hour cron runs.

> **Automated Admin Alerting**<br>
> Dispatch instant diagnostic alerts through `notifiers/telegram.py` to `ADMIN_CHAT_ID` whenever external selectors break or empty runs cross failure thresholds.

## Delivery Quality Criteria

> **Green CI Pipeline**<br>
> Require 100% passing `pytest` contract, filter, deduplication suites before merging code into `main`.

> **Mandatory Fixture Coverage**<br>
> Require positive snapshot plus empty-result fixtures for every newly added or updated platform inside `sources/`.

> **Client Rendering Verification**<br>
> Confirm clean message layout, working apply links, readable mobile truncation across macOS plus Android Telegram clients.
