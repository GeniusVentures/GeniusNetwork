---
phase: 02-testing-integration-hardening
plan: "02"
workstream: dagsync-reliability
subsystem: testing
tags: [graphsync, dag-sync, ground-truth, counters, sync-health]
requires:
  - phase: 01-implementation
    provides: "the counter surfaces under test (GetPeerStatsSnapshot, GetBlacklistSnapshot, GetSkipCounters, GetSyncHealth) and the failure-reason taxonomy"
  - phase: 02-testing-integration-hardening
    plan: "01"
    provides: "injected-steady-clock blacklist/CID-failure expiry and the margin-sleep-free fake-seam suites the ground-truth scenarios build on"
provides:
  - "Unit-layer ground-truth validation: scripted fake-seam counts asserted == on every counter surface (GraphsyncDAGSyncerTest.GroundTruthScenarioExactCounts; suite now 25 tests)"
  - "Job-level ground-truth validation: the whole SyncHealth struct asserted field-by-field == on one scenario covering the D-16 failure-reason taxonomy (CrdtDatastoreSyncHealthTest.SyncHealthGroundTruthExactCounts; suite now 8 tests)"
  - "Fleet-layer exact counts: FailoverCreditRealSwarm has zero GE bounds in its per-peer counter block; ChildRoutesRealSwarm tightened with the same lever analysis; EndToEndConvergenceBoundedDials's documented 2..4 band untouched"
  - "Refreshed D-19 port-gate sweep evidence over the post-02-02 tree (193 files, matches: 0)"
affects: [02-04]
actuals:
  tokens: 13271    # chars/4 over the realized diff: SuperGenius 3-commit diff + root evidence diff (35,764 chars) + this SUMMARY (17,318 chars)
  tasks: 3
  commits: 5       # SuperGenius 2e0c125bb (Task 1) + db73c9c75 (Task 2) + 0f10b0891 (Task 3 fleet) + root 47a8641 (Task 3 evidence) + root SUMMARY commit
tech-stack:
  added: []
  patterns:
    - "Ground-truth test shape: derive every expected counter from the scripted mechanics (one requestLog entry per dial, one credit per armed deliverBlock, one skip per terminal class), assert == with a << rationale message naming the scripted event, and read only through the pure snapshot accessors"
    - "Ladder-attempt counting: the give-up terminal is derived in LADDER attempts (1 real MarkJobFailed-scheduled attempt + N ScheduleFailedRootRetryForTest seam calls); the seam never touches failure records, so a seam-driven give-up leaves the record's attempts and reason exactly as the one real failure wrote them"
key-files:
  created: []      # no new files, no new fixtures, no CMake changes (D-16: extend, do not build)
  modified:
    - SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp
    - SuperGenius/test/src/crdt/crdt_datastore_sync_health_test.cpp
    - SuperGenius/test/src/crdt/globaldb_reliability_test.cpp
    - .planning/workstreams/dagsync-reliability/phases/02-testing-integration-hardening/evidence/port-gate-sweep.txt
key-decisions:
  - "backoff_attempts == 0 is the measured ground truth, asserted with the full derivation in the << message: AddToBlackList's emplace constructs the entry with failures = 1 while the BlacklistEntry constructor initializes backoff_attempts = 0, and the ONLY increment site is IsOnBlackList's timeout-expiry branch - never reached in the scenario (fresh entry, frozen clock leaves now - timestamp == 0, no post-admission IsOnBlackList(dead) observation, GetBlacklistSnapshot is a pure copy)"
  - "R2's give-up is driven by EIGHT ScheduleFailedRootRetryForTest calls after the real all-exhausted failure: the plan's binding parenthetical counts LADDER attempts ('the 9th exceeds MAX_FAILED_ROOT_RETRIES = 8'), and the real failure already placed ladder attempt 1 - exactly the GivenUpRootRecoversViaRebroadcast idiom ('attempts 2 through 9 via the sanctioned seam'). Nine literal seam calls would fire the give-up on the 8th and re-arm a fresh 5 s retry entry with the 9th, making retrying/given_up racy; eight calls leave failedRootRetries_ clean (retrying == 2, from R1 and R3 only)"
  - "The job scenario's derived skip-counter zeros: skipped_blacklist == 0 because the ladder is seam-driven (no re-fetch ever observes the blacklisted dead peer), skipped_cid_suppression == 0 because R2's RS_CANNOT_CONNECT is connection-class (blacklist, never RecordCIDFailure), budget_exhausted == 0 because no fetch ran to the 20 s budget"
  - "The job scenario's retrying == 2 / failed == 2 derivation: R1 (no-route) and R3 (in-flight-blocked) each landed one MarkJobFailed with schedule_retry, arming their first ladder attempts; R0 succeeded (no entry); R2's entry was erased at give-up"
  - "ChildRoutesRealSwarm's live peer counts (dial_attempts == 3, blocks_served == 3) are exact regardless of root-job interleaving: the single DAG worker serializes the a/b/c root jobs and every getNode checks the cache first, so each chain block is dialed and served exactly once whichever job's walk reaches it first"
  - "FailoverCreditRealSwarm's assertion point already sits after full convergence (value + seal + head waits), so no extra wait was added - the plan's conditional ('if the test does not already wait') did not fire"
