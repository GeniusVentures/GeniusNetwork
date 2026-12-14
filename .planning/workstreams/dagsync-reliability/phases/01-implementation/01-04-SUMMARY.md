---
phase: 01-implementation
plan: 04
subsystem: crdt
tags: [crdt, graphsync, dagsync, globaldb, real-swarm, fleet-test, gtest, failover, bounded-dials, attribution, exactly-once]

# Dependency graph
requires:
  - Per-CID serving-peer attribution + the BlockReceivedCallback credit path + SteadyClockFn seam (plan 01-01)
  - Advisory reliability ordering + the blacklist/backoff ladder + the `friend class GraphsyncDAGSyncerTest` declaration and BlacklistBackoffGuard RAII header (plan 01-02)
  - The five skip-reason counters + pure snapshot accessors GetPeerStatsSnapshot/GetBlacklistSnapshot/GetSkipCounters (plan 01-03)
  - The erase-suite fleet recipe (globaldb_erase_test.cpp NodeCollection + stopGlobalDBNode teardown) as the copied-verbatim topology
provides:
  - GlobalDB::GetDagSyncer - the observation accessor exposing the concrete GraphsyncDAGSyncer (the GetCRDTDataStore precedent, null only before Init) so fleet assertions reach the attribution-era snapshots without re-deriving the io/scheduler/network/generator wiring
  - The globaldb_reliability_test.cpp real in-process swarm fleet - three scenarios (FailoverCreditRealSwarm, ChildRoutesRealSwarm, EndToEndConvergenceBoundedDials) registered into the globaldb_integration_test target
  - The real-wire-order attribution teardown fix: success terminals (RS_FULL_CONTENT) keep the attribution entry armed so the vendored client's status-before-block delivery order credits the serving peer exactly once; the BlockReceivedCallback tears down post-credit and the loop-side COMPLETED credit is gated on block-in-hand
  - The bounded-dials bound resolved and documented in-test (research Open Question 3): 2 <= fabricated-peer dial_attempts <= 4 under the RAII-guarded flat 100 ms backoff override, with the observed steady count documented as 2
affects: [dagsync-reliability, VAL-01, milestone-verification, 02-plus-phases]

actuals:
  tokens: 12930   # chars/4 over the realized SuperGenius diff (51,718 chars; 912 insertions / 12 deletions across 5 files)
  tasks: 2
  commits: 2      # MEASURED: git rev-list --count ac199048f..HEAD

plan_head_before: ac199048f9c335fb7af130729a50a8bb2099a4e4
plan_head_after: 3beb0a5ce897c493a0a5b493efd81c053ca141ef

tech-stack:
  added: []          # zero new packages - in-repo C++ against vendored pins
  patterns:
    - Real-swarm fleet on the erase-suite recipe verbatim (NodeCollection, one-direction dials with connectedness waits, stopGlobalDBNode teardown order) with every behavioral assertion read through pure snapshot accessors - never log forensics
    - Friendship bridge by name: a read-only test-side `GraphsyncDAGSyncerTest` class named exactly as the production header's existing friend declaration, exposing route-order/peer-key lookups with zero production surface change
    - D-08 fabricated undialability: a deterministic sha256-multihash PeerId (seeded digest byte) plus a well-formed unroutable multiaddress (/ip4/127.0.0.2/tcp/9 - loopback alias, discard port, immediate TCP refusal) - dead peers exist only as AddRoute/AddSingleCIDInfo arguments, never as processes

key-files:
  created:
    - SuperGenius/test/src/crdt/globaldb_reliability_test.cpp
  modified:
    - SuperGenius/src/crdt/globaldb/globaldb.hpp
    - SuperGenius/src/crdt/globaldb/globaldb.cpp
    - SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp
    - SuperGenius/test/src/crdt/CMakeLists.txt

