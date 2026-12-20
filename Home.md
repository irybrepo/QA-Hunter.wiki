<sub>QA Hunter Documentation &nbsp;/&nbsp; Quality Engineering</sub>

<hr>

<img align="right" src="https://github.com/user-attachments/assets/e99cc9eb-a912-406b-9e3f-0ebf0a32173d" width="300" alt="QA Hunter Documentation">

# QA Hunter tool<br>Quality Guide

Verification standards with risk boundaries and test artifacts for automated QA job aggregator.

**Table of Contents**
- [Core Quality Objectives ›](#core-quality-objectives)
- [SDLC with Testing Scope ›](#sdlc-with-testing-scope)
- [Test Artifacts ›](#test-artifacts)
- [Verification Pipeline ›](#verification-pipeline)

<br clear="right">

## Core Quality Objectives

**Zero Duplicate Spam**<br/>Persist sent job IDs in `storage/` across scheduled runs to guarantee unique alerts in Telegram channel.

**Parser Resilience**<br/>Isolate runtime errors across 18 platforms in `sources/` so single source failures never crash pipeline.

**Filter Precision**<br/>Match remote Manual or Mobile QA roles within 14-day freshness window inside `filters/`.

**Alert Reliability**<br/>Deliver clean Telegram posts alongside instant health alerts through `notifiers/`.

<br>

## SDLC with Testing Scope

**PR Quality Gate**<br/>Link every code change to tracked Issue, execute `pytest` checks in GitHub Actions, verify client rendering before merge.

**In Scope**<br/>Parser extraction logic on static fixtures, deduplication state persistence, Telegram API payload formatting, client layout on macOS with Android.

**Out of Scope**<br/>Live scraping inside CI pull requests to prevent IP blocks alongside third-party Telegram server uptime.

<br>

## Test Artifacts

**Test Strategy**<br/>Testing pyramid with automation scope alongside test design techniques and client environments across macOS, Android, GitHub Actions.<br/>[Explore Test Strategy ›](https://github.com/irybrepo/QA-Hunter/wiki/Test-Strategy)

**Traceability with Risks**<br/>Requirement traceability linking product pain points to automated checks alongside Probability by Impact risk matrix.<br/>[Explore Traceability with Risks ›](https://github.com/irybrepo/QA-Hunter/wiki/Home/) (soon)

**Test Plan**<br/>Module coverage matrix with CI execution schedules in `hunt.yml`, test data rules, release exit criteria.<br/>[Explore Test Plan ›](https://github.com/irybrepo/QA-Hunter/wiki/Home/) (soon)

**Checklists with Test Cases**<br/>Boundary value test cases for 14-day freshness rules alongside manual verification checklists for Telegram clients.<br/>[Explore Checklists with Test Cases ›](https://github.com/irybrepo/QA-Hunter/wiki/Home/) (soon)

**Bug Reports**<br/>Standardized defect examples covering parser timeouts with selector changes and deduplication edge cases.<br/>[Explore Bug Reports ›](https://github.com/irybrepo/QA-Hunter/wiki/Bug-Reports)

**Coverage Maps**<br/>Standardized architecture and test coverage diagram guide for software and QA automation repositories.<br/>[Explore Coverage Maps ›](https://github.com/irybrepo/QA-Hunter/wiki/Coverage-Maps)

<br>

## Verification Pipeline

| Stage | Target Module | Verification Focus |
| :--- | :--- | :--- |
| **Collect** | `sources/` | Static HTML or JSON fixture parsing without live network dependencies |
| **Filter** | `filters/` | Role matching with remote validation and 14-day boundary checks |
| **Deliver** | `notifiers/`, `storage/` | Telegram API payload formatting alongside JSON state persistence |
| **Automate** | `.github/workflows/hunt.yml` | Scheduled cron runs with secret handling and health alert triggers |

<br>

💡 **Note:** Documentation evolves live alongside active repository development. Section links become clickable as new test artifacts ship with upcoming updates.

<hr>

<sub>
  <a href="https://github.com/irybrepo">Repository ›</a> &nbsp;&nbsp;&nbsp;
  <a href="https://t.me/qahunterapi">Telegram Channel ›</a> &nbsp;&nbsp;&nbsp;
  <a href="https://github.com/irybrepo/QA-Hunter/issues">Issues ›</a> &nbsp;&nbsp;&nbsp;
  <a href="https://github.com/users/irybrepo/projects/1">Roadmap ›</a>
</sub>
