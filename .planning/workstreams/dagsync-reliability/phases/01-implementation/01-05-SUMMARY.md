---
phase: 01-implementation
plan: 05
subsystem: crdt
tags: [crdt, graphsync, dagsync, gap-closure, single-admission-gate, attribution, child-routes, snapshot-sort, stable-sort, strict-weak-ordering, gtest, fake-double, counting-clock]

# Dependency graph
requires:
  - Per-CID serving-peer attribution + the BlockReceivedCallback credit path + SteadyClockFn/ManualClock/FakeGraphsync seam (plan 01-01)
  - ReliabilityScore decay semantics + the advisory route ordering + the blacklist/backoff ladder + BlacklistBackoffGuard (plan 01-02)
  - The skip-reason counters + the pure snapshot accessors (plan 01-03)
  - The exactly-once two-sided credit gate (callback post-credit teardown + loop-side block-in-hand) from the 01-04 fleet-found fix
provides:
  - The single admission gate: BlockReceivedCallback's credit section carries NO IsOnBlackList re-check - the armed attribution entry IS the admission proof (armed on the worker only after the peer-selection gate passed), so every armed + registry-resolvable delivery completes the FULL success transition (RecordSuccessfulConnection, ClearCIDFailure, RecordPeerServed, child AddRoute loop, generation-matched post-credit teardown), including deliveries inside a re-armed retry window and late zombie deliveries (CR-01 closed)
  - The snapshot-then-sort route ordering: ONE GetPeerStatsSnapshot() copy + ONE steady_now_() read, per-candidate scores computed lock-free from the snapshot through a file-local helper, stable_sort over retained (PeerKey, score) pairs with a pure value comparator - std::stable_sort's strict-weak-ordering precondition restored (CR-04 closed)
  - The decayedReliabilityScore / decayedScoreFromSnapshot file-local helpers (score semantics single-sourced between ReliabilityScore and the sort)
  - The two RED->GREEN regression tests: RecoveryRetryDeliveryCreditsChildRoutes (recovery-path full credit + child routes, zero sleep_for) and OrderingSortConsumesSingleSnapshot (counting-clock section + concurrent-mutation section + deterministic re-run)
  - Fixture friendship accessors: routeKeysFor (GetRouteKeys), counting-clock install/reinstall/reset/read (steady_now_), hammerServe (RecordPeerServed), peerKeyFor (FindPeerKey)
  - Removal of the two pre-delivery 150 ms work-around sleeps (the admission-pacing pair stays)
affects: [dagsync-reliability, milestone-verification, 01-REVIEW-DISPOSITION, 02-plus-phases]

actuals:
  tokens: 11956   # chars/4 over the realized SuperGenius diff (47,825 chars; 626 insertions / 108 deletions across 2 files)
  tasks: 2
  commits: 4      # MEASURED: git rev-list --count 3beb0a5ce..HEAD

plan_head_before: 3beb0a5ce897c493a0a5b493efd81c053ca141ef
plan_head_after: 017a27d421312d95b156bad8468f3c39311d33b3

tech-stack:
  added: []          # zero new packages - in-repo C++ against vendored pins
  patterns:
    - Single-admission credit chain: the blacklist gate runs ONCE (worker, peer selection, renewing expiry); the attribution entry is the admission proof the io callback consumes; the blacklist's role is dial admission, never post-hoc credit denial
    - Counting-clock instrument: a fixture friendship accessor reassigns the private SteadyClockFn member with a wrapper delegating to the ManualClock while counting invocations - the injected clock's read count becomes an assertable property of one getNode
    - Snapshot-then-sort: build (PeerKey, score) pairs from ONE consistent snapshot (single map copy + single clock read), then sort retained values with a capture-less comparator - the generic fix shape for any stable_sort whose comparator would re-read mutable state

key-files:
  created: []
  modified:
    - SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp
    - SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp

key-decisions:
  - "The armed attribution entry is the admission proof, not the blacklist state at delivery time: entries are armed on the worker thread AFTER the peer-selection admission gate passes and the vendored one-in-flight-per-CID guard makes the delivered block the answer to that admitted request - so removing the callback-side re-check cannot re-open credit farming (the unsolicited rule and the unresolvable-arming-peer degradation are untouched, T-01-01's defense)"
  - "The pre-delivery 150 ms sleeps in LadderEscalationEverConnected and ZombieLateDeliveryCreditsArmingPeer existed ONLY to route around the removed callback gate (let the renewed window expire so the second gate passed); the admission-pacing pair (:952/:1102 after the edit) STAYS because the single admission gate still renews on expiry and those sleeps stage it"
  - "The decay helper takes the horizon and decay floor as parameters because kStatsIdleHorizon/kStatsDecayFloor are private class constants an anonymous-namespace free function cannot read; every caller (ReliabilityScore, the sort block) passes the same class constants it reads, so the values stay single-sourced (deviation documented below)"
  - "The counting-clock section is the deterministic RED instrument (pre-fix clock reads: 9 observed, >= 2 x (5-1) predicted); the concurrent-mutation section is the semantic guard (valid order under a RecordPeerServed hammer); the no-mutation re-run stages FRESH peers and a FRESH target CID because reused state carries the hammer-mutated score (B would sort first) and the 4 s CID_FAILURE_SUPPRESSION window"
  - "STATE.md lesson retirement: the Phase-1 lesson 'Sole-route unfetchability guard asserts dial_failures==1 but not blocks_served: the fetch succeeding is the guard point; asserting blocks_served would couple the test to io-credit gate behavior' (dagsync-reliability STATE.md, Decisions line) RETIRES with the CR-01 fix - the io-credit gate no longer exists, so blocks_served assertions no longer couple to any gate behavior (RecoveryRetryDeliveryCreditsChildRoutes asserts blocks_served == 1 exactly). The sibling seeding lesson 'the io-thread credit site gates on IsOnBlackList but the loop-side path does not' is likewise superseded - seedFailureThenServeOnSamePeer's comments now document the callback-credits-and-tears-down reality with net behavior identical (blocks_served == 1 either way, dial_failures/dial_attempts unchanged)"
  - "Both RED commits were verified RED before their production changes landed: Task 1's RED failed exactly on the child-route assertion while the counter assertions passed (the loop-side recovery signature the gap predicted); Task 2's RED failed on the clock-invocation count (9 vs 1)"

patterns-established:
  - "Admission/credit separation: admission (whether to DIAL) lives on the worker at peer selection; attribution (who gets CREDIT) lives on the io callback keyed by the armed entry - the two structures evolve independently (the D-04 add-alongside discipline)"
  - "Consistent-snapshot sort prelude: one map copy + one clock read + lock-free score build + pure-value comparator - the shape any sorted view over mutable concurrent state should take"
  - "Deadline-bounded background threads in tests: the fetcher retry loop and the mutation hammer both carry their own 10 s steady-clock deadlines so an ASSERT failure mid-scenario still joins cleanly through ThreadJoinGuard (a spin loop that never exits would hang the guard's join)"

requirements-completed: [VEND-01, ATTR-01, ATTR-03, REL-02]

