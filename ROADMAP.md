# K-Life Hub QA Project — Master Roadmap and Test Scope

[English](ROADMAP.md) | [Русский](ROADMAP.ru.md)

**Project:** K-Life Hub QA Portfolio  
**System under test:** https://klifehub.net/  
**Repository:** https://github.com/klifehub/klifehub-qa  
**Document ID:** ROADMAP-001  
**Version:** 1.0  
**Status:** Approved baseline — execution is incremental  
**Last updated:** 2026-12-24

---

## 1. Purpose and governance

This document is the master project plan and the controlling reference for scope, stages, deliverables, test coverage, execution records, and completion criteria. It exists so that the project owner and contributors can independently track what is planned, in progress, completed, blocked, or not started.

This roadmap is the approved baseline. Do not silently remove, rename, reorder, weaken, or replace its stages or scope. If a change is genuinely necessary, record a proposed change with its reason and impact, and obtain the project owner's approval before applying it.

### 1.1 Non-negotiable working rules

1. **Evidence before claims.** Never report a test as executed or passed unless it was actually run and its result is recorded.
2. **No invented defects.** A defect requires reproducible steps and appropriate evidence. Suspected issues remain observations until verified.
3. **No invented product functionality.** K-Life Hub is an informational portal, not an online shop. Do not create tests for site-owned accounts, login, cart, checkout, or payment flows unless those capabilities are actually introduced and verified.
4. **No unverified implementation assumptions.** Page inventory, controls, technologies, browser support, and API endpoints must be observed and documented.
5. **Preserve history.** Do not erase previous test runs, reports, or findings. Corrections, retests, and later runs receive new records and references.
6. **No destructive testing.** Security and performance work must stay within safe, authorized limits. Public-site load/stress testing requires explicit authorization and an agreed test profile.
7. **Protect secrets.** Never commit passwords, tokens, private personal data, session cookies, or confidential account information.
8. **Bilingual parity.** Maintain complete English and Russian versions of project documentation and substantive test artifacts. Keep IDs, versions, statuses, scope, and meaning aligned.
9. **No unapproved website changes.** This repository is a QA portfolio. Do not modify the production K-Life Hub website or its source files as part of testing without separate explicit approval.
10. **Truthful portfolio.** Clearly distinguish real project testing from independent practice exercises, simulations, and examples.

### 1.2 Status vocabulary

| Status | Meaning |
|---|---|
| NOT STARTED | Work has not begun. |
| IN PROGRESS | Work is actively being performed. |
| BLOCKED | Work cannot proceed; blocker and required resolution are recorded. |
| DONE | Deliverables and completion criteria have been met and verified. |
| DEFERRED | Explicitly postponed with reason and approval where scope changes. |
| NOT APPLICABLE | Verified as outside the actual product scope, with rationale. |

Test execution statuses are separate: **PASS, FAIL, BLOCKED, NOT RUN**.

### 1.3 Change control

Every proposed change must state:
- Change ID and date/time with timezone.
- Current approved wording/scope.
- Proposed wording/scope.
- Reason and evidence.
- Impact on coverage, schedule, artifacts, and previous results.
- Owner decision: APPROVED or REJECTED.
- Commit or document reference implementing an approved change.

No scope change is considered approved merely because it appears in a commit.

---

## 2. Product context and boundaries

K-Life Hub is an informational portal about Atomy products and related topics. It provides informational content and routes interested visitors to Atomy registration or external Atomy resources. It is not an e-commerce application.

Known exclusions unless the product changes:
- Site-owned user registration and accounts.
- Site-owned authentication and login.
- Shopping cart and checkout.
- Site-owned order placement and payment processing.
- Any backend API assumed without observed evidence.

The exact live page inventory, page templates, navigation elements, interactive controls, content sources, external destinations, and technical implementation are to be established during Stage 2. This roadmap intentionally does not invent them.

---

## 3. Master stage tracker