key-decisions:
  - "The fleet found a real production bug on its first green-path attempt (Rule 1, fleet-found): the vendored graphsync CLIENT processes a message's responses BEFORE its data and defers block delivery (peer_context.cpp onReaderEvent), so a SUCCESS terminal (RS_FULL_CONTENT) notify arrives BEFORE the block it announces - the pre-01-04 teardown-on-any-terminal orphaned the arriving block's credit, the fleet's blocks_served==0 failure mode. Success terminals now keep the entry armed (teardown gate: `isTerminal( code ) && code != RS_FULL_CONTENT`); failure terminals keep the immediate teardown (no block is coming for a dead request, and a late unrelated delivery must not credit the failed peer)"
  - "Exactly-once serve counting under the new wire order is a two-sided gate: the BlockReceivedCallback tears the entry down generation-matched right after its own credit (otherwise the getNode loop's COMPLETED branch would find it still armed and record a SECOND loop-side credit), and the loop-side COMPLETED credit requires the block actually in hand (a terminal-without-block completion stays uncredited - 'still armed' alone no longer proves 'callback never credited'). Valid for this deployment's one-block-per-request pattern (the AttributionEntry note); selectors/batching would need re-validation"
  - "TEST_F, not TEST: the suite-level soralog SetUpTestSuite only runs when the fixture is the generated test's base class - TEST() derives straight from ::testing::Test and the logger would stay unconfigured; the registered GlobaldbReliabilityTest.* filter names are identical either way"
  - "Route-list ordering is staged deterministically, never raced: the publisher seeds while the joiner is still offline (the put's own announcement finds no subscribers), the fabricated dead route is inserted FIRST, and the live route can then only arrive via the explicit BroadcastHeadsForTopics announcement - strictly after it, so the route list is provably [fabricated-dead, live]"
  - "ChildRoutesRealSwarm documents its honest real-swarm shape instead of forcing the synthetic one: cached announcements redeliver on mesh join so the child fetches run BEFORE the head's own fetch - the live peer accumulates serve credit first, and the head's getNode resolves to it through the ADVISORY reliability ordering (a proven-good peer outranks an unknown route-first entry); the genuine route-first failover dial remains FailoverCreditRealSwarm's proof, where both peers are still unknown"
  - "EndToEndConvergenceBoundedDials injects the dead route through the broadcaster's PUBLIC AddSingleCIDInfo (PeerId bytes + address + fetch trigger) so the joiner starts with zero live routes and the first fetch genuinely exhausts the fabricated-only route - the retry ladder, not the test, owns the re-attempts"
  - "The bounded-dials bound (research Open Question 3) is asserted as 2 <= dial_attempts <= 4 = initial dial + at most 2 ladder steps + 1 convergence-pass redial, with the observed steady count of 2 explained in the comment (the advisory ordering demotes the failures-only fabricated peer - score 0.0 against the unknown live peers' 0.5 - so the convergence pass dials a live peer first and never reaches the dead one); the second ladder step never fires because the successful fetch clears the retry entry"

patterns-established:
  - "GlobalDB observation accessors follow the GetCRDTDataStore precedent: one public accessor returning the already-concrete member, construction site untouched, Doxygen citing the test-side consumer"
  - "Terminal-type-aware attribution teardown: credit-then-teardown per path (io callback post-credit, loop-side block-in-hand) is what makes serve counting exactly-once under a status-before-block wire order"
  - "Bounded-dials assertion shape: RAII-compressed backoff + ladder-release arithmetic documented in-test + a [observed-floor, ladder-ceiling] closed interval, never an exact count"

requirements-completed: [ATTR-01, ATTR-02, ATTR-03, REL-02]

