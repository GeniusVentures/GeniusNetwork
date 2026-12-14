---
phase: 01-implementation
plan: 01
subsystem: crdt
tags: [graphsync, dagsync, attribution, backoff-ladder, gtest, fake-double, libp2p]

# Dependency graph
requires: []
provides:
  - Per-CID serving-peer attribution map (arm/pre-check/generation-guarded teardown) inside GraphsyncDAGSyncer
  - Credit retarget - RecordSuccessfulConnection / ClearCIDFailure / child AddRoute land on the peer whose accepted request armed the CID
  - Error::IN_FLIGHT_BLOCKED fail-fast terminal for vendored one-in-flight rejections (D-01/D-02/D-03 v0 counter)
  - Per-peer verification counters v0 (dial_attempts / dial_failures / blocks_served) with per-event debug log lines (P12/OBS-01)
  - Pure snapshot accessors GetPeerStatsSnapshot / GetBlacklistSnapshot / GetSkipReasonCounters (P13-safe reads)
  - Injectable test seam: trailing SteadyClockFn ctor parameter + FakeGraphsync + ManualClock + BlacklistBackoffGuard
  - graphsync_dagsyncer_test target (10 logic-level tests) for plans 02-04 to extend
affects: [02-statistics, 03-ordering-observability, 04-fleet-integration, dagsync-reliability]

actuals:
  tokens: 27172   # chars/4 over the realized SuperGenius diff (108,689 chars; prior-session Task 1 edits included)
  tasks: 3
  commits: 4      # MEASURED: git rev-list --count f2910281031a6cd2b4ebc3d264d44480f113b07e..HEAD

plan_head_before: f2910281031a6cd2b4ebc3d264d44480f113b07e
plan_head_after: 2104e56e41302f3f0f5acf52f4ccbe078d52d541

tech-stack:
  added: []          # zero new packages - in-repo C++ against vendored pins
  patterns:
    - One-map-one-mutex self-locking leaf helpers extended to the attribution map, peer-stats table, and skip counters
    - Test double implementing the vendored 4-virtual Graphsync interface (no production constructor change beyond the trailing clock)
    - CID-specific request counting in multi-part scenario tests (global log size races across parts)

key-files:
  created:
    - SuperGenius/test/src/graphsync/blacklist_backoff_guard.hpp
    - SuperGenius/test/src/graphsync/manual_clock.hpp
    - SuperGenius/test/src/graphsync/fake_graphsync.hpp
    - SuperGenius/test/src/graphsync/fake_graphsync.cpp
    - SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp
  modified:
    - SuperGenius/src/crdt/graphsync_dagsyncer.hpp
    - SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp
    - SuperGenius/test/src/graphsync/CMakeLists.txt

key-decisions:
  - "RequestNode carries the arm-time generation as a private parameter so the progress-callback lambda can teardown generation-matched without exposing attribution internals"
  - "Rejected requests tear down their (just-armed) entry via the existing terminal-notify path - the request never flew, so no late delivery can arrive for it"
  - "The wait-loop state-miss branch consults GetRequestStatus BEFORE any blame call; RS_REJECTED_LOCALLY returns IN_FLIGHT_BLOCKED with the counter, everything else stays byte-identical"
  - "Zombie test uses a pre-existing expired blacklist entry (RAII-guarded 100 ms flat override) so the late-delivery credit's ever_connected flip is observable; 150 ms sleeps hold the IsOnBlackList expiry-bump gaps above the override"
  - "FailoverCredit/Zombie scenarios are deterministic by construction: the fake's getRequestState is CID-keyed ground truth, so the pre-check and credit assertions never depend on loop observation timing"

patterns-established:
  - "FakeGraphsync scripting surface (deliverBlock/completeRequest/failRequest/failStaleRequest/setRejectNext/silentCleanup/requestLog) - the seam every later dagsync logic test builds on"
  - "BlacklistBackoffGuard RAII for the process-global SetBlacklistBackoffTimeoutForTest seam (roadmap constraint satisfied)"
  - "ManualClock + trailing SteadyClockFn ctor parameter - hermetic timing state for stats recency (D-06/D-07)"

requirements-completed: [VEND-01, VEND-02, ATTR-01, ATTR-02, ATTR-03, OBS-01]

