---
phase: 01-implementation
reviewed: 2026-12-14T16:40:49Z
depth: deep
reviewer: codex/gpt-6.2-astra
model: gpt-6.2-astra
effort: medium
cli: codex-cli 0.173.0 (read-only sandbox, --ephemeral, -a never, --skip-git-repo-check)
diff_base: f2910281031a6cd2b4ebc3d264d44480f113b07e
head: 3beb0a5ce897c493a0a5b493efd81c053ca141ef
files_reviewed: 15
files_reviewed_list:
  - SuperGenius/src/crdt/graphsync_dagsyncer.hpp
  - SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp
  - SuperGenius/src/crdt/crdt_datastore.hpp
  - SuperGenius/src/crdt/impl/crdt_datastore.cpp
  - SuperGenius/src/crdt/globaldb/globaldb.hpp
  - SuperGenius/src/crdt/globaldb/globaldb.cpp
  - SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp
  - SuperGenius/test/src/graphsync/fake_graphsync.hpp
  - SuperGenius/test/src/graphsync/fake_graphsync.cpp
  - SuperGenius/test/src/graphsync/manual_clock.hpp
  - SuperGenius/test/src/graphsync/blacklist_backoff_guard.hpp
  - SuperGenius/test/src/graphsync/CMakeLists.txt
  - SuperGenius/test/src/crdt/crdt_datastore_sync_health_test.cpp
  - SuperGenius/test/src/crdt/globaldb_reliability_test.cpp
  - SuperGenius/test/src/crdt/CMakeLists.txt
findings:
  critical: 4
  warning: 11
  info: 1
  total: 16
status: issues_found
---

# Phase 01: Code Review Report

**Reviewed:** 2026-12-14T16:40:49Z
**Depth:** deep
**Files Reviewed:** 15
**Status:** issues_found
**Independent reviewer:** Codex (gpt-6.2-astra, reasoning effort medium, codex-cli 0.173.0, read-only sandbox)
**Codex verdict:** CHANGES REQUIRED (17 findings: 11 critical, 6 warning)
**Verdict after validation:** CHANGES REQUIRED sustained — 15 of 17 Codex findings independently confirmed against source (2 critical findings rejected on vendored-client evidence, 2 downgraded to warning with rationale, 1 accepted with modified scope)

## Summary

The review covers the full phase-01 span of the `dagsync-reliability` workstream: 14 commits on `SuperGenius@dev_prioritizeroute` from `f29102810` to `3beb0a5ce` (attribution-carry credit retarget, reliability stats + advisory ordering, distinct getNode terminals + skip counters, sync-health datastore surface, GlobalDB::GetDagSyncer, three test suites / two CMake registrations).

Codex reviewed all 15 changed files plus dependency headers and returned 17 findings. The calling reviewer independently re-verified every finding against the current sources, including the vendored ipfs-lite-cpp graphsync client (`thirdparty/ipfs-lite-cpp/.../graphsync_impl.cpp`, `local_requests.cpp`) wherever a finding's reachability depended on the client's notify/state ordering.

Confirmed core defects:

1. **The callback-side blacklist gate drops child routes and serve credit** on the standard flaky-peer recovery path (the admission `IsOnBlackList` expiry-bump re-blocks the delivery-time check; CR-01).
2. **A GIVEN_UP root with a live LRU cache placeholder ignores rebroadcasts forever** — the give-up design's own backstop is broken (CR-02).
3. **`WaitForJob` busy-spins holding `dagWorkerMutex_` for up to 20 minutes** when the shared job status is `GIVEN_UP` — a new terminal this phase introduced into a wait loop whose predicate/handler pair only covers PENDING/COMPLETED/FAILED (CR-03).
4. **The advisory route sort violates `std::stable_sort`'s strict-weak-ordering precondition** (comparator re-reads mutable stats and the clock per comparison) — formal UB (CR-04).

Two Codex critical findings (double serve credit; COMPLETED-before-block attribution teardown) were **rejected after validation**: the vendored client assigns `RequestState::COMPLETED` only inside `onBlock`, *after* the block callback returns, and `RS_FULL_CONTENT` in `onResponse` never assigns COMPLETED — so the worker can never observe COMPLETED during the callback's credit window. The claims rest on the fake's inverted state/notify ordering (see IN-01).

All plan prohibitions were checked and hold (see "Plan Prohibition Compliance").

## Method and Input Identity