| # | Stage | Planned state | Completion evidence |
|---:|---|---|---|
| 1 | Repository and project foundation | IN PROGRESS | Repository, bilingual README, this roadmap, project conventions and initial documentation committed and verified. |
| 2 | Product analysis and test planning | IN PROGRESS | PO-001 v1.0 and partial AI-001 v1.0 committed in English/Russian; remaining inventory and planning artifacts still required. |
| 3 | Comprehensive manual testing | NOT STARTED | Approved checklists/cases, real execution runs, evidence and summary. |
| 4 | Defect management and retesting | NOT STARTED | Reproducible defect records, lifecycle and retest history, if defects are found. |
| 5 | Python/Selenium/pytest automation | NOT STARTED | Maintainable tests, setup instructions, execution records and limitations. |
| 6 | API investigation and Postman | NOT STARTED | Observed request inventory and evidence-based collection, or documented absence of a suitable app API. |
| 7 | Performance testing | NOT STARTED | Safe baseline measurements and report; load profile only with authorization. |
| 8 | Security testing | NOT STARTED | Safe, authorized security checklist and findings report. |
| 9 | CI/CD and GitHub Actions | NOT STARTED | Reproducible workflow, test execution and retained artifacts. |
| 10 | Regression testing | NOT STARTED | Risk-based regression suite and versioned execution history. |
| 11 | Final portfolio and project report | NOT STARTED | Complete bilingual portfolio, traceability, final summary and honest limitations. |

Stage completion is not inferred from creating a folder or a template. Each stage must meet its completion criteria.

---

## 4. Stage 1 — Repository and project foundation

### Objectives
- Maintain the public repository `klifehub/klifehub-qa`.
- Establish a stable, reviewable documentation structure.
- Define bilingual documentation rules, identifiers, statuses, evidence handling, and history preservation.
- Ensure the repository contains no secrets.

### Deliverables
- [x] `README.md` — English project overview.
- [x] `README.ru.md` — Russian project overview.
- [ ] `ROADMAP.md` — this master plan in English.
- [ ] `ROADMAP.ru.md` — full Russian counterpart.
- [ ] `.gitignore` — safe defaults for Python, IDE files, caches, local environments, reports containing sensitive data, and temporary files.
- [ ] Documentation index and contribution/update conventions.
- [ ] Initial project metadata and document register.

### Completion criteria
- Both roadmap files are committed and readable.
- README files link to the roadmap.
- No planned work is presented as completed.
- The repository structure and naming conventions are documented.

---

## 5. Stage 2 — Product analysis and test planning

### 5.1 Website reconnaissance and application inventory
**Status: PARTIAL BASELINE CREATED — AI-001 v1.0.** Bilingual route/control inventory committed at `docs/en/application-inventory.md` and `docs/ru/application-inventory.md`. Nine public routes are currently recorded. Full sitemap coverage, footer/navigation completeness, runtime control behavior, product routes, external destinations, and responsive variants remain open; Stage 2 is not complete.
Inspect the live website without changing it. Record:
- Every discovered public URL and page title.
- URL patterns, canonical URL behavior where observable, redirects and error responses.
- Page template/type and content purpose.
- Navigation entry points and footer links.
- Internal and external links.
- Visible controls and their actual behavior.
- Forms, search, filters, accordions, tabs, menus, carousels, buttons, and other controls only if present.
- Product/category relationships and cross-links.
- Images, icons, downloadable files and embedded content.
- Language switching and localized content if present.
- Cookie/privacy notices or consent mechanisms if present.
- Third-party integrations and external destinations.
- Sitemap and robots directives.
- Mobile and desktop layout variants.
- Pages unavailable during inspection and the conditions observed.

Artifacts:
- Application Inventory.
- Page/URL Inventory.
- Navigation and Link Inventory.
- Interactive Elements Inventory.
- External Dependency Inventory.
- Sitemap/robots observations.

### 5.2 Product overview
**Status: BASELINE DOCUMENT CREATED — PO-001 v1.0.** English and Russian files are committed under `docs/en/` and `docs/ru/`. The overview is a factual baseline; interactive behavior and complete route inventory remain unverified.

Document:
- Product purpose and target visitor tasks.
- Main content areas and information architecture.
- User journeys supported by the real site.
- External Atomy hand-off points and ownership boundaries.
- Supported and unsupported functionality.
- Assumptions, unknowns, and items requiring confirmation.

### 5.3 Test strategy
Define:
- Test levels and test types.
- Risk-based priorities.
- Manual versus automated coverage.
- Browser/device coverage based on available access and actual project needs.
- Content, usability, compatibility, accessibility, SEO and technical checks.
- Entry/exit criteria.
- Evidence and defect rules.
- Constraints and exclusions.

