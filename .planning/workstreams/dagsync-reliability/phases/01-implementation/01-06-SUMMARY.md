---
phase: 01-implementation
plan: 06
subsystem: crdt
tags: [crdt, crdt-datastore, gap-closure, given-up-terminal, waitforjob, livelock, condition-variable, rebroadcast-recovery, retry-ladder, sync-health, gtest, fake-double]

# Dependency graph
requires:
  - The GIVEN_UP terminal state, the monotonic given_up counter, the SyncHealth snapshot, and the ScheduleFailedRootRetryForTest seam (plan 01-03)
  - The mirror-broadcaster announcement path (Broadcast -> Next -> HandleCIDBroadcast -> EnqueueRootCID) and the sync-health fixture over rocksdb + GraphsyncDAGSyncer/FakeGraphsync/ManualClock/GossipPubSub (plan 01-03)
  - The failure-record reason capture (ALL_ROUTES_EXHAUSTED vs ROUTE_NOT_FOUND) and the dead-provider staging idiom (plan 01-03)
provides:
  - CR-03 closed: WaitForJob's status handling is exhaustive over JobStatus - an explicit GIVEN_UP branch returns the terminal NODE_CREATION failure WITHOUT erasing the pending entry (the status stays queryable for GetSyncHealth's given_up count until a rebroadcast restart or a later MarkJobPending overwrites it), and ScheduleFailedRootRetryLocked's give-up branch ends with dagWorkerCv_.notify_all() so the give-up transition itself wakes its waiters (never the 30 s progress tick, never MarkJobFailed's outer notify that direct ScheduleFailedRootRetryLocked callers bypass) - no job status can reach the wait loop without a handler, so no terminal can reproduce the mutex-held busy-spin to the 20-minute deadline
  - CR-02 closed: HandleCIDBroadcast's IsCIDInCache restart branch accepts JobStatus::GIVEN_UP alongside FAILED - a fresh rebroadcast restarts the local retry budget for a given-up root (erase the pending entry, ClearFailedRootRetryLocked, DeleteCIDBlock the live LRU placeholder, requeue through EnqueueRootCID) while the cumulative given_up_total counter is preserved (nothing in the fix writes it) - the give-up design's stated backstop works
  - The two RED->GREEN regression tests: WaitForJobGivenUpFailsPromptly (the shared-entry give-up under an active put-path waiter, the 5 s promptness bound, the GetSyncHealth starvation probe) and GivenUpRootRecoversViaRebroadcast (real seeded failure to give-up with a live placeholder, recovery through a reachable provider with no cache eviction, given_up_total == 1 preserved)
  - The exhaustive predicate/handler documentation on WaitForJob's wait (PENDING waits; COMPLETED, FAILED, GIVEN_UP all have explicit handlers)
affects: [dagsync-reliability, milestone-verification, 01-REVIEW-DISPOSITION, 02-plus-phases]

actuals:
  tokens: 4156    # chars/4 over the realized SuperGenius diff (16,625 chars; 239 insertions / 1 deletion across 2 files)
  tasks: 2
  commits: 4      # MEASURED: git rev-list --count 017a27d42..HEAD

plan_head_before: 017a27d421312d95b156bad8468f3c39311d33b3
plan_head_after: 99dc6498f171d85ac4ad11d4bca7bb0fdcd4deb0

tech-stack:
  added: []        # zero new packages - in-repo C++17 against vendored pins
  patterns:
    - Exhaustive wait-loop status handling: when a condition-variable wait predicate generalizes (any status != PENDING), every enum value the predicate can admit must have an explicit handler in the loop body - a predicate-true wait_until returns WITHOUT releasing the mutex, so an unhandled terminal busy-spins holding the lock
    - Terminal-transition self-notification: the state mutation that makes a waiter's predicate true carries its own notify_all under the same mutex (legal - the woken waiter re-acquires on the unlock) rather than relying on an outer caller's notify that direct/internal callers bypass
    - Terminal-state restart parity: two adjacent-but-distinct terminals (FAILED still-retrying, GIVEN_UP terminal) share one restart branch (erase + ladder-clear + placeholder-delete + requeue) while keeping distinct waiter semantics (FAILED erases its entry, GIVEN_UP stays queryable) and a monotonic cumulative counter that survives the restart

key-files:
  created: []
  modified:
    - SuperGenius/src/crdt/impl/crdt_datastore.cpp
    - SuperGenius/test/src/crdt/crdt_datastore_sync_health_test.cpp