coverage:
  - id: D1
    description: "In a real in-process swarm with the fabricated dead peer's route entry FIRST in the joiner's route list, the block served by the live publisher credits the live peer (blocks_served >= 1 on the live peer, 0 on the fabricated one, dial_attempts >= 1 proving it was genuinely tried first) - credit lands on the peer whose request was answered, never on a route-list guess (ATTR-01)"
    requirement: ATTR-01
    verification:
      - kind: integration
        ref: "SuperGenius/test/src/crdt/globaldb_reliability_test.cpp#FailoverCreditRealSwarm (read through GetPeerStatsSnapshot via GlobalDB::GetDagSyncer)"
        status: pass
  - id: D2
    description: "The dead provider's blacklist state escalates uninterrupted under failover: never ever_connected (no fabricated connection credit), failures >= 1 with backoff_attempts strictly growing across the window (escalating, never resetting) - the dial cadence to a never-reachable peer follows the ladder, not a flat treadmill (ATTR-02)"
    requirement: ATTR-02
    verification:
      - kind: integration
        ref: "SuperGenius/test/src/crdt/globaldb_reliability_test.cpp#FailoverCreditRealSwarm (ever_connected==false, failures>=1)"
        status: pass
      - kind: integration
        ref: "SuperGenius/test/src/crdt/globaldb_reliability_test.cpp#EndToEndConvergenceBoundedDials (backoff_attempts grows across first-dial/mid-window/final observations)"
        status: pass
  - id: D3
    description: "After a served parent block, the joiner's route entries for the child CIDs lead with the actual serving peer and the whole three-deep chain completes with ZERO dials on the fabricated peer - subtree fetchability no longer depends on any dead peer's dialability (ATTR-03)"
    requirement: ATTR-03
    verification:
      - kind: integration
        ref: "SuperGenius/test/src/crdt/globaldb_reliability_test.cpp#ChildRoutesRealSwarm (route-order poll, blocks_served >= 3 on the live peer, dial_attempts == 0 on the fabricated one)"
        status: pass
  - id: D4
    description: "A fresh joiner converges end-to-end through the reachable peers with the fabricated dead route ahead of them: head equality with the publisher, bounded dials to the dead peer (2 <= n <= 4 under the RAII-guarded flat 100 ms backoff, observed 2), and the convergence served by a live peer (REL-02 - the advisory ordering demotes the failures-only peer so ordering combines with blacklist to demote, never to make the CID unfetchable)"
    requirement: REL-02
    verification:
      - kind: integration
        ref: "SuperGenius/test/src/crdt/globaldb_reliability_test.cpp#EndToEndConvergenceBoundedDials"
        status: pass
  - id: D5
    description: "The fleet regresses nothing and the exactly-once credit fix preserves the unit-level behavior: the full globaldb_integration_test target (pre-existing integration + erase cases + the 3 new scenarios) passes via CTest; the full graphsync_dagsyncer_test fixture stays 22/22; the targeted sync-health filter stays 5/5"
    verification:
      - kind: integration
        ref: "ctest --test-dir SuperGenius/build/Windows/Debug -C Debug -R 'globaldb_integration_test' -> 100% (95.24 s, includes pre-existing cases)"
        status: pass
      - kind: unit
        ref: "graphsync_dagsyncer_test full suite -> 22/22 passed (31.0 s)"
        status: pass
      - kind: unit
        ref: "crdt_test --gtest_filter=CrdtDatastoreSyncHealthTest.* -> 5/5 passed (6.5 s)"
        status: pass
    human_judgment: false

duration: ~50min   # implementation ~35-40min (prior executor session) + ~10min continuation (verification + SUMMARY, this session)
completed: 2026-12-14
status: complete
---

# Phase 01 Plan 04: Real-Swarm Fleet Summary

**The whole milestone change-set proven in a real in-process GossipPubSub swarm: a GlobalDB::GetDagSyncer observation accessor, a three-scenario fleet on the erase-suite topology (failover credit, child routes to the serving peer, end-to-end convergence with bounded escalating dials to a fabricated dead peer - all asserted through the attribution-era pure snapshots), plus a Rule 1 fleet-found production fix - the vendored client's status-before-block wire order was orphaning serve credit, now exactly-once across the io callback and the loop-side COMPLETED branch.**

## Performance

