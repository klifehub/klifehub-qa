# Application Inventory

| Field | Value |
|---|---|
| Document ID | AI-001 |
| Version | 1.0 |
| Status | In Progress — partial baseline |
| Product | K-Life Hub |
| Base URL | https://klifehub.net/ |
| Language | English |
| Reviewed | 2026-12-24 |
| Related document | [Product Overview](product-overview.md) |
| Russian version | [Инвентаризация приложения](../ru/application-inventory.md) |

## 1. Purpose and status

This document records public routes and page elements discovered during a preliminary review of the live website. It is an inventory baseline, not a runtime test report. It does not claim that every URL or control has been discovered.

Evidence limitation: page content was inspected through public page extraction and links exposed by the homepage. Interactive behavior, complete sitemap coverage, footer navigation, responsive layouts, browser behavior, and control outcomes have not been verified in a hands-on browser session.

## 2. Discovered route inventory

| ID | Observed route | Page type | Purpose/content | Entry point | Observed elements/links | State |
|---|---|---|---|---|---|---|
| AI-P01 | / | Homepage | Main entry, category links, featured guides, news entry | Direct | Category links; featured article links; “All news” link; close control shown in extracted view | Observed; behavior not verified |
| AI-P02 | /health | Category landing | Health supplements and vitamins reference | Homepage category link | Search input; empty-state text; × button | Observed; control behavior not verified |
| AI-P03 | /beauty | Category landing | Korean skincare organized by care steps | Homepage category link | “All products” control/label; search input; empty-state text; × button | Observed; control behavior not verified |
| AI-P04 | /care | Category landing | Everyday personal-care products organized by area | Homepage category link | “All products” control/label; search input; empty-state text; × button | Observed; control behavior not verified |
| AI-P05 | /news | News listing | News and site updates entry point | Homepage “All news” link | Listing content was not extractable in this review | Route observed; page content requires browser review |
| AI-P06 | /hemohim | Editorial/product guide | HemoHIM informational article | Homepage featured content | Table of contents with in-page anchors; source links; article images; close control in extracted view | Observed; anchor/link behavior not verified |
| AI-P07 | /absolute-cellactive | Editorial/product guide | Absolute CellActive line overview | Homepage featured content | Table of contents; internal link to ingredients guide; article image; close control in extracted view | Observed; behavior not verified |
| AI-P08 | /ingredients | Editorial guide | Cosmetic ingredients and INCI guide | Homepage featured content / cross-link | Table of contents with in-page anchors; article content; close control in extracted view | Observed; behavior not verified |
| AI-P09 | /steps | Editorial guide | Korean skincare steps guide | Homepage featured content | Article content; close control in extracted view | Observed; behavior not verified |

### 2.1 URL observations

- Homepage links exposed clean routes such as /health, /beauty, /care, /hemohim, /absolute-cellactive, /ingredients, /steps, and /news.
- The page extraction tool displayed .html source URLs for several links and reported navigation to the clean route without the extension. This is a preliminary redirect observation only; HTTP status, redirect chain, canonical tags, and browser address-bar behavior must be confirmed manually.
- No complete sitemap-derived URL list has been established.
- The Home category is displayed on the homepage as “in development”; no public Home route was confirmed in this review.

## 3. Navigation and link inventory

| Source | Link/element | Destination | Notes |
|---|---|---|---|
| Homepage | Health category | /health | Public category entry |
| Homepage | Beauty category | /beauty | Public category entry |
| Homepage | Care category | /care | Public category entry |
| Homepage | Home category | Not confirmed | Marked “in development” |
| Homepage | HemoHIM featured article | /hemohim | Editorial guide |
| Homepage | Absolute CellActive featured article | /absolute-cellactive | Editorial guide |
| Homepage | Ingredients guide | /ingredients | Editorial guide |
| Homepage | 10 steps guide | /steps | Editorial guide |
| Homepage | All news | /news | News entry point |
| Absolute CellActive article | Ingredients guide | /ingredients | Internal cross-link |
| HemoHIM article | Table-of-contents anchors | Same page | Anchor destinations observed in extracted content |
| Ingredients article | Table-of-contents anchors | Same page | Anchor destinations observed in extracted content |

Header and footer link sets have not yet been exhaustively inspected.

## 4. Interactive elements inventory

