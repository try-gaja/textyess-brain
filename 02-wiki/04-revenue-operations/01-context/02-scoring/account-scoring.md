---
status: emergent
scope: company
description: "How well an account fits, on a scale you can compare"
last-reviewed: 2026-11-27
tags: [revops]
related: []
---

# Account scoring

<!-- ground-default: observed: 2026-11-27 | status: active | trust: trusted | weight: 0.75 | source: https://www.textyess.com/it/customers · 05-projects/complete-your-brain/history.md -->

**An account's fit for TextYess, from 0 to 100, read from its store, its company register and its job ads, with nobody on a call.** The weights are our reading of 2026-11-27, built from the 20 customers named on TextYess's pages and in the press, before any of its closed deals was read; they are re-derived after the first 30 deals won and lost.

## The rows

| # | Row | Sweet spot | Adjacent | Zero |
|---|---|---|---|---|
| 1 | Geography | Italy or the United Kingdom, **10** | the rest of Europe, **5** | outside Europe, **0** |
| 2 | Industry | beauty, skincare, perfume, fashion, home, food or nutrition, **5** | another consumer brand selling online, **3** | unrelated, **0** |
| 3 | Size | €5M to €60M of revenue, **25** | €1M to €5M, or €60M to €350M, **13** | under €1M, or above €350M, **0** |
| 4 | Their customers | consumers who buy the same product again, **10** | a mix of repeat and one-off purchases, **5** | one-off purchases, **0** |
| 5 | The role that opens the door | a CRM, growth or ecommerce manager who arrived in the last six months, **10** | one in the role longer, **5** | absent, **0** |
| 6 | The technographic tell | a Shopify store with a WhatsApp button or click-to-WhatsApp ads and email sent from Klaviyo or Shopify Email, **20** | a Shopify, WooCommerce or PrestaShop store with an email tool, **10** | none, **0** |
| 7 | Funding or momentum | a round, new stores or a new market in the last six months, **10** | in the last twelve, **5** | older or none, **0** |
| 8 | Hiring into the function | several CRM, email, retention or customer care roles open, **10** | one role, **5** | none, **0** |

Row 5 reads the founder for segment A: a founder who posts about running the store alone scores 5.

## Where each row is read

| Row | Read from |
|---|---|
| Geography | the store's shipping countries and the company's registered office |
| Industry | the store's catalogue and its LinkedIn industry |
| Size | the company register for revenue, Atoka or the filed accounts in Italy and Companies House in the UK; the LinkedIn headcount when revenue is missing |
| Their customers | the catalogue: consumables, refills and subscriptions |
| The role that opens the door | LinkedIn, the titles and start dates of the people at the company |
| The technographic tell | the store's HTML, the Shopify theme and a `wa.me` link; the Meta Ad Library for click-to-WhatsApp ads; the email footer or the signup form for the email tool |
| Funding or momentum | the press, funding databases, the company's own news |
| Hiring into the function | the company's careers page and LinkedIn job ads |

## The bands

| Band | Score | Meaning |
|---|---|---|
| **High fit** | 80 and above | strong on the rows that matter, work it now |
| **Medium fit** | 55 to 79 | one or two rows sharp, the rest thin |
| **Low fit** | under 55 | misses the profile, nurture |

## When a row is unread

1. **A missing observable scores 0 and the score is provisional**: a field the list left empty, a site that did not answer.
2. **An account whose size cannot be read is not scored** until it is read.
3. **A killed account is not scored**, [[01-foundations/02-audience/01-icp/exclusion-rules.md]].
4. **A provisional score is labelled as one.** A score computed from a batch with gaps is overwritten by one computed on verified data, and the record says which one it holds.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria each row is drawn from
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the gate that runs before the score
- [[02-wiki/04-revenue-operations/01-context/02-scoring/account-tiering.md]], the tier the band feeds
- [[02-wiki/02-demand-generation/01-context/02-signals/signal-taxonomy.md]], the technographic tell of row 6

<!-- CTA -->
---

## Want the weights derived from your deals?

The weights above are our reading of what predicts a fit. Your closed-won and closed-lost deals show which rows separate the accounts you win from the ones you lose.

gaja runs that comparison on your pipeline, row by row, and sets the weights from it. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
