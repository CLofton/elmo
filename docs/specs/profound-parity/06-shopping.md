# 06 Shopping

## Goal

Track how AI shopping results recommend, describe, and price a brand's products.

## Profound Reference

- Covers ChatGPT Shopping only.
- Visibility by product category, attribute accuracy, shopper sentiment, SKU-level analysis, the share of category queries that trigger the shopping interface, and which merchants hold the checkout options.
- Competitive targeting: queries where competitors return products and the brand does not.
- Actions aimed at product feeds, structured data, and retailer listings.
- No methodology is given beyond regular updates.

## Elmo Today

Scrapers return answer text, citations, and fan-out queries. Product cards are not parsed. This matters only for brands that sell physical or listed products.

## Scope

### Capture

- Extend the scrape result type in `packages/lib/src/providers/types.ts` with an optional `products` array: title, brand, price, currency, merchant, URL, rating, position, and raw attributes.
- Implement it first for whichever supported scraper returns ChatGPT product cards. Confirm against each provider's current docs before building, since none of the registry adapters parse them now.
- A prompt flag `shopping` so these prompts are tracked and reported separately.

### Data Model

- `products` (brand_id, sku, title, canonical_url, attributes) imported from a product feed URL or CSV.
- `run_products` (run_id, position, title, merchant, price, matched_product_id, matched_competitor_id).
- `rollup_shopping` (brand_id, day, model, category_tag, runs, shopping_triggered, brand_products_shown, top_merchant).

### Metrics

- Shopping mode rate: runs with product cards divided by runs.
- Shopping visibility: runs showing at least one of the brand's products divided by shopping-triggered runs.
- Attribute accuracy: shown price and attributes compared with the feed.
- Merchant share: share of shown brand products by merchant.

### Views, API, and MCP

A Shopping page with category visibility, a SKU table, merchant share, and a gaps list; `GET /brands/{id}/shopping`, `GET /brands/{id}/shopping/products`; MCP `get_shopping`.

## Acceptance Criteria

- A shopping-flagged prompt that returns product cards stores each card with merchant and price.
- A product whose shown price differs from the feed appears in an accuracy list.
- Brands with no product feed see an empty state, not broken charts.

## Open Questions

Provider coverage is the blocker. If no scraper exposes product cards reliably, this spec waits.
