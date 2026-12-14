---
title: Deployments pause telemetry after a rejected key
type: bugfix
authors:
  - aljazerzen
created: 2026-12-14T14:05:06.519787Z
---

A deployment whose key the platform rejects, for example after the deployment was deleted, no longer sends telemetry every second. It pauses telemetry for 10 seconds and doubles the pause after each rejection, up to 5 minutes. This keeps the deployment from using up the platform's rate limit for other clients on the same network, such as the CLI. A rotated key in the key file resumes telemetry with the next batch.
