---
title: Stricter HTTP request parsing
type: bugfix
authors:
  - tobim
created: 2026-12-09T16:56:15.615804Z
---

The HTTP servers of `accept_http`, `accept_otlp`, `accept_splunk`, `accept_opensearch`, and `serve_http` now reject requests with a malformed `Content-Length` header, and close the connection after rejecting an HTTP/1.1 `Upgrade` request. Behind a proxy, both could be used to smuggle a request past it.

HTTPS requests to an IP address no longer send that address as the TLS server name.
