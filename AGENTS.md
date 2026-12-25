# AGENTS.md

## Mandatory Execution Rules

1. **Read the discipline skill first:** Before taking any action, if `discipline` is not already loaded in full in your current context, you MUST read its `SKILL.md` first and follow it strictly.
2. **Read and use applicable skills:** Whenever an applicable skill below is not loaded in full in your current context (including after context compaction), you MUST read its `SKILL.md` before planning, writing code, drafting copy, or running commands.
3. **Do not add unrequested content:** Never add extra content, sections, files, dependencies, or features that were not explicitly requested by the user without asking for authorization first.
4. **Consult and maintain `SUMMARY.md`:** If `SUMMARY.md` (or `SUMARIO.md`) exists at the project root, read it before searching directories. When working on a multi-folder project without one, propose creating `SUMMARY.md` at the root summarizing directory paths to speed up lookup, and keep it updated when adding or reorganizing folders (following `docs` and `security`).

## Skills Catalog (When to Use Each Skill)

- `discipline`: Mandatory before any action. Approval-first execution, alignment in the user's language before changes, zero unrequested content or path searches, and strict directory boundaries.
- `coding`: Writing, refactoring, modularizing (`cp` and adjust exports), or reviewing code.
- `testing`: Writing, running, or reviewing unit, integration, and E2E tests with real assertions and fictional fixtures.
- `debugging`: Reproducing failures, inspecting root cause from real logs/state, and verifying fixes.
- `database`: Designing schemas, safe migrations, parameterized queries, triggers, and modern/post-quantum data encryption.
- `api`: Designing or reviewing REST/RPC contracts, status codes, pagination, rate limiting, and error payloads.
- `deploy`: Writing multi-stage Dockerfiles, non-root containers, runtime secrets, healthchecks, and rollback plans.
- `security`: Error sanitization (`ERROR_CODES.md`), never reading `.env` files, secret audits, and fictional UI/mock placeholders (`John Doe`).
- `git`: Creating branches, atomic commits (no agent co-author), checking `.gitignore`, or configuring GitHub Actions releases.
- `docs`: Creating or updating `README.md`, `CHANGELOG.md`, and `SUMMARY.md`.
- `writing`: Writing or reviewing any human-facing copy (anti-AI style, zero em-dashes, zero tech jargon for non-devs, no defensive self-explanations).
- `frontend`: Designing or reviewing UI layout, Iconify CSS icons, i18n text separation, and media accessibility (`alt` and `<video>`).
- `seo`: Auditing or adding SEO, Google SERP limits, SSR metadata, Open Graph, JSON-LD, `llms.txt`, `noindex`, and `sitemap.xml`.
- `dioxus`: Building or configuring Dioxus 0.7 Desktop, Web, or Fullstack apps (`Dioxus.toml` icons, `OnceLock` DB pools, `dx`, and `#[server]`).
- `snapcraft`: Packaging or debugging `confinement: classic` Snapcraft snaps.
- `email`: Researching B2B leads, multi-page site verification, drafting cold emails, or sending via `.env` SMTP.
- `messaging`: Drafting or reviewing 1:1 DMs (LinkedIn/WhatsApp) or operating WhatsApp Web.
- `linkedin`: Writing LinkedIn posts or designing minimalist LinkedIn visuals.
- `media`: Naming deliverable media/documents, Fibonacci color/layout rules, and stripping AI/tool metadata.
- `legal`: Drafting dense, loophole-free legal documents (contracts, terms, policies, notices) under applicable law.

## Project-Specific Context

<!-- Add your organization details, repository layout, signatures, and local constraints here. -->
