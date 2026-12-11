# Project Research Summary

**Project:** GNUS SuperGenius — v2.4 "DAG Sync Reliability with Undialable Peers" (workstream `dagsync-reliability`, root repo `W:\gnus\GeniusNetwork`)
**Domain:** CRDT DAG-sync reliability — serving-peer attribution, per-peer reliability ordering, sync-failure observability (C++17/20, vendored ipfs-lite-cpp graphsync)
**Researched:** 2026-12-11
**Confidence:** HIGH (overall) — nearly every load-bearing claim below is verified at `file:line` against the actual source, read 2026-12-11

## Executive Summary

This is a reliability-hardening milestone on an existing, fully in-repo system — not a greenfield build. All four researchers converge on one diagnosis: the sync pathology (measured **86 dials/hour at a flat 15–40 s cadence to one dead peer**, plus wrong-peer child routes) traces to a **single seam** where serving-peer identity exists and is discarded. `GraphsyncImpl::onBlock(const PeerId &from, ...)` receives the true server (`graphsync_impl.cpp:223`) but the public `Graphsync::BlockCallback` is `std::function<void(CID, common::Buffer)>` (`graphsync.hpp:90`), so `from` is dropped at `block_cb_(cid, std::move(data))` (`graphsync_impl.cpp:268`). Downstream, `GraphsyncDAGSyncer::BlockReceivedCallback` *guesses* the server as `GetRoute(cid)`'s first entry — under failover, the dead peer — and credits it with `RecordSuccessfulConnection`, fabricating `ever_connected` history that pins the dead peer to the short 5 s→30 s backoff ladder forever. The fix is surgical: extend one vendored typedef, pass one already-in-scope argument, and credit the real peer. **No new third-party libraries; no wire-format changes.**

The three features form a strict data-dependency chain — **attribution → stats → ordering** (bad credit poisons stats; bad stats poison ordering) — with observability partially parallel (its no-route/job-level half has no attribution dependency). The single largest execution risk is not the code but the **branch/build logistics**: thirdparty statics are built from the "coldstorage" line while SuperGenius work proceeds on develop. Reconciled finding: there is no branch literally named `coldstorage`; the built line is `dev_db_storage` @ `8f0e194`, which *already contains* the moltenvk static-archive fix (`da17826`) *and* a merge of `origin/develop` (`3e11cb5`). The ipfs-lite-cpp `BlockCallback` signature change must therefore land on a new ipfs-lite-cpp branch, be pinned via a submodule bump on a **thirdparty branch cut from `dev_db_storage`**, be rebuilt, and be proven to compile+link with develop-side SuperGenius **before** any dagsyncer work starts. A second, equally hard constraint from the pitfalls research: **the minimal per-peer counter set (dials, dial failures, blocks served, no-route resets) must ship in the same phase as the credit fix** — otherwise the fix's effect (dial rate collapsing from ~86/hour to ladder-shaped <10/hour) is unverifiable, exactly as today's bug was only measurable by manual log analysis (3,584 per-CID "No route" ERROR lines vs. ~6 visible job failures per session).

Key mitigations baked into the recommended approach: evidence-based stats only (announcements are discovery, never reliability evidence); ordering is advisory-only and never vetoes the blacklist's retry release (cold-start/starvation protection); a NEW stats table separate from `BlacklistEntry` (punishment-state semantics must not be conflated with cumulative reliability counters); `steady_clock` for all new timing state; and multi-node tests construct undialability *deliberately* (fabricated routes / unbound ports, OS-assigned ports) rather than by port-collision accident.

## Key Findings

### Recommended Stack

Zero new dependencies — all three features are satisfied by the existing validated stack plus one vendored-interface extension. The fork is GNUS-owned (`GeniusVentures/ipfs-lite-cpp`, re-namespaced `sgns::ipfs_lite`, 272 commits past upstream tag v.5), so there is no external-compatibility constraint on the signature change; its blast radius is exactly two consumers (SuperGenius + the vendored acceptance test), verified by workspace-wide search (GeniusSDK: zero references; GeniusWallet: structurally impossible).

**Core technologies (all existing, pins verified via git 2026-12-11):**
- **ipfs-lite-cpp (GeniusVentures fork)**: extend `Graphsync::BlockCallback` to carry the serving peer; pass `from` at the drop point — the peer is already plumbed through the entire internal chain (`peer_context.cpp:698` → `network_fwd.hpp:38` → `graphsync_impl.cpp:223`) and discarded at one line
- **thirdparty superbuild** (`dev_db_storage` @ `8f0e194`): rebuild vehicle — new branch off `dev_db_storage` + ipfs-lite-cpp submodule bump; the only thirdparty-repo change is the submodule pointer
- **SuperGenius** (`origin/develop` @ `f29102810`): consumer side of all three features — credit logic, route ordering, sync-failure accounting
- **libp2p / Boost / CMake / GTest**: existing pins unchanged — `PeerId` already flows through the exact interfaces being changed