coverage:
  - id: D1
    description: "A block delivered for a CID whose request was admitted by the peer-selection blacklist gate completes the FULL success transition without a second admission check - credit, CID-failure clear, serve count, child routes, generation-matched teardown - even when the delivery lands inside the re-armed backoff window of the retry admission, with zero sleep_for in the scenario"
    requirement: VEND-01
    verification:
      - kind: unit
        ref: "SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp#RecoveryRetryDeliveryCreditsChildRoutes"
        status: pass
    human_judgment: false
  - id: D2
    description: "Recovery-path child routes: every link CID of the recovered parent gains the serving peer in its route list and a subsequent link fetch targets that peer (the loop-side COMPLETED recovery has no child AddRoute - the callback is the sole full-transition site)"
    requirement: ATTR-03
    verification:
      - kind: unit
        ref: "SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp#RecoveryRetryDeliveryCreditsChildRoutes"
        status: pass
    human_judgment: false
  - id: D3
    description: "The renewed admission and the recovered credit coexist without either structure writing the other: blacklist failures == 0 / ever_connected true alongside blocks_served == 1 exactly and dial_attempts == 1 (only the admitting attempt dialed)"
    requirement: ATTR-01
    verification:
      - kind: unit
        ref: "SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp#RecoveryRetryDeliveryCreditsChildRoutes"
        status: pass
    human_judgment: false
  - id: D4
    description: "Route candidates are ordered by a comparator that satisfies std::stable_sort's strict-weak-ordering precondition - the sort consumes exactly ONE consistent snapshot (one GetPeerStatsSnapshot copy plus one injected-clock read, asserted by counting-clock instrumentation), stable_sorts retained (PeerKey, score) pairs with a pure value comparator, equal scores keeping arrival order, and produces a valid order under concurrent stats mutation"
    requirement: REL-02
    verification:
      - kind: unit
        ref: "SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp#OrderingSortConsumesSingleSnapshot"
        status: pass
      - kind: unit
        ref: "SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp#OrderingPrefersProvenPeer (regression, unchanged-green)"
        status: pass
      - kind: unit
        ref: "SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp#UnknownPeerRanksBetweenBadAndGood (regression, unchanged-green)"
        status: pass
    human_judgment: false
  - id: D5
    description: "The pre-delivery 150 ms work-around sleeps are removed from LadderEscalationEverConnected and ZombieLateDeliveryCreditsArmingPeer (the admission-pacing pair remains); both tests stay green - the work-around is retired, not the pacing"
    requirement: ATTR-01
    verification:
      - kind: unit
        ref: "SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp#LadderEscalationEverConnected + #ZombieLateDeliveryCreditsArmingPeer (both green post-removal; grep: exactly two 150 ms sleep_for sites remain, the admission-pacing ones)"
        status: pass
    human_judgment: false
  - id: D6
    description: "The 30 existing phase-01 tests stay green after both fixes: full GraphsyncDAGSyncerTest fixture 24/24 (22 prior + 2 new, including the documented 20.5 s zombie budget) plus the ctest crdt_test|globaldb_integration_test regression at 100%"
    requirement: REL-02
    verification:
      - kind: unit
        ref: "graphsync_dagsyncer_test.exe full-fixture run: 24/24 PASSED (33.7 s)"
        status: pass
      - kind: integration
        ref: "ctest -R 'crdt_test|globaldb_integration_test' -C Debug: 2/2 Passed (crdt_test 37.4 s, globaldb_integration_test 95.3 s)"
        status: pass
    human_judgment: false

duration: 24min
completed: 2026-12-14
status: complete
---

# Phase 01 Plan 05: Gap Closure (CR-01 + CR-04) Summary

**Single admission gate and one-snapshot route ordering: an admitted request's delivery now performs the full success transition with child routes (no work-around sleeps), and the route sort consumes one consistent stats snapshot - closing 01-VERIFICATION's CR-01 and CR-04 on an otherwise-delivered phase.**

## Performance

- **Duration:** 24 min (1463 s; includes two ctest regression runs at ~135 s each and two full-fixture runs)
- **Started:** 2026-12-14T18:22:24Z
- **Completed:** 2026-12-14T18:46:47Z
- **Tasks:** 2/2 (both TDD, RED committed before each production change)
- **Files modified:** 2

## Accomplishments

