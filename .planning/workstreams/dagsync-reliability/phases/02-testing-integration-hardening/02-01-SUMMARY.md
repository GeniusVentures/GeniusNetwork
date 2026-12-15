---
phase: 02-testing-integration-hardening
plan: "01"
workstream: dagsync-reliability
subsystem: testing
tags: [graphsync, dag-sync, manual-clock, determinism, blacklist]
requires:
  - phase: 01-implementation
    provides: "blacklist/CID-failure counter surfaces and fake-seam test suites"
provides:
  - "Blacklist/CID-failure expiry driven by the injected steady clock (4 sites migrated, statics retired)"
  - "Margin sleeps engineered out of the fake-seam suites (clock_.advance conversions)"
  - "D-17 flaky-class audit and D-19 port-gate sweep committed as phase evidence"
affects: [02-02, 02-04]
actuals:
  tokens: 11500    # chars/4 over the realized diff: SuperGenius Task-1 diff (23,399 chars) + root evidence diff (11,799 chars) + this SUMMARY
  tasks: 2
  commits: 3       # SuperGenius e6e77cad0 (Task 1) + root 07a5c4f (Task 2 evidence) + root SUMMARY commit
tech-stack:
  added: []
  patterns: ["ManualClock-driven expiry: paired clock_.advance (release + expiry-bump clearance) plus a bounded waitUntil replaces wall-time margin sleeps"]
key-files:
  created:
    - .planning/workstreams/dagsync-reliability/phases/02-testing-integration-hardening/evidence/d17-flaky-class-audit.md
    - .planning/workstreams/dagsync-reliability/phases/02-testing-integration-hardening/evidence/port-gate-sweep.txt
  modified:
    - SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp
    - SuperGenius/src/crdt/graphsync_dagsyncer.hpp
    - SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp
    - SuperGenius/test/src/crdt/crdt_datastore_sync_health_test.cpp
key-decisions:
  - "The 4-site migration landed as ONE atomic commit with the complete test-side conversion sweep (02-RESEARCH Pitfall 6 ordering honored); the two static system-clock helpers were retired after a fresh workspace grep confirmed zero remaining callers outside TransactionManager's unrelated same-named methods"
  - "OrderingSortConsumesSingleSnapshot's counting assertion updated 1 -> 7: the CR-04 single-sort-read invariant is preserved with every post-migration injected-clock read accounted (1 sort snapshot read + 5 RecordCIDFailure epoch reads for the RS_TIMEOUT walk terminals + 1 bad-peer IsOnBlackList admission check)"
  - "SoleRouteBlacklistedPeerStillFetchable's flat-backoff release AND 4 s CID-suppression elapse both converted to clock advances (its ~4-6 s real-time cost is gone; observed 359 ms post-migration); ZombieLateDeliveryCreditsArmingPeer keeps its real ~20 s budget expiry - the budget time source is deliberately untouched"
patterns-established:
  - "Paired-advance idiom: advance past the flat override window -> bounded waitUntil on the release -> second advance past the expiry-bump the passing poll wrote -> dependent action (replaces the waitUntil+150ms-sleep margin pairs)"
requirements-completed: []
coverage:
  - id: D1
    description: "Blacklist/CID-failure expiry is clock-driven with margin sleeps removed (SC#2 migration)"
    verification:
      - kind: unit
        ref: "SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp#GraphsyncDAGSyncerTest suite 24/24 green in sanctioned Debug tree"
        status: pass
      - kind: integration
        ref: "ctest crdt_test|globaldb_integration_test green"
        status: pass
    human_judgment: false
  - id: D2
    description: "D-17 audit table + D-19 port-gate sweep committed as phase evidence (matches: 0)"
    verification:
      - kind: other
        ref: "evidence/port-gate-sweep.txt files scanned: 193 (complete tracked tree, git-cross-checked), matches: 0"
        status: pass
    human_judgment: false
duration: 30min
completed: 2026-12-15
status: complete
---

# Phase 2 Plan 01: Injected-Clock Blacklist Expiry + Flaky-Class Evidence Summary

