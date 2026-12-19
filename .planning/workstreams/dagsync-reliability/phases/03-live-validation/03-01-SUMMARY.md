---
phase: 03-live-validation
plan: 01
subsystem: dagsync-live-validation
tags: [graphsync, crdt, pubsub, live-session, evidence, windows]

requires:
  - phase: 02-testing-integration-hardening
    provides: CI-green dev_prioriteroute code, scoped test suites, D-26 baseline evidence copies
provides:
  - Measured D-26 baseline comparator (evidence/d26-baseline-measurement.md) reproducing all six raw counts exactly
  - Release evidence binary with captured provenance (build transcripts, thirdparty currency check, ABI probe)
  - Trimmed live-session evidence set (final READY session + prev-fleet READY gen + 1654 diagnostic + session config + staging record)
  - The milestone's live-form answer: fresh joiner on the real GeniusFunding app resolves blockchain init (GeniusNode READY, 39 s final run) against the real staging fleet - the child-wallet registration path is open
  - Three live-session fix commits on dev_prioriteroute (AddRoute trace demotion, staged subscription listen, rate-limited forced-broadcast pull fix)
affects: [03-live-validation verdict, GeniusFunding registration milestone, fleet broadcast lane]

actuals:
  tokens: 30000
  tasks: 3
  commits: 6

tech-stack:
  added: []
  patterns:
    - "Trimmed-evidence staging (operator directive): full line families kept, high-volume families bounded with measured totals, full generations preserved uncommitted"

key-files:
  created:
    - .planning/workstreams/dagsync-reliability/phases/03-live-validation/evidence/d26-baseline-measurement.md
    - .planning/workstreams/dagsync-reliability/phases/03-live-validation/evidence/build-supergenius-release.log
    - .planning/workstreams/dagsync-reliability/phases/03-live-validation/evidence/build-geniussdk-release.log
    - .planning/workstreams/dagsync-reliability/phases/03-live-validation/evidence/build-provenance.md
    - .planning/workstreams/dagsync-reliability/phases/03-live-validation/evidence/live-session-sgnslog2.log
    - .planning/workstreams/dagsync-reliability/phases/03-live-validation/evidence/live-session-sgnslog2.old.log
    - .planning/workstreams/dagsync-reliability/phases/03-live-validation/evidence/live-session-1654-diagnostic.log
    - .planning/workstreams/dagsync-reliability/phases/03-live-validation/evidence/session-log_config.json
    - .planning/workstreams/dagsync-reliability/phases/03-live-validation/evidence/live-session-staging.md
    - SuperGenius src/crdt/impl/graphsync_dagsyncer.cpp (trace demotion, operator-directed)
    - SuperGenius src/account/GeniusNode.cpp (staged listen, operator-directed)
    - SuperGenius src/crdt/crdt_datastore.{hpp,cpp} (forced-broadcast pull fix, operator-directed)
  modified: []

key-decisions:
  - "Staged subscription listen (operator direction): FullNode topic subscribes at DB-init with the trust vocabulary enrolled first; processing channel deferred to post-blockchain INITIALIZING_TRANSACTIONS with a RequestHeads backfill - this unblocked genesis (READY against the old flooding fleet on 12/17)"
  - "The operator's 60d46ed41 broadcast change gate required a companion fix: the joiner-directed pull path (RequestHeads -> RequestHeadBroadcast) was silently swallowed; ec513b851 adds a TTL-rate-limited force escape hatch on exactly that path - verified live (39 s READY, fleet idle-past-TTL)"
  - "Evidence staged trimmed, not wholesale (operator directive 2026-12-18): full families kept, Peer stats bounded (62,420 total measured, first/last 20 committed), full generations preserved uncommitted in .planning/tmp"
  - "Fleet processor-mode was the dominant sync-time term (operator finding): is_processor disabled resolved the OOM and collapsed sync to minutes; processors must be producers of announcements only after producer-side fixes"
  - "Genesis rides the AccountMessenger per-block request/response lane; trust/burn confirmation rides FullNode-topic heads - the milestone's convergence requires both lanes healthy"

