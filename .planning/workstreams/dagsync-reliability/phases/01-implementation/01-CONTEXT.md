# Phase 1: Implementation - Context

**Gathered:** 2026-12-11
**Status:** Ready for planning

<domain>
## Phase Boundary

All milestone code lands in one dependency-ordered pass on the SuperGenius `dev_prioritizeroute` branch: the attribution-carry map (a successful `RequestNode` arms a CID→serving-peer map with arm-on-success, unsolicited-store-without-credit, and request-scoped stale-entry teardown), the serving-peer credit fix (`RecordSuccessfulConnection`/`ClearCIDFailure`/child `AddRoute` target the actual server), the minimal per-peer verification counters (shipping atomically with the credit fix), evidence-based per-peer reliability statistics, advisory-only route ordering, and job-level no-route observability — plus the automated unit and multi-node tests proving all of it (failover credit, ladder escalation, child routes, ordering, unfetchability guard, and the zombie late-delivery case).

SuperGenius-only change surface: `thirdparty/` untouched, submodule pins untouched, no vendored `BlockCallback` signature change. Task ordering is locked: attribution carry first → counters atomic with the fix → stats → ordering. Observability stays at `CrdtDatastore` accessors plus a periodic WARN-level rollup.

</domain>

<decisions>
## Implementation Decisions

### Zombie-Request Credit & Failure Accounting
- **D-01:** Request-rejection = "not tried." Only a request the vendored layer actually accepted can generate per-peer CID failure; a request rejected by the one-in-flight guard never blames the target peer (blame stays on the job/budget). Kills the P9 never-dialed-blame class at record time.
- **D-02:** Fail fast on rejection. A vendored request-rejection is an immediate terminal signal for that fetch attempt — distinct from budget expiry. The job fails and the retry ladder reschedules; retries issued while the zombie entry lives are re-rejected and counted, at ladder cadence. Consequence preserved: map-entry teardown stays request-scoped (VEND-02), so a late zombie delivery still credits the arming peer even after a fail-fast job abort — SC#1's zombie case holds.
- **D-03:** "In-flight-blocked" gets its own skip-reason counter in job-level accounting (alongside no-route / all-peers-exhausted), so zombie frequency is measurable without log forensics. In-flight-blocked failures never connection-blacklist any peer.

### Reliability Stats Lifetime
- **D-04:** Stats-only idle retention bounds the new table. Entries are dropped after an idle horizon (no verified event); `routing_`/`peer_registry_` are untouched (F-1 eviction stays deferred). No second unbounded structure; the registry remains stable/append-only.
- **D-05:** Idle horizon aligns with the ladder cap (~30–60 min). A peer silent past the never-connected 30-min cap has no recent evidence — it re-enters as a neutral-mid unknown, semantically consistent with the ladder; full heal is minutes at fleet scale per research.
- **D-06:** Lazy decay-on-read. Effective scores are computed from raw counters + timestamps at read time (ordering site, health rollup) — no background decay timer, fully deterministic under the injected clock. Physical eviction likewise introduces no dedicated new timer: ride read-time cleanup or the existing periodic WARN-rollup cadence.

### Test Fleet Shape
- **D-07:** Hybrid unit + fleet distribution — **Reversibility:** costly — building an injectable graphsync seam shapes the `GraphsyncDAGSyncer` constructor wiring, and every new unit test is written against it; undoing it after the fleet exists means re-touching the dagsyncer and rewriting the logic-level tests.
  - Logic-level scenarios (ladder escalation, ordering, unfetchability guard, zombie late-delivery) run as unit tests via a new injectable graphsync seam/fake plus the injected clock — a 10s→30min ladder cannot be wall-clock tested, and the zombie case needs deterministic late delivery, not real 20s+ delays.
  - Real-swarm scenarios (failover credit, child routes, end-to-end) run in an in-process multi-node fleet test.
