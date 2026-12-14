---
title: Faster DNS failures on static Linux
type: bugfix
authors:
  - tobim
created: 2026-12-14T08:14:48.384618Z
---

The static Linux binary now detects unreachable DNS servers sooner and keeps lookups for `localhost` and its subdomains local.
