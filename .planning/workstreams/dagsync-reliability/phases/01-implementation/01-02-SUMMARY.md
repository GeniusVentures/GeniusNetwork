---
phase: 01-implementation
plan: 02
subsystem: crdt
tags: [graphsync, dagsync, reliability-stats, decay-on-read, route-ordering, gtest, fake-double]

# Dependency graph
requires:
  - Per-CID serving-peer attribution map + verification counters + SteadyClockFn/ManualClock/FakeGraphsync seam (plan 01-01)
provides:
  - GraphsyncDAGSyncer::ReliabilityScore(PeerKey) - decayed S'/(S'+F') with 0.5 neutral-mid default (pure read, injected clock)
  - GraphsyncDAGSyncer::SweepStaleStats() - stats-only idle retention (45 min horizon, no dedicated timer)
  - kStatsIdleHorizon / kStatsDecayFloor production constants with WHY comments
  - The single advisory stable_sort ordering of getNode's local route-key copy (score-descending, stable tie-break)
  - The unfetchability-guard regression (sole route blacklisted+suppressed still fetchable, all layers active)
  - Fixture scenario-cycle helpers (serve/fail cycles, failure-then-serve seed) + private-surface friendship accessors for plans 03-04
affects: [03-observability, 04-fleet-integration, dagsync-reliability]

actuals:
  tokens: 11774   # chars/4 over the realized SuperGenius diff (47,094 chars)
  tasks: 2
  commits: 4      # MEASURED: git rev-list --count 2104e56e4..HEAD

plan_head_before: 2104e56e41302f3f0f5acf52f4ccbe078d52d541
plan_head_after: 623d492a149ae6333c75d1a6fa11dc6e9a5c5ac6

tech-stack:
  added: []          # zero new packages - in-repo C++ against vendored pins
  patterns:
    - Test-friendship routed through fixture member accessors (TEST_F bodies are derived classes that do NOT inherit friendship)
    - Scenario-cycle seeding via the loop-side COMPLETED credit path (setRequestState with no terminal notify) to order failure-before-serve without real-time waits

key-files:
  created: []
  modified:
    - SuperGenius/src/crdt/graphsync_dagsyncer.hpp
    - SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp
    - SuperGenius/src/crdt/crdt_datastore.hpp
    - SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp

key-decisions:
  - "Failure-then-serve seeding on one peer uses the loop-side COMPLETED credit (setRequestState(COMPLETED), no terminal notify): the io-thread credit site gates on IsOnBlackList, so a just-failed peer cannot be credited there; the loop-side path has no blacklist gate, giving the true SC#3 ordering (failure recorded before the serve credit) with zero real-time waits, and the cache-grab success then resets the blacklist for later fetch cycles"
  - "Blacklist-release pacing in the ordering tests relies on the getNode wait loop's 100 ms CV polls: each scripted scenario cycle costs ~100 ms real time, so the guard's flat 100 ms override is expired and the known-bad peer is released by the time the ordering walk reaches it - no sleep_for anywhere in the new tests"
  - "Task 1 RED is compile-level RED by necessity: the six tests drive an API (ReliabilityScore/SweepStaleStats/kStatsIdleHorizon) that does not exist yet; three of the six (announcement-invariance, first-event, success-does-not-zero) are regression pins over the plan 01 surface that pass once the file compiles"
  - "The sole-route test asserts dial_failures==1 but not blocks_served: the fetch's delivery lands inside the flat backoff window so the io-credit site skips the still-blacklisted peer - the FETCH still succeeds (the guard's point); asserting blocks_served would couple the test to credit-site gate behavior"
  - "TimingInvariantsHold reads both private constants through fixture accessors; the RS_TIMEOUT exclusion is delegated by comment to RSTimeoutDoesNotBlacklist (plan 01-01) exactly as the plan prescribes"