- **D-08:** Undialability is constructed via fabricated routes — dead peer = fabricated PeerId/address route entries; never dialable, deterministic, zero infrastructure. Never port collisions.
- **D-09:** Multi-node tests follow the established GossipPubSub test pattern verbatim (user directive 2026-12-11: "just do what other tests do"): each node runs `pubsub->Start(0, {}, "0.0.0.0", {"127.0.0.1"})` — wildcard bind, OS-assigned port. The advertised `127.0.0.1` keeps pubsub broadcasts carrying a routable PeerInfo (wildcard-only listeners yield no addresses, so announcements would silently drop — the erase-suite address-advertisement lesson, `pubsub_broadcaster_ext.cpp` "No addresses found"). Inter-node dials go via `GetInterfaceAddress()`, which resolves the wildcard listener to real non-loopback LAN addresses (`TcpListener::enumerateNetworkInterfaces` skips loopback on Windows and Unix) — so the libp2p default loopback-dial rejection never applies. The opt-out config `libp2p::injector::useAllowLoopbackDial()` exists in this fork (`network_injector.hpp:275`) but is used only by thirdparty's raw-host `gossip_pubsub_bounds_test` — no GossipPubSub-based test uses it, and thirdparty is outside this milestone's change surface. Known side effect embraced: announcement PeerInfo carries both 127.0.0.1 and the real LAN address, so a fetcher's route list can include 127.0.0.1 — dialing it fails fast (immediate rejection, not a timeout) and the failover loop moves on, exercising the failover path for free.