- **CR-01 closed:** BlockReceivedCallback's second `IsOnBlackList` gate (the debug-only branch carrying the false "I don't think it should ever land here" comment) is deleted; the armed attribution entry is the admission proof, so deliveries inside a re-armed backoff window and late zombie deliveries complete the FULL success transition - the standard recovery path (first successful retry of a once-failed peer) keeps its serve credit, cleared failures, ever_connected, AND its child routes, exactly-once (blocks_served == 1 via the callback-then-teardown / loop-side-miss pairing).
- **CR-04 closed:** the getNode route sort consumes ONE consistent snapshot (a single `GetPeerStatsSnapshot()` copy plus a single `steady_now_()` read); scores are computed lock-free from the snapshot through a file-local helper and `stable_sort` runs over retained `(PeerKey, score)` pairs with a capture-less pure-value comparator - `std::stable_sort`'s strict-weak-ordering precondition restored, previously violated per-comparison by re-reading the mutable stats table and the injected clock (live-measured: 9 clock reads for one five-candidate sort pre-fix; exactly 1 post-fix).
- **The work-around sleeps are retired:** the two pre-delivery 150 ms `sleep_for` sites in `LadderEscalationEverConnected` and `ZombieLateDeliveryCreditsArmingPeer` are gone (both tests stay green); the two admission-pacing 150 ms sites remain (they stage the surviving single admission gate). `seedFailureThenServeOnSamePeer`'s docstring and step-3/4 comments now document the post-fix credit path - no stale io-gate references remain in the test file.
- **Zero regression:** the full GraphsyncDAGSyncerTest fixture passes 24/24 (22 prior + 2 new), the ordering/stats subset 7/7, and the ctest `crdt_test|globaldb_integration_test` regression passes 100%.

## Task Commits

Each task was committed atomically (TDD: RED test first, then the GREEN production change):

