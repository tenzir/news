---
title: Event export to Databricks
type: feature
authors:
  - jachris
created: 2026-12-14T16:00:00.000000Z
---

You can now send security events to a Delta table in Databricks with the
[`to_databricks`](https://tenzir.com/docs/reference/operators/to_databricks)
operator. It creates the table if needed and adds columns as new fields appear.

```tql
subscribe "ocsf"
to_databricks "security.ocsf.events",
  workspace="https://dbc-a1b2c3d4-e5f6.cloud.databricks.com",
  warehouse_id="abcdef0123456789",
  volume="/Volumes/security/ocsf/staging",
  token=secret("databricks-token")
```