**One-liner:** The four blacklist/CID-failure timestamp sites in `GraphsyncDAGSyncer` now read `steady_now_`-derived epoch counts (statics retired, boundary doc rewritten), every wall-time expiry reliance in the two fake-seam suites is a `clock_.advance` conversion with the three 150 ms margin sleeps deleted, and the D-17/D-19 audit evidence is committed - all scoped suites green at the migration commit.

## Performance

- **Started:** 2026-12-15T03:04:10Z
- **Completed:** 2026-12-15T03:34:30Z
- **Duration:** 30 min
- **Tasks:** 2 / 2
- **Files:** 7 (4 SuperGenius source/test files, 2 evidence files, 1 SUMMARY)

## Accomplishments

**Task 1 (tracer, tdd) - the SC#2 clock migration, one atomic commit (`e6e77cad0`, SuperGenius `dev_prioriteroute`):**
- Production: `AddToBlackList`/`IsOnBlackList` read `steady_now_()` millisecond epoch counts; `RecordCIDFailure`/`HasRecentCIDFailure` read second epoch counts. Units, locking (`blacklist_mutex_`/`cid_failures_mutex_`), and comparison arithmetic byte-identical - only the time-source expressions changed. `GetCurrentTimestamp`/`GetCurrentTimestampMs` statics and their hpp decls retired (fresh grep: zero callers outside TransactionManager's unrelated same-named methods). The `SteadyClockFn` boundary doc rewritten: blacklist/CID-failure timestamps are injected-clock-controllable; the getNode budget keeps its own wall-clock source.
- Test conversions (same commit): the three 150 ms margin sleeps removed (`LadderEscalationEverConnected`, `ZombieLateDeliveryCreditsArmingPeer`, `GetSyncHealthPureSnapshot`) via the paired-advance idiom; the release-dependent guard sites gained their advances (`RecoveryRetryDeliveryCreditsChildRoutes`, `OrderingPrefersProvenPeer`, `UnknownPeerRanksBetweenBadAndGood`, `OrderingSortConsumesSingleSnapshot` x3 sections, `SoleRouteBlacklistedPeerStillFetchable` - the latter's 4 s suppression now clock-carried); both file-header determinism notes updated; `OrderingSortConsumesSingleSnapshot`'s counting assertion converted 1 -> 7 with every invocation accounted.
- In-session RED check (tdd, not committed): with the ManualClock frozen, a 100 ms-override entry DID release while ~300 ms of wall time elapsed on the pre-migration code (system-clock timestamps) - observed FAIL, then PASS after the migration on the same observation. RED state never committed (the temp test was removed before the Task 1 commit; suite counts stay 24/7/3).
- Gates at the commit: `graphsync_dagsyncer_test` **24/24**; `ctest -R "crdt_test|globaldb_integration_test"` **2/2 suites Passed**; the Select-String 150 ms margin-sleep gate **clean** (only the two documented benign sleeps remain: sync-health :480 frozen-clock negative wait, graphsync :1863 log-volume pacing, plus the 5 ms waitUntil polls). The zombie test still pays its real ~20 s budget expiry (20.5 s observed) - the budget time source untouched, per the plan's prohibition.

**Task 2 (auto) - phase evidence (root commit `07a5c4f`):**
- `evidence/d17-flaky-class-audit.md`: every scoped-suite site classified - the three margin sleeps (removed, Task 1 hash cited), the two benign sleeps (kept, in-file rationales), compliant polls/waits, the pre-existing out-of-class D-17 triage table (globaldb_erase 8 s/6 s convergence pacing, multi_node :1056 staging sleep, crdt small pacing polls), the `multi_node_finality_fault_test.cpp:1626-1632` RAII guard recorded as already-compliant, the multi-node fixture port-discipline record (OS-assigned `Start(0)` in crdt/graphsync; pinned-unique 543xx/544xx/545xx/546xx with `ReservePorts` in the finality suite; fabricated 4401-4407/4601-4610 ports on the never-dialed 10.11.12.13 seam; the fleet's `/ip4/127.0.0.2/tcp/9`), all three teardown orders cited by file and line, the false-positive contexts documented, and the D-19 gate result.
- `evidence/port-gate-sweep.txt`: the D-19 whole-tree port-context sweep over `SuperGenius/test/src` - **193 files scanned, matches: 0** against the production [40001, 40301] band, with the command and git-ls-files provenance captured. No port-allocation helper and no committed gate script (D-19); a standing script is offered to the operator as optional follow-up hardening.

## Task Commits

| Task | Repo | Commit | Type | Key files |
|---|---|---|---|---|
| 1 - clock migration + conversion sweep | SuperGenius (`dev_prioriteroute`) | `e6e77cad0` | feat | graphsync_dagsyncer.cpp/.hpp, graphsync_dagsyncer_test.cpp, crdt_datastore_sync_health_test.cpp |
| 2 - D-17 audit + D-19 port-gate evidence | root (`dev_persisprocresults`) | `07a5c4f` | docs | evidence/d17-flaky-class-audit.md, evidence/port-gate-sweep.txt |
| SUMMARY | root | (this commit) | docs | 02-01-SUMMARY.md |

## Deviations from Plan

**1. [Rule 3 - blocking] evidence/ directory absent on the first D-19 sweep run**
- **Found during:** Task 2 verify
- **Issue:** the plan's sweep command writes `evidence/port-gate-sweep.txt`, but the directory did not exist - the first `Out-File` failed (the sweep itself had already run: 193 files, 0 matches).
- **Fix:** created the directory (`New-Item -Force`), re-ran the exact plan command, and appended the command + provenance to the captured output.
- **Files modified:** evidence/port-gate-sweep.txt
- **Commit:** 07a5c4f

**2. [Documentation] the D-19 fails_when "files count above 300" was a planning-time estimate**
- **Found during:** Task 2 verify
- **Issue:** the actual tracked `.cpp/.hpp` tree under `SuperGenius/test/src` is 193 files, not >300 - the plan's threshold was miscalibrated against the real tree size.
- **Resolution:** the gate's substantive condition (whole-tree scan, not an empty/partial set; zero matches) holds: the 193-file PowerShell enumeration was cross-checked against `git ls-files` (also exactly 193 files, 52 subdirectories including bridge_race - the incident suite that motivated whole-tree scope). Documented in both the evidence file's provenance block and the audit doc.
- **Files modified:** evidence/port-gate-sweep.txt, evidence/d17-flaky-class-audit.md
- **Commit:** 07a5c4f

**3. [Rule 1 - behavior-of-test conversion] OrderingSortConsumesSingleSnapshot's exact clock-count assertion changed 1 -> 7**
- **Found during:** Task 1 conversion sweep
- **Issue:** the CR-04 regression pinned "exactly 1 injected-clock invocation inside getNode" - an invariant stated when only the sort read the injected clock. The migration deliberately moved `RecordCIDFailure` and `IsOnBlackList` onto the injected clock, so a five-candidate RS_TIMEOUT walk now reads it exactly 7 times (1 sort + 5 CID-failure epoch writes + 1 admission check).
- **Fix:** assertion updated to 7 with the full accounting in the comment; the CR-04 core (ONE sort snapshot read) is still pinned - a pre-CR-04 comparator regression would read at least 2x(5-1)=8 MORE, on top of the seven.
- **Files modified:** SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp
- **Commit:** e6e77cad0

**Auth gates:** none. **Out-of-scope discoveries:** none (no pre-existing issues in unrelated files were touched; pre-existing submodule dirt - `SGProcessingManager`, `docs` in SuperGenius; `GeniusSDK`/`GeniusWallet`/`thirdparty` at root - left exactly as found, uncommitted).

## Known Stubs

None - no placeholders, no skipped tests, no unwired data sources.

## Self-Check: PASSED

Re-run at the committed state (2026-12-15T03:2x-03:3x UTC): `graphsync_dagsyncer_test` 24/24 PASSED (28.8 s); `ctest -R "crdt_test|globaldb_integration_test"` 2/2 Passed (crdt_test 41.1 s, globaldb_integration_test 96.2 s); the 150 ms margin-sleep Select-String gate clean (zero matches); SuperGenius HEAD `e6e77cad0` on `dev_prioriteroute`, root HEAD `07a5c4f` on `dev_persisprocresults`; the two evidence files and all four modified source files exist on disk; no unexpected deletions in either repo's commits (Task 1 diff: 4 files, +135/-75; Task 2 diff: 2 files, +73/-0). Root `SuperGenius` gitlink left dirty for the orchestrator's pointer bump; no pushes made.
