---
title: '`publish` and `subscribe` require a topic'
type: change
authors:
  - IyeOnline
created: 2026-12-14T14:50:12.804288Z
---

The `publish` and `subscribe` operators now require a topic. Pipelines that leave it out no longer use the topic `main`. Write `publish "main"` and `subscribe "main"` to keep their previous behavior.
