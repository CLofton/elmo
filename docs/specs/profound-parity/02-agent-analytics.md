# 02 Agent Analytics

## Goal

Show which AI bots crawl a site, which pages they fetch, and how much human traffic and conversion arrives from AI engines.

## Profound Reference

- AI crawler monitoring from server logs, not JavaScript tags, with verification that separates real bots from spoofed user agents.
- Attribution of human visits and conversions that come from AI engines.
- Content performance: which pages bots fetch and engines cite most.
- "Submit to AI Search" to push new content to crawlers.
- Log connectors for Akamai, CloudFront, Cloudflare, Fastly, Google Cloud CDN, Netlify, Vercel, and WordPress.
- The pages do not list which bots are tracked.

## Elmo Today

- `elmo lab audit` (docs in `packages/docs/content/docs/user-guide/agent-readiness-audit.mdx`) checks how crawlers and agents can reach a site. It is a one-off CLI check, not monitoring.
- `packages/config/src/ai-referral.ts` maps referrer hosts and UTM sources to engine names. Only the marketing site uses it.
- Citation data per URL is in `rollup_citation_urls` and `rollup_citation_pages`.

## Scope

### Ingestion

- `POST /api/v1/ingest/logs`: accepts batches of request records (timestamp, host, path, status, user agent, client IP, referrer, bytes). Authenticated with an ingest-only key scoped to one brand.
- Adapters that turn each platform's log format into that record shape: a Cloudflare Worker and Logpush config, a Vercel log drain, a Netlify log drain, CloudFront and Fastly log shipping recipes, and a WordPress plugin. Each lives in `plugins/` with a docs page.
- A small JavaScript snippet as a fallback for sites with no log access. It captures only AI referrals, never crawler hits, and the UI must say that.

### Classification

- `packages/lib/src/agents/bot-registry.ts`: a versioned list of AI user agents with operator, purpose (training, search index, user-triggered fetch), and published IP ranges or reverse-DNS suffix.
- Verification order: published IP range, then reverse DNS with forward confirmation, else mark as unverified. Spoofed traffic is counted separately and never mixed into bot totals.
- Human AI referrals are classified with the existing `ai-referral.ts` rules, moved from the marketing site into shared use.

### Data Model

- `agent_requests` (brand_id, ts, host, path, status, bot_id nullable, verified, referral_engine nullable, bytes). Partitioned by month, with a retention setting.
- `rollup_agent_pages` (brand_id, day, path, bot_id, requests, errors) and `rollup_ai_referrals` (brand_id, day, engine, landing_path, sessions, conversions).
- `conversion_events` (brand_id, ts, session_key, name, value), fed by an ingest endpoint or the Google Analytics integration in spec 10.

Raw IPs are used for verification and then dropped. Store a salted hash only if session stitching needs it.

### Views

- Crawler overview: requests by bot and purpose over time, verified against unverified.
- Pages: per path, bot fetches, error rate, last crawled, citations from `rollup_citation_pages`, and AI referral sessions side by side.
- Crawl problems: paths bots request that return 4xx or 5xx, and pages cited by engines that no bot has fetched in 30 days.
- Referrals: sessions and conversions by engine and landing page.

### Submit to AI Search

Ping IndexNow for new and changed URLs, and report which engines accept it. Do not claim coverage of engines with no public submission endpoint.

### API and MCP

`GET /brands/{id}/agent-traffic`, `GET /brands/{id}/agent-pages`, `GET /brands/{id}/ai-referrals`, plus MCP tools `get_agent_traffic` and `get_ai_referrals`.

## Acceptance Criteria

- A Cloudflare-hosted site can be connected by following the docs, and verified bot hits appear within an hour.
- A request with a known bot user agent from an unlisted IP is shown as unverified.
- The Pages view joins crawl, citation, and referral numbers for the same URL.
- Deleting a brand's log data removes raw and rollup rows.

## Open Questions

- Log volume on busy sites: decide between sampling at the adapter and filtering to bot and AI-referral requests before sending. Filtering at the edge is the default proposal.
