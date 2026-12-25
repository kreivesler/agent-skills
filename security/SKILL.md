---
name: security
description: >-
  Use this skill when handling errors, maintaining ERROR_CODES.md, auditing code
  for hardcoded secrets or .env leaks, or reviewing UI/mocks/tests to prevent
  exposing real personal data (PII).
---

# Data Security, Error Sanitization & Privacy

Standards for preventing sensitive data leaks across error handling, codebases, repositories, and user interfaces.

## 1. Error Sanitization & Error Code Catalog (`ERROR_CODES.md`)

- **Zero internal leakage:** Never expose raw stack traces, internal filesystem paths, database schemas, SQL queries, API keys, secrets, or provider diagnostics to end users or external logs.
- **Standardized sanitized messages:** Return safe, concise user-facing messages paired with a searchable code, for example:
  `[ERR-0100002] Internal server error`
- **Maintain an internal catalog (`ERROR_CODES.md`):** Keep a project-level catalog grouping codes by domain/module (e.g., `01` Core, `02` Auth/Security, `03` Database/Infra, `04` External Integrations) so any error code can be traced immediately in the codebase.
- **Centralized sanitizer:** Route all user-facing errors through a single sanitization helper rather than formatting raw error strings directly in UI or API handlers.

## 2. Credentials, Secrets & `.env` / `venv` Protection

- **Never read `.env` files directly:** Never open, inspect, or print `.env` or `.env.*` contents to discover variable names or values. If variable names are needed, ask the user to provide only the **names**.
- **Safe `.env` quoting guidance:** If the user reports `.env` parsing/reading errors, instruct them to quote values properly: `KEY_EXAMPLE="value"` for standard values, or single quotes `KEY_EXAMPLE='value_with_$'` when the value contains `$` to prevent unintended shell/parser expansion.
- **No hardcoded secrets:** Audit code before editing or committing to verify that API keys, passwords, tokens, and connection strings are never hardcoded; always load them from environment variables (`.env`, `venv`, or a secret manager).
- **Repository exclusion:** Always verify `.gitignore`, `git status`, and `git diff --staged` so `.env`, `.env.*`, `venv/`, `.venv/`, and key/credential files are never committed or pushed to any repository.

## 3. Zero Real Personal Data (PII) in UI, Mocks & Tests

- **Never use real user PII:** Using real personal data (real names, emails, physical addresses, phone numbers, IDs, or passwords) in UI components, placeholders, mocks, seed scripts, tests, or documentation is strictly unacceptable.
- **Always use standardized fictional placeholders:**
  - Name: `John Doe` (or `Jane Doe`)
  - Email: `example@yoursite.com`
  - Phone: `9999-9999` (or `+1 555-0100`)
  - Address: `123 Example Street`
  - Password: masked input or clearly fictional placeholder only (never a real password).

## 4. Input Validation, Auth Anti-Enumeration & Build Hardening

- **Strict schema validation (Frontend & Backend):** Always validate all inputs and forms on both client and server sides using typed schema libraries (e.g., `zod` in JS/TS, `catfive` in Rust); never rely on client-side validation alone.
- **Zero account enumeration in Auth:** On login, registration, or password-reset forms, **never** reveal whether an email, username, or password exists in the database. Always return uniform generic messages (e.g., `"Invalid credentials"` on login; `"If the account exists, instructions were sent"` on reset) and never expose keys or internal details.
- **Build obfuscation & anti-reverse-engineering hardening:** In production/release builds, strip debug symbols (`strip`), disable public frontend source maps, apply client-side minification/obfuscation where supported, and avoid bundling unused internal API schemas or routes.
- **Post-feature vulnerability audit:** Whenever implementing a new feature, review the new code and flow for exploitable gaps (e.g., injection, auth/authorization bypass, IDOR, data/error leakage, missing validation or rate limits) and immediately propose a fix to the user, applying it only after explicit authorization.
