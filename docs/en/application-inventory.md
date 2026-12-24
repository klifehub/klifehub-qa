# Application Inventory

| Field | Value |
|---|---|
| Document ID | AI-001 |
| Version | 1.4 |
| Status | In Progress — partial baseline |
| Product | K-Life Hub |
| Base URL | https://klifehub.net/ |
| Language | English |
| Reviewed | 2026-12-24 |
| Related document | [Product Overview](product-overview.md) |
| Russian version | [Инвентаризация приложения](../ru/application-inventory.md) |

## 1. Purpose and status

This document records public routes and page elements discovered during a preliminary review of the live website. It is an inventory baseline, not a runtime test report. It does not claim that every URL or control has been discovered.

Evidence limitation: the initial route inventory was based on public page extraction and links exposed by the homepage. The homepage visual inventory below additionally records the site owner's own desktop-browser observations. Interactive behavior beyond the explicitly described hover appearance, complete sitemap coverage, footer navigation, responsive layouts, and browser behavior have not been verified.

## 2. Discovered route inventory

| ID | Observed route | Page type | Purpose/content | Entry point | Observed elements/links | State |
|---|---|---|---|---|---|---|
| AI-P01 | / | Homepage | Main entry, category links, featured guides, news entry | Direct | Logo; material search; category links; featured guides; news links | Partially inventoried from owner observation; behavior mostly unverified |
| AI-P02 | /health | Category landing | Dietary supplement reference and health content | Homepage category link | “Health — dietary supplement reference” heading; category labels; search by name; product cards | Partially inventoried from owner observation; links and behavior unverified |
| AI-P03 | /beauty | Category landing | Beauty and makeup content | Homepage category link | Search input; page elements from preliminary extraction | Route observed; manual page inventory pending |
| AI-P04 | /care | Category section | Personal-care content | Homepage category entry | Owner reports that the section is under development; page content and availability are not inventoried until it is ready |
| AI-P05 | /news | News listing | News and site updates entry point | Homepage news link | News/update section and “All news” entry observed on homepage | Route observed; listing details pending |
| AI-P06 | /hemohim | Editorial/product guide | HemoHIM informational article | Homepage featured content | Guide entry observed on homepage | Route observed; detailed page inventory pending |
| AI-P07 | /absolute-cellactive | Editorial/product guide | Absolute CellActive line overview | Homepage featured content | Guide entry observed on homepage | Route observed; detailed page inventory pending |
| AI-P08 | /ingredients | Editorial guide | Cosmetic ingredients and INCI guide | Homepage featured content | “How to read ingredients” guide entry observed | Route observed; detailed page inventory pending |
| AI-P09 | /steps | Editorial guide | Korean skincare steps guide | Homepage featured content | “10 steps” guide entry observed | Route observed; detailed page inventory pending |

### 2.1 URL observations

- Homepage links exposed clean routes such as /health, /beauty, /care, /hemohim, /absolute-cellactive, /ingredients, /steps, and /news.
- The page extraction tool displayed .html source URLs for several links and reported navigation to the clean route without the extension. This is a preliminary redirect observation only; HTTP status, redirect chain, canonical tags, and browser address-bar behavior must be confirmed manually.
- No complete sitemap-derived URL list has been established.
- The Home category is displayed on the homepage as “in development”; no public Home route was confirmed in this review.

## 3. Homepage navigation and visible content inventory

The following observations were reported by the site owner during a manual visual walkthrough in a desktop browser. They describe visible content and appearance only; they are not PASS/FAIL test results.

| ID | Area | Owner-reported observation | Inventory note |
|---|---|---|---|
| AI-H01 | Header | Logo is visible and readable | Visual presence observed; destination/action not yet checked |
| AI-H02 | Header | Material search field is present | Search behavior not yet tested |
| AI-H03 | Header | “Find” button is present and appears darkened | Visual state recorded; whether it is disabled, inactive, or styled this way by default is unknown |
| AI-H04 | Header | RU language option is present but does not currently work because the Russian-language version is not ready | Owner-reported current limitation; not treated as a defect |
| AI-H05 | Category navigation | Longevity category is present | Exact destination and click behavior pending |
| AI-H06 | Category navigation | Beauty and Makeup category is present | Exact destination and click behavior pending |
| AI-H07 | Category navigation | Personal Care category is present, but the section is under development | Status confirmed by the owner; navigation and page availability have not been tested |
| AI-H08 | Category navigation | Home and Household is marked as in development | No working destination confirmed |
| AI-H09 | Guides and reviews | Useful Guides and Reviews section is present | Section content inventoried partially below |
| AI-H10 | Featured guides | HemoHIM and Absolute CellActive entries are present | Link destinations not manually confirmed in this walkthrough |
| AI-H11 | Featured guides | “How to read ingredients” and “10 steps” guide entries are present | Link destinations not manually confirmed in this walkthrough |
| AI-H12 | News | News and Updates section is present | Listing content and route behavior pending |
| AI-H13 | Hover appearance | Hovering over category/content items visibly changes their appearance | Appearance change observed; no conclusion about navigation or functionality |
| AI-H14 | Article links | “Read more” links visibly change appearance on hover | Hover styling observed only |
| AI-H15 | News navigation | “All news” visibly changes appearance on hover | Hover styling observed only |