patterns-established:
  - "In-log proof-line identity chain (config override + new-code families + untouched old-identity mtimes) applied across three operator-paced sessions"
  - "Natural-experiment attribution: consecutive client runs minutes apart against one fleet state isolate gate-vs-window effects without timeline archaeology"

requirements-completed: [VAL-01]

coverage:
  - id: D1
    description: "D-26 baseline measurement re-derived from committed evidence copies with verbatim method"
    verification:
      - kind: other
        ref: "Select-String raw counts reproduce 110/4,086/1,003 and 133/5,958/4,570 exactly (Task 1 gates)"
        status: pass
    human_judgment: false
  - id: D2
    description: "Release evidence binary rebuilt with provenance (transcripts, currency check, ABI probe, milestone string literals)"
    verification:
      - kind: other
        ref: "build gates: real compile output, objdump exports, all four milestone-only literals embedded in the DLL"
        status: pass
    human_judgment: false
  - id: D3
    description: "Operator live session: fresh joiner on the real app resolves blockchain init (GeniusNode READY) with staged trimmed evidence"
    verification:
      - kind: other
        ref: "staged log gates: config-override line, new-code families, READY chain 19:30:37->19:31:16, old-identity mtimes untouched"
        status: pass
    human_judgment: true
    rationale: "The session itself is operator-owned and operator-paced (D-20/D-24); the agent staged and verified evidence but cannot re-run the operator's fleet/app session autonomously"

duration: 50h (operator-paced, multi-session)
completed: 2026-12-18
status: complete
---

# Phase 3 Plan 01: Live-Session Evidence Pipeline Summary

**Fresh joiner on the real GeniusFunding app reached GeniusNode READY against the real staging fleet (final run: 39 s, zero genesis retries, via the rate-limited forced-broadcast pull path) - the child-wallet registration milestone goal is unblocked, with three live-session fix commits and a trimmed multi-generation evidence set committed.**

## Performance

- **Duration:** ~50 h wall-clock (2026-12-16 18:14 -> 2026-12-18 20:33), operator-paced across multiple fleet/app sessions
- **Started:** 2026-12-16T18:14-05:00
- **Completed:** 2026-12-18T20:33-05:00
- **Tasks:** 3 (tracer baseline, Release build lane, operator live session + staging)
- **Files committed:** 13 (evidence + provenance + 3 SuperGenius source files)

## Accomplishments

- D-26 baseline re-derived from the committed copies with all six raw counts reproducing exactly; committed BEFORE any live session existed (the tracer ordering held)
- Release evidence binary rebuilt (SuperGenius INSTALL 1,148 s + GeniusSDK_shared relink) with provenance, ABI probe, and milestone-literal binary identity
- The live session unblocked the milestone goal: blockchain init resolved, TransactionManager READY, registration path open - with the sync-time story decomposed empirically (fleet processor flood = dominant term; broadcast gate + swallowed pull = the late-joiner blocker; both fixed)
- Trimmed multi-generation evidence committed per operator directive, with the full untrimmed generations preserved in the staging area

## Task Commits

1. **Task 1: D-26 baseline measurement (tracer)** - `15ca83b` (docs)
2. **Task 2: Release build lane + provenance** - `5fe5a49` (docs)
3. **Task 3: operator live session + staging** - `2d7d81f` (docs)
4. **Operator-directed deviation commits (SuperGenius, dev_prioriteroute)** - `222506cf6` (AddRoute trace demotion), `fd65bdf40` (staged listen), `ec513b851` (rate-limited forced-broadcast pull fix)

**Plan metadata:** `2d7d81f` root / `ec513b851` SuperGenius

## Files Created/Modified

