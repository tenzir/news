---
title: Faster and more reliable JSON reading
type: change
authors:
  - mavam
created: 2026-12-15T06:45:51.647413Z
---

In synthetic tests with about one million events, `read_ndjson` used 21–30% less CPU time across flat, mixed, and nested records. `read_json` used 22% less CPU time on flat records.

Both readers also handle malformed objects that previously could cause a crash. `read_ndjson` warns and resumes on the next line. `read_json` reports an error because it has no reliable way to locate the next document.
