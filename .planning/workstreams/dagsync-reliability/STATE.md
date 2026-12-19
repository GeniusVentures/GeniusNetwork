---
gsd_state_version: "1.0"
milestone: v2.4
milestone_name: DAG Sync Reliability with Undialable Peers
current_phase: 03
current_phase_name: Live Validation
current_plan: 2
status: verifying
stopped_at: Completed 03-02-PLAN.md - VAL-01 verdict all SCs PASS; phase ready for verification
last_updated: "2026-12-19T01:54:51.030Z"
last_activity: 2026-12-16
last_activity_desc: Phase 03 execution started
state_head: 59e023a3ed1b372f56911281948772837af29f55
progress:
  total_phases: 3
  completed_phases: 2
  total_plans: 12
  completed_plans: 12
---

# Project State

## Current Position

Phase: 03 (Live Validation) — EXECUTING
Plan: 2 of 2
Status: Phase complete — ready for verification
Last activity: 2026-12-16 — Phase 03 execution started

## Progress

**Phases Complete:** 2 / 3
**Current Plan:** 2

## Session Continuity

**Last session:** 2026-12-19T01:54:50.965Z

**Stopped At:** Completed 03-02-PLAN.md - VAL-01 verdict all SCs PASS; phase ready for verification
**Resume File:** None

## Performance Metrics

| Plan | Duration | Tasks | Files |
|------|----------|-------|-------|
| Phase 1 P01-01 | 35min | - tasks | - files |
| Phase 1 P01-02 | 20min | - tasks | - files |
| Phase 1 P01-03 | 20min | - tasks | - files |
| Phase 1 P01-04 | 50min | - tasks | - files |
| Phase 1 P01-05 | 24min | - tasks | - files |
| Phase 1 P01-06 | 23min | - tasks | - files |
| Phase 2 P01 | 30min | - tasks | - files |
| Phase 2 P02 | 17min | - tasks | - files |
| Phase 2 P03 | 45min | 3 tasks | 4 files |
| Phase 2 P04 | 80min | 3 tasks | 8 files |
| Phase 03 P01 | 50h (operator-paced, multi-session) | 3 tasks | 13 files |
| Phase 03 P02 | 85min | 3 tasks | 10 files |

## Decisions