coverage:
  - id: D1
    description: "Armed request to served block credits the arming peer (failover + zombie late-delivery), with the dead/retry peer never gaining ever_connected"
    requirement: VEND-01
    verification:
      - kind: unit
        ref: "SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp#FailoverCreditLivePeerServed"
        status: pass
      - kind: unit
        ref: "SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp#ZombieLateDeliveryCreditsArmingPeer"
        status: pass
    human_judgment: false
  - id: D2
    description: "Unattributable blocks stored without credit/route mutation/stats; stale entries torn down generation-matched on terminal statuses only"
    requirement: VEND-02
    verification:
      - kind: unit
        ref: "SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp#UnsolicitedBlockStoredWithoutCredit"
        status: pass
      - kind: unit
        ref: "SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp#StaleEntryTeardownOnTerminalStatus"
        status: pass
      - kind: unit
        ref: "SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp#GenerationMismatchDoesNotTearDown"
        status: pass
    human_judgment: false
  - id: D3
    description: "Vendored-request rejections fail fast with Error::IN_FLIGHT_BLOCKED and never blame the target peer (pre-check, outright rejection, mid-wait rejection)"
    requirement: VEND-01
    verification:
      - kind: unit
        ref: "SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp#InFlightBlockedFailsFastWithoutBlame"
        status: pass
    human_judgment: false
  - id: D4
    description: "Child routes of a served block point at the actual serving peer (registry PeerId), never the route-first-entry peer"
    requirement: ATTR-03
    verification:
      - kind: unit
        ref: "SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp#ChildRoutesTargetServingPeer"
        status: pass
    human_judgment: false
  - id: D5
    description: "Backoff ladders asserted arithmetically (10s->30min never-connected, 5s->30s ever-connected after real credit reset), RS_TIMEOUT never blacklists, snapshot reads are pure"
    requirement: ATTR-02
    verification:
      - kind: unit
        ref: "SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp#LadderEscalationNeverConnected"
        status: pass
      - kind: unit
        ref: "SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp#LadderEscalationEverConnected"
        status: pass
      - kind: unit
        ref: "SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp#RSTimeoutDoesNotBlacklist"
        status: pass
    human_judgment: false
  - id: D6
    description: "Per-peer verification counters (dial_attempts/dial_failures/blocks_served) ship atomically with the credit retarget, each with a debug log line, readable via GetPeerStatsSnapshot"
    requirement: OBS-01
    verification:
      - kind: unit
        ref: "SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp#FailoverCreditLivePeerServed (stats assertions on both peers)"
        status: pass
    human_judgment: false
  - id: D7
    description: "Existing erase-fleet regression: the credit retarget does not break the real BlockReceivedCallback path"
    verification:
      - kind: integration
        ref: "ctest --test-dir SuperGenius/build/Windows/Debug -C Debug -R 'crdt_test|globaldb_integration_test' -> 2/2 passed (34.4 s / 88.2 s)"
        status: pass
    human_judgment: false

duration: 35min
completed: 2026-12-14
status: complete
---

# Phase 01 Plan 01: Attribution-Carry Core Summary

**Per-CID serving-peer attribution map with a FakeGraphsync/ManualClock test seam: block credit now lands on the peer whose accepted request armed the CID (failover and zombie late-delivery included), rejections fail fast without peer blame, and the ladders/RS_TIMEOUT rules are pinned arithmetically — 10/10 logic-level tests green plus green crdt/globaldb regression.**

## Performance

- **Duration:** 35 min (continuation session; Task 1 edits were already on disk from an interrupted prior session — verified, fixed, and built rather than re-derived)
- **Started:** 2026-12-14T18:15:04Z
- **Completed:** 2026-12-14T18:49:38Z
- **Tasks:** 3/3
- **Files modified:** 8 (3 production/test-registration, 5 new test-tree assets)
- **Commits:** 4 in SuperGenius (measured `git rev-list --count f2910281031a6cd2b4ebc3d264d44480f113b07e..HEAD`)

## Accomplishments

