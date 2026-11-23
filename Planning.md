# Planning

## What we do, and what we do not

- Step 1 "does not have its own assessment": what is graded is the test design (PDF) and its JUnit implementation. So there are **no use cases, analysis or UML design** for this program, only clean code that is easy to test.
- The decisions on the statement are in the table Q1–Q7 of the [README](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2#decisions-on-the-statement), with one reason for each. A new decision is added as Q8, Q9…
- The rules for people and AI agents are in [AGENTS.md](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2/blob/develop/AGENTS.md) and [DECISIONS.md](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2/blob/develop/DECISIONS.md).

## How the issues are organised

Four parent issues, with one sub-issue for each piece of work. Everything about the repository goes in *Repo setup*; the other three are only the exercise.

| Parent | What | Sub-issues |
|---|---|---|
| [#5](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2/issues/5) Repo setup | Organisation: rules, configuration, wiki, Project, final pull request | #1, #9, #10, #11, #18 |
| [#6](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2/issues/6) Step 1 – Program (Pair 2) | The Maven project and the program | #2 skeleton and CI, #3 domain, #4 console |
| [#7](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2/issues/7) Step 2 – Test design (Pair 3) | The 10 sections of the PDF | #12 to #14 |
| [#8](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2/issues/8) Step 3 – JUnit tests (Pair 1) | The tests and the reports | #15 and #16 |

The split of Step 2 and Step 3 into sub-issues is a proposal: each pair confirms it and picks its owners.

## Plan to follow

1. **Repo setup:** rules and documents are merged ([#17](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2/pull/17)); wiki and Project follow.
2. **Step 1:** T1 skeleton and CI first, because T2 and T3 start from it; then domain and console on `feature` branches with pull requests.
3. **Deliver Step 1:** code on `develop`; tell Pair 3 so that they can start the test design.
4. **Step 2:** Pair 3 designs the tests and delivers the PDF.
5. **Step 3:** Pair 1 writes the tests on a `hotfix` branch and fills in [[Test reports]].
6. **Close:** one pull request `develop` → `main` ([#11](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2/issues/11)); the coordinator uploads the ZIP ([#166](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/166)).

## Proposed dates (to reach 15/12/2026)

*Proposal, to be agreed with Pair 3 and Pair 1.*

| Step | Who | Date |
|---|---|---|
| Skeleton and CI merged into `develop` | Pair 2 | Tue 24/11 |
| Step 1: code merged into `develop` | Pair 2 | Fri 27/11 |
| Step 2: test design PDF | Pair 3 | Fri 04/12 |
| Step 3: JUnit tests, coverage ≥ 80 %, reports in the wiki | Pair 1 | Thu 10/12 |
| Review and fixes | Everybody | Sat 12/12 |
| ZIP uploaded to the Virtual Campus ([#166](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/166)) | Coordinator | Sun 13/12 |

## How we work

- `main` and `develop` are protected: they only change through pull requests approved by someone other than the author (D-001).
- Step 1: each task on a `feature/short-description` branch created from `develop`, with a pull request to `develop` that says which issue it closes.
- GitHub Actions runs `mvn verify` on every pull request (from T1 on).
- Step 3: Pair 1 works on a `hotfix` branch created from `develop`, sets `haltOnFailure` to `true` in `pom.xml`, fills in [[Test reports]] and opens a pull request to `develop`.
- Branches are never deleted, not even after the merge.
