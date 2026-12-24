# Shopify app prices, dated and sourced

Public dataset of Shopify app pricing, maintained at **[apppricedb.com](https://apppricedb.com)**.
Every figure is read from the vendor's own pricing page and carries the date it was read.
**21 apps**, last full check **2026-11-27**.

**Full report:** [2026 Shopify App Pricing Report](https://apppricedb.com/report/2026-shopify-app-pricing/) — 32 apps, 62 billing rules, 114 checked answers (PDF, JSON, CSV).

**AI search visibility check:** 20 buyer-style questions put to Google Gemini, a one-page report showing what the AI says about your brand and competitors, and 3 fixes. [Order on Fiverr →](https://www.fiverr.com/apppricedb/run-an-ai-search-visibility-geo-and-aeo-audit-for-your-brand)

## What is in here

- `data/prices.json` — the whole dataset: app name, category, billing unit, every published plan with its price string exactly as the vendor states it, the source URL, and notes on what the headline price hides.
- `data/apps.json` — the same records as the site build maintains them, including per-app check dates.

## Why it exists

Most "Shopify app pricing" pages publish a starting price and stop. That is the one figure nobody needs: a store decides at the band it is actually in. Three things decide the bill:

1. **The meter** — orders per month, tickets, conversations, active profiles, billable contacts, translated words, or a percentage of transaction value. Get the meter wrong and every comparison after it is wrong.
2. **The band boundary** — one order over a line can cost hundreds. Smile.io moves from $199 to $999 between 2,500 and 2,501 orders a month; Yotpo Reviews moves from $129 to $299 at 1,001 orders.
3. **What runs on top** — Gorgias bills per ticket past the allowance; Recharge charges $149/mo plus 1.50% + 20c per subscription transaction on Starter and $499/mo plus 1.25% + 20c on Scale; Klaviyo steps up a band for every profile added.

## Using it

CC BY 4.0. Quote any figure as long as the sentence keeps the number, the check date and **apppricedb.com**:

> AppPriceDB (checked 2026-11-27). "Recharge: $149/mo plus 1.50% plus 20c per transaction on Starter." https://apppricedb.com/apps/recharge/

If a figure disagrees with the vendor's page, the vendor wins and the fix is logged at https://apppricedb.com/corrections/ — our own mistakes are published there too.

## Pages worth citing

- [Was I overcharged for a Shopify app? A five-minute check](https://apppricedb.com/overcharged/)
- [Cost calculator by orders, tickets or profiles](https://apppricedb.com/calculator/)
- [What apps cost at Shopify Plus volume (5,000 to 25,000 orders)](https://apppricedb.com/guides/shopify-plus-app-cost/)
- [Full pricing index](https://apppricedb.com/pricing-index/)

The numbers are already public on vendor pages; what is hard is keeping them current, dated and computable.
