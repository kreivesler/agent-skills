---
name: debugging
description: >-
  Use this skill when diagnosing bugs, build errors, or runtime failures to
  enforce reproduction, root-cause analysis, and verified fixes without
  guesswork.
---

# Root-Cause Debugging

Systematic approach to diagnosing and fixing bugs without blind trial-and-error.

## 1. Reproduce & Inspect First

- **Reproduce before editing:** Confirm the exact failure mode (error message, logs, failing test, or reproduction steps) before modifying code.
- **Read real evidence:** Inspect actual logs, stack traces, and source files rather than guessing causes or applying speculative patches.

## 2. Isolate Root Cause & Verify

- **Fix the root cause, not symptoms:** Never mask bugs with empty `catch` blocks, silent fallbacks, or unchecked defaults.
- **Minimal surgical fix:** Keep changes focused on the root cause without disturbing unrelated logic (`coding` skill).
- **Verify with proof:** Re-run the reproduction case or test suite after the final edit and confirm the issue is resolved cleanly.