### 5.4 Test plan
Define:
- Scope and out-of-scope.
- Test objectives.
- Features to be tested.
- Test approach and techniques.
- Roles and responsibilities.
- Environment and data.
- Schedule and dependencies.
- Risks and mitigations.
- Deliverables and completion criteria.

### 5.5 Risk assessment
Assess, where applicable:
- Broken navigation or dead-end journeys.
- Incorrect external destinations.
- Missing or broken assets.
- Responsive layout failures.
- Content inaccuracies or inconsistent product information.
- Search failures if search exists.
- Browser-specific rendering and JavaScript failures.
- Accessibility barriers.
- SEO/indexing and metadata issues.
- Security misconfiguration and unsafe external links.
- Performance regressions and third-party dependency failures.

### 5.6 Environment specification
Record actual observed/tested:
- Date/time and timezone.
- OS and version.
- Browser and exact version.
- Device model/type.
- Viewport dimensions and device pixel ratio when available.
- Network conditions and VPN/proxy context when relevant.
- Test URL and build/release identifier if available.
- Tools and versions.
- Account state only if relevant; do not publish secrets.

### 5.7 Traceability
Map requirements/features → risks → checklist items/test cases → execution runs → defects → retests → regression cases. Do not invent requirements where no source exists; mark derived test conditions as such.

### Stage 2 deliverables
- `product-overview.md`
- `application-inventory.md`
- `page-url-inventory.md`
- `navigation-link-inventory.md`
- `interactive-elements-inventory.md`
- `test-strategy.md`
- `test-plan.md`
- `test-environment.md`
- `risk-assessment.md`
- `traceability-matrix.md`

Each substantive document must have English and Russian versions.

---

## 6. Stage 3 — Comprehensive manual testing

Manual testing is based on the actual inventory from Stage 2. The following is the coverage catalogue; individual checks are to be created only where applicable to observed product behavior.

### 6.1 Smoke testing
- Site availability and initial response.
- Main page renders without a blocking failure.
- Primary navigation is visible and usable.
- Key content sections load.
- Important internal destinations open.
- Important external Atomy destinations resolve as expected.
- No immediately blocking visual/runtime issue is observed.

### 6.2 Homepage
- Initial load and page completeness.
- Header, logo, navigation and footer.
- Hero content and primary call-to-action.
- Main sections and content cards.
- Links and buttons.
- Images and image loading behavior.
- Text clipping, overlap and unexpected empty areas.
- Scroll behavior and section order.
- Responsive rendering.
- Browser console/network observations where available.

### 6.3 Navigation and information architecture
- Header navigation destinations.
- Footer navigation destinations.
- Dropdown/menu behavior if present.
- Active/current navigation state if present.
- Logo/home navigation.
- Browser back/forward behavior.
- Direct URL access.
- Refresh on nested pages.
- Trailing slash and extension variants where relevant.
- Internal links and broken-link behavior.
- External links and expected new-tab behavior.
- Keyboard navigation and focus visibility.

### 6.4 Health section
- Section landing page and category navigation.
- Product/category cards and destinations.
- Product descriptions and content completeness.
- Cross-links and related content.
- Images, labels and call-to-action links.
- Direct opening and refresh of each discovered page.
- Responsive behavior and layout consistency.
- Content consistency between listing cards and detail pages.

### 6.5 Beauty section
- Section landing page and category navigation.
- Category cards and product cards.
- Product detail destinations.
- Product descriptions, headings and visible data.
- Image loading and image-to-product association.
- Internal cross-links.
- Responsive behavior.
- Listing/detail consistency.

### 6.6 Care and other product/content sections
- Inventory each actual section before testing.
- Verify category navigation and card destinations.
- Verify detail-page content and related links.
- Verify image associations and content consistency.
- Verify responsive layout and direct URL access.
- Do not assume sections or features that are not present.

### 6.7 Product detail pages
For each discovered product page:
- Correct URL and page title.
- Correct product identity and heading.
- Main image and gallery behavior if present.
- Description and content sections.
- Ingredients/specifications only where displayed.
- Related product links.
- CTA destination and external hand-off.
- Breadcrumbs/navigation if present.
- Missing content, broken images and layout issues.
- Direct access, refresh and browser navigation.
- Mobile/tablet/desktop presentation.