1. **Task 1: CR-01 single admission gate, full recovery-path credit and child routes**
   - `fff844844` (test): RecoveryRetryDeliveryCreditsChildRoutes RED - counter assertions pass, link-route assertion fails (the loop-side recovery signature, precisely the gap's claim)
   - `c6ed150b5` (feat): the callback-side re-check removed + the two pre-delivery sleep removals + the comment refreshes
2. **Task 2: CR-04 one consistent snapshot for the route sort**
   - `d27213bb7` (test): OrderingSortConsumesSingleSnapshot RED - clock-invocation count 9 vs the asserted 1
   - `017a27d42` (feat): the snapshot-then-sort block + the decay-helper extraction

**Plan metadata:** SuperGenius HEAD `017a27d42` on `dev_prioritizeroute`; ROOT planning repo summary commit follows. Plan base: `3beb0a5ce` (prior-wave HEAD).

## Files Created/Modified

- `SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp` - the single-admission credit branch in BlockReceivedCallback (no IsOnBlackList re-check; full success transition unconditional for armed + registry-resolvable entries) and the snapshot-then-sort ordering block in getNode, plus the two anonymous-namespace helpers; ReliabilityScore delegates to the shared helper with its public signature, Doxygen, and exact-case semantics unchanged
- `SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp` - the two new regression tests, the two removed pre-delivery sleeps, the refreshed seedFailureThenServeOnSamePeer comments, and the fixture friendship accessors (routeKeysFor, counting-clock install/reinstall/reset/read, hammerServe, peerKeyFor, clock_invocations_)

`SuperGenius/src/crdt/graphsync_dagsyncer.hpp` is byte-unchanged (verified: empty diff over the plan span) - no new public symbol, no new member, no constant change, no interface edit.

## Decisions Made

- The attribution entry, not the delivery-time blacklist state, is the admission credential: arming happens on the worker thread after the peer-selection gate passes, and the vendored one-in-flight-per-CID guard makes the delivered block the answer to that admitted request. This keeps the T-01-01 unsolicited defense intact (lookup miss or unresolvable arming peer still stores without credit/routes/stats) while making the blacklist purely a dial-admission mechanism.
- The admission-pacing sleeps stay because the single admission gate still renews the backoff window on expiry (the release-and-retry accounting); only the sleeps that existed to bypass the REMOVED callback gate are deleted.
- The counting clock is installed AFTER seeding and reset around the measured getNode: the seeds' serve/dial-failure events legitimately read the clock, and the RS_TIMEOUT walk reads no clock anywhere else (no BlackListPeer, no RecordPeerDialFailure, budget/deadline paths use steady_clock::now() directly) - so "exactly 1" brackets precisely the sort's read.
- Section 2's re-run stages fresh peers and a fresh target CID: reused state would carry the hammer-mutated B (score 1.0, would sort first) and the 4 s CID_FAILURE_SUPPRESSION window the RS_TIMEOUT walk failures armed.
- The mutation hammer is paced at 1 ms (log-volume bound; hundreds of serve events still land inside the ~300 ms walk) and both background threads (the Task-1 fetcher retry loop and the Task-2 hammer) are deadline-bounded at 10 s so an ASSERT failure mid-scenario still joins cleanly through ThreadJoinGuard.

## Deviations from Plan

### Auto-fixed Issues (shape-level, no behavior change)

**1. [Rule 2 - Missing critical plumbing] Decay-helper parameter list**
- **Found during:** Task 2 (GREEN implementation)
- **Issue:** The plan specifies the file-local decay helper as "taking a const boost::optional<PeerReliabilityStats> entry reference and a fixed std::chrono::steady_clock::time_point now"; but `kStatsIdleHorizon` and `kStatsDecayFloor` are PRIVATE class constants, unreadable from an anonymous-namespace free function (which is not a friend) - the two-argument form cannot compile.
- **Fix:** The helper (and its snapshot-map wrapper) take `horizon` and `decay_floor` as two additional parameters; every caller (ReliabilityScore, the sort block) passes the same class constants it reads, so the values remain single-sourced and the "file-local, no linkage-visible names" constraint (the artifacts section) is honored. Arithmetic is byte-equivalent to the extracted body.
- **Files modified:** SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp
- **Commit:** 017a27d42

**2. [Rule 1 - Robustness] Deadline-bounded background loops**
- **Found during:** Task 1/Task 2 test design
- **Issue:** The plan's fetcher retry loop ("loops getNode... bounded by the main thread's waitUntil") and mutation hammer ("in a loop... join the hammer before asserting") spin without their own bounds; an ASSERT failure mid-scenario would leave ThreadJoinGuard joining a thread that never exits - a test hang, not a failure.
- **Fix:** Both loops carry their own 10 s steady-clock deadlines (the hammer additionally paced at 1 ms to bound its debug-log volume). Happy-path behavior is unchanged (the fetcher exits on success in ~0.5 s; the hammer exits on its stop flag the moment the walk completes).
- **Files modified:** SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp
- **Commits:** fff844844, d27213bb7

**3. [Rule 2 - Stale-documentation completion] seedFailureThenServeOnSamePeer docstring refresh**
- **Found during:** Task 1 (GREEN)
- **Issue:** The plan mandates refreshing the helper's step-3/step-4 comments (:373-383) but its @brief docstring also documents the removed io-gate ("completes via the loop-side credit path... that path has no blacklist gate") - the acceptance criterion "no stale io-gate references remain in the test file" would fail with the docstring left as-is.
- **Fix:** The docstring was rewritten alongside the numbered comments to the post-fix reality (the io-thread callback credits and tears down; the COMPLETED branch's armed-lookup miss keeps blocks_served == 1). Net behavior identical - no assertion changes, per the plan.
- **Files modified:** SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp
- **Commit:** c6ed150b5

## STATE.md Lesson Retirement (required recording)

The Phase-1 lesson in `dagsync-reliability/STATE.md` (Decisions):

> "Sole-route unfetchability guard asserts dial_failures==1 but not blocks_served: the fetch succeeding is the guard point; asserting blocks_served would couple the test to io-credit gate behavior"

**RETIRES with the CR-01 fix** - the io-credit gate no longer exists, so a blocks_served assertion no longer couples a test to any gate behavior. RecoveryRetryDeliveryCreditsChildRoutes asserts `blocks_served == 1` exactly on precisely the scenario (delivery inside a renewed window) the old lesson warned about. The sibling Phase-1 seeding lesson ("the io-thread credit site gates on IsOnBlackList but the loop-side path does not") is likewise superseded - both credit sites now share the callback's unconditional form for armed entries, with net-identical observable counters. The orchestrator owns the STATE.md edit; this SUMMARY records the retirement.

## Verification Evidence

| Verify block | Command | Result |
|---|---|---|
| Task 1 build | `cmake --build ... --target graphsync_dagsyncer_test --config Debug` | PASS (exe produced; only pre-existing LNK4099 PDB warnings) |
| Task 1 regression | `--gtest_filter=...RecoveryRetryDeliveryCreditsChildRoutes` | GREEN (509 ms; zero sleep_for in the body) |
| Task 1 edited tests | `--gtest_filter=...LadderEscalationEverConnected:...ZombieLateDeliveryCreditsArmingPeer` | GREEN x2 (417 ms / 20437 ms - the documented 20.5 s zombie budget) |
| Task 1 full fixture | full exe | 23/23 PASSED (31.8 s) |
| Task 1 ctest | `-R "crdt_test\|globaldb_integration_test"` | 100% (crdt_test 40.8 s, globaldb_integration_test 95.8 s) |
| Task 2 build | same target | PASS |
| Task 2 regression | `--gtest_filter=...OrderingSortConsumesSingleSnapshot` | GREEN (2534 ms; clock count exactly 1) |
| Task 2 subset | `--gtest_filter=Ordering*:UnknownPeerRanksBetweenBadAndGood:NoHistoryPeerRanksNeutralMid:StatsDecayMonotonicUnderManualClock:SoleRouteBlacklistedPeerStillFetchable:TimingInvariantsHold` | 7/7 PASSED |
| Task 2 full fixture | full exe | 24/24 PASSED (33.7 s) |
| Task 2 ctest | same regex | 100% (crdt_test 37.4 s, globaldb_integration_test 95.3 s) |

RED evidence (both commits): Task 1 RED failed on "link CID has no route - child AddRoute was skipped on the recovery path" while the dial_attempts/blocks_served/blacklist assertions passed; Task 2 RED failed on the clock-invocation count (9 vs 1, "the route sort re-read the injected clock").

Source-shape checks: no `IsOnBlackList` call remains in the callback credit section (the only diff mention is the rationale comment); exactly one `std::stable_sort` in the file, located between GetRouteKeys and the fetch-deadline construction, comparator capture-less; one `GetPeerStatsSnapshot()` + one `steady_now_()` in the sort block; no new mutex member, no new map member (the scored-pair vector is a local); the hpp and all production constants are byte-unchanged; no thirdparty/ path in the diff (git status shows only the plan's two files plus the pre-existing dirt).

## Threat Model Coverage

- **T-01-13 (Elevation of Privilege, mitigate, high):** the admission-gate move did NOT re-open connection-credit farming - the attribution-map hit remains the SOLE credit authority (armed post-admission; one-in-flight guard pins the block to the request); the unsolicited rule and unresolvable-arming-peer degradation are untouched (UnsolicitedBlockStoredWithoutCredit green in the full-fixture run); the exactly-once bound is pinned by blocks_served == 1 in RecoveryRetryDeliveryCreditsChildRoutes. The WR-04 setup-error residual remains owned by WR-04, not this plan.
- **T-01-14 (Tampering, mitigate, medium):** the strict-weak-ordering violation is closed by construction - one map copy under peer_stats_mutex_, one injected-clock read, lock-free score build, pure value comparator (no callbacks, no clock under the lock; one-map-one-mutex discipline intact). Pinned by OrderingSortConsumesSingleSnapshot.

## Known Stubs

None - no placeholder, TODO, or unwired path was introduced; both regression tests assert live behavior end-to-end.

## Notes for the Verifier

- 01-VERIFICATION.md gap 1 (CR-01) and gap 4 (CR-04) `missing:` blocks are fully satisfied; CR-02/CR-03 (the datastore-side criticals) are out of this plan's scope and remain open.
- The zombie-budget test (20.5 s) remains the fixture's dominant runtime; the two new tests add ~0.5 s and ~2.5 s respectively.
- Pre-existing repo dirt (SGProcessingManager pointer, docs/, test-data/ untracked in SuperGenius; submodule pointers and untracked logs in the ROOT repo) was left untouched; only the plan's two files were committed.

## Self-Check: PASSED

- 01-05-SUMMARY.md exists on disk (ROOT repo, .planning/workstreams/dagsync-reliability/phases/01-implementation/)
- All four task commits exist on SuperGenius dev_prioritizeroute: fff844844 (test, CR-01 RED), c6ed150b5 (feat, CR-01 GREEN), d27213bb7 (test, CR-04 RED), 017a27d42 (feat, CR-04 GREEN)
