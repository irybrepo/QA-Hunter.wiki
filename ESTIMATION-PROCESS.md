<sub>QAHunterDocumentation/QualityEngineering</sub>

# Estimation Process
<img align="right" width="220" alt="Info" src="https://github.com/user-attachments/assets/d7557e93-9bcf-450c-8162-8464c76d9d49" />

How to estimate the effort for a task step by step. In QA Hunter we use a **score from 1 to 10**.

**Table of Contents**

- [Before You Start ›](#before-you-start)
- [Break Down the Work ›](#break-down-the-work)
- [Score from 1 to 10 ›](#score-from-1-to-10)
- [Other Techniques ›](#other-techniques)

<br>

## Before You Start

Open the Issue and check:

- Do you understand what must change?
- Are there **acceptance criteria** (how we check the result)?
- Do you have what you need: **test data** | **test environment** (where we run tests) | access?

If any answer is "NO", ask first. Do not guess.

**Think about risk right away.**

Ask: what can break? How bad is it? For example: old jobs can be sent to Telegram again. If the risk is high, plan more testing. Pick a higher score.

## Break Down the Work

Split the task into small steps. The times are an example for an experienced QA adding **one new job board**.

- **Development** (2 to 4 h | score 6): write the code.
- **TEST ANALYSIS** (20 to 40 min | score 2): decide what to check.
- **TEST DESIGN** (40 to 60 min | score 3): write test cases. Include **negative cases** (wrong or missing data).
- **TEST DATA AND ENVIRONMENT** (30 to 60 min | score 3): prepare fixtures (saved job data) in `tests/`. Set up the run.
- **TEST EXECUTION** (20 to 40 min | score 2): run the tests. Check the Telegram output.
- **BUG REPORTING** (15 to 45 min | score 2): describe what you found.
- **RETESTING** (20 to 40 min | score 2): check that bugs are fixed. Leave time for more than one round.
- **REGRESSION TESTING** (20 to 40 min | score 2): check that old features still work.

**Total:** about 5 to 9.5 hours. A new or difficult website can take longer.

## Score from 1 to 10

The score shows **effort**. Think about: amount of work | difficulty | risk | unknowns. It is **not hours**.

- **1 to 2:** very small change. Example: add a stop-word to the filter.
- **3 to 4:** small fix. Example: fix a selector in one parser.
- **5 to 7:** medium task. Example: add a new job board.
- **8 to 10:** big or unclear task. Split it before work starts.

Compare with a finished task. Pick a score. Write it in the Issue with your reason. If the task changes, update the score.

## Other Techniques

There are other ways to estimate:

- **Planning Poker:** team members secretly pick cards. They show them together and discuss the difference.
- **T-shirt sizes:** use XS | S | M | L | XL instead of numbers.
- **Three-point estimation:** use three cases: best | most likely | worst.
- **Extrapolation:** predict from the results of recent tasks.
- **Estimation based on ratios:** use proportions from past projects. For example: development time to testing time.
- **Wideband Delphi:** experts estimate separately. They discuss and repeat until they agree.

---

<sub>[Home›](Home) · [Repository›](https://github.com/irybrepo/QA-Hunter) · [TelegramChannel›](https://t.me) · [Issues›](https://github.com/irybrepo/QA-Hunter/issues)</sub>