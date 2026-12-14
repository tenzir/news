---
title: AWS operators with the S3 plugin disabled
type: bugfix
authors:
  - tobim
created: 2026-12-13T16:53:08.215501Z
---

You can now disable the `s3` plugin and still write to Amazon Security Lake. Disabling both `s3` and `to_amazon_security_lake` no longer causes a crash when signing CloudWatch requests.
