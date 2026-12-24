# K-Life Hub — QA Portfolio

[English](README.md) | [Русский](README.ru.md)

**Project roadmap:** [Master QA Roadmap](ROADMAP.md) | [Русская версия](ROADMAP.ru.md)

**Project:** Quality assurance of the public informational website https://klifehub.net/  
**Repository:** klifehub/klifehub-qa  
**Project status:** Stage 1 — repository setup  
**Documentation version:** 1.0  
**Last updated:** 2026-12-24

## Project purpose

This repository contains a structured, evidence-based QA portfolio built around the K-Life Hub website. The work is intended to demonstrate practical manual testing, test documentation, defect reporting, test automation, API investigation, and other QA activities as they are actually performed.

The project is conducted incrementally. Planned activities are not represented as completed until the relevant work has been performed and its results recorded.

## Product under test

K-Life Hub is an informational portal about Atomy products and related topics. It is not an e-commerce application.

Known product boundaries:
- The website provides informational pages, guides, product-related content, and navigation.
- It directs interested visitors to Atomy registration or external Atomy resources.
- It does not provide its own customer accounts, login, shopping cart, checkout, or payment processing.

The exact page inventory, observed controls, technologies, and supported browser/device combinations will be documented after inspection. No unverified implementation details are assumed here.

## QA principles

- Record only checks that were actually executed.
- Report only defects that can be reproduced and supported by evidence.
- Keep planned, executed, blocked, and not-run work clearly separated.
- Preserve historical test runs; corrections and retests receive new records.
- Record environment details and timestamps with timezone whenever available.
- Do not expose credentials, tokens, private data, or other secrets in this public repository.
- Do not perform destructive security tests or load/stress tests against the public site without explicit authorization and an agreed test scope.
- Do not invent backend APIs. API testing scope will be based on requests actually observed, or clearly separated as an independent practice exercise if no suitable application API exists.

## Planned project stages

1. Repository setup and project documentation.
2. Website analysis and test planning.
3. Manual testing.
4. Defect tracking and retesting.
5. Python, Selenium, and pytest automation.
6. API investigation and Postman testing.
7. Performance testing, subject to safe scope and authorization.
8. Security checks limited to safe, authorized verification.
9. CI/CD and GitHub Actions.
10. Regression testing.
11. Final QA portfolio and summary report.

## Repository structure

The directory structure will be populated as the corresponding work is performed. Git does not track empty directories; placeholder files will be added only where useful.

## Test result conventions

- **PASS** — the check was executed and the expected result was observed.
- **FAIL** — the check was executed and the actual result differed from the expected result.
- **BLOCKED** — execution could not be completed because of a documented blocker.
- **NOT RUN** — planned but not executed.

Test artifact ID prefixes:
- `TC` — test case
- `CHK` — checklist item
- `BUG` — defect
- `API` — API test
- `AUTO` — automated test
- `PERF` — performance test
- `RUN` — test execution run

## Current status

Only repository creation and initial project setup are confirmed at this point. No runtime test results or defects are claimed in this README.

## License and use

This repository is a QA learning and portfolio project. Website content and trademarks remain the property of their respective owners.