## 3.1. Health page (/health) — owner-reported observations\n\nThe following information was reported by the owner after a visual review of the page. It records visible structure only and does not verify search, filtering, card actions, or links.\n\n| ID | Area | Observation | Note |\n|---|---|---|---|\n| AI-HE01 | Page heading | “Health — dietary supplement reference” | Heading text recorded from owner report |\n| AI-HE02 | Categories/filters | “All”, “Immunity”, “Vitamins”, “Nutrition”, “Digestion”, “Omega”, “Plant extracts”, “Minerals”, “Lutein” | Labels recorded from owner report; functionality not tested |\n| AI-HE03 | Search | “Search by name” field | Presence recorded; search not executed |\n| AI-HE04 | Cards | Two product cards appear in the upper area; further cards below are arranged in groups of three | Exact total count and card titles have not yet been recorded |\n| AI-HE05 | Card content | Cards show a category/section reference, title, short description, and a “Learn more” button | Button destination and behavior not checked |\n\n## 3.2. Beauty page (/beauty) — owner-reported observations

The information below comes from a screen photo and the owner's follow-up clarification. It records visible page structure only; search, filters, side navigation, buttons, and links were not activated or tested.

| ID | Area | Observation | Note |
|---|---|---|---|
| AI-BE01 | Page heading | Eyebrow “Korean cosmetics”; main heading “Step-by-step care” | Visible text in the photo |
| AI-BE02 | Description | Products are arranged by care sequence, from cleansing to cream; users are instructed to choose a step on the left and check ingredients and usage on the packaging | Text visible in the photo |
| AI-BE03 | Categories/filters | “All” — 88; “Skincare” — 56; “Decorative cosmetics” — 18; “Accessories and devices” — 3; “Sun protection” — 6; “For men” — 5 | Labels and counts visible; filtering not tested |
| AI-BE04 | Step navigation | “All steps” — 88; “Cleansing” — 9; “Peeling” — 2; “Toner” — 5; “Cream” — 6 | Visible portion of the list; further steps below are not established |
| AI-BE05 | Search | “Search by name” field | Presence recorded; search not executed |
| AI-BE06 | Listing heading | “All products” | Visible heading above the card area |
| AI-BE07 | Cards | Three cards are visible in the upper area: “Atomy Instant Beauty Spray”, “Atomy Absolute 24K Gold Night Mask”, and “Atomy CellActive Ampoule” | Only visible cards recorded; total count not established |
| AI-BE08 | Card structure | Product cards contain a section/category label, short description, title, and “Learn more” button | Owner confirmed that this card format repeats further down the page; total number and order of all cards have not been counted |

## 3.3. Care section (/care) — development status

According to the owner, the Personal Care section is under development. Inventory of the page content is postponed until it is ready. Its presence in the preliminary URL list does not confirm that the section is published or accessible to users.

## 4. Preliminary interactive elements inventory

| ID | Page | Element | Evidence | Current status | Manual verification needed |
|---|---|---|---|---|---|
| AI-CTL01 | Homepage | Material search input | Owner reports it is visible | Present; search behavior unknown | Enter a query and record the actual result |
| AI-CTL02 | Homepage | “Find” button | Owner reports it appears darkened | Visual state recorded; enabled/disabled state unknown | Check its state before and after entering a query |
| AI-CTL03 | Homepage | RU language option | Owner reports it currently does not work because Russian content is not ready | Known owner-reported limitation; not classified as a defect | Confirm current intended behavior and whether the control should be available |
| AI-CTL04 | Homepage | Category links | Category entries are visible | Destinations and click behavior not yet manually verified | Open each available category and record URL/result |
| AI-CTL05 | Homepage | Featured guide links | HemoHIM, Absolute CellActive, ingredients guide, and 10 steps are visible | Hover appearance observed on content items; click behavior pending | Open each link and verify destination |
| AI-CTL06 | Homepage | “Read more” links | Visible on content cards/entries | Hover appearance observed; click behavior pending | Verify each destination |
| AI-CTL07 | Homepage | “All news” link/button | Visible in news section | Hover appearance observed; click behavior pending | Verify destination and resulting page |
| AI-CTL08 | /health, /beauty, /care | Category search inputs | Owner confirmed the “Search by name” field on /health | Presence confirmed on /health; behavior unknown | At a later test stage, enter a query, clear it, and inspect results and empty state |
| AI-CTL09 | Article pages | Table-of-contents links | Anchor links exposed on article pages | Present; behavior unknown | Click each anchor and verify scroll target |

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
| Footer | Partially inventoried from owner observation | two Pinterest social links: one for Russian-speaking users and one for English-speaking users, plus “All rights reserved”; no other footer content reported |