**Critical version requirements (branch matrix — git state verified):**

| Component | Milestone Target | Binding Constraint |
|-----------|------------------|--------------------|
| ipfs-lite-cpp | new `dev_dagsync` branch from current pin `6a7e9d0` (`dev_elmbridge` = `origin/develop` `0b6f1a5` + 1 orthogonal nodiscard commit), pushed to GeniusVentures fork | Typedef change + test update; branch must exist and be pushed **before** the submodule bump |
| thirdparty superbuild | new branch (e.g. `dev_dagsync_reliability`) cut from **`dev_db_storage` @ `8f0e194`** | Must contain moltenvk fix `da17826` (operator constraint) — `dev_db_storage` satisfies it and already merged develop (`3e11cb5`); cutting from raw `develop` would drop the fix or force a cherry-pick |
| SuperGenius | develop-line workstream branch | Won't compile against old statics once the callback changes — this makes the thirdparty leg a **hard first step**, not parallel work |

Do NOT branch ipfs-lite-cpp from the fork's local `develop` (`4011803`) — it is ancient upstream state and lacks the GNUS graphsync fix series (`87766a9`, `56afae0`, `2864a58`, ...) that `origin/develop` carries.

### The Attribution Seam (verified evidence chain)

The serving peer is ground truth at every hop until the last one:

| Hop | Location | Fact |
|-----|----------|------|
| Stream read | `peer_context.cpp:690-699` | `PeerContext::onReaderEvent` defers `fb.onBlock(peer, root_cid, cid, bytes)` — `peer` is the stream's remote peer (the actual server) |
| Feedback interface | `network_fwd.hpp:38` | `onBlock(const PeerId &from, ...)` — `from` is part of the internal contract |
| Impl | `graphsync_impl.cpp:223` | `GraphsyncImpl::onBlock` receives it (also updates `tracked_requests_` activity) |
| **Drop point** | `graphsync_impl.cpp:268` | `block_cb_(cid, std::move(data))` — `from` discarded here; the only semantic gap in the chain |
| Public type | `graphsync.hpp:90` | `BlockCallback = std::function<void(CID, common::Buffer)>` — no peer parameter |
| Consumer | `graphsync_dagsyncer.cpp:594-609,659` | `StartSync` lambda → `BlockReceivedCallback(cid, buffer)` |

Corroboration that this is a known upstream non-feature, not a design wall: `GraphsyncImpl::onResponse(const PeerId &peer, ...)` (graphsync_impl.cpp:149) *also* receives and drops the peer, directly under the comment `// TODO peer ratings according to status` (:151) — this milestone builds the first piece of exactly that TODO. Block-level attribution via `from` is the **only** ground truth available: one message can carry blocks for multiple roots, and root attribution is already approximate ("the network layer attributes every block in a message to the first block's CID", graphsync_impl.cpp:240-243).

**Recommended signature:** `std::function<void(const PeerId &from, CID cid, common::Buffer data)>` — all parameters already exist at the call site; nothing new crosses the wire (**no protobuf/wire change, no protocol-version concern**). `RequestProgressCallback` does NOT need the same change — `getNode` closes over its target peer per request, so request-path progress is already peer-attributable at the SuperGenius side. Do not add a parallel registration API (`setBlockCallbackWithPeer`) alongside the old one — dual paths for one consumer is needless complexity.

### The Miscredit Mechanism (the bug being fixed)

`GraphsyncDAGSyncer::BlockReceivedCallback` (`graphsync_dagsyncer.cpp:659`) runs on the libp2p io thread and fires *before* the DAG worker's 100 ms polling loop observes COMPLETED — at which moment `routing_[cid]` is still in arrival order (dead peer first; `MoveRoutePeerToFront` only runs after the worker's cache grab). So:

- `RecordSuccessfulConnection(GetRoute(cid).first)` (:712) — i.e. `RecordSuccessfulConnection(deadPeer)` — resets `failures = 0` and sets `ever_connected = true` (:1037-1048). `ever_connected` is the discriminator between `getBackoffTimeout`'s two ladders (:947-975): ever-connected peers escalate 5 s→30 s cap; never-connected peers escalate 10 s→**30-min** cap. Misattribution flips an undialable peer onto the short ladder *permanently* — the measured 86 dials/hour.
- `ClearCIDFailure(deadPeer, cid)` (:715) erases the 4 s content suppression.
- `AddRoute(child_cid, deadPeer, address)` (:721) plants the dead peer as first route for every child link → the next DAG level starts on the dead peer → **the loop is self-reinforcing through route inheritance** (compounded by `InheritRoutes`, crdt_datastore.cpp:418/434).
- Additional attribution classes hidden in the same missing field (Pitfalls P3): *relayed blocks* (multi-root messages) and *unsolicited blocks* (no request context — the `"Block received without CRDT asking for it explicitly"` case at :699-701) may arrive from a peer in no route list at all; the guess credits an unrelated peer.

