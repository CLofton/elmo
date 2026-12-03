# 12 Platform Parity

## Goal

Close the smaller gaps in the core tracking product that the other specs depend on.

## Profound Reference

- Daily runs on up to ten engines (one page says nine): ChatGPT, Perplexity, Claude, Gemini, Google AI Overviews, Google AI Mode, DeepSeek, Exa, Muse Spark, and Qwen.
- More than 30 languages and 150 regions.
- Results by brand, competitor, topic, region, and audience persona.
- CSV export, custom dashboards, SSO through SAML or OIDC, and role-based access.

## Elmo Today

- Engines are configured through `SCRAPE_TARGETS` (`packages/config/src/scrape-targets.ts`, `packages/config/src/models.ts`) with adapters in `packages/lib/src/providers/registry`.
- Prompts have tags but no region, language, or persona. The schema has no such columns.
- Roles exist in `packages/config/src/roles.ts`; API keys can be read-only and brand-scoped.
- Shareable reports exist. There is no general CSV export from dashboard tables.

## Scope

### Regions and Languages

- Add `region` and `language` to prompts, defaulting to brand-level settings, and pass them to adapters that accept a location. Each adapter declares which regions it supports in the registry; unsupported combinations are rejected at save time with the reason.
- Carry `region` and `language` through `prompt_runs` and every rollup key so all pages can filter by them.
- City-level location matters for local businesses. Support it where the provider does, and show clearly when a provider only offers country level.

### Personas

- `personas` (brand_id, name, description). A prompt can be assigned a persona, and the persona text is supplied as conversational context only on providers that allow it.
- API-model providers support this directly. Scrapers of consumer apps mostly do not, so persona tracking is limited to the providers that do, and the UI says which.

### Engines

- Add adapters for engines Profound lists that Elmo lacks, in order of what existing providers already expose: DeepSeek and Qwen through an API provider first, then Exa. Confirm current provider support before starting each one.
- A coverage table in the docs generated from the registry, so claims stay true.

### Exports and Dashboards

- CSV export on every dashboard table and on raw runs, streamed for large ranges.
- Saved views: a named set of filters and columns per user, shareable inside the organization.
- An organization overview across all brands with the same filters. Spec 03 adds percentiles to it.

### Bulk Administration

- Bulk create and update of brands, competitors, and prompts from CSV or JSON, with a dry run that reports what would change. `packages/lib/src/bulk-prompts.ts` covers prompts today; extend the pattern to brands.
- Prompt templates with variables (for example city and service) applied across many brands, so a change to the template updates every brand's prompt set.

### Access

- OIDC and SAML sign-in for self-hosted deployments.
- A brand-restricted member role, so a location manager sees only their brand.

## Acceptance Criteria

- A prompt set to a city-level region runs with that location on providers that support it and is refused with an explanation on those that do not.
- Every dashboard table downloads as CSV with the active filters applied.
- A CSV of 300 brands with prompts imports in one operation after a dry run.
- Editing a prompt template updates the prompts of every brand using it, keeping run history attached.
- A brand-restricted member cannot read another brand through the UI, API, or MCP.