key-decisions:
  - "The notify line lives INSIDE ScheduleFailedRootRetryLocked's give-up branch (after the given_up_count_ bump, as the branch's last statement), not in MarkJobFailed: every path to GIVEN_UP (the MarkJobFailed walk, RetryDueFailedRoots, the ScheduleFailedRootRetryForTest seam) runs under dagWorkerMutex_ and the seam plus any direct ScheduleFailedRootRetryLocked caller bypasses MarkJobFailed's outer notify - the transition must wake its own waiters. That notify line is the ONLY change inside ScheduleFailedRootRetryLocked (erase, counter, ladder arithmetic byte-unchanged)"
  - "The GIVEN_UP branch in WaitForJob does NOT erase the pending_jobs_ entry: the waiter terminates but the status stays queryable for health observers (GetSyncHealth's given_up count) until a rebroadcast restart (Task 2's branch) or a later MarkJobPending overwrites it - the adjacency answer: FAILED and GIVEN_UP never merge; the waiter returns a terminal failure for both but erases only the FAILED entry"
  - "The restart-branch fix is one condition widened (FAILED || GIVEN_UP), zero new code paths: the GIVEN_UP path runs the exact FAILED sequence (erase under dagWorkerMutex_, ClearFailedRootRetryLocked - a no-op for a given-up root whose ladder entry was already erased, DeleteCIDBlock, IsRootCIDPendingOrActive + EnqueueRootCID requeue); the cumulative given_up_total counter is deliberately NOT reset - it counts historical give-ups, and the current-state given_up count drops as the entry leaves the terminal"
  - "The put-path waiter is driven through the PUBLIC Publish -> CreateDAGNode -> AddDAGNode route (AddDAGNode is protected - see Deviations): on a fresh store with empty topics, CreateDAGNode's node bytes (priority pre-set to the fresh-store height 1) equal the test's precomputed leaf bytes, so the announced external root, the stalled fetch, and the put-path waiter share ONE CID-keyed pending entry - the exact shared-entry coexistence the review's reachability describes"
  - "Task 2's recovered root carries a serialized CRDT Delta payload, not a raw string leaf: ProcessNode's GetDeltaFromNode parses the node content as a Delta protobuf, so a raw leaf fails NODE_DESERIALIZATION and the recovery could never reach COMPLETED - the regression must drive the real completion path"
  - "Task 1's ladder driver re-drives the fresh ladder (bounded rounds) when the waiter thread has not yet reached its cv wait: its MarkJobPending would reset the entry to PENDING and the give-up notify would be missed - a scheduling-race self-heal, plus the test-side Close() release that bounds the RED run's join (observed RED runtime 2638 ms, never a 20-minute hang)"

patterns-established:
  - "Predicate/handler exhaustiveness check: whenever a JobStatus-style enum gains a value, audit every wait predicate that admits it (status != PENDING generalizes over FUTURE values) and add the loop-body handler in the same change - the CR-03 shape (predicate-true + no handler = mutex-held spin) is now structurally impossible in WaitForJob"
  - "Delta-content leaf nodes for datastore completion tests: a leaf whose content is a serialized Delta protobuf is the minimal node that survives the full seed -> fetch -> ProcessNode -> UpdateCRDTHeads -> COMPLETED pipeline; a bare createFromString leaf is only valid for fetch-failure staging"
  - "Bounded RED scaffolding: a regression whose pre-fix failure mode is a 20-minute livelock must carry its own release (Close() sets closeStarted_, which the wait loop checks every iteration) so the RED run fails in seconds rather than hanging the guard join"

requirements-completed: [OBS-02]

