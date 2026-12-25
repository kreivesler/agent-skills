---
name: database
description: >-
  Use this skill when designing database schemas, writing SQL queries,
  creating migrations or triggers, configuring connection pools, or protecting
  sensitive stored data with modern and post-quantum cryptography.
---

# Database Design, Triggers & Cryptographic Protection

Standards for safe schema evolution, parameterized queries, disciplined triggers, and quantum-resistant data protection.

## 1. Queries, Migrations & Pooling

- **Always parameterize queries:** Use prepared statements and bind parameters exclusively; never concatenate or interpolate user input into SQL strings.
- **Safe, reversible migrations:** Never run destructive operations (`DROP`, `TRUNCATE`, irreversible column drops) in production without explicit user authorization and a verified backup.
- **Indexes & atomic transactions:** Index frequent filter/join columns and wrap multi-step mutations in atomic transactions with explicit timeouts and bounded connection pools.

## 2. Database Triggers

- **Use triggers purposefully and sparingly:** Restrict triggers to well-defined data-layer invariants (e.g., automatic `updated_at` timestamps, immutable audit logs, or strict referential integrity enforcement).
- **Keep business logic in application code:** Do not hide complex workflows inside triggers where testing, debugging, and observability suffer.
- **Avoid cascading/recursive traps:** Prevent hidden trigger chains or recursive updates that degrade write latency or cause deadlocks.

## 3. Data Encryption & Post-Quantum Cryptography (PQC)

- **Encrypt in transit and at rest:** Enforce TLS 1.3+ for database connections and strong authenticated symmetric encryption (`AES-256-GCM` or `ChaCha20-Poly1305`) for sensitive columns/backups; hash passwords only with modern KDFs (`Argon2id`).
- **Post-Quantum readiness (anti-harvest-now-decrypt-later):** For long-retention or high-sensitivity records, adopt or design for NIST-standardized post-quantum / hybrid schemes (e.g., **ML-KEM** for key encapsulation and **ML-DSA** for signatures paired with `AES-256-GCM` / `SHA-3` or `SHA-256`).
- **Crypto-agility:** Store algorithm/version identifiers alongside encrypted payloads and key IDs so keys and algorithms can rotate cleanly without breaking historical data.