patterns-established:
  - "Zero-baseline opening: a ground-truth test opens by asserting every SyncHealth field zero/empty on the fresh fixture (the GetSyncHealthPureSnapshot shape) before the scenario runs, then reads ONE final snapshot for the whole assertion block"
  - "Three-lever control comment at fleet exactness sites: (i) mesh-join redelivery inert post-convergence via the pending_jobs_/IsCIDInCache gates, (ii) the 60 s-class rebroadcast backstop outside the 25 s WAIT_TIMEOUT bounds, (iii) the ladder never arms when the live route arrives with the announcement that triggers the first enqueue"
requirements-completed: []
coverage:
  - id: D1
    description: "Unit-layer ground truth: scripted scenario counts equal the per-peer counters, blacklist snapshots, and skip counters exactly (SC#3/D-16)"
    verification:
      - kind: unit
        ref: "SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp#GraphsyncDAGSyncerTest.GroundTruthScenarioExactCounts green (259 ms); full suite 25/25 in the sanctioned Debug tree"
        status: pass
    human_judgment: false
  - id: D2
    description: "Job-level ground truth: the entire SyncHealth struct asserted field-by-field == against the derived ground truth, covering the four failure-reason classes with the Phase-1-pinned message strings (SC#3/D-16)"
    verification:
      - kind: integration
        ref: "SuperGenius/test/src/crdt/crdt_datastore_sync_health_test.cpp#CrdtDatastoreSyncHealthTest.SyncHealthGroundTruthExactCounts green (2.6 s); full suite 8/8 in the sanctioned Debug tree"
        status: pass
    human_judgment: false
  - id: D3
    description: "Fleet-layer exact counts in the deterministic scenarios with documented lever control; EndToEndConvergenceBoundedDials's ladder-exposed band untouched (SC#3/D-16, Pitfall 4)"
    verification:
      - kind: integration
        ref: "SuperGenius/test/src/crdt/globaldb_reliability_test.cpp#FailoverCreditRealSwarm and #ChildRoutesRealSwarm green with zero GE bounds in the failover per-peer block; fleet suite 3/3"
        status: pass
    human_judgment: false
  - id: D4
    description: "D-19 port-gate sweep re-run over the post-02-02 tree, refreshing the committed phase-end evidence (matches: 0)"
    verification:
      - kind: other
        ref: "evidence/port-gate-sweep.txt - 193 files scanned (git ls-files cross-checked), matches: 0 against the production [40001, 40301] band"
        status: pass
    human_judgment: false
duration: 15min
completed: 2026-12-15
status: complete
---

# Phase 2 Plan 02: Three-Layer Ground-Truth Exact-Count Validation Summary

**One-liner:** Two dedicated ground-truth TEST_Fs (unit fake-seam and job-level full-stack) assert every counter surface with `==` against scripted/derived expected values - including the whole `SyncHealth` struct field-by-field over the four failure-reason classes - and the two deterministic fleet scenarios dropped their GE bounds for exact counts with in-test three-lever control documentation, with the D-19 sweep re-run refreshing the phase evidence (193 files, 0 matches).

## Performance

- **Started:** 2026-12-15T02:57:57Z
- **Completed:** 2026-12-15T03:13:00Z
- **Duration:** 15 min
- **Tasks:** 3 / 3
- **Files:** 4 (3 SuperGenius test files, 1 root evidence file; no new files)

## Accomplishments