coverage:
  - id: D1
    description: "CR-03: every terminal job status terminates its waiter - a CID-keyed entry shared between an external-root fetch stall and an active put-path waiter flips to GIVEN_UP under the waiter, the give-up transition's own dagWorkerCv_ notify wakes it within the 5 s promptness bound (not the 30 s tick, not the 20-minute spin), the waiter returns the terminal failure with the entry left queryable, and GetSyncHealth (the mutex-taking read the livelock starved) is readable immediately after the join"
    requirement: OBS-02
    verification:
      - kind: unit
        ref: "SuperGenius/test/src/crdt/crdt_datastore_sync_health_test.cpp#CrdtDatastoreSyncHealthTest.WaitForJobGivenUpFailsPromptly"
        status: pass
      - kind: unit
        ref: "ctest -C Debug -R crdt_test (full suite incl. the 7-test sync-health filter)"
        status: pass
    human_judgment: false
  - id: D2
    description: "CR-02: a root given up after MAX_FAILED_ROOT_RETRIES with a live LRU placeholder recovers on the sender's next announcement - the restart branch treats GIVEN_UP like FAILED (erase, ladder-clear, placeholder delete, requeue), the root completes through the reachable provider with no test-side cache eviction, the node is retrievable via GetNodeWithoutRequest, and the cumulative given_up_total counter stays 1 while the current-state given_up count drops to 0"
    requirement: OBS-02
    verification:
      - kind: unit
        ref: "SuperGenius/test/src/crdt/crdt_datastore_sync_health_test.cpp#CrdtDatastoreSyncHealthTest.GivenUpRootRecoversViaRebroadcast"
        status: pass
      - kind: unit
        ref: "ctest -C Debug -R crdt_test|globaldb_integration_test (100%, crdt 40.6 s + globaldb 95.1 s)"
        status: pass
    human_judgment: false

# Metrics
duration: 23min
completed: 2026-12-14
status: complete
---

# Phase 01 Plan 06: Gap-Closure - CR-03 + CR-02 Summary

**Prompt waiter termination and rebroadcast recovery for the GIVEN_UP terminal: the give-up transition now notifies its own waiters and the exhaustive handler returns the terminal failure without erasing the entry, while a fresh announcement restarts a given-up root's retry budget exactly as it does for a still-retrying FAILED root.**

## Performance

- **Duration:** ~23 min (2026-12-14 18:58-19:21, sequential single-dispatch on the main working tree)
- **Commits:** 4 SuperGenius commits on `dev_prioritizeroute` (2 RED + 2 GREEN, measured `git rev-list --count 017a27d42..HEAD`)
- **Test results:** WaitForJobGivenUpFailsPromptly green (1604 ms, notify-driven wake; RED was 2638 ms with the never-returns failure), GivenUpRootRecoversViaRebroadcast green (1630 ms; RED was 15910 ms with the announcement-skip failure), full sync-health suite 7/7, ctest `crdt_test|globaldb_integration_test` 100% (40.62 s + 95.05 s)

## What Was Built

### CR-03 - WaitForJob terminates promptly on GIVEN_UP (Task 1)

**Production (`SuperGenius/src/crdt/impl/crdt_datastore.cpp`, 32 insertions):**
1. `ScheduleFailedRootRetryLocked` give-up branch: `dagWorkerCv_.notify_all()` as the branch's last statement - the give-up transition itself wakes its waiters, removing the reliance on `MarkJobFailed`'s outer notify (bypassed by `RetryDueFailedRoots` and the `ScheduleFailedRootRetryForTest` seam). Notifying under `dagWorkerMutex_` is legal (the woken waiter re-acquires on the unlock). The notify line is the ONLY change inside the function.
2. `WaitForJob`: an explicit `JobStatus::GIVEN_UP` branch after FAILED - logs the give-up terminal ("local retries ended, rebroadcast remains the backstop") and returns `NODE_CREATION` failure WITHOUT erasing the entry, keeping the status queryable for health observers.
3. The wait predicate now documents the exhaustive predicate/handler pair: PENDING waits; COMPLETED, FAILED, GIVEN_UP all have explicit loop-body handlers - no terminal can reach the wait and busy-spin holding `dagWorkerMutex_` to the 20-minute deadline.

**Regression (`WaitForJobGivenUpFailsPromptly`):** a routed leaf announcement stalls the single DAG worker in `getNode`'s in-progress wait (the fake holds the request IN_PROGRESS); the put-path waiter (through the public `Publish` route - see Deviations) blocks on the shared CID-keyed entry; nine seam calls flip it to GIVEN_UP under the waiter. Asserts the failure return within the 5 s promptness bound, `GetSyncHealth` readable immediately after the join (the starvation probe), and the entry still counted (`given_up >= 1`, `given_up_total >= 1`).

### CR-02 - a given-up root recovers via rebroadcast (Task 2)

