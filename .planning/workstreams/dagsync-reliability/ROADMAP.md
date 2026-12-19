# Roadmap: dagsync-reliability

## Milestones

- 🚧 **v2.4 DAG Sync Reliability with Undialable Peers** — Phases 1-3 (active, started 2026-12-11)

**Phase numbering:** Fresh workstream — this is the first milestone for `dagsync-reliability`; numbering starts at Phase 1 and is independent of every other workstream's phase numbers.

## Overview

Everything in this milestone traces to a single seam: the vendored graphsync layer knows which peer served each block and drops that identity at the public `BlockCallback`, forcing `GraphsyncDAGSyncer::BlockReceivedCallback` to guess `GetRoute(cid).first` — under failover, the dead peer. The measured cost of that guess: 86 dials/hour to one dead peer on a flat 15–40s cadence (miscredited successes fabricating `ever_connected` and pinning it to the short backoff ladder), child routes propagated to the wrong peer, and sync failures invisible in accounting (3,584 per-CID "No route" log lines vs. ~6 visible job failures per session).

**Change surface (operator directive): SuperGenius only - no thirdparty modification.** All work lands on the SuperGenius `dev_prioritizeroute` branch (cut from `develop`). Attribution uses per-request bookkeeping in the dagsyncer - a successful `RequestNode` arms a CID->serving-peer map, and the vendored layer's one-in-flight-request-per-CID guard makes even late zombie-request deliveries attributable; unsolicited blocks are stored without credit, and stale entries are torn down with their requests. `thirdparty/` stays as currently built (coldstorage line `dev_db_storage`; compatible with develop-side SuperGenius - only moltenvk-linking build legs may need adjustments carried from the coldstorage branch). Submodule pins are untouched: the operator rotates branches routinely, so no branch ceremony is baked into this plan.

