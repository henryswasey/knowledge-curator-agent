# references.md

Operational reference for the `[YOUR_TEAM_KNOWLEDGE_CURATOR]` routine. The routine reads this file on every run. Keep entries terse and machine-readable where possible.

> **This is a template.** Every value below is a placeholder. Fill in your own IDs, keys, and thresholds. The numbers in the threshold and failure-mode tables are *example defaults* — tune them to your own ticket volume before you rely on them.

**Last updated:** [DATE]
**Maintained by:** [OPERATOR]

---

## Atlassian context

| Field | Value |
| --- | --- |
| Cloud ID | `[CLOUD_ID]` |
| Site | https://[SITE].atlassian.net |
| Jira projects (sources) | `[EXAMPLE_PROJECT_2]` ([EXAMPLE_PROJECT_2_NAME] — primary), `[EXAMPLE_PROJECT_1]` (secondary) |
| Confluence space (destination) | `[SPACE_KEY]` — space ID `[SPACE_ID]` |

## Confluence page IDs (`[YOUR_TEAM_KNOWLEDGE_CURATOR]`)

| Page | ID | Role |
| --- | --- | --- |
| README — [YOUR_TEAM_KNOWLEDGE_CURATOR] | `[README_PAGE_ID]` | Root page. Parent of all routine pages. |
| [YOUR_TEAM_KNOWLEDGE_CURATOR] — Lessons Log | `[LESSONS_LOG_PAGE_ID]` | Memory mechanism. **Read FIRST on every run.** Routine never writes here. |
| Uncategorized Tickets Working Set | `[UNCATEGORIZED_PAGE_ID]` | Staging page. Rewritten wholesale each Mode B run. |
| Archived Runbooks | `[ARCHIVE_PAGE_ID]` | Stale-runbook destination after human go-ahead. |
| Quarterly Snapshots — Mode A | `[SNAPSHOTS_PAGE_ID]` | Write-once snapshot destination. Mode A only. |
| Routine Reference — [YOUR_TEAM_KNOWLEDGE_CURATOR] | `[ROUTINE_REFERENCE_PAGE_ID]` | Bus-factor safeguard. Mirrors both routine prompts. Read by humans, not the routine. |

Runbook parent/child page IDs are assigned at bootstrap. The routine discovers them by listing children of the README page and matching titles — do not hardcode.

## Slack

| Field | Value |
| --- | --- |
| Channel | `[DIGEST_CHANNEL_NAME]` |
| Channel ID | `[DIGEST_CHANNEL_ID]` |
| Workspace | https://[SITE].slack.com |

Weekly digest posts go to the channel. Halt-condition alerts go as DMs to `[OPERATOR]`.

## Canonical JQL strings

Both must be executed verbatim. The routine MUST echo the exact JQL it ran before reporting any counts. Replace the project keys, request types, and statuses with your own.

### Mode A — long-window snapshot (example: 180 days)

**[EXAMPLE_PROJECT_2]:**

    project = "[EXAMPLE_PROJECT_2]" AND "Request Type" in ("[REQUEST_TYPE_1]", "[REQUEST_TYPE_2]") AND status in ("Done", "Resolved", "Closed") AND resolved >= -180d

**[EXAMPLE_PROJECT_1]:**

    project = "[EXAMPLE_PROJECT_1]" AND status in ("Done", "Resolved", "Closed") AND resolved >= -180d

### Mode B — short-window steady state (example: 7 days)

**[EXAMPLE_PROJECT_2]:**

    project = "[EXAMPLE_PROJECT_2]" AND "Request Type" in ("[REQUEST_TYPE_1]", "[REQUEST_TYPE_2]") AND status in ("Done", "Resolved", "Closed") AND resolved >= -7d

**[EXAMPLE_PROJECT_1]:**

    project = "[EXAMPLE_PROJECT_1]" AND status in ("Done", "Resolved", "Closed") AND resolved >= -7d

**Date filter:** use `resolved`, not `updated`. Some Jira query paths silently substitute `updated`, which changes your result set. Verify the field once and record the result as a Lessons Log entry.

## Cross-project deduplication rules (optional — adapt or delete)