### 6.8 Search and filtering — conditional
Only if actual search/filter controls are found:
- Empty query.
- Typical valid query.
- Exact and partial terms.
- Case handling.
- Leading/trailing spaces.
- No-result behavior.
- Special characters and punctuation.
- Repeated searches.
- Clear/reset behavior.
- Keyboard submission.
- Result relevance and link destinations.
- Responsive behavior.
- Error handling and loading states.

If no site search exists, record NOT APPLICABLE with evidence rather than inventing test cases.

### 6.9 News, articles and editorial content — conditional
- Article listing and detail access.
- Title, date, summary and body consistency.
- Category/tag navigation if present.
- Pagination or load-more if present.
- Inline images and media.
- Related articles.
- External citations and outbound links.
- Share controls if present.
- Direct URL and refresh behavior.
- Responsive typography and media.

### 6.10 UI and visual consistency
- Alignment, spacing and hierarchy.
- Typography and readability.
- Consistent colors, borders, shadows and components.
- Image sizing, cropping and aspect ratios.
- Button/link visual states.
- Hover, focus, active and disabled states if present.
- Overflow, clipping and overlapping elements.
- Long text and unusual content lengths.
- Empty, loading and error states where present.

### 6.11 Responsive testing
Test representative and important page types at recorded viewport sizes:
- Small mobile.
- Typical mobile.
- Large mobile.
- Tablet portrait and landscape where feasible.
- Laptop.
- Desktop and wide desktop.

Check:
- Horizontal overflow.
- Navigation collapse and menu behavior.
- Text wrapping and readability.
- Card/grid column changes.
- Image scaling.
- Button size and touch target spacing.
- Footer layout.
- Fixed/sticky elements if present.
- Orientation changes.
- Browser zoom where relevant.

Record exact viewport dimensions; do not label a result simply “mobile” without dimensions.

### 6.12 Cross-browser compatibility
Use browsers available for actual execution. Potential matrix, subject to availability:
- Chromium-based browser.
- Firefox.
- Safari/WebKit on supported Apple device.
- iOS Safari.
- Android browser only if an Android test device/environment becomes available.

Check critical journeys, rendering, navigation, JavaScript behavior, media, fonts, responsive layout and external links. Record exact browser versions and do not claim coverage for browsers not tested.

### 6.13 Content quality and consistency
- Spelling and grammar observations.
- Heading hierarchy and duplicated text.
- Broken/missing text or placeholders.
- Consistency of product names and descriptions.
- Consistency between cards and detail pages.
- Language consistency.
- Date/price/specification formatting where shown.
- Misleading or unsupported claims as a content-quality observation, not automatically a software defect.
- Broken references and external resources.

### 6.14 Accessibility
Perform appropriate manual checks and, where useful, automated scans:
- Keyboard-only navigation.
- Visible focus indicator.
- Logical focus order.
- Semantic headings.
- Link purpose and accessible names.
- Button names and control labels.
- Alternative text for meaningful images.
- Decorative image handling.
- Color contrast.
- Text resizing and zoom.
- Form labels/errors if forms exist.
- Reduced-motion behavior if animations exist.
- Screen-reader spot checks where tools are available.

Automated accessibility scores do not replace manual verification. Record tool, version, page and limitations.

### 6.15 SEO and discoverability
- Page title and meta description.
- Canonical URL where applicable.
- Robots directives.
- Sitemap coverage and URL validity.
- Heading structure.
- Open Graph/social metadata.
- Structured data only if present.
- Image alt text.
- Internal linking.
- Redirect behavior.
- Indexability observations.
- Duplicate or conflicting metadata.
- Language/locale metadata if applicable.

Separate source/configuration inspection from live runtime/browser verification and from third-party search-engine indexing observations.

### 6.16 Technical and compatibility checks
- HTTP/HTTPS behavior.
- Redirect chains and status codes.
- Mixed content.
- Missing resources and failed requests.
- JavaScript errors.
- CSS/resource loading failures.
- Font and image loading.
- Cache behavior where observable.
- Compression and resource delivery observations.
- External dependency availability.
- Browser console and network evidence.
- Sitemap and robots accessibility.

### 6.17 Manual test artifacts
- Checklists by module.
- Detailed test cases with preconditions, steps, expected result and priority.
- Execution records grouped into immutable RUN records.
- Evidence references.
- Defect reports for verified failures.
- Retest records.
- Regression checklist.
- Test summary report.