**Production (`SuperGenius/src/crdt/impl/crdt_datastore.cpp`, 7 insertions / 1 deletion):** `HandleCIDBroadcast`'s `IsCIDInCache` restart branch condition widened from FAILED-only to `FAILED || GIVEN_UP` - the existing sequence then runs unchanged for both statuses (erase the pending entry under the mutex, `ClearFailedRootRetryLocked`, `DeleteCIDBlock` the live LRU placeholder, fall through to `IsRootCIDPendingOrActive` + `EnqueueRootCID` for the fresh seed cycle). The cumulative `given_up_total` counter is deliberately not reset (nothing in the fix writes it).

**Regression (`GivenUpRootRecoversViaRebroadcast`):** dead-provider staging (AddRoute + AddToBlackList under the production never-connected backoff) drives a REAL seeded fetch failure (the placeholder goes live before the fetch fails ALL_ROUTES_EXHAUSTED), the failure record lands, eight seam calls push the ladder to the 9th attempt - the entry lands GIVEN_UP with the placeholder still live (staging gate asserted). Then a live route, a server thread that delivers the block on the datastore's own requeued fetch, and the second announcement - the sender's periodic rebroadcast. Asserts COMPLETED within 15 s, the node retrievable via `GetNodeWithoutRequest` with no test-side cache eviction, `given_up == 0`, and `given_up_total == 1`.

## Commits

| Repo | Hash | Subject |
|------|------|---------|
| SuperGenius | 674ea8cab | test(01-06): prompt waiter termination on GIVEN_UP regression (CR-03 RED) |
| SuperGenius | 0aca3bf23 | feat(01-06): terminate WaitForJob promptly on GIVEN_UP (CR-03) |
| SuperGenius | 36af79d94 | test(01-06): given-up root recovers via rebroadcast regression (CR-02 RED) |
| SuperGenius | 99dc6498f | feat(01-06): rebroadcast restarts GIVEN_UP roots like FAILED (CR-02) |
| ROOT | (this commit) | docs(01-06): complete gap-closure plan (CR-03 + CR-02) |

Each commit is atomic: RED commits touch only the test file, GREEN commits only the production file. SuperGenius pre-existing dirt (SGProcessingManager pointer, docs/, test-data/) untouched; no thirdparty/ path in the diff; `crdt_datastore.hpp` not modified; no new mutex/thread/timer/cv member anywhere in the diff.

## Deviations from Plan

### Test-Shape Adaptations (production fixes are exactly per plan)

**1. [Rule 3 - Blocking] Task 1 drives the put path through the PUBLIC `Publish` route instead of calling `AddDAGNode` directly**
- **Found during:** Task 1 RED authoring - `AddDAGNode` is a **protected** member (`crdt_datastore.hpp:647`); the plan's behavior block said "Launch an AddDAGNode(node) thread", which does not compile from the fixture.
- **Fix:** the waiter thread calls `crdt_datastore_->Publish( delta, {} )` - the public `Publish -> CreateDAGNode -> AddDAGNode -> WaitForJob` chain, i.e. the same put path a production caller drives. On a fresh store (no heads) with empty topics, `CreateDAGNode` builds the node as raw content from the same serialized delta (with the priority pre-set to the fresh-store height 1 that CreateDAGNode writes), so the published node's CID equals the test's precomputed leaf - the announced external root, the stalled fetch, and the put-path waiter share ONE CID-keyed pending entry, preserving the plan's shared-entry premise exactly. The `crdt_datastore.hpp` not-modified prohibition is honored (no friendship added).
- **Files modified:** test file only.
- **Commit:** 674ea8cab.

**2. [Rule 1 - Bug in test design] Task 2's recovered node must carry a parseable CRDT Delta payload**
- **Found during:** Task 2 RED authoring - the plan said "make a leaf node (cid)", but the recovered root goes through `ProcessNode -> GetDeltaFromNode`, which parses the node content as a `Delta` protobuf; a raw string leaf fails NODE_DESERIALIZATION and the recovery could never reach COMPLETED even post-fix.
- **Fix:** the leaf is built from a serialized `Delta` (one element, priority 1) - `makeLeafNode( delta->SerializeAsString() )`. This is also truer to the production shape (announced roots carry deltas).
- **Files modified:** test file only.
- **Commit:** 36af79d94.