**Task 1 (tracer) - unit-layer ground truth (`2e0c125bb`, SuperGenius):**
- `GraphsyncDAGSyncerTest.GroundTruthScenarioExactCounts`: three scripted parts over three distinct CIDs - (F) the FailoverCreditLivePeerServed staging verbatim (routes [dead, live], RS_CANNOT_CONNECT terminal on the dead request, deliverBlock + completeRequest on the live one), (N) a zero-route getNode, (I) a scripted-IN_PROGRESS pre-check on a third peer.
- Every surface asserted `==` with a `<<` rationale per counter: per-CID `requestLog` counts (2/0/0 with dead-first/live-back order), both peers' `dial_attempts`/`dial_failures`/`blocks_served` (dead 1/1/0, live 1/0/1), the stats map's exact 2-entry shape with the never-dialed third peer absent (key 2), the dead peer's blacklist snapshot (`failures == 1`, `ever_connected == false`, `backoff_attempts == 0` with the constructor-init and expiry-only-bump derivation spelled out in the `<<` message), the live and third peers' default snapshots, and all five `GetSkipCounters` fields (no_route 1, in_flight_blocked 1, the other three 0 with event-tracing rationales).
- Deterministic by construction: the ManualClock stays frozen (no inter-part window ever gates a later part - distinct CIDs and peers), zero sleeps, zero margins, pure-read accessors only (never `IsOnBlackList` in an assertion). Fabricated ports 4481-4483 and seeds 0xD4-0xD6 (the existing 440x family and unused seeds). Suite: **25/25 green** (was 24).

**Task 2 - job-level ground truth (`db73c9c75`, SuperGenius):**
- `CrdtDatastoreSyncHealthTest.SyncHealthGroundTruthExactCounts`: four roots driven through the public `announceRootCID` chain - R0 served through the live peer (delta-shaped content, server-thread delivery, `JobStatus::COMPLETED`), R1 no-route, R2 all-peers-exhausted (one real dial, RS_CANNOT_CONNECT, `ALL_ROUTES_EXHAUSTED` record) driven to `GIVEN_UP` via the seam, R3 in-flight-blocked on a scripted IN_PROGRESS state.
- One `GetSyncHealth` snapshot read asserts EVERY field `==` with a rationale: `pending == 0`, `completed == 1`, `failed == 2` (R1+R3), `retrying == 2` (R1+R3's first ladder attempts; R2's erased at give-up), `given_up == 1`, `given_up_total == 1`, `rollup_count == 0` under the frozen clock, all five skip counters (no_route 1, in_flight_blocked 1, skipped_blacklist/cid_suppression/budget_exhausted 0 with derivations), the 2-entry `peer_stats` map (live 1/0/1, dead 1/1/0), and the three failure records with the exact Phase-1-pinned message strings, `attempts == 1`, valid `first_failure` (and `first == last` for R1 - one `now()` read writes both). `GetJobStatus(R2) == GIVEN_UP` plus the dagsyncer's pure blacklist snapshots complete the cross-layer picture; a zero-baseline opening block pins the fresh-fixture all-zero shape. Suite: **8/8 green** (was 7).

**Task 3 - fleet tightenings + D-19 refresh (`0f10b0891` SuperGenius, `47a8641` root):**
- `FailoverCreditRealSwarm`: zero GE bounds remain in its per-peer counter block - dead `dial_attempts == 1`, `dial_failures == 1`, `blocks_served == 0`, blacklist `failures == 1`, `ever_connected == false`; live `dial_attempts == 1`, `blocks_served == 1` - with the in-test three-lever control comment (mesh-join redelivery inert post-convergence through the pending_jobs_/IsCIDInCache gates; the 60 s-class rebroadcast backstop outside the 25 s WAIT_TIMEOUT bounds; the ladder never arms because the live route arrives with the announcement that triggers the first enqueue). The assertion point already sat after the full convergence wait, so no extra wait was added.
- `ChildRoutesRealSwarm`: `blocksServedOf(live)` tightened GE(3) to `== 3`, plus `dialAttemptsOf(live) == 3` and the dead peer's zero-failures blacklist snapshot - exact regardless of root-job interleaving because the single DAG worker serializes jobs and getNode checks the cache first (one dial + one serve per chain block, whichever walk reaches it). `EndToEndConvergenceBoundedDials` left completely untouched (its 2..4 dial band is the documented ladder-exposed shape, Pitfall 4). Fleet suite: **3/3 green**; the full scoped `ctest -R "crdt_test|globaldb_integration_test|graphsync_dagsyncer_test"` is **3/3 Passed** (43.46 s / 95.85 s / 29.12 s).
- The D-19 port-context sweep re-run over the post-02-02 tree: **193 files, matches: 0** (git ls-files cross-check: 193 tracked files), rewriting `evidence/port-gate-sweep.txt` with the command, the production-band reference, and the provenance block - the committed phase-end evidence now reflects this plan's fabricated addresses (4481-4483, 4621-4623 - the existing 440x/460x families, outside the production band).

## Task Commits

