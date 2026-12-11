# Architecture Research: DAG Sync Reliability with Undialable Peers (v2.4)

**Domain:** CRDT DAG-sync reliability — serving-peer attribution, per-peer reliability ordering, sync-failure observability (SuperGenius C++ + vendored ipfs-lite-cpp graphsync)
**Researched:** 2026-12-11
**Confidence:** HIGH — every integration point below was verified against the actual source at the stated `file:line`; no claims are derived from training data. The one MEDIUM item is the branch/build-state reconstruction (Section 8), where the on-disk checked-out branches are verifiable but the "thirdparty built from coldstorage" state is taken from the milestone context.

**Corrections to the milestone prompt (verified against code):**
- There is no `GetNodeWithRouteBudget` function. The route-iteration-with-budget is the failover loop inside `GraphsyncDAGSyncer::getNode` (`SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp:225-483`), bounded by `kTotalFetchTimeout` (20 s total, `graphsync_dagsyncer.cpp:26-29`) and `kInProgressRequestTimeout` (120 s per peer, `graphsync_dagsyncer.cpp:23-25`).
- "SeedNextExternalRoot's silent no-route reset" is not fully silent: `HandleRootCIDBlock` calls `MarkJobFailed` on every failure path (`crdt_datastore.cpp:1192,1200,1211`), so failed roots do enter the retry ladder. What is actually missing is *reason capture*, *no-route vs. all-peers-dead distinction*, the *give-up event*, and any *aggregate surface* — detailed in Section 5.

---

## 1. Current Architecture: Block Receipt, Route Decision, and Job Accounting

### 1.1 System Overview — the path a block takes from wire to credit

```text
[Remote peer serves blocks on a graphsync stream]
        │
        ▼ (libp2p io_context thread; stream read)
PeerContext::onReaderEvent              thirdparty/.../network/peer_context.cpp:628
  msg.data = vector<(CID, Buffer)>      (wire message, 1..N blocks)
        │
        ▼ deferFeedback lambda          peer_context.cpp:691-699
  root_cid = data.front().first         (FIRST-BLOCK attribution heuristic)
  fb.onBlock(peer, root_cid, cid, bytes)  peer_context.cpp:698   ← peer = PeerContext::peer = STREAM'S PEER (ground truth)
        │  (PeerContext::StateLock dtor flushes pending_feedbacks_
        │   OUTSIDE state_mutex_ — peer_context.cpp:30-54)
        ▼
GraphsyncImpl::onBlock(from, root_cid, cid, data)   impl/graphsync_impl.cpp:223
  tracked_requests_ lookup, root-cid fallback        graphsync_impl.cpp:230-236
        │
        ▼ block_cb_(cid, std::move(data))            graphsync_impl.cpp:268   ← ★ THE SEAM: `from` IS IN SCOPE AND DROPPED HERE
        │
        ▼ Graphsync::BlockCallback = void(CID, Buffer)   graphsync.hpp:90  (no peer in type)
GraphsyncDAGSyncer::StartSync lambda      SuperGenius/.../graphsync_dagsyncer.cpp:597-603
        │  graphsync_->start(dagService_, blockCallback)  graphsync_dagsyncer.cpp:609
        ▼
GraphsyncDAGSyncer::BlockReceivedCallback(cid, buffer)   graphsync_dagsyncer.cpp:659
  AddCIDBlock (LRU cache)                                 graphsync_dagsyncer.cpp:693
  GetRoute(cid)  ← GUESS: first entry of routing_[cid]    graphsync_dagsyncer.cpp:701
  RecordSuccessfulConnection(GUESSED peer)                graphsync_dagsyncer.cpp:712
  ClearCIDFailure(GUESSED peer, cid)                      graphsync_dagsyncer.cpp:715
  AddRoute(child cid, GUESSED peer, address)              graphsync_dagsyncer.cpp:721  ← dead-peer routes planted on children
```

### 1.2 The failover loop that the guess corrupts

`GraphsyncDAGSyncer::getNode` (`graphsync_dagsyncer.cpp:225-483`), running on the **CRDT DAG worker thread** (single worker by default, `crdt_datastore.hpp:663`):

1. Local probes: LRU cache (`GrabCIDBlock`) and MerkleDAG store, then `GetRouteKeys(cid)` — a *copy* of `routing_[cid]` in **arrival order** (insertion by `AddRoute`, `graphsync_dagsyncer.cpp:168-188`; parent order preserved by `InheritRoutes`, `:190-206`).
2. For each `peer_key` in order (`:251`): skip if blacklisted (`:260`), skip on recent per-(peer,CID) failure (`:266`, 4 s suppression, `graphsync_dagsyncer.hpp:210-213`), else `RequestNode` (`:280`) and poll `graphsync_->getRequestState(cid)` in a 100 ms wait loop.
3. Failure accounting per peer: dial/refused → `BlackListPeer` (`:293`); terminal status with connection-class code → `BlackListPeer` (`:395`); content-class failure or timeout → `RecordCIDFailure` (`:387,415,424`); success → `RecordSuccessfulConnection` + `MoveRoutePeerToFront` (`:359-361`).
4. All peers exhausted → `Error::ROUTE_NOT_FOUND` (`:477-478`).