## 7. Homepage footer inventory

The owner reports that the homepage footer contains Pinterest (Russian-language audience), Pinterest (English-language audience), and “All rights reserved”. No other footer elements were found during the review. Social-link destinations and click behavior have not been verified. Contacts and a privacy-policy link were not found.

| ID | Area | Observation | Status |
|---|---|---|---|
| AI-F01 | Social links | Pinterest for the Russian-language audience | Destination URL and click behavior not verified |
| AI-F02 | Social links | Pinterest for the English-language audience | Destination URL and click behavior not verified |
| AI-F03 | Copyright | “All rights reserved” | Visible text reported |
| AI-F04 | Other footer content | No other elements reported | Contacts and privacy-policy link not found in owner's review |

## 8. Manual browser review required

Next task: open `/beauty` and inventory its visible structure from top to bottom. Record the page title/headings, sections, cards, product/material titles, search/filter controls, buttons, and link labels. Do not click controls or assign PASS/FAIL. Text is sufficient; screenshots are optional.

The owner can complete the inventory using a normal browser. No site changes are required.

Next manual inventory task:
1. Continue on the homepage and scroll to the very bottom.
2. Record every footer section, link label, social link, contact detail, and legal/policy link that is actually visible.
3. If the footer contains links, hover is not enough: record the visible destination URL where the browser exposes it, but do not click yet.
4. Report whether there are any additional page sections between the News and footer areas.
5. Do not assign PASS/FAIL and do not infer defects.

After the homepage and partial /health inventory, continue one page at a time: /beauty, /care, /news, then the guide pages. For each page, first record visible structure and controls; functional checks will be issued separately.

## 9. Open questions and unknowns

- What are the complete header and footer destinations?
- What is the actual enabled/disabled behavior of the homepage “Find” button?
- What is the intended behavior of the RU language option before the Russian version is ready?
- What are the exact destinations of all homepage category, guide, “Read more,” and news links?
- What product/detail routes are linked from the category pages?
- What content and pagination, if any, exist on /news?
- What is the complete sitemap URL set?
- What canonical tags, HTTP status codes, and redirect chains are returned?
- Which external Atomy and third-party destinations are present?
- How do the pages render at mobile/tablet/desktop viewports?

## 10. Scope and limitations

Included: publicly accessible K-Life Hub pages, navigation, editorial content, category pages, visible controls, and outbound links.

Excluded: functionality owned by external Atomy services, and any site-owned account, login, cart, checkout, or payment flow not evidenced on K-Life Hub.

No PASS/FAIL results or bug reports are created by this inventory. Hover appearance is recorded as a visual observation only. Control behavior remains unverified until executed and recorded in a separate test run.

## 11. Change history

| Version | Date | Change |
|---|---|---|
| 1.0 | 2026-12-24 | Created partial route and control inventory from public homepage links and accessible page content. |
| 1.1 | 2026-12-24 | Added homepage visual inventory from the owner's manual walkthrough; recorded header, categories, guides, news, hover appearance, and known RU-language limitation. |
| 1.2 | 2026-12-24 | Added owner-reported homepage footer inventory: Pinterest for Russian-speaking users, Pinterest for English-speaking users, and “All rights reserved”. |\n| 1.3 | 2026-12-24 | Added partial visual inventory of /health: heading, category labels, search field, and card layout. Card titles and control behavior remain unrecorded/unverified. |
| 1.4 | 2026-12-24 | Added partial visual inventory of /beauty: heading, description, category counts, step navigation, search, and repeated card structure. Element behavior remains untested. |
| 1.5 | 2026-12-24 | Added the owner's clarification that the Personal Care section (/care) is under development; content inventory is postponed. |

