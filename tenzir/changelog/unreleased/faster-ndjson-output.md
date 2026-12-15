---
title: Faster NDJSON output
type: change
authors:
  - mavam
created: 2026-12-14T20:31:55.212212Z
---

`write_ndjson` and `write_json compact=true` now write ordered NDJSON faster. Two synthetic tests measured `write_ndjson strip_null_fields=true` over a single TCP connection:

- For nested events, throughput reached 2.94× that of the original writer.
- For events with lists of records, throughput rose from 374,000 to 563,000 events/s (1.50×) compared with the already optimized writer without the list improvement.
