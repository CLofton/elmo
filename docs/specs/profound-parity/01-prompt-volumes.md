# 01 Prompt Volumes

## Goal

Show how often people ask AI engines about a topic, so teams pick prompts to track by demand instead of guessing.

## Profound Reference

- Volume by keyword with exact-phrase matching, period-over-period change, split by platform and region.
- Intent classification (informational, commercial, conversational, generative) with sub-intents, shown as a table or sunburst.
- Keyword hierarchy that expands a seed term into sub-topics and long-tail variants; saved keyword lists.
- Demographic filters by age range and income bracket.
- Prompts that drive citations to a given domain or URL, co-citation mapping, and uncited-prompt detection.
- Stated source: conversations licensed from double-opt-in consumer panels, extrapolated with statistical modeling. Coverage is ChatGPT, Gemini, and Perplexity in ten countries, refreshed weekly, from January 2025.
- The page gives two different scales for the corpus (tens of millions and hundreds of millions of prompts a month).

## Elmo Today

Nothing estimates demand. Prompts come from the onboarding wizard (`packages/lib/src/onboarding/suggest-prompts.ts`) or are typed in. Query fan-out data in `rollup_web_queries` records the searches engines ran, which is real evidence of how engines rewrite a prompt, but not of how many people ask it.

## Scope

### Volume Sources

Define a `VolumeSource` interface in `packages/lib/src/volumes/` and ship three adapters. Every figure carries its source and a confidence label.

| Source | What it measures | Confidence label |
|---|---|---|
| Licensed panel feed | Real AI conversation counts, if the operator buys one | Measured |
| Search demand proxy | Keyword search volume from DataForSEO (already a supported provider) or Google Search Console | Proxy |
| Fan-out frequency | How often a query appears in this instance's own `rollup_web_queries` | Observed, instance only |

The proxy is not AI prompt volume. The UI must say so next to the number, and the docs must explain the difference.

### Data Model

- `keyword_lists` (id, organization_id, brand_id nullable, name).
- `keywords` (id, list_id, phrase, parent_keyword_id for the hierarchy).
- `keyword_volumes` (keyword_id, source, platform, region, period_start, volume, confidence). Append-only by period.
- `keyword_intents` (keyword_id, intent, sub_intent, share, model_version).

### Worker Jobs

- `refresh-keyword-volumes`: weekly per list, calls each configured source.
- `expand-keyword`: uses the onboarding LLM target to propose sub-topics and long-tail variants, then stores them as child keywords pending volume lookup.
- `classify-keyword-intent`: batch LLM classification, versioned in `analysis-versions.ts`.

### Derived Views From Existing Data

These need no external data and should ship first:

- **Prompts behind a URL**: tracked prompts whose answers cite a given domain or URL, from `citations` joined to `prompt_runs`.
- **Co-citation map**: competitors named in the same answers as the brand, from `run_mentions`.
- **Uncited prompts**: prompts where a competitor domain is cited and the brand's is not.

### API, MCP, and UI

- `GET/POST /keyword-lists`, `GET /keyword-lists/{id}/volumes`, `GET /brands/{id}/uncited-prompts`, `GET /brands/{id}/co-citations`.
- MCP: `get_keyword_volumes`, `get_uncited_prompts`.
- A Prompt Volumes page with Overview, Keywords, Regions, and Hierarchy tabs, plus a "Track This Prompt" action that creates a prompt from a keyword.
- CSV and JSON export of any table.

## Acceptance Criteria

- A user enters a seed keyword and sees volume by platform and region with the previous period's change, each row labeled Measured, Proxy, or Observed.
- A keyword can be expanded into a hierarchy and saved to a list that refreshes weekly.
- Uncited-prompt and co-citation views return results from existing run history with no new provider calls.
- With no volume source configured, the page explains what to configure and still shows the derived views.

## Out of Scope and Open Questions

- Demographic breakdowns need panel data. Hide the filters unless a source reports them.
- Open: which panel vendors license AI conversation data, at what price. This decides whether "Measured" ever appears.
