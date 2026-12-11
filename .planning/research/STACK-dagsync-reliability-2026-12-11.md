# Stack Research

**Domain:** DAG sync reliability for SuperGenius CRDT (graphsync over vendored ipfs-lite-cpp)
**Milestone:** v2.4 "DAG Sync Reliability with Undialable Peers" (workstream `dagsync-reliability`, root repo `W:\gnus\GeniusNetwork`)
**Researched:** 2026-12-11
**Confidence:** HIGH — every interface claim below was verified by direct read of the actual source at `file:line` today. No claim rests on training data alone.

## Headline Answers

**(a) Does the existing ipfs-lite-cpp graphsync layer already expose the serving peer per delivered block?**
Almost — the peer is tracked internally through the *entire* delivery chain and is dropped at exactly one line. `PeerContext` knows the remote peer per stream; `PeerToGraphsyncFeedback::onBlock(const PeerId &from, ...)` carries it (network_fwd.hpp:38); `GraphsyncImpl::onBlock` receives it (graphsync_impl.cpp:223) — and then discards it at the final hop `block_cb_( cid, std::move( data ) )` (graphsync_impl.cpp:268) because the public `Graphsync::BlockCallback` typedef is `std::function<void( CID cid, common::Buffer data )>` (graphsync.hpp:90). **Thirdparty modification IS required, but it is surgical:** extend one typedef and pass one already-available argument. The fork is GNUS-owned (`GeniusVentures/ipfs-lite-cpp`, re-namespaced `sgns::ipfs_lite`, 272 commits past upstream tag v.5), so there is no external-compatibility constraint.

**(b) What does that mean for the coldstorage-vs-develop divergence?**
The change lands as a new branch on the GeniusVentures ipfs-lite-cpp fork, pinned forward via a submodule bump in the `thirdparty` superbuild repo. The superbuild branch for this milestone must be cut **from `dev_db_storage`** (the currently-built "coldstorage" line, `8f0e194`) rather than raw `develop`, because `dev_db_storage` already contains both the moltenvk static-archive install fix (`da17826`) — the operator constraint — and a merge of `origin/develop` (`3e11cb5`). This satisfies "moltenvk adjustments carried from the coldstorage branch" and adds the new graphsync capability in one build. Full branch matrix below.

**(c) Any new libraries needed?**
**None — confirmed.** All three features are satisfied by the existing validated stack (C++17/20, Boost, libp2p, graphsync/ipfs-lite-cpp, RocksDB, protobuf, GTest) plus one vendored-interface extension. The types the extension needs (`libp2p::peer::PeerId`, `CID`, `common::Buffer`) already flow through the exact interfaces being changed. Do not add anything.

---

## Recommended Stack

### Core Technologies (all existing — versions/commits verified via git, 2026-12-11)

| Technology | Version / Pin | Purpose in this milestone | Why Recommended |
|------------|---------------|---------------------------|-----------------|
| ipfs-lite-cpp (GeniusVentures fork) | submodule pin `6a7e9d0` (`dev_elmbridge` = `origin/develop` `0b6f1a5` + 1 orthogonal commit; fork state `v.5-272-g6a7e9d0`) | **MODIFIED** — extend `Graphsync::BlockCallback` to carry the serving peer; pass `from` through `onBlock` | The serving peer is already plumbed to `GraphsyncImpl::onBlock` and dropped at one line (graphsync_impl.cpp:268); the fork is GNUS-owned with in-tree precedent for exactly this kind of change (tracked-request attribution fix, deferFeedback batching, destructor-no-log hardening) |
| SuperGenius | `origin/develop` @ `f29102810` (local `dev_prioritizeroute`) | Consumer side of all 3 features: credit logic, route ordering, sync-failure accounting | All target code lives here: `GraphsyncDAGSyncer` (src/crdt), `CrdtDatastore` (src/crdt) |
| thirdparty superbuild | `dev_db_storage` @ `8f0e194` (contains moltenvk fix `da17826`, develop merge `3e11cb5`, OpenSSL LTS bump) | Rebuild vehicle: bump ipfs-lite-cpp submodule pointer | Already carries the operator-required moltenvk adjustment AND current develop — the only branch satisfying both constraints without cherry-picking |
| libp2p (via thirdparty) | existing pin (unchanged) | `PeerId`, host, streams — the peer identity that rides the new callback parameter | Already imported in graphsync.hpp (graphsync.hpp:7-9); zero new wiring |
| Boost / CMake / GTest / CTest | existing pins (unchanged) | Mutexes, chrono, build, tests | Validated stack — explicitly out of re-research scope |