**The race that breaks credit:** the serving peer's blocks arrive on the **libp2p io thread**, so `BlockReceivedCallback` fires *before* the 100 ms polling loop on the DAG worker observes `COMPLETED`. At that moment `routing_[cid]` is still in arrival order — the dead peer is still first (`MoveRoutePeerToFront` at `:321/330/361/372` only runs *after* the worker's cache grab succeeds). So `GetRoute(cid)` returns the **dead** peer, and:

- `RecordSuccessfulConnection(dead)` resets `failures=0`, `ever_connected=true`, `backoff_attempts=0` (`graphsync_dagsyncer.cpp:1037-1048`) — the dead peer gets the **shorter** ever-connected backoff regime (5 s·2^n cap 30 s vs. 10 s·2^n cap 1800 s, `getBackoffTimeout` at `:947-975`), i.e. it is retried *first* and *most often* — the exact opposite of the desired behavior.
- `ClearCIDFailure(dead, cid)` erases suppression (`:715`).
- Every child link of the received node gets a route pointing at the dead peer (`:721`), so the *next* level of the DAG walk starts on the dead peer too.

In the staging fleet (5 libp2p nodes on one VPS, star topology, one published inbound port): all five nodes announce heads over pubsub; `PubSubBroadcasterExt` decodes the announce and calls `AddRoute(cid, peer, addrs)` for every announced CID (`pubsub_broadcaster_ext.cpp:248-268` → `AddMultiCIDInfo` → `:641`). An off-host joiner therefore holds routes for all five providers but can dial only node 1 — announce order decides which dead peer is "first", and the mis-credit loop above keeps re-inserting dead peers at the front of child routes for the entire walk. This is the mechanically-confirmed motivation for features 1–3.

### 1.3 Component responsibilities (as-is)

| Component | Responsibility | Evidence |
|-----------|----------------|----------|
| `PeerContext` (thirdparty) | Per-peer streams; parses wire messages; **knows the serving peer**; defers feedbacks outside its state lock | `peer_context.cpp:628,691-699,30-54` |
| `GraphsyncImpl` (thirdparty) | Request tracking (`tracked_requests_`, keyed by root CID, one in-flight request per CID); block dispatch via `block_cb_`; receives `from` peer in `onBlock`/`onResponse` | `graphsync_impl.cpp:95-131,150-196,223-250` |
| `LocalRequests` (thirdparty) | RequestId → progress-callback map; cancellation; rejected-request delivery | `local_requests.hpp:180-199` |
| `GraphsyncDAGSyncer` | Routing table (CID→PeerKey vector, arrival order), peer registry (append-only, PeerKey stable), blacklist, per-(peer,CID) suppression, request-status map, the getNode failover loop, block cache | `graphsync_dagsyncer.hpp:88-93,262-307` |
| `CrdtDatastore` | DAG worker loop (selfCreated > rootCID jobs > failed-root retries > stalled deltas > `SeedNextExternalRoot`), job status map, failed-root retry ladder | `crdt_datastore.cpp:90-139,187-210` |
| `PubSubBroadcasterExt` | Head announces → initial `AddRoute` (route birth); blacklists gate announces at `:255` | `pubsub_broadcaster_ext.cpp:248-268,625-670` |

---

## 2. Feature (a) — Serving-peer attribution: the exact seam

### 2.1 Where the peer is knowable

**The peer is in scope and dropped at exactly one line:** `GraphsyncImpl::onBlock(const PeerId &from, const CID &root_cid, const CID &cid, common::Buffer data)` → `block_cb_(cid, std::move(data))` (`thirdparty/.../impl/graphsync_impl.cpp:223-250`, the drop at `:268`). Everything upstream already carries it:

- `PeerToGraphsyncFeedback::onBlock` interface signature includes `from` (`network_fwd.hpp:38`).
- `PeerContext` invokes it with `peer` = the stream's peer (`peer_context.cpp:698`), flushed outside `state_mutex_` by the `StateLock` destructor (`peer_context.cpp:30-54`) — this is the peer whose graphsync stream actually delivered the bytes, i.e. ground truth, not a heuristic.

