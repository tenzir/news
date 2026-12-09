---
title: No pipeline failures during platform restarts
type: bugfix
authors:
  - aljazerzen
created: 2026-12-09T16:30:30.202355Z
---

Pipelines that use `ingest` or `secret` no longer fail when the platform restarts or is briefly unreachable. They wait for the platform to return instead.