### Supporting Libraries (none added — existing capabilities the features build on)

| Capability | Already Provided By | Where It Lives | When to Use |
|------------|--------------------|----------------|-------------|
| Per-peer failure/backoff state | `GraphsyncDAGSyncer` itself | `BlacklistEntry` (graphsync_dagsyncer.hpp:55-70), `blacklist_` map, `RecordSuccessfulConnection` (cpp:1037), `RecordCIDFailure`/`HasRecentCIDFailure` (cpp:~1140/~1155) | Feature 2 — extend this existing structure with demonstrated-reliability stats; do NOT create a parallel peer table |
| Route ordering primitive | `GraphsyncDAGSyncer` | `routing_[cid]` is an ordered `std::vector<PeerKey>` (RouteMapType, graphsync_dagsyncer.hpp:47-48); `MoveRoutePeerToFront` already reorders on success (cpp:1097) | Feature 2 — reliability ordering is a re-sort of candidates in `getNode`'s route loop (cpp:243-486) before iteration |
| Job-level accounting hooks | `CrdtDatastore` DAG worker loop | Worker priority ladder at crdt_datastore.cpp:95-130; `SeedNextExternalRoot` at :187 with its silent failure reset at :205 | Feature 3 — add counters/accounting at the existing `HandleRootCIDBlock(next)` failure path (crdt_datastore.cpp:201-208), which today only logs debug (:200) and silently resets |
| Logging | existing `base::Logger` / soralog | throughout both files | Feature 3's observability surface — job-level counters + logs; no metrics framework |
| Thirdparty-side test harness | ipfs-lite-cpp acceptance test | test/core/ipfs_lite/ipfs/graphsync/graphsync_acceptance_test.cpp:34,37,115,155 | The only in-fork consumer of `BlockCallback` besides SuperGenius — update alongside the typedef change |

### Development Tools (unchanged)

| Tool | Purpose | Notes |
|------|---------|-------|
| git (fork + submodule flow) | Land the ipfs-lite-cpp change, bump the superbuild pin | ipfs-lite-cpp is a submodule of `thirdparty` (verified: `git submodule status` → `6a7e9d0 ipfs-lite-cpp`); remote `git@github.com:GeniusVentures/ipfs-lite-cpp.git` |
| Existing thirdparty superbuild (CMake) | Rebuild statics before SuperGenius | No CMake wiring changes — the submodule pointer is the only thirdparty-repo change; build order thirdparty → SuperGenius is unchanged |
| GTest / CTest | Feature tests | SuperGenius test tree for features 1-3; vendored acceptance test for the signature change |

## Installation (branch + build procedure — this repo's equivalent)