Note the block→request attribution heuristic one layer down: the network layer attributes every block in a message to the first block's CID (`peer_context.cpp:694`), and `GraphsyncImpl::onBlock` falls back from `root_cid` to `cid` when the root isn't tracked (`graphsync_impl.cpp:230-236`). This is why **the peer must be carried from the block path, not reconstructed from request bookkeeping outside graphsync** — the request↔block mapping is only correct inside `GraphsyncImpl`.

### 2.2 Options considered

| Option | Change surface | Assessment |
|--------|---------------|------------|
| **A. Extend `BlockCallback` signature (thirdparty)** — `std::function<void(const PeerId&, CID, common::Buffer)>`, pass `from` at `graphsync_impl.cpp:268` | `graphsync.hpp:90,96` (alias + `start()` param), `graphsync_impl.hpp:75,106`, `graphsync_impl.cpp:58-68,268`, thirdparty test `graphsync_acceptance_test.cpp:34,155`; SuperGenius `graphsync_dagsyncer.hpp:37,214`, `.cpp:597-603,659` | **Recommended.** Peer is ground truth at the receipt point. Blast radius measured by grep: exactly **one production consumer** of `Graphsync::start`/`BlockCallback` in the whole monorepo (`GraphsyncDAGSyncer::StartSync`). SuperGenius's `CustomDagSyncer` test double implements `DAGSyncer`, not `GraphsyncDAGSyncer` (`test/src/crdt/crdt_custom_dagsyncer.hpp:17`), so CRDT unit tests are unaffected. Requires thirdparty rebuild (Section 8). |
| **B. Per-request bookkeeping in SuperGenius** — `RequestNode` arms a CID→PeerId map; `BlockReceivedCallback` reads it | SuperGenius only; no thirdparty rebuild | Fallback only. Fragile: (1) it second-guesses the block→request attribution that `GraphsyncImpl` already owns (first-block heuristic + root fallback, above), duplicating a heuristic rather than replacing it; (2) unsolicited blocks — the "Block received without CRDT asking for it explicitly" case (`graphsync_dagsyncer.cpp:699-701`) — have no request context, so the map misses; (3) the legacy `requests_` map in the header (`graphsync_dagsyncer.hpp:281-284`) is exactly this pattern and is **dead code today** (zero uses in the .cpp — verified by grep). Only choose B if a thirdparty rebuild is genuinely blocked. |
| **C. `GraphsyncImpl` exposes per-CID serving-peer map** (query API) | thirdparty state + new API; same rebuild cost as A | Strictly worse than A: adds shared state and a query race for the same rebuild cost, and still needs block-time bookkeeping keyed by the same fallible root-CID heuristic. |

**Recommendation: Option A.** Signature: `void(const PeerId &from, CID cid, common::Buffer data)`. Pass `from` by const-ref at `graphsync_impl.cpp:268` (`block_cb_(from, cid, std::move(data))`). The progress-callback path (`RequestProgressCallback`, `graphsync.hpp:119-121`) does **not** need the peer: `getNode` already knows which peer it requested from, and `SetRequestStatus` attribution in the wait loop is already correct. Keep the change scoped to the block path.

### 2.3 Integration points and data-flow change (Option A)

**Modified (thirdparty, 3 files + 1 test):**
- `ipfs_lite/ipfs/graphsync/graphsync.hpp:90` — `BlockCallback` alias gains `const PeerId &`.
- `graphsync.hpp:96` — `start(service, callback)` parameter type follows the alias (signature unchanged textually if only the alias changes).
- `impl/graphsync_impl.hpp:75,106` / `impl/graphsync_impl.cpp:58-68` — store as-is (type follows).
- `impl/graphsync_impl.cpp:268` — **the one functional line**: pass `from`.
- `test/core/ipfs_lite/ipfs/graphsync/graphsync_acceptance_test.cpp:34,155` — update the Node wrapper's stored callback type/invocation.

**Modified (SuperGenius, 1 file pair):**
- `src/crdt/graphsync_dagsyncer.hpp:37,214` — alias + `BlockReceivedCallback(const PeerId &from, const CID &cid, common::Buffer buffer)`.
- `src/crdt/impl/graphsync_dagsyncer.cpp:597-603` — `StartSync` lambda forwards the peer.
- `src/crdt/impl/graphsync_dagsyncer.cpp:701-721` — **replace the `GetRoute(cid)` guess** with the received `from`: credit `from` (`RecordSuccessfulConnection`), `ClearCIDFailure(from, cid)`, and `AddRoute(child, from, address)` — for the address, look the peer up in the registry (`GetPeerById`/`RegisterPeer`) rather than trusting the guessed route's address; register-on-first-block if absent.
- `MoveRoutePeerToFront` in the getNode wait loop (`:321/330/361/372`) becomes *consistent* with the credit rather than racing it (both now point at the real server).

**New:** a SuperGenius unit test that fails over (route list [dead, alive]) and asserts the credit lands on `alive` — the current code demonstrably credits `dead`.