---

## 7. Stage 4 — Defect management and retesting

### Defect record required fields
- Defect ID (`BUG-####`).
- Concise, specific title.
- Status.
- Severity and priority, with rationale.
- Environment and timestamp/timezone.
- Affected URL/module.
- Preconditions.
- Numbered reproduction steps.
- Expected result.
- Actual result.
- Reproducibility/frequency.
- Evidence: screenshot, video, console/network log as appropriate.
- Related test case and RUN ID.
- First observed version/date.
- Fix version/date when known.
- Retest result and linked RUN ID.
- Closure rationale.

### Defect lifecycle
New → Triaged → Open/In Progress → Fixed → Retest → Closed, or Reopened when a verified retest fails. Adapt labels only if the repository's chosen tracking mechanism requires it; preserve the meaning and history.

### Rules
- Do not create a BUG record for an unverified suspicion.
- Do not claim a developer fixed an issue without evidence.
- Keep fixed and closed records; do not erase them.
- Retest in a new run and preserve the original failure record.
- Distinguish product defects from content observations, environment problems and third-party outages.

---

## 8. Stage 5 — Automation QA: Python, Selenium and pytest

### 8.1 Preparation
- Verify local Python version and environment.
- Refresh Python fundamentals needed by the suite.
- Set up isolated virtual environment.
- Install pinned or bounded dependencies.
- Configure browser drivers or Selenium Manager as appropriate.
- Document setup and reproducible execution.

### 8.2 Framework structure
Planned components, adjusted only with documented rationale:
- `requirements.txt`
- `pytest.ini`
- `conftest.py`
- `tests/`
- `pages/` (Page Object Model where useful)
- `utils/`
- `data/`
- `reports/`
- `README.md`

### 8.3 Candidate automation coverage
Automate stable, repeatable checks where justified:
- Site availability and page load.
- Page title and key headings.
- Main navigation destinations.
- Important internal links.
- Selected category and product pages.
- Product card destinations.
- Image presence/basic load checks where reliable.
- Browser back/forward and direct page access.
- Search behavior only if search exists.
- Responsive viewport smoke checks.
- Critical external CTA destination validation without submitting personal data.

### 8.4 Engineering requirements
- Clear test names and IDs.
- Fixtures and setup/teardown.
- Explicit waits; avoid arbitrary sleeps where possible.
- Stable selectors and documented selector limitations.
- Parametrization for page inventories.
- Separate test data from test logic.
- Logging.
- Screenshot and useful diagnostics on failure.
- Deterministic cleanup.
- No credentials in source.
- Avoid brittle assertions on volatile third-party content.
- Mark tests that depend on external systems.
- Do not hide failures or silently convert them to passes.

### 8.5 Execution and reporting
- Local run instructions.
- Exact command and environment.
- RUN record for each meaningful execution.
- Pass/fail/skip counts from actual output.
- Failure logs and screenshots.
- Known flaky tests and reasons.
- Limitations and untested areas.
- CI suitability assessment.

---

## 9. Stage 6 — API investigation and Postman

### 9.1 Discovery first
Use browser DevTools/network inspection during ordinary site use to determine whether the application makes relevant first-party API requests. Record:
- Request URL and host.
- Method.
- Triggering action/page.
- Status and response type.
- Relevant headers, with secrets redacted.
- Payload/response structure only when safe and non-sensitive.
- CORS behavior if relevant.
- Whether request belongs to K-Life Hub, Atomy, analytics, CDN or another third party.

### 9.2 Scope decision
- If suitable first-party application APIs exist, design tests around observed endpoints and documented behavior.
- If the site is primarily static and no suitable application API exists, document that finding.
- Any separate practice API must be clearly labelled as an independent learning exercise, not K-Life Hub API coverage.

### 9.3 Postman coverage where applicable
- Request construction and methods.
- Status codes.
- Headers and content types.
- JSON schema/required fields where contract is known.
- Positive and negative cases.
- Query/path parameters.
- Authentication only with authorized test credentials, never public secrets.
- Error responses.
- Response-time observations without load generation.
- Environment variables with secret values excluded from Git.
- Collection organization and test scripts.
- Reproducible collection execution and report.

---