patterns-established:
  - "Private-constant test access: befriend the fixture class in the production header, then expose fixture member accessors - the TEST_F macro's generated test classes derive from the fixture and derived classes do not inherit friendship"
  - "Zero-real-time failure-then-serve seed: arm the serve request and hold it IN_PROGRESS, fail a different CID on the same peer (blacklist), deliver the serve block (stored, io-credit skipped by the blacklist gate), then complete via setRequestState(COMPLETED) so the loop-side credit (no blacklist gate) counts the serve and the cache-grab success releases the blacklist"

requirements-completed: [REL-01, REL-02]

coverage:
  - id: D1
    description: "Announcements never create or alter stats entries - before and after other peers accumulate history (P4/SC#3)"
    requirement: REL-01
    verification:
      - kind: unit
        ref: "SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp#AnnouncementDoesNotTouchStats"
        status: pass
    human_judgment: false
  - id: D2
    description: "First verified event creates the entry (P6 asymmetry fix); a serve never zeroes dial_failures (SC#3)"
    requirement: REL-01
    verification:
      - kind: unit
        ref: "SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp#FirstEventCreatesStatsEntry"
        status: pass
      - kind: unit
        ref: "SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp#SuccessDoesNotZeroFailureHistory"
        status: pass
    human_judgment: false
  - id: D3
    description: "Decay is lazy on-read and deterministic under the ManualClock: mixed peer scores exactly 0.5, rises monotonically as the stale failure decays while the serve is re-observed; idle entries past the horizon are reaped, refreshed entries survive"
    requirement: REL-01
    verification:
      - kind: unit
        ref: "SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp#StatsDecayMonotonicUnderManualClock"
        status: pass
      - kind: unit
        ref: "SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp#IdleEntryReapedPastHorizon"
        status: pass
    human_judgment: false
  - id: D4
    description: "Neutral-mid ranking: no-entry and all-zero score 0.5, failures-only 0.0, serves-only 1.0; reads are pure (no entry created by a score read)"
    requirement: REL-01
    verification:
      - kind: unit
        ref: "SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp#NoHistoryPeerRanksNeutralMid"
        status: pass
    human_judgment: false
  - id: D5
    description: "Route candidates ordered by demonstrated reliability before the failover loop: arrival [A,B] requested [B,A]; arrival [bad,unknown,good] requested [good,unknown,bad] - neutral-mid strictly between known-bad and proven-good"
    requirement: REL-02
    verification:
      - kind: unit
        ref: "SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp#OrderingPrefersProvenPeer"
        status: pass
      - kind: unit
        ref: "SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp#UnknownPeerRanksBetweenBadAndGood"
        status: pass
    human_judgment: false
  - id: D6
    description: "Ordering is advisory-only: a sole-route CID on a connection-blacklisted AND CID-suppressed peer is still fetched once the 4 s suppression and the backoff release elapse - all three layers simultaneously active (the unfetchability prior-bug-class guard)"
    requirement: REL-02
    verification:
      - kind: unit
        ref: "SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp#SoleRouteBlacklistedPeerStillFetchable"
        status: pass
    human_judgment: false
  - id: D7
    description: "Cross-layer timing invariants pinned: CID_FAILURE_SUPPRESSION (4 s) strictly below FAILED_ROOT_RETRY_BASE_DELAY (5 s); RS_TIMEOUT exclusion delegated to the plan 01 live pin"
    requirement: REL-02
    verification:
      - kind: unit
        ref: "SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp#TimingInvariantsHold"
        status: pass
    human_judgment: false
  - id: D8
    description: "Regression: the ordering change does not disturb the plan 01 fixture or the erase fleet's fetch paths"
    verification:
      - kind: unit
        ref: "full graphsync_dagsyncer_test fixture: 20/20 passed (zombie 20.5 s budget included)"
        status: pass
      - kind: integration
        ref: "ctest -R 'crdt_test|globaldb_integration_test' -> 100% (2/2; 33.57 s / 88.68 s)"
        status: pass
    human_judgment: false

duration: 20min
completed: 2026-12-14
status: complete
---

# Phase 01 Plan 02: Reliability Stats + Advisory Ordering Summary