```bash
# 1. ipfs-lite-cpp fork: branch + surgical change
#    (branch from the current pin 6a7e9d0 or origin/develop 0b6f1a5 — one orthogonal
#     commit apart; from the pin keeps the re-provide nodiscard fix in the build)
cd thirdparty/ipfs-lite-cpp
git checkout -b dev_dagsync 6a7e9d0
#    - graphsync.hpp:90        extend BlockCallback typedef with const PeerId& from
#    - graphsync_impl.cpp:268  pass `from` into block_cb_
#    - graphsync_impl.{hpp,cpp}:58/:83, acceptance test :34/:37/:115/:155  mechanical updates
git push origin dev_dagsync

# 2. thirdparty superbuild: branch from the BUILT coldstorage line (carries moltenvk fix)
cd ..
git checkout -b dev_dagsync_reliability dev_db_storage   # 8f0e194: has da17826 + 3e11cb5
cd ipfs-lite-cpp && git checkout origin/dev_dagsync && cd ..
git add ipfs-lite-cpp && git commit -m "bump ipfs-lite-cpp: peer-aware BlockCallback"
git push origin dev_dagsync_reliability

# 3. Rebuild thirdparty statics from the existing build/ tree (platform presets unchanged)

# 4. SuperGenius: develop-line branch, links the new statics; features 1-3 land here
```

## The Serving-Peer Evidence Chain (question (a), verified)

Peer identity present at every hop until the last one:

| Hop | Location | Fact |
|-----|----------|------|
| 1. Stream read | peer_context.cpp:690-699 | `PeerContext::onReaderEvent` defers `fb.onBlock( peer, root_cid, cid, bytes )` per block in a received message — `peer` is this context's remote peer (the actual server) |
| 2. Feedback interface | network_fwd.hpp:38 | `virtual void onBlock( const PeerId &from, const CID &root_cid, const CID &cid, common::Buffer data ) = 0;` — **`from` is part of the internal contract** |
| 3. Impl | graphsync_impl.cpp:223 | `void GraphsyncImpl::onBlock( const PeerId &from, ... )` receives it (also updates `tracked_requests_` activity) |
| 4. **Drop point** | graphsync_impl.cpp:268 | `block_cb_( cid, std::move( data ) );` — `from` discarded here, the only semantic gap in the whole chain |
| 5. Public type | graphsync.hpp:90 | `using BlockCallback = std::function<void( CID cid, common::Buffer data )>;` — no peer parameter; `start(service, callback)` (:96) installs it once, globally |
| 6. Consumer wiring | graphsync_dagsyncer.cpp:594-609 | `StartSync` lambda → `BlockReceivedCallback( cid, buffer )` (def at :659) |
| 7. The bug | graphsync_dagsyncer.cpp:701-712 | `BlockReceivedCallback` credits `GetRoute( cid )`'s FIRST registry entry: `RecordSuccessfulConnection( peerID )` (:712) + `AddRoute( link, peerID, address )` for unfetched links — under failover this is the dead peer. This is the measured 86-dial mis-credit |

Corroborating evidence that this gap is a known upstream non-feature, not a design wall:
- `GraphsyncImpl::onResponse( const PeerId &peer, ... )` (graphsync_impl.cpp:149) *also* receives the peer and *also* drops it before `local_requests_->onResponse( request_id, status, ... )` (:220), directly under the comment `// TODO peer ratings according to status` (:151). The consumer-side peer-rating surface was never built — this milestone builds the first piece of exactly that TODO.
- The `RequestProgressCallback` (graphsync.hpp:103-107) does **not** need the same change: `GraphsyncDAGSyncer::RequestNode` (cpp:122) closes over its target peer per request (`makeRequest` at :145), so per-request progress is already peer-attributable at the SuperGenius side. Only the single global block callback lacks attribution.
- One message may carry blocks for multiple roots, and root attribution is already approximate (comment at graphsync_impl.cpp:240-243: "the network layer attributes every block in a message to the first block's CID"). Block-level attribution via `from` is therefore the *only* ground truth available — this matters for the alternative analysis below.