---

## 3. Feature (b) — Per-peer reliability stats: where they live, who mutates

### 3.1 Current state containers (all in `GraphsyncDAGSyncer`)

| Map | Key → Value | Mutex | Mutators | Evidence |
|-----|-------------|-------|----------|----------|
| `peer_registry_` / `peer_index_` | PeerId ↔ PeerKey (append-only, never erased → **PeerKey is stable**) | `registry_mutex_` | `RegisterPeer` | `graphsync_dagsyncer.hpp:288-291`, `.cpp:69-93` |
| `routing_` | CID → `vector<PeerKey>` (arrival order) | `routing_mutex_` | `AddRoute`, `InheritRoutes`, `MoveRoutePeerToFront`, `EraseRoute` | `graphsync_dagsyncer.hpp:293-295` |
| `blacklist_` | Multihash → `BlacklistEntry{timestamp, failures(consecutive), ever_connected, backoff_attempts}` | `blacklist_mutex_` | `AddToBlackList` (failures++), `IsOnBlackList` (mutates timestamp/backoff on expiry — a reader that writes), `RecordSuccessfulConnection` (resets all) | `graphsync_dagsyncer.hpp:67-79,297-299`, `.cpp:917-940,977-1035,1037-1048` |
| `cid_failures_` | (Multihash, CID) → failure timestamp | `cid_failures_mutex_` | `RecordCIDFailure`/`ClearCIDFailure`/`HasRecentCIDFailure` | `graphsync_dagsyncer.hpp:301-303` |
| `request_status_` | CID → last `ResponseStatusCode` | `request_status_mutex_` | `SetRequestStatus`/`GetRequestStatus`/`ClearRequestStatus` | `graphsync_dagsyncer.hpp:305-307` |

### 3.2 Recommendation: a NEW stats table, keyed by PeerKey — do not extend `BlacklistEntry`

**New component:** `std::map<PeerKey, PeerReliabilityStats>` (or vector parallel to `peer_registry_`) guarded by a **new dedicated mutex**, following the file's established one-map-one-mutex convention (`cid_failures_` and `request_status_` both follow it). Suggested fields: `uint64_t successes`, `uint64_t failures` (totals, not consecutive), `uint64_t consecutive_failures`, `uint64_t last_success_ms`, `uint64_t last_failure_ms`. A score function derives ordering input (e.g. `successes/(successes+failures)` with recency/ever-connected tie-breaks) — keep the score a pure function over the struct so it is unit-testable.

**Why not extend `BlacklistEntry`:**
1. **Lifecycle mismatch.** `BlacklistEntry` is punishment state: reset-on-success semantics (`RecordSuccessfulConnection`, `:1037-1048`) feed `getBackoffTimeout`'s two regimes (`:947-975`), and its fields are deliberately *consecutive*-failure semantics. Reliability ordering needs *cumulative* counters that must **not** be reset by one success — conflating them changes blacklist behavior as a side effect (a regression risk in a mechanism that already has a test-override seam, `SetBlacklistBackoffTimeoutForTest`, `graphsync_dagsyncer.hpp:170-180`).
2. **Key mismatch.** `blacklist_` is keyed by `Multihash`; the ordering site iterates `PeerKey` (`getNode:251`). Keying stats by `PeerKey` (stable, append-only registry, `:69-93`) avoids multihash conversion in the hot path and matches `RouteMapType` (`graphsync_dagsyncer.hpp:92`).
3. **Testability.** A separate table is independently exercisable without touching backoff timing.

**Who mutates it (call sites that already exist):**
- `RecordSuccessfulConnection` call sites → also `RecordPeerSuccess`: `BlockReceivedCallback:712` (now with the *real* peer from feature (a)) and the getNode COMPLETED path `:359,370`.
- Failure call sites → also `RecordPeerFailure`: `BlackListPeer`/`AddToBlackList` (`:917`, also reached from `:293,395,338`), `RecordCIDFailure` (`:387,415,424`), or simply record inside `BlackListPeer` + `RecordCIDFailure` themselves so no call site is missed.

**Thread-safety:** `BlockReceivedCallback` runs on libp2p io thread(s); `getNode` runs on the DAG worker thread(s) (`numberOfDagWorkers` default 1, `crdt_datastore.hpp:663`); `PubSubBroadcasterExt` runs on its own thread and reads `IsOnBlackList` (`pubsub_broadcaster_ext.cpp:255`). The existing discipline is: every helper self-locks exactly one map mutex, and **no function holds two of these mutexes simultaneously** (verified across `BlockReceivedCallback`, `getNode`, `AddMultiCIDInfo` — each takes and releases `routing_`/`registry_`/`blacklist_`/`cid_failures_` sequentially, never nested). The new stats map must follow the same rules: leaf-level helpers, no callbacks or logging-heavy work under the lock (mirrors thirdparty commits `56afae0` "feedbacks outside state_mutex_" and `2864a58` "never call out of GraphsyncImpl under requested_cids_mutex_" — the repo has already paid for this discipline once).

