---
title: Faster NDJSON output
type: change
authors:
  - mavam
created: 2026-12-14T20:31:55.212212Z
---

`write_ndjson` and `write_json compact=true` now write ordered NDJSON faster. In a synthetic test with nested events, `write_ndjson strip_null_fields=true` nearly tripled throughput over a single TCP connection.