## 10. Stage 7 — Performance testing

### 10.1 Safe baseline
Start with low-impact, limited measurements:
- Browser navigation/load observations.
- Lighthouse runs at a controlled frequency.
- Core Web Vitals where measurable.
- Largest Contentful Paint, Interaction to Next Paint and Cumulative Layout Shift where supported.
- First Contentful Paint and other diagnostic metrics.
- Resource sizes and request counts.
- Image optimization observations.
- Third-party resource contribution.
- Desktop/mobile lab conditions.
- Repeatability and measurement variance.

Record date/time, URL, device/emulation, browser, network profile, tool version and run settings.

### 10.2 Load testing gate
No load, stress, spike, endurance or high-concurrency test against the public production site unless the site owner explicitly authorizes it and approves:
- Target environment.
- Test window.
- Request rate/concurrency.
- Duration and ramp-up.
- Monitoring and abort thresholds.
- Source IPs and contact/rollback plan.

If authorization is unavailable, do not run the test. Document the limitation and, if useful, use a local/staging system or an explicitly designated practice target.

### 10.3 Reporting
- Measurement methodology.
- Baseline and repeat runs.
- Raw outputs where safe.
- Summary tables and charts.
- Bottleneck hypotheses clearly labelled as hypotheses.
- Recommendations separated from observed facts.
- Limitations and environmental variance.

---

## 11. Stage 8 — Security testing

Only safe, authorized verification is in scope. No exploitation, destructive testing, credential attacks, access to other users' data, or intrusive scanning.

### Safe checklist areas
- HTTPS enforcement and redirect behavior.
- Certificate validity and hostname match.
- Mixed content.
- Security-related response headers where observable.
- Cookie attributes only for cookies actually set and safely inspectable.
- External link `rel` protections where relevant.
- Exposure of obvious secrets or debug information in public responses/source.
- Directory listing or accidental public file exposure checks only in a non-intrusive manner.
- Third-party scripts and dependency inventory.
- Known-vulnerability review of identified dependencies using trustworthy sources.
- Content Security Policy and other browser security controls if present.
- Form handling and data transmission only if real forms exist.
- Privacy-sensitive data exposure in URLs or client-side storage.

### Reporting
Record the exact safe method, target URL, date/time, evidence, impact, confidence and limitations. Do not publish exploit details or sensitive values. Escalate suspected serious exposure responsibly and avoid further access.

---

## 12. Stage 9 — CI/CD and GitHub Actions

### Planned work
- Define a stable default branch and simple branch/commit conventions.
- Use feature branches and pull requests where appropriate.
- Add GitHub Actions workflow for safe, repeatable checks.
- Set up Python dependency installation.
- Run lint/syntax checks only if tools are selected and documented.
- Run pytest suite.
- Publish test summaries and permitted artifacts.
- Retain screenshots/logs for failed tests where safe.
- Configure workflow permissions with least privilege.
- Avoid secrets unless a workflow genuinely requires them; use GitHub secrets and never print them.
- Document triggers, environment, dependencies and known limitations.

### Completion criteria
A clean, reproducible workflow run is linked from the repository, and its actual results are recorded. A workflow file existing alone is not completion.

---

## 13. Stage 10 — Regression testing

### Regression suite design
Select tests based on:
- Critical visitor journeys.
- High-risk modules.
- Previously confirmed defects.
- Shared components such as header/footer/navigation.
- High-change areas.
- Cross-browser/responsive risk.
- External hand-off points.

### Regression activities
- Maintain a versioned regression checklist.
- Link regression items to original test cases and defects.
- Run after relevant site changes or defect fixes.
- Record a new RUN for each execution.
- Compare results with prior runs.
- Track newly introduced failures and reopened defects.
- Do not treat unchanged historical PASS results as evidence of a new run.

---

## 14. Stage 11 — Final portfolio and summary

### Final deliverables
- Bilingual project README and master roadmap.
- Product overview and application inventory.
- Test strategy and test plan.
- Environment and risk documentation.
- Traceability matrix.
- Manual checklists and test cases.
- Actual execution records.
- Verified bug reports and retest history, if any.
- Evidence index.
- Automation framework, tests and reports.
- Postman collection and reports, if applicable.
- Performance baseline and report.
- Safe security checklist and report.
- CI/CD workflow and run evidence.
- Regression suite and reports.
- Final test summary report.
- Portfolio presentation and interview-ready explanation of scope, methods, results and limitations.

