---
title: Snowflake writes in static Linux builds
type: change
authors:
  - tobim
created: 2026-12-14T08:55:18.303536Z
---

You can now use `to_snowflake` with the static Linux binary. All builds insert batches of events directly into Snowflake without a temporary stage. If you select plugins explicitly, replace `snowflake` with `to_snowflake`. The TQL operator name stays the same.
