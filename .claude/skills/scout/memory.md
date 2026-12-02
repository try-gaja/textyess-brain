---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-11-27 | company | the site in two languages, server-rendered | curl -sL raw HTML, 27 reads | none; the logo strips are images, read only in a browser |
| 2026-11-27 | company | founders' profiles, the LinkedIn company page, the press, a podcast transcript | Exa search 5 and fetch 3 | the podcast transcript truncated at 16,000 characters |
| 2026-11-27 | competitors | TextYess's comparison posts, competitors' homes and pricing pages | curl -sL raw HTML, 23 reads; Exa search 10; Firecrawl 4 | Gorgias /about and /it, two Klaviyo paths and the TextYess Shopify listing answered 404 |
| 2026-11-27 | audience | case studies, the logo strip, company registers, job boards | curl -sL raw HTML, 23 pages and 12 logo images read visually; Exa search 8; the Ashby job board through its public API | /it/faq 404; the Ashby page is a script shell |
| 2026-11-27 | audience, deeper pass | Reddit threads, review sites, job ads | Firecrawl search with includeDomains reddit.com, excerpts only; Exa search 14 and fetch 2 | Exa fetch refused three Reddit thread pages |
| 2026-11-27 | narrative | Meta and LinkedIn ad libraries, the LinkedIn company page | Chrome, Playwright held by another chat | Trustpilot, G2 and Capterra answered 403; Exa returned an empty shell on Sifted, read by Firecrawl |
| 2026-11-27 | voice | the Framer markup, the press kit, the LinkedIn posts | curl -sL raw HTML, 18 pages and 1 zip download; Firecrawl branding 2; Exa search 5 | Instagram returned no post; the scraper's robots metadata held a Calendly pop-up's noindex, absent from the raw HTML |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