A second blame-corruption class (Pitfalls P9, known limitation): `tracked_requests_` is keyed by CID only and survives the 20 s fetch budget by 2–3 minutes (`kCleanupIntervalMs`=120 s, `kRequestActivityTimeoutMs`=180 s, graphsync_impl.hpp:112/115). A zombie IN_PROGRESS entry blocks the failover request to the live peer (rejected at `makeRequest`, graphsync_impl.cpp:117-126), the loop then polls the stale entry until budget expiry, and `RecordCIDFailure(livePeer, cid)` blames a peer that was **never dialed**.

### The Branch/Ordering Constraint (reconciled)

The four research files initially differ on the carry mechanism and branch strategy; reconciliation:

1. **Attribution shape** — FEATURES presented two options as a phase-level design decision; STACK, ARCHITECTURE, and PITFALLS all independently land on the same answer. **Resolved: vendored-layer plumbing (Option A)** — extend `BlockCallback` and pass `from`. The SuperGenius-only correlation alternative reproduces the bug elsewhere: requests are deduped per root CID, unsolicited child blocks have no request context, and one message can carry several roots with root attribution already approximate — correlation is a guess, `from` is ground truth. Option B (per-request bookkeeping in SuperGenius) is retained **only as a contingency if the thirdparty rebuild is blocked**, and its SuperGenius-side consumer shape (peer-aware `BlockReceivedCallback`) is identical, so no rework cascades.
2. **Branch base** — ARCHITECTURE suggests branching ipfs-lite-cpp from `origin/develop` (`0b6f1a5`); STACK suggests the current pin `6a7e9d0` (`develop` + 1 orthogonal nodiscard commit). These are one orthogonal commit apart; **resolved: branch from the pin `6a7e9d0`** to keep the nodiscard fix in the build. The binding constraint is elsewhere: the **thirdparty superbuild branch must be cut from `dev_db_storage` @ `8f0e194`** — the verified identity of the operator's "coldstorage branch" (no literal `coldstorage` ref exists in local or remote thirdparty refs). `dev_db_storage` already carries the moltenvk fix (`da17826`) *and* the develop merge (`3e11cb5`), which resolves FEATURES' open question ("same-branch cherry-pick or develop-side re-apply?") — neither is needed; land once on the built line.
3. **Observability anchor** — the milestone prompt's "silent no-route reset" is imprecise; ARCHITECTURE's correction holds: `HandleRootCIDBlock` already calls `MarkJobFailed` on every failure path (crdt_datastore.cpp:1192,1200,1211), so failed roots enter the retry ladder. What's actually missing is **reason capture**, the **no-route vs. all-peers-dead distinction**, the **give-up event**, and any **aggregate surface** (see Observability Shape below). Also corrected: there is no `GetNodeWithRouteBudget` function — the bounded failover is the loop inside `getNode` (`graphsync_dagsyncer.cpp:225-483`).

**Build-order constraints (hard):** (1) ipfs-lite-cpp `dev_dagsync` branch pushed → (2) thirdparty branch off `dev_db_storage` + submodule bump + rebuild statics with an operator-visible build log → (3) fresh-clone proof that coldstorage-built thirdparty + develop SuperGenius compile and link **before** dagsyncer work starts (the workspace has fresh scars: `sgproc_build_errors.txt`, `cmake_output.txt`). Build order thirdparty → SuperGenius is otherwise unchanged; no CMake wiring changes.

### Stats vs. Blacklist Separation (feature 2 design constraint)

**A NEW `PeerReliabilityStats` table, keyed by `PeerKey`, with its own dedicated mutex — do NOT extend `BlacklistEntry`.** Three reasons:

1. **Lifecycle mismatch:** `BlacklistEntry` is punishment state — reset-on-success consecutive-failure semantics feeding `getBackoffTimeout`'s two regimes. Reliability ordering needs *cumulative, decayed* counters that must **not** be reset by one success; conflating them changes blacklist behavior as a side effect.
2. **Key mismatch:** `blacklist_` is keyed by `Multihash`; the ordering site iterates `PeerKey` (stable, append-only registry, `graphsync_dagsyncer.cpp:69-93`). Keying stats by `PeerKey` matches `RouteMapType` and avoids multihash conversion in the hot path.
3. **Testability:** a separate table is independently exercisable without touching backoff timing (the file already has a `SetBlacklistBackoffTimeoutForTest` override seam).

