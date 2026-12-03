# 03 Benchmarking

## Goal

Tell a team whether their AI citation performance is good or bad relative to peers, page by page.

## Profound Reference

- A site percentile against a network of more than two million pages, with cohort filters by industry and company size.
- A top-cited-pages table with citation counts, deltas, and a grade.
- Inclusion requires a page to pass a citation threshold in a seven-day window. Participation is opt-in.
- One page says benchmarks refresh weekly and another says daily.

## Elmo Today

Competitor comparison exists per brand through `rollup_competitor_mentions` and share of voice. Nothing compares across brands or organizations.

## Scope

### Tier 1: Within-Instance Benchmarks

Works on any deployment, including self-hosted.

- `brand_cohorts` (organization_id, name) and `brand_cohort_members` (cohort_id, brand_id), so an operator can group brands, for example every location of one company.
- `rollup_benchmarks` (cohort_id, brand_id, week, metric, value, percentile, rank).
- Metrics: visibility, share of voice, sentiment score, average position, citations to owned domains, and citations per tracked prompt.
- A cohort leaderboard page and a per-brand panel showing percentile and movement.
- A cross-brand overview for organizations with many brands: sortable table, worst movers, and CSV export. This is the view a multi-location operator needs most.

### Tier 2: Shared Pool on Elmo Cloud

- Opt-in per organization, off by default. Only aggregated, anonymized page-level citation counts leave the tenant.
- A page enters the pool after passing a minimum citation count in seven days.
- Cohort labels (industry, size) are self-declared in organization settings.
- A cohort with fewer than a set minimum of members shows no percentile, to prevent re-identification.

### Page Grades

Great, Good, Fair, and Poor bands from percentile cut points defined in `packages/config`, documented with their thresholds.

### Worker and API

- `refresh-benchmarks` weekly job reading existing rollups.
- `GET /cohorts`, `GET /cohorts/{id}/benchmarks`, `GET /brands/{id}/benchmarks`, and MCP `get_benchmarks`.

## Acceptance Criteria

- An organization with 50 brands in one cohort sees each brand's percentile for every metric and can export the table.
- A self-hosted instance shows Tier 1 with no network calls.
- Opting out of the shared pool removes the organization's pages from future aggregates.

## Out of Scope

Matching the size of Profound's network. A self-hosted percentile describes the operator's own brands only, and the UI labels it that way.