**Blast radius of the typedef change (verified by workspace-wide search):**
- ipfs-lite-cpp production: `graphsync.hpp:90,96`; `graphsync_impl.hpp:75,106`; `graphsync_impl.cpp:58,83,268`. No other production caller of `Graphsync::start` exists in the fork (`->start(` appears only in kademlia_dht.cpp:25 — unrelated).
- ipfs-lite-cpp test: `graphsync_acceptance_test.cpp:34,37,115,155`.
- SuperGenius: `graphsync_dagsyncer.hpp:37` (type alias) + `graphsync_dagsyncer.cpp:594-609,659` (wiring + callback signature). No other SuperGenius consumer (the bitswap `concurrency_callback_test.cpp` match is a different callback type in a different library).
- GeniusSDK: zero references (verified). GeniusWallet (Dart, gRPC-side): structurally impossible. ABI consumers are exactly: SuperGenius + the vendored acceptance test.

**Recommended signature:** `std::function<void( const PeerId &from, CID cid, common::Buffer data )>` (or peer as trailing third parameter — either is fine; pick once, apply everywhere). All parameters already exist at the call site; nothing new crosses the wire, so **no protobuf/wire-format change and no protocol-version concern**.

## Alternatives Considered

| Recommended | Alternative | Why Not |
|-------------|-------------|---------|
| Extend vendored `BlockCallback` (thirdparty, ~6 files, 1 semantic line) | SuperGenius-side correlation: track "currently requested peer" in `GraphsyncDAGSyncer` and credit it in `BlockReceivedCallback` | Reproduces the bug elsewhere: requests are deduped per root CID (`tracked_requests_`, graphsync_impl.cpp:101-120 — a second `makeRequest` for an in-progress CID is rejected), blocks for child links arrive that were never separately requested, and one message can carry blocks for several roots with root attribution already approximate (graphsync_impl.cpp:240-243). Correlation is a guess; `from` delivered with the bytes is ground truth |
| Same | Extend `RequestProgressCallback`/onResponse plumbing instead | Same-magnitude thirdparty change with more indirection: `onResponse` also drops the peer (graphsync_impl.cpp:220) and progress callbacks are per-request, while block delivery is what actually needs attribution |
| Same | Upgrade/replace upstream ipfs-lite-cpp | Fork is `v.5-272-g6a7e9d0` diverged with in-tree hardening (deferFeedback batching per message at peer_context.cpp:690, destructor-no-log at graphsync_impl.cpp:66-68, tracked-request completion semantics at :170-180). Rebase risk dwarfs a one-line semantic change |
| Feature 2 in `GraphsyncDAGSyncer` route structures | libp2p/Kademlia peer scoring or DHT reputation | DHT routing reputation ≠ per-CID explicit-route provider reliability; routes here come from pubsub-broadcast providers (`AddRoute`), not DHT lookups. Also a thirdparty change of far larger blast radius |
| Feature 2/3 as pure SuperGenius code | Any new stats/telemetry library | The features need ordered vectors, counters, and logs — all present. A dependency would fail the "genuinely necessary" gate |

## What NOT to Use

| Avoid | Why | Use Instead |
|-------|-----|-------------|
| New thirdparty dependencies (metrics libs, peer-scoring libs, networking libs) | Nothing in the three features is missing from the existing stack; the peer parameter rides existing types through existing interfaces | Existing `BlacklistEntry`/`peer_registry_`/`routing_` structures + `base::Logger` + atomics |
| Bitswap as a graphsync replacement | `src/crdt` contains exactly one DAGSyncer — `GraphsyncDAGSyncer` (verified by directory listing); switching transports is a rewrite, not a reliability fix | Fix attribution inside graphsync |
| Protobuf / wire-format changes | The serving peer is local per-stream knowledge; nothing new needs to cross the wire | Pass `from` through the existing in-process callback |
| A second unbounded per-peer/per-CID map for reliability stats | `routing_` already has a known unbounded-growth deferred item (F-1: pubsub_broadcaster_ext.cpp:643 / graphsync_dagsyncer.cpp:361, no eviction path) — don't add a sibling | Key stats on the existing `peer_registry_`/`blacklist_` peer keys |
| Cutting the milestone's thirdparty branch from raw `origin/develop` | Would drop the moltenvk static-archive install fix (`da17826`) the operator requires, or force a cherry-pick | Cut from `dev_db_storage` which already merged develop (`3e11cb5`) and carries the fix |

