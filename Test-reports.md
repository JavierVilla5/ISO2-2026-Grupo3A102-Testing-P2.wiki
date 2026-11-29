# Test reports

Results of the JUnit tests of Step 3, filled in by **Pair 1** (Marcos, Ignacio) from `mvn verify` on the `hotfix` branch. The test cases come from the PDF of Pair 3 (`ISO2-2026-Grupo3A102-Testing-P2.pdf`). How to get them: README, section [For Pair 1](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2#for-pair-1--junit-tests-step-3).

*Why this page:* the statement asks for the testing report results in the wiki of each project.

**Date:** 29/11/2026 · **Branch and commit:** `hotfix/step3-junit-tests` (`0de77e8`, the last commit with the tests) · **Pull request:** [#31](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2/pull/31)

## Surefire (target/surefire-reports)

| Test class | Tests | Failures | Errors | Skipped |
|---|---|---|---|---|
| `ScholarshipSelectorTest` | 91 | 0 | 0 | 0 |
| `StudentTest` | 17 | 0 | 0 | 0 |
| `ScholarshipConsoleTest` | 7 | 0 | 0 | 0 |
| **Total** | **115** | **0** | **0** | **0** |

## JaCoCo (target/site/jacoco/index.html)

| Class | Lines covered | Branches covered |
|---|---|---|
| `Scholarship` | 6 / 6 (100 %) | – |
| `ScholarshipSelector` | 18 / 18 (100 %) | 24 / 24 (100 %) |
| `Student` | 22 / 22 (100 %) | 20 / 20 (100 %) |
| `ScholarshipConsole` | 32 / 32 (100 %) | – |
| **Total** (minimum 80 % of lines) | **78 / 78 (100 %)** | **44 / 44 (100 %)** |

The check fails the build below 80 % of lines (`haltOnFailure` is `true` in `pom.xml`, D-004), and it passes. The report is in `target/site/jacoco/index.html` after `mvn verify`; no screenshot is attached, the HTML report is the evidence.

## Tests by section of the PDF

One JUnit 6 method per case, with `@DisplayName` in English and arrange, act, assert (rule 17). A case can take part in several sections, so the numbers add up to more than 115 (section 10 of the design).

| Section of the PDF | Where it is implemented | Number of cases |
|---|---|---|
| 5. Combinatorial | Not a set of cases: it is the maximum of 1,910 combinations (section 5 of the design) | – |
| 6. Each use | The cases marked *Each use*: TC-001–TC-015, TC-018–TC-027 and TC-109–TC-115 | 32 |
| 7. Pairwise | The constructor rows TC-001–TC-017 and the 63 rows of `select` (TC-024 and TC-028–TC-089) | 80 |
| 8. Decision coverage and MC/DC | The cases marked *Decision* and *MC/DC*, mainly TC-094–TC-108 and the constructor cases | 34 decision · 24 MC/DC |

## Comments

- 115 tests, 0 failures, 0 errors, 0 skipped; 100 % of lines and of branches of the program, console included (D-008).
- No failed test and no bug found: the 108 expected results of the constructor and `select` were checked row by row against the program of `develop` before writing the tests, and they agree.
- The console of the `ui` package is covered by TC-109–TC-115, which capture the questions, the messages and the result.
- Pull request #30 was closed without merging after the review of Marcos: the ad-hoc tests were replaced by the 115 cases of the PDF and the work moved to a `hotfix` branch created from `develop` (rule 7 of `AGENTS.md`, D-001).
