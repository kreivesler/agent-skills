---
name: coding
description: >-
  Use this skill when writing, refactoring, modularizing, or reviewing code in
  any project to enforce Clean Code, safe reuse via cp, anti-drift, and
  production reliability.
---

# Clean Code & Engineering

Language-agnostic and Rust engineering standards for safe, modular, maintainable codebases.

## 1. Language & Anti-Drift

- **English in codebase:** All source code, identifiers, comments, docstrings, file paths, and commit messages must be written strictly in **English**. Match the user's language in chat explanations.
- **Zero-guessing:** Read target files before editing. Never assume or fabricate signatures, imports, or contents. Make minimal, surgical edits.

## 2. Modularity, Reuse (`cp`) & Preservation

- **Separation of Concerns (SoC) & Single Responsibility per file:** Never mix routing/entry points, business logic, data access, validation, and UI presentation in the same file. Each file/module must own a single, cohesive responsibility.
- **Thin consumers & entry points:** Keep consuming files (`main.rs`, `mod.rs`, route handlers, pages, controllers) as thin orchestrators that import, wire, and delegate—never pile helper functions or heavy logic directly into the consumer file.
- **Split early (no God Files):** When adding a new feature, service, or group of helpers, create a dedicated submodule/file and import it cleanly instead of appending everything onto an existing file. Expose a minimal public surface at the module boundary.
- **Small functions:** Keep functions single-purpose with shallow nesting (cyclomatic complexity `<= 10`).
- **Reuse and modularize via `cp` / copy-paste to save tokens (never rewrite from scratch):**
  - When creating or fixing code, propose safe modularization first rather than rewriting working logic.
  - Copy (`cp`) or copy-paste existing working files/blocks and adapt only what is needed (exports, types, handlers) to save tokens and prevent regressions.
- **DRY without speculative abstractions:** Extract shared helpers when logic repeats, and avoid unnecessary `if`s or over-engineered abstractions.
- **Preserve existing features & unrelated code:** Never delete, disable, or accidentally drop code, logic, features, endpoints, or database queries that are outside the fix scope without explicit notice and prior user approval.

## 3. Reliability, Output Hygiene & Rust Safety

- **No unrequested emojis:** Never insert generic or decorative emojis in code, comments, CLI output, or logs unless explicitly requested. Status emojis may be used sparingly only for server/service lifecycle alerts (e.g., server or database started, API online, or service outages).
- **Error sanitization, secrets & PII:** Follow the `security` skill for sanitized error codes (`ERROR_CODES.md`), credential/secret audits, and fictional UI placeholders.
- **Production safety:** Validate external inputs, enforce explicit timeouts on network/DB calls, and avoid blocking I/O inside async runtimes.
- **Rust production paths:** Avoid unchecked `unwrap()`, `expect()`, or `panic!()` in production code.
- **Hardware-aware CLI limits:** Before running heavy builds, test suites, or CPU/RAM/disk-intensive tasks, check available host capacity (CPU cores, free RAM, disk space) and cap CLI concurrency (e.g., `-j <n>`, `--jobs`, worker/thread limits) to preserve performance and prevent freezes or OOM.
- **No concurrent heavy tasks:** Avoid triggering redundant parallel builds or test runs (`cargo check`, `cargo build`, etc.) when another heavy process is already active.
- **Advise the user:** When a task pressures available hardware resources (e.g., heavy linkers, large containers, or local models), warn the user and recommend the best option (lowering parallelism, running in stages, or offloading to CI).