## Stack Patterns by Variant

**If only features 2 and 3 were in scope:** no thirdparty change at all — both are pure SuperGenius. But feature 2's reliability statistics are only *correct* once feature 1's attribution is fixed (today's success signal credits dead peers), so building stats first would encode the bug into the ordering. Sequence: plumbing first, then stats.

**If the callback signature change proves contentious at review:** the minimal-diff variant is adding `const PeerId &from` as a trailing third parameter and defaulting nothing — there are exactly two consumers (SuperGenius + the vendored test) to update, so no compatibility shims are warranted. Do NOT add a parallel registration API (e.g. `setBlockCallbackWithPeer`) alongside the old one — dual paths for one consumer is needless complexity.

**If a future milestone wants richer peer ratings:** `GraphsyncImpl::onResponse`'s dropped `peer` (graphsync_impl.cpp:149→220) is the natural second plumbing target (status-code ratings per peer, upstream's own TODO at :151) — same fork, same pattern, extend then.

## Version Compatibility (branch matrix — git state verified 2026-12-11)

| Component | Checked Out Today | Milestone Target | Binding Constraint |
|-----------|-------------------|------------------|--------------------|
| SuperGenius | `dev_prioritizeroute` @ `f29102810` (== `origin/develop`) | develop-line workstream branch | Links thirdparty statics; `GraphsyncDAGSyncer` won't compile until the new `BlockCallback` exists |
| thirdparty superbuild | `dev_db_storage` @ `8f0e194` | New branch off `dev_db_storage` + ipfs-lite-cpp submodule bump | **Must contain `da17826` (moltenvk) — operator constraint; `dev_db_storage` satisfies it and already merged develop (`3e11cb5`)** |
| ipfs-lite-cpp (submodule) | `6a7e9d0` (`dev_elmbridge` = develop + 1) | New `dev_dagsync` branch, pushed to GeniusVentures fork | Typedef change + test update; nothing else in the fork touches `BlockCallback` |
| ipfs-bitswap-cpp, libp2p, RocksDB, protobuf, Boost | existing pins | Untouched | Not involved (verified) |

Build-order constraints (unchanged from the established superbuild pattern, restated for the roadmapper):
1. ipfs-lite-cpp branch must exist and be pushed **before** the thirdparty submodule bump.
2. thirdparty must be rebuilt **before** SuperGenius compiles against the new signature — this makes the thirdparty leg a hard first step (its own plan/mini-phase), not parallel work.
3. Note on no literal `coldstorage` branch: no branch named `coldstorage` exists in thirdparty's local or remote refs — the "coldstorage branch" the operator refers to is the line currently checked out and built, `dev_db_storage` (home of the moltenvk fix `da17826`). Recommend the roadmap treat "thirdparty: bump ipfs-lite-cpp on a dev_db_storage-based branch, rebuild" as its own early phase with an explicit operator-visible build log, since the coldstorage/develop divergence is where build surprises live.

Relevant SuperGenius-side timing facts the roadmapper should keep (verified, graphsync_dagsyncer.cpp:26-27): `kInProgressRequestTimeout` = 120 s per peer, `kTotalFetchTimeout` = 20 s whole-fetch budget across all route peers; the production-measured flat 15-40 s dial cadence operates inside these bounds. No stack change — but reliability-ordered route selection (feature 2) will change *which* peers consume this budget, which is the feature's whole point.

Feature 3 anchor (verified, crdt_datastore.cpp): worker priority ladder at :95-130 calls `SeedNextExternalRoot()` at :124; definition at :187-210 — debug log at :200, `HandleRootCIDBlock(next)` at :201, and on failure a silent `activeRootCID_.reset()` at :205 with only a CV notify at :206 (no counter, no job-level record). The observability feature is a SuperGenius-internal addition at this exact site; other `activeRootCID_.reset()` sites (:698, :1495) belong to other lifecycle paths and stay out of scope.