---

## 4. Feature (c) — Reliability-ordered route selection: where order is decided

### 4.1 The three order-relevant sites

| Site | Role today | Evidence |
|------|-----------|----------|
| `AddRoute` | **Insertion** — appends peer to `routing_[cid]` if absent → arrival order; initial routes from pubsub announces, child routes from `BlockReceivedCallback` | `graphsync_dagsyncer.cpp:168-188`; callers `pubsub_broadcaster_ext.cpp:641`, `graphsync_dagsyncer.cpp:721` |
| `getNode` loop | **Iteration** — `GetRouteKeys(cid)` returns a copy; `for (const auto peer_key : route_keys)` in vector order; skip gates (blacklist `:260`, CID-suppression `:266`); 20 s total budget | `graphsync_dagsyncer.cpp:247,251-483` |
| `MoveRoutePeerToFront` | **Promotion** — moves the successful peer to front; only called from the getNode wait loop on success | `graphsync_dagsyncer.cpp:1094-1113`; call sites `:321,330,361,372` |

### 4.2 Minimal-change shape (recommended)

Sort the **local copy** in `getNode`, immediately after `GetRouteKeys` returns it:

```cpp
BOOST_OUTCOME_TRY( auto route_keys, GetRouteKeys( cid ) );
// NEW: reliability ordering of the local copy; routing_ itself keeps arrival order
std::stable_sort( route_keys.begin(), route_keys.end(),
                  [this]( PeerKey a, PeerKey b ) { return ReliabilityScore( a ) > ReliabilityScore( b ); } );
```

- **Does not touch** `AddRoute` insertion, `GetRouteKeys` semantics, or `MoveRoutePeerToFront` (promotion stays and remains harmless — it is now *consistent* with the credit after feature (a)).
- **Deliberately does not sort inside `GetRouteKeys`**: `GetRoute` (`graphsync_dagsyncer.cpp:1066-1079`) consumes the same keys for its first-entry semantics; until feature (a) replaces the guess, changing shared order silently changes the guess. After feature (a) lands, `GetRoute`'s attribution role disappears anyway, making the temptation moot.
- The skip gates and the 20 s budget (`kTotalFetchTimeout`) stay as-is: ordering changes *which* peers get the budget first — dead peers become cheap to skip exactly as the milestone goal states (proven peers burn the budget; unproven peers are tried after).
- `ReliabilityScore` consults the new stats map under its own mutex (leaf-level), and may treat "no stats entry" (never tried) as neutral-mid so unknown peers are neither starved nor preferred over proven ones.

**Hard dependency:** the score is only as good as the credit. With the current mis-attribution, a failover sequence *increases* the dead peer's success count. **Attribution (a) must land before ordering (c) is meaningful.**

---

## 5. Feature (d) — Sync-failure observability: the accounting seam

### 5.1 The actual accounting chain today

```text
DAG worker loop (crdt_datastore.cpp:90-139):
  selfCreatedJobList_ > rootCIDJobList_ > RetryDueFailedRoots > RetryStalledDeltas > SeedNextExternalRoot

SeedNextExternalRoot                    crdt_datastore.cpp:187-210
  pop pendingRootQueue_ → activeRootCID_ → HandleRootCIDBlock(next)
  on failure: activeRootCID_.reset() + notify     (the "reset" in the milestone description)

HandleRootCIDBlock                      crdt_datastore.cpp:1186-1213
  CreateRootJob → getNode  (failure → MarkJobFailed  :1192)
  GetLinksToFetch          (failure → MarkJobFailed  :1200)
  FetchNodes → getNode     (failure → MarkJobFailed  :1211)

MarkJobFailed → MarkJobFailedLocked     crdt_datastore.cpp:2159-2176
  pending_jobs_[cid] = JobStatus::FAILED   (enum only — REASON DROPPED HERE)
  ScheduleFailedRootRetryLocked           crdt_datastore.cpp:2178-2196
    8 attempts, 5 s doubling to 60 s cap (FAILED_ROOT_RETRY_* , crdt_datastore.hpp:724-732)
    attempt 9 → erase + "giving up local retries" warn log    :2186  ← GIVE-UP IS LOG-ONLY

RetryDueFailedRoots                      crdt_datastore.cpp:2204-2260
  re-enqueue via EnqueueRootCID (2684-2700); fresh pubsub announce clears the ladder
  (HandleCIDBroadcast :1136-1147)
```

### 5.2 What is actually missing (the real gaps)