| Task | Repo | Commit | Type | Key files |
|---|---|---|---|---|
| 1 - unit-layer ground truth | SuperGenius (`dev_prioriteroute`) | `2e0c125bb` | test | test/src/graphsync/graphsync_dagsyncer_test.cpp |
| 2 - job-level SyncHealth ground truth | SuperGenius (`dev_prioriteroute`) | `db73c9c75` | test | test/src/crdt/crdt_datastore_sync_health_test.cpp |
| 3 - fleet exact counts | SuperGenius (`dev_prioriteroute`) | `0f10b0891` | test | test/src/crdt/globaldb_reliability_test.cpp |
| 3 - D-19 sweep refresh | root (`dev_persisprocresults`) | `47a8641` | docs | evidence/port-gate-sweep.txt |
| SUMMARY | root | (this commit) | docs | 02-02-SUMMARY.md |

## Deviations from Plan

**1. [Interpretation - no code deviation] R2's seam-call count is 8, not the literal 9**
- **Found during:** Task 2 implementation
- **Issue:** the plan's action text says "invoking it the same 9 times GiveUpSetsTerminalStateAndCounter does (the 9th exceeds MAX_FAILED_ROOT_RETRIES = 8)". GiveUpSetsTerminalStateAndCounter's CID has NO prior ladder attempt, so its 9 seam calls ARE ladder attempts 1-9. R2's real failure already placed ladder attempt 1 (MarkJobFailed's schedule_retry), so the two readings diverge.
- **Resolution:** the plan's binding parenthetical - "the 9th exceeds MAX_FAILED_ROOT_RETRIES = 8" - is true only when counting LADDER attempts: 1 real + 8 seam calls reaches attempt 9, the give-up fires, and `failedRootRetries_` is left clean. This matches the file's own precedent verbatim (GivenUpRootRecoversViaRebroadcast: "Attempts 2 through 9 via the sanctioned seam" over 8 seam calls after a real seeded failure). Nine literal seam calls would fire the give-up on the 8th and re-arm a fresh 5 s retry entry with the 9th - a live wall-clock timer that could flip `pending`/`given_up` mid-assertion and force `retrying == 3`, a flakiness landmine the ground-truth test must not carry. The in-test comment documents the counting explicitly.
- **Files modified:** SuperGenius/test/src/crdt/crdt_datastore_sync_health_test.cpp
- **Commit:** db73c9c75

**2. [Documentation] The D-19 fails_when "files count above 300" is a planning-time estimate**
- **Found during:** Task 3 verify
- **Issue:** the actual tracked `.cpp/.hpp` tree under `SuperGenius/test/src` is 193 files, not >300 - the same miscalibration 02-01 documented as its deviation 2.
- **Resolution:** the gate's substantive condition holds (whole-tree scan cross-checked against `git ls-files`, also exactly 193; zero matches). Documented in the refreshed evidence file's provenance block.
- **Files modified:** evidence/port-gate-sweep.txt
- **Commit:** 47a8641

**Auth gates:** none. **Out-of-scope discoveries:** none (pre-existing dirt left exactly as found: SuperGenius ` M docs` + untracked `test-data/`; root `GeniusSDK`/`GeniusWallet`/`thirdparty` gitlinks and scratch files untouched; the root `SuperGenius` gitlink left dirty for the orchestrator's pointer bump).

## Known Stubs

None - no placeholders, no skipped tests, no unwired data sources; every assertion reads a real production surface.

## Self-Check: PASSED

Re-run at the committed state (2026-12-15T03:05-03:12 UTC): `graphsync_dagsyncer_test` **25/25 PASSED**; `CrdtDatastoreSyncHealthTest` **8/8 PASSED**; `GlobaldbReliabilityTest` **3/3 PASSED** (FailoverCredit 688 ms, ChildRoutes 800 ms, EndToEndConvergenceBoundedDials 6243 ms); full scoped `ctest -R "crdt_test|globaldb_integration_test|graphsync_dagsyncer_test" -C Debug` **100% - 3/3 tests Passed**; the D-19 sweep re-run reports **files: 193 matches: 0** and the refreshed `evidence/port-gate-sweep.txt` is on disk. All four modified files exist at their committed paths; SuperGenius HEAD `0f10b0891` on `dev_prioriteroute` (2e0c125bb -> db73c9c75 -> 0f10b0891 on top of the 850e5a14c start tip), root HEAD `47a8641` on `dev_persisprocresults`; no unexpected deletions in any commit (Task 1: +151/-2; Task 2: +245/-1; Task 3 fleet: +43/-6; evidence: +11/-6); no new files under SuperGenius/test/src, no CMake changes, no log-parsing assertions, no `IsOnBlackList` in any assertion, `EndToEndConvergenceBoundedDials` byte-identical. No pushes, no gh, no CI interaction; STATE.md/ROADMAP.md untouched (orchestrator-owned).
