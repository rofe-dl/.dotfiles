---
name: local-inspection
description: "Use when asked about local disk usage, folders, file types."
version: 0.1.0
author: Rafidul Islam (rofe-dl), Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [Disk-Usage, Filesystem, Directory-Analysis, Cleanup, Inspection]
    related_skills: [codebase-inspection, pdf]
---

# Local inspection

One-pass answers for questions about the local machine: disk usage, what a directory contains, what a file actually is, safe cleanup. Lead with numbers and facts, group findings, keep it short — the user asks casually and wants the answer, not narration. (For codebase LOC/language stats, use codebase-inspection instead.)

## When to Use

- "What's my disk usage?" / "How much space is free?"
- "Analyze this directory / what's in my Downloads?"
- "What is this file?" (type/content identification)
- "Delete that folder/artifact" (safe cleanup requests)

Don't use for: codebase LOC/language ratios (`codebase-inspection`), deep PDF manipulation like merge/fill/OCR (`pdf`).

## Disk usage

- Filesystems: `df -h / /home` — report Size / Used / Avail / Use% per mount.
- Directory size: `du -sh <dir> 2>/dev/null` — scope to the directory asked about; whole-home `du` is slow and drowns output in permission errors.

## Characterize a directory (batch into one command)

1. `ls -la <dir>` + `du -sh <dir>` — inventory and total size together.
2. `file <dir>/*` — identify every file's real type; never trust the extension.
3. PDFs: `pdftotext <f> - | head -20` — reveals content (resume, list, article) without opening a viewer.
4. Archives: `tar tzf <f> | head` — peek inside; installers usually dominate a folder's total size — say so explicitly.
5. Oddly-named empty dirs (repo/zip extraction artifacts, failed clones) — report as remnants; delete with `rmdir`, which fails unless empty and is therefore inherently safe.

## Pitfalls

- Delete with `rmdir` first; escalate to `rm -rf` only after listing contents and confirming — `rm -rf` on a non-empty dir is unrecoverable.
- Run `file` before describing any file — download folders contain mislabeled or generically-named files and extension-based guesses lie.
- Batch the discovery commands (ls/du/file/pdftotext) into one terminal call, then drill into only what's ambiguous.

## Reporting

Group findings by kind (documents / images / software / artifacts), state total size and what dominates it, close with an optional cleanup offer. Bullets or a compact table, not prose.
