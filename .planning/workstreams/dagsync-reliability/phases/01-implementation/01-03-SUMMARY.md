---
phase: 01-implementation
plan: 03
subsystem: crdt
tags: [crdt, graphsync, dagsync, observability, sync-health, failure-records, warn-rollup, gtest, fake-double, manual-clock]

# Dependency graph
requires:
  - Per-CID serving-peer attribution + verification counters + SteadyClockFn/ManualClock/FakeGraphsync seam (plan 01-01)
  - ReliabilityScore/SweepStaleStats/kStatsIdleHorizon + the advisory ordering + the GraphsyncDAGSyncerTest friendship (plan 01-02)
provides:
  - GraphsyncDAGSyncer::Error::ALL_ROUTES_EXHAUSTED - the distinct all-peers-dead terminal (routes existed, every candidate skipped or failed) beside ROUTE_NOT_FOUND's no-entry terminal
  - GraphsyncDAGSyncer::SkipReasonCounters with five classes (no_route, skipped_blacklist, skipped_cid_suppression, budget_exhausted, in_flight_blocked) as relaxed atomics + the GetSkipCounters pure snapshot
  - GraphsyncDAGSyncer::GetSteadyClockNow - the single time authority the datastore's rollup cadence reads
  - CrdtDatastore::JobStatus::GIVEN_UP - the explicit give-up terminal with the monotonic given-up counter
  - CrdtDatastore::FailureRecord / SyncHealth + GetSyncHealth - retained job-level failure reasons and the aggregate pure-snapshot health surface
  - The periodic WARN rollup on the worker tick (kSyncHealthRollupInterval 60 s, injected-clock gated, SweepStaleStats doubling as the D-06 eviction cadence)
  - The crdt_datastore_sync_health_test suite (5 tests) inside crdt_test, with FakeGraphsync + ManualClock compiled into the crdt_test target
affects: [04-fleet-integration, dagsync-reliability]

actuals:
  tokens: 17646   # chars/4 over the realized SuperGenius diff (70,584 chars)
  tasks: 2
  commits: 4      # MEASURED: git rev-list --count 623d492a1..HEAD

plan_head_before: 623d492a149ae6333c75d1a6fa11dc6e9a5c5ac6
plan_head_after: ac199048f9c335fb7af130729a50a8bb2099a4e4

tech-stack:
  added: []          # zero new packages - in-repo C++ against vendored pins
  patterns:
    - Use-site typed downcast (std::dynamic_pointer_cast<GraphsyncDAGSyncer> with null guards) instead of base-interface virtuals for Graphsync-specific accounting accessors
    - TDD RED as a failing-assertion set: test file lands with the minimal API surface (types/declarations/stub bodies) so the suite compiles and fails at runtime, not at compile time
    - External-root test driving through the public mirror-broadcaster pair (Broadcast -> Next -> HandleCIDBroadcast -> EnqueueRootCID) rather than private call injection

key-files:
  created:
    - SuperGenius/test/src/crdt/crdt_datastore_sync_health_test.cpp
  modified:
    - SuperGenius/src/crdt/graphsync_dagsyncer.hpp
    - SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp
    - SuperGenius/src/crdt/crdt_datastore.hpp
    - SuperGenius/src/crdt/impl/crdt_datastore.cpp
    - SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp
    - SuperGenius/test/src/crdt/CMakeLists.txt