**Use this section only if your tickets can move between projects or queues.** In some setups a front-line or service-desk ticket is converted or escalated into a separate engineering project as the work grows, producing two ticket keys for one underlying problem. If your tickets never move between projects, delete this section and skip the dedup step in both prompts.

Below, `[EXAMPLE_PROJECT_2]` is the originating (front-line) project and `[EXAMPLE_PROJECT_1]` is the destination (engineering) project. Swap in your own keys.

**Detection:** Inspect the destination ticket's changelog (`Atlassian:getJiraIssue` with `expand=changelog`). Scan all changelog items where `field == "project"`. If any item's `fromString` equals your originating project's name, the ticket started in that project. Use the `Key` field-change event in the same history entry to recover the originating ticket key, and that history entry's `created` timestamp as the conversion time.

**Multi-hop chains:** If a ticket can pass through more than two projects before it lands, scan *all* `project` change events and use the one whose `fromString` matches your originating project as the true origin, not the most recent hop. Intermediate hops are irrelevant for attribution.

**Out-of-scope origins:** Decide which originating projects you do and do not want to count, and skip the rest. Document the decision here so the routine is deterministic.

**Counting rules:**
- Count each underlying problem ONCE, not once per key.
- Earliest creation date from the originating ticket.
- Most recent resolution date from the destination ticket.
- Combined comments in chronological order.
- Both ticket keys retained; destination key as primary.
- Runbook example display: `[EXAMPLE_PROJECT_1]-#### (originally [EXAMPLE_PROJECT_2]-####)`.

## Cluster thresholds (example defaults — tune to your volume)

| Rule | Example value |
| --- | --- |
| Cluster minimum (including Working Set entries) | 3 tickets |
| Same-week surge signal (digest watch-list, no auto-promote) | 2 tickets |
| Working Set bucket aging-out (no cluster mates found) | 12 weeks |
| Stale-runbook archive flag (zero new tickets) | 12 consecutive weeks |

These are starting points, not settings. A high-volume queue may want a higher cluster minimum; a low-volume one may want a longer aging window. Record any change as a Lessons Log entry so the reasoning is visible.

## Failure-mode handling (example defaults — tune to your volume)

| Failure | Action | Surface |
| --- | --- | --- |
| Tool call fails / times out | Retry once. On second failure, skip and continue. | Run metadata |
| Count anomaly (outside your expected band, e.g. <50% or >200% of last period) | **HALT before clustering.** | Slack DM |
| Cluster below threshold after dedup | Skip cluster. Note as candidate below threshold. | Run metadata |
| Lessons Log unreachable or garbage | **HALT.** Do not proceed without memory. | Slack DM |
| Digest publish failure | Retry 3× with 1-minute backoff. | Next run notices the gap |

The anomaly band is the most important value to tune. Set it from your own week-over-week variance, not the example numbers here.

## Routine context

| Field | Value |
| --- | --- |
| Runtime | Claude Code routines (research preview, launched April 2026) |
| Routine names | [YOUR_TEAM_KNOWLEDGE_CURATOR] — Mode B (scheduled) · [YOUR_TEAM_KNOWLEDGE_CURATOR] — Mode A (manual trigger only) |
| Mode B schedule | Weekly (example: a fixed morning slot). Pause it until your first live runs validate. |
| Mode A schedule | None — manual `Run now` only |
| Account owner | [OPERATOR] |
| Daily run cap | Per your plan's routine limits |
| Source of truth for prompts | The routines themselves; mirrored in the Routine Reference Confluence page (see ID above) |

## Infrastructure notes

- **Connector transports change.** MCP connector endpoints and transports are updated periodically. Confirm your Atlassian, Slack, and GitHub connectors are on current endpoints before relying on a scheduled run.
- **Legacy artifacts.** If you have an earlier draft runbook set from a prior attempt, record its location here and mark it do-not-modify until your new set is validated.

## Pointers

- **Build Plan:** your primary spec. Keep it wherever you keep specs; reference it here.
- **Lessons Log (`[LESSONS_LOG_PAGE_ID]`):** the routine MUST read this first on every run. Active lessons override defaults.
- **Routine Reference page** in `[SPACE_KEY]`: mirrors both routine prompts for bus-factor coverage.
