# 08 Agents and Workflows

## Goal

Let a team define repeatable marketing tasks that run on a schedule or a data change, use Elmo's data and connected tools, and produce reviewed outputs.

## Profound Reference

- Agents described in plain English, with generated name, goal, steps, guardrails, and a quality bar.
- Triggers: schedule, data change, connected-app event, web monitor, or on demand.
- Tools: platform data plus connected apps, with per-action approval.
- Outputs to documents, sheets, Slack, or other destinations.
- A visual Workflow builder with fixed paths and node types: input, output, LLM prompt, conditional, iteration, web research, scrape, API call, code, and human review.
- Full step-by-step run records, testing before publish, and team sharing.
- A template library of about 60 community and first-party agents across content creation, research, optimization, reporting, and outreach.
- Runs are metered in credits, with an estimate before and actual usage after.

## Elmo Today

- Background work runs on pg-boss in `apps/worker`.
- An MCP server (`apps/web/src/routes/api/mcp`) and an `aeo` skill let an external coding agent read Elmo data and manage prompts.
- The Opportunities report generates recommendations but takes no action.

## Design Choice

Build one runtime with two authoring modes rather than two products:

- **Workflow**: an explicit graph of typed steps. Deterministic, testable, and the form templates ship in.
- **Agent**: a goal plus allowed tools, executed as a tool-calling loop. Stored as a workflow with a single agent step, so runs, approvals, and metering are shared.

Ship Workflows first. They cover most of the listed templates and are far easier to make reliable.

## Scope

### Data Model

- `workflows` (id, organization_id, brand_id nullable, name, definition jsonb, version, status: draft or published, created_by).
- `workflow_triggers` (workflow_id, type: schedule, metric_change, webhook, or manual, config).
- `workflow_runs` (id, workflow_id, version, trigger, status, started_at, finished_at, cost) and `workflow_run_steps` (run_id, step_id, input, output, status, tokens, error).
- `approvals` (run_id, step_id, payload, status, decided_by).
- `artifacts` (id, organization_id, brand_id, run_id, type: document or table, title, content), consumed by spec 09.

### Step Types

| Step | Notes |
|---|---|
| Elmo data | Read analytics, prompts, citations, fan-out, claims, themes, and agent traffic through the same service layer the REST API uses |
| LLM prompt | Model from the configured provider, with the context pack from spec 07 attached by default |
| Web search and page fetch | Through an existing provider adapter; respects robots.txt |
| Conditional and iteration | Iteration has a hard item cap per run |
| HTTP call | Allowlisted hosts per organization |
| Integration action | From spec 10: write a doc, post to Slack, stage a CMS draft |
| Human review | Pauses the run and creates an approval |
| Quality check | Assertions on an output: length, required sections, banned claims from `context_rules` |

No arbitrary code step in the first version. It needs a sandbox and is a security project of its own.

### Triggers

- Schedule through pg-boss cron.
- Metric change: evaluated after `refresh-rollups`, for example a visibility drop of more than a set number of points week over week for a tag, or a new inaccurate claim cluster.
- Inbound webhook with a signed secret.

### Safety

- Any step that writes outside Elmo requires approval by default. An organization admin can pre-approve a specific workflow and destination.
- Publishing content live is always a separate approval from creating a draft.
- Every run stores full inputs and outputs per step. Secrets are redacted.
- Per-run and per-month spend caps, enforced before each paid step, metered through `usage_events`.

### Templates

Templates are workflow definitions checked in under `packages/lib/src/workflows/templates/`. First set, chosen to use data Elmo already has:

1. Weekly visibility report to Slack or email.
2. Citation share drop alert with a content brief.
3. Content brief from top-cited pages for a prompt.
4. AEO content refresh for an owned page, staged as a draft.
5. FAQ generator from query fan-out.
6. Uncited prompt finder with page recommendations.
7. FactCheck action: update content, create content, or draft outreach.
8. Sentiment action: draft outreach for a negative third-party source.
9. Outreach target list from cited domains.
10. Monthly brand health report.

### UI, API, and MCP

- A builder with a step list first; a graph canvas can follow.
- Run history with step-level detail, a test-run mode that stubs writes, and an approvals inbox.
- `GET/POST /workflows`, `POST /workflows/{id}/runs`, `GET /workflow-runs/{id}`, `POST /approvals/{id}`; MCP `run_workflow`, `list_workflow_runs`.
- Bulk apply: run one workflow across many brands in an organization with per-brand inputs.

## Acceptance Criteria

- The weekly report template runs on a schedule for a brand and delivers to a configured destination.
- A workflow with a CMS write pauses for approval and resumes on approve.
- A run that would exceed the spend cap stops before the paid step and reports why.
- A published workflow version is immutable; edits create a new version, and past runs show the version they used.
- One workflow can be started for 100 brands and its runs tracked as a batch.

## Open Questions

- Community template sharing needs moderation and is deferred.
- Whether agent mode uses a hosted tool-calling API or routes through the user's own MCP client.