1. **Reason is dropped.** `pending_jobs_` is `map<CID, JobStatus>` with `PENDING/COMPLETED/FAILED` only (`crdt_datastore.hpp:92-97,715`); the `outcome::result` error (ROUTE_NOT_FOUND vs. NODE_DESERIALIZATION vs. FETCH_ROOT_NODE, `crdt_datastore.hpp:99-107`) is discarded at `MarkJobFailed`. `GetJobStatus(cid)` (`crdt_datastore.cpp:2340-2356`) can therefore only answer "failed", never "why" — and answers a generic error for unknown CIDs.
2. **No-route vs. all-peers-dead are conflated.** `getNode`'s final failure is a single `Error::ROUTE_NOT_FOUND` (`graphsync_dagsyncer.cpp:477-478`) for both "no route entry exists at all" (`GetRouteKeys` miss, `:247`) and "routes exist but every peer was blacklisted/suppressed/exhausted". These have different operational meanings (nobody advertised the CID vs. providers advertised but are dead — exactly the staging fleet's condition) and different remedies (wait for rebroadcast vs. peer reliability problem).
3. **The give-up event has no surface.** After `MAX_FAILED_ROOT_RETRIES` the entry is erased from `failedRootRetries_` (`:2186`) but `pending_jobs_[cid]` stays `FAILED` forever — "still retrying with backoff" and "given up, waiting for sender rebroadcast" are indistinguishable from outside.
4. **No aggregate / per-peer view.** `failedRootRetryCount_` mirrors `failedRootRetries_.size()` but is private (`crdt_datastore.hpp:737-739`); there is no pending/active/failed/given-up rollup, and nothing attributes failures to peers.

### 5.3 Recommended integration (SuperGenius-only — no thirdparty change)

- **Reason capture:** extend `MarkJobFailedLocked(cid, schedule_retry)` → `MarkJobFailedLocked(cid, schedule_retry, reason)` (or a parallel `map<CID, FailureRecord{error_code, first_failure_ms, last_failure_ms, attempts}>` guarded by the existing `dagWorkerMutex_`), with the three `MarkJobFailed` call sites in `HandleRootCIDBlock` passing the already-available failure error. Extend `GetJobStatus` or add `GetJobFailure(cid)` so the reason is queryable per root.
- **Distinguish the two no-route cases in `GraphsyncDAGSyncer::Error`** (new enum value, e.g. `ALL_ROUTES_EXHAUSTED`): `getNode` counts skipped peers by reason (blacklist / CID-suppression / budget) and returns the new code when the CID had routes but nobody served. This costs a few counters in the existing loop and *also feeds feature (b)* (peer-level skip reasons).
- **Give-up surface:** in `ScheduleFailedRootRetryLocked`'s give-up branch, record a terminal state (e.g. `JobStatus::GIVEN_UP` enum value, or a `given_up_roots_` counter + last-give-up timestamp) and expose an aggregate accessor (e.g. `GetSyncHealth()` returning pending/active/failed/retrying/given-up counts). `GlobalDB` can wrap it later for gRPC; keep this milestone at the `CrdtDatastore` accessor level.
- **Where NOT to add accounting:** do not instrument `SeedNextExternalRoot` itself beyond what `HandleRootCIDBlock` already reports — the root is already accounted by the retry ladder; what's missing is reason/terminality, which live in `MarkJobFailedLocked`.

---

## 6. New vs. modified components (master table)

| Component | New/Modified | Change | File |
|-----------|--------------|--------|------|
| `Graphsync::BlockCallback` | **Modified (thirdparty)** | Add `const PeerId &` first parameter | `ipfs-lite-cpp/.../graphsync/graphsync.hpp:90` |
| `GraphsyncImpl::onBlock` dispatch | **Modified (thirdparty)** | Pass `from` to `block_cb_` | `graphsync_impl.cpp:268` |
| `GraphsyncImpl::start` storage | Modified (thirdparty) | Type follows alias | `graphsync_impl.hpp:75,106`, `.cpp:58-68` |
| graphsync acceptance test Node wrapper | Modified (thirdparty) | Callback type/invocation | `graphsync_acceptance_test.cpp:34,155` |
| `GraphsyncDAGSyncer::BlockReceivedCallback` | **Modified (SuperGenius)** | Peer param; replace `GetRoute` guess (701) with real peer; registry-based address lookup for child `AddRoute` | `graphsync_dagsyncer.hpp:37,214`, `.cpp:597-603,659-730` |
| `PeerReliabilityStats` table + score | **New (SuperGenius)** | `map<PeerKey, Stats>` + own mutex + `RecordPeerSuccess/Failure` + `ReliabilityScore` | `graphsync_dagsyncer.hpp/.cpp` (new members) |
| `getNode` route ordering | **Modified (SuperGenius)** | `stable_sort` local `route_keys` copy after `:247`; skip-reason counters for (d) | `graphsync_dagsyncer.cpp:247-251` |
| `GraphsyncDAGSyncer::Error` | Modified (SuperGenius) | New `ALL_ROUTES_EXHAUSTED`-style value | `graphsync_dagsyncer.hpp:45-53` |
| `MarkJobFailedLocked` + failure record | **Modified (SuperGenius)** | Reason capture; give-up terminal state | `crdt_datastore.cpp:2169-2196`, `.hpp:715-742` |
| `GetJobStatus` / new `GetSyncHealth` | Modified/New (SuperGenius) | Reason + aggregate surfaces | `crdt_datastore.cpp:2340-2356` |
| Failover-credit unit test | **New (SuperGenius)** | dead-first-route scenario asserts credit on the serving peer | `test/src/crdt/` or `test/src/graphsync/` |

