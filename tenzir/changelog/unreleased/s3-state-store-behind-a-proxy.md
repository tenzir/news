---
title: S3 state store behind a proxy
type: bugfix
authors:
  - aljazerzen
created: 2026-12-09T12:38:03.048973Z
---

A deployment that keeps its state in S3 now reaches it through its configured proxy, as `from_s3` and `to_s3` already did. Previously, in a network where S3 is reachable only through a proxy, the deployment couldn't read or write its state, even with `TENZIR_HTTPS_PROXY` set.
