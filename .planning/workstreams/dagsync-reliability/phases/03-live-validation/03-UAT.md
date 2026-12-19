---
status: testing
phase: 03-live-validation
source: [03-VERIFICATION.md]
started: 2026-12-18T23:00:00-05:00
updated: 2026-12-18T23:00:00-05:00
---

# Phase 03 UAT — Human Verification Items

Verifier verdict: **human_needed** — 10/10 must-haves verified by automated evidence re-runs (0 automated gaps); the two items below are operator-owned judgments (D-20/D-24: the live sessions are yours). Three non-blocking documentation-count slips (W1–W3) are recorded in 03-VERIFICATION.md and do not affect any SC conclusion.

## Current Test

number: 1
name: Child-wallet registration-path confirmation
expected: |
  End-of-phase confirmation that blockchain init resolves on the real GeniusFunding
  app against the real staging fleet and the registration flow proceeds past it.
  The committed logs prove TransactionManager READY in 39 s (final session,
  12/18 19:31:16, zero genesis retries) and the 12/17 .old generation proves the
  cold-genesis path (14 retries → READY 19:51:23). What only you can confirm:
  the registration act itself works end-to-end in the app (or is now unblocked
  for the next step of your GeniusFunding work).
awaiting: user response

## Tests

### 1. Child-wallet registration-path confirmation
expected: Blockchain init resolves on the real app; the registration flow proceeds past it (operator judgment — the "seems to have been accomplished" statement in live-session-staging.md is mid-phase and tentatively worded; this UAT replaces it with a clean end-of-phase yes/no).
result: [pending]

### 2. Evidence-basis acceptance
expected: |
  Accept the verdict's measurement basis as-is, or request the optional cold-joiner
  re-session on the final HEAD (1440813ae):
  - Final session (12/18 19:30): warm-DB rejoin — genesis already local, 39 s READY.
  - Cold-genesis proof: the 12/17 .old generation (fresh joiner, 14 genesis retries
    → READY 19:51:23 against the old flooding fleet) + the recorded 12/16 ladder
    windows (generations rotated away before staging; measured numbers preserved
    in live-session-staging.md).
  - Fleet-side events (is_processor disabled 12/17; 12/18 fleet rebuild with the
    milestone-branch commits) were operator-directed and recorded, never silent.
  Accepting = the verdict stands on the committed evidence. Requesting the
  re-session = one more operator run on the current binaries before close.
result: [pending]

## Summary

total: 2
passed: 0
issues: 0
pending: 2
skipped: 0
blocked: 0

## Gaps

None — 0 automated gaps; both items are the operator-owned session judgments the phase design (D-20/D-24) always reserved for you.