- **Duration:** ~50 min total — implementation ~35-40 min (prior executor session; Task 1 committed 15:39:15, Task 2 at 16:09:50 — 30.6 min between commits plus pre-Task-1 scaffold) + ~10 min continuation session (started 2026-12-14T16:11:06 local; full-suite verification, measurements, this SUMMARY). The prior session's turn ended after the Task 2 commit, before the SUMMARY - this continuation agent ran the remaining verification and wrote this file; no implementation was redone.
- **Tasks:** 2/2
- **Files modified:** 5 (the plan's 4 + `graphsync_dagsyncer.cpp` via the Rule 1 fleet-found fix)
- **Commits:** 2 in SuperGenius on `dev_prioritizeroute` (measured `git rev-list --count ac199048f..HEAD`); the SUMMARY metadata commit lands separately at the root repo
- **Actuals vs estimate:** 12,930 tokens of realized diff against the plan's 70,000-token low-confidence estimate - the fleet file landed at 840 lines where the estimate priced the full authoring loop including the wire-order investigation

## Accomplishments

- **Task 1 (accessor + scaffold + failover credit):** `GlobalDB::GetDagSyncer()` in globaldb.hpp/.cpp - the sole planned production API addition, declared and documented exactly like the `GetCRDTDataStore()` precedent (returns the already-concrete `m_dagSyncer`, null only before Init; the construction site untouched). The fleet scaffold copies the erase-suite `NodeCollection` recipe verbatim (move-only node struct, per-test base paths under the binary directory, `makeNode` wiring with `Start(0, {}, "0.0.0.0", {"127.0.0.1"})` and the scheduler on the pubsub asio context, one-direction `connectNodes` with the 10 s connectedness wait, `stopGlobalDBNode` teardown order - D-09 "just do what other tests do"). Undialability is fabricated (D-08): `makePeerId` builds a deterministic sha256 multihash PeerId, `makeUnroutableAddress` returns `/ip4/127.0.0.2/tcp/9` - a well-formed multiaddress whose TCP dial is refused immediately. `FailoverCreditRealSwarm` proves ATTR-01/ATTR-02 in the real swarm: dead route first, live announcement second, convergence through the live peer, `blocks_served >= 1` on the live peer only, `dial_attempts >= 1` on the fabricated one (genuinely tried first), `ever_connected == false` on it forever.
- **Task 1 (Rule 1, fleet-found - the deviation that mattered):** the fleet's first run failed with `blocks_served == 0` on the live peer, exposing a real production race: the vendored graphsync client processes a message's responses BEFORE its data (peer_context.cpp `onReaderEvent`), so the SUCCESS terminal (RS_FULL_CONTENT) notify arrives BEFORE the block it announces - and the pre-01-04 teardown-on-any-terminal discarded the attribution entry before the block could credit the arming peer. The fix is three coordinated pieces: (1) success terminals keep the entry armed (`isTerminal( code ) && code != RS_FULL_CONTENT`); (2) `BlockReceivedCallback` tears the entry down generation-matched right after recording its credit (post-credit teardown); (3) the loop-side COMPLETED credit is gated on the block actually being in hand, and now runs AFTER the cache grabs instead of before. Failure terminals keep the immediate teardown. Result: exactly-once serve counting on every path - proven by the fleet AND the unchanged 22/22 unit fixture.
- **Task 2 (child routes):** `ChildRoutesRealSwarm` - a three-deep put chain (every delta links the current head, so the head carries the children as links), fabricated dead route first for the ROOT only, and the observable contract: a child CID's route entries lead with the live serving peer, the whole chain converges (values applied, blocks persisted, head sealed and recorded), `blocks_served >= 3` exactly-once on the live peer, `dial_attempts == 0` on the fabricated peer. The test documents its honest real-swarm shape: cached announcements redeliver on mesh join, so child fetches run before the head's own fetch and the live peer's accumulated serve credit resolves the head through the advisory ordering (REL-02's demotion by design) - the genuine route-first failover dial is the first test's proof.
- **Task 2 (end-to-end bounded dials):** `EndToEndConvergenceBoundedDials` - three nodes (publisher, joiner, second live peer); the joiner starts with ONLY the fabricated dead route, injected through the broadcaster's public `AddSingleCIDInfo` (PeerId bytes + unroutable address + fetch trigger). The `BlacklistBackoffGuard` RAII guard (plan 01-01's header, the only override in play) compresses the backoff to a flat 100 ms so ladder releases are observable inside the test window. The joiner dials the dead peer (observed), the first ladder retry re-dials it after the backoff release (observed, `backoff_attempts` grows), then the live routes arrive via both live peers' broadcasts, the root job flips back to PENDING, and the joiner converges - head map equality with the publisher. The documented bound: `2 <= dial_attempts <= 4` (initial + at most 2 ladder steps + 1 convergence-pass redial), observed steady count 2 because the advisory ordering scores the failures-only fabricated peer 0.0 against the unknown live peers' 0.5 - the convergence pass never reaches the dead one. Escalation never resets: `backoff_attempts` strictly grows across the window; `failures >= 2`; `ever_connected` stays false.

