# AGENTS.md

## Mandatory Execution Rules

1. **Read the discipline skill first:** Before taking any action, if `agent-execution-discipline` is not already loaded in full in your current context, you MUST read its `SKILL.md` first and follow it strictly.
2. **Read and use applicable skills:** Whenever an applicable skill below is not loaded in full in your current context (including after context compaction), you MUST read its `SKILL.md` before planning, writing code, drafting copy, or running commands.
3. **Do not add unrequested content:** Never add extra content, sections, files, dependencies, or features that were not explicitly requested by the user without asking for authorization first.
4. **Consult and maintain `SUMMARY.md`:** If `SUMMARY.md` (or `SUMARIO.md`) exists at the project root, read it before searching directories. When working on a multi-folder project without one, propose creating `SUMMARY.md` at the root summarizing directory paths to speed up lookup, and keep it updated when adding or reorganizing folders (following `readme-and-changelog` and `data-security-and-privacy`).

## Skills Catalog (When to Use Each Skill)

- `agent-execution-discipline`: Mandatory before any action. Enforces approval-first execution, alignment in the user's language before changes, zero unrequested content or path searches, and strict directory boundaries.
- `clean-code-engineering`: Writing, refactoring, modularizing (`cp` and adjust exports), or reviewing code.
- `data-security-and-privacy`: Sanitizing errors with an `ERROR_CODES.md` catalog, auditing hardcoded secrets/`.env` leaks, and preventing real PII in UI/mocks/tests.
- `git-github-workflow`: Creating branches, committing (no agent co-author), checking secrets, or configuring GitHub Actions releases.
- `readme-and-changelog`: Creating or updating `README.md` or `CHANGELOG.md`.
- `snapcraft-classic-packaging`: Packaging or debugging `confinement: classic` Snapcraft snaps.
- `clean-ui-copy-design`: Designing or reviewing UI layout, Iconify CSS icons, i18n-ready copy, and media accessibility (`alt` and `<video>`).
- `web-seo-and-indexing`: Auditing or adding SEO, Google SERP limits, SSR metadata, Open Graph, JSON-LD, `llms.txt`, `noindex`, and `sitemap.xml`.
- `dioxus-app-patterns`: Building or configuring Dioxus 0.7 Desktop, Web, or Fullstack apps (`Dioxus.toml` icons, `OnceLock` DB pools, `dx`, and `#[server]`).
- `b2b-email-prospecting`: Researching B2B leads, drafting cold emails, or sending via `.env` SMTP.
- `direct-sales-messaging`: Drafting or reviewing 1:1 DMs (LinkedIn/WhatsApp) or operating WhatsApp Web.
- `linkedin-content-design`: Writing LinkedIn posts or designing minimalist LinkedIn visuals.
- `media-metadata-hygiene`: Naming deliverable media/documents and stripping AI/tool metadata.

## Project-Specific Context

<!-- Add your organization details, repository layout, signatures, and local constraints here. -->
