# Agent Skills

> Modular, project-agnostic AI agent skills decoupled by use case, covering software engineering, writing, UI/SEO, documentation, CI/CD, packaging, and B2B workflows.

---

## Why Decouple Rules into Skills?

Monolithic `AGENTS.md` files mix universal engineering standards with project-specific secrets, brand copy, and domain rules. This repository separates **reusable workflows** into focused single-purpose `SKILL.md` skills (Markdown with YAML frontmatter) so any compatible AI agent or project can:

- **Reuse rules by reference (single source of truth):** Link via symlinks without copying or maintaining duplicate files; updating `agent-skills` (`git pull`) updates every linked project at once.
- **Keep context lean:** Load only skill names and descriptions upfront, and read full instructions only for the exact skill needed (cutting token usage).
- **Opt in selectively:** Link only the skills each repository needs, while keeping brand identity, architecture maps, and `.env` credentials strictly inside each project.

---

## Skill Catalog

### Engineering, Security & Delivery

| Skill | Focus |
| :--- | :--- |
| `discipline` | Approval-first execution, alignment in the user's language before changes, zero unrequested search/content, and directory boundaries |
| `coding` | Clean Code, modularization and reuse via `cp`, anti-drift, and production safety |
| `testing` | Unit/integration/E2E coverage, security-path tests, fictional fixtures, and honest reporting |
| `debugging` | Reproduction-first root-cause investigation and verified minimal fixes |
| `database` | Parameterized queries, safe migrations, disciplined triggers, and post-quantum (PQC) data encryption |
| `api` | Consistent HTTP/RPC contracts, pagination, idempotency, timeouts, and rate limiting |
| `deploy` | Multi-stage containers, non-root execution, runtime secrets, healthchecks, and rollbacks |
| `security` | Error sanitization (`ERROR_CODES.md`), never reading `.env`, hardcoded-secret checks, and zero real PII in UI or mocks |
| `git` | Dedicated branches, atomic commits without agent co-author, secret hygiene, and multi-platform GitHub Actions releases |
| `docs` | Scannable `README.md` structure, Keep a Changelog `CHANGELOG.md`, and `SUMMARY.md` directory maps |
| `snapcraft` | `confinement: classic` snaps, `stage-packages`, `patchelf` isolation, linter checks, and store approval |

### Writing, Frontend & SEO

| Skill | Focus |
| :--- | :--- |
| `writing` | Human-style copywriting, zero em-dashes, zero tech jargon for non-devs, and no defensive self-explanations |
| `frontend` | Minimalist UI hierarchy, Iconify CSS icons, i18n text separation, and media accessibility |
| `seo` | Google SERP character limits, SSR metadata, Open Graph, JSON-LD, `llms.txt`, `noindex`, and `sitemap.xml` |
| `dioxus` | Dioxus 0.7 APIs, `Dioxus.toml` icons, `OnceLock` DB pools, Tailwind via `dx`, and `#[server]` boundaries |

### Outreach, Content & Media

| Skill | Focus |
| :--- | :--- |
| `email` | Pain-driven B2B outreach, multi-page official-site verification, plain-text copy, and `.env` SMTP sending |
| `messaging` | Natural 1:1 DMs (LinkedIn/WhatsApp), 1st-person tone, browser protocol, and objection patterns |
| `linkedin` | Organic LinkedIn post structure, algorithm hygiene, and minimalist visual design |
| `media` | Clean deliverable filenames, Fibonacci color/layout harmony, and stripping AI/tool traces from EXIF/XMP/PDF/MP4 metadata |
| `legal` | Dense, hierarchical, loophole-free legal documents (contracts, terms, policies) under applicable law |

---

## Quick Start

1. Clone this repository:

```bash
git clone https://github.com/kreivesler/agent-skills.git
```

2. Point your AI agent's global skills directory (or a workspace skills folder) via a symbolic link to your cloned `agent-skills` directory, for example `~/.agent/config/skills/` or `.agent/skills/`, linking either the whole folder or only the skills you need.

3. Copy the starter [AGENTS.md](./AGENTS.md) to your project root and keep project-specific data (organization details, repository layout, error codes, and `.env` credentials) exclusively in each project's own `AGENTS.md` and `.env`.
