---
title: TCP connections to hosts with multiple addresses
type: bugfix
authors:
  - tobim
created: 2026-12-14T08:14:46.535795Z
---

When a hostname resolves to multiple addresses, `from_tcp`, `to_tcp`, `from_mysql`, and `from_microsoft_sql` now try the other addresses if the first connection fails. This helps when a host advertises both IPv4 and IPv6 but only one is reachable.