- Repo: `W:\gnus\GeniusNetwork\SuperGenius` (submodule, branch `dev_prioritizeroute`)
- Diff base: `f2910281031a6cd2b4ebc3d264d44480f113b07e` (pre-phase anchor)
- HEAD: `3beb0a5ce897c493a0a5b493efd81c053ca141ef` (verified via `git rev-parse HEAD`)
- Invocation: prompt piped via stdin to `codex -a never exec --ephemeral -m gpt-6.2-astra -c model_reasoning_effort="medium" -s read-only --skip-git-repo-check`, run from the SuperGenius repo root; login status verified (`Logged in using ChatGPT`); exit 0; structured output 22,713 bytes, input identity matched.
- Validation: every accepted finding re-read at the cited lines in current HEAD; reachability for io-thread/worker-thread claims cross-checked against the vendored client's actual state machine (`graphsync_impl.cpp` `makeRequest`/`onResponse`/`onBlock`, `local_requests.cpp` `newRejectedRequest`/`asyncNotifyRejectedRequests`).
- Not performed by either reviewer: compilation, test execution, sanitizers (read-only review).

## Validation Dispositions

| Codex ID | Codex severity | Disposition | Final severity | Reason |
|---|---|---|---|---|
| F-01 | critical | REJECTED | - | Unreachable on the production client: `RequestState::COMPLETED` is assigned only in `onBlock` *after* `block_cb_` returns (vendored `graphsync_impl.cpp` ~211-282); the worker cannot be in the COMPLETED branch during the callback's credit window. Premise rests on the fake's inverted ordering. |
| F-02 | critical | REJECTED | - | Same root cause: COMPLETED implies the block callback already ran and stored the block, so the COMPLETED-branch teardown cannot orphan an in-flight delivery. The block-in-hand gate covers the fake-only shape. |
| F-03 | critical | ACCEPTED | CR-01 | Mechanism confirmed at source; unit tests route around it with explicit 150 ms sleeps. |
| F-04 | critical | ACCEPTED, downgraded | WR-01 | Mechanism confirmed, but requires concurrent `getNode` for the same CID — only possible with `numWorkers > 1` (non-default; `CrdtOptions::DefaultOptions` sets 1). Single-worker envelope is a documented, codebase-wide assumption. |
| F-05 | critical | ACCEPTED, downgraded | WR-02 | Confirmed: `SetRequestStatus` is unconditional and CID-keyed (line 165); async rejection notifies (vendored `local_requests.cpp` `asyncNotifyRejectedRequests` -> `scheduler_->schedule`) make stale statuses crossing attempts real. Harms are bounded/recoverable via the retry ladder and the attribution generation guard. |
| F-06 | critical | ACCEPTED, downgraded | WR-03 | Confirmed: the state-miss rescue check cannot fire before the vendored *async* rejection notify lands; the fake's synchronous `reject_notify` masks the ordering. The blame itself is pre-existing behavior (diff shows the blame-and-continue block unchanged); the phase's new pre-submission `RecordPeerDialAttempt` also counts a dial for a request that may never be submitted. |
| F-07 | critical | ACCEPTED, modified scope | WR-04 | The blame-and-continue on setup errors is PRE-EXISTING (diff context, not added). New in this phase: `ArmAttribution` + `RecordPeerDialAttempt` run before `RequestNode`, fabricating a dial attempt and leaving an armed attribution entry on a never-submitted request. Misuse-triggered; in-memory impact. |
| F-08 | critical | ACCEPTED | CR-02 | Full path traced: seed/ladder/give-up/placeholder/rebroadcast-skip all confirmed at source. |
| F-09 | critical | ACCEPTED | CR-03 | Predicate/handler mismatch confirmed; predicate-true `wait_until` never releases `dagWorkerMutex_`. |
| F-10 | critical | ACCEPTED, downgraded | WR-05 | Inconsistency confirmed (and contradicts the 01-03 summary's own claim), but fetch behavior, peer state, and data availability are unaffected — terminal-label/counter consistency of the new observability feature only. |
| F-11 | critical | ACCEPTED | CR-04 | Comparator reads mutable stats + clock per comparison; strict weak ordering violated; `std::stable_sort` precondition broken (UB). Trivially reachable in default config. |
| F-12 | warning | ACCEPTED | WR-06 | Check/sweep/update gap confirmed; requires `numWorkers > 1`. |
| F-13 | warning | ACCEPTED | WR-07 | Confirmed; the 01-03 summary's premise ("no concrete fetch reason" at that call site) is factually wrong — `process_res.error()` is in hand. |
| F-14 | warning | ACCEPTED | WR-08 | Confirmed: injected clock invoked under `peer_stats_mutex_` (project rule: no callbacks under locks). Deadlock requires a clock that re-enters the stats mutex (none today). |
| F-15 | warning | ACCEPTED | WR-09 | Confirmed: attempt-only entries have epoch timestamps and are swept as idle. |
| F-16 | warning | ACCEPTED | WR-10 | Confirmed: all assertions hold for a non-decaying raw ratio. |
| F-17 | warning | ACCEPTED | WR-11 | Confirmed; the test's own comment concedes the source ambiguity. |

## Narrative Findings (AI reviewer)

### CR-01: Blacklist admission bump makes the delivery-time credit gate skip credit and child routes on the standard recovery path (external: codex F-03)

**File:** `SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp:327, 887-924, 1219-1225`
**Rule:** ATTR-01/ATTR-03 must-haves (credit + child routes land on the serving peer); one-map-one-mutex conventions are intact but the blacklist gate is applied twice with a mutating observer.
**Issue:** `getNode`'s skip gate calls `IsOnBlackList(peerID)` at line 327. On expiry that observer *mutates* the entry (`entry.backoff_attempts++; entry.timestamp = now;`, lines 1216-1222) and admits the retry. When the block is then delivered within the renewed backoff window, `BlockReceivedCallback`'s second `IsOnBlackList(peerID)` check (line 887) returns true and takes the debug-only branch ("I don't think it should ever land here"), skipping `RecordSuccessfulConnection`, `ClearCIDFailure`, `RecordPeerServed`, **all child `AddRoute` calls**, and the post-credit teardown.
**Evidence:** Deliveries faster than the backoff timeout (the common case: 5-10 s ladders) deterministically take the skip branch. The loop-side COMPLETED branch (lines 482-522) recovers the counters (`RecordPeerServed`, `RecordSuccessfulConnection`, `ClearCIDFailure`) but contains no child-`AddRoute` — so a served parent block leaves its children without routes to the serving peer. A late zombie delivery arriving after the worker exited has no fallback at all (uncredited). The unit tests themselves route around this: `LadderEscalationEverConnected` (`graphsync_dagsyncer_test.cpp:936-946`) sleeps 150 ms "Past the fetch's blacklist-gate bump before the delivery" — under the RAII 100 ms override — precisely so the callback's gate passes.
**Impact:** Every first successful retry of a once-failed peer loses child routes (subtree fetchability again depends on announcements, the exact failure ATTR-03 was written to remove); late deliveries to renewed-window peers are never counted; the developer comment documents a false assumption.
**Fix:** Apply the blacklist admission gate once, at peer selection time. Once an admitted request delivers a valid block, perform the success transition (credit, CID-failure clear, child routes, teardown) without a second admission check — e.g. pass an `admitted`/generation-scoped bypass into the callback's credit section, or gate the callback on the attribution entry's generation rather than re-consulting `IsOnBlackList`.
**Verification:** Expire a blacklist entry, admit the retry, deliver the linked block immediately (within the renewed window). Assert one serve credit, cleared failures, and a fetchable child route — with no sleeps. Remove the 150 ms work-around sleeps from the ladder tests.

### CR-02: A given-up root with a live LRU cache placeholder is unrecoverable by rebroadcast (external: codex F-08)

**File:** `SuperGenius/src/crdt/impl/crdt_datastore.cpp:1201-1231, 1291-1292, 2265-2280`
**Rule:** OBS-02 design: `GIVEN_UP` "ends local retries while preserving rebroadcast recovery" (the code's own comment: "the sender's periodic rebroadcast remains as backstop").
**Issue:** External roots are fetched via `SeedNextExternalRoot` -> `HandleRootCIDBlock` -> `CreateRootJob`, whose first act is `dagSyncer_->InitCIDBlock(aRootCID)` (line 1291) — an LRU placeholder. On fetch failure, `MarkJobFailed` schedules the retry ladder; `RetryDueFailedRoots` deletes the placeholder before each re-enqueue. On the 9th failure `ScheduleFailedRootRetryLocked` (lines 2265-2280) *erases the retry entry* and sets `pending_jobs_[cid] = GIVEN_UP` — but nothing deletes that attempt's placeholder (the seed path has no `DeleteCIDBlock`; only the retry path did). On the next rebroadcast, `HandleCIDBroadcast`: `HasBlock` false (placeholder has no content), `isResolved` false, then `IsCIDInCache` **true** (line 1201 — `contains()` ignores content) — and the restart branch (lines 1206-1215) erases-and-requeues **only `JobStatus::FAILED`**. `GIVEN_UP` falls through to `continue` (line 1229): the announcement is skipped. The local retry entry is gone, so `RetryDueFailedRoots` never fires either.
**Impact:** The root stays unfetchable until the LRU placeholder is evicted by unrelated cache churn (`MAX_CACHE_SIZE`), contradicting the give-up design's stated backstop. Permanent-ish data unavailability for that root on this node.
**Fix:** In the `IsCIDInCache` branch, treat `GIVEN_UP` like `FAILED` (erase the pending entry, `ClearFailedRootRetryLocked`, delete the placeholder, requeue), preserving the cumulative `given_up_total` counter. Alternatively, delete the placeholder at give-up time.
**Verification:** Drive a root through 9 failed seed attempts (real fetch failures so the placeholder is live), then rebroadcast from a reachable provider. Assert the root completes without any cache eviction.

### CR-03: WaitForJob busy-spins holding dagWorkerMutex_ for up to 20 minutes on GIVEN_UP (external: codex F-09)

**File:** `SuperGenius/src/crdt/impl/crdt_datastore.cpp:2128-2213`
**Rule:** Every terminal job status must terminate its waiter; no long holds on `dagWorkerMutex_`.
**Issue:** The wait predicate (lines 2196-2207) returns true for *any* status other than `PENDING`, but the loop body handles only `COMPLETED` (2162-2166) and `FAILED` (2169-2173). On `GIVEN_UP` the predicate-satisfied `wait_until` returns immediately **without ever releasing the mutex** (predicate-true waits do not block), so the loop spins tightly while holding `dagWorkerMutex_` until the 20-minute deadline — starving every worker (`ShouldContinueWorkerThread`, `ProcessJobs`), the rollup gate, and all snapshot readers that need the mutex. Workers cannot transition the job out of `GIVEN_UP` because they cannot acquire the mutex. `GIVEN_UP` is a new status introduced by this phase; before it, the wait's status set was exhaustive.
**Impact:** One waiter observing `GIVEN_UP` stalls the entire datastore for 20 minutes (livelock). Reachable in the default configuration: `AddDAGNode`'s `WaitForJob` (put path, line 2125) watches the *CID-keyed* `pending_jobs_` entry shared with the external-root retry ladder — the exact self-created/external coexistence `HandleJobProcessingFailure`'s own comment describes; an external ladder exhausting its retries while a put's job is queued/processing flips the shared entry to `GIVEN_UP` under the waiter.
**Fix:** Handle `GIVEN_UP` explicitly before the wait (return the terminal failure while leaving the status queryable for health observers), or make the predicate/handler pair exhaustive over the `JobStatus` enum.
**Verification:** Transition a CID with an active waiter to `GIVEN_UP`. Assert a prompt failure return and that another thread can immediately take a `GetSyncHealth` snapshot / process a job.

### CR-04: Route-sort comparator is not a strict weak ordering (UB in std::stable_sort) (external: codex F-11)

**File:** `SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp:306-308, 1515-1522 (ReliabilityScore)`
**Rule:** `std::stable_sort` precondition (comparator must be a strict weak ordering throughout the call); the project's concurrency discipline (consistent snapshots).
**Issue:** The comparator `[this]( PeerKey a, PeerKey b ) { return ReliabilityScore( a ) > ReliabilityScore( b ); }` calls `ReliabilityScore` twice per comparison; each call independently copies the peer's stats under `peer_stats_mutex_` **and** reads `steady_now_()` — so (a) the io thread's concurrent `RecordPeerServed` (from `BlockReceivedCallback`) can change a peer's counters between two comparisons of the same pair, and (b) even without mutation, each clock read yields a different `now`, changing the decayed weights between comparisons. A peer can therefore rank differently across comparisons within one sort.
**Impact:** Violates `std::stable_sort`'s precondition — formally undefined behavior (inconsistent orderings at best; insertion-sort paths can run out of bounds with inconsistent comparators). Reachable on every `getNode` with more than one route candidate in the default configuration (serves land on the io thread while the worker sorts).
**Fix:** Compute one score per candidate before sorting — e.g. build `std::vector<std::pair<PeerKey,double>>` from a single `GetPeerStatsSnapshot()` copy plus one `steady_now_()` read, then `stable_sort` on the retained values (equal scores keep arrival order).
**Verification:** A test that mutates a peer's stats from another thread during route selection and asserts the sort consumed a consistent snapshot; plus the existing ordering tests staying green.

## Warnings

### WR-01: Concurrent getNode for the same CID can orphan the accepted request's attribution (external: codex F-04)

**File:** `SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp:350-374, 1399-1404 (ArmAttribution), 159-193 (teardown lambda)`
**Issue:** The pre-check (`getRequestState`), `ArmAttribution`, and `RequestNode` are separate steps. Two concurrent `getNode` calls for the same CID (possible only with `numberOfDagWorkers > 1`, a supported `CrdtOptions` value — default is 1) can both pass the pre-check; the second arm overwrites the first's entry with a new generation; the vendored one-in-flight guard then rejects the second submission, whose terminal callback tears down *its own* (overwriting) entry generation-matched — leaving the accepted request's block uncredited and without child routes.
**Impact:** Lost serve credit / child routes for the accepted request under multi-worker configurations. The single-worker envelope is a documented codebase-wide assumption (the `kTotalFetchTimeout` comment: "getNode runs synchronously on the (single) CRDT DAG worker"), and the plan's flagged assumptions scope to single-worker — hence warning, not critical.
**Fix:** Reserve admission per CID atomically (e.g. an in-flight set guarded by `attribution_mutex_` covering pre-check + arm + submit), binding rejection teardown to the reservation rather than the map entry.
**Verification:** With two workers, synchronize two fetchers on the same CID: accept A, reject B, deliver A's block; assert A is credited exactly once and B's rejection cannot disturb A's entry.

### WR-02: Request-status slot is CID-keyed and not generation-guarded (external: codex F-05)

**File:** `SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp:165 (unconditional SetRequestStatus), 532-573 (status reads), 1642-1646`
**Issue:** The progress callback writes `SetRequestStatus( root_cid, code )` unconditionally; the attempt generation guards only attribution teardown. The vendored rejection notify is async (`local_requests.cpp:57-70` `newRejectedRequest` -> `asyncNotifyRejectedRequests` -> `scheduler_->schedule`), so a stale terminal from an earlier attempt can land while a newer attempt for the same CID is in its wait loop: a stale `RS_REJECTED_LOCALLY` makes the live attempt fail fast with `IN_FLIGHT_BLOCKED` (abandoning a request that is still tracked), and a stale connection-failure status read in the `FAILED` branch would blacklist the *current* peer for the *old* attempt's failure.
**Impact:** Spurious aborts of live requests (recoverable via the retry ladder; the armed entry survives via the generation guard, so late delivery still credits the right peer) and a blame-misattribution window in the FAILED classification. Bounded but real in the default configuration.
**Fix:** Key the status write (and the mid-wait/FAILED reads) by the attempt generation, mirroring the attribution teardown guard.
**Verification:** Extend the stale-callback scenario: deliver A's `RS_REJECTED_LOCALLY` while B is IN_PROGRESS; B must stay active and receive its serve credit.

### WR-03: The state-miss no-blame rescue cannot fire before the vendored async rejection notify; the fake masks this (external: codex F-06)

**File:** `SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp:405-453 (state-miss branch), 350-374 (pre-arm RecordPeerDialAttempt); test/src/graphsync/fake_graphsync.cpp:77-84`
**Issue:** In the state-miss branch, the worker returns `IN_FLIGHT_BLOCKED` without blame only if `GetRequestStatus` already holds `RS_REJECTED_LOCALLY`. The real client's rejection notify is *scheduled* (vendored `local_requests.cpp`), so it lands after the worker's first state check in essentially every rejection — the worker blames the peer (`BlackListPeer`, line ~448-453) and fails over instead. The fake invokes `reject_notify` synchronously inside `makeRequest` (with a comment admitting it simulates the async notify synchronously), so `InFlightBlockedFailsFastWithoutBlame` never exercises the real ordering. Additionally, `RecordPeerDialAttempt` runs before `RequestNode`, so a rejected request still counts a dial attempt (contrary to the D-01 comment's "no dial bookkeeping" for rejections).
**Impact:** The D-01/D-02 no-blame protection added by this phase is ineffective in the state-miss window on the real client (the blame itself is pre-existing behavior; the diff shows the blame-and-continue block unchanged). Wrong terminal (`ALL_ROUTES_EXHAUSTED` instead of `IN_FLIGHT_BLOCKED`) and fabricated `dial_failures`/blacklist entries for `canSendRequest` rejections (closed peer context, stopped network).
**Fix:** Resolve local admission synchronously (query the vendored layer's rejection reason before returning from `RequestNode`, or block briefly on the rejection notify), and move `RecordPeerDialAttempt` after a successful submission.
**Verification:** Make the fake defer `reject_notify` to another thread; the no-blame test must still pass (currently it would fail).

### WR-04: Setup-error path fabricates a dial attempt and leaves an armed attribution entry (external: codex F-07)

**File:** `SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp:358-388`
**Issue:** `ArmAttribution` + `RecordPeerDialAttempt` run before `RequestNode`. On a synchronous setup error (`DAGSYNCER_NOT_STARTED`, `GRAPHSYNC_IS_NULL` — the request never flew), the pre-existing blame-and-continue block (unchanged by this phase per the diff) blacklists every route candidate, the local root cause is masked as `ALL_ROUTES_EXHAUSTED`, each candidate accrues a fabricated `dial_attempts` count, and the final candidate's attribution entry stays armed with no live request — a later unsolicited block for that CID would credit that peer (violating the unsolicited rule the ATTR-01 comment cites as the T-01-01 defense).
**Impact:** Misuse-triggered (pre-start/shutdown `getNode`), in-memory-only fabricated state, but the phase's new bookkeeping (arm + dial-attempt before submission validity is known) creates both the fabricated counter and the credit-farmable armed entry, and swallows a previously-propagated setup error.
**Fix:** Validate local readiness (`started_`, `graphsync_`) before arming/counting; on setup errors, return the error (the pre-failover behavior) and tear down any provisional generation.
**Verification:** Register two routes on an unstarted syncer and fetch: expect `DAGSYNCER_NOT_STARTED`, no request in the log, no blacklist/dial counters, no armed entry.

### WR-05: Budget-expiry terminal and counter depend on remaining routes (external: codex F-10)

**File:** `SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp:314-320, 593-607, 648-650`
**Issue:** The in-wait budget branch (593-607) sets `try_next_peer` without `RecordBudgetExhausted()`. With remaining routes, the next iteration's top-of-loop check (314-320) records the counter and returns `ROUTE_NOT_FOUND`. With a single route (the common sole-provider case), the loop falls out to `ALL_ROUTES_EXHAUSTED` with `budget_exhausted` uncounted. Identical timeouts therefore produce different job failure reasons and telemetry. This also contradicts the 01-03 summary's own claim ("the budget-exhaustion branch keeps its ROUTE_NOT_FOUND error").
**Impact:** Misclassified `FailureRecord.error` and an undercounted `budget_exhausted` in the most common case — degrades the OBS-02 distinct-terminal feature, but no fetch-behavior/peer-state/data impact (hence warning).
**Fix:** Centralize the budget-expiry transition: record the counter once and return one consistent terminal for a fetch with known routes, retaining attribution for late delivery.
**Verification:** Run the held-IN_PROGRESS scenario with one and two routes; assert the same terminal, a budget-counter delta of exactly one, and late-delivery credit in both cases.

### WR-06: Rollup double-fire with multiple DAG workers (external: codex F-12)

**File:** `SuperGenius/src/crdt/impl/crdt_datastore.cpp:123-158, 83-92 (worker launch)`
**Issue:** The rollup gate checks `last_rollup_` under `dagWorkerMutex_` (127-130), releases it, sweeps and logs (141-156), then re-acquires to update `last_rollup_` (157-158). Two workers (`numWorkers` is accepted at any positive value; default 1) can both observe the same expired interval and both emit the WARN rollup and increment `rollup_count_`. The 01-03 summary's "no double-fire window" claim relies on the single-worker assumption.
**Impact:** Duplicate WARN lines and double-counted rollups under multi-worker configs.
**Fix:** Claim the interval by writing `last_rollup_` in the same critical section that checks it; keep sweep/log outside.
**Verification:** Configure two workers, advance a frozen clock 60 s, release both; assert exactly one emission and one count increment.

### WR-07: Processing-failure error is available but discarded (external: codex F-13)

**File:** `SuperGenius/src/crdt/impl/crdt_datastore.cpp:226-229, 668, 2248-2258`
**Issue:** `ProcessJobs` holds `process_res` but calls `HandleJobProcessingFailure( job_to_process )` without `process_res.error()`; the handler calls `MarkJobFailedLocked( cid, !job.created_by_self_ )` with the default empty reason. `MarkJobFailedLocked` only overwrites `record.error` when the reason is non-empty, so a first processing failure records *no* reason and later ones keep the earlier fetch error while bumping attempts/timestamps. The 01-03 summary's premise ("a call site which has no concrete fetch reason") is wrong — the error is in hand at line 226.
**Impact:** `FailureRecord.error` under-reports the actual failure cause on the processing path (OBS-02 quality gap).
**Fix:** Thread `process_res.error()` through `HandleJobProcessingFailure` into `MarkJobFailedLocked`.
**Verification:** Fail `ProcessJobIteration` with a distinct error after an earlier fetch failure; assert the record's error becomes the processing error and attempts advance.

### WR-08: Injected clock invoked while holding peer_stats_mutex_ (external: codex F-14)

**File:** `SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp:1452-1466 (RecordPeerServed / RecordPeerDialFailure)`
**Issue:** Both record helpers acquire `peer_stats_mutex_` and then invoke `steady_now_()` — a constructor-injected `std::function` (the `ManualClock` takes its own mutex inside it). This violates the project rule "no callbacks or heavy work under locks". No current clock re-enters the stats mutex, so there is no deadlock today, but any future clock reading `GetPeerStatsSnapshot()` would self-deadlock on the nonrecursive mutex.
**Impact:** Convention violation with a latent re-entrancy hazard.
**Fix:** Sample the clock before acquiring the stats mutex (preserve monotonic event timestamps by committing samples in a determined order if needed).
**Verification:** Inject a clock that reads the stats snapshot and returns a fixed instant; recording both event classes must complete.

### WR-09: Attempt-only stats entries are swept as idle (dial_attempts undercount) (external: codex F-15)

**File:** `SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp:1427-1433 (RecordPeerDialAttempt), 1570-1577 (SweepStaleStats)`
**Issue:** `RecordPeerDialAttempt` creates the entry and increments `dial_attempts` only; `last_serve`/`last_dial_failure` remain default-constructed (steady-clock epoch). The sweep treats an entry as idle when `now - max(last_serve, last_dial_failure) > kStatsIdleHorizon` — for an attempt-only entry that is the machine uptime, so once uptime exceeds 45 min every in-flight attempt entry is erased on the next rollup sweep. A later outcome re-creates the entry via `operator[]` with `dial_attempts == 0`. Requests outliving one 60 s rollup interval (the in-progress timeout allows 120 s) deterministically lose their attempt count.
**Impact:** `dial_attempts` (an OBS-01 verification counter, asserted by the fleet's bounded-dials scenario) undercounts.
**Fix:** Track a last-activity timestamp (including attempts) for retention while keeping serve/failure recency separate for decay.
**Verification:** With the manual clock past the horizon, record a dial attempt, sweep, then record the outcome; the entry must retain `dial_attempts == 1`.

### WR-10: The decay test passes with decay disabled (external: codex F-16)

**File:** `SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp:1247-1275 (StatsDecayMonotonicUnderManualClock)`
**Issue:** Every clock advance in the loop is paired with another serve, so a raw `serves/(serves+failures)` implementation (no decay) produces 2/3, 3/4, ... 6/7 — which satisfies the initial `EXPECT_DOUBLE_EQ(..., 0.5)`, the monotonicity check, the >=1 strict rise, and the final > 0.5 assertion. The dedicated decay regression test cannot detect removal of the decay weighting.
**Impact:** A future regression that drops decay entirely stays green.
**Fix:** Compare peers with equal raw counts but different event ages, or assert a numeric expected score at a known age (e.g. one serve frozen at t0 and one failure aged a full horizon should score ~0.99, not 0.5).
**Verification:** Temporarily replace decay with raw counts; the revised test must fail.

### WR-11: Real-swarm child-route assertion is source-ambiguous and the head-order poll can miss (external: codex F-17)

**File:** `SuperGenius/test/src/crdt/globaldb_reliability_test.cpp:554-660 (ChildRoutesRealSwarm)`
**Issue:** The child-order predicate (596-612) accepts `order.front() == livePeer`, but the test's own comment concedes the child routes "come from the announcements of the SERVING peer and/or the ATTR-03 credit path - both name the same serving peer" — so the assertion passes with callback-side `AddRoute` removed (the announcement alone populates the child route list). The ATTR-03 callback path is only genuinely pinned by the logic-level `ChildRoutesTargetServingPeer` (fake suite). Additionally, the head-order poll (614-623) asserts the transient pre-fetch state `[deadPeer, livePeer]`, which a successful `getNode` rewrites (`MoveRoutePeerToFront`) or persistence erases (`addNode` -> `EraseRoute`) — a correct implementation can fail the poll if the head fetch completes between the two polls.
**Impact:** The real-swarm proof of ATTR-03 can pass for the wrong reason, and the head-order assertion is a flakiness hazard.
**Fix:** Assert child fetchability in a shape whose only route source is the delivered parent (e.g. a child never announced independently), and capture the head-order transition at a controlled delivery point (or drop the transient-state poll).
**Verification:** Removing callback-side child-route insertion must fail the corrected test; completing the parent fetch before the observer is scheduled must not fail it.

## Reviewer additions

### IN-01: FakeGraphsync's state/notify ordering diverges from the vendored client's state machine

**File:** `SuperGenius/test/src/graphsync/fake_graphsync.cpp:88-96 (completeRequest)`
**Issue:** `completeRequest` sets `request_states_[cid] = COMPLETED` and *then* notifies `RS_FULL_CONTENT`. The vendored client does the opposite: `onResponse` delivers the `RS_FULL_CONTENT` notify while the tracked state **stays IN_PROGRESS** (it only logs; `graphsync_impl.cpp` ~179-190), and `onBlock` assigns `COMPLETED` only *after* `block_cb_` returns (~211-282). The logic-level suite therefore models a state machine production does not have — the same fidelity gap that let the 01-01 unit suite stay green while the 01-04 fleet found the real wire-order bug. It is also the reason two Codex critical findings (F-01/F-02 double-credit and COMPLETED-before-block teardown) were modeled as reachable when the production client precludes them.
**Impact:** Tests written against the fake can validate invariants that do not hold (or miss ones that do) on the real client; review effort is spent on races that cannot occur.
**Fix:** Make `completeRequest` notify `RS_FULL_CONTENT` first (state stays IN_PROGRESS), then set `COMPLETED` only after `deliverBlock` has run the block callback — matching `onResponse`/`onBlock`. Re-run the logic-level suite and confirm the 01-04 real-wire-order fix is exercised at unit level.
**Verification:** The zombie and exactly-once tests still pass under the corrected fake ordering; a deliberately broken teardown-on-success-terminal implementation now fails at unit level.

## Plan Prohibition Compliance (verified)

All binding prohibitions from the phase plans were checked against the diff `f29102810..HEAD` and hold:

- No file under `thirdparty/` modified; the vendored Graphsync interface and `BlockCallback` signature are unchanged (diff file list contains only `src/crdt` and `test/src` paths).
- `globaldb.cpp`: only the `GetDagSyncer` accessor added (diff hunk at ~1051); the construction site (~340-347) is untouched.
- `SeedNextExternalRoot` region untouched (no diff hunks intersect it).
- No new mutex in `crdt_datastore.hpp` (the hpp diff adds only comments referencing `dagWorkerMutex_`; the new members there are `last_rollup_`-adjacent state guarded by existing mutexes).
- No proto changes (no `.proto` files in the diff).
- No production test-only constants: `kSyncHealthRollupInterval` stays `{60}` (`crdt_datastore.hpp:815`); `kInProgressRequestTimeout` (120 s) and `kTotalFetchTimeout` (20 s) literals unchanged (context-only in the diff); `CID_FAILURE_SUPPRESSION{4}` unchanged (context line in the hpp diff).
- `routing_` and `peer_registry_` members untouched (hpp diff mentions them only in comments; new state is `request_attribution_`+`attribution_mutex_`, `peer_stats_`+`peer_stats_mutex_`, `request_status_`+`request_status_mutex_`, five relaxed skip-counter atomics — all following the one-map-one-mutex convention).
- `BlackListPeer` keeps routes verbatim (routes-kept comment preserved; no `routing_` erase on any failure path).
- Branch is `dev_prioritizeroute` throughout; no submodule pin changes.

---

_Reviewed: 2026-12-14T16:40:49Z_
_Reviewer: Codex gpt-6.2-astra via gsd-code-reviewer_
_Depth: deep (independent Codex review at effort=medium; all findings validated line-by-line against current HEAD by the calling reviewer, including cross-checks against the vendored ipfs-lite-cpp graphsync client)_
