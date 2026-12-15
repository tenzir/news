---
title: Renamed permissions for personal API keys
type: change
authors:
  - Avaq
created: 2026-12-15T13:23:21.156189Z
---

If you submit policies through the platform API or CLI, change the target
`_tag` from `ApiKey` to `UserApiKey` and rename the `ApiKey.` prefix to
`UserApiKey.` for `read`, `rename`, `revoke`, and `setPolicy`. For example,
`ApiKey.read` becomes `UserApiKey.read`. `User.createApiKey` and
`User.listApiKeys` stay the same.

Remove rules that target organization-owned keys. For personal keys, move
`owner.userId` to `userId` on the target if present, then remove the `owner`
field. Keep the `owner` relationship. API key metadata now also returns
`userId` instead of `owner.userId`.

The platform migrates stored policies automatically. Existing keys keep working.