### Final report must distinguish
- What was planned.
- What was actually executed.
- What passed, failed, was blocked or not run.
- What defects were confirmed.
- What could not be tested and why.
- What was tested manually versus automatically.
- What belongs to K-Life Hub versus independent practice.
- What limitations remain.

---

## 15. Artifact naming, IDs and versioning

### ID prefixes
- `TC-####` — test case.
- `CHK-####` — checklist item.
- `BUG-####` — verified defect.
- `API-####` — API test.
- `AUTO-####` — automated test.
- `PERF-####` — performance test.
- `RUN-YYYYMMDD-NN` — execution run.
- `CR-####` — change request.
- `DOC-####` — controlled document.

IDs are stable and must not be reused after retirement.

### Document control
Every substantial artifact should state:
- Document ID.
- Title.
- Language.
- Version.
- Status.
- Date updated (ISO 8601 with timezone when recording an event).
- Related artifacts.
- Change history.

### Execution record minimum
- RUN ID.
- Start/end timestamps with timezone.
- Environment.
- Scope and test IDs.
- Actual result counts.
- Defect links.
- Evidence links.
- Executor/tool versions.
- Limitations and notes.

Never invent timestamps, device/browser versions, results or evidence.

---

## 16. Repository structure target

The structure is a target, not a claim that all directories/files already exist. Create directories through meaningful files as work progresses. Maintain English/Russian pairs for substantive documentation.

```text
klifehub-qa/
├── README.md
├── README.ru.md
├── ROADMAP.md
├── ROADMAP.ru.md
├── .gitignore
├── docs/
│   ├── en/
│   │   ├── product-overview.md
│   │   ├── application-inventory.md
│   │   ├── page-url-inventory.md
│   │   ├── navigation-link-inventory.md
│   │   ├── interactive-elements-inventory.md
│   │   ├── test-strategy.md
│   │   ├── test-plan.md
│   │   ├── test-environment.md
│   │   ├── risk-assessment.md
│   │   └── traceability-matrix.md
│   └── ru/
│       └── (matching Russian documents)
├── manual-testing/
│   ├── smoke/
│   ├── homepage/
│   ├── navigation/
│   ├── health/
│   ├── beauty/
│   ├── care/
│   ├── product-pages/
│   ├── search/
│   ├── news-articles/
│   ├── responsive/
│   ├── cross-browser/
│   ├── ui-ux/
│   ├── accessibility/
│   ├── seo/
│   └── technical/
├── test-cases/
│   ├── test-cases.md
│   └── test-execution/
├── bug-reports/
│   ├── open/
│   ├── fixed/
│   └── closed/
├── evidence/
│   ├── screenshots/
│   ├── videos/
│   └── logs/
├── automation/
│   ├── README.md
│   ├── requirements.txt
│   ├── pytest.ini
│   ├── conftest.py
│   ├── tests/
│   ├── pages/
│   ├── utils/
│   ├── data/
│   └── reports/
├── api-testing/
│   ├── README.md
│   ├── collections/
│   ├── environments/
│   ├── tests/
│   └── reports/
├── performance/
│   ├── lighthouse/
│   ├── k6/
│   ├── jmeter/
│   └── reports/
├── security/
│   ├── checklists/
│   └── reports/
├── regression/
│   ├── regression-checklist.md
│   └── reports/
└── reports/
    ├── test-summary/
    └── final-report/
```

---

## 17. Current verified project state

As of the document date:
- Public repository `klifehub/klifehub-qa` exists.
- English `README.md` exists.
- Russian `README.ru.md` exists.
- Both README files have been read back from GitHub and verified.
- This roadmap is being added as the controlling plan.
- No runtime test execution, defect discovery, automation execution, API test, performance test, or security test is claimed by this roadmap.

Update this section only when a state change is supported by a repository artifact or execution evidence.

## 18. Definition of project completion

The project is complete only when all approved stages have either:
- met their completion criteria with verifiable artifacts, or
- been explicitly marked NOT APPLICABLE/DEFERRED with a documented reason and owner decision.

The final portfolio must be honest about coverage and limitations. A large number of documents is not a substitute for real testing, reproducible evidence, and clear technical reasoning.