Design rules from the combined research: stats are **evidence-based only** — updated by dial outcomes and served blocks, never by pubsub announcements (announcement is discovery, not serving capability); unknown peers rank **neutral-mid** (above known-bad, below proven-good) to avoid cold-start starvation; successes must *create* entries (the existing `RecordSuccessfulConnection` only mutates existing ones — asymmetric-update bug); decay/retention is mandatory (gossipsub `DecayInterval`/`RetainScore` pattern — counters decay to ~1%, bounded retention after disconnect, full heal in minutes at 5-node fleet scale); all new timestamps use `std::chrono::steady_clock` (existing wall-clock sites corrupt silently on NTP steps via unsigned underflow). Ordering is **advisory only** — it sorts candidates and never adds skips or vetoes the blacklist's retry release. Keep the existing three-tier blame taxonomy intact (per-peer connectivity / per-(peer,CID) content / per-CID last status) — the stats score is a fourth, ordering-only signal.

### Observability Shape (feature 3)

The accounting seam today: `pending_jobs_` is `map<CID, JobStatus>` (PENDING/COMPLETED/FAILED only — **reason dropped at `MarkJobFailed`**, crdt_datastore.hpp:92-97/715); `GetJobStatus` can answer "failed", never "why". `getNode`'s terminal failure is a single `Error::ROUTE_NOT_FOUND` (graphsync_dagsyncer.cpp:477-478) conflating "nobody advertised this CID" with "providers advertised but all are dead" — different operational meanings and remedies. After `MAX_FAILED_ROOT_RETRIES` the root is erased from `failedRootRetries_` with one log-only give-up warn (crdt_datastore.cpp:2186) — "still retrying" vs. "given up, waiting for sender rebroadcast" are indistinguishable. `failedRootRetryCount_` is atomic but exposed only via a `...ForTest` accessor — production has no reader.

Recommended (SuperGenius-only, no thirdparty change): reason capture in `MarkJobFailedLocked` (pass the already-available `outcome::result` error, or a parallel `map<CID, FailureRecord{error_code, first/last_failure_ms, attempts}>` under `dagWorkerMutex_`); a new `GraphsyncDAGSyncer::Error` value (e.g. `ALL_ROUTES_EXHAUSTED`) distinguishing the two no-route cases via skip-reason counters in the getNode loop; a queryable give-up terminal state (`JobStatus::GIVEN_UP` or equivalent) plus an aggregate accessor (`GetSyncHealth()` → pending/active/failed/retrying/given-up counts); periodic WARN-level summary rollup. Do NOT instrument `SeedNextExternalRoot` beyond what `HandleRootCIDBlock` already reports; do NOT grow this into a gRPC/GlobalDB surface this milestone (keep it at `CrdtDatastore` accessors — exposure is a follow-on). Two access-pattern rules: pure snapshot reads (never `IsOnBlackList`, which mutates on expiry — an observer effect that would restart backoff windows on every metrics poll), and every new counter must have a non-test production consumer.

### Expected Features

**Must have (table stakes, P1):**
- **F1: serving-peer attribution** — peer threaded from `onBlock` through to `BlockReceivedCallback`; success credit, `ClearCIDFailure`, and child-`AddRoute` use the actual server, never `GetRoute(cid).first`. Foundation for everything else.
- **F2: reliability-ordered route selection** — per-peer decayed success stats; candidate ordering before the failover loop; dead-peer cost collapses from repeated 20 s timeouts to blacklist-expiry-cadence retries. The milestone's headline user-visible outcome. (Its cheap-skip half largely falls out of F1 alone: once dead peers stop being credited, the existing never-connected escalation carries them to 30-min cadence with zero new code.)
- **F3: sync-failure observability** — no-route resets counted per job/root with failure-class breakdown, per-peer dial-outcome tallies, periodic summary log. Without it, regressions of F1/F2 are invisible (the 3,584-vs-6 log gap is the proof).
- **Preserve invariants** — RS_TIMEOUT exclusion from connection-blacklisting, the 4 s CID-suppression < 5 s root-retry-base relationship, and the 20 s budget < 120 s graphsync sweep — explicitly regression-tested under the new attribution paths.

**Should have (P2):** per-peer dial-outcome tallies (needs F1); explicit pinning of the suppression/ladder invariant as a test (D-4).

