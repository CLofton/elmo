# 07 Context Manager

## Goal

Keep one maintained, sourced description of each brand that every generated output draws on, so content and recommendations stay accurate and on-voice.

## Profound Reference

- Four areas: Brand Context, Personal Context, Knowledge Base, and Synced Data (calls, Slack, email, opt-in).
- Six Brand Records. The FAQ names them Company, Market, Offerings, Audience, Strategy, Execution; the UI cards show Competitor in place of Market.
- A pipeline that extracts facts, clusters them into inferences weighted by source authority and recency, and organizes those into records. Every block shows its source and is editable.
- When a missing fact would change an answer, the assistant asks one question. Stale or contradictory content is flagged.

## Elmo Today

A brand has a name, website, aliases, domains, and competitors. Onboarding analysis (`packages/lib/src/onboarding/analyze.ts`) reads the website once to suggest these. Nothing is retained as reusable context.

## Scope

### Records

- `context_records` (brand_id, type: company, audience, competitors, offerings, strategy, execution, voice; body as structured blocks; updated_at).
- `context_blocks` (record_id, text, source_refs, confidence, status: suggested, accepted, or rejected, edited_by).
- `context_rules` (brand_id, rule, severity): hard constraints such as claims that must never be made. Regulated industries need this more than tone guidance.
- `user_preferences` (user_id, organization_id, key, value) for personal context such as report format.

### Sources

The Knowledge Base from spec 04 is the main input. Synced sources (Slack, call transcripts, Drive, Notion) arrive through spec 10 and are opt-in per source.

### Pipeline

1. Extract candidate statements from new or changed Knowledge Base documents.
2. Merge with existing blocks: reinforce, contradict, or add.
3. Write suggestions to a review queue. Nothing becomes accepted context without a person approving it, unless the brand turns on auto-accept for non-conflicting additions.
4. Flag blocks whose sources changed or disappeared.

### Context Assembly

`packages/lib/src/context/assemble.ts` returns a token-budgeted context pack for a task: relevant accepted blocks, all hard rules, and the caller's preferences. The Opportunities report (`apps/worker/src/report-worker.ts`) is the first consumer, then agents in spec 08.

### Organization-Level Inheritance

An organization can hold shared records that brands inherit and override. A company with many locations writes its voice and compliance rules once.

### UI, API, and MCP

A Context page per brand with records, sources per block, a review queue, and rules; `GET/PATCH /brands/{id}/context`, `GET/POST /brands/{id}/context/rules`; MCP `get_brand_context`.

## Acceptance Criteria

- After a Knowledge Base crawl, each record has suggested blocks, each linked to its source passage.
- A hard rule is included in every assembled context pack regardless of budget.
- An organization-level rule appears in every brand's pack unless overridden.
- Editing a block records who changed it and keeps the previous text.

## Out of Scope

Asking clarifying questions mid-task belongs to the agent runtime in spec 08.