**3. [Test robustness] Task 1's ladder driver is race-hardened and the RED run is bounded**
- **Found during:** Task 1 RED authoring - two scheduling hazards in the plan's literal shape: (a) if the waiter thread has not reached its cv wait when the give-up fires, its `MarkJobPending` resets the entry to PENDING and the notify is missed (a flake that would hang the GREEN run to the 20-minute deadline); (b) the pre-fix failure mode is exactly that 20-minute livelock, which would hang the ThreadJoinGuard join in the RED run.
- **Fix:** the driver re-drives the fresh ladder in bounded rounds until the waiter observes the terminal (a self-heal for (a)), and the test calls `Close()` on the unfixed path only (the wait loop checks `closeStarted_` every iteration, releasing the spinner so the join stays bounded - (b)). Observed RED runtime: 2638 ms, failing exactly on the promptness EXPECT. Neither mechanism touches production code.
- **Files modified:** test file only.
- **Commit:** 674ea8cab.

## Verification Evidence

| Verify block | Command | Result |
|---|---|---|
| Task 1 build | `cmake --build ... --target crdt_test --config Debug` | PASS (exe built) |
| Task 1 RED | new test pre-fix | FAILED as designed: "WaitForJob must terminate promptly on GIVEN_UP" + "the given-up entry must stay queryable", 2638 ms |
| Task 1 new test | `--gtest_filter=...WaitForJobGivenUpFailsPromptly` | PASS, 1604 ms (< 15 s cap) |
| Task 1 suite | `--gtest_filter=CrdtDatastoreSyncHealthTest.*` | 6/6 PASS, exit 0 |
| Task 1 regression | `ctest -R "crdt_test\|globaldb_integration_test"` | 100% (38.91 s + 95.01 s) |
| Task 2 build | `cmake --build ... --target crdt_test --config Debug` | PASS |
| Task 2 RED | new test pre-fix | FAILED as designed: "given-up root never recovered via rebroadcast (CR-02: the restart branch handles FAILED only, the GIVEN_UP announcement is skipped)", 15910 ms |
| Task 2 new test | `--gtest_filter=...GivenUpRootRecoversViaRebroadcast` | PASS, 1630 ms (< 45 s cap) |
| Task 2 suite | `--gtest_filter=CrdtDatastoreSyncHealthTest.*` | 7/7 PASS, exit 0 |
| Task 2 regression | `ctest -R "crdt_test\|globaldb_integration_test"` | 100% (40.62 s + 95.05 s) |

Source-shape checks: the plan-span diff (`017a27d42..HEAD`) touches exactly the two `files_modified` files; `crdt_datastore.hpp` unmodified; no new mutex/thread/timer/cv member; `MAX_FAILED_ROOT_RETRIES`, the retry delays, the rollup interval, and the 20-minute deadline byte-unchanged; `SeedNextExternalRoot`, the give-up branch's erase/counter logic (beyond the notify line), `MarkJobFailed`/`MarkJobFailedLocked`, and `RetryDueFailedRoots` untouched; Task 2's give-up-branch state is byte-identical to post-Task-1 (Task 2's commit touches only the restart-branch region).

The 30 existing phase-01 tests stay green: sync-health 5 -> 7, the fleet (3, globaldb_integration_test) green, and the graphsync fixture (24) rides plan 01-05's full-fixture runs untouched - this plan never modifies the dagsyncer.

## Threat Model Disposition

- **T-01-15 (DoS via the CR-03 livelock, high, mitigate): MITIGATED** - the give-up branch's notify plus the exhaustive handler terminate the waiter in milliseconds with the mutex released; the regression's GetSyncHealth read directly after the join is the starvation probe.
- **T-01-16 (restart treadmill via remote announcements, medium, mitigate): MITIGATED as planned** - the recovery clears the ladder, so a still-unreachable root re-runs the full MAX_FAILED_ROOT_RETRIES ladder with capped exponential backoff before giving up again; `GivenUpRootRecoversViaRebroadcast` completes exactly once and the ladder/rollup tests stay green. No new surface beyond the plan's threat register.

## Known Stubs

None - no placeholder values, no unwired data sources, no skipped tests. Both fixes are complete and both regressions drive the real machinery (a stalled worker, a real seeded fetch failure, the sanctioned ladder seam).

## Self-Check: PASSED

- All four SuperGenius commits exist on `dev_prioritizeroute` (674ea8cab, 0aca3bf23, 36af79d94, 99dc6498f - verified via `git log --oneline -5` and `git show --stat` per commit).
- Both modified files exist and are committed clean (working tree shows only the pre-existing SGProcessingManager/docs/test-data dirt).
- All verify-block commands re-run green after the final commit (suite 7/7 exit 0; ctest 100%).
