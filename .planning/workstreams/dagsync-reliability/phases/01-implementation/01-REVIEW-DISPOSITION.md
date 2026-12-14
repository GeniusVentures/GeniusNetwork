---
phase: 01-implementation
source: 01-REVIEW.md
reviewed: 2026-12-14T16:40:49Z
reviewer: codex/gpt-6.2-astra
recorded: 2026-12-14
status: open
open: 16
fixed: 0
skipped: 0
deferred: 0
severity:
  critical: 4
  warning: 11
  info: 1
---

# Phase 01 Review Disposition

One row per finding from `01-REVIEW.md` (verdict: CHANGES REQUIRED, 4 critical / 11 warning / 1 info after validation). No fixes have been applied yet; every finding defaults to `open`. Hand-triage: edit a Disposition cell to `fixed` / `skipped` / `deferred` and record the reason in the last column.

| ID | Severity | Finding | Disposition | Reason / Notes |
|----|----------|---------|-------------|----------------|
| CR-01 | critical | Blacklist admission bump makes the delivery-time credit gate skip credit and child routes on the standard recovery path | open | Codex F-03, validated at source; unit tests route around it with 150 ms sleeps |
| CR-02 | critical | A given-up root with a live LRU cache placeholder is unrecoverable by rebroadcast | open | Codex F-08, validated; HandleCIDBroadcast restart branch only handles FAILED |
| CR-03 | critical | WaitForJob busy-spins holding dagWorkerMutex_ for up to 20 minutes on GIVEN_UP | open | Codex F-09, validated; wait loop covers PENDING/COMPLETED/FAILED only |
| CR-04 | critical | Route-sort comparator is not a strict weak ordering (UB in std::stable_sort) | open | Codex F-11, validated; comparator re-reads mutable stats + clock per comparison |
| WR-01 | warning | Concurrent getNode for the same CID can orphan the accepted request's attribution | open | Codex F-04 downgraded; requires numWorkers > 1 (non-default) |
| WR-02 | warning | Request-status slot is CID-keyed and not generation-guarded | open | Codex F-05 downgraded; async rejection notify makes it reachable, harms bounded |
| WR-03 | warning | State-miss no-blame rescue cannot fire before the vendored async rejection notify | open | Codex F-06 downgraded; fake's synchronous notify masks it |
| WR-04 | warning | Setup-error path fabricates a dial attempt and leaves an armed attribution entry | open | Codex F-07 accepted with modified scope (blame-and-continue is pre-existing) |
| WR-05 | warning | Budget-expiry terminal and counter depend on remaining routes | open | Codex F-10 downgraded; observability-only impact |
| WR-06 | warning | Rollup double-fire with multiple DAG workers | open | Codex F-12, confirmed |
| WR-07 | warning | Processing-failure error is available but discarded | open | Codex F-13, confirmed |
| WR-08 | warning | Injected clock invoked while holding peer_stats_mutex_ | open | Codex F-14, confirmed |
| WR-09 | warning | Attempt-only stats entries are swept as idle (dial_attempts undercount) | open | Codex F-15, confirmed |
| WR-10 | warning | The decay test passes with decay disabled | open | Codex F-16, confirmed |
| WR-11 | warning | Real-swarm child-route assertion is source-ambiguous and the head-order poll can miss | open | Codex F-17, confirmed; conceded in the test's own comment |
| IN-01 | info | FakeGraphsync's state/notify ordering diverges from the vendored client's state machine | open | Reviewer addition; root cause of the F-01/F-02 false shape |

## Rejected by validation (not part of the open count)

Codex F-01 and F-02 (critical) were rejected after cross-checking the vendored client: `RequestState::COMPLETED` is assigned only in `onBlock` after the block callback returns, so the claimed interleavings are unreachable on the production client. See `01-REVIEW.md` § Validation Dispositions.
