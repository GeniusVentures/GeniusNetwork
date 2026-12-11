# Feature Research

**Domain:** P2P content-fetch provider-selection reliability (CRDT DAG sync over graphsync)
**Project:** GNUS SuperGenius — workstream `dagsync-reliability`, v2.4 "DAG Sync Reliability with Undialable Peers"
**Researched:** 2026-12-11
**Confidence:** HIGH for mapped feature shape (external systems verified from official specs + current source; our machinery verified from local code). MEDIUM for exact adoption constants (our fleet scale — 5-node star, one published port — differs from global networks; tuning values are ours to derive).

## Feature Landscape

How comparable systems answer the four sub-questions:

- **(a) Per-peer reputation/scoring for provider selection:** IPFS bitswap sessions use probabilistic peer selection weighted by demonstrated behavior (sent `HAVE`, DHT-provider discovery, *first-to-deliver* counts in prior session requests) — official boxo docs. Gossipsub v1.1 uses a per-peer weighted score (P1–P7: time-in-mesh, first-message deliveries, delivery-rate deficit², sticky failure penalties, invalid messages, app-specific, behavioral penalties) with periodic decay and score-retention after disconnect. go-ipfs separates concerns across layers: peerstore tags + connection gater (access control) vs. swarm dial backoff (reliability) vs. bitswap session stats (content-fetch selection).
- **(b) Blacklist/backoff distinguishing "unreachable" from "slow":** go-libp2p swarm applies `DialBackoff` only on *total timeout across all addresses* of a peer (quadratic growth `BackoffBase + BackoffCoef·tries²`, capped, cleared entirely on success) — a slow-but-connectable peer is never backoff-banned. Bitswap converts a slow response into a *simulated `DONT_HAVE`* (CID-scoped failover, no global ban). Gossipsub penalizes slow *delivery rate* (P3/P3b) separately from *behavioral* faults (P7). Our `IsConnectionFailureStatus` (excludes `RS_TIMEOUT`) is already aligned with this table-stakes split.
- **(c) Credit attribution under failover:** Every reference system attributes by construction — requests are peer-scoped. Bitswap sends one *optimistic* `want-block` to a single chosen peer; the block, `DONT_HAVE`, or the simulated timeout is attributed to exactly that peer, then selection moves to the next-best peer. Gossipsub's IWANT tracking penalizes the specific peer that advertised content it then failed to deliver. Our vendored graphsync already *receives* the serving peer (`onBlock(const PeerId &from, …)`, `onResponse(const PeerId &peer, …)` — both carry `// TODO peer ratings according to status`) but drops it at the `BlockCallback` boundary; `GraphsyncDAGSyncer::BlockReceivedCallback` then credits `GetRoute(cid)`'s **first** entry — the exact bug this milestone fixes.
- **(d) Success-ordering of candidates:** Bitswap orders/favors proven providers probabilistically (with deliberate randomness so late-discovered responsive peers can rise). Gossipsub retains the best-`D_score` peers when pruning, and *opportunistically grafts* better-than-median peers when the mesh underperforms. go-libp2p makes dead peers cheap to skip (backoff returns `ErrDialBackoff` without consuming a dial timeout; `filterKnownUndialables` prunes known-bad addresses before dialing).

### Table Stakes (Users Expect These)

