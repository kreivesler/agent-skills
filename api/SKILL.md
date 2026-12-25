---
name: api
description: >-
  Use this skill when designing, implementing, or reviewing REST or RPC API
  endpoints, status codes, pagination, rate limiting, and error contracts.
---

# API Design & Contracts

Standards for consistent, resilient, and secure backend APIs.

## 1. Contracts & Semantics

- **Predictable payloads & HTTP status codes:** Use standard HTTP semantics (`200`, `201`, `204`, `400`, `401`, `403`, `404`, `409`, `422`, `429`, `500`) and consistent JSON envelope shapes across endpoints.
- **Paginate all collections:** Never return unbounded lists; enforce explicit `page`/`limit` or cursor pagination with sensible maximums.
- **Idempotency on critical writes:** Support idempotency keys or safe retry semantics on payments, webhooks, and state-changing operations.

## 2. Resilience & Security

- **Schema validation & sanitized errors:** Validate every request input on the server (`security` skill: `zod` / `catfive`) and return sanitized error responses mapped to `ERROR_CODES.md`.
- **Timeouts & rate limiting:** Enforce explicit request/upstream timeouts and apply rate limiting on authentication, search, and public endpoints.
- **Least-privilege responses:** Return only the fields the consumer needs; never serialize internal DB columns, hashes, or tokens.
