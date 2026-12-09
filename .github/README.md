# Continuous integration

This document is the maintainer guide for GitHub Actions, changelog
synchronization, notifications, and deployment automation in `tenzir/news`.

## Workflow map

| Path | Purpose |
| --- | --- |
| [`actions/sync/action.yaml`](actions/sync/action.yaml) | Triggers this repository's synchronization workflow from a source repository. |
| [`workflows/sync.yaml`](workflows/sync.yaml) | Serializes changelog synchronization and sends Discord notifications. |
| [`workflows/changelog-x-relay.yaml`](workflows/changelog-x-relay.yaml) | Relays newly added stable releases to the workflows Worker for X drafting. |
| [`workflows/changelog-check.yaml`](workflows/changelog-check.yaml) | Tests the shared changelog helpers and campaign identities on pull requests. |
| [`workflows/rebuild-content.yaml`](workflows/rebuild-content.yaml) | Requests a `tenzir/content` rebuild after a push to `main`. |
| [`scripts/`](scripts/) | Contains deterministic parsing and notification helpers. |

## Changelog synchronization

Source repositories trigger `workflows/sync.yaml`. The workflow clones the
source repository and synchronizes its changelog into a top-level project
directory.

### Synchronization architecture

The workflow runs in `tenzir/news` and uses `concurrency: group: "sync"` to
serialize updates. This avoids concurrent source repositories racing while
they pull and push the same target repository.

Each run performs these steps:

1. Validate that the source exists in the `tenzir` organization.
2. Clone the source repository.
3. Synchronize the primary changelog and configured module changelogs.
4. Validate campaign identities used by the X publisher.
5. Commit and push the result to `main`.
6. Notify configured destinations about new entries and releases.
7. Dispatch a rebuild request to `tenzir/content`.

Top-level changelog config IDs and unreleased entry filename stems must use
lowercase kebab-case. Synchronization fails before committing an invalid
identity, so publication cannot be the first place an invalid campaign is
detected.

The workflow uses these organization or repository settings:

| Setting | Purpose |
| --- | --- |
| `vars.TENZIR_GITHUB_APP_ID` | Identifies the Tenzir GitHub App. |
| `secrets.TENZIR_GITHUB_APP_PRIVATE_KEY` | Creates installation tokens. |

### Add a project

Add a workflow like this to the source repository:

```yaml
name: Sync to News

on:
  push:
    branches: [main]
    paths:
      - "changelog/**"
  workflow_dispatch:

jobs:
  sync:
    name: Trigger news sync
    runs-on: ubuntu-latest

    steps:
      - name: Generate app token
        id: app-token
        uses: actions/create-github-app-token@v2
        with:
          app-id: ${{ vars.TENZIR_GITHUB_APP_ID }}
          private-key: ${{ secrets.TENZIR_GITHUB_APP_PRIVATE_KEY }}
          repositories: news

      - name: Trigger sync workflow
        uses: tenzir/news/.github/actions/sync@main
        with:
          token: ${{ steps.app-token.outputs.token }}
```

The action derives the following defaults from the source repository:

- `project`: The repository name, such as `mcp` for `tenzir/mcp`.
- `target`: The project name and target directory in `tenzir/news`.
- `path`: `changelog`.

By default, the workflow synchronizes the source repository's current `HEAD`.
Set `source_ref` to a full commit SHA when the caller must synchronize the exact
revision it inspected. Pinning the revision prevents a later source push from
changing what the queued sync imports.

Override the target when the synchronized directory and source repository have
different names:

```yaml
- uses: tenzir/news/.github/actions/sync@main
  with:
    token: ${{ steps.app-token.outputs.token }}
    target: custom-project
```

For an initial import, set `skip_notifications: true`. Remove it after the
first synchronization.

### Update the composite action

