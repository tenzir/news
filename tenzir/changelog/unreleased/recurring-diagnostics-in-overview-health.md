---
title: Recurring diagnostics in Overview health counts
type: bugfix
authors:
  - raxyte
created: 2026-12-11T11:32:00Z
---

The Overview now counts warnings and errors from a pipeline's current run when they recur during the selected time range, even if they first appeared before it.

Find diagnostics in the pipeline’s Metrics tab. The Inspect tab no longer marks diagnostic locations in the running pipeline.

Built-in roles include the new permissions for live metrics and diagnostics. If you manage custom roles, review **Read** under **Workspaces** and **Pipelines** and **Diagnose** under **Pipelines** to keep the same access.
