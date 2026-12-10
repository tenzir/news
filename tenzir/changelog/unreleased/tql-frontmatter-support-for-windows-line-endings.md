---
title: TQL frontmatter support for Windows line endings
type: bugfix
authors:
  - tobim
created: 2026-12-07T21:02:30.016802Z
---

Tenzir now recognizes YAML frontmatter in TQL files saved with Windows line endings (CRLF). Loading a package or running a pipeline from such a file preserves the metadata and the pipeline body.

Schema loading also reports filesystem errors when it cannot list a schema directory or read a schema file.