**Defer (v1.x/v2+):** ε-probe exploration factor (blacklist expiry already re-probes; document, don't build); latency EWMA; metrics/gRPC surface beyond log rollups; persistent stats across restarts; root-scoped session pools; multi-address-level dial accounting; persistent peer bans (anti-feature); full gossipsub P1–P7 score port (anti-feature — mis-tuned scores silently degrade sync); parallel racing of providers (structurally forbidden by `tracked_requests_` IN_PROGRESS guard anyway); DHT/content router (60 s pubsub rebroadcast is the existing analog).

### Architecture Approach

Minimal-change shape across two repos. In thirdparty: one typedef + one functional line + mechanical test updates (~6 files). In SuperGenius: replace the `GetRoute` guess in `BlockReceivedCallback` with the received `from` (registry-based address lookup for child routes, register-on-first-block if absent); a new stats table + `ReliabilityScore` (pure function over the struct, unit-testable); a `std::stable_sort` of the **local** route-key copy in `getNode` immediately after `GetRouteKeys` returns it (deliberately NOT inside `GetRouteKeys`/`GetRoute`, whose first-entry semantics other paths consume); the observability additions in `crdt_datastore`. Explicitly unchanged: the `CrdtDatastore` worker-loop ordering, `PubSubBroadcasterExt` announce gating, the `DAGSyncer` abstract interface (`CustomDagSyncer` test double unaffected — verified), `BlacklistEntry` semantics, `AddRoute` insertion order, `MoveRoutePeerToFront` (stays, becomes *consistent* with credit after F1).

**Major components:**
1. **Vendored graphsync layer** (thirdparty/ipfs-lite-cpp) — peer-aware `BlockCallback`; the only thirdparty-touching change
2. **`GraphsyncDAGSyncer`** (SuperGenius/src/crdt) — credit fix, stats table + score, route ordering, skip-reason counters
3. **`CrdtDatastore`** (SuperGenius/src/crdt) — reason capture, give-up terminal state, aggregate sync-health accessors

**Concurrency pattern to follow (established in-file):** one map + one mutex + self-locking leaf helpers; never hold two of `routing_`/`registry_`/`blacklist_`/`cid_failures_`/`request_status_`/new-stats simultaneously; no callbacks or logging-heavy work under a lock (both repos have already paid for this discipline — thirdparty commits `56afae0` "feedbacks outside state_mutex_" and `2864a58` "never call out under requested_cids_mutex_"). The new stats map follows the same rules; `BlockReceivedCallback` mutates from the libp2p io thread, `getNode` from the DAG worker thread (default 1 worker, serialized).

### Critical Pitfalls

1. **Miscredited success fabricates connection history (P1/P2)** — the 86 dials/hour mechanism plus self-reinforcing wrong child routes. Avoid: plumb `from`; only set `ever_connected` on evidence of a *dialed* connection (consider a separate `served_data` fact distinct from `ever_connected` so push-path credit can't fabricate dial history); failover unit test asserting credit lands on the live peer and the dead peer never gains `ever_connected` or advances in child routes.
2. **Vendored signature change across a branch-skewed build (P16)** — the highest-recovery-cost pitfall (revert, rebuild, re-apply). Avoid: land the thirdparty change first on the *built* branch (`dev_db_storage`-cut), acceptance-test updated in the same commit, fresh-clone compile+link proof before dagsyncer work; one atomic hard signature break (greppable) — no parallel old/new callback paths.
3. **Silent resets / no accounting (P12)** — every terminal state needs a monotonic counter and a health surface; the minimal counter set must land **with the credit fix or the fix is unverifiable**.
4. **Cold-start starvation + compounding suppression (P5/P11)** — ordering must be advisory-only; unknown peers neutral-mid; stats must never veto a blacklist release; every new window must obey the suppression < retry-ladder invariant (write the cross-layer invariant table); sole-route regression test (one route, one peer, all layers active → CID still fetched — the canonical past bug).
5. **Bookkeeping artifacts blamed as peer faults (P9)** — zombie IN_PROGRESS blocks failover and blames the never-dialed live peer; async rejection statuses land on the wrong peer (`RequestProgressCallback` has the same missing-sender problem). Avoid: classify every failure signal at record time; budget exhaustion blames the job, not the last-tried peer; scope the `tracked_requests_` (cid, peer) keying question explicitly (fix vs. document as known limitation).

**Test-infrastructure pitfalls (P13/P14/P15):** RAII-guard the existing process-global `SetBlacklistBackoffTimeoutForTest` seam the moment the file is touched; give new stats an injectable clock (assert state transitions and counters, never elapsed wall time); construct undialability deliberately (fabricated PeerId/address routes or unbound ports — never port collisions, which are indistinguishable from the failure mode under test); OS-assigned ports (`Start(0, {})` pattern) or pinned-unique ports, never the 40000s production band.

## Implications for Roadmap

### Phase 1: Thirdparty — peer-aware BlockCallback (vendored signature change + branch/rebuild)
**Rationale:** Hard build-order dependency — SuperGenius `GraphsyncDAGSyncer` won't compile until the new signature exists in the built statics; isolating the thirdparty leg contains the branch/rebuild cost and the coldstorage/develop divergence (where build surprises live).
**Delivers:** `dev_dagsync` branch on the ipfs-lite-cpp fork (typedef + `from` passed at graphsync_impl.cpp:268 + acceptance-test updates, one atomic commit); `dev_dagsync_reliability` thirdparty branch cut from `dev_db_storage` @ `8f0e194` with the submodule bump; rebuilt statics with an operator-visible build log; fresh-clone compile+link proof with develop-side SuperGenius.
**Addresses:** The plumbing half of F1 (TS-1).
**Avoids:** P16 branch skew (its critical path); the alternative SuperGenius-side correlation (encoding the guess as architecture).
**Research flag:** Needs deeper research during planning — build-plan-level investigation of exactly which branch CI builds and whether the moltenvk/coldstorage adjustment interacts with the rebuild legs (esp. macOS).

### Phase 2: Attribution fix + minimal verification counters (SuperGenius consumer)
**Rationale:** Every later feature's data quality depends on correct credit; and the fix is *unverifiable without the counters* — Pitfalls P12 is explicit: "ship the minimal counter set with the credit fix, not after ordering." One phase, atomic.
**Delivers:** Peer-aware `BlockReceivedCallback` (credit `from`, `ClearCIDFailure(from)`, registry-based child `AddRoute`); explicit unknown-sender handling (data stored, no credit, no route mutation); the minimal counter set (dial attempts/failures per peer, blocks-served per peer, no-route resets — each with a production consumer); RAII guard on the existing test seam; the dead-first-route failover unit test (credit lands on the live peer).
**Addresses:** F1 complete (TS-1, TS-2's enabling half); the miscredit mechanism (Pitfalls P1/P2/P3).
**Avoids:** P1, P2, P3, P14, and the "looks done but isn't" push-path/unknown-sender gaps.
**Patterns:** Well-documented in-repo — file:line verified; skip deep research.

### Phase 3: Per-peer reliability stats (SuperGenius-only)
**Rationale:** Stats computed before attribution is fixed would encode the bug into the ordering signal; now the credit is correct, the stats table can be built and validated (observable via logs/tests, no ordering behavior change yet).
**Delivers:** New `PeerReliabilityStats` map keyed by `PeerKey` with its own mutex; record calls at the existing credit/failure sites; decay + bounded retention; `ReliabilityScore` as a pure function; `steady_clock` mandate; injectable clock for tests; evidence rules (dials + served blocks only — announcements never).
**Addresses:** F2's data layer (TS-6, D-1's foundation); the stats-vs-blacklist separation.
**Avoids:** P4 (announcement ≠ serving), P5 cold-start (neutral unknowns), P6 decay/asymmetric-update, P7 wall-clock, P8 taxonomy collapse.
**Research flags:** (a) `tracked_requests_` (cid, peer) keying scope decision — vendored behavioral change with blast radius beyond this milestone; decide fix vs. document in this phase's context step. (b) F-1 unbounded `routing_`/`peer_registry_` growth — decide explicitly whether the new stats map pulls the deferred eviction item forward (must not add a *second* unbounded structure with different lifetime semantics).

### Phase 4: Reliability-ordered route selection (SuperGenius-only)
**Rationale:** Depends on Phase 3's data (transitively Phase 1's correctness); `stable_sort` of the local route-key copy is a small, well-bounded change once the score exists.
**Delivers:** Reliability-ordered candidate iteration in `getNode`; skip-reason counters (shared plumbing with observability); acceptance verified in the [dead, alive] scenario (live peer tried first; measured dial rate to the dead peer drops to ~2/hour at 30-min backoff); the sole-route and released-but-starved regression tests; the cross-layer invariant table.
**Addresses:** F2 complete (TS-4, D-1); the milestone's headline outcome.
**Avoids:** P5, P11 (advisory ordering, no skip-veto); P10 herd concentration visibility (via the counters).
**Patterns:** Well-documented in-repo; skip deep research (external bitswap session patterns MEDIUM — only relevant if borrowing the want-have/want-block split, which is deferred anyway).

### Phase 5: Sync-failure observability (SuperGenius-only; partially parallel)
**Rationale:** The no-route/job-level half has **no attribution dependency** (`ROUTE_NOT_FOUND` is attributable at the getNode level) and can run parallel to Phases 3–4 or slot last; the per-peer dial-outcome tallies depend on Phase 2. Cheapest after Phase 1 because the exhausted-routes vs. no-route distinction wants the skip-reason counters that naturally live in the ordered loop — schedule the shared plumbing with Phase 4 if sequential.
**Delivers:** Reason capture in `MarkJobFailedLocked`; the `ALL_ROUTES_EXHAUSTED`-style distinct error; give-up terminal state; `GetSyncHealth()` aggregate accessor + periodic WARN summary rollup; pure snapshot accessors (no observer effect on `IsOnBlackList`).
**Addresses:** F3 complete (TS-7, D-3).
**Avoids:** P12 (terminal states without counters), P13 (observer-effect reads).
**Patterns:** Standard; skip deep research. Scope guard: stays at `CrdtDatastore` accessors — no gRPC/GlobalDB surface this milestone.

### Phase 6: E2E fleet validation (thin capstone)
**Rationale:** Multi-node acceptance of the milestone goal — "converges through reachable provider peers without degradation from undialable ones" — needs ≥3 nodes with *deliberately constructed* undialability; port-collision accidents produce tests that pass or fail for the wrong reason.
**Delivers:** The star-topology fleet test (one dialable hub, undialable announcers) verifying convergence, dial-rate collapse to ladder shape, and the health surface; fixture conventions locked (OS-assigned/pinned-unique ports, deliberate undialability, `base_crdt_test` teardown order).
**Addresses:** The milestone goal statement end-to-end.
**Avoids:** P15, P10 (fleet-scale behavior under the star topology).
**Patterns:** In-repo prior art is strong (documented port-collision incidents + the `Start(0, {})` pattern); skip deep research, but budget for timing-race hardening.

### Phase Ordering Rationale

- **Strict data-dependency chain:** attribution → stats → ordering (bad credit poisons stats; bad stats poison ordering). The research is unanimous; building ordering first would encode the current bug into the ordering signal permanently.
- **Thirdparty leg is a hard first step, not parallel work:** the SuperGenius consumer won't compile until the rebuilt statics exist; isolating it also isolates the coldstorage/develop branch risk (the highest-recovery-cost pitfall).
- **Counters ship with the credit fix:** Pitfalls P12 — without the minimal per-peer counters, the credit fix's headline effect (86/hour → ladder-shaped) is unmeasurable; this session's 3,584-vs-6 log gap proves the observability deficit is real today.
- **Observability splits:** the no-route/job-level half is attribution-independent (parallelizable with Phases 3–4); the per-peer tallies ride Phase 2's counters. Its skip-reason plumbing is shared with Phase 4's loop — schedule together if sequential.
- **Grouping by repo boundary:** exactly one phase touches thirdparty; everything else is SuperGenius-internal on the develop line without coldstorage interference — the branch strategy is the grouping rationale as much as the code dependency.

### Research Flags

Phases likely needing deeper research during planning:
- **Phase 1 (thirdparty leg):** which branch CI actually builds; moltenvk/coldstorage interaction with the rebuild legs (esp. macOS) — build-plan-level investigation before the thirdparty leg is estimated. Git state itself is verified; the *CI pipeline* behavior is not.
- **Phase 3:** `tracked_requests_` (cid, peer) keying scope decision (vendored change, blast radius beyond this milestone); F-1 route-map eviction pull-forward decision.

Phases with standard patterns (skip research-phase):
- **Phase 2:** every integration point verified at file:line; failover-credit test design fully specified by the research.
- **Phase 4:** the ordering site, sort mechanics, and score design are fully specified; external patterns only needed for deferred features.
- **Phase 5, Phase 6:** in-repo prior art is strong and documented; scope is accessors + fixtures.

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | HIGH | Every interface claim verified by direct read of actual source at file:line on 2026-12-11; git branch state verified; blast radius measured by workspace-wide search. No training-data-only claims. |
| Features | HIGH (shape) / MEDIUM (constants) | External systems verified from official specs (boxo docs, bitswap spec, gossipsub v1.1 spec, go-libp2p swarm/conngater source); our machinery verified in-repo. Exact adoption constants (decay, retention, thresholds) are ours to derive — fleet is a 5-node star, not a global network. |
| Architecture | HIGH | All integration points verified at file:line; the one MEDIUM item (branch/build-state reconstruction) is resolved by STACK's git verification: "coldstorage" = `dev_db_storage` @ `8f0e194`. |
| Pitfalls | HIGH (code-cited) / MEDIUM (external patterns) | All code-cited pitfalls verified in context; go-libp2p-pubsub `score_params.go` fetched and read directly; bitswap session details and go-graphsync attribution architecture are training-data (LOW–MEDIUM, flagged, not load-bearing). |

**Overall confidence:** HIGH — the strongest available evidence class (first-party code inspection) for nearly every load-bearing claim.

### Gaps to Address

- **CI build-branch verification:** which thirdparty branch CI actually builds, and whether the moltenvk adjustment interacts with the rebuild legs — resolve during Phase 1 planning before estimating the thirdparty leg.
- **Zombie IN_PROGRESS / `tracked_requests_` keying:** (cid, peer) composite keying is a vendored change beyond this milestone's scope — explicit fix-vs.-document decision in Phase 3's context step. Also consider explicit cancel removing tracked entries to shrink the zombie window below the 20 s fetch budget.
- **Stats tuning constants:** decay interval, retention, neutral-mid score, thresholds — not derivable from external specs (fleet scale differs); derive empirically with the Phase 2 counters.
- **`ever_connected` semantics:** whether push-path `served_data` should be a distinct fact from dial-established `ever_connected` — a Phase 2 design decision with a test either way.
- **F-1 unbounded map growth:** `routing_`/`peer_registry_`/`blacklist_` never evict (deferred debt) — the new stats map must attach to the existing registry lifetime, and Phase 3 must decide explicitly whether to pull eviction forward.
- **E2E measurement methodology:** the dial-rate acceptance criterion (~86/hour → ladder-shaped <10/hour) needs a concrete measurement harness — the current number came from manual log analysis.
- **`RequestProgressCallback` peer-identity gap:** async rejection statuses (`RS_REJECTED_LOCALLY`) can be attributed to the wrong peer — out of the signature-change scope; document as a known limitation or small follow-on.
- **External claims to re-verify if borrowed:** go-graphsync peer-scoped attribution (LOW–MEDIUM); bitswap want-have/want-block broadcast-reduction (MEDIUM) — only if the ordering phase later borrows those patterns.

## Sources

### Primary (HIGH confidence — direct source reads, 2026-12-11)
- `thirdparty/ipfs-lite-cpp/ipfs_lite/ipfs/graphsync/graphsync.hpp` — :7-9 (libp2p imports), :90 (`BlockCallback` typedef, no peer), :96 (`start`), :103-107 (`RequestProgressCallback`)
- `thirdparty/ipfs-lite-cpp/ipfs_lite/ipfs/graphsync/impl/graphsync_impl.cpp` — :58, :66-68, :83, :92-133 (makeRequest CID-dedup), :149-151 (onResponse + TODO peer ratings), :220, :223 (onBlock with `from`), :240-243 (first-block-CID attribution), :268 (**the drop point**)
- `thirdparty/ipfs-lite-cpp/.../impl/network/network_fwd.hpp:38`; `.../network/peer_context.cpp:30-54,628,690-699` (`fb.onBlock(peer, ...)` — ground truth); `impl/graphsync_impl.hpp:75,85-89,106,112,115`; `impl/local_requests.hpp/.cpp`
- `thirdparty/ipfs-lite-cpp/test/core/ipfs_lite/ipfs/graphsync/graphsync_acceptance_test.cpp` — :34,:37,:115,:155
- `SuperGenius/src/crdt/graphsync_dagsyncer.hpp` — :37, :45-53, :47-48, :55-70 (BlacklistEntry), :170-180, :203, :210-213, :281-307
- `SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp` — :23-29 (timeout constants), :69-93, :122/:145, :168-224, :225-486 (getNode failover loop), :594-609, :659-727 (BlockReceivedCallback + the guess), :947-975 (getBackoffTimeout two ladders), :1037-1048, :1066/:1081, :1097, :~1140/:~1155, :1187 (IsConnectionFailureStatus)
- `SuperGenius/src/crdt/impl/crdt_datastore.cpp` + `crdt_datastore.hpp` — worker ladder :90-139, `SeedNextExternalRoot` :187-210, `HandleRootCIDBlock` :1186-1213, failed-root ladder :2159-2260, `GetJobStatus` :2340-2356, test-only accessor :2726, enums :92-107/:715-742
- `SuperGenius/src/crdt/globaldb/pubsub_broadcaster_ext.cpp` — :248-268, :625-670 (announce → AddRoute)
- `SuperGenius/test/src/crdt/crdt_custom_dagsyncer.hpp:17` (test-double independence); `multiaccount/regtest/child_registration.cpp:199-207` + `bridge_race_fixture.hpp:335-341` (port-collision incidents); `blockchain/multi_node_finality_fault_test.cpp:1626-1631` (override usage); `graphsync/pubsub_graphsync_test.cpp` (`Start(0,{})`); `testutil/storage/base_crdt_test.cpp:95-160`
- Git state (verified 2026-12-11): SuperGenius `dev_prioritizeroute` == `origin/develop` `f29102810`; thirdparty `dev_db_storage` `8f0e194` (contains `da17826` + `3e11cb5`); ipfs-lite-cpp submodule `6a7e9d0`, fork `v.5-272-g6a7e9d0`, no `coldstorage` ref
- External specs/source read directly: IPFS boxo `how-bitswap-works.md`; bitswap-protocol spec; gossipsub v1.1 spec; go-libp2p `swarm_dial.go`, `conngater.go`; go-libp2p-pubsub `score_params.go` (fetched 2026-12-11)

### Secondary (MEDIUM confidence)
- go-legs (filecoin-project) per-publisher sync-state pattern — fetched, adjacent pattern
- kubo `ipfs bitswap stat` CLI surface; gossipsub ScoreInspector API — training data, not re-verified
- Bitswap session peer-selection / broadcast-reduction details — training data + doc-title evidence; flag if borrowed

### Tertiary (LOW confidence)
- go-graphsync peer-scoped attribution architecture — training data; verify during implementation if borrowed

---
*Research completed: 2026-12-11*
*Ready for roadmap: yes*
