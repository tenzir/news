---
title: Azure storage and catalog-vended GCS tokens for Iceberg
type: feature
authors:
  - mavam
created: 2026-12-15T19:45:00.000000Z
---

The `from_iceberg` and `to_iceberg` operators now support Apache Iceberg tables backed by Azure Blob Storage and ADLS Gen2 (`abfs://`, `abfss://`, `az://`, and `https://<account>.blob|dfs.core.windows.net/...`), using standard `adls.*` catalog properties and vended storage credentials.

Both operators also honor catalog-vended Google Cloud Storage OAuth2 tokens (`gcs.oauth2.token`) alongside service-account keys and Application Default Credentials.
