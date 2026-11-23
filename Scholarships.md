# Scholarships

What the program does, with the information that each pair needs. The full rules and the decisions Q1–Q7 (with their reason) are in the [README](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2#the-rules-of-the-statement); this page only says where to find each thing.

## The problem

The program receives five data about a university student and returns **one** scholarship category (the enum `Scholarship`: `EXCELLENCE`, `RESIDENCE`, `LARGE_FAMILY`, `INCLUSION` or `NONE`). If the data are invalid, the constructor of `Student` throws an `IllegalArgumentException`.

| Input | Type | Valid values |
|---|---|---|
| GPA | `double` | 0 to 10 |
| Family income (€) | `double` | 0 or more |
| Distance to the campus (km) | `double` | 0 or more |
| Degree of disability (%) | `int` | 0 to 100 |
| Number of siblings | `int` | 0 or more |

When several rules are met, the first one in this order wins (Q1): `EXCELLENCE`, `RESIDENCE`, `LARGE_FAMILY`, `INCLUSION`.

## What each step delivers

| Step | Who | Delivers | Where |
|---|---|---|---|
| 1 – Program | Pair 2 | Maven project: domain (`Student`, `Scholarship`, the rules) and console, with Javadoc | `develop` branch of this repository |
| 2 – Test design | Pair 3 | PDF with the 10 sections of TW.02.01 | Linked from [[Home]] |
| 3 – JUnit tests | Pair 1 | JUnit tests, at least 80 % coverage, and the reports | `hotfix` branch and [[Test reports]] |

Each step starts when the previous one is finished.

## Where to find things

- Package structure and how to build: [README](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2#structure)
- Methods to test (completed when the domain is done): [README](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2#for-pair-3--test-design-step-2)
- Statement and issues: [main repository](https://github.com/igrt08-uclm/2026-ISO2-3A1.02)
