# News Agent 1.0 Retirement

The scheduled DeepSeek-based News Agent 1.0 service ended on **2026-07-11 UTC**.
The final archive commit contains both language editions for that date.

The production timer was disabled before its next scheduled run. The daily
freshness workflow is now manual-only because files after the retirement date
are intentionally absent.

## Successor

Abacus Project now uses News Agent 2.0, a Codex-based workflow with:

- a canonical bilingual fact ledger
- explicit source audits and direct citations
- deterministic market snapshots
- fail-closed validation before publication
- one daily edition at 23:00 UTC

This repository remains public and immutable as the News Agent 1.0 historical
record. Existing paths and raw GitHub URLs are not being renamed or removed.