### the agent's Discretion
- Exact decay formula and parameters (research defaults: decay toward ~1%, heal-in-minutes at fleet scale) — planner refines from research.
- Physical eviction mechanics (read-time cleanup vs. piggybacking the rollup cadence), provided no dedicated new background timer is introduced.
- Injectable seam design specifics (interface shape, injection point, fake capabilities) — researcher/planner decide; keep the production constructor change minimal.
- Details of the zombie-window retry interaction (e.g., whether a late delivery's stored block completes the next retry directly) — implementation detail.

### Folded Todos
None folded — the single matched todo was reviewed and left pending (see Deferred).

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Workstream planning
- `.planning/workstreams/dagsync-reliability/REQUIREMENTS.md` — milestone requirements (VEND-01/02, ATTR-01/02/03, REL-01/02, OBS-01/02), build constraints, out-of-scope table
- `.planning/workstreams/dagsync-reliability/ROADMAP.md` — Phase 1 goal, success criteria, task-ordering constraints, and the two phase-context decision flags resolved by this document

### Research (2026-12-11)
- `.planning/research/SUMMARY-dagsync-reliability-2026-12-11.md` — reconciled findings, attribution evidence chain, deferred items (incl. F-1)
- `.planning/research/PITFALLS-dagsync-reliability-2026-12-11.md` — P1–P16; P9 (zombie blame) and P12 (counters atomic with fix) drive D-01–D-03; P13–P15 test landmines drive the fleet decisions
- `.planning/research/ARCHITECTURE-dagsync-reliability-2026-12-11.md` — component design, concurrency pattern (one map + one mutex, no callbacks under lock), observability shape
- `.planning/research/FEATURES-dagsync-reliability-2026-12-11.md` — feature breakdown F1–F3, must/should/defer tiers
- `.planning/research/STACK-dagsync-reliability-2026-12-11.md` — stack/branch matrix. NOTE: predates the operator's SuperGenius-only directive — where it discusses vendored `BlockCallback` extension or thirdparty branch logistics, ROADMAP/REQUIREMENTS supersede (per-request bookkeeping carry instead)

### Source seams
- `SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp` — attribution/credit/ordering surface (`BlockReceivedCallback` ~:659, the `getNode` failover loop ~:225–483, `RecordSuccessfulConnection` ~:1037, `SetBlacklistBackoffTimeoutForTest` ~:981)
- `SuperGenius/src/crdt/graphsync_dagsyncer.hpp` — dagsyncer interface, the backoff test seam to RAII-guard
- `SuperGenius/src/crdt/impl/crdt_datastore.cpp` — job accounting (`MarkJobFailed` ~:2159, `HandleRootCIDBlock` failure paths ~:1192–1211)
- `SuperGenius/src/crdt/crdt_datastore.hpp` — `JobStatus`/`pending_jobs_` seam for reason capture and sync-health accessors

### Test assets
- `SuperGenius/test/src/crdt/crdt_custom_dagsyncer.cpp` / `.hpp` — existing `DAGSyncer` test double (bypasses `GraphsyncDAGSyncer` entirely — the new unit seam is a new asset to build)
- `SuperGenius/test/src/crdt/globaldb_erase_test.cpp` + `crdt_erase_test.cpp` — the closest existing analogs: full GossipPubSub + graphsync + GlobalDB/CrdtDatastore nodes in one process, `Start(0, {}, "0.0.0.0", {"127.0.0.1"})` per node, `AddPeers`/`connectedness` connection wait, documented teardown order — the pattern D-09 adopts (see also `account_messenger_test.cpp`, `tx_pruner_test.cpp`, `multi_node_finality_fault_*`)
- `SuperGenius/test/src/pubsub_counts/pubsub_counts.cpp` — older form of the in-process fleet recipe (pnet/gater patterns)

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- `crdt_custom_dagsyncer` double — keeps `crdt_datastore` tests independent of `GraphsyncDAGSyncer`; unaffected by this phase (verified in research)
- Established GossipPubSub fleet pattern (the newer, richer form of the `pubsub_counts` recipe) — `account_messenger_test.cpp`, `tx_pruner_test.cpp`, `globaldb_erase_test.cpp`, `crdt_erase_test.cpp`, `multi_node_finality_fault_*`, `crdt_datastore_test.cpp`: per-node `GossipPubSub(keyPair)` + `Start(0, {}, "0.0.0.0", {"127.0.0.1"})`, connect via `AddPeers({other->GetInterfaceAddress()})` + `connectedness()` wait (10s), OS-assigned ports; includes the address-advertisement requirement for pubsub broadcasts and documented teardown order (workers drain and release subscriptions before pubsubs stop). D-09 adopts this pattern directly
- `useAllowLoopbackDial()` injector option (`thirdparty/libp2p/include/libp2p/injector/network_injector.hpp:275`) — exists but unused by GossipPubSub tests; reference only, do not depend on it
- `SetBlacklistBackoffTimeoutForTest` override seam — the only existing way to compress ladder timing for tests; must be RAII-guarded when the file is first touched (roadmap constraint)
- Standard GTest registration; test binaries land in `SuperGenius/build/Windows/Debug/test_bin/Debug/`

### Established Patterns
- Concurrency: one map + one mutex + self-locking leaf helpers; never hold two of the maps' locks simultaneously; no callbacks or logging-heavy work under a lock — the new stats table and attribution map must follow this
- Three-tier blame taxonomy (per-peer connectivity / per-(peer,CID) content / per-CID last status) stays intact; the reliability score is a fourth, ordering-only signal
- `MoveRoutePeerToFront` stays — becomes consistent with credit once attribution is fixed
- DAG worker: single worker thread, 100 ms polling loop, 20 s `kTotalFetchTimeout` job budget

### Integration Points
- `BlockReceivedCallback` runs on the libp2p io thread; `getNode` runs on the DAG worker thread — the attribution map and stats table are written from both
- Observability additions connect at `MarkJobFailedLocked` (reason capture), the `getNode` terminal path (distinct error values), and `JobStatus` (give-up state)
- `routing_` and `peer_registry_` are deliberately left untouched (D-04)

</code_context>

<specifics>
## Specific Ideas

- The user deliberately chose **fail fast on rejection** (D-02) over the research-leaning "accept + document" — an explicit preference for immediate job-level failure signals over in-loop polling until budget expiry. This is the one deviation from research-recommended defaults in this phase's decisions.
- SC#1's zombie case (late delivery credits the arming peer) is non-negotiable under every decision here — D-02's fail-fast was chosen with the request-scoped teardown consequence understood and accepted.

</specifics>

<deferred>
## Deferred Ideas

None — discussion stayed within phase scope.

### Reviewed Todos (not folded)
- "Fix Vulkan capability-probe deadlock/crash in ProcessingManager::Create path" (`.planning/todos/pending/2026-08-10-fix-vulkan-capability-probe-deadlock-in-processingmanager-cr.md`) — matched this phase only by generic keywords (`fix`, `supergenius`); Vulkan/ProcessingManager scope is unrelated to CRDT dagsync. Reviewed and left pending for its own future phase.

</deferred>

---

*Phase: 1-Implementation*
*Context gathered: 2026-12-11*