## Sources

All verified by direct source read on 2026-12-11 (HIGH confidence; no web/secondary sources used — this research is entirely first-party code inspection, which is the strongest available evidence for "what does the interface look like"):

- `thirdparty/ipfs-lite-cpp/ipfs_lite/ipfs/graphsync/graphsync.hpp` — :7-9 (libp2p imports), :90 (`BlockCallback` typedef, no peer), :96 (`start`), :103-107 (`RequestProgressCallback`), :109-118 (`makeRequest`)
- `thirdparty/ipfs-lite-cpp/ipfs_lite/ipfs/graphsync/impl/common.hpp` — ResponseStatusCode enum, internal error codes, RequestId
- `thirdparty/ipfs-lite-cpp/ipfs_lite/ipfs/graphsync/impl/graphsync_impl.cpp` — :58 (start), :66-68 (destructor-no-log hardening precedent), :83 (stop reset), :92-133 (makeRequest, CID-dedup), :149-151 (onResponse with peer + TODO peer ratings), :220 (peer dropped before local_requests), :223 (onBlock signature with `from`), :240-243 (first-block-CID attribution comment), :268 (**`block_cb_(cid, data)` — the drop point**)
- `thirdparty/ipfs-lite-cpp/ipfs_lite/ipfs/graphsync/impl/graphsync_impl.hpp` — :75, :85-89, :106
- `thirdparty/ipfs-lite-cpp/ipfs_lite/ipfs/graphsync/impl/network/network_fwd.hpp` — :30-48 (`PeerToGraphsyncFeedback::onBlock(from, root_cid, cid, data)`)
- `thirdparty/ipfs-lite-cpp/ipfs_lite/ipfs/graphsync/impl/network/peer_context.cpp` — :612-740 (`onReaderEvent`), :690-699 (deferred per-block feedback carrying `peer`)
- `thirdparty/ipfs-lite-cpp/test/core/ipfs_lite/ipfs/graphsync/graphsync_acceptance_test.cpp` — :34, :37, :115, :155
- `SuperGenius/src/crdt/graphsync_dagsyncer.hpp` — :37 (alias), :47-48 (RouteMapType), :55-70 (BlacklistEntry)
- `SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp` — :26-27 (timeout constants), :60-90 (RegisterPeer/peer_registry_), :122/:145 (RequestNode/makeRequest), :243-486 (getNode route loop + failover), :594-609 (StartSync wiring), :609 (`graphsync_->start`), :659-727 (BlockReceivedCallback + GetRoute first-entry credit), :1037 (RecordSuccessfulConnection), :1066/:1081 (GetRoute/GetRouteKeys), :1097 (MoveRoutePeerToFront), :~1140/:~1155 (RecordCIDFailure/HasRecentCIDFailure)
- `SuperGenius/src/crdt/impl/crdt_datastore.cpp` — :95-130 (worker ladder), :124 (SeedNextExternalRoot call), :187-210 (definition; silent reset at :205)
- Git state (verified 2026-12-11): SuperGenius `dev_prioritizeroute` == `origin/develop` `f29102810`; thirdparty `dev_db_storage` `8f0e194` (contains `da17826` moltenvk fix, `3e11cb5` develop merge); ipfs-lite-cpp submodule @ `6a7e9d0`, remote `git@github.com:GeniusVentures/ipfs-lite-cpp.git`, fork state `v.5-272-g6a7e9d0`, branches `develop`/`dev_elmbridge`/`main`, no `coldstorage` ref
- Search verifications: `BlockCallback`/graphsync references absent from GeniusSDK; SuperGenius crdt module contains exactly one DAGSyncer implementation (directory listing)

---
*Stack research for: DAG sync reliability with undialable peers (SuperGenius CRDT graphsync)*
*Researched: 2026-12-11*