key-decisions:
  - "GetSkipReasonCounters was RENAMED to the plan-mandated GetSkipCounters rather than adding a duplicate accessor: the plan's artifacts/acceptance/Task-2 references all name GetSkipCounters, and two accessors returning identical data would be dead code; the four plan-01 test call sites were updated inside Task 1's file list"
  - "The no-route detection rides GetRouteKeys' own failure contract (it fails only when zero route entries existed), so the loop terminal after a non-empty route_keys walk is ALL_ROUTES_EXHAUSTED unconditionally - reaching it at all proves candidates existed and were all skipped/failed; the plan's '(any of the skip counters advanced)' heuristic is subsumed by the stronger loop-entry invariant"
  - "The skip-counter storage is five individual relaxed mutable atomics (the failedRootRetryCount_ atomic-mirror pattern) while SkipReasonCounters stays the by-value snapshot type GetSkipCounters returns - the single DAG worker is the sole writer, snapshots never block, and the struct stays copyable for SyncHealth's member"
  - "The budget-exhaustion branch keeps its ROUTE_NOT_FOUND error (plan: wait-loop branches untouched apart from the counter folds) - its accounting is the budget_exhausted counter, not a terminal change"
  - "The counter set stays exactly five (the action block, the artifacts list, the acceptance criterion 'all five counters', and SyncHealth's 'the five skip-reason counters' all fix it): ALL_ROUTES_EXHAUSTED lives as the distinct error VALUE retained at job level in FailureRecord.error - exactly what must_haves specifies ('both retained in job accounting and queryable')"
  - "MarkJobFailedLocked overwrites the record's error only when the passed reason is non-empty: a mid-processing failure (HandleJobProcessingFailure's call site, which has no concrete fetch reason and uses the default) increments attempts without clobbering a previously captured reason"
  - "FailureRecordRetainsReasonAndAttempts' 'routes removed' uses the public DAGService surface: addNode (the production EraseRoute site) then removeNode (block cleanup) - no new test friendship needed; the re-broadcast then restarts the FAILED job through HandleCIDBroadcast's retry_failed branch"
  - "GiveUpSetsTerminalStateAndCounter drives the ladder through the existing ScheduleFailedRootRetryForTest seam (attempts increments per call, give-up at the 9th > MAX_FAILED_ROOT_RETRIES 8) rather than the private MarkJobFailed - the sanctioned test helper, avoiding the out-of-list friendship edit the scope guards discourage"
  - "The rollup gate follows the plan's stated sequence - sweep, WARN line (reading a fresh GetSyncHealth for the summary), then last_rollup_ + counter update - all on the single worker thread, so the order creates no double-fire window; last_rollup_ writes take dagWorkerMutex_ (worker-only writer, plain member)"

patterns-established:
  - "Datastore-to-dagsyncer typed access: std::dynamic_pointer_cast<GraphsyncDAGSyncer>(dagSyncer_) with a null guard at each of the three sites (ctor seed, worker gate, GetSyncHealth) - null casts leave zeroed/empty defaults, proven harmless by the 100% ctest regression over CustomDagSyncer-backed fixtures"
  - "SyncHealth member types are the dagsyncer's own by-value return types (SkipReasonCounters, PeerStatsSnapshot) - one owning module, no mirrored duplicate structs; crdt_datastore.hpp now includes graphsync_dagsyncer.hpp (cycle-safe, pubsub_broadcaster_ext.hpp precedent)"
  - "Deterministic rollup testing: advance the ManualClock past the interval and ASSERT_WAIT_FOR_CONDITION on the health snapshot's rollup_count (the 500 ms worker tick is the only real-time cost); freeze the clock afterward to prove one rollup per interval, never per tick"

requirements-completed: [OBS-01, OBS-02]

coverage:
  - id: D1
    description: "A root nobody advertised fails at job level with a reason distinct from a root whose providers all proved dead (OBS-02/SC#5) - ROUTE_NOT_FOUND vs ALL_ROUTES_EXHAUSTED, distinct error values and category strings, independent skip-counter deltas"
    requirement: OBS-02
    verification:
      - kind: unit
        ref: "SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp#NoRouteDistinctFromAllRoutesExhausted"
        status: pass
      - kind: unit
        ref: "SuperGenius/test/src/crdt/crdt_datastore_sync_health_test.cpp#FailureRecordRetainsReasonAndAttempts (both reasons retained per CID, attempts/reason/first_failure semantics)"
        status: pass
  - id: D2
    description: "A root given up after MAX_FAILED_ROOT_RETRIES lands in the explicit GIVEN_UP terminal state with a monotonic counter, distinguishable from still-retrying; an unrelated CID's failure leaves it untouched (OBS-02/SC#5)"
    requirement: OBS-02
    verification:
      - kind: unit
        ref: "SuperGenius/test/src/crdt/crdt_datastore_sync_health_test.cpp#GiveUpSetsTerminalStateAndCounter"
        status: pass
  - id: D3
    description: "The periodic WARN rollup fires exactly once per 60 s interval under the injected clock (never per 500 ms tick) and doubles as the stats-eviction cadence - the idle-past-horizon entry is swept by the rollup's SweepStaleStats (OBS-01/SC#5, D-06)"
    requirement: OBS-01
    verification:
      - kind: unit
        ref: "SuperGenius/test/src/crdt/crdt_datastore_sync_health_test.cpp#RollupEmitsOnCadence"
        status: pass
      - kind: source
        ref: "SuperGenius/src/crdt/impl/crdt_datastore.cpp:136 - the 'CRDT sync health rollup #' WARN format string (job counts, skip counters, failure-record and peer-stats summaries)"
        status: pass
  - id: D4
    description: "Health reads are pure: fresh state reads all-zero/empty; repeated GetSyncHealth calls leave every blacklist field byte-identical on an entry driven EXPIRED so the IsOnBlackList observer effect would be observable (SC#5/P13)"
    requirement: OBS-02
    verification:
      - kind: unit
        ref: "SuperGenius/test/src/crdt/crdt_datastore_sync_health_test.cpp#GetSyncHealthPureSnapshot"
        status: pass
  - id: D5
    description: "In-flight-blocked failures carry their own job-level reason and counter alongside no-route and all-peers-exhausted, and never connection-blacklist the target peer (D-03 - accounting, never blame)"
    requirement: OBS-02
    verification:
      - kind: unit
        ref: "SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp#InFlightBlockedSurfacesInJobAccounting (counter snapshot, no blame)"
        status: pass
      - kind: unit
        ref: "SuperGenius/test/src/crdt/crdt_datastore_sync_health_test.cpp#InFlightBlockedSurfacesInJobAccounting (datastore reason capture + health counter + zero blacklist)"
        status: pass
  - id: D6
    description: "The worker-loop rollup change does not disturb the erase fleet or the CustomDagSyncer-backed datastore fixtures (the null-cast skip is behavior-neutral)"
    verification:
      - kind: integration
        ref: "ctest --test-dir SuperGenius/build/Windows/Debug -C Debug -R 'crdt_test|globaldb_integration_test' -> 100% (37.58 s / 88.03 s)"
        status: pass
      - kind: unit
        ref: "full graphsync_dagsyncer_test fixture after Task 2: 22/22 passed (31.2 s)"
        status: pass
    human_judgment: false