The milestone is three phases - implementation, testing & hardening, live validation - because the work is one coherent change-set and a full phase cycle (discuss->plan->execute) costs ~4 hours on this team. Phase 1 is everything code-side plus its automated tests, internally ordered by the research's hard constraints: the attribution-carry map with its safety rules lands first (arm on successful request, unsolicited blocks stored without credit, stale-entry teardown); the per-peer verification counters ship atomically with the attribution fix, because the fix's effect is otherwise unmeasurable (today's 3,584-vs-6 gap is the proof of that deficit); then the strict data-dependency chain attribution -> stats -> ordering (bad credit would poison stats, bad stats would poison ordering - so reliability statistics record only verified events, and route ordering consumes them advisory-only: never a skip, never a veto of a blacklist release, so no CID becomes unfetchable); then job-level no-route observability (no-route distinct from all-peers-exhausted, an explicit give-up state, an aggregate health surface); and the unit/multi-node tests proving the fix - failover credit, ladder escalation, child routes, ordering, and the unfetchability guard. Phase 2 hardens what Phase 1 built: the full test suites are run and repaired, the flaky-class pitfalls research findings are engineered out (timing-dependent blacklist assertions, port collisions), and the counters are verified to actually measure what they claim. Phase 3 is live validation: the real GeniusFunding app - the client whose logs produced the investigation evidence - syncing from the staging fleet, proving attribution credit, ladder-shaped dead-peer dial cadence, and quantified sync-health improvement against the investigation baseline.

## Phases

**Phase Numbering:**
- Integer phases (1–3): Planned milestone work, numbered independently of every other workstream
- This is the first milestone for the dagsync-reliability workstream — numbering starts at Phase 1

- [x] **Phase 1: Implementation** - attribution-carry map (SuperGenius-only, on `dev_prioritizeroute`) with per-peer verification counters, reliability stats, advisory-only route ordering, job-level no-route observability — plus the automated tests proving all of it (completed 2026-12-14)
- [x] **Phase 2: Testing & Integration Hardening** - full suites run and repaired, flaky-class pitfalls engineered out (timing-dependent blacklist assertions, port collisions), counters verified to measure what they claim, moltenvk-sensitive build legs validated (completed 2026-12-15)
- [x] **Phase 3: Live Validation** - the real GeniusFunding app against the staging fleet: correct attribution credit, ladder-shaped dead-peer dial cadence, observable sync-health improvement (genesis bootstrap and the request lane out of scope) (completed 2026-12-18)

## Phase Details

### Phase 1: Implementation

**Goal**: All milestone code lands in one dependency-ordered pass on the SuperGenius `dev_prioritizeroute` branch and is proven by its automated tests — a successful `RequestNode` arms a per-CID serving-peer map so delivered blocks are attributable to the peer that actually served them (late zombie-request deliveries included); a node credits that peer; per-peer reliability statistics and advisory-only route ordering make dead peers cheap to skip and proven peers preferred; sync failures become visible from job-level accounting; and the unit/multi-node tests demonstrate failover credit, ladder escalation, child routes, ordering, and the unfetchability guard
**Depends on**: Nothing (first phase)
**Requirements**: VEND-01, VEND-02, ATTR-01, ATTR-02, ATTR-03, REL-01, REL-02, OBS-01, OBS-02
**Success Criteria** (what must be TRUE):
  1. A block delivered for a CID with an armed request is attributed to the arming peer — verified for the normal case AND the zombie case (a late delivery from a peer whose request outlived the fetch budget still credits that peer, because the vendored one-in-flight-per-CID guard means no other request could be in flight); a block arriving with no request context (unsolicited) is stored without credit and without route mutation; and stale map entries are torn down when their requests complete/cancel so credit never lands on a recycled entry
  2. In a failover scenario with the dead peer first in the route list, a block served by the live peer credits the live peer — `RecordSuccessfulConnection` and `ClearCIDFailure` target the serving peer, and the dead peer never gains `ever_connected` (the failover unit test asserts credit lands on the live peer); a never-dialable provider escalates uninterrupted up the never-connected 10s→30min backoff ladder (asserted, not eyeballed); child routes propagated after a served block route unfetched links to the actual serving peer (registry-based address lookup), so subtree fetchability no longer depends on the publisher's dialability; and a block arriving from an unknown or unattributable sender is stored without credit and without route mutation — no miscredit class remains (relayed, unsolicited, and not-in-any-route-list senders)
  3. Per-peer reliability statistics are evidence-based and decayed, in a new table with its own mutex — reliability numbers change only on verified dial outcomes and served blocks (a pubsub announcement never alters a peer's stats: announcement-invariance proven by test); a successful connection does not zero a peer's failure history; a peer's first recorded event creates its stats entry; a peer with no history ranks neutral-mid — above known-bad, below proven-good — all verified with an injected clock, never wall-time assertions (`steady_clock` for all new timing state)
  4. Route candidates are ordered by demonstrated reliability before the failover loop — in a route list ordered [dead, alive], the live peer is tried before any dial to the dead peer — while ordering stays advisory-only: the sole-route regression test passes with ordering, connection-blacklisting, and CID-suppression all active (a CID whose sole route is a blacklisted/suppressed peer is still fetched once backoff releases); the existing three-tier blame taxonomy is intact and the cross-layer timing invariants hold under the ordered loop (4s CID-suppression < 5s root-retry base; 20s budget < 120s graphsync sweep; RS_TIMEOUT never connection-blacklists) — pinned by regression tests
  5. Per-peer dial attempts/failures, blocks-served, and no-route resets are visible in a sync session's logs, so attribution correctness is measurable without manual log forensics; and a root nobody advertised fails at job level with a reason distinct from a root whose providers all proved dead — the failure reason is retained in job accounting and queryable, a root given up after max retries lands in an explicit terminal state distinguishable from still-retrying with a monotonic counter and an aggregate sync-health surface, and health reads are pure snapshot reads (polling the health surface never mutates blacklist/backoff state)

**Plans**: 6/6 plans complete total — 4 executed, 2 gap-closure pending (CR-01..CR-04)

Plans:
- [x] 01-01-PLAN.md
- [x] 01-02-PLAN.md
- [x] 01-03-PLAN.md
- [x] 01-04-PLAN.md
- [x] 01-05-PLAN.md (gap closure)
- [x] 01-06-PLAN.md (gap closure)

**Wave 1** *(attribution foundation — everything later consumes it)*
- [x] 01-01-PLAN — Tracer: attribution carry (per-CID serving-peer map, arm/pre-check/teardown), serving-peer credit fix, child routes to the server, per-peer verification counters atomic with the fix, and the FakeGraphsync/ManualClock/BlacklistBackoffGuard unit seam

**Wave 2** *(depends on 01-01-PLAN)*
- [x] 01-02-PLAN — Evidence-based reliability stats (lazy decay-on-read, neutral-mid score, idle retention) and advisory-only route ordering with the unfetchability guard

**Wave 3** *(depends on 01-02-PLAN)*
- [x] 01-03-PLAN — Job-level no-route observability: distinct failure reasons, give-up terminal state, pure sync-health snapshot, WARN rollup on the injected-clock cadence

**Wave 4** *(depends on 01-03-PLAN — shares the crdt test CMakeLists)*
- [x] 01-04-PLAN — GlobalDB::GetDagSyncer accessor plus the multi-node fleet test (fabricated undialable routes per D-08, erase-suite recipe per D-09): real-swarm failover credit, child routes, end-to-end convergence with bounded dials

**Wave 5** *(gap closure — CR-01..CR-04 from 01-VERIFICATION.md; disjoint files, serialized dispatch)*
- [x] 01-05-PLAN (gap closure) — CR-01 single blacklist admission gate with full recovery-path credit/child-route teardown + CR-04 snapshot-then-sort ordering restoring stable_sort's strict-weak-ordering precondition, with the pre-delivery 150 ms work-around sleeps removed
- [x] 01-06-PLAN (gap closure) — CR-03 WaitForJob handles GIVEN_UP promptly (cv-notify on the give-up transition) + CR-02 given-up roots recover via rebroadcast

**Task-ordering constraints** (preserved inside this phase as task ordering, not phases):
- **Attribution carry first**: the per-CID serving-peer map and its safety rules (arm-on-success, unsolicited-store-without-credit, stale-entry teardown) land before any credit/route mutation reads from it
- **Counters atomic with the attribution fix** (pitfalls research P12): the minimal per-peer counter set (dial attempts/failures, blocks-served, no-route resets) ships in the same change as the credit fix — otherwise the fix's headline effect (dial rate collapsing from ~86/hour to ladder-shaped) is unmeasurable
- **Stats after attribution, ordering after stats**: the strict attribution → stats → ordering data-dependency chain (bad credit would poison stats, bad stats would poison ordering) is preserved as task ordering inside this phase
- RAII-guard the existing `SetBlacklistBackoffTimeoutForTest` process-global seam when `graphsync_dagsyncer` is first touched

**Note**: Working branch is SuperGenius `dev_prioritizeroute` (operator-cut from `develop`; no thirdparty change, no submodule bump). Phase-context decisions flagged by research: (a) `tracked_requests_` (cid, peer) keying scope — a vendored behavioral consideration; with the SuperGenius-only carry, decide document-as-known-limitation vs. compensating logic here; (b) whether the new stats map pulls the deferred route-map/registry eviction item forward — it must not add a second unbounded structure with different lifetime semantics. Observability scope stays at `CrdtDatastore` accessors plus a periodic WARN-level summary rollup — no gRPC/GlobalDB exposure this milestone. Do not instrument `SeedNextExternalRoot` beyond what `HandleRootCIDBlock` already reports. Moltenvk-linking build legs may need adjustments carried from the coldstorage branch (the current thirdparty build) — relevant when those legs are exercised in Phase 2.

### Phase 2: Testing & Integration Hardening

**Goal**: What Phase 1 built is trustworthy — the full test suites pass for the right reasons, the flaky failure classes the pitfalls research identified are engineered out, the counters demonstrably measure what they claim, and the moltenvk-sensitive build legs link cleanly against the current (coldstorage-built) thirdparty statics
**Depends on**: Phase 1
**Requirements**: None new — a verification and hardening phase for Phase 1's deliverables (VEND-01/02, ATTR-01/02/03, REL-01/02, OBS-01/02 are exercised here, not re-mapped)
**Success Criteria** (what must be TRUE):
  1. The full relevant SuperGenius test suites (crdt, graphsync, multi-node) run green — anything the new code broke is fixed at its cause, and no test is skipped or suppressed to achieve green
  2. The flaky-class pitfalls are engineered out: timing-dependent blacklist/backoff assertions assert state transitions and counters via the injected clock rather than elapsed wall time, and multi-node fixtures construct undialability deliberately (fabricated PeerId/address routes or unbound ports; OS-assigned or pinned-unique ports, never the production 40000s band, never port collisions) with documented teardown order, so a rerun cannot pass or fail for an accidental reason
  3. The counters are verified to measure what they claim: a controlled scenario with known ground truth (a known number of dials to the dead peer, blocks served by the live peer, no-route failures) produces exactly those numbers on the per-peer counters and the sync-health surface — the measurement itself is validated, not merely present
  4. The build legs the team actually uses plus the legs CI/production use compile and link cleanly against the current thirdparty build — where a moltenvk-linking leg needs the coldstorage adjustment, the adjustment is carried and captured in a build log (proving the develop-side code links against the coldstorage-built statics without regression)

**Plans**: 4/4 plans complete

Plans:
- [x] 02-01-PLAN.md
- [x] 02-02-PLAN.md
- [x] 02-03-PLAN.md
- [x] 02-04-PLAN.md

**Wave 1** *(disjoint files — dispatch serialized: both plans commit to the SuperGenius submodule branch)*
- [x] 02-01-PLAN — SC#2 flaky-class hardening (D-17/D-19): 4-site blacklist/CID-failure timestamp migration to the injected steady clock in its own commit with the complete fake-seam conversion sweep (the three 150 ms margin sleeps removed), the D-17 scoped-suite audit table, and the D-19 whole-tree port gate captured as evidence
- [x] 02-03-PLAN — D-15 moltenvk carry (cherry-pick 866cb1e1c → 7ac87cdad → 6888b9ca1 + SGProcessingManager pin dc8a994cb) + SC#4 validation via the operator-dispatched tag-build with thirdparty_tag=test_coldstorage (OSX link+run with ctest, iOS link+install with the documented TESTING OFF evidence ceiling)

**Wave 2** *(depends on 02-01 — shared test files plus the deterministic expiry the ground-truth scenarios rely on)*
- [x] 02-02-PLAN — SC#3 counter ground-truth validation per D-16: unit fake-seam exact counts, one job-level SyncHealth field-by-field == scenario covering all four failure-reason classes, and fleet == tightening in FailoverCreditRealSwarm/ChildRoutesRealSwarm (EndToEndConvergenceBoundedDials keeps its documented ladder band)

**Wave 3** *(depends on 02-01 + 02-02 + 02-03 — the phase-end matrix run needs the final branch state)*
- [x] 02-04-PLAN — SC#1 CI evidence loop per D-10..D-13/D-18: pre-existing baseline documented from existing develop runs first, then the operator-dispatched branch matrix (Apple legs off per the carry/matrix incompatibility), scoped-suite triage (fix-at-cause vs the f29102810 in-tree identical-failure proof), and the per-lane suite-green verdict

### Phase 3: Live Validation

**Goal**: The milestone's evidence loop closes — the real GeniusFunding app (the client whose logs produced the investigation evidence) syncs from the staging fleet with the new code, and the measured pathology is gone: attribution credit is correct, dead-peer dial cadence is ladder-shaped, and sync health is observably improved
**Depends on**: Phase 2
**Requirements**: VAL-01
**Success Criteria** (what must be TRUE):
  1. The real GeniusFunding app runs against the staging fleet with the new code, and the attribution counters show correct credit — blocks-served credit lands on the peers that actually served, and the formerly miscredited dead peer accumulates no fabricated `ever_connected`/served credit
  2. Dead-peer dial cadence in the live session is demonstrably ladder-shaped — escalating backoff toward the 30-min never-connected cap for the unreachable peer that previously dialed on the flat 15–40s treadmill (86 dials/hour) — measured from the captured logs/counters, not eyeballed
  3. Sync health observably improves relative to the investigation baseline: job-level failure accounting is visible (no-route distinct from all-peers-exhausted), and sync converges as far as the known out-of-scope blockers allow — the genesis chicken-and-egg (JOIN-01) and the pubsub request lane (JOIN-02) are explicitly out of scope, so the criterion is the quantified sync-health improvement, not full READY
  4. The live session's evidence is captured and compared against the investigation baseline (86 dials/hour to the dead peer, 3,584 per-CID "No route" log lines vs. ~6 visible job failures) — the improvement is quantified from the app's logs and the new counters

**Plans**: 2/2 plans complete total — 0 executed, 2 planned

Plans:
- [x] 03-01-PLAN.md
- [x] 03-02-PLAN.md

**Wave 1** *(the evidence pipeline end-to-end at minimal depth — the tracer: baseline measurement, Release build, the operator live session)*
- [x] 03-01-PLAN — Tracer: D-26 baseline measurement re-derived from the committed copies, the local Release build lane (SuperGenius Release INSTALL + the GeniusSDK_shared DLL with build provenance and the ABI probe), and the operator live-session checkpoint (session-config proposal, app rebuild, DLL drop, fresh-joiner verification, open-ended session, evidence staging with the headline dial-cadence numbers)

**Wave 2** *(depends on 03-01 — the staged live log is the input)*
- [x] 03-02-PLAN — The per-SC one-off analysis (SC#1 credit via the peer-key bridge, SC#2 ladder gap sequences, SC#3/SC#4 rollup accounting), the quantified verdict against the D-26 baseline with the derived acceptance thresholds, and the D-30 fix-at-cause contingency

**Note**: The staging fleet is itself the undialable-provider environment VAL-01 describes — real dead peers, a reachable hub, the GeniusFunding app as the fresh joiner — so the live run replaces/augments the synthetic multi-node E2E fleet test as the milestone's validation (the automated multi-node tests landed in Phase 1). Full convergence to READY is not the criterion: the two known blockers (genesis bootstrap ordering, the off-host request lane) are deferred as JOIN-01/JOIN-02 and are explicitly out of scope.

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 2 → 3

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Implementation | 6/6 | Complete    | 2026-12-14 |
| 2. Testing & Integration Hardening | 4/4 | Complete | 2026-12-15 |
| 3. Live Validation | 2/2 | Complete    | 2026-12-18 |
