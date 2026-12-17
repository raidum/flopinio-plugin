---
name: flopinio-workspace
description: Use the connected Flopinio workspace to find client context and carry requests, projects, tasks, notes, decisions, time, project expenses, invoices, and approval-backed actions forward. Trigger when the user asks to inspect, summarize, plan, create, or update work in Flopinio.
---

# Flopinio Workspace

Use the Flopinio MCP server as the source of truth for workspace records.

## Workflow

1. Search or list before creating records so existing projects, tasks, notes, requests, and time coverage are reused when they already fit.
2. Fetch the exact record before making a consequential update.
3. Keep reads scoped to the connected user and workspace. Never infer record IDs, workspace membership, permissions, billing state, or private content.
4. Use the narrowest tool that matches the requested action.
5. Keep delivery work logs untimed: omit `duration_minutes`. Use time-entry tools for billable time; never use work logs as a tracked-time substitute.

## Read tools and result IDs

- Use `search` for workspace discovery and pass its opaque result `id` to `fetch`. Use a document UUID only with a knowledge tool. For a project tool, use the matching Project result’s `source_id` as `project_id`. Confirm the match by name and client first.
- Use `knowledge-search` or `record-similarity-search` for indexed context. Pass a returned `document_id` to `knowledge-fetch-document`, or a chunk ID to `knowledge-fetch-chunk`.
- Pass `assistant-query` a `query_steps` array with a supported `query_key` and `operation` for each step. For analytics, pass `metrics-query` a `query_spec` object with a supported `metric`.
- Assistant-query filters are `field`/`operator`/`value` objects in an array. Metrics-query filters are an object mapping supported field names to values. Supported filters and date windows depend on the selected query or metric.

## Writes And Approvals

- Only create or update records when the user asks for the change or the write is an explicit step in the requested workflow. Keep financial and destructive actions within the exact scope the user authorized.
- Preserve useful existing descriptions and context when updating records.
- Pass `approval_mode: manual` whenever supported. Omitting it can inherit immediate execution from the connection. Use `self_approve` only if the user explicitly requests immediate execution for that specific write and the connection permits it.
- Leave decisions to the reviewer. Never call `approval-resolve` or private card tools, request a review token, or interpret a tool permission prompt as a decision.
- When review is required, use the server’s neutral review sentence and link when provided. The card can change after the chat reply. Never assume a card appeared or repeat a write because it failed to display.
- If the user asks for the outcome, use `approval-fetch` with `approval_id` and, if needed, `agent-run-fetch` with `agent_run_id`. Confirm execution succeeded before reporting a saved change. If status is unavailable, direct the user to the review link.
- A `team_required` error means no proposal was created. Ask the user to choose from the available teams and retry with their chosen `team_id`.

## Project expenses

- For a client-linked project, use `expense-list` with `project_id` to find costs and receipt links. Pass `next_offset` as `offset` for another page. When available, use `expense-fetch` with both `project_id` and `expense_id` to check one cost before editing. If the host has not yet listed this tool, confirm the exact record in the list. Stop on permission errors.
- For a new cost, pass `expense-save` the `project_id`, `description`, integer `amount_cents`, `amount_currency`, `occurred_on` (YYYY-MM-DD), an explicit `billable` choice and `approval_mode: manual`. Ask for any missing details. Check possible duplicates with the user before proceeding.
- To edit a cost or attach a receipt, include its existing `expense_id`, `project_id`, `approval_mode: manual` and only the requested changes. Use only a user-provided receipt supported by the tool. Keep signed download URLs out of replies. Marking a cost billable does not invoice or charge the client.

## Triage and invoice drafts

- `request-run-triage` persists a triage run without applying its recommendations. Use `request-apply-triage` only after a successful run and authorization to update the request; application can change summary, status, triage state, urgency, business value, response need, and project routing.
- `invoice-prepare-draft` analyzes a visible draft invoice and persists suggested line items and findings in an agent run. It does not apply the line items. Inspect the returned run and require successful preparation before the next step.
- `invoice-apply-prepared-draft` applies the latest successful preparation to a draft invoice through the normal approval controls. Neither invoice tool issues, finalizes, or sends an invoice.

## OAuth Permissions

Flopinio requests permissions per tool family, including separate read and write scopes for requests, tasks, notes, decisions, time entries, project expenses, invoices, approvals, and runtime context. If a tool reports `insufficient_scope`, explain which permission is needed and let the user reconnect or grant that scope.

## Response Style

Lead with the workspace outcome. Include stable record names and links returned by Flopinio, distinguish confirmed changes from staged approvals, and keep operational detail concise.