duration: 20min
completed: 2026-12-14
status: complete
---

# Phase 01 Plan 03: Job-Level Observability Summary

**Distinct retained failure reasons (ROUTE_NOT_FOUND vs ALL_ROUTES_EXHAUSTED vs IN_FLIGHT_BLOCKED) with five session-aggregate skip counters, an explicit GIVEN_UP terminal with a monotonic counter, a pure aggregate sync-health snapshot, and a 60 s WARN rollup riding the worker tick through the injected clock (doubling as the stats-eviction sweep) — 2 new dagsyncer tests + the 5-test datastore sync-health suite green, full graphsync fixture 22/22, ctest regression 100%.**

## Performance

- **Duration:** ~20 min (started 2026-12-14T14:45:20Z)
- **Tasks:** 2/2 (both TDD RED→GREEN)
- **Files modified:** 7 (exactly the plan's list: 4 production, 1 new test file, 2 test registration/extension)
- **Commits:** 4 in SuperGenius on `dev_prioritizeroute` (measured `git rev-list --count 623d492a1..HEAD`); the SUMMARY metadata commit lands separately at the root repo

## Accomplishments

- **Task 1 (dagsyncer):** `Error::ALL_ROUTES_EXHAUSTED` (trailing append + category case + Doxygen distinguishing it from ROUTE_NOT_FOUND's no-entry terminal); the getNode terminal after a non-empty route walk now returns it, while GetRouteKeys' zero-entry failure is intercepted explicitly (own log line + `no_route` counter) so the two terminals stay distinct at job level. `SkipReasonCounters` grew to five classes (`no_route`, `skipped_blacklist`, `skipped_cid_suppression`, `budget_exhausted` beside plan 01's `in_flight_blocked`), stored as relaxed mutable atomics — the single DAG worker is the sole writer, `GetSkipCounters` snapshots never block. `GetSteadyClockNow` exposes the injected clock as the single time authority. Each skip decision folds into its class counter at the moment of decision; the wait-loop branches are otherwise untouched (the budget branch keeps its ROUTE_NOT_FOUND error, counter-fold only).
- **Task 2 (datastore):** `MarkJobFailedLocked` writes the `FailureRecord` under the existing `dagWorkerMutex_` (attempts incremented, `last_failure` updated, `first_failure` preserved on first write, error overwritten with the latest non-empty reason); the three `HandleRootCIDBlock` call sites pass their failure's `.error()`. The give-up branch sets `JobStatus::GIVEN_UP` plus the monotonic give-up counter. `GetSyncHealth` aggregates job-state counts and failure records under the lock and pulls skip counters / per-peer stats through the typed `dynamic_pointer_cast<GraphsyncDAGSyncer>` null-guarded cast (null cast = zeroed defaults, never an error). The worker loop gained the rollup gate: one WARN-level aggregate line per `kSyncHealthRollupInterval` (60 s, production value) gated on `GetSteadyClockNow`, calling `SweepStaleStats` first so the rollup doubles as the D-06 eviction cadence — no dedicated timer, no new mutex, no proto change.
- **The observability deficit SC#5 named is closed:** the 3,584-per-CID no-route lines vs ~6 visible job failures gap now has a queryable surface — per-CID retained reasons, per-class counters, per-peer stats, and the aggregate rollup, all readable through one pure snapshot.

## Task Commits (all in SuperGenius on `dev_prioritizeroute`)

1. **Task 1 RED: two distinct-terminal tests** — `ab589c584` (test) — compile-level RED (`Error::ALL_ROUTES_EXHAUSTED` / `GetSkipCounters` / the new counter fields do not exist; the plan 01-02 Task 1 precedent), with the four plan-01 call sites renamed to the plan-mandated `GetSkipCounters`
2. **Task 1 GREEN: distinct terminals + five counters + clock authority** — `69f1459c7` (feat) — 2/2 new tests green (25/28 ms), full fixture 22/22
3. **Task 2 RED: the sync-health suite + minimal API** — `85669519a` (test) — failing-assertion set per the plan's RED preference: the suite compiles against the minimal API surface (types, declarations, stub bodies, ctor seed) and fails at runtime 4/5 (the 10 s record-waits time out, the give-up status misses, the rollup never fires); `GetSyncHealthPureSnapshot` passes as the fresh-state pin (the plan 01-02 regression-pin precedent)
4. **Task 2 GREEN: reason capture + GIVEN_UP + health snapshot + WARN rollup** — `ac199048f` (feat) — 5/5 sync-health tests green (6.5 s), ctest regression 100%, graphsync fixture re-verified 22/22

## Verification Evidence

- Build: `cmake --build ... --target graphsync_dagsyncer_test` clean at Task 1 GREEN (only pre-existing LNK4099 PDB warnings); `crdt_test` builds clean at both RED and GREEN (only pre-existing PP_CAT macro-redefinition warnings); `globaldb_integration_test` and `graphsync_dagsyncer_test` rebuilt clean against the Task 2 changes.
- Task 1 verify filter: **2/2 passed** (`NoRouteDistinctFromAllRoutesExhausted` 25 ms, `InFlightBlockedSurfacesInJobAccounting` 28 ms) — the filter matches exactly 2 tests.
- Task 2 RED run: **4/5 failed** (43.3 s — the record-wait timeouts at 10 s each) with `GetSyncHealthPureSnapshot` passing as the compile-once pin.
- Task 2 verify filter: **5/5 passed** (`CrdtDatastoreSyncHealthTest.*`, 6.5 s).
- Full graphsync fixture: **22/22 passed** (31.0 s at Task 1 GREEN; re-run 22/22 at 31.2 s after the Task 2 datastore changes) — the 10 plan-01 tests (incl. the documented 20.5 s zombie budget) + 10 plan-02 tests + the 2 new plan-03 tests.
- Regression: `ctest -R "crdt_test|globaldb_integration_test"` — **100% tests passed, 0 failed out of 2** (crdt_test 37.58 s including the new suite; globaldb_integration_test 88.03 s) — the worker-loop rollup gate and the MarkJobFailed signature change leave the CustomDagSyncer-backed fixtures and the erase fleet untouched (the null-cast skip is behavior-neutral).
- Constraint checks on the plan diff (`623d492a1..HEAD`): no `.proto` file and no new `std::mutex` member in crdt_datastore.hpp (grep over the diff: 0 matches); the `SeedNextExternalRoot` region (crdt_datastore.cpp:187-210 pre-change) untouched (the GREEN hunk map touches only the worker loop, MarkJobFailedLocked, the give-up branch, and GetSyncHealth); `kSyncHealthRollupInterval` stays at its production 60 s value (tests use the ManualClock); the WARN rollup format string is present at crdt_datastore.cpp:136; the diff touches exactly the 7 planned files; no deletions; no path under `thirdparty/`; pre-existing dirt in both repos left untouched (SGProcessingManager/docs/test-data in SuperGenius, submodule pointers + untracked files at root); no submodule pointer staged.

## Files Modified

- `SuperGenius/src/crdt/graphsync_dagsyncer.hpp` — `Error::ALL_ROUTES_EXHAUSTED`, the five-field `SkipReasonCounters`, `GetSkipCounters` (renamed from `GetSkipReasonCounters`) + `GetSteadyClockNow` declarations, the five relaxed-atomic storage members replacing the mutex-guarded struct, the five counter leaf-helper declarations
- `SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp` — the category case, the explicit no-route interception (own log line + counter), the skip folds at the blacklist/CID-suppression/budget decision points, the ALL_ROUTES_EXHAUSTED loop terminal, the atomic leaf helpers, `GetSkipCounters`/`GetSteadyClockNow` bodies
- `SuperGenius/src/crdt/crdt_datastore.hpp` — `JobStatus::GIVEN_UP`, public `FailureRecord`/`SyncHealth` types, `GetSyncHealth` declaration with the purity Doxygen, the `graphsync_dagsyncer.hpp` include (SyncHealth's member types), `failure_records_` beside `pending_jobs_`, `kSyncHealthRollupInterval`/`last_rollup_`/`rollup_count_`/`given_up_count_`, the reason parameter on `MarkJobFailed`/`MarkJobFailedLocked`
- `SuperGenius/src/crdt/impl/crdt_datastore.cpp` — the ctor `last_rollup_` seed through the typed cast, the FailureRecord write, the GIVEN_UP give-up branch, the real `GetSyncHealth`, the worker-loop rollup gate (sweep → WARN line → gate update)
- `SuperGenius/test/src/crdt/crdt_datastore_sync_health_test.cpp` — the `CrdtDatastoreSyncHealthTest` fixture (rocksdb + GraphsyncDAGSyncer over FakeGraphsync/ManualClock/GossipPubSub + mirror-broadcaster pair) and the five tests
- `SuperGenius/test/src/crdt/CMakeLists.txt` — the test file + `../graphsync/fake_graphsync.cpp` added to the `crdt_test` target (per-target double)
- `SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp` — the two Task 1 tests, the accessor rename at the four plan-01 call sites, the 01-03 header-comment line

## Decisions Made

See `key-decisions` in the frontmatter; the load-bearing ones:

- **The plan's "all-routes-exhausted counter" phrase is satisfied by the distinct error value, not a sixth counter.** The plan's normative lists (action block, artifacts, acceptance criteria "all five counters", SyncHealth's "the five skip-reason counters") fix the counter set at five; must_haves pins the actual requirement as "ROUTE_NOT_FOUND versus ALL_ROUTES_EXHAUSTED ... both retained in job accounting and queryable" — the retention is the `FailureRecord.error` per CID, which `FailureRecordRetainsReasonAndAttempts` proves carries the ALL_ROUTES_EXHAUSTED category string. The test's "two counter deltas are independent" is the no_route vs skipped_blacklist independence across the two parts.
- **Task 2's RED is a failing-assertion set, not a compile failure** (the plan's stated preference): the test file lands together with the minimal API surface — types, declarations, a stub all-zero `GetSyncHealth`, the behavior-preserving reason-parameter threading, and the inert ctor seed — so the suite compiles and 4/5 tests fail at runtime. The stub's `(void)reason` marker was removed by the GREEN commit that wrote the record.
- **No new test friendship was needed.** Every datastore-side assertion reads through public surface (`GetSyncHealth`, `GetJobStatus`, `GetBlacklistSnapshot`, `ScheduleFailedRootRetryForTest`), and the "routes removed" step of the reason-retention test drives `addNode` (the production `EraseRoute` site) + `removeNode` — the plan's own `<files>` list stayed exact, unlike plan 01-02's one-line friendship deviation.

## Deviations from Plan

None requiring user decisions — the plan executed as written. Three interpretation choices worth surfacing (all consistent with the plan's normative text, documented above):

1. **`GetSkipReasonCounters` renamed to `GetSkipCounters`** instead of adding a second accessor — the plan names `GetSkipCounters` in its artifacts, acceptance criteria, and Task 2 references; a duplicate accessor returning identical data would be dead code. The four existing test call sites were updated within Task 1's own file list.
2. **`FailureRecord`/`SyncHealth` are public nested types** (beside `JobStatus`, which is also public) while the `failure_records_` member sits beside `pending_jobs_` with its guarded-by comment — the plan's "declared beside pending_jobs_, following the FailedRootRetry declaration style" reads naturally as the member placement, since a public `GetSyncHealth` returning `SyncHealth` requires the types to be nameable by callers.
3. **The mid-processing failure path (`HandleJobProcessingFailure`'s `MarkJobFailedLocked` call site) uses the reason default `{}`** and the record write keeps the previously captured reason when the passed one is empty — the plan only specified the three `HandleRootCIDBlock` sites' reasons; clobbering a real fetch reason with an empty error code for a mid-processing failure would lose accounting.

## Known Stubs

None.

## Self-Check: PASSED

- Created files exist: `SuperGenius/test/src/crdt/crdt_datastore_sync_health_test.cpp` FOUND.
- Commits exist in SuperGenius on `dev_prioritizeroute`: `ab589c584`, `69f1459c7`, `85669519a`, `ac199048f` — all FOUND in `git log`.
- All 7 planned files modified, exactly as the plan's `<files>` blocks list.