Explicitly **unchanged**: `CrdtDatastore` worker-loop ordering, `SeedNextExternalRoot`'s structure, `PubSubBroadcasterExt` announce gating, `LocalRequests`/subscription mechanics, the `DAGSyncer` abstract interface (`CustomDagSyncer` test double unaffected), `blacklist_`/`BlacklistEntry` semantics, `AddRoute` insertion order, `MoveRoutePeerToFront`.

---

## 7. Data-flow changes (before → after)

1. **Credit flow:** wire block → `onBlock(from,…)` → `block_cb_(from, cid, data)` → `BlockReceivedCallback(from, cid, …)` → success/child-route credit applied to **`from`** (was: `GetRoute(cid)` first entry). Child routes now point at the peer that actually served the parent — the next level of the walk starts on a proven provider.
2. **Reliability flow:** every credit/failure call site now also writes the stats table (io thread for block receipt, DAG worker for request outcomes). Score is derived on read in `getNode`.
3. **Order flow:** `getNode` sorts its route-key copy by score before iterating; blacklist/CID-suppression gates and the 20 s budget unchanged. Proven providers consume the budget first; dead peers are skipped cheaply (skip gate or early terminal failure).
4. **Accounting flow:** `HandleRootCIDBlock` failures now carry their error code into a per-root failure record; exhausted-route failures carry the new distinct error; the retry ladder's give-up becomes a queryable terminal state plus an aggregate accessor.

---

## 8. Build order and the thirdparty branch-divergence constraint

### 8.1 Verified branch topology (2026-12-11)

- Root `GeniusNetwork`: `dev_persisprocresults`.
- `SuperGenius`: `dev_prioritizeroute`, HEAD `f29102810` == `origin/develop` == local `develop` (no extra commits — the branch name is historic; no conflict with this milestone).
- `thirdparty/ipfs-lite-cpp`: checked out `dev_elmbridge` = `origin/develop` (`0b6f1a5`) + 1 commit (`6a7e9d0`, nodiscard fix). `origin/develop` carries the GNUS graphsync fix series (`87766a9` "attribute batched blocks correctly", `56afae0` "feedbacks outside state_mutex_", `2864a58` "never call out under requested_cids_mutex_", `a276427`, `95dc92c`, …). The **local `develop` branch (`4011803`) is ancient upstream state** — do not branch from it; branch from `origin/develop` (or `dev_elmbridge` if its one commit is wanted in the base).
- `SuperGenius` additionally has `dev_coldstorage_additions`; per the milestone context, the **thirdparty binaries currently built on disk came from the coldstorage-era state**. Consequence: any phase that touches ipfs-lite-cpp must rebuild thirdparty for the target platforms and relink SuperGenius (and GeniusSDK, which links the SuperGenius static lib), and the branch base must be reconciled with the coldstorage-built state rather than assumed identical. The moltenvk-on-macOS linking caveat (needs coldstorage adjustments, per milestone context) applies to the rebuild's macOS leg.

### 8.2 Suggested phase order (dependency-respecting)

