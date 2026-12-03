# 09 AI Marketer and Projects

## Goal

Turn measurement into a managed loop: surface the opportunities worth acting on, run the work, and show whether the metric moved.

## Profound Reference

- A background assistant that surfaces weekly opportunities from all platform data: visibility gaps, sentiment drops, rising prompt volume, falling benchmarks, and content gaps against the sitemap.
- Accepted opportunities become Projects with a brief, tasks linked to agents, context, and tracked impact on a target metric.
- Chat interface over the same data.
- Documents and Sheets as working surfaces; Sheets run an agent across rows.
- Capabilities marketed beyond AEO: content calendar, social posts and images, sponsored-answer ads, PR corrections, launch kits, and brand consistency scans.

## Elmo Today

`brand_opportunities` and `apps/worker/src/report-worker.ts` produce a prioritized Opportunities report per brand. It is a document to read, with no state, owner, or follow-up measurement.

## Scope

### Opportunities as Records

- `opportunities` (id, brand_id, type, title, evidence jsonb, target_metric, baseline, status: new, accepted, dismissed, or done, source_report_id).
- Types map to data that exists as each spec lands: visibility gap, uncited prompt, citation decay, inaccurate claim, negative theme, crawl problem, benchmark drop.
- Dismissing an opportunity records why, and the generator stops resurfacing it.

### Projects

- `projects` (id, brand_id or organization_id, goal, target_metric, target_value, status, owner).
- `project_tasks` (project_id, title, workflow_id nullable, run_id nullable, status, assignee).
- `project_metric_snapshots` (project_id, day, value) written by the rollup job, so the project page charts the metric from the day the project started with task completions marked on the timeline.
- Accepting an opportunity creates a project with a drafted brief and proposed tasks, each mapped to a template from spec 08 where one fits.

### Chat

A chat panel whose tools are the same read endpoints the MCP server exposes, plus project creation and workflow runs behind approval. This reuses the MCP tool definitions rather than a second tool layer.

### Documents and Tables

- A simple document editor and a table view over `artifacts` from spec 08, with version history and comments.
- Table mode: each row is an input set, a workflow runs per row, and outputs fill columns.
- Export to Markdown, CSV, and the integrations in spec 10. Do not build a full office suite.

### Multi-Brand Operation

- An organization-level opportunities feed that groups the same opportunity across brands, for example one wrong claim repeated for 40 locations, and creates one project with per-brand tasks.

### Beyond AEO

Social, ads, PR, and launch kits are workflow templates plus integrations, not new subsystems. Add them as templates after the core loop works. Image generation and paid placements in AI engines depend on third-party APIs that should be confirmed available before any commitment.

## Acceptance Criteria

- Each weekly run adds new opportunities without duplicating open ones.
- Accepting one creates a project with a brief, tasks, and a baseline metric.
- The project page shows the metric trend from the start date with task completions marked.
- The chat panel answers a visibility question with the same numbers as the dashboard.
- An opportunity shared by many brands can be accepted once for all of them.

## Out of Scope

Attributing a metric change to a task causally. The project page shows timing, and the docs say correlation is all it shows.
