# ISO2-2026-Grupo3A102-Testing-P2 · Scholarships

Problem 2 (ET.02.03) of the second theoretical exercise of Software Engineering II (UCLM, 2026/27), group 3A1.02. The program decides the most appropriate scholarship category for a student from their GPA, family income, distance to the campus, degree of disability and number of siblings. It is a Maven project: the program is on `develop`, and the JUnit tests of Step 3 go on a `hotfix` branch created from `develop`.

Main repository of the team: [2026-ISO2-3A1.02](https://github.com/igrt08-uclm/2026-ISO2-3A1.02) · [Testing Part](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/wiki/Testing-Part)

## Who does each step

| Step | Subgroup | Members (GitHub username) | Issue | Result |
|---|---|---|---|---|
| Step 1 – Program | Pair 2 | Adam Gouram El Bouhali (`AdamGouram`), Javier Villanueva Crespo (`JavierVilla5`) | [#159](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/159) | Code on `develop` ([#25](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2/pull/25), [#28](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2/pull/28)) |
| Step 2 – Test design | Pair 3 | Denis-Alexandru Ionescu Telibasa (`DenisIonescu`), Rodrigo Muñoz Martín (`RodrigoMunozMartin`), David Calzado Olmo (`DavidCOAlmagro`) | [#160](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/160) | PDF [ISO2-2026-Grupo3A102-Testing-P2.pdf](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2/blob/develop/ISO2-2026-Grupo3A102-Testing-P2.pdf) (pull request [#29](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2/pull/29), merged into `develop`) |
| Step 3 – JUnit tests | Pair 1 | Marcos Loro Carrasco (`MarcosLorCar`), Ignacio Romero Torres (`igrt08-uclm`) | [#161](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/161) | JUnit tests of TC-001 to TC-115 on `hotfix/step3-junit-tests`; Surefire and JaCoCo in [[Test reports]] (pull request [#31](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2/pull/31), merged into `develop`) |

All the T2 issues of the team are in the main repository: [#155](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/155) and its sub-issues.

## Testing repositories

- **P1 · Parking:** [ISO2-2026-Grupo3A102-Testing-P1](https://github.com/MarcosLorCar/ISO2-2026-Grupo3A102-Testing-P1)
- **P2 · Scholarships (this repo):** [ISO2-2026-Grupo3A102-Testing-P2](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2)
- **P3 · Irrigation:** [ISO2-2026-Grupo3A102-Testing-P3](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3)

## AI usage in Problem 2

All AI tools used are cloud-hosted services, so their quantization is **not disclosed** by the providers. All generated code, test tables, and JUnit tests were reviewed and verified with Maven, Surefire, and JaCoCo.

| Step | Member | Tool | Model(s) | Quantization | Purpose |
|---|---|---|---|---|---|
| Step 1 – Program | Adam Gouram (`AdamGouram`) | Claude Code, Codex, Antigravity | Cloud Claude (Opus 5.5 / Sonnet 5.5); GPT-6.2-sol (Codex); Gemini 4 Neon (Antigravity) | Not disclosed | Implementing the Scholarships evaluation logic and CLI |
| Step 1 – Program | Javier Villanueva (`JavierVilla5`) | Claude Code | Cloud Claude (Opus 5.5 / Sonnet 5.5) | Not disclosed | Implementing the Scholarships evaluation logic and CLI |
| Step 2 – Test design | David Calzado (`DavidCOAlmagro`) | Claude Code | Cloud Claude (Opus 5.5 / Sonnet 5.5 / Haiku 5.5) | Not disclosed | Designing equivalence classes, boundary values, PICT/MC/DC tables, and PDF |
| Step 2 – Test design | Rodrigo Muñoz (`RodrigoMunozMartin`) | Claude Code | Cloud Claude (Opus 5.5) | Not disclosed | Follow-up of Pair 3 work only |
| Step 3 – JUnit tests | Marcos Loro Carrasco (`MarcosLorCar`) | Antigravity | Cloud Gemini (Gemini 4 Neon / Hydrogen) | Not disclosed | Reviewing Step 3 JUnit test pull requests (`#30`, `#31`) for TC-001 to TC-115 |
| Step 3 – JUnit tests | Ignacio Romero Torres (`igrt08-uclm`) | Mainly manual; DeepSeek via `freellmapi` | DeepSeek (free API via `freellmapi`) | Not disclosed | Manual JUnit test writing/review and occasional checks |
| Support (any step) | David Calzado (`DavidCOAlmagro`) | Codex | GPT-6.2-sol | Not disclosed | Supporting tasks and review of the repository and the T2 document |

## Pages

| Page | What you will find |
|---|---|
| [[Scholarships]] | What this problem is about: inputs, rules and what each step delivers |
| [[Planning]] | Plan to follow, tasks, dates and how we work |
| [[Traceability]] | What has been done, when, by whom, and what is pending |
| [[Time tracking]] | Real hours worked per task, step and member |
| [[Test reports]] | Surefire and JaCoCo results of Step 3 (filled in by Pair 1) |

**Next pair?** Pair 3 starts with the README section [For Pair 3](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2#for-pair-3--test-design-step-2); Pair 1 with [For Pair 1](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2#for-pair-1--junit-tests-step-3).

The rules for people and AI agents are in [AGENTS.md](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2/blob/develop/AGENTS.md), and the reasons behind them in [DECISIONS.md](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2/blob/develop/DECISIONS.md). The decisions on the statement (Q1–Q7) are in the [README](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2#decisions-on-the-statement).