**Evidence-based per-peer reliability statistics (lazy decay-on-read through the injected clock, 0.5 neutral-mid, 45-min stats-only idle retention) plus the advisory-only getNode stable_sort that consumes them — proven peers are tried first, a sole blacklisted-and-suppressed route still fetches, and 10 new tests bring the fixture to 20/20 green with the crdt/globaldb regression untouched.**

## Performance

- **Duration:** ~20 min (started 2026-12-14T19:10:23Z)
- **Tasks:** 2/2 (both TDD RED→GREEN)
- **Files modified:** 4 (3 production, 1 test file)
- **Commits:** 4 in SuperGenius (measured `git rev-list --count 2104e56e4..HEAD`); SUMMARY metadata commit lands separately at the root repo

## Accomplishments

- **SC#3 complete (REL-01):** the stats table is now evidence-based and bounded — `ReliabilityScore` computes decayed `S'/(S'+F')` as a pure read (entry copied under the stats mutex, all arithmetic outside the lock, decay factor `0.01^(elapsed/45min)` through the injected clock), `SweepStaleStats` drops idle entries past `kStatsIdleHorizon` (45 min, at/above the never-connected 30-min ladder cap) without touching `routing_`/`peer_registry_`, and no background decay timer exists anywhere in the diff (D-06).
- **Announcement-invariance and no-success-zeroing are pinned:** `AddRoute` provably never creates a stats entry (before or after other peers accumulate history), the first verified event creates the entry (P6 fix), a serve bumps `blocks_served` only, and a no-entry peer scores exactly neutral-mid 0.5 without an entry being created by the read.
- **SC#4 complete (REL-02):** getNode now `stable_sort`s its LOCAL route-key copy by `ReliabilityScore` descending immediately after `GetRouteKeys` — exactly one sort call, stable tie-break (equal scores keep arrival order), skip gates unchanged and running after the sort. Ordering changes which peer the budget reaches first, never whether any peer is reachable: `SoleRouteBlacklistedPeerStillFetchable` runs with ordering, connection-blacklisting, and CID-suppression all active and still fetches the CID once the real 4 s suppression expires (observed 4618 ms — the release was not bypassed).
- **The timing invariant is pinned against both production constants:** `CID_FAILURE_SUPPRESSION` (4 s) stays strictly below `CrdtDatastore::FAILED_ROOT_RETRY_BASE_DELAY` (5 s), read through the fixture friendship.

## Task Commits (all in SuperGenius on `dev_prioritizeroute`)

1. **Task 1 RED: six reliability-stats tests** — `2be47d2a1` (test) — compile-level RED: `C2039 ReliabilityScore/SweepStaleStats/kStatsIdleHorizon` + `C2248 peer_stats_` (the tests drive an API that does not exist yet)
2. **Task 1 GREEN: lazy decay-on-read score, neutral-mid, idle retention** — `ee525d700` (feat) — 6/6 stats tests green
3. **Task 2 RED: four ordering tests + the CrdtDatastore friendship** — `7c097cc6b` (test) — runtime RED: ordering tests fail on arrival order (request log [A,B]/[bad,unknown,good]); sole-route + timing tests are regression pins that already pass
4. **Task 2 GREEN: the single advisory stable_sort in getNode** — `623d492a1` (feat) — 20/20 fixture green, ctest regression green

## Verification Evidence

