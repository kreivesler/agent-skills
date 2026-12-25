---
name: docs
description: >-
  Use this skill when creating or updating README.md, CHANGELOG.md, or
  SUMMARY.md files in any repository to enforce clean structure, scannable
  sections, and accurate release notes.
---

# Repository Documentation (`README`, `CHANGELOG`, `SUMMARY`)

Standards for writing clear, scannable `README.md`, `CHANGELOG.md`, and `SUMMARY.md` files across any project.

## 1. General Rules

- **Language:** Write technical repository docs in **English** (unless the project explicitly requires another language).
- **Clean style:** Follow the `writing` skill (no decorative emojis, no em-dash overuse, no filler).
- **No sensitive leakage:** Follow the `security` skill—never include credentials, `.env` values, personal local paths, or private internal files in public docs.

## 2. `README.md` Structure

1. **Header:** Optional centered banner image (with descriptive `alt`), clear project title, and concise badges (version, license, platforms) when relevant.
2. **Executive Summary (1 paragraph or blockquote):** State what the project does, who it is for, and the core problem it solves right at the top.
3. **Core Capabilities / Key Features:** Short bullet list (`**Title**: concrete benefit`).
4. **Installation & Quick Start:** Clear setup steps and a link to Releases when prebuilt binaries/installers exist.
5. **Architecture (when applicable):** Clean `text` directory tree with short inline comments explaining each module's responsibility.

## 3. `CHANGELOG.md` Standards

- Follow **Keep a Changelog** structure with `[Unreleased]` at the top and versioned sections (`## [X.Y.Z] - YYYY-MM-DD`).
- Group entries under standard categories: `Added`, `Changed`, `Fixed`, `Removed`, and `Security`.
- Derive entries strictly from verified commits, diffs, or release tags; never fabricate changes or include agent co-author notes.
- Keep each entry concise and focused on observable behavior or fixes.

## 4. `SUMMARY.md` (Project Directory Map)

- Keep a concise `SUMMARY.md` at the project root so agents and contributors can locate files quickly without broad directory scans.
- Structure it into `Root` (key root files) and `Main Directories` (`folder/`: one-line purpose + bullet list of key subfolders/files).
- Keep it updated whenever top-level folders or key modules are added, moved, or removed.
