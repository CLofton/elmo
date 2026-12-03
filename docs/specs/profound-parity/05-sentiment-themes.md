# 05 Sentiment Themes

## Goal

Move from a sentiment score to the narratives behind it: which themes are growing, on which engines, driven by which sources.

## Profound Reference

- Dedicated sentiment prompts (what customers think of a brand, pros and cons, comparisons).
- Topics and tags to group prompts by theme.
- A dashboard with score and positive or negative share by prompt, topic, and platform over time.
- A ranked list of recurring themes with mention counts, trend, and source URLs.
- Root-cause drill-down from a theme to the answers and the publishers or reviews behind it.

## Elmo Today

- Per answer and per company: sentiment (positive, neutral, mixed, negative), position, and the supporting passage, from Jev.
- `rollup_sentiment_quotes` backs the sentiment page (`packages/docs/content/docs/user-guide/sentiment.mdx`).
- Prompts have `tags` and `system_tags`.

## Scope

### Sentiment Prompt Set

- A system tag `sentiment` and a generator in `suggest-prompts.ts` that proposes evaluation prompts for the brand and each competitor. Shown as its own group in prompt settings.

### Theme Extraction

- New derived stage over stored quotes: assign each sentiment passage to a theme (for example price, support, outcomes, scheduling) and a polarity.
- Themes are discovered per brand by clustering passage embeddings, then named by LLM. A person can rename, merge, or pin a theme, and pinned names survive re-clustering.
- Tables: `sentiment_themes` (brand_id, name, pinned), `quote_themes` (quote_ref, theme_id, polarity), `rollup_sentiment_themes` (brand_id, day, model, theme_id, positive, neutral, negative).

### Source Attribution

For each theme, rank the cited URLs that appear in answers carrying it, from `citations`, labeled owned, competitor, or third party.

### Views

- Themes table: mentions, net sentiment, trend against the previous period, top sources.
- Theme detail: passages, engines, prompts, and sources, with links to the full answers.
- Filters by tag, engine, and date, consistent with the rest of the app.

### API and MCP

`GET /brands/{id}/sentiment/themes`, `GET /brands/{id}/sentiment/themes/{themeId}`, and MCP `get_sentiment_themes`.

## Acceptance Criteria

- A brand with 30 days of history shows at least its top themes with counts that sum to the classified passages.
- Opening a negative theme lists the specific answers and the third-party pages cited in them.
- Renaming a theme persists through the next reprocess.

## Out of Scope

Splitting a narrative problem from a real product gap automatically. Show the evidence and let the reader decide.
