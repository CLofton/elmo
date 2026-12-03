# 10 Integrations

## Goal

Connect Elmo to where content is published, where traffic is measured, and where teams work.

## Profound Reference

48 integrations in nine groups: ads (2), application development (2), CDN and logs (8), CMS (10), lifecycle marketing (3), marketing intelligence (6), productivity (10), web analytics (3), and web search (4).

## Elmo Today

A REST API with TypeScript and Python SDKs, an MCP server, API keys with read-only and brand scoping, and encrypted credential storage in the `secrets` table (`packages/lib/src/secrets`).

## Scope

### Framework

- `packages/lib/src/integrations/` with one interface: `connect`, `test`, `actions`, `triggers`, `sync`.
- `integrations` (id, organization_id, brand_id nullable, type, config, secret_ref, status, last_checked_at). Credentials go through the existing secrets layer.
- OAuth where the vendor requires it, API key or webhook otherwise. A connection can be made at organization level and shared by all brands.
- Each integration declares actions for spec 08 and data sources for specs 02, 04, and 07.

### Priority Order

| Tier | Integrations | Unlocks |
|---|---|---|
| 1 | Slack, email, generic webhook | Alerts, report delivery, approvals |
| 1 | Google Search Console, Google Analytics | Search demand proxy for spec 01, conversions for spec 02 |
| 1 | WordPress, Webflow, generic headless CMS over REST | Staging content drafts |
| 2 | Cloudflare, Vercel, Netlify, CloudFront, Fastly log adapters | Spec 02 ingestion |
| 2 | Google Drive, Notion | Knowledge Base sync for spec 04 |
| 2 | Google Docs and Sheets | Workflow outputs |
| 3 | HubSpot, Salesforce | Lead and conversion data against AI referrals |
| 3 | Contentful, Sanity, Shopify, Drupal, Adobe Experience Manager | More CMS targets |
| 3 | Microsoft Teams, Linear, Jira, monday.com | Task handoff |
| 3 | LinkedIn, Klaviyo, Customer.io, Google Ads | Distribution templates |

Web search and research providers are covered by the provider registry and are not repeated here.

### CMS Contract

`listPages`, `getPage`, `createDraft`, `updateDraft`, `publish`. `publish` is a separate permission and a separate approval. Updates carry the page's last-modified marker and fail if the page changed since it was read.

### Operations

- A health check per connection with a visible status and last error.
- Outbound webhooks for run finished, metric threshold crossed, new opportunity, and new inaccurate claim, signed with a per-endpoint secret.

## Acceptance Criteria

- A Slack connection receives the weekly report and an approval request with working buttons.
- A WordPress connection can stage a draft revision of an existing page without changing the live page.
- A revoked credential shows as failing within one check interval, and dependent workflows stop with a clear error.
- One organization-level connection can be used by every brand in the organization.

## Out of Scope

Matching the count of 48. Tier 3 is built on demand.