Source repositories that use [workflow dependency
lockfiles](https://docs.github.com/en/actions/how-tos/secure-your-work/lock-workflow-dependencies)
pin `actions/sync` to a commit in `.github/workflows/actions.lock`, so they keep
running the old action until they relock. Changes to
[`actions/sync/action.yaml`](actions/sync/action.yaml) therefore do not reach
them on their own.

Currently, [`tenzir/mono`](https://github.com/tenzir/mono) is the only source
repository with a lockfile. Check the other source repositories for an
`actions.lock` before you rely on this list, because they may have adopted
lockfiles since.

After you change the action, or the code it invokes, tell every source
repository to refresh its lock:

```sh
gh actions-lock --relock
```

Run this in each repository that locks the action, review the lockfile diff, and
commit it. Do not edit the lockfile by hand.

This applies in particular when you:

- add, rename, or remove an input of the action,
- change which workflow or arguments the action dispatches, or
- change `workflows/sync.yaml` in a way that depends on a changed action.

A change to `workflows/sync.yaml` alone takes effect immediately, because the
action dispatches that workflow on `main`.

### Synchronize module changelogs

For a repository with module changelogs, add each module path to the source
workflow trigger and pass the paths through `extra_paths`:

```yaml
on:
  push:
    branches: [main]
    paths:
      - "changelog/**"
      - "plugins/*/changelog/**"

jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - name: Generate app token
        id: app-token
        uses: actions/create-github-app-token@v2
        with:
          app-id: ${{ vars.TENZIR_GITHUB_APP_ID }}
          private-key: ${{ secrets.TENZIR_GITHUB_APP_PRIVATE_KEY }}
          repositories: news

      - uses: tenzir/news/.github/actions/sync@main
        with:
          token: ${{ steps.app-token.outputs.token }}
          extra_paths: "plugins/*/changelog"
```

The `extra_paths` input accepts space-separated glob patterns. Each matching
directory remains under the target project. For example,
`plugins/foo/changelog` synchronizes to
`PROJECT/plugins/foo/changelog` in this repository.

### Synchronize package changelogs

A package library, such as [`tenzir/library`](https://github.com/tenzir/library),
has no primary changelog. Instead, every top-level package directory has a
`package.yaml` and a `changelog/` directory, which tenzir-ship reads in package
mode. When the source has no `path` directory but has such packages, the
workflow synchronizes them instead. The source workflow only needs to trigger
on package changes:

```yaml
on:
  push:
    branches: [main]
    paths:
      - "*/changelog/**"
      - "*/package.yaml"

jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - name: Generate app token
        id: app-token
        uses: actions/create-github-app-token@v2
        with:
          app-id: ${{ vars.TENZIR_GITHUB_APP_ID }}
          private-key: ${{ secrets.TENZIR_GITHUB_APP_PRIVATE_KEY }}
          repositories: news

      - uses: tenzir/news/.github/actions/sync@main
        with:
          token: ${{ steps.app-token.outputs.token }}
          source_ref: ${{ github.sha }}
```

Each package synchronizes to `PROJECT/PACKAGE/` with its `package.yaml` and
`changelog/`. Packages that disappear from the source disappear from the
target. The workflow rejects `extra_paths` for a package library.

Package changelogs don't appear on `tenzir.com/changelog`, which reads only
`PROJECT/changelog/`; the website shows package releases on the package pages
of `tenzir.com/product/library` instead. For the same reason, the sync skips the
campaign identity validation and the X relay never sees package releases.

### Trigger synchronization directly

You can also dispatch the workflow without the composite action:

```sh
gh workflow run sync.yaml \
  --repo tenzir/news \
  --field project=PROJECT \
  --field path=changelog
```

## Notifications

The synchronization workflow can notify Discord and trigger the X drafting
workflow. Setting `skip_notifications: true` adds `[skip notifications]` to the
sync commit, which suppresses both channels.

### Discord notifications

Configure these optional repository secrets:

| Secret | Purpose |
| --- | --- |
| `DISCORD_CHANGELOG_WEBHOOK` | Notifies about new unreleased entries. |
| `DISCORD_RELEASE_WEBHOOK` | Notifies about new top-level releases. |
| `DISCORD_LIBRARY_WEBHOOK` | Notifies about new entries and releases of `library` packages. |

The workflow selects webhooks by target directory, so callers can't choose a
channel. The `library` target notifies only `DISCORD_LIBRARY_WEBHOOK`, never
the project webhooks. Package entry titles link to the entry in the source
repository at the synchronized commit, because the website shows released
package notes only. Package release buttons link to the package page on
`tenzir.com/product/library`, which lists the release notes.

Both notification types use
[Components V2](https://docs.discord.com/developers/components/reference).
Entry notifications show a kicker line with the bold repository name followed
by the entry type and a byline such as `by @user (#123)` in regular weight,
the title as a heading that links to the entry, and the full entry body.
Release notifications stay brief: a container with a kicker showing the project
and version, the release title, the intro, one block per entry type listing titles,
and a row of two link buttons. **Release notes** links to the release page on
`tenzir.com/changelog`, and the project button next to it links to the product's
page there. If a release has too many entries for Discord's text limit, the last
titles are replaced with a count.

To preview a release message without sending it, print the payload and paste it
into a Discord message builder such as [discord.builders](https://discord.builders/):

```sh
tenzir-ship --root PROJECT/changelog show VERSION --release --json > release.json
python .github/scripts/discord-notify.py release PROJECT release.json --dry-run
```

For a package, use the package directory as root and the `package-release`
command. The `entry` and `package-entry` commands accept `--dry-run` as well:

```sh
tenzir-ship --root PROJECT/PACKAGE/changelog show VERSION --release --json > release.json
python .github/scripts/discord-notify.py package-release PROJECT/PACKAGE release.json --dry-run
```

When a secret is absent, the workflow skips the corresponding notification.
Notification failures don't fail the synchronization run.

### X automation

Every push to `main` runs `workflows/changelog-x-relay.yaml`. The workflow
collects every added manifest matching
`PROJECT/changelog/releases/VERSION/manifest.yaml`. Automatic posts are
limited to the `tenzir` project. The relay skips
prereleases and refuses pushes containing more than one eligible release.
This prevents repository onboarding and historical backfills from publishing
stale release bursts; dispatch the intended URL manually after inspecting such
a push.

For every eligible release, the relay sends the permanent
`https://tenzir.com/changelog/ID/VERSION/` URL to the `workflows` Cloudflare
Worker in
[`tenzir/infra`](https://github.com/tenzir/infra) (`website/workflows/`). The
Worker fetches the page's public Markdown representation, drafts one
Premium-length post when the release contains at least one feature, validates
the copy and URL placement, and publishes to `@tenzir_company`. A Durable
Object ledger keyed by the permanent URL prevents duplicate posts. See the
Worker's README for the complete publication and recovery design.

This repository needs one Actions secret:

| Secret | Purpose |
| --- | --- |
| `WORKFLOWS_NEWS_TOKEN` | Authenticates the relay against the Worker. Mirrors the `workflows-news-token` value in the Cloudflare Secrets Store. |

Manual dispatches take one canonical stable release URL. They default to a dry
run, which drafts and validates the post without accessing the ledger or X. To
recover an ambiguous write, inspect `@tenzir_company` and delete the uncertain
post when present. Then manually dispatch the same URL with
**Draft and validate without publishing** cleared and **Retry after deleting
the uncertain X post** enabled.

## Website rebuilds

Every push to `main` runs `workflows/rebuild-content.yaml`. It sends a
`news-updated` repository dispatch to `tenzir/content`, which rebuilds
`tenzir.com/changelog`.

The workflow uses the same Tenzir GitHub App settings as synchronization and
requests a token scoped to the `content` repository.

## Validate CI changes

Run these checks before committing changes to the notification scripts:

```sh
uv run --with-requirements .github/scripts/requirements.txt \
  python .github/scripts/test_changelog.py
uv run --with-requirements .github/scripts/requirements.txt \
  python .github/scripts/changelog.py
uvx ruff check .github/scripts
uvx ruff format --check .github/scripts
git diff --check
```
