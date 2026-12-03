# Profound Parity Specs

Specs for closing the feature gap between Elmo and Profound (tryprofound.com). Each file is one buildable workstream with a data model, worker jobs, API and MCP surface, UI, and acceptance criteria.

The Profound reference in each spec comes from Profound's public feature, pricing, and integrations pages as read in early December 2026. It is vendor marketing copy, not verified product behavior. Where those pages contradict each other, the spec says so.

## Gap Matrix

| Profound feature | Elmo today | Spec | Size |
|---|---|---|---|
| Answer Engine Insights: visibility, share of voice, citations, query fan-out, prompt tracking | Shipped | [12](12-platform-parity.md) covers the remaining deltas | S |
| Regions, languages, personas, more engines, CSV export, dashboards | Missing | [12](12-platform-parity.md) | M |
| Sentiment themes and root cause | Partial: sentiment score, position, quoted passages | [05](05-sentiment-themes.md) | M |
| FactCheck and Knowledge Base | Missing | [04](04-factcheck.md) | L |
| Prompt Volumes | Missing | [01](01-prompt-volumes.md) | L, with a hard data dependency |
| Agent Analytics: crawler logs, verification, AI referral attribution | Partial: `elmo lab audit` and a referrer classifier | [02](02-agent-analytics.md) | L |
| Benchmarking against a network | Missing | [03](03-benchmarking.md) | M, limited when self-hosted |
| ChatGPT Shopping | Missing | [06](06-shopping.md) | L |
| Context Manager | Missing | [07](07-context-manager.md) | L |
| Agents, Workflows, templates | Missing | [08](08-agents-and-workflows.md) | XL |
| AI Marketer, Projects, Documents, Sheets | Partial: Opportunities report | [09](09-ai-marketer-and-projects.md) | XL |
| Integrations (48 listed) | Partial: REST API, SDKs, MCP | [10](10-integrations.md) | L, incremental |
| Command Center | Missing | [11](11-command-center.md) | S, after 08 |

Sizes: S is days, M is one to two weeks, L is three to six weeks, XL is a quarter. They are estimates for one engineer who knows the codebase, and nothing here has been prototyped.

## What Cannot Be Matched With Code Alone

- **Prompt volume data.** Profound says its volumes come from licensed consumer panels of real AI conversations. No open dataset is equivalent. Spec 01 builds the product surface on pluggable volume sources and labels every figure with its source and confidence.
- **Network benchmarks.** Profound compares a site against the pages of its whole customer base. A self-hosted instance only sees its own brands. Spec 03 delivers within-instance benchmarks and an opt-in shared pool for Elmo Cloud.
- **A proprietary claim model.** Profound says FactCheck does not use one LLM to grade another. Spec 04 uses retrieval plus a judge model, with every verdict showing its evidence so a reviewer can overrule it.

## Build Order

1. **12 Platform Parity**: regions, personas, CSV export. Small, and every later spec filters by these dimensions.
2. **05 Sentiment Themes** and **04 FactCheck**: both are new analyses over answers already stored in `prompt_runs`, so they follow the existing extraction and rollup pattern.
3. **02 Agent Analytics**, then **03 Benchmarking**, which depends on its citation and crawl data.
4. **07 Context Manager**: 04's Knowledge Base becomes one of its inputs.
5. **08 Agents and Workflows**, then **10 Integrations** as agent tools and output destinations.
6. **09 AI Marketer and Projects**, then **11 Command Center**.
7. **01 Prompt Volumes** and **06 Shopping** run in parallel with the rest once a data source is chosen for each.

## Conventions Every Spec Follows

- Raw provider output stays append-only in `prompt_runs`. New analyses write to their own derived tables that can be dropped and rebuilt, and register a version in `packages/lib/src/analysis-versions.ts` so history is reprocessed when the analysis changes.
- Dashboards read from rollup tables refreshed by the worker, the way `rollup_prompt_runs` and `rollup_citation_urls` work now.
- Every table is scoped by `brand_id` or `organization_id` with row-level security enabled, matching `packages/lib/src/db/schema.ts`.
- Each feature ships with REST endpoints in `packages/api-spec`, a matching MCP tool, and a docs page in `packages/docs`.
- Paid external calls are metered through `usage_events` and gated by `packages/config/src/entitlements.ts`.
- Each metric is documented with its formula, so the "every number can be re-derived" promise in the README still holds.