## Task Commits (all in SuperGenius on `dev_prioritizeroute`)

1. **Task 1: GetDagSyncer accessor + fleet scaffold + real-wire-order fix + FailoverCreditRealSwarm** — `85bef9e68` (feat) — globaldb.hpp/.cpp accessor (+15 lines), the graphsync_dagsyncer.cpp wire-order fix (65 lines), the fleet file's first 525 lines, the CMake registration; verified at commit time: FailoverCreditRealSwarm green (553 ms), graphsync unit suite 22/22, crdt_test 100% (39.9 s)
2. **Task 2: ChildRoutesRealSwarm + EndToEndConvergenceBoundedDials** — `3beb0a5ce` (test) — the fleet file's remaining 315 lines (both scenarios + the bounded-dials bound documentation); verified by the orchestrator: `GlobaldbReliabilityTest.*` 3/3 passed (7.6 s)

**Plan metadata:** the SUMMARY/docs commit lands separately at the root repo (this continuation session).

## Verification Evidence

- Build: `cmake --build ... --target globaldb_integration_test` clean at Task 1 (per the prior session's commit record); Task 2 added test-only lines to the same file - no rebuild issues surfaced.
- Prior session (orchestrator-verified, not re-run per the handoff): `globaldb_integration_test.exe --gtest_filter=GlobaldbReliabilityTest.*` → **3/3 PASSED in 7.6 s** (FailoverCreditRealSwarm, ChildRoutesRealSwarm, EndToEndConvergenceBoundedDials).
- This continuation session, full-suite regression:
  - `ctest --test-dir "W:/gnus/GeniusNetwork/SuperGenius/build/Windows/Debug" -C Debug -R "globaldb_integration_test" --output-on-failure` → **100% tests passed, 0 failed out of 1** (95.24 s) - the pre-existing integration + erase cases plus the 3 new fleet scenarios in one target.
  - `graphsync_dagsyncer_test.exe` full suite → **22/22 PASSED** (31.0 s) - the exactly-once credit fix preserves every unit-level behavior (the 10 plan-01 tests, 10 plan-02 tests, 2 plan-03 tests).
  - `crdt_test.exe --gtest_filter=CrdtDatastoreSyncHealthTest.*` → **5/5 PASSED** (6.5 s) - the targeted re-check that the accessor and the graphsync fix disturb nothing in the datastore health path (full crdt_test was covered by ctest in plan 01-03).
- Prohibition checks against the plan diff (`ac199048f..HEAD`): the globaldb.hpp diff contains exactly one accessor declaration and no proto/RPC change; no hardcoded listen port other than 0 in the fleet's `Start` calls (the only other port literal is the fabricated `/ip4/127.0.0.2/tcp/9`, which is the D-08 unroutable address itself, not a listener); the dead peer exists only as `AddRoute`/`AddSingleCIDInfo` arguments - no process or infrastructure represents it; the only backoff override is the `BlacklistBackoffGuard` RAII header's constructor (no manual set/reset pair); the diff touches no path under `thirdparty/`; pre-existing dirt in both repos left untouched (SGProcessingManager/docs/test-data in SuperGenius, submodule pointers + untracked files at root).

## Files Created/Modified

- `SuperGenius/src/crdt/globaldb/globaldb.hpp` — the `GetDagSyncer` declaration beside `GetCRDTDataStore` with the observation-accessor Doxygen
- `SuperGenius/src/crdt/globaldb/globaldb.cpp` — the `GetDagSyncer` definition returning `m_dagSyncer`
- `SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp` — the Rule 1 real-wire-order fix: the success-terminal teardown exception (`code != RS_FULL_CONTENT`), the post-credit teardown in `BlockReceivedCallback`, and the block-in-hand gate on the loop-side COMPLETED credit (credit now after the cache grabs)
- `SuperGenius/test/src/crdt/globaldb_reliability_test.cpp` — the 840-line fleet: `NodeCollection` (erase recipe verbatim), the `GraphsyncDAGSyncerTest` friendship bridge (read-only `RouteOrderFor`/`KeyOfPeer`), `makePeerId`/`makeUnroutableAddress` (D-08), the snapshot helpers, and the three scenarios
- `SuperGenius/test/src/crdt/CMakeLists.txt` — `globaldb_reliability_test.cpp` appended to the `globaldb_integration_test` target with the plan-tagged comment

## Decisions Made

See `key-decisions` in the frontmatter; the load-bearing ones:

- **The wire-order fix is a Rule 1 auto-fix, not scope creep.** The plan's prohibition fixed the observability surface ("the globaldb.hpp diff contains exactly one accessor declaration; no proto or RPC change") - the fix adds no observability surface, it repairs a correctness race in the attribution lifecycle the fleet was built to prove. Its blast radius is the credit/teardown sequencing the unit suite already pinned: 22/22 unchanged.
- **The friendship bridge adds zero production surface.** The plan forbade production changes beyond the accessor, but the fleet needs the route-key ORDER (which peer leads a route list) and the PeerId→registry-key lookup - both private with no public getter. The production header's existing `friend class GraphsyncDAGSyncerTest;` declaration (the plan-01 unit suite's befriend-by-name) already names the class; the fleet defines a read-only test-side class with exactly that name. No header edit, no mutator, nothing to regress.
- **The bounded-dials bound is an interval, not a count.** Research Open Question 3 asked for the assertion shape; the resolution documents the ladder arithmetic in the test comment (initial + 2 ladder steps + 1 convergence-pass redial = ceiling 4) and asserts `2 <= n <= 4` with the floor as the observed genuine-try proof - robust against timing jitter in which ladder steps fire before the live routes land.

