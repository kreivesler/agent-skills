---
name: testing
description: >-
  Use this skill when writing, running, or reviewing unit, integration, or E2E
  tests to enforce meaningful assertions, security-path coverage, fictional
  test data, and honest test reporting.
---

# Testing & Quality Assurance

Standards for reliable, meaningful automated tests across unit, integration, and end-to-end layers.

## 1. Coverage Priorities

- **Test critical paths & security boundaries:** Prioritize business invariants, authentication/authorization checks, schema validation (`zod` / `catfive`), and error sanitization (`ERROR_CODES.md`).
- **Real behavior over excessive mocking:** Avoid mocks that hide real database, serialization, or contract bugs; prefer real integration tests against isolated test environments when feasible.
- **Fictional test data only:** Follow the `security` skill (`John Doe`, `example@yoursite.com`, `9999-9999`); never put real user PII or production secrets in fixtures or seeds.

## 2. Execution & Integrity

- **Never relax assertions to pass:** Never delete, skip, or weaken assertions just to turn a failing suite green. Fix the underlying bug or update the test only when the intended contract changed.
- **Run relevant tests after final edits:** Verify affected suites after the last code change, respecting `coding` hardware concurrency limits (`-j` / workers).
- **Report exact scope:** State clearly which suites ran (unit vs. integration, filtered vs. full) and never report partial/mocked runs as full passes.