- [Phase 1]: RequestNode carries the arm-time generation as a private parameter so the progress-callback lambda can teardown generation-matched without exposing attribution internals
- [Phase 1]: Rejected requests tear down their just-armed entry via the existing terminal-notify path - the request never flew, so no late delivery can arrive for it
- [Phase 1]: The wait-loop state-miss branch consults GetRequestStatus BEFORE any blame call; RS_REJECTED_LOCALLY returns IN_FLIGHT_BLOCKED with the counter, everything else stays byte-identical
- [Phase 1]: Zombie test uses a pre-existing expired blacklist entry (RAII-guarded 100 ms flat override) so the late-delivery credit ever_connected flip is observable
- [Phase 1]: FailoverCredit and Zombie scenarios are deterministic by construction - the fake getRequestState is CID-keyed ground truth, so pre-check and credit assertions never depend on loop observation timing
- [Phase 1]: Failure-then-serve seeding uses the loop-side COMPLETED credit (setRequestState, no terminal notify): the io-thread credit site gates on IsOnBlackList but the loop-side path does not, giving the true SC#3 ordering with zero real-time waits
- [Phase 1]: Blacklist-release pacing in ordering tests rides the getNode wait loop 100 ms CV polls - no sleep_for anywhere in the new plan 01-02 tests
- [Phase 1]: Sole-route unfetchability guard asserts dial_failures==1 but not blocks_served: the fetch succeeding is the guard point; asserting blocks_served would couple the test to io-credit gate behavior
- [Phase 1]: No-route detection rides GetRouteKeys own failure contract (fails only when zero route entries existed), so the loop terminal after a non-empty route_keys walk is ALL_ROUTES_EXHAUSTED unconditionally - stronger than the skip-counter heuristic
- [Phase 1]: MarkJobFailedLocked overwrites the record error only when the passed reason is non-empty - a mid-processing failure increments attempts without clobbering a previously captured reason
- [Phase 1]: Datastore-to-dagsyncer access uses null-guarded dynamic_pointer_cast downcasts (not base-interface virtuals) - CustomDagSyncer fixtures skip the rollup gate with zero observable effect
- [Phase 1]: Fleet-found Rule 1 fix: vendored graphsync client processes responses before data (SUCCESS terminal notify arrives BEFORE the announced block), so success terminals keep the attribution entry armed; failure terminals keep immediate teardown - teardown gate is isTerminal(code) and code != RS_FULL_CONTENT
- [Phase 1]: Exactly-once serve counting is a two-sided gate: BlockReceivedCallback tears down generation-matched right after its credit, and the loop-side COMPLETED credit requires the block actually in hand - valid for this deployment one-block-per-request pattern
- [Phase 1]: Fleet route-list ordering is staged deterministically (publisher seeds while joiner offline, fabricated dead route first, live route via explicit announcement) - never raced
- [Phase 1]: CR-01 fix: the armed attribution entry is the admission proof, not the blacklist state at delivery time - removing the callback-side re-check cannot re-open credit farming (unsolicited rule untouched, T-01-01 defense holds)
- [Phase 1]: CR-04 fix: getNode sorts over ONE GetPeerStatsSnapshot copy with ONE steady_now read - capture-less value comparator restores strict weak ordering by construction
- [Phase 1]: CR-03 fix: the give-up transition owns its own cv notify (inside ScheduleFailedRootRetryLocked, after the counter bump) - every path to GIVEN_UP wakes its waiters; the notify line is the only change in that function
- [Phase 1]: CR-02 fix: one condition widened (FAILED || GIVEN_UP) in the restart branch - given-up roots re-run the exact FAILED recovery sequence; given_up_total is cumulative and never resets
- [Phase 2]: 02-01: The 4-site steady-clock migration landed as ONE atomic commit with the complete test-side conversion sweep (Pitfall 6 ordering honored); static system-clock helpers retired after a fresh grep confirmed zero remaining callers
- [Phase 2]: 02-01: OrderingSortConsumesSingleSnapshot counting assertion 1 -> 7 - CR-04 single-sort-read invariant preserved with every post-migration injected-clock read accounted (1 sort snapshot + 5 RecordCIDFailure epoch reads + 1 admission check)
- [Phase 2]: 02-01: SoleRoute flat-backoff release and 4s CID-suppression elapse both clock-advanced (test now 359 ms); ZombieLateDeliveryCreditsArmingPeer keeps its real ~20 s budget expiry - budget time source deliberately untouched
- [Phase 2]: 02-02: backoff_attempts == 0 asserted as measured ground truth with full derivation in the << message (emplace constructs failures=1, BlacklistEntry inits backoff_attempts=0, the only increment site is IsOnBlackList's expiry branch - never reached)
- [Phase 2]: 02-02: R2 give-up driven by EIGHT ScheduleFailedRootRetryForTest calls after the real failure (the binding parenthetical counts ladder attempts; the real failure placed attempt 1; nine literal seam calls would re-arm a live 5 s retry and make retrying/given_up racy)
- [Phase 2]: 02-02: derived job-scenario counters pinned - skipped_blacklist==0 (seam-driven ladder, no re-fetch observes the blacklisted peer), skipped_cid_suppression==0 (RS_CANNOT_CONNECT is connection-class), budget_exhausted==0, retrying==2/failed==2 (R1+R3 first ladder attempts armed; R2 erased at give-up)
- [Phase 2]: 02-02: ChildRoutesRealSwarm live-peer counts exact by construction (single DAG worker serializes root jobs; cache-first getNode means each chain block dialed+served exactly once)
- [Phase 2]: 02-03: SC#4 verdict rests on BOTH tag-build runs - hosted (49490546405, the probe-blind fallback) and self-hosted (49629884517, after operator commit 60a2cc16e pinned resolve-runners + FB_* fallbacks to self-hosted labels): all 12 Apple leg-instances configure->build->link->install green against test_coldstorage; OSX ctest 148/148 on both self-hosted legs (hosted one-per-leg failures are the multi-node P2P timeout family)
- [Phase 2]: 02-03: the release-create 403 ('Resource not accessible by personal access token') classified operator-side infra with operator agreement (Apple legs judged by build+tests only); fix trail = GITHUB_TOKEN step-level migration: SuperGenius 475aa32bd + 02afc635f (verified pushed via read-only ls-remote), thirdparty bfcec3f + GeniusSDK 421293d (unpushed, operator-owned)
- [Phase 2]: 02-03: Linux test failures classified D-11 pre-existing environmental families identical in both runs (dbus secure_storage 'org.freedesktop.secrets: Operation not permitted' under docker-default enforce; multi_node TIMEOUT_TRANSFER/TIMEOUT_MINT assertWaitForCondition timeouts; live CoinGecko 403) - not plausibly related to an Apple-only linking diff
- [Phase 2]: 02-03: tag test_prioriteroute moved 850e5a14c -> 60a2cc16e between dispatches (run 1 checkout = the carried HEAD 850e5a14c; run 2 checkout = its workflow-only descendant 60a2cc16e) - both satisfy the plan's acceptance criterion
- [Phase 2]: 02-03: iOS supplementary runtime smoke NOT performed (operator choice) - the link+install ceiling (build/iOS set(TESTING OFF), no automated iOS runtime lane) is the complete iOS answer; arm64-simulator legs built+linked+installed green in both runs, resolving the no-precedent caveat
- [Phase 2]: 02-04: operator revised the arbiter route - 'Release Build CI is not needed for this leg, a tag build is good enough' (deferred to PR time with the thirdparty develop catch-up); tag-build run 49629884517 (checkout 60a2cc16e = test-source-identical to final HEAD 02afc635f, the two intervening commits are workflow-only) accepted as the phase-end SC#1 arbiter; PR-time OSX-lane decision answered (b) - the PR's own Release Build CI runs are the D-18 repeat evidence
- [Phase 2]: 02-04: the aarch64-Debug globaldb_integration_test failure (GlobalDBErasePrunedMeshTest.FreshNodeBootstrapsPrunedHistoryServedByFullNode, two 25 s multi-node wait timeouts) classified lane-conditional flakiness in the pre-existing multi-node waitForCondition-timeout family - NOT reproducible locally at f29102810 or 02afc635f (the f29102810 in-tree proof loop executed and restored), the test file byte-identical at both commits, the same suite green on the same runner in Release config; precedent anchored at the exact base commit (run 44603374199's crdt_test flake, d11-baseline.md section 5); no fix engineered (D-11/D-18)
- [Phase 2]: 02-04: the plan's rigid 'absent at f29102810 = milestone-caused' fork does not fit a non-reproducible lane flake (absent at BOTH commits, present on one CI lane only) - the reasoned reclassification is surfaced in the repro log and verdict, never silently applied
- [Phase 2]: 02-04: SC#1 verdict: 146/146 Windows+Release + 148/148 OSX Debug/Release full ctest green, scoped suites green on all four Linux lanes (out-of-scope failures are the documented dbus/CoinGecko/multi-node environmental families), zero skips or suppressions added by the phase's 22-file surface - the phase's commits touch no test-lane configuration
- [Phase 2]: 02-04: erratum recorded - the SuperGenius branch is actually dev_prioritizeroute (with a z; the plan documents consistently misspell it dev_prioriteroute); the restore's first attempt was safely rejected by git and the correctly-spelled checkout followed - no state lost
- [Phase 03-01]: Staged subscription listen + rate-limited forced-broadcast pull fix unblocked fresh-joiner genesis/trust convergence - both operator-directed, verified live (39s READY)
- [Phase 03-02]: VAL-01 verdict: all four SCs PASS quantified - hub earns all serve credit, dead peers zero; treadmill gone (0 dials final session); rollups 60s cadence zero-failure; no-route flood zero. Fix loop not triggered; three operator-directed fixes dispositioned with evidence