- `evidence/d26-baseline-measurement.md` - measured comparator (per-peer, per-session, verbatim method)
- `evidence/build-supergenius-release.log` / `build-geniussdk-release.log` / `build-provenance.md` - D-21/D-22 binary identity chain
- `evidence/live-session-sgnslog2.log` (final READY session, trimmed) / `live-session-sgnslog2.old.log` (prev-fleet READY + dead-peer dials, trimmed) / `live-session-1654-diagnostic.log` (blacklist-admission window, trimmed) / `session-log_config.json`
- `evidence/live-session-staging.md` - pointer, generations, proof gates, headline dial table, trim decision, all operator-reported deviations
- SuperGenius: `graphsync_dagsyncer.cpp`, `GeniusNode.cpp`, `crdt_datastore.hpp/.cpp` (the three live-session fixes)

## Decisions Made

See key-decisions frontmatter; all three source commits were operator-directed deviations from the plan's zero-source-change prohibition, each acknowledged at direction time and dispositioned for the 03-02 verdict (D-30 posture: pre-existing broadcast-lane problems surfaced by the live session, not regressions of milestone code).

## Deviations from Plan

### Operator-directed source changes (3)

**1. [operator direction] AddRoute logging demoted to trace (`222506cf6`)**
- Found during: Task 3 live session (12/16)
- Issue: announcement echo re-processed ~9 passes/s; 99.7% of a 1.62 GB log gen; per-call no-op re-adds logged unconditionally
- Fix: trace + level guard; routing logic untouched
- Files: `SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp` | Verification: 0 Added-route lines at debug in all later sessions

**2. [operator direction] Staged subscription listen (`fd65bdf40`)**
- Found during: Task 3 (12/17) - genesis stall analysis
- Issue: Light/full-node wiring had no direct FullNode-topic subscription pre-blockchain; chain data piggybacked on processing-branch walks
- Fix: FullNode listen at INITIALIZING_DATABASE (vocabulary enrolled first, seal contract preserved in comments); processing listen deferred post-blockchain with RequestHeads backfill; accepted caveat documented at the site
- Verification: 12/17 19:48 run READY against the OLD flooding fleet (14 retries, 3 min) - the discriminating natural experiment

**3. [operator direction] Rate-limited forced-broadcast for joiner pulls (`ec513b851`)**
- Found during: Task 3 (12/18) - fresh joiner parked pre-TransactionManager with fleet idle
- Issue: the operator's `60d46ed41` change gate also swallowed the `RequestHeads` -> `RequestHeadBroadcast` response path; gossip mcache TTL is 2 min so late joiners had zero recovery
- Fix: `force_broadcast` escape hatch on the pull path only, per-topic 60 s TTL rate limit, test seam included; heartbeat/write-event lanes stay gated
- Verification: 12/18 19:30 run READY in 39 s with the fleet deliberately idle-past-TTL; zero steady-state overhead added

### Environmental deviations (recorded, none silent)

- Fleet is_processor disabled 12/17 (16 GB OOM -> resolved; "entire crdt synced in a couple minutes"); fleet rebuilt 12/18 with branch commits; RAM stabilized ~500 MB total
- 12/16 ladder-evidence generations rotated away before staging (server-memory debugging restarts); measured numbers preserved in the staging record's table
- Final session ongoing at extraction (operator-decided duration per D-24); convergence depth reduced (JOIN-01/JOIN-02 family, out of scope per D-30)
- Client ran Debug flutter-assets config flow; the staged-copy edit pitfall was resolved by the operator editing the Debug flutter-assets copy directly

**Total deviations:** 3 operator-directed source fixes + 4 environmental, all tracked above. **Impact:** the fixes unblocked the milestone goal itself; none regress phase-1/2 code (scoped suites rebuilt green at final HEAD: exit 0, 196 s).

## Self-Check: PASSED

- All three tasks executed; each committed by exact path; evidence gates verified (config override, new-code families, READY chains, old-identity mtimes)
- Baseline-before-live ordering held; trimmed staging per operator directive with totals measured against full generations
- Scoped Debug suites rebuilt at `ec513b851` (crdt_test, globaldb_integration_test, graphsync_dagsyncer_test) - ctest run records in 03-02
