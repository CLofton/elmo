# 11 Command Center

## Goal

Give an admin one view of how the team uses automation and what it saves.

## Profound Reference

- Metrics: active users, agent runs, total hours saved, projects tracked, cumulative or by period.
- Hours saved is an estimate from run counts and default per-category process times that an admin can edit.
- A leaderboard by runs, hours saved, and active days.
- Usage by category and comparison against anonymized peers, with opt-out.
- Available to Enterprise customers with at least ten agent runs.

## Elmo Today

`usage_events` records metered usage. There is no adoption view. This spec depends on spec 08.

## Scope

- `workflow_categories` with an editable `minutes_saved_per_run` default per category, stored in `organization_settings`.
- `rollup_automation_usage` (organization_id, day, user_id, brand_id, category, runs, succeeded, cost).
- An organization admin page: runs, active users, estimated hours saved with the assumption shown beside it, spend, usage by category, and usage by brand.
- A user table with runs and active days, exportable to CSV. Organizations can turn off per-user ranking.
- `GET /organizations/{id}/automation-usage` and MCP `get_automation_usage`.

## Acceptance Criteria

- Changing a category's minutes-per-run updates hours saved for past and future periods and shows the value used.
- Spend on the page reconciles with `usage_events` for the same period.
- With per-user ranking off, no individual names appear.

## Out of Scope

Peer benchmarks, which need the shared pool from spec 03 and enough participants to be meaningful.
