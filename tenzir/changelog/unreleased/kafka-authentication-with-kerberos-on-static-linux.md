---
title: Kafka authentication with Kerberos on static Linux
type: bugfix
authors:
  - tobim
created: 2026-12-14T08:14:43.871722Z
---

You can now use `from_kafka` and `to_kafka` with SASL GSSAPI in the static Linux binary. The binary previously reported that no authentication mechanism was available.
