---
title: Snowflake writes in static Linux builds
type: change
authors:
  - tobim
created: 2026-12-14T08:55:18.303536Z
---

You can now use `to_snowflake` with the static Linux binary. The operator groups events into compressed files and loads them with `COPY INTO` through a temporary Snowflake stage. If you restrict outbound traffic, allow HTTPS access to the stage’s cloud storage endpoint. If you select plugins explicitly, replace `snowflake` with `to_snowflake`. The TQL operator name stays the same.

Use `parallel 4 { to_snowflake … }` to write through four Snowflake sessions in one pipeline. The default `create_append` mode and `append` support parallel writes. The `create` mode always uses one writer.