Missing any of these in a content-fetching p2p system = silent reliability rot (which is precisely the measured 86 dials/hour-to-one-dead-peer pathology).

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| **TS-1. Counterparty-exact credit attribution** for delivered blocks and failed requests | Every reference system knows who served/failed because requests are peer-scoped; stats computed from mis-attributed events are noise | MEDIUM | Vendored-layer fix: extend `Graphsync::BlockCallback` (`graphsync.hpp:90`) and `GraphsyncImpl::onBlock` to pass `from` (peer already present — `graphsync_impl.cpp:224`), plus `RequestProgressCallback`/`SetRequestStatus` for status attribution. SuperGenius-only alternative exists (see Dependency Notes) but is partial. **Foundation for everything else.** |
| **TS-2. Cheap skip of known-unreachable candidates** | go-libp2p swarm returns `ErrDialBackoff` without dialing; dead peers must cost ~0, not a 20 s `kTotalFetchTimeout` | LOW (mostly falls out of TS-1) | Machinery exists (`IsOnBlackList` pre-check in `getNode`'s loop). The bug is that wrongful credit (`RecordSuccessfulConnection` on the wrong peer) keeps resetting the dead peer to the 30 s-capped ever-connected schedule. With TS-1 fixed, existing never-connected escalation (10 s → 30 min) carries dead peers to a 30-min cadence on its own. |
| **TS-3. Failure classification: unreachable vs. slow vs. no-data** | Bitswap's simulated `DONT_HAVE`; gossipsub's separate rate-deficit (P3) vs. behavioral (P7) penalties | LOW (already shipped) | Ours: `IsConnectionFailureStatus` = {`RS_NO_PEERS`, `RS_CANNOT_CONNECT`, `RS_CONNECTION_ERROR`} — `RS_TIMEOUT` deliberately excluded; CID-scoped failure suppression (4 s) handles slow/no-data. Regression-protected in `globaldb_erase_test.cpp` (light peer never connection-blacklisted). Milestone must only *preserve* this split under the new attribution. |
| **TS-4. Success-ordered candidate selection** | Bitswap favors first-to-deliver peers; gossipsub keeps best-`D_score` survivors | MEDIUM | `MoveRoutePeerToFront` exists but fires only in `getNode`'s wait loop — the async `BlockReceivedCallback` path neither reorders nor (today) knows the server. After TS-1, both paths can reorder correctly; stats-based sort of `GetRouteKeys` result before the failover loop is the robust form (D-1). |
| **TS-5. Bounded failover within one fetch** | Bitswap's optimistic single `want-block` + `DONT_HAVE` failover + periodic search widening | — (existing) | `kTotalFetchTimeout` (20 s), per-peer `kInProgressRequestTimeout` (120 s), `CID_FAILURE_SUPPRESSION` (4 s, tuned below the 5 s failed-root ladder). Already shipped; treat as regression surface, not work. |
| **TS-6. Decay/aging of reliability state** | Gossipsub decay factors + `RetainScore`; swarm backoff fully cleared on success | LOW–MEDIUM | Blacklist resets on success and CID-failures expire at 4 s — existing. New per-peer stats must include decay (or recency) or a peer good last month dominates forever; gossipsub's multiply-by-decay-factor-every-interval is the simple, bounded pattern to copy. |
| **TS-7. Aggregated fetch-failure observability** | go-libp2p metrics tracers (`FailedDialing`), sampled canonical peer-status logs; bitswap metrics counters | LOW–MEDIUM | Today: 3,584 per-CID "No route" ERROR lines/session, ~6 visible job failures; `SeedNextExternalRoot` resets `activeRootCID_` silently. Aggregation scaffolding exists (`pending_jobs_`, `failedRootRetries_`, `failedRootRetryCount_` atomic). Job-level accounting = counters by failure class + per-peer dial-outcome tallies + periodic summary. |

### Differentiators (Competitive Advantage)

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| **D-1. Per-peer demonstrated-success stats with reliability-ordered routes** (full form of Feature 2) | In the staging star topology, off-host joiners reach only node 1 — ordering candidates by demonstrated success makes proven peers first and undialable peers cost ~0 instead of 20 s dial timeouts | MEDIUM | Minimal form is TS-4 (move-to-front everywhere). Full form: per-peer decayed counters (successes, failures-by-class, last-success) → sort route candidates by score before the failover loop. Bitswap's analog weights first-to-deliver counts. |
| **D-2. Exploration / re-probe factor** | Prevents a stale ranking from starving a recovered peer; bitswap's randomness and gossipsub's opportunistic grafting exist precisely for this | LOW | Cheapest honest version: the existing blacklist expiry (never-connected peers retried at escalated cadence) *is* the re-probe. An explicit ε-probability try-of-non-top-candidate is optional polish; document rather than build. |
| **D-3. Job-level sync-health accounting** (full form of Feature 3) | Maps fetch-level failures onto CRDT-sync semantics (per-root outcome, distinct-CID no-route counts, peer dials by outcome, blacklist state) — raw metrics exist elsewhere; *job-semantic* rollups are a genuine differentiator | MEDIUM | Surface via log summary first (periodic WARN rollup); gRPC/metrics endpoint is v1.x. Answers "is this node converging, and what is it stuck on?" without grep. |
| **D-4. CID-suppression/retry-ladder cross-tuning as an explicit invariant** | The 4 s suppression < 5 s failed-root base constraint is load-bearing (documented in `graphsync_dagsyncer.hpp:203`); making it an asserted/configurable invariant prevents future silent mistuning | LOW | Mostly documentation + a test pinning the relationship. |

### Anti-Features (Commonly Requested, Often Problematic)

| Feature | Why Requested | Why Problematic | Alternative |
|---------|---------------|-----------------|-------------|
| **AF-1. Port the full gossipsub P1–P7 weighted score function** | "Peer scoring" looks like the industry standard | Seven parameter families, per-topic weights, and the spec's own tuning guidance is marked *TBD*; designed for adversarial sybil resistance in large meshes, not 5–100-node CRDT fleets; a mis-tuned score silently degrades sync (worse than none) | 2–3 counters per peer (reachability, decayed successes, last-success recency) with explicit, individually-testable thresholds |
| **AF-2. Permanent/persistent peer bans for reliability** | "Dead peers should just go away" | `conngater` is *access control* (operator-declared, persisted), not reliability; permanent bans of transiently-dead peers starve small meshes — our own `BlackListPeer` comment documents that erasing routes turned temporary backoff into unfetchable CIDs; same logic applies to bans | Escalating time-bounded backoff + the sender's 60 s rebroadcast as backstop (already the design) |
| **AF-3. Racing the same CID to multiple providers in parallel** | "Fetch from everyone at once, first wins" | Bitswap deliberately sends ONE optimistic `want-block` (plus `HAVE` probes) and CANCELs the rest — racing multiplies server load; and the vendored graphsync *structurally forbids it anyway*: `GraphsyncImpl::makeRequest` rejects a second concurrent request for the same root CID (`tracked_requests_` IN_PROGRESS guard). Enabling it means deep vendored rework + load amplification | Sequential failover with reliability ordering + cheap skip (this milestone's approach) |
| **AF-4. Building a DHT/content-router for provider re-discovery** | Bitswap's periodic search widening queries a DHT; we seem to lack the analog | We run pubsub head rebroadcast every 60 s — the analog already exists; a DHT is a subsystem-sized project with its own security surface | Rely on rebroadcast + `InheritRoutes`/child-`AddRoute` propagation |
| **AF-5. Cross-node shared / consensus-visible reputation** | "The network should agree who's reliable" | Gossipsub scores are deliberately *local and unshared*; global reputation adds consensus load and attack surface for marginal gain at fleet scale, and touches the consensus boundary for a transport concern | Local per-peer stats only |
| **AF-6. Fixing the staging topology (firewall/autorelay/circuit-relay)** | The undialable peers are "the problem" | Explicitly out of scope — milestone context: undialable providers are *expected* as the network grows; tolerance, not network changes. (go-libp2p's real fix would be relay/autorelay — a different milestone's concern) | Cheap-skip tolerance (TS-2/D-1) |
| **AF-7. Attribute failures wholesale to every route candidate for a CID** | Tempting shortcut when a fetch fails | Punishes the healthy failover peer for the dead first peer — the same corruption class as the current bug, inverted | Classify per status, per peer (existing `IsConnectionFailureStatus` + TS-1) |

## Feature Dependencies

```
[Vendored ipfs-lite graphsync plumbing: peer in BlockCallback / progress callback]
    └──enables──> [F1: Correct provider credit in BlockReceivedCallback]
                      └──enables──> [F2: Reliability-ordered route selection (stats)]
                                        └──requires──> [per-peer stats + decay (TS-6)]
                      └──enables──> [F3 peer-dimension: per-peer dial/outcome tallies]

[F3: No-route job-level accounting] ──independent──> (works without F1:
                                    ROUTE_NOT_FOUND is attributable at getNode level)

[Existing machinery: blacklist + ever_connected backoff split, CID suppression,
 MoveRoutePeerToFront, failed-root retry ladder, 60s rebroadcast] ──foundation──> all three
```

### Dependency Notes

- **F1 requires the plumbing (or a scoped restructure):** the serving peer exists at `GraphsyncImpl::onBlock`/`onResponse` but is dropped at the `BlockCallback` boundary. Two implementation shapes: (1) *vendored-layer plumbing* — extend the `BlockCallback` signature in `thirdparty/ipfs-lite-cpp` (graphsync.hpp / graphsync_impl.cpp / acceptance test) and thread it through `StartSync`'s lambda into `BlockReceivedCallback`; complete fix (fixes block credit AND response-status attribution) but touches the vendored thirdparty, which is **built from the `coldstorage` branch while this milestone develops against `develop`** — the branch divergence must be managed (same-branch cherry-pick or a `develop`-side re-apply). (2) *SuperGenius-only restructure* — exploit the vendored single-in-flight-per-CID guard: `getNode`'s wait loop is the only requester, so *it* already has exact attribution (`RecordSuccessfulConnection(peerID)` in the COMPLETED path is correct today); move ALL credit/route bookkeeping out of `BlockReceivedCallback` into the request path and let unsolicited blocks stay uncredited. Simpler build coupling, but leaves unsolicited-block route propagation and status attribution degraded. The roadmapper should treat shape selection as a phase-level design decision.
- **F2 requires F1 (hard):** per-peer success stats computed from mis-attributed events are noise — the measured 86 dials/hour at flat 15–40 s cadence *is* corrupted-stats behavior (wrongful `RecordSuccessfulConnection` keeps the dead peer `ever_connected` → 30 s-capped schedule forever, while never-connected peers correctly escalate to 30 min).
- **F2's cheap-skip half partially falls out of F1 alone:** once dead peers stop being credited, the existing never-connected escalation carries them to 30-min cadence with zero new code. Stats-ordered candidate lists are the additional work.
- **F3 is partially independent:** the no-route counter and per-root rollup need no attribution (the `getNode` loop knows its own peer and outcome). The per-peer served/dial tallies need F1 for the serving dimension.
- **F3 builds on existing scaffolding:** `pending_jobs_`, `failedRootRetries_`, `failedRootRetryCount_` (atomic size) — extend with failure-class counters and per-root aggregates rather than inventing a new accounting store.
- **MoveRoutePeerToFront ↔ stats ordering:** once routes are sorted by score at selection time, move-to-front becomes a cheap secondary heuristic; keep it (it's O(1) and helps within-window) but don't rely on it as the ordering mechanism.
- **Bounded-state constraint (carried deferred item 13-REVIEW F-1):** `routing_` and `peer_registry_` already grow without eviction (deferred debt, not this milestone's to fix). The new per-peer stats map is keyed by registered peers — it must not add a second unbounded structure with different lifetime semantics; attach stats to the existing registry/entry lifetime.

## MVP Definition

### Launch With (v1 — this milestone)

- [ ] **F1: serving-peer attribution** — peer threaded from `onBlock`/`onResponse` through to `BlockReceivedCallback`; success credit (`RecordSuccessfulConnection`), `ClearCIDFailure`, and child-`AddRoute` propagation use the *actual* server, never `GetRoute(cid).first` — why essential: every other reliability signal is corrupted without it
- [ ] **F2: reliability-ordered route selection** — per-peer decayed success stats; candidate ordering before the failover loop; dead-peer cost collapses from repeated 20 s timeouts to blacklist-expiry-cadence retries (verify: measured dial rate to a dead peer drops to ~2/hour at 30-min backoff) — why essential: the milestone's headline user-visible outcome
- [ ] **F3: sync-failure observability** — no-route resets counted per job/root with failure-class breakdown, per-peer dial-outcome tallies, periodic summary log; `SeedNextExternalRoot`'s silent reset surfaces in accounting — why essential: "sync health stays observable" is a stated goal; without it, regressions of F1/F2 are invisible (this session's 3,584-vs-6 gap is the proof)
- [ ] **Preserve TS-3/TS-5 invariants** — RS_TIMEOUT exclusion and the 4 s < 5 s suppression/ladder relationship explicitly regression-tested under the new attribution paths — why essential: the classification split is table stakes and easy to break while rewiring credit

### Add After Validation (v1.x)

- [ ] Explicit exploration factor (ε-probe of non-top candidates) — trigger: evidence that recovered peers are starved by a frozen ranking
- [ ] Latency EWMA beyond binary success — trigger: fleet grows enough that "fast but flaky" vs "steady" distinguishes matter
- [ ] Metrics/gRPC surface for the accounting (beyond log rollups) — trigger: ops needs dashboards rather than log greps

### Future Consideration (v2+)

- [ ] Persistent peer stats across restarts (gossipsub `RetainScore` analog) — defer: process lifetime ≈ session lifetime today; persistence adds a storage decision
- [ ] Root-scoped candidate pools à la full bitswap sessions — defer: `InheritRoutes` already approximates the session-affinity win at our scale
- [ ] Multi-address-level dial accounting (swarm-style per-address backoff) — defer: one published port per peer today; address granularity adds nothing

## Feature Prioritization Matrix

| Feature | User Value | Implementation Cost | Priority |
|---------|------------|---------------------|----------|
| F1 serving-peer attribution (incl. vendored plumbing) | HIGH | MEDIUM–HIGH (thirdparty branch divergence) | P1 |
| F2 cheap-skip escalation verification (falls out of F1) | HIGH | LOW | P1 |
| F2 stats-ordered candidate selection | HIGH | MEDIUM | P1 |
| F3 no-route/job-level accounting + summary rollup | MEDIUM–HIGH | LOW–MEDIUM | P1 |
| F3 per-peer dial-outcome tallies (needs F1) | MEDIUM | LOW | P2 |
| TS-6 decay in stats structure | MEDIUM | LOW (baked into F2 design) | P1 (design-level) |
| D-2 exploration factor | LOW–MEDIUM | LOW | P3 |
| D-4 invariant pinning of suppression < ladder | MEDIUM | LOW | P2 |

**Priority key:**
- P1: Must have for launch
- P2: Should have, add when possible
- P3: Nice to have, future consideration

## Competitor Feature Analysis

| System | (a) Reputation/scoring | (b) Unreachable vs. slow | (c) Failover credit | (d) Success ordering | What we adopt / reject |
|--------|------------------------|--------------------------|---------------------|----------------------|------------------------|
| **IPFS bitswap / boxo** (official docs: `how-bitswap-works.md`, bitswap-protocol spec) | Session peer stats (first-to-deliver counts, HAVE/DONT_HAVE tracking); probabilistic selection | Slow → simulated `DONT_HAVE` (CID-scoped failover, no global ban) | Peer-scoped by construction: one optimistic `want-block` per CID; block/DONT_HAVE/timeout attributed to exactly that peer; CANCEL on receipt | Probabilistic weighting favoring proven providers; periodic search widening (re-broadcast + DHT) | **Adopt:** single-in-flight + exact attribution; CID-scoped slow-handling; success-weighted ordering. **Reject:** DHT search widening (no DHT — pubsub rebroadcast is the analog) |
| **gossipsub v1.1** (libp2p spec) | Full P1–P7 weighted per-peer score, decay factors, score retention after disconnect, thresholds (prune/gossip/publish/graylist) | Rate-deficit penalties (P3/P3b) separate from behavioral penalties (P7); PRUNE backoff (1 min default) | IWANT tracking: penalizes the specific peer that advertised-but-didn't-deliver | Keep best-`D_score` survivors on prune; opportunistic grafting of better-than-median peers | **Adopt:** decayed counters; retain-stats-on-reconnect spirit; opportunistic-recovery concept (as blacklist-expiry re-probe). **Reject:** the full score function (AF-1) |
| **go-libp2p swarm** (`swarm_dial.go`, current master) | None at dial layer (reputation lives above) | `DialBackoff` only on total timeout across ALL addresses (`BackoffBase + BackoffCoef·tries²`, capped, cleared on success); black-hole detector for environment-level failure; `filterKnownUndialables` pre-dial pruning | N/A (dial-level) | Dead peers cheap to skip: `ErrDialBackoff` returned without dialing | **Adopt:** backoff-only-on-hard-failure semantics; quadratic-capped growth; clear-on-success; cheap-skip-before-dial. **Reject:** address-granularity bookkeeping (v2+) |
| **go-libp2p conngater** (`conngater.go`) | None — persistent block lists (peer/addr/subnet) are *access control*, operator-declared, datastore-persisted | N/A — no backoff, no reliability semantics | N/A | N/A | **Reject entirely** for this milestone's purposes (AF-2): reliability must be self-healing, not operator-persistent |
| **go-graphsync / boxo-graphsync** (architecture, training data — LOW-MEDIUM confidence) | Peer-scoped requests; responses attributed to the requesting peer by construction | N/A | Request→peer binding inherent | N/A | **Adopt (verify during implementation):** the peer-scoped request as the attribution unit — our vendored layer already half-implements this (`onBlock`/`onResponse` carry the peer) |

## Sources

- **IPFS boxo bitswap** — `how-bitswap-works.md` (sessions, peer selection, simulated DONT_HAVE, PeerManager, periodic search widening) — official repo docs — **HIGH**
- **Bitswap protocol spec** — `specs.ipfs.tech/bitswap-protocol/` (want-have/want-block, HAVE/DONT_HAVE, CANCEL) — **HIGH**
- **gossipsub v1.1 spec** — `libp2p/specs` `pubsub/gossipsub/gossipsub-v1.1.md` (P1–P7, thresholds, decay, RetainScore, opportunistic grafting, PRUNE backoff) — **HIGH**
- **go-libp2p swarm** — `p2p/net/swarm/swarm_dial.go` current master (DialBackoff formula + clear-on-success, filterKnownUndialables, black-hole detector, metrics tracer, canonicallog sampling) — **HIGH**
- **go-libp2p conngater** — `p2p/net/conngater/conngater.go` (persistent block lists = access control) — **HIGH**
- **Vendored ipfs-lite-cpp graphsync** — local code `thirdparty/ipfs-lite-cpp/ipfs_lite/ipfs/graphsync/impl/graphsync_impl.cpp` (`onBlock(from, …)`, `onResponse(peer, …)`, `// TODO peer ratings`, per-CID single-in-flight guard in `makeRequest`), `graphsync.hpp:90` (`BlockCallback = std::function<void(CID, Buffer)>`) — **HIGH (verified in-repo)**
- **Our existing machinery** — `SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp` (getBackoffTimeout, IsOnBlackList, RecordSuccessfulConnection, RecordCIDFailure, MoveRoutePeerToFront, getNode failover loop, IsConnectionFailureStatus), `crdt_datastore.cpp` (SeedNextExternalRoot, failed-root ladder, retry worker) — **HIGH (verified in-repo)**
- **Training-data-only claims (flagged):** go-graphsync peer-scoped attribution architecture — **LOW–MEDIUM**; kubo `ipfs bitswap stat` CLI surface and gossipsub ScoreInspector API — **MEDIUM** (not re-verified this session); original bitswap ledger debt-ratio — **MEDIUM** (serving-side fairness, not selection; not load-bearing for our mapping)
