# 04 FactCheck

## Goal

Measure how accurately AI engines describe a brand, trace each wrong claim to the page that caused it, and suggest the fix.

## Profound Reference

- Extracts atomic factual claims from answers and checks each against a Knowledge Base, marking it accurate or inaccurate. Subjective statements go to Sentiment.
- Clusters claims by theme, scores accuracy overall and per engine, and tracks weekly movement.
- Traces an inaccurate claim to the cited URL and labels the source as owned, competitor, or third party.
- Per claim: reasoning, ground-truth text, causing pages, and the share of responses containing it.
- Suggested actions: update content, create content, or draft outreach.
- The Knowledge Base is built by crawling the domain, uploading files, or syncing Google Drive and Notion.
- Profound says the claim model is proprietary and not an LLM grading an LLM. It lists FactCheck as Enterprise only.

## Elmo Today

Answers are stored raw with citations. Jev judges mentions and sentiment per answer (`apps/worker/src/mention-judge`). There is no ground truth and no claim extraction.

## Scope

### Knowledge Base

- `kb_sources` (brand_id, type: crawl, upload, or url, location, status, last_synced_at).
- `kb_documents` (source_id, title, url, content_hash, text) and `kb_chunks` (document_id, text, embedding) using pgvector in the existing Postgres.
- `kb_facts` (brand_id, statement, category, source_chunk_id, pinned, superseded_by): short, verifiable statements such as a price, a duration, a location, or a policy. Extracted by LLM, editable and pinnable by a person. A pinned fact always wins.
- Jobs: `crawl-kb-source` (sitemap-driven, respects robots.txt, reuses `packages/lib/src/website-excerpt.ts` and `text-extraction.ts`), `extract-kb-facts`, and a weekly re-crawl that flags changed facts for review.

### Claim Pipeline

A new derived stage after mention judging, versioned in `analysis-versions.ts` so it can be re-run over history:

1. **Extract**: for each answer that mentions the brand, produce atomic claims about the brand, each with the supporting passage. Drop opinions.
2. **Retrieve**: fetch the nearest `kb_facts` and chunks for each claim.
3. **Verify**: a judge returns accurate, inaccurate, or unverifiable, with the fact it relied on and a one-sentence reason. No matching fact means unverifiable, never inaccurate.
4. **Attribute**: link the claim to the citations of that answer whose page text contains it. Fetch and cache cited page text for this.
5. **Cluster**: group equivalent claims so a recurring error is one row with an occurrence rate.

### Data Model

- `run_claims` (run_id, brand_id, text, passage, verdict, fact_id, reason, cluster_id, analysis_version).
- `claim_clusters` (brand_id, canonical_text, theme, verdict, first_seen, last_seen).
- `claim_sources` (cluster_id, url, domain, source_type: owned, competitor, or third_party).
- `rollup_claim_accuracy` (brand_id, day, model, theme, claims, accurate, inaccurate, unverifiable).

### Metrics

- Accuracy score: accurate divided by accurate plus inaccurate. Unverifiable claims are reported separately and excluded.
- Occurrence rate: share of brand-mentioning answers in the window containing the cluster.

### UI, API, and MCP

- FactCheck page: accuracy over time by engine, top inaccurate claims, and a claim detail view with evidence, causing pages, and a "Mark as Correct" override that creates or edits a fact.
- Knowledge Base page under brand settings: sources, facts, and a review queue.
- `GET /brands/{id}/factcheck`, `GET /brands/{id}/claims`, `GET/POST /brands/{id}/kb/sources`, `GET/POST/PATCH /brands/{id}/kb/facts`; MCP `get_factcheck`, `list_claims`.
- Suggested actions on each cluster feed the Opportunities report now and agents in spec 08 later.

## Acceptance Criteria

- Given a fact stating a price and an answer stating a different price, the claim is marked inaccurate, shows the fact, and lists the cited page that carried the wrong price.
- A claim with no related fact is unverifiable and does not lower the accuracy score.
- Overriding a verdict updates the fact and re-judges that cluster's history.
- An eval set in `evals/` with labeled claims reports precision and recall for the verify step, and CI fails if it regresses.

## Open Questions

- Judge model: reuse Jev if it supports claim verification, else the onboarding LLM target. Measure both on the eval set before choosing.
- Cost: one extraction call per brand-mentioning answer. Sample a configurable fraction of runs per prompt per day by default.