| ID | Page | Element | Evidence | Current status | Manual verification needed |
|---|---|---|---|---|---|
| AI-CTL01 | /health | Search input | Input labelled “Search by name” in extracted page | Present; behavior unknown | Enter query, clear query, inspect results and empty state |
| AI-CTL02 | /beauty | Search input | Input labelled “Search by name” | Present; behavior unknown | Enter query, clear query, inspect results |
| AI-CTL03 | /care | Search input | Input labelled “Search by name” | Present; behavior unknown | Enter query, clear query, inspect results |
| AI-CTL04 | /health, /beauty, /care | × button | Button exposed in extracted page | Present; purpose/behavior unknown | Click and observe outcome |
| AI-CTL05 | /beauty | “All products” selector/entry | Text exposed in extracted page | Element type and behavior unknown | Determine whether it is a tab, filter, button, or static label |
| AI-CTL06 | /care | “All products” selector/entry | Text exposed in extracted page | Element type and behavior unknown | Determine whether it is a tab, filter, button, or static label |
| AI-CTL07 | Article pages | Table-of-contents links | Anchor links exposed on article pages | Present; behavior unknown | Click each anchor and verify scroll target |
| AI-CTL08 | Homepage | Category/article/news links | Links exposed in homepage content | Present; behavior not verified | Open each link and verify destination |
| AI-CTL09 | Article pages | Source/cross-reference links | Links exposed in article content | Present; destinations not exhaustively checked | Verify destinations and external-domain hand-off |

No login, account, cart, checkout, or payment functionality was observed or added to scope.

## 5. Page relationships and preliminary user journeys

1. Homepage → category landing page → search or category/product selection (the latter behavior remains unverified).
2. Homepage → featured editorial article → table-of-contents section.
3. Homepage → news listing.
4. Absolute CellActive article → ingredients guide.
5. HemoHIM article → cited external sources (individual destinations require verification).

These are route-based candidate journeys, not executed test cases.

## 6. Sitemap, robots, canonical and external dependencies

| Item | Status | Notes |
|---|---|---|
| https://klifehub.net/sitemap.xml | Not verified | Direct retrieval was unavailable through the current inspection method; this does not establish absence |
| https://klifehub.net/robots.txt | Not verified | Direct retrieval was unavailable through the current inspection method; this does not establish absence |
| Canonical tags | Not verified | Requires source/browser inspection |
| HTTP status and redirect chain | Partially observed | Clean route navigation surfaced from .html links; status codes and full chain unknown |
| External Atomy destinations | Not yet inventoried | Must identify actual links in pages before recording |
| Other external sources | Partially observed | HemoHIM article exposes cited sources; every target not yet opened |
| Footer links | Not yet inventoried | Requires manual page review |

## 7. Manual browser review required

The owner can help complete the inventory using a normal browser. No site changes are required.

First manual task — category page inspection:
1. Open https://klifehub.net/health on a desktop or laptop.
2. Wait until the page finishes loading.
3. Capture one full-page screenshot if possible, or several screenshots covering the entire page.
4. Click the search field, type a product name that is visibly listed or known to be present, and capture the result. If no products appear, capture that state instead.
5. Do not infer a defect. Report exactly what appeared and whether the page changed.

Then repeat the same page capture (without inventing search terms) for:
- https://klifehub.net/beauty
- https://klifehub.net/care
- https://klifehub.net/news

If possible, include the browser name/version and viewport dimensions. Do not share passwords, account data, or private browser information.

## 8. Open questions and unknowns

- Is the extracted empty state the initial state, a delayed-loading state, or a search-result state?
- What are the exact controls and available choices on Beauty and Care?
- What product/detail routes are linked from the category pages?
- What content and pagination, if any, exist on /news?
- What are the complete header and footer destinations?
- Are there language controls, consent notices, or other overlays?
- What is the complete sitemap URL set?
- What canonical tags, HTTP status codes, and redirect chains are returned?
- Which external Atomy and third-party destinations are present?
- How do the pages render at mobile/tablet/desktop viewports?

## 9. Scope and limitations

Included: publicly accessible K-Life Hub pages, navigation, editorial content, category pages, visible controls, and outbound links.

Excluded: functionality owned by external Atomy services, and any site-owned account, login, cart, checkout, or payment flow not evidenced on K-Life Hub.

No PASS/FAIL results or bug reports are created by this inventory. All control behavior remains unverified until executed and recorded in a separate test run.

## 10. Change history

| Version | Date | Change |
|---|---|---|
| 1.0 | 2026-12-24 | Created partial route and control inventory from public homepage links and accessible page content. |