- Build: `cmake --build ... --target graphsync_dagsyncer_test` — clean both at Task 1 GREEN and Task 2 GREEN (only pre-existing LNK4099 PDB warnings); `crdt_test` and `globaldb_integration_test` targets also rebuild clean with the ordering change.
- Task 1 verify filter: **6/6 passed** (`AnnouncementDoesNotTouchStats`, `FirstEventCreatesStatsEntry`, `StatsDecayMonotonicUnderManualClock`, `IdleEntryReapedPastHorizon`, `SuccessDoesNotZeroFailureHistory`, `NoHistoryPeerRanksNeutralMid`).
- Task 2 verify filters: `Ordering*` + `UnknownPeerRanksBetweenBadAndGood` + `TimingInvariantsHold` — **3/3 passed**; `SoleRouteBlacklistedPeerStillFetchable` — **passed in 4618 ms** (≥ 4 s: the suppression release was genuinely exercised, not bypassed).
- Full fixture: **20/20 passed** — the 10 plan-01 tests (including the documented 20.5 s zombie budget) plus the 10 new plan-02 tests.
- Regression: `ctest -R "crdt_test|globaldb_integration_test"` — **100% tests passed, 0 failed out of 2** (crdt_test 33.57 s, globaldb_integration_test 88.68 s).
- Constraint checks on the plan diff (`2104e56e4..HEAD`): exactly one `std::stable_sort` in `graphsync_dagsyncer.cpp` (line 273, between the `GetRouteKeys` call and the fetch-deadline construction); `GetRouteKeys`, the first-entry `GetRoute` getter, the `AddRoute` body, `BlacklistEntry`, and the file-local timeout constants (`kInProgressRequestTimeout`/`kTotalFetchTimeout`) are all byte-unchanged; the only "timer" strings added are comments documenting that NO background timer exists (D-06); the diff touches exactly 4 files (the 3 planned + the one-line `crdt_datastore.hpp` friendship deviation below); no deletions; no path under `thirdparty/`, no `SGProcessingManager`/`docs`/`test-data`; pre-existing dirt in both repos left untouched; no submodule pointer staged at root.

## Files Modified

- `SuperGenius/src/crdt/graphsync_dagsyncer.hpp` — `ReliabilityScore`/`SweepStaleStats` public declarations (Doxygen incl. the pure-read and no-timer notes), `kStatsIdleHorizon` (45 min) + `kStatsDecayFloor` (0.01) with WHY comments in the `CID_FAILURE_SUPPRESSION` style, the test friendship
- `SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp` — the decay-on-read score implementation (entry copy under the mutex, per-class recency decay computed lock-free, 0.5/0.0/1.0 exact cases), the idle sweep (erase-under-mutex, log outside), `#include <cmath>`, the single advisory `stable_sort`
- `SuperGenius/src/crdt/crdt_datastore.hpp` — one friendship line (+ comment) next to the existing friends so the invariant test can read the private `FAILED_ROOT_RETRY_BASE_DELAY`
- `SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp` — the six stats tests, the four ordering tests (sole-route last), the fixture scenario-cycle helpers (`serveBlockFromPeer`, `failConnectionFromPeer`, `seedFailureThenServeOnSamePeer`), request-log per-CID counting, and the private-surface accessors

## Decisions Made

See `key-decisions` in the frontmatter; the load-bearing ones:

- **The failure-before-serve seed (SC#3's true ordering) rides the loop-side COMPLETED credit path.** The io-thread credit site checks `IsOnBlackList`, so a peer that just failed a connection can never be serve-credited through a delivery; `setRequestState(cid, COMPLETED)` (no terminal notify, so the attribution entry stays armed) routes the credit through the wait loop's COMPLETED branch, which has no blacklist gate — `dial_failures` is provably recorded before the serve credit, with zero real-time waits, and the cache-grab success then resets the blacklist so later fetch cycles pass the dial gate.
- **Known-bad peers are released for the ordering walk by CV-poll pacing, not sleeps.** Every scripted scenario cycle costs ~100 ms of real time (the wait loop polls its condition variable at 100 ms with no notify on scripting actions), so the guard's flat 100 ms override is deterministically expired by the time the sorted walk reaches the known-bad peer — the new tests contain no `sleep_for`.
- **Task 1's RED is compile-level** (the tested API does not exist), while Task 2's RED is runtime-level (the ordering tests compile and fail on arrival order). Three of the six stats tests are regression pins over the plan 01 surface rather than RED drivers — they pin the invariance properties (announcement-invariance, first-event creation, no-success-zeroing) that the new code must not break.

## Deviations from Plan

### Auto-fixed Issues

**1. [Rule 3 - Blocking] `CrdtDatastore::FAILED_ROOT_RETRY_BASE_DELAY` is private, not public — one friendship line in `crdt_datastore.hpp` (outside the task's `<files>` list)**
- **Found during:** Task 2 design (before the RED commit)
- **Issue:** The plan's read_first describes the constant as "the public constant the timing-invariant test reads"; in the code it is a private member of `CrdtDatastore`. `TimingInvariantsHold` cannot compare the two production constants without access, and hardcoding `5s` would pin nothing.
- **Fix:** `friend class GraphsyncDAGSyncerTest;` (one line + comment) next to the existing friends at `crdt_datastore.hpp:447-449` — the established in-repo pattern for test access (BridgeRelayerTestAccess, MultiNodeFinalityFaultTestAccess, etc.), narrower than moving the constant to public.
- **Files modified:** `SuperGenius/src/crdt/crdt_datastore.hpp` (the only out-of-`<files>`-list edit in the plan)
- **Commit:** `7c097cc6b`

**2. [Rule 1 - Bug] Friendship does not reach TEST_F bodies — private access had to route through fixture members**
- **Found during:** Task 1 GREEN build
- **Issue:** gtest's `TEST_F` generates a class DERIVED from the fixture; derived classes do not inherit friendship, so the first build failed `C2248` on `kStatsIdleHorizon`/`peer_stats_` even though the fixture was the declared friend.
- **Fix:** every private-member touch moved into fixture member functions (`statsIdleHorizon()`, `seedZeroEntryStats()`, `cidFailureSuppression()`, `failedRootRetryBaseDelay()`); the test bodies call only those.
- **Files modified:** `SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp`
- **Commit:** `ee525d700`

**3. [Rule 1 - Bug] `CID::toBase58()` does not exist (CID exposes `toString()`)**
- **Found during:** Task 2 RED build
- **Issue:** the sole-route test's final node-equality EXPECT used the PeerId idiom; C2039.
- **Fix:** `toString().value()` comparison (the file's own CID idiom).
- **Files modified:** `SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp`
- **Commit:** `7c097cc6b`

### Auth Gates

None.

### Out-of-scope discoveries

None — pre-existing repo dirt (SGProcessingManager/docs/test-data in SuperGenius; submodule pointer drift + untracked logs at root) left untouched per the scope guards.

## Known Stubs

None — every score/sweep/ordering path is wired and covered; `SweepStaleStats` is intentionally test-invoked only in this plan (the rollup cadence that calls it lands in plan 03, exactly as the plan's D-06 note prescribes — not a stub, a staged integration point).

## Threat Flags

None — no security-relevant surface beyond the plan's threat model. The register's mitigations landed as specified: a farmed reliability score can only win budget priority, never exclusivity (T-01-05, pinned by `SoleRouteBlacklistedPeerStillFetchable` with all suppression layers active); the stats table is bounded by idle retention (T-01-06, `IdleEntryReapedPastHorizon`); the comparator copies its entry under the stats mutex and computes decay outside the lock with no callbacks under it (T-01-07, as implemented).

## Notes for the Next Plan (03-observability)

- `ReliabilityScore` is the ordering-site read; the health rollup should read the RAW counters through `GetPeerStatsSnapshot()` (already P13-safe) and call `SweepStaleStats()` from the periodic WARN-rollup cadence — never a dedicated timer.
- The fixture's private-surface accessor pattern (`statsIdleHorizon()` etc.) is how any later test touches private constants — extend the accessor block, never the TEST_F body.
- The sole-route guard test now costs ~4.6 s real (documented); the full fixture runs ~30 s (zombie ~20.5 s + sole-route ~4.6 s + the rest) — well within the 600 s CTest timeout.
- `steady_now_` remains the ONLY clock the new timing state reads; the getNode budget, blacklist timestamps, and CID-failure timestamps still run on their original sources (verified byte-unchanged in the diff).

## Self-Check: PASSED

All four modified SuperGenius files exist on disk; this SUMMARY exists at the planned path; all four task commits (`2be47d2a1`, `ee525d700`, `7c097cc6b`, `623d492a1`) are present in the SuperGenius repo on `dev_prioritizeroute` (verified via `git log`); the plan diff deletes no tracked files and touches no `thirdparty/` path.