1. **Phase 1 — Attribution (thirdparty + SuperGenius consumer).** Option A signature change, `onBlock` passes `from`, `BlockReceivedCallback` credits the real peer. This is the only thirdparty-touching phase; isolate it *because* of the rebuild/branch cost. Rationale for going first: every later feature's data quality depends on it; it is also the smallest semantically-risky change (one functional line in thirdparty).
2. **Phase 2 — Reliability stats (SuperGenius-only).** New stats table + record calls at the existing credit/failure sites (now correct, thanks to Phase 1). No ordering behavior change yet; observable via logs/tests only. Can be validated with the failover unit test from Phase 1.
3. **Phase 3 — Reliability ordering (SuperGenius-only).** `stable_sort` of the local route-key copy + score function. Depends on Phase 2's data (and transitively Phase 1's correctness). Acceptance: in the [dead, alive] route scenario, the alive peer is tried first and total sync time drops without any blacklist waiting.
4. **Phase 4 — Observability (SuperGenius-only, parallelizable).** Reason capture in `MarkJobFailedLocked`, distinct exhausted-routes error, give-up terminal state, aggregate accessor. No dependency on Phases 1–3 (it is CrdtDatastore-side plus a `GraphsyncDAGSyncer::Error` value); it can run parallel to Phase 2/3 or slot last. The per-peer skip-reason counters in `getNode` (Phase 3's loop) are shared plumbing with Phase 3 — schedule them together if teams are sequential.

**Ordering rationale:** attribution → stats → ordering is a strict data-dependency chain (bad credit poisons stats; bad stats poison ordering). Observability is independent but cheapest *after* Phase 1 because the exhausted-routes vs. no-route distinction wants the skip-reason counters that naturally live in the ordered loop. Phases 2–4 need no thirdparty rebuild, so they stay on the SuperGenius develop branch without coldstorage interference.

**Fallback if the thirdparty rebuild is blocked in a given window:** implement Phase 1 as Option B (per-request bookkeeping) behind the same `BlockReceivedCallback` seam, clearly marked as debt to be replaced by the Option-A plumbing when the rebuild unblocks — the SuperGenius-side consumer shape (peer-aware `BlockReceivedCallback`) is identical in both options, so no rework cascades.

---

## 9. Patterns to follow / anti-patterns to avoid

**Follow (all already established in this code):**
- One map + one mutex + self-locking leaf helpers; never hold two of `routing_`/`registry_`/`blacklist_`/`cid_failures_`/`request_status_`/new-stats simultaneously.
- No callbacks or cross-component calls under a lock (both thirdparty graphsync fix commits and the SuperGenius `doStop` scoping in `graphsync_impl.cpp:76-87` encode this).
- `outcome::result` propagation end-to-end; new error enum values rather than overloading meanings.
- Doxygen-style comments on new public interfaces; Ullman braces; `m_`/trailing-underscore members; PascalCase methods (per `Coding Standards.md`).

**Avoid:**
- Sorting inside `GetRouteKeys`/`GetRoute` (shared first-entry semantics; see §4.2).
- Extending `BlacklistEntry` with cumulative counters (reset semantics fight; see §3.2).
- Per-request peer maps in SuperGenius as the *permanent* design (duplicates graphsync's internal attribution; the legacy `requests_` map is this exact pattern, dead today).
- Erasing routes on blacklist (`BlackListPeer`'s comment at `graphsync_dagsyncer.cpp:1050-1057` records why: erasing the only route made CIDs unfetchable until rebroadcast).
- Letting observability Phase 4 grow into a gRPC/GlobalDB API surface — keep it at `CrdtDatastore` accessors this milestone (roadmapper can defer exposure).

## 10. Sources

All findings are primary-source (workspace code), read 2026-12-11 — confidence HIGH unless noted:

- `thirdparty/ipfs-lite-cpp/ipfs_lite/ipfs/graphsync/graphsync.hpp` (lines 88-125); `impl/graphsync_impl.hpp` (75-131); `impl/graphsync_impl.cpp` (58-68, 95-131, 150-250, esp. 223-268); `impl/local_requests.hpp` (103-199); `impl/network/network_fwd.hpp` (34-44); `impl/network/peer_context.cpp` (30-54, 628-699); `impl/network/peer_context.hpp`; `test/core/.../graphsync_acceptance_test.cpp` (25-70).
- `SuperGenius/src/crdt/graphsync_dagsyncer.hpp` (37-93, 170-180, 210-307); `src/crdt/impl/graphsync_dagsyncer.cpp` (23-29, 69-93, 122-188, 190-224, 225-483, 585-730, 917-1113).
- `SuperGenius/src/crdt/crdt_datastore.hpp` (92-107, 307, 451-464, 660-742); `src/crdt/impl/crdt_datastore.cpp` (60-210, 593-660, 1066-1227, 1333-1372, 2159-2260, 2340-2356, 2650-2700).
- `SuperGenius/src/crdt/globaldb/pubsub_broadcaster_ext.cpp` (200-275, 580-670).
- `SuperGenius/test/src/crdt/crdt_custom_dagsyncer.hpp` (test-double independence).
- Git branch topology: `git branch`/`git log` on root, `SuperGenius`, `thirdparty/ipfs-lite-cpp`, `thirdparty/libp2p` (2026-12-11) — branch states HIGH; "thirdparty built from coldstorage branch / moltenvk caveat" MEDIUM (from milestone context, not independently verifiable from the repos).
- `.planning/workstreams/dagsync-reliability/STATE.md` (milestone status: planning, no phases yet).