## Deviations from Plan

### Auto-fixed Issues

**1. [Rule 1 - Bug] Attribution teardown raced the vendored client's status-before-block wire order**
- **Found during:** Task 1 (the fleet's own first green-path attempt - `FailoverCreditRealSwarm` failed with `blocks_served == 0` on the live peer)
- **Issue:** The vendored graphsync client processes responses before data and defers block delivery (`peer_context.cpp onReaderEvent`), so the SUCCESS terminal (RS_FULL_CONTENT) notify arrived BEFORE the block it announced; the pre-01-04 teardown-on-any-terminal discarded the attribution entry before `BlockReceivedCallback` could credit the serving peer.
- **Fix:** Success terminals keep the entry armed; `BlockReceivedCallback` credits then tears down generation-matched; the loop-side COMPLETED credit requires the block in hand and runs after the cache grabs. Failure terminals keep the immediate teardown.
- **Files modified:** `SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp` (not in the plan's `files_modified` - the sole file-list deviation; documented here and in the Task 1 commit message)
- **Commit:** `85bef9e68`

**2. [Rule 1 - Bug] Loop-side COMPLETED credit could double-count after the wire-order fix**
- **Found during:** Task 1 (the same fleet failure's second half)
- **Issue:** With success terminals no longer tearing the entry down, "still armed at COMPLETED" no longer proves "callback never credited" - the getNode loop's loop-side serve credit would have fired a second credit for the same block.
- **Fix:** The block-in-hand gate (credit only when the cache grabs actually return the node) plus the callback's post-credit teardown make the two credit paths mutually exclusive per block.
- **Files modified:** `SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp`
- **Commit:** `85bef9e68`

No other deviations - the fleet topology, D-08/D-09 constructions, accessor shape, and CMake registration followed the plan exactly.

## Known Stubs

None.

## Self-Check: PASSED

- Created files exist: `SuperGenius/test/src/crdt/globaldb_reliability_test.cpp` FOUND.
- Commits exist in SuperGenius on `dev_prioritizeroute`: `85bef9e68`, `3beb0a5ce` — both FOUND in `git log`; HEAD is `3beb0a5ce` as handed off.
- All 5 modified files confirmed in the measured diff `ac199048f..HEAD` (912 insertions / 12 deletions).
- All three verification runs of this session green (ctest 100%, graphsync fixture 22/22, sync-health filter 5/5).