- **The root-cause fix landed:** `BlockReceivedCallback` credits `LookupAttribution(cid)`'s arming peer instead of the `GetRoute(cid)` first-entry guess — under failover the dead peer can no longer fabricate `ever_connected` (the 86-dials/hour treadmill), and child routes propagate to the actual server (ATTR-01/ATTR-03).
- **The zombie window is now safe and measurable:** the entry survives budget abandonment so a late delivery still credits the arming peer (SC#1, `ZombieLateDeliveryCreditsArmingPeer`, real 20.5 s budget), retries while the zombie lives fail fast with `Error::IN_FLIGHT_BLOCKED` + the D-03 counter, and rejections never blame a peer they did not dial (D-01/D-02).
- **Verification counters shipped atomically with the fix** (P12/OBS-01): `dial_attempts`/`dial_failures`/`blocks_served` per peer, one debug log line per event class, plus pure snapshot accessors the health rollup (plan 03) can read without the P13 observer effect.
- **The injectable seam exists for the whole milestone:** `FakeGraphsync` + `ManualClock` + trailing `SteadyClockFn` ctor parameter + `BlacklistBackoffGuard` — production call site `globaldb.cpp:346` untouched (3-argument form), `thirdparty/` untouched.

## Task Commits

1. **Task 1: Tracer — armed request to served block to credit on the serving peer** — `5dd5301ee` (feat)
2. **Task 2 RED: six attribution safety-rule tests** — `5d93ad4b3` (test) — RED on the rejected-request path (wait-loop state-miss branch blacklisted the never-dialed peer and failed over with ROUTE_NOT_FOUND)
3. **Task 2 GREEN: rejected requests fail fast without peer blame** — `6a98d2803` (feat)
4. **Task 3: ladder escalation, RS_TIMEOUT exclusion, snapshot purity + regression** — `2104e56e4` (test)

All four in the SuperGenius repo on `dev_prioritizeroute`. SUMMARY metadata commit lands separately at the root repo on `dev_persisprocresults`.

## Verification Evidence

- Build: `cmake --build ... --target graphsync_dagsyncer_test` — clean (after the Rule-1 fixes below); `crdt_test` + `globaldb_integration_test` targets also build clean.
- Unit suite: **10/10 passed** (`FailoverCreditLivePeerServed`, `InFlightBlockedFailsFastWithoutBlame`, `UnsolicitedBlockStoredWithoutCredit`, `StaleEntryTeardownOnTerminalStatus`, `GenerationMismatchDoesNotTearDown`, `ChildRoutesTargetServingPeer`, `LadderEscalationNeverConnected`, `LadderEscalationEverConnected`, `RSTimeoutDoesNotBlacklist`, `ZombieLateDeliveryCreditsArmingPeer`), full-suite run 22.9 s with the zombie test paying its documented real 20.5 s budget expiry.
- Plan Task 2 verify filters: 5-test filter green; zombie filter green and ≥ 15 s (20.5 s — the budget expiry was not bypassed).
- Plan Task 3 verify filters: `Ladder*` + `RSTimeoutDoesNotBlacklist` — 3/3 green.
- Regression: `ctest -R "crdt_test|globaldb_integration_test"` — **100% tests passed, 0 tests failed out of 2** (crdt_test 34.4 s, globaldb_integration_test 88.2 s).
- Constraint checks: `globaldb.cpp:346` still constructs with 3 arguments; no path under `thirdparty/` appears in the SuperGenius diff (`f291028..2104e56` touches exactly the plan's eight files); no submodule pointer staged at root; pre-existing dirt (SGProcessingManager/docs/test-data in SuperGenius; submodule pointer drift + untracked logs at root) left untouched.

## Files Created/Modified

- `SuperGenius/src/crdt/graphsync_dagsyncer.hpp` — SteadyClockFn alias + trailing ctor parameter, `AttributionEntry`, `PeerReliabilityStats`, `BlacklistSnapshot`, `SkipReasonCounters`, `Error::IN_FLIGHT_BLOCKED`, two new mutable map+mutex pairs, pure snapshot accessors, leaf-helper declarations
- `SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp` — arm/pre-check/fail-fast in getNode, generation-extended RequestNode callback teardown, wait-loop COMPLETED/FAILED teardown (budget/in-progress branches deliberately keep the entry), BlockReceivedCallback credit retarget + unsolicited rule, stats v0 record sites, RS_REJECTED_LOCALLY distinction in the state-miss and IN_PROGRESS branches
- `SuperGenius/test/src/graphsync/CMakeLists.txt` — `addtest(graphsync_dagsyncer_test ...)` with the whole-archive link closure copied from `pubsub_graphsync_test`
- `SuperGenius/test/src/graphsync/fake_graphsync.hpp` / `.cpp` — the Graphsync test double (scripted states, captured block callback, request log, rejection notify)
- `SuperGenius/test/src/graphsync/manual_clock.hpp` — injected steady-clock source
- `SuperGenius/test/src/graphsync/blacklist_backoff_guard.hpp` — RAII guard for the process-global backoff override
- `SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp` — the 10-test logic-level suite

## Decisions Made

- `RequestNode` gained a private `attribution_generation` parameter (instead of capturing the generation in getNode's scope) so the progress-callback lambda owns the request-scoped teardown link — the production call surface (`globaldb.cpp:346`) stays source-compatible.
- The rejected-request path tears down the just-armed entry through the existing terminal-notify teardown: the request never flew, so no late delivery can exist for it — no new teardown site needed.
- `BlackListPeer` records `dial_failures` via a new `FindPeerKey` reverse lookup rather than changing its PeerId-facing signature; it fires only on the `IsConnectionFailureStatus` allowlist path, so RS_TIMEOUT stays excluded from the counter by construction.
- The zombie/ever-connected tests take 150 ms sleeps around `IsOnBlackList` observations because the expiry branch rewrites the entry timestamp on every expired check — held above the guard's 100 ms flat override, the gaps are deterministic.
- Test wait conditions count requests per CID instead of global log size — earlier scenario parts' retry requests already occupy the global log, which made later parts' waits pass prematurely (found while debugging the mid-wait rejection scenario).

## Deviations from Plan

### Auto-fixed Issues

**1. [Rule 1 - Bug] `attribution_generation_` was not `mutable` (compile error C3490)**
- **Found during:** Task 1 verify (the interrupted prior session's build failure)
- **Issue:** `ArmAttribution` is a const leaf helper; the generation counter it increments was declared non-mutable, so the build failed — the binary was never produced by the prior session.
- **Fix:** `mutable uint64_t attribution_generation_ = 0;` in the member block.
- **Files modified:** `src/crdt/graphsync_dagsyncer.hpp`
- **Commit:** `5dd5301ee`

**2. [Rule 1 - Bug] FakeGraphsync did not compile: unresolvable `Subscription` + parameter mismatch**
- **Found during:** Task 1 verify
- **Issue:** The vendored Graphsync surface re-exports `Subscription` only at ITS namespace scope (`sgns::ipfs_lite::...`), which unqualified lookup from `sgns::crdt` cannot see (C3646 unknown override specifier); and the out-of-line `makeRequest` definition took the CID by value while the declaration takes it by reference (C2511).
- **Fix:** Class-scope `using Subscription = libp2p::protocol::Subscription;` (exactly the production header's convention) + `FakeGraphsync::Subscription` qualified return type in the .cpp + by-reference CID parameter.
- **Files modified:** `test/src/graphsync/fake_graphsync.hpp`, `test/src/graphsync/fake_graphsync.cpp`
- **Commit:** `5dd5301ee`

**3. [Rule 3 - Blocking] Windows build-blocking include-order and macro collisions in the test file**
- **Found during:** Task 1 verify
- **Issue:** `testutil/wait_condition.hpp` → `color_support.hpp` includes `<windows.h>`, which pulls WinSock.h (v1) before Boost.Asio (C1189) and defines the `ERROR` macro that clobbers `soralog::Level::ERROR`.
- **Fix:** `#include <boost/asio/io_context.hpp>` before anything that pulls windows.h (the `globaldb_erase_test.cpp` ordering discipline), and `soralog::Level::ERROR_` (the enum's real name — soralog sidesteps the macro).
- **Files modified:** `test/src/graphsync/graphsync_dagsyncer_test.cpp`
- **Commit:** `5dd5301ee`

**4. [Rule 1 - Bug] Test-race corrections found while driving the Task 2 GREEN cycle**
- **Found during:** Task 2 GREEN
- **Issue:** (a) multi-part scenarios waited on the GLOBAL request-log size, which earlier parts' requests already satisfied — scripting fired into an empty callback vector; (b) the zombie/ever-connected credit flows were defeated by the `IsOnBlackList` expiry-bump (each expired check rewrites the timestamp, so a blacklist-gate check milliseconds before delivery left the peer "blacklisted" at the credit site).
- **Fix:** CID-specific request counting in the wait conditions; 150 ms sleeps holding the bump gaps above the 100 ms flat override; the zombie test additionally asserts the never-dialed retry peer keeps default state (no stats entry at all).
- **Files modified:** `test/src/graphsync/graphsync_dagsyncer_test.cpp`
- **Commit:** `6a98d2803`

### Auth Gates

None.

### Out-of-scope discoveries

None — no deferred-items file needed; pre-existing repo dirt was left alone per the scope guards.

## Known Stubs

None — no placeholder logic shipped; every credit/stats/teardown path is wired and covered.

## Threat Flags

None — no security-relevant surface beyond the plan's threat model. The register's mitigations landed as specified: unsolicited blocks cannot farm credit (T-01-01, `UnsolicitedBlockStoredWithoutCredit`), attribution writes are one-mutex leaf helpers (T-01-02), zombie entries are generation-guarded and request-scoped (T-01-03), and the route-guess miscredit class is gone (T-01-04, `ever_connected==false` asserted on dead/retry peers).

## Notes for the Next Plan (02-statistics)

- `GetPeerStatsSnapshot()` and `GetBlacklistSnapshot()` are the P13-safe read seams for decay/score/health work; `skip_counters_` is the D-03 counter to extend with no-route / all-peers-exhausted classes.
- `steady_now_` is the injected clock the idle horizon and recency decay should read (never the getNode budget or the blacklist/cid_failures timestamps — those stay on their current sources per research scope discipline).
- The fake's `failStaleRequest` + `silentCleanup` scripting surface exists specifically for stale-generation and vanished-request scenarios; reuse it before inventing new fakes.

## Self-Check: PASSED

All eight SuperGenius files exist on disk; the SUMMARY exists at the planned path; all four task commits (`5dd5301ee`, `5d93ad4b3`, `6a98d2803`, `2104e56e4`) are present in the SuperGenius repo on `dev_prioritizeroute`; the plan diff deletes no tracked files.
