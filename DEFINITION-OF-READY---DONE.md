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