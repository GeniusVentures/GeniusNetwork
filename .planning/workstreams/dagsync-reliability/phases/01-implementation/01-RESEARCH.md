# Phase 1: Implementation - Research

**Researched:** 2026-12-11
**Domain:** SuperGenius CRDT DAG-sync implementation: per-CID serving-peer attribution carry, per-peer reliability statistics, advisory-only route ordering, job-level sync-failure observability (C++17, vendored ipfs-lite-cpp graphsync, GTest, Visual Studio 17 2022 / CMake)
**Confidence:** HIGH (all load-bearing code seams read in the working tree this session; build + test-execution commands executed this session)

## Summary

This phase is a pure SuperGenius-internal implementation pass on the `dev_prioritizeroute` branch — zero new dependencies, zero thirdparty changes, zero wire-format changes. The milestone research (2026-12-11, canonical) established the domain and evidence; this research adds the **implementation-approach layer**: exact interface shapes, arm/teardown mechanics for the attribution map, the stats decay design, the ordering site, the observability seams, the test fleet recipe, and runnable Windows verification commands.

Two structural discoveries shape the whole plan. First, **the injectable graphsync seam already exists**: `GraphsyncDAGSyncer`'s constructor takes `std::shared_ptr<Graphsync>` and `Graphsync` is a 4-virtual pure interface (`start`/`stop`/`makeRequest`/`getRequestState`), so logic-level unit tests need NO production constructor change for graphsync injection — only a new `FakeGraphsync` test double [VERIFIED: SuperGenius/src/crdt/graphsync_dagsyncer.hpp:68-71; thirdparty/ipfs-lite-cpp/ipfs_lite/ipfs/graphsync/graphsync.hpp:78-118]. The only production constructor change needed is one trailing defaulted parameter for the injected clock (the stats/decay determinism D-06 requires). Second, **a synchronous accept/reject discriminator exists via a pre-check**: `GraphsyncImpl::makeRequest` rejects iff `tracked_requests_[root_cid]` is `IN_PROGRESS` [VERIFIED: graphsync_impl.cpp:117-126], and `getRequestState(cid)` exposes exactly that state — so `getNode` can determine *before* issuing a request whether the one-in-flight guard will reject it. This resolves the D-01/D-02 fail-fast mechanics and the attribution arm rule without touching the vendored layer.

The `tracked_requests_` (cid, peer) keying question resolves to **document-as-known-limitation**: SuperGenius requests pass an empty selector, and the vendored responder sends exactly one block per response for empty selectors [VERIFIED: graphsync_impl.cpp:355-364], so the multi-root-message miscredit class is structurally absent from this deployment's request pattern; the residual micro-races are enumerated below with bounded consequences.

**Primary recommendation:** Land in the locked task order (attribution carry + counters → credit fix → stats → ordering → observability), build the unit tests around a `FakeGraphsync` + `ManualClock` injected through the existing seams, build the fleet tests by copying the `globaldb_erase_test.cpp` node recipe verbatim plus one new `GlobalDB::GetDagSyncer()` accessor for state assertions, and verify with `cmake --build ... --target crdt_test --config Debug` + direct `--gtest_filter` binary invocation (both commands executed and confirmed working this session).

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions

#### Zombie-Request Credit & Failure Accounting
- **D-01:** Request-rejection = "not tried." Only a request the vendored layer actually accepted can generate per-peer CID failure; a request rejected by the one-in-flight guard never blames the target peer (blame stays on the job/budget). Kills the P9 never-dialed-blame class at record time.
- **D-02:** Fail fast on rejection. A vendored request-rejection is an immediate terminal signal for that fetch attempt — distinct from budget expiry. The job fails and the retry ladder reschedules; retries issued while the zombie entry lives are re-rejected and counted, at ladder cadence. Consequence preserved: map-entry teardown stays request-scoped (VEND-02), so a late zombie delivery still credits the arming peer even after a fail-fast job abort — SC#1's zombie case holds.
- **D-03:** "In-flight-blocked" gets its own skip-reason counter in job-level accounting (alongside no-route / all-peers-exhausted), so zombie frequency is measurable without log forensics. In-flight-blocked failures never connection-blacklist any peer.

#### Reliability Stats Lifetime
- **D-04:** Stats-only idle retention bounds the new table. Entries are dropped after an idle horizon (no verified event); `routing_`/`peer_registry_` are untouched (F-1 eviction stays deferred). No second unbounded structure; the registry remains stable/append-only.
- **D-05:** Idle horizon aligns with the ladder cap (~30–60 min). A peer silent past the never-connected 30-min cap has no recent evidence — it re-enters as a neutral-mid unknown, semantically consistent with the ladder; full heal is minutes at fleet scale per research.
- **D-06:** Lazy decay-on-read. Effective scores are computed from raw counters + timestamps at read time (ordering site, health rollup) — no background decay timer, fully deterministic under the injected clock. Physical eviction likewise introduces no dedicated new timer: ride read-time cleanup or the existing periodic WARN-rollup cadence.

#### Test Fleet Shape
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

### Deferred Ideas (OUT OF SCOPE)
None — discussion stayed within phase scope.

### Reviewed Todos (not folded)
- "Fix Vulkan capability-probe deadlock/crash in ProcessingManager::Create path" — matched this phase only by generic keywords; Vulkan/ProcessingManager scope is unrelated to CRDT dagsync. Reviewed and left pending for its own future phase.
</user_constraints>

<phase_requirements>
## Phase Requirements

| ID | Description | Research Support |
|----|-------------|------------------|
| VEND-01 | A successful `RequestNode` arms a per-CID serving-peer map so a delivered block is attributable to the peer whose in-flight request it answered (zombie late-deliveries included) | Attribution-carry map design (Pattern 2): pre-check discriminator, arm rule, generation counter; one-in-flight guard verified at `graphsync_impl.cpp:117-126` |
| VEND-02 | Unattributable blocks handled safely — unsolicited stored without credit/route mutation; stale map entries torn down with their requests | Map lookup-miss = unsolicited path (store only); teardown sites (wait-loop terminal, generation-aware progress callback, re-arm overwrite, lazy reap) |
| ATTR-01 | Credit the peer that actually served a block — `RecordSuccessfulConnection` and `ClearCIDFailure` target the serving peer, never a route-list guess | Replace the `GetRoute(cid)` guess at `graphsync_dagsyncer.cpp:701-721` with the armed-map lookup; registry address lookup for child `AddRoute` |
| ATTR-02 | A dead provider's blacklist state escalates uninterrupted under failover — no fabricated `ever_connected` | Credit only on armed-map hit → dead peer never credited; ladder math verified (`getBackoffTimeout` :940-984); pure snapshot accessor for the asserted (not eyeballed) ladder test |
| ATTR-03 | Child-route propagation after a served block routes unfetched links to the actual serving peer | Child `AddRoute(cid, from, registryAddresses)` inside the attributed branch; `GetPeerById` verified at :107-125 |
| REL-01 | Per-peer reliability statistics in a new table (own mutex, decayed counters, fed only by verified serve/fail events — never route-list guesses) | `PeerReliabilityStats` table keyed by `PeerKey` + own mutex; evidence sites enumerated; announcement-invariance holds by construction (`AddRoute` touches only `RegisterPeer`+`routing_`) |
| REL-02 | Order route candidates by demonstrated reliability before fetching — advisory-only; ordering never combines with blacklist/suppression to make a CID unfetchable | `std::stable_sort` of the local route-key copy after `graphsync_dagsyncer.cpp:247`; skip gates stay after the sort; sole-route regression test design |
| OBS-01 | Per-peer dial/served/no-route counters visible in logs in the same phase as the attribution fix | Stats-table v0 (raw counters) lands atomically with the credit fix; compact WARN rollup; P12 atomicity constraint |
| OBS-02 | A no-route root failure surfaces at job level with a distinct, aggregated reason | `MarkJobFailedLocked` reason capture; new `GraphsyncDAGSyncer::Error` values; skip-reason counters; `JobStatus` give-up state; `GetSyncHealth()` snapshot |
</phase_requirements>

## Project Constraints (from AGENTS.md / SuperGenius CLAUDE.md)

- **C++17, Boost.Outcome `outcome::result<T>`** for fallible operations; new error enum values rather than overloading meanings [CITED: AGENTS.md conventions; SuperGenius/CLAUDE.md]
- **Coding standard:** Ullman braces, PascalCase types/methods, `m_`/trailing-underscore members, Doxygen `@brief`/`@param`/`@return` on new public interfaces, one class per header [CITED: AGENTS.md; Coding Standards.md]
- **Refactor first, then change behavior** — never mix a structural rewrite and a behavioral change in one unverifiable diff [CITED: SuperGenius/CLAUDE.md "Core rule"]
- **DRY / one owning module:** the serving-peer attribution rule lives in `GraphsyncDAGSyncer` only; job-level failure accounting lives in `CrdtDatastore` only [CITED: SuperGenius/CLAUDE.md hard invariants]
- **Concurrency discipline (established in-file):** one map + one mutex + self-locking leaf helpers; never hold two of `routing_`/`registry_`/`blacklist_`/`cid_failures_`/`request_status_`/new-stats simultaneously; no callbacks or logging-heavy work under a lock [CITED: milestone ARCHITECTURE research §3.2; verified in-file this session]
- **No thirdparty changes, no submodule bumps, SuperGenius-only change surface** on `dev_prioritizeroute` [CITED: REQUIREMENTS.md build constraint]
- **Don't hand-roll what exists:** GTest + CTest + the `addtest()` CMake function (with xunit XML output, 600s timeout, Vulkan DLL copy) [VERIFIED: SuperGenius/cmake/functions.cmake:8-36]
- **Windows/PowerShell 5.1 edit discipline:** use the editor file tools for all source edits — never round-trip UTF-8 source through PowerShell string variables (`Get-Content -Raw` + `-replace` + `WriteAllText` corrupts non-ASCII bytes). `core.autocrlf=true`; `*.sh` forced LF by `.gitattributes`; C++ files are newline-normalized by git on commit [VERIFIED: this session]

## Architectural Responsibility Map

| Capability | Primary Tier | Secondary Tier | Rationale |
|------------|-------------|----------------|-----------|
| Serving-peer attribution (per-CID map, arm/teardown, credit) | `GraphsyncDAGSyncer` (SuperGenius/src/crdt) | — | The dagsyncer owns request issuance, block receipt, and all credit state; the vendored layer's guard makes the mapping unambiguous |
| Per-peer reliability stats + decay + score | `GraphsyncDAGSyncer` (new table, own mutex) | — | Stats feed from the dagsyncer's own verified events (dials, served blocks); must not extend `BlacklistEntry` (lifecycle/key mismatch, verified in milestone research) |
| Advisory-only route ordering | `GraphsyncDAGSyncer::getNode` (local copy sort) | — | The ordering site is the only route consumer that iterates candidates; `GetRouteKeys`/`GetRoute` first-entry semantics must stay untouched for other consumers |
| Failure-reason capture / give-up state / sync-health | `CrdtDatastore` (SuperGenius/src/crdt) | `GraphsyncDAGSyncer` (Error enum + skip counters) | Job accounting is datastore-owned; the dagsyncer only supplies distinct error codes and per-fetch skip reasons |
| Test doubles (fake graphsync, manual clock) | SuperGenius/test/src/graphsync | — | New test-tree assets; no production code beyond the trailing defaulted clock parameter |
| Multi-node fleet fixtures | SuperGenius/test/src/crdt (globaldb pattern) | GlobalDB accessor | The established in-process fleet recipe; one new `GetDagSyncer()` accessor for assertions |

## Standard Stack

### Core
| Library | Version | Purpose | Why Standard |
|---------|---------|---------|--------------|
| ipfs-lite-cpp (vendored, `sgns::ipfs_lite`) | submodule pin `6a7e9d0`, **UNTOUCHED this phase** | Graphsync transport; one-in-flight-per-CID guard is the attribution invariant | SuperGenius-only directive [CITED: REQUIREMENTS.md] |
| libp2p (vendored) | existing pin, untouched | Host, PeerId, Scheduler, Subscription | Types already flow through every seam being changed |
| Boost (1.85/1.89 via thirdparty) | existing pins | mutex/chrono/asio — no new usage beyond std where possible | Validated stack |
| GTest + GMock | ~1.14 via `addtest()` | Unit + fleet tests | House test framework; `gtest_main` linked automatically [VERIFIED: cmake/functions.cmake:8-36] |
| CMake + Visual Studio 17 2022 | existing build tree at `SuperGenius/build/Windows/Debug` | Build + CTest registration | Generator verified in CMakeCache this session |

### Supporting
| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| `ipfs_datastore_in_memory` | vendored | Unit-test block store for `GraphsyncDAGSyncer` construction | All FakeGraphsync unit tests (already linked by crdt_test) |
| `GossipPubSub` | SuperGenius `ipfs_pubsub` | Host + io_context + scheduler provider for started-dagsyncer unit tests; fleet backbone | Any test needing a real libp2p Host (StartSync requires non-null host) |

### Alternatives Considered
| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| `FakeGraphsync` implementing `Graphsync` | Real 2-node swarm for every scenario | Real swarms cannot express a 10s→30min ladder, deterministic zombie late-delivery, or fabricated undialable routes; D-07 chose hybrid for exactly this reason |
| Trailing defaulted clock ctor parameter | A `SetClockForTest` static seam | The static-seam pattern (like `SetBlacklistBackoffTimeoutForTest`) is process-global and composes badly with parallel fixtures (P14); an instance parameter is per-object and test-fixture-safe |
| `GlobalDB::GetDagSyncer()` accessor for fleet assertions | Direct `GraphsyncDAGSyncer` construction beside GlobalDB | Direct construction duplicates the GlobalDB wiring (io/scheduler/network/generator assembly); one accessor mirrors the existing `GetCRDTDataStore()` precedent |

**Installation:** none — zero new packages. No version verification needed beyond the existing pins.

## Package Legitimacy Audit

> This phase installs **no external packages** — all changes are in-repo C++ against the vendored dependency set. Registry legitimacy checks do not apply. No packages were discovered via WebSearch or training data in this research; every recommendation is an in-repo asset verified by direct read this session.

## Architecture Patterns

### System Architecture Diagram

Data flow of the attributed-fetch path (after this phase; ★ = new/changed):

```text
[DAG worker thread (single, crdt_datastore.cpp:85-139)]
  SeedNextExternalRoot -> HandleRootCIDBlock -> getNode(cid)
        |
        v
  GraphsyncDAGSyncer::getNode  (graphsync_dagsyncer.cpp:225-486)
    GetRouteKeys(cid) -> local copy -> ★stable_sort by ReliabilityScore (advisory)
    per peer_key in sorted order:
      skip gates (blacklist :265 / CID-suppression :271)  -- unchanged, AFTER sort
      ★pre-check graphsync_->getRequestState(cid): IN_PROGRESS => request will be
        rejected by the vendored guard => count in-flight-blocked, fail fast (D-01/D-02)
      ★else ArmAttribution(cid, peer_key, generation)      -- overwrite stale entry
      RequestNode(peerID, address, cid)  (:280)
        -> graphsync_->makeRequest(...)   [vendored, UNTOUCHED]
           accepted: tracked_requests_[cid] = IN_PROGRESS  (graphsync_impl.cpp:129)
           rejected: no tracked change; RS_REJECTED_LOCALLY via progress callback
        wait loop (100ms CV polls):
          getRequestState -> COMPLETED / FAILED / IN_PROGRESS
          ★GetRequestStatus==RS_REJECTED_LOCALLY => fail fast, no peer blame
          budget 20s / per-peer 120s / skip counters
        |
        | (block arrives on libp2p io thread, concurrently)
        v
[libp2p io thread]
  vendored GraphsyncImpl::onBlock(from, root_cid, cid, data)  (UNTOUCHED)
    -> block_cb_(cid, data)   (graphsync_impl.cpp:268 -- `from` still dropped; OK)
        |
        v
  ★GraphsyncDAGSyncer::BlockReceivedCallback(cid, buffer)  (:659)
    store block (AddCIDBlock :693)
    ★Attribution map lookup (cid) -> {peer_key, generation}
      HIT   => credit arming peer: RecordSuccessfulConnection(peer),            (ATTR-01)
               ClearCIDFailure(peer, cid),                                      (:712/:715 retargeted)
               child AddRoute(link, peer, registry-address), stats blocks_served
      MISS  => unsolicited: store WITHOUT credit, WITHOUT route mutation        (VEND-02)
    ★teardown entry when its request reaches terminal state                    (VEND-02)

[CrdtDatastore accounting]
  HandleRootCIDBlock failure -> ★MarkJobFailed(cid, reason)   (:1192/:1200/:1211)
    -> ★MarkJobFailedLocked reason capture  (:2169)  -> FailureRecord
    retry ladder (5s..60s, 8 attempts) -> ★give-up terminal state + counter (:2186)
  ★GetSyncHealth() snapshot + periodic WARN rollup                      (OBS-01/02)
```

### Recommended Project Structure

```text
SuperGenius/src/crdt/
├── graphsync_dagsyncer.hpp      # + SteadyClockFn ctor param, attribution map,
│                                #   PeerReliabilityStats + stats mutex, new Error
│                                #   values, pure snapshot accessors (Doxygen)
└── impl/graphsync_dagsyncer.cpp # arm/teardown, credit retarget, sort, counters
SuperGenius/src/crdt/
├── crdt_datastore.hpp           # + JobStatus::GIVEN_UP (or terminal record),
│                                #   FailureRecord, GetSyncHealth()
└── impl/crdt_datastore.cpp     # reason capture at MarkJobFailedLocked, rollup
SuperGenius/src/crdt/globaldb/
└── globaldb.hpp/.cpp            # + GetDagSyncer() accessor (test assertions)
SuperGenius/test/src/graphsync/
├── CMakeLists.txt               # + addtest(graphsync_dagsyncer_test ...)
├── fake_graphsync.hpp/.cpp      # NEW: Graphsync test double (scripted states,
│                                #   captured block callback, rejection notifier)
├── manual_clock.hpp             # NEW: injected steady-clock source
├── blacklist_backoff_guard.hpp  # NEW: RAII guard for the process-global override
└── graphsync_dagsyncer_test.cpp # NEW: logic-level scenarios (D-07 unit half)
SuperGenius/test/src/crdt/
└── (fleet test file)            # NEW: multi-node failover/child-route test (D-09)
```

### Pattern 1: Injectable graphsync seam (D-07) — FakeGraphsync + ManualClock

**The seam already exists — no production constructor change for graphsync.** `GraphsyncDAGSyncer` already receives `std::shared_ptr<Graphsync>` [VERIFIED: graphsync_dagsyncer.hpp:68-71, production call site globaldb.cpp:346] and the vendored `Graphsync` interface has exactly four virtuals [VERIFIED: graphsync.hpp:78-118, quoted verbatim]:

```cpp
virtual void start( std::shared_ptr<merkledag::MerkleDagService> service, BlockCallback callback ) = 0;
virtual void stop() = 0;
virtual IPFS::outcome::result<Graphsync::RequestState> getRequestState( const CID &root_cid ) const = 0;
virtual Subscription makeRequest( const libp2p::peer::PeerId &peer, /*...*/ RequestProgressCallback callback ) = 0;
```

**`FakeGraphsync` (test-tree class, implements `Graphsync`):**
- `start(service, callback)` — **captures the `BlockCallback`**; the test invokes it to deliver blocks deterministically, including zombie late-deliveries seconds/minutes after the fetch aborted (the exact SC#1 scenario).
- `makeRequest(peer, address, root_cid, selector, extensions, callback)` — records `(peer, root_cid)` in a call log (ordering assertions read this sequence); returns a default-constructed `Subscription` [VERIFIED: libp2p Subscription has a public default ctor, subscription.hpp:33]; per test script, either holds the progress callback for later scripted terminal statuses (`RS_CANNOT_CONNECT`, `RS_FULL_CONTENT`, …) or invokes it immediately with `RS_REJECTED_LOCALLY` **synchronously from the calling (DAG-worker/test) thread** — a faithful simulation of the production async notify (production: `asyncNotifyRejectedRequests` → scheduler → callback; the dagsyncer's progress-callback lambda then does `SetRequestStatus(root_cid, code)`, which is mutex-guarded and thread-safe either way [VERIFIED: graphsync_impl.cpp:130-137; local_requests.cpp:76-100; graphsync_dagsyncer.cpp:131-142]).
- `getRequestState(cid)` — serves a scripted `map<CID, RequestState>` (IN_PROGRESS / COMPLETED / FAILED / REQUEST_NOT_FOUND).
- `stop()` — no-op.

**Injected clock — the ONE minimal production constructor change** (D-06 determinism; SC#3 "never wall-time assertions"):

```cpp
// graphsync_dagsyncer.hpp — trailing defaulted parameter
using SteadyClockFn = std::function<std::chrono::steady_clock::time_point()>;
GraphsyncDAGSyncer( std::shared_ptr<IpfsDatastore> block_datastore,
                    std::shared_ptr<Graphsync>     graphsync,
                    std::shared_ptr<libp2p::Host>  host,
                    SteadyClockFn                  steadyNow = nullptr );
// nullptr binds [](){ return std::chrono::steady_clock::now(); }
```

- The production call site `globaldb.cpp:346` is untouched (defaulted parameter) [VERIFIED: only production construction site in SuperGenius/src].
- **Scope discipline:** only NEW timing state reads through it — stats `last_success/last_failure` timestamps, idle-horizon reads, rollup cadence, attribution-entry reap. The existing `getNode` budget (`steady_clock`), blacklist timestamps (`GetCurrentTimestampMs()`, system clock, :1130-1135), and `cid_failures_` (`GetCurrentTimestamp()`, :1140-1149) stay on their current clocks — migrating them is out-of-phase hardening debt (milestone P7), not this phase's diff.
- **Known limitation of the fake (planner must know):** `getNode`'s 20 s total budget and 120 s per-peer timeout compare the REAL `steady_clock` (`kTotalFetchTimeout`/`kInProgressRequestTimeout` are file-local constants in an anonymous namespace [VERIFIED: graphsync_dagsyncer.cpp:19-29]) — the injected clock does NOT compress them. Unit scenarios must resolve within the real 20 s budget (trivial for scripted fakes), and the zombie test pays one real ~20 s budget expiry (see Test Fleet).

**Host requirement for unit tests:** `StartSync()` installs the block callback into graphsync and then requires `host_ != nullptr` to report success [VERIFIED: graphsync_dagsyncer.cpp:585-617], and `RequestNode` refuses when `!started_` [VERIFIED: :122-131]. No test in the tree builds a bare `libp2p::Host` (every test goes through `GossipPubSub` or `GeniusNode`/`GlobalDB` [VERIFIED: workspace grep, empty result for direct host construction]). The established lightest recipe: one `GossipPubSub` per test fixture, `Start(0, {})` [VERIFIED: pubsub_graphsync_test.cpp:110-113], and pass `pubsub->GetHost()` to the dagsyncer constructor.

### Pattern 2: Attribution carry — the per-CID serving-peer map (VEND-01/VEND-02)

**New members in `GraphsyncDAGSyncer`** (one map, one mutex — the established convention):

```cpp
struct AttributionEntry
{
    PeerKey   peer;        // registry key of the peer whose request is armed
    uint64_t  generation;  // monotonically increasing; stale-signal guard
};
mutable std::map<CID, AttributionEntry> request_attribution_;
mutable std::mutex                      attribution_mutex_;
uint64_t                                attribution_generation_ = 0;  // under attribution_mutex_
```

**The arm rule — resolved via a synchronous pre-check (the key discovery).** The vendored guard rejects a `makeRequest` iff `tracked_requests_[root_cid]` exists and is `IN_PROGRESS` [VERIFIED: graphsync_impl.cpp:117-126], and rejection returns BEFORE creating/overwriting the tracked entry — the zombie entry is untouched by a rejection. `graphsync_->getRequestState(cid)` exposes exactly that state [VERIFIED: graphsync_impl.cpp:523-535]. Therefore, immediately before `RequestNode` in the getNode loop:

```cpp
// graphsync_dagsyncer.cpp, in the per-peer iteration, before :280
const bool request_in_flight =
    [this, &cid]() {
        auto s = graphsync_->getRequestState( cid );
        return s.has_value() && s.value() == Graphsync::RequestState::IN_PROGRESS;
    }();
if ( request_in_flight )
{
    // The vendored one-in-flight guard will reject this request (D-01: "not tried").
    // No peer blame; count in-flight-blocked; fail this attempt fast (D-02).
    ++skip_reasons_.in_flight_blocked;
    return outcome::failure( Error::IN_FLIGHT_BLOCKED );   // new enum value
}
ArmAttribution( cid, peer_key );  // overwrite any stale entry, fresh generation
auto subscription = RequestNode( peerID, address, cid );
```

Why this shape satisfies the locked decisions:
- **D-01 (rejection = not tried):** the pre-check identifies the guard-rejection case *before* any dial; no `RecordCIDFailure(peerID, cid)`, no `BlackListPeer(peerID)` on this path. The pre-check never *skips* issuing the request for the non-in-flight case — ground truth stays in the vendored layer.
- **D-02 (fail fast):** `IN_FLIGHT_BLOCKED` is an immediate terminal error for the fetch attempt, distinct from budget expiry; `CrdtDatastore::MarkJobFailed` captures it as a distinct reason and the retry ladder reschedules at ladder cadence. Retries while the zombie lives re-hit the pre-check and increment the D-03 counter each time — "re-issued and counted" is realized by the counter, with no wasted wire traffic.
- **SC#1 (zombie credit):** the zombie entry (cid → arming peer A, generation g) is never overwritten by the rejected re-attempt (the arm only happens when no live request exists), so the late delivery from A hits the map and credits A — deterministically, not by race luck.
- **TOCTOU residue (document):** if the tracked entry flips terminal between pre-check and `makeRequest`, the request is accepted but not armed → its first block is treated as unsolicited (stored, uncredited) — one-block under-credit, self-correcting on the next fetch. Vanishingly rare (requires the 120 s cleanup sweep to land inside a microsecond window). Accepted micro-race; document in code comment.

**The credit site.** In `BlockReceivedCallback` (:659-731), replace the `GetRoute(cid)` guess (:701) with the map lookup:

```cpp
// graphsync_dagsyncer.cpp :701-727, restructured
if ( auto armed = LookupAttribution( cid ) )
{
    auto peerEntryResult = GetPeerById( armed->peer );   // registry-based address lookup (ATTR-03)
    if ( peerEntryResult.has_value() )
    {
        auto &[peerID, address] = peerEntryResult.value();
        RecordSuccessfulConnection( peerID );            // now the ACTUAL serving peer (ATTR-01)
        ClearCIDFailure( peerID, cid );                  // targets the serving peer
        RecordPeerServed( armed->peer );                 // stats: blocks_served (REL-01)
        auto [links_to_fetch, _1] = TraverseCIDsLinks( *node.value() );
        for ( const auto &[link_cid, _2] : links_to_fetch )
        {
            AddRoute( link_cid, peerID, address );       // child routes -> serving peer (ATTR-03)
        }
        // teardown-on-completion handled at terminal observation (below)
    }
}
// else: unsolicited block (no request context) -> ALREADY stored above via AddCIDBlock;
// NO credit, NO route mutation, NO stats event. (VEND-02)
```

Note the armed peer is always registered (it came from `GetRouteKeys`, which iterates registry keys) — the `GetPeerById` failure path degrades to the unsolicited rule (store-only), never to a guess.

**Teardown sites (VEND-02 — request-scoped, generation-guarded):**
1. **getNode wait-loop terminal observation:** in the COMPLETED branch (:350-382, cache-grab success) and the FAILED branch (:383-405) — teardown if the entry's generation matches this attempt. Budget-expiry and in-progress-timeout branches (:406-464) do NOT tear down (SC#1: the request is still live in the vendored layer; a late delivery must still credit).
2. **Terminal progress status with matching generation:** `RequestNode`'s progress-callback lambda already closes over `root_cid` [VERIFIED: :137-142]; extend the capture to include the generation and tear down the entry on terminal statuses (`isTerminal(code)`) with matching generation. This covers requests that terminalize after getNode gave up — e.g. the zombie completing on its late delivery (the responder's `RS_FULL_CONTENT` response arrives with the block, `onResponse` marks terminal and notifies [VERIFIED: graphsync_impl.cpp:149-198]) and the cleanup sweep's `RS_TIMEOUT` (marks FAILED + notifies [VERIFIED: :464-521]). Generation-matching prevents a stale status from an older request tearing down a newer arm.
3. **Re-arm overwrite:** arming overwrites any stale entry (the natural recycle handler — a miscredit onto a recycled entry is structurally impossible because the new arm lands before the new request's blocks can arrive).
4. **Lazy reap (D-06):** entries idle beyond a horizon are reaped opportunistically at read-time cleanup or on the WARN-rollup cadence — bounded memory, no dedicated timer.

**Thread-safety:** `BlockReceivedCallback` (libp2p io thread) and `getNode` (single DAG worker — `numberOfDagWorkers = 1` [VERIFIED: crdt_datastore.hpp:663]) both mutate the map; the one-map-one-mutex pattern with self-locking leaf helpers (`ArmAttribution`/`LookupAttribution`/`TeardownAttributionIfGeneration`) matches the file's five existing maps. Never call `AddRoute`/`RecordSuccessfulConnection`/logging under `attribution_mutex_`.

**`tracked_requests_` (cid, peer) keying — RESOLVED: document as known limitation.** Evidence from the vendored layer:
1. The one-in-flight-per-CID guard [VERIFIED: graphsync_impl.cpp:117-126] means an armed CID has exactly one possible request in flight — the arming request. SC#1's own rationale ("the vendored one-in-flight-per-CID guard means no other request could be in flight") is therefore sound for the block's own CID.
2. The residual miscredit class is a *multi-root message*: a message serving a live request for CID C carries an extra block whose own CID X is separately armed to a different peer. SuperGenius's `RequestNode` passes an **empty selector** [VERIFIED: graphsync_dagsyncer.cpp:145 — the 4th `makeRequest` argument is `{}`], and the vendored responder for an empty selector sends **exactly one block — the root** [VERIFIED: graphsync_impl.cpp:355-364, `if (request_copy.selector.empty()) { auto node = service->getNode(request_copy.root_cid); ... return 1; }`]. Multi-block responses arise only from non-empty selectors, which this codebase never issues. The class is structurally absent from the current request pattern.
3. Known limitation to document in the header comment: if a future change adds selectors or response batching, the carry's map must be re-validated (the vendored `BlockCallback` peer-plumbing — milestone research Option A — remains the documented future upgrade).
4. Compensating logic is therefore NOT warranted for the keying itself; the compensation that IS warranted (and specified above) is the pre-check + generation guard for the zombie/fail-fast interaction, which is what D-01/D-02 actually require.

### Pattern 3: Reliability stats — table, decay, neutral-mid (REL-01)

**New table (do NOT extend `BlacklistEntry`)** — lifecycle mismatch (consecutive-failure reset-on-success semantics vs cumulative counters), key mismatch (blacklist is keyed by `Multihash`, ordering iterates `PeerKey`), testability (separate table exercisable without backoff timing) [CITED: milestone ARCHITECTURE §3.2]:

```cpp
// graphsync_dagsyncer.hpp
struct PeerReliabilityStats
{
    uint64_t dial_attempts  = 0;  // RequestNode calls (per peer)         [OBS-01 counter]
    uint64_t dial_failures  = 0;  // connection-class failures (BlackListPeer path)
    uint64_t blocks_served  = 0;  // attributed credit events
    std::chrono::steady_clock::time_point last_dial_failure{};   // per-class recency
    std::chrono::steady_clock::time_point last_serve{};          // per-class recency
};
mutable std::map<PeerKey, PeerReliabilityStats> peer_stats_;   // own mutex
mutable std::mutex                               peer_stats_mutex_;
```

- **First event creates the entry** (fixes the asymmetric-update bug P6: `RecordSuccessfulConnection` today only mutates existing entries [VERIFIED: :1037-1052]).
- **Evidence sites (each a self-locking leaf helper):** `RecordPeerDialAttempt(peer)` at the `RequestNode` call in getNode; `RecordPeerDialFailure(peer)` inside `BlackListPeer`/`AddToBlackList` (connection-class only — the `IsConnectionFailureStatus` allowlist discipline [VERIFIED: :1187-1203]); `RecordPeerServed(peer)` at the attributed-credit site and the wait-loop COMPLETED path (:359/:370). Announcements NEVER record (verified: the announce path calls only `AddRoute` [VERIFIED: pubsub_broadcaster_ext.cpp:641; AddRoute touches only `RegisterPeer` + `routing_`, :168-190] — announcement-invariance holds by construction; the test pins it).
- **Success does not zero failure history** (SC#3): `RecordPeerServed` bumps `blocks_served` only — no reset of `dial_failures`. Pinned by test.
- **Decay (lazy, on-read, deterministic under ManualClock — D-06):** per-class recency decay —
  `decayed_failures = dial_failures * 0.01^(elapsed_since_last_dial_failure / H)`, same for serves with `last_serve`; `H` = idle horizon. Defaults: `H = 45 min` (midpoint of D-05's 30–60 min; ≥ the never-connected 30-min ladder cap so a 30-min-silent peer still holds evidence, and silent-past-H peers are reaped to re-enter neutral-mid). Decay target ~1% at H [CITED: milestone research; gossipsub DecayToZero analog]. Planner refines constants (agent's Discretion).
- **Score (pure function, unit-testable):** `score = S' / (S' + F')` over decayed counters `S'`,`F'`; **no entry ⇒ 0.5 (neutral-mid)**; entry with zero counters ⇒ 0.5. Single-failure peer scores 0.0 (below every neutral unknown — "above known-bad, below proven-good" inverted correctly); proven peer > 0.5. Heal dynamics: a recovered peer that keeps serving accumulates `S'` while stale `F'` decays toward 1% over H — order-of-minutes at fleet serving rates, hours only for silent peers (consistent with D-05's "silent past the cap re-enters neutral"). All assertions state-transition/counter-based, driven by `ManualClock`, never wall time.
- **Idle retention (D-04):** reap entries with `now - max(last_serve, last_dial_failure) > H` — no dedicated timer; sweep rides the periodic WARN rollup (recommended) or read-time cleanup (planner's choice). `routing_`/`peer_registry_` untouched.
- **Stats v0 ships atomically with the credit fix (P12/OBS-01):** the raw counters (`dial_attempts`/`dial_failures`/`blocks_served`) + their record sites land in the SAME change as the credit retarget, with a compact log line per event class; decay/retention/score arrive with the stats task; the rollup format with observability. This keeps "counters atomic with the fix" a task-ordering constraint the planner can verify.

### Pattern 4: Advisory-only ordering (REL-02)

**Sort site — the local copy in `getNode`, immediately after `GetRouteKeys`:**

```cpp
// graphsync_dagsyncer.cpp after :247
BOOST_OUTCOME_TRY( auto route_keys, GetRouteKeys( cid ) );
// NEW: advisory reliability ordering of the LOCAL copy; routing_ itself keeps arrival order.
// stable_sort: equal scores keep arrival order (determinism); missing entry = 0.5 neutral-mid.
std::stable_sort( route_keys.begin(), route_keys.end(),
                  [this]( PeerKey a, PeerKey b ) { return ReliabilityScore( a ) > ReliabilityScore( b ); } );
```

- Deliberately NOT inside `GetRouteKeys`/`GetRoute` — `GetRoute`'s first-entry semantics are consumed elsewhere (its attribution role disappears with Pattern 2, but other order-sensitive behavior stays) [CITED: milestone ARCHITECTURE §4.2].
- `MoveRoutePeerToFront` stays (:1094-1120) — now consistent with credit (the promoted peer is the actual server).
- **Advisory-only composition:** the skip gates (`IsOnBlackList` :265, `HasRecentCIDFailure` :271) run AFTER the sort on the sorted order — ordering changes which peer gets the budget first; it never adds skips and never vetoes the blacklist's retry release. The unfetchability guard (SC#4): a sole-route CID whose only peer is blacklisted+suppressed → loop skips → `ALL_ROUTES_EXHAUSTED`-style terminal → the CID-suppression (4 s) and the backoff expire → the failed-root ladder (5 s base) reschedules → the fetch eventually proceeds once backoff releases. Regression test pins this end-state with all three layers active.
- **Timing invariants to pin as regression tests** (values verified verbatim): `CID_FAILURE_SUPPRESSION{4}` [VERIFIED: graphsync_dagsyncer.hpp:206] < `FAILED_ROOT_RETRY_BASE_DELAY{5}` [VERIFIED: crdt_datastore.hpp:728]; `kTotalFetchTimeout = 20s` [VERIFIED: graphsync_dagsyncer.cpp:26-29] < `kInProgressRequestTimeout = 120s` (:23-25); `RS_TIMEOUT` excluded from connection-blacklisting [VERIFIED: `IsConnectionFailureStatus` :1187-1203 — "RS_TIMEOUT is deliberately excluded"].
- Tie-break/jitter (P10 herd): `stable_sort` + per-CID move-to-front stickiness is the accepted decorrelator; no probabilistic selection this phase [CITED: milestone FEATURES D-2 defer].

### Pattern 5: Job-level observability (OBS-01/OBS-02)

All in `CrdtDatastore` except the dagsyncer's error codes (tier map above):

- **Reason capture:** extend `MarkJobFailedLocked( const CID &cid, bool schedule_retry )` [VERIFIED: crdt_datastore.cpp:2169-2176 — currently `pending_jobs_[cid] = JobStatus::FAILED;` with the reason dropped] with a reason parameter; the three `HandleRootCIDBlock` call sites (:1192/:1200/:1211) pass the already-available failure `outcome::result` error (`root_job_result`/`links_result`/`fetch_result`). Store a `FailureRecord{error_code, first_failure_ms, last_failure_ms, attempts}` per CID under the existing `dagWorkerMutex_` (which already guards `pending_jobs_` [VERIFIED: crdt_datastore.hpp:715 + MarkJobFailed's lock at :2159-2167]).
- **Distinct terminal errors in `GraphsyncDAGSyncer::Error`** [VERIFIED: current enum at hpp:44-53 — `CID_NOT_FOUND, ROUTE_NOT_FOUND, PEER_BLACKLISTED, TIMED_OUT, DAGSYNCER_NOT_STARTED, GRAPHSYNC_IS_NULL, HOST_IS_NULL`]: add `ALL_ROUTES_EXHAUSTED` (routes existed; every candidate skipped/failed — the final return at :477-478 distinguishes "no route entry at all" from "routes existed but nobody served" via the per-fetch skip counters) and `IN_FLIGHT_BLOCKED` (D-02/D-03 fail-fast). New `OUTCOME_CPP_DEFINE_CATEGORY_3` cases + Doxygen.
- **Skip-reason counters (D-03):** per-fetch (and session-aggregate monotonic) counts for no-route / skipped-blacklist / skipped-cid-suppression / in-flight-blocked / budget-exhausted — incremented at the existing decision points in the getNode loop; surfaced through the health snapshot and the WARN rollup. In-flight-blocked failures never connection-blacklist any peer (they return before any dial bookkeeping).
- **Give-up terminal state:** `ScheduleFailedRootRetryLocked`'s give-up branch [VERIFIED: crdt_datastore.cpp:2178-2196 — `entry.attempts > MAX_FAILED_ROOT_RETRIES` → erase + log-only warn] sets an explicit terminal state (`JobStatus::GIVEN_UP` enum value or an equivalent terminal record + monotonic give-up counter) so "still retrying" vs "given up, waiting for rebroadcast" are distinguishable (`MAX_FAILED_ROOT_RETRIES = 8` [VERIFIED: crdt_datastore.hpp:730]).
- **`GetSyncHealth()` aggregate snapshot:** pending/active/failed/retrying/given-up counts + the monotonic skip-reason counters + per-peer stats (dial attempts/failures, blocks-served) — a pure snapshot read under `dagWorkerMutex_`/`peer_stats_mutex_`. **Never** route health reads through `IsOnBlackList` (const-but-mutating on expiry — the P13 observer effect [VERIFIED: :986-1044, the expiry branch writes `entry.timestamp`/`backoff_attempts`]); read blacklist state through a NEW pure snapshot accessor (see Code Examples) computed without mutation.
- **Periodic WARN rollup:** the DAG worker loop runs every `threadSleepTimeInMilliseconds_ = 500ms` [VERIFIED: crdt_datastore.hpp:660]; a WARN-level rollup emitted on a steady-clock cadence (e.g. 60 s, read via the injected clock) summarizing sync health + per-peer counters (OBS-01's session visibility). The rollup pass doubles as the stats/eviction sweep cadence (D-06).
- **Scope guards:** stays at `CrdtDatastore`/`GraphsyncDAGSyncer` accessors — no gRPC/GlobalDB exposure beyond the one test-facing `GetDagSyncer()`; do not instrument `SeedNextExternalRoot` beyond what `HandleRootCIDBlock` already reports [CITED: CONTEXT.md / milestone research].

### Anti-Patterns to Avoid

- **Sorting inside `GetRouteKeys`/`GetRoute`** — shared first-entry semantics; sort only the local copy in `getNode`.
- **Extending `BlacklistEntry` with cumulative counters** — reset semantics fight; new table with own mutex.
- **Optimistic arm-at-call without the pre-check** — overwrites the zombie entry and breaks SC#1's late-delivery credit on reject-restore races; the pre-check makes arming deterministic.
- **Tearing down the attribution entry on budget expiry / fail-fast abort** — the request is still live in the vendored layer; SC#1 requires the late delivery to still credit.
- **Reading health state through `IsOnBlackList`** — mutates on expiry (P13); pure snapshots only.
- **Announcement-driven stats** — routes are discovery, not serving capability (P4); `AddRoute` must never touch the stats table.
- **Wall-clock or sleep-aligned assertions in new tests** — `ManualClock` + state/counter assertions; the suite's `assertWaitForCondition` (10 ms poll) remains the only real-time waiting, bounded by generous timeouts [VERIFIED: test/testutil/wait_condition.hpp:76-102].
- **Erasing routes on failure** — the canonical past unfetchable-CID bug; `BlackListPeer` keeps routes [VERIFIED: :1061-1068 comment "Routes are kept"].

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Graphsync request-state simulation | A threading harness with real dials per scenario | `FakeGraphsync` implementing the 4-virtual interface | A 10s→30min ladder and deterministic zombie late-delivery cannot be expressed with real dials; the interface exists |
| Time control in tests | Sleeps aligned to production constants | `ManualClock` injected via the trailing ctor parameter | Wall-aligned tests are the flakiest class in this suite (P14); the seam is one defaulted parameter |
| Fleet node assembly | Hand-built host/io/scheduler/graphsync stacks per test | The `globaldb_erase_test.cpp` `makeNode` recipe verbatim + `stopGlobalDBNode` teardown | The recipe already encodes the scheduler-on-host-io lesson and the address-advertisement lesson; hand-rolled variants re-learn them [VERIFIED: globaldb_erase_test.cpp:140-236] |
| Blacklist backoff compression in tests | Manual set/reset of `SetBlacklistBackoffTimeoutForTest` | RAII guard (ctor save+set, dtor restore) | An assertion failure between set and reset leaks a flat 100 ms backoff into every later test in the process (P14) [VERIFIED: the manual pair at multi_node_finality_fault_test.cpp:1626/1631] |
| Wait-for-condition loops | Ad-hoc sleep loops | `sgns::test::assertWaitForCondition` / `ASSERT_WAIT_FOR_CONDITION` | House style; 10 ms interval, fatal assertion at the caller's source location |
| Multi-block/multi-root attribution heuristics | Correlation tables keyed on message shape | The per-CID map + the vendored single-in-flight guard | Correlation is a guess; the guard makes the per-CID map exact for this deployment's request pattern |

**Key insight:** every deceptively-simple piece here (fleet teardown order, scheduler threading, backoff compression, port assignment) already has an in-repo, incident-tested pattern — the phase's risk concentrates in the attribution state machine, not in infrastructure.

## Common Pitfalls

### Pitfall 1: The rejected request looks like success at the call site
**What goes wrong:** `makeRequest` returns a valid `Subscription` for REJECTED requests (no error) — the rejection is delivered asynchronously as `RS_REJECTED_LOCALLY` via the progress callback [VERIFIED: graphsync_impl.cpp:101-133; local_requests.cpp:72-100]. `RequestNode` therefore "succeeds" and the wait loop would poll a stale/zombie IN_PROGRESS state until budget expiry — the P9 innocent-peer blame.
**How to avoid:** the pre-check (`getRequestState == IN_PROGRESS` before `RequestNode`) + the wait loop's `GetRequestStatus(cid) == RS_REJECTED_LOCALLY` check (covers `canSendRequest` rejections too, which leave no tracked entry and notify the same way [VERIFIED: network.cpp:74-99]). The `canSendRequest`-rejection case currently lands in the "Request state not found" branch (:313-345) which blacklists the peer — the D-01 rule requires that branch to distinguish "rejected" (no blame) from "completed-and-cleaned" (cache check first, which it already does).
**Warning signs:** `Request state not found for CID` + blacklisting for a peer that was never dialed; `makeRequest: already in progress` traces.

### Pitfall 2: The zombie window outlives every SuperGenius-side signal
**What goes wrong:** subscription destruction does NOT remove `tracked_requests_` entries (`cancelLocalRequest` only cancels at the network layer [VERIFIED: graphsync_impl.cpp:459-462]); entries die only in the 120 s cleanup sweep (stalled=180 s / too-long=360 s) [VERIFIED: :464-521 + graphsync_impl.hpp:112/115]. So the fail-fast abort leaves the guard armed for minutes.
**How to avoid:** accept it — D-02 explicitly counts re-rejections at ladder cadence instead of shrinking the window (a vendored change is out of scope). The attribution entry deliberately outlives the abort too (SC#1). The retry ladder's 5 s→60 s cadence keeps re-issue pressure bounded.
**Warning signs:** in-flight-blocked counter climbing for >3 min on one CID.

### Pitfall 3: Credit race — block arrives before the wait loop observes anything
**What goes wrong:** `BlockReceivedCallback` fires on the io thread before the 100 ms polling loop observes COMPLETED; today `routing_[cid]` is still in arrival order at that moment (the miscredit mechanism).
**How to avoid:** the attribution map is armed BEFORE `RequestNode` is even called (the pre-check path), so the map is authoritative at delivery time regardless of the loop's observation timing. The map lookup replaces the `GetRoute` guess entirely — no ordering-dependent credit remains.
**Warning signs:** credit assertions failing only under load/timing (the failover unit test with the fake is deterministic by construction).

### Pitfall 4: Test-only state leaks across the process
**What goes wrong:** `SetBlacklistBackoffTimeoutForTest` is a process-global static atomic [VERIFIED: hpp:246, cpp:59-61/981-984]; today's usage is a manual set(100)/set(0) pair [VERIFIED: multi_node_finality_fault_test.cpp:1626/1631] — an assertion failure between them leaks a flat backoff into every later test.
**How to avoid:** RAII guard (`BlacklistBackoffGuard`: ctor stores current + sets override; dtor restores) in the test tree, used by EVERY test that touches the override, including new ones. Land it in the same change that first touches `graphsync_dagsyncer` (roadmap constraint). Optionally retrofit the finality-fault test's manual pair.
**Warning signs:** later tests in a binary passing/failing depending on an earlier test's failure.

### Pitfall 5: Multi-node fixture regressions (D-09's encoded lessons)
**What goes wrong:** (a) wildcard-only listeners yield no addresses → pubsub broadcasts silently drop ("No addresses found"); (b) two dials inside the same gossip heartbeat collide on the shared source tuple; (c) graphsync scheduler on a private io_context races yamux's WriteQueue; (d) wrong teardown order crashes on late stream completions.
**How to avoid:** copy the recipe verbatim — `Start(0, {}, "0.0.0.0", {"127.0.0.1"})`, ONE-direction `connectNodes` via `AddPeers({other->GetInterfaceAddress()})` + `connectedness()` 10 s wait, scheduler built on `pubsub->GetAsioContext()`, teardown via `stopGlobalDBNode(db, pubsub)` (drain `db->ShutdownNow()` BEFORE `pubsub->Stop()`, keep the io_context alive through both, then `db.reset()`) [VERIFIED: globaldb_erase_test.cpp:140-236; test/testutil/globaldb_node_shutdown.hpp:13-37].
**Warning signs:** pubsub messages never arriving; intermittent WriteQueue assertions; teardown crashes only under load.

### Pitfall 6: Real-time costs hiding in "deterministic" tests
**What goes wrong:** the zombie test needs ONE real 20 s budget expiry (the first getNode arms the request, then must abandon via the real `kTotalFetchTimeout`); the sole-route guard test needs the real 4 s `CID_FAILURE_SUPPRESSION` to expire. Both are wall-clock waits the fakes cannot compress (file-local constants).
**How to avoid:** accept and document them (~20-25 s for the zombie test, ~5 s for the guard test — well within the 600 s CTest timeout [VERIFIED: cmake/functions.cmake:22]); sequence them last within their suite; do NOT add production overrides for these constants (test-speed-only production changes fail the minimal-diff discipline).
**Warning signs:** test suites ballooning past minutes; temptation to add `kTotalFetchTimeoutForTest`.

### Pitfall 7: Encoding corruption on Windows edits
**What goes wrong:** PowerShell 5.1 string round-trips (`Get-Content -Raw` + `-replace` + `WriteAllText`) corrupt every non-ASCII byte in UTF-8 sources.
**How to avoid:** all source edits through the editor file tools (replace-string-in-file etc.); if programmatic writing is ever unavoidable, `[IO.File]::WriteAllText(path, content, [Text.UTF8Encoding]::new($false))` with content never round-tripped through a PS string variable. Git `core.autocrlf=true` normalizes C++ line endings on commit [VERIFIED: this session].
**Warning signs:** diff noise showing whole-file rewrites; mojibake in log strings.

## Code Examples

Verified shapes the planner can lift into task actions:

### FakeGraphsync skeleton (new test asset)
```cpp
// Source: derived from verified interface (thirdparty/.../graphsync.hpp:78-118)
class FakeGraphsync : public sgns::ipfs_lite::ipfs::graphsync::Graphsync
{
public:
    void start( std::shared_ptr<merkledag::MerkleDagService> service,
                Graphsync::BlockCallback                       callback ) override
    {
        block_cb_ = std::move( callback );   // tests call deliverBlock() through this
    }
    void stop() override {}

    Subscription makeRequest( const libp2p::peer::PeerId &peer,
                              boost::optional<std::vector<libp2p::multi::Multiaddress>> address,
                              const CID                                                &root_cid,
                              gsl::span<const uint8_t>                                  selector,
                              const std::vector<Extension>                             &extensions,
                              Graphsync::RequestProgressCallback                        callback ) override
    {
        request_log_.push_back( { peer, root_cid } );          // ordering assertions read this
        if ( reject_next_ ) { callback( RS_REJECTED_LOCALLY, {} ); }   // sync notify == prod async
        else                { held_callbacks_[root_cid] = std::move( callback ); }
        return Subscription();                                  // default: nothing to cancel
    }

    IPFS::outcome::result<Graphsync::RequestState> getRequestState( const CID &root_cid ) const override
    {
        auto it = states_.find( root_cid );
        if ( it == states_.end() ) { return IPFS::outcome::failure( Error::REQUEST_NOT_FOUND ); }
        return it->second;
    }

    // --- test scripting surface ---
    void deliverBlock( const CID &cid, common::Buffer data ) { block_cb_( cid, std::move( data ) ); }
    void completeRequest( const CID &cid );   // set state COMPLETED (+ optional RS_FULL_CONTENT notify)
    void failRequest( const CID &cid, ResponseStatusCode code );  // FAILED + terminal notify
    // members: block_cb_, states_, held_callbacks_, request_log_, reject_next_
};
```

### RAII guard for the process-global backoff override (new test asset)
```cpp
// Source: derived from verified seam (graphsync_dagsyncer.hpp:193,246; usage :1626/1631)
class BlacklistBackoffGuard
{
public:
    explicit BlacklistBackoffGuard( uint64_t override_ms )
    {
        GraphsyncDAGSyncer::SetBlacklistBackoffTimeoutForTest( override_ms );
    }
    ~BlacklistBackoffGuard() { GraphsyncDAGSyncer::SetBlacklistBackoffTimeoutForTest( 0 ); }
    BlacklistBackoffGuard( const BlacklistBackoffGuard & )             = delete;
    BlacklistBackoffGuard &operator=( const BlacklistBackoffGuard & )  = delete;
};
```
(Store-and-restore variant if nested use ever arises; flat 0-restore matches the documented "0 restores production defaults" contract [VERIFIED: hpp:176-192 doc comment].)

### Pure blacklist snapshot (P13-safe health read)
```cpp
// Source: derived from verified entry + formula (hpp:55-70; cpp:940-984)
struct BlacklistSnapshot
{
    uint64_t failures         = 0;
    bool     ever_connected   = false;
    uint64_t backoff_attempts = 0;
    uint64_t backoff_timeout_ms = 0;   // computed, not stored: getBackoffTimeout( failures-1, ever_connected )
};
// const, NON-mutating (contrast IsOnBlackList :986-1044, which writes on expiry);
// computes remaining time from the entry timestamp without touching it.
```
The ladder-escalation test asserts `backoff_timeout_ms` follows `10000 * 2^(n-1)` capped at `1800000` for never-connected and `5000 * 2^(n-1)` capped at `30000` for ever-connected [VERIFIED: cpp:940-984] — arithmetic assertions, zero sleeps.

### Fleet node recipe (copy verbatim from globaldb_erase_test.cpp:196-215)
```cpp
// Source: [VERIFIED: SuperGenius/test/src/crdt/globaldb_erase_test.cpp:160-236]
node.pubsub = std::make_shared<sgns::ipfs_pubsub::GossipPubSub>( keyPair );
const auto startError = node.pubsub->Start( 0, {}, "0.0.0.0", { "127.0.0.1" } ).get();
auto io        = node.pubsub->GetAsioContext();
auto scheduler = std::make_shared<libp2p::basic::SchedulerImpl>(
    std::make_shared<libp2p::basic::AsioSchedulerBackend>( node.pubsub->GetAsioContext() ),
    libp2p::basic::Scheduler::Config{ std::chrono::milliseconds( 100 ) } );
auto graphsyncnetwork = std::make_shared<sgns::ipfs_lite::ipfs::graphsync::Network>(
    node.pubsub->GetHost(), scheduler );
auto generator = std::make_shared<sgns::ipfs_lite::ipfs::graphsync::RequestIdGenerator>();
auto globaldb_ret = sgns::crdt::GlobalDB::New( io, basePath + "/CommonKey", node.pubsub,
    sgns::crdt::CrdtOptions::DefaultOptions(), graphsyncnetwork, scheduler, generator );
// connect: ONE direction only (two dials in one heartbeat collide — documented lesson)
from.pubsub->AddPeers( { to.pubsub->GetInterfaceAddress() } );
// wait: ASSERT_WAIT_FOR_CONDITION( connectedness == CONNECTED, 10s, ... )
// teardown: sgns::test::stopGlobalDBNode( node.db, node.pubsub );
```

## Test Fleet

### Unit half (D-07) — `graphsync_dagsyncer_test` with FakeGraphsync + ManualClock
New binary via `addtest(graphsync_dagsyncer_test ...)` in `SuperGenius/test/src/graphsync/CMakeLists.txt` (topical home; that directory already carries `pubsub_graphsync_test` and its link closure) [VERIFIED: directory + CMakeLists this session]. Each test constructs: in-memory IpfsDatastore + `FakeGraphsync` + host from a `GossipPubSub( keyPair )` + `Start(0, {})` + `ManualClock`.

| Scenario | SC/REQ | Mechanics | Real-time cost |
|----------|--------|-----------|----------------|
| Failover credit | SC#2/ATTR-01 | Route [dead A, alive B]; fake fails A (`RS_CANNOT_CONNECT`+FAILED), delivers B's block via captured callback + COMPLETED; assert credit/stats on B, `ever_connected(A)==false`, ClearCIDFailure targeted B | none (scripted) |
| Ladder escalation | SC#2/ATTR-02 | `BlackListPeer`×N via public surface; assert pure snapshot `backoff_timeout_ms` series 10s→30min (never-connected), 5s→30s (ever-connected); assert no reset between failures | none |
| Zombie late-delivery | SC#1/VEND-01 | Route [A]; fake accepts A, stays IN_PROGRESS; first getNode runs to real 20 s budget (arm survives); second getNode returns `IN_FLIGHT_BLOCKED` immediately (counter+1); test then calls `fake.deliverBlock(cid, ...)`; assert credit lands on A | ~20 s |
| Unsolicited block | SC#1/VEND-02 | No armed entry; `fake.deliverBlock` for unrequested CID; assert block stored (GrabCIDBlock), no credit, no route mutation, no stats event | none |
| Stale-entry teardown | SC#3/VEND-02 | Arm → terminal status with matching generation → entry gone → later block = unsolicited; mismatched generation does NOT tear down | none |
| In-flight-blocked fail-fast | D-02/D-03 | Pre-check IN_PROGRESS → immediate `IN_FLIGHT_BLOCKED`, no peer blame (assert no blacklist/CID-failure entries for target peer), counter incremented | none |
| Ordering | SC#4/REL-02 | Stats: A=failures, B=serves; route [A,B]; assert fake's `request_log_` order = [B, A]; unknown peer (no entry) ranks between known-bad and proven-good | none |
| Announcement invariance | SC#3/REL-01 | `AddRoute(cid, peer, addr)` × N; assert stats table has NO entry for peer; existing entries unchanged | none |
| Stats decay/retention | SC#3/REL-01 | ManualClock advance; assert decayed score monotonic, idle-past-H entry reaped, decay target ~1%, success does not zero failures | none |
| Unfetchability guard | SC#4/REL-02 | Sole route, blacklisted (RAII-guarded flat 100 ms override) + CID-suppressed peer; assert CID fetched after backoff release (4 s real suppression expiry + ~5 s ladder) | ~5-6 s |
| RS_TIMEOUT exclusion | SC#4 | Fake fails with RS_TIMEOUT; assert peer NOT blacklisted (IsConnectionFailureStatus regression) | none |

### Fleet half (D-08/D-09) — real-swarm scenarios
New test file(s) following the `globaldb_erase_test.cpp` collection pattern (per-node base dirs under the binary's directory, `removeAllWithRetry`, soralog setup per suite) [VERIFIED: :83-107 + SetUpTestSuite]. Nodes: publisher/full-node + joiner + (optionally) a second live peer; the undialable provider is **fabricated** (D-08): `AddRoute(cid, fabricatedPeerId, fabricatedMultiaddress)` on the joiner — never dialable, deterministic, zero infrastructure.

| Scenario | SC/REQ | Assertions |
|----------|--------|------------|
| Failover credit (real swarm) | SC#2/ATTR-01 | Route list ordered [fabricated-dead, live]; joiner converges (head equality via existing erase-suite wait patterns); `GetDagSyncer()->GetBlacklistSnapshot(dead)` shows `ever_connected == false`; stats show blocks_served on the live peer only |
| Child routes to serving peer | SC#2/ATTR-03 | After a served parent, joiner's route entries for child CIDs lead with the serving peer (registry lookup); subtree fetch completes without dialing the fabricated peer |
| End-to-end convergence | SC#1..5 | Publisher writes; joiner converges through the reachable peer with bounded dials to the dead peer (dial count observable via stats snapshot) |

Test assertions need dagsyncer reachability: add `GlobalDB::GetDagSyncer()` returning `std::shared_ptr<GraphsyncDAGSyncer>` (mirrors the existing `GetCRDTDataStore()` at globaldb.hpp:390; `m_dagSyncer` is already the concrete type at :456-459 [VERIFIED]) — one small, precedent-matching production addition.

**Embraced side effect (D-09):** announcement PeerInfo carries both 127.0.0.1 and the LAN address → a route list may contain 127.0.0.1 → dialing it fails fast (immediate loopback rejection, not a timeout) → the failover loop moves on. This exercises failover for free; tests must not treat the 127.0.0.1 entry as a bug.

## Verification Commands

All commands verified executable on this host this session (workspace root `W:\gnus\GeniusNetwork`):

```powershell
# Build one test target (verified: relinked crdt_test.exe, EXIT=0, ~minutes)
cmake --build "W:\gnus\GeniusNetwork\SuperGenius\build\Windows\Debug" --target crdt_test --config Debug

# Build the new unit-test target (after its addtest registration)
cmake --build "W:\gnus\GeniusNetwork\SuperGenius\build\Windows\Debug" --target graphsync_dagsyncer_test --config Debug
cmake --build "W:\gnus\GeniusNetwork\SuperGenius\build\Windows\Debug" --target globaldb_integration_test --config Debug

# Run one test / one filter directly (verified: CrdtHeadsTest.TestHeadsAdd passed, 83 ms)
& "SuperGenius\build\Windows\Debug\test_bin\Debug\crdt_test.exe" --gtest_filter=CrdtHeadsTest.TestHeadsAdd
& "SuperGenius\build\Windows\Debug\test_bin\Debug\graphsync_dagsyncer_test.exe" --gtest_filter=GraphsyncDAGSyncerTest.*

# Or via CTest (registration verified: add_test NAME crdt_test -> test_bin/Debug/crdt_test.exe, TIMEOUT 600)
ctest --test-dir "SuperGenius\build\Windows\Debug" -C Debug -R crdt_test
ctest --test-dir "SuperGenius\build\Windows\Debug" -C Debug -R graphsync_dagsyncer_test --output-on-failure
```

- Binaries land in `SuperGenius\build\Windows\Debug\test_bin\Debug\` (multi-config generator appends the config dir) [VERIFIED: CTestTestfile.cmake + directory listing].
- `cmake`/`ctest` resolve to `C:\Strawberry\c\bin\cmake.exe`/`ctest.exe` on PATH; generator is `Visual Studio 17 2022`, CMake home `W:/gnus/GeniusNetwork/SuperGenius/build/Windows` (out-of-root driver — SuperGenius has no root CMakeLists) [VERIFIED: CMakeCache.txt].
- GTest registration is automatic: `addtest(name sources...)` links `gtest_main`/`gmock_main`, emits xunit XML to `build/.../xunit/`, sets TIMEOUT 600, copies `vulkan-1.dll` next to the exe on Windows [VERIFIED: cmake/functions.cmake:8-36].
- `<fails_when>` guidance: attribution/credit/ordering tests fail on assertion mismatch (deterministic with fakes); fleet tests fail on `ASSERT_WAIT_FOR_CONDITION` timeouts (25 s in the erase suite) — treat as wiring/recipe regressions, not timing flakes to re-run blindly.
- Full-suite regression before phase completion: `ctest --test-dir "SuperGenius\build\Windows\Debug" -C Debug -R "crdt_test|globaldb_integration_test|graphsync_dagsyncer_test" --output-on-failure`.

## Security Domain

> ASVS Level 1 (config: `security_enforcement: true`, `security_asvs_level: 1`, `security_block_on: "high"`). This phase touches network-adjacent state but adds no new attack surface: no new inputs parsed, no wire-format change, no new endpoints.

| ASVS Category | Applies | Standard Control |
|---------------|---------|------------------|
| V2 Authentication | no | No auth surfaces changed; peer identity comes from the existing libp2p PeerId plumbing |
| V3 Session Management | no | No session state introduced |
| V4 Access Control | no | No new exposed APIs (one test-facing accessor; no gRPC/GlobalDB exposure this milestone) |
| V5 Input Validation | yes (bounded) | Received blocks already pass `IPLDNodeImpl::createFromRawBytes` parse before any credit (:674-679); the attribution map is keyed by CID/PeerKey from internal state, never from unvalidated input. Do not add new parsing |
| V6 Cryptography | no | No crypto changes; PeerId/multihash handling unchanged |

| Pattern | STRIDE | Standard Mitigation |
|---------|--------|---------------------|
| Malicious peer serving blocks to farm reliability credit | Spoofing/Elevation | Credit only counts served blocks (evidence-based, D-04 decayed); ordering is advisory-only and never grants skip/veto authority — a farmed score cannot suppress other peers or bypass blacklist/suppression gates |
| Unsolicited-block flooding | DoS | Unsolicited path stores without credit and without route mutation — no amplification of attacker influence; existing LRU cache bounds storage (MAX_CACHE_SIZE 250, hpp:~315) |
| Fabricated-route poisoning (test pattern D-08 in production) | Tampering | Out of scope — routes from pubsub announcements are the existing discovery trust model, unchanged this phase |

## State of the Art

Not applicable — no external ecosystem adoption this phase (zero new dependencies; all patterns are in-repo). The one external-pattern reference (gossipsub decay/retention semantics) was verified in the milestone research and informs only the decay constants, which are ours to derive [CITED: milestone FEATURES research].

## Assumptions Log

| # | Claim | Section | Risk if Wrong |
|---|-------|---------|---------------|
| A1 | `ManualClock` via a trailing `std::function` ctor parameter is acceptable as "the production constructor change kept minimal" (D-07 discretion) | Pattern 1 | Low — alternative is a `SetClockForTest` seam; both are single-point changes; a reviewer may prefer the seam style |
| A2 | Idle horizon default 45 min (midpoint of D-05's 30–60 min) with decay target 1% | Pattern 3 | Low — constants are planner-refinable discretion; tests assert monotonicity/relationships, not the specific H |
| A3 | `GlobalDB::GetDagSyncer()` accessor is the intended test-assertion path (vs. direct dagsyncer construction in fleet tests) | Test Fleet | Low — direct construction is viable but duplicates the GlobalDB wiring; both satisfy the same SCs |
| A4 | The zombie unit test's one real ~20 s budget expiry is acceptable CI cost | Test Fleet / Pitfall 6 | Low — if CI complains, the fallback is documenting it as a manual/nightly case, not adding production test overrides |
| A5 | Stats-table v0 (raw counters + record sites + per-event logs) landing in the credit-change satisfies OBS-01's "same phase as the attribution fix", with the formatted rollup arriving with the observability task | Pattern 3 / OBS-01 | Low — the planner may merge the rollup into the credit change; the constraint is counters-with-fix, which both satisfy |
| A6 | `JobStatus::GIVEN_UP` enum value is preferred over a parallel terminal record (both are specified; planner picks) | Pattern 5 | Low — either shape satisfies SC#5's "explicit terminal state distinguishable from still-retrying" |
| A7 | Unit tests host via one `GossipPubSub` + `Start(0, {})` per fixture (no bare-host construction exists in-tree) | Pattern 1 | Low — heavier than a hypothetical bare host but matches every existing pattern; startup cost is ~per-fixture-constant |
| A8 | The TOCTOU micro-races (pre-check/flip; ~ms reject-notify latency) are acceptable as documented residual risks | Pattern 2 | Low — consequences bounded to one-block under-credit; both are documented in code comments per this research |

**If this table is empty of HIGH-risk assumptions:** correct — no load-bearing claim in this research is unverified; all A-items are planner-refinable discretion calls.

## Open Questions (RESOLVED)

1. **Rollup emission site and cadence constant** — worker loop (500 ms tick, steady-clock 60 s gate) vs. the rebroadcast thread. What we know: both threads exist and run periodically; the worker already owns the job accounting. Recommendation: worker loop, 60 s default, injected-clock read; planner finalizes.
   *(RESOLVED — plan 01-03, Task 2: worker loop; `kSyncHealthRollupInterval{60}` gates the existing 500 ms worker tick; the clock is read via `GraphsyncDAGSyncer::GetSteadyClockNow` (the injected clock), reached through a null-guarded `std::dynamic_pointer_cast<GraphsyncDAGSyncer>(dagSyncer_)` because `dagSyncer_` is the abstract `DAGSyncer` (crdt_datastore.hpp:657); `last_rollup_` initializes at construction, so the first rollup fires at construction + 60 s, never on the first tick.)*
2. **Whether `GetRoute`'s first-entry semantics have any remaining consumer after Pattern 2** — the attribution role disappears; `MoveRoutePeerToFront` + arrival-order consumers remain. What we know: `GetRoute` is called only from `BlockReceivedCallback:701` (replaced) and conceptually by nothing else [VERIFIED: grep, single call site]. Recommendation: leave `GetRoute` in place (dead after the change) or remove it in the same diff — planner decides per the refactor-first rule (removal is a separate behavior-preserving commit).
   *(RESOLVED — kept in place this phase, plans 01-02/01-03: `GetRoute`/`GetRouteKeys` bodies stay unchanged (plan 02 pins the first-entry getter bodies as unchanged); removal is deferred to a future behavior-preserving cleanup commit per the refactor-first rule, never mixed into the attribution diff.)*
3. **Fleet-test dails-to-dead-peer bound value** — SC says "bounded dial count"; the concrete bound (e.g. ≤2 within the test window at flat-override backoff) depends on the chosen override value. Recommendation: assert ≤ the ladder-expected count under the RAII-guarded override, and assert the snapshot's `backoff_attempts` grows rather than resetting (the SC#2 "escalates uninterrupted" real-swarm echo).
   *(RESOLVED — plan 01-04, Task 2: the bound is the ladder-expected count — the number of ladder releases inside the convergence window under the RAII-guarded flat 100 ms backoff override — documented as a source comment in `EndToEndConvergenceBoundedDials`; the test additionally asserts `backoff_attempts` grows rather than resets.)*

## Environment Availability

| Dependency | Required By | Available | Version | Fallback |
|------------|------------|-----------|---------|----------|
| Visual Studio 17 2022 (MSVC) | All builds | ✓ | 17 2022 (Community) | — |
| CMake + CTest | Build/test | ✓ | Strawberry-bundled cmake on PATH | — |
| thirdparty built statics (Debug) | Link | ✓ | built tree at `thirdparty/build/Windows/Debug` (boost 1.85 vc143 libs verified in CMakeCache) | — |
| Existing Debug build tree | Incremental builds | ✓ | `SuperGenius/build/Windows/Debug` (SuperGenius.sln, test_bin/Debug populated) | — |
| Vulkan runtime DLL | Test exe startup | ✓ | `vulkan-1.dll` present in test_bin/Debug; `addtest` copies it per target | — |
| GTest/GMock | All tests | ✓ | vendored GTest; `gtest_main` ran this session | — |

**Missing dependencies with no fallback:** none.
**Missing dependencies with fallback:** none.

## Sources

### Primary (HIGH confidence — direct source reads this session, 2026-12-11)
- `SuperGenius/src/crdt/graphsync_dagsyncer.hpp` — :37 (BlockCallback alias), :42 (RouteMapType), :44-53 (Error enum), :55-70 (BlacklistEntry), :68-71 (ctor), :176-193 (SetBlacklistBackoffTimeoutForTest doc + decl), :206 (CID_FAILURE_SUPPRESSION{4}), :214 (BlockReceivedCallback decl), :246 (override atomic), :286-297 (routing_/blacklist_/cid_failures_/request_status_ declarations)
- `SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp` — :19-29 (kInProgressRequestTimeout 120s / kTotalFetchTimeout 20s), :59-61 (override init), :122-166 (RequestNode — empty selector at :145, progress-callback lambda :137-142), :168-190 (AddRoute), :225-486 (getNode: :247 GetRouteKeys, :251 loop, :265/:271 skip gates, :280 RequestNode, :311 getRequestState poll, :350-382 COMPLETED, :383-405 FAILED, :406-464 IN_PROGRESS/budget, :477-478 terminal), :585-617 (StartSync — host null-check), :659-731 (BlockReceivedCallback — :693 AddCIDBlock, :701 GetRoute guess, :712 RecordSuccessfulConnection, :715 ClearCIDFailure, :721 child AddRoute), :917-940 (AddToBlackList), :940-984 (getBackoffTimeout two ladders), :981-984 (override setter), :986-1044 (IsOnBlackList mutating expiry), :1037-1052 (RecordSuccessfulConnection existing-entry-only), :1061-1068 (BlackListPeer routes-kept), :1076-1103 (GetRoute/GetRouteKeys), :1094-1120 (MoveRoutePeerToFront), :1130-1135 (GetCurrentTimestampMs system clock), :1140-1203 (CID-failure helpers + IsConnectionFailureStatus RS_TIMEOUT exclusion)
- `thirdparty/ipfs-lite-cpp/ipfs_lite/ipfs/graphsync/graphsync.hpp` — :48-100 (ResponseStatusCode incl. RS_REJECTED_LOCALLY=-6), :78-118 (Graphsync interface: RequestState enum, BlockCallback typedef, start/stop/getRequestState/makeRequest)
- `thirdparty/ipfs-lite-cpp/ipfs_lite/ipfs/graphsync/impl/graphsync_impl.cpp` — :93-146 (makeRequest — rejection at :101/:121-125 BEFORE tracked-entry write at :129; single-block responder for empty selector at :355-364), :149-198 (onResponse terminal handling), :223-273 (onBlock — :268 block_cb_ drop point), :459-462 (cancelLocalRequest — network-only), :464-521 (cleanupOldRequests sweep + RS_TIMEOUT notify), :523-535 (getRequestState)
- `thirdparty/ipfs-lite-cpp/ipfs_lite/ipfs/graphsync/impl/graphsync_impl.hpp` — :107 (tracked_requests_ map), :112 (kCleanupIntervalMs 120000), :115 (kRequestActivityTimeoutMs 180000)
- `thirdparty/ipfs-lite-cpp/ipfs_lite/ipfs/graphsync/impl/local_requests.cpp` — :29-68 (newRequest), :70-100 (newRejectedRequest + asyncNotifyRejectedRequests), :102-127 (onResponse/cancelAll RS_REJECTED_LOCALLY)
- `thirdparty/ipfs-lite-cpp/ipfs_lite/ipfs/graphsync/impl/network/network.cpp` — :74-99 (canSendRequest rejection causes)
- `thirdparty/libp2p/include/libp2p/protocol/common/subscription.hpp` — :33 (default ctor), :36 (ticket private)
- `SuperGenius/src/crdt/crdt_datastore.hpp` — :660 (500ms worker sleep), :663 (numberOfDagWorkers=1), :678 (dagWorkerMutex_), :715 (pending_jobs_), :724-739 (FAILED_ROOT_RETRY_BASE_DELAY{5}/MAX_DELAY{60}/MAX_FAILED_ROOT_RETRIES=8/failedRootRetries_/failedRootRetryCount_)
- `SuperGenius/src/crdt/impl/crdt_datastore.cpp` — :85-139 (worker priority ladder), :187-210 (SeedNextExternalRoot), :1186-1215 (HandleRootCIDBlock — MarkJobFailed at :1192/:1200/:1211), :2159-2176 (MarkJobFailed/Locked — reason dropped), :2178-2196 (retry ladder + give-up), :2340-2356 (GetJobStatus)
- `SuperGenius/src/crdt/globaldb/globaldb.cpp:346` (sole production GraphsyncDAGSyncer construction); `globaldb.hpp:390` (GetCRDTDataStore precedent), :456-459 (m_dagSyncer concrete type)
- `SuperGenius/src/crdt/globaldb/pubsub_broadcaster_ext.cpp` — :263 (IsOnBlackList announce gate), :641 (AddRoute announce — no stats path)
- `SuperGenius/src/crdt/dagsyncer.hpp` — DAGSyncer base interface (CustomDagSyncer independence)
- `SuperGenius/cmake/functions.cmake:8-60` (addtest: gtest_main link, xunit XML, add_test TIMEOUT 600, RUNTIME_OUTPUT test_bin, vulkan-1.dll copy, /INCREMENTAL:NO)
- `SuperGenius/test/src/crdt/CMakeLists.txt` (crdt_test/globaldb_integration_test wiring); `SuperGenius/test/src/graphsync/` + CMakeLists (pubsub_graphsync_test, whole-archive closure)
- `SuperGenius/test/src/crdt/globaldb_erase_test.cpp:60-236` (fleet recipe: Start(0, {}, "0.0.0.0", {"127.0.0.1"}), one-direction connectNodes, scheduler-on-host-io comment, makeNode, teardown); `crdt_erase_test.cpp:104-117` (direct GraphsyncDAGSyncer construction with nulls)
- `SuperGenius/test/testutil/globaldb_node_shutdown.hpp:13-37` (stopGlobalDBNode order); `wait_condition.hpp:76-102` (assertWaitForCondition, 10ms interval)
- `SuperGenius/test/src/blockchain/multi_node_finality_fault_test.cpp:1626/1631` (manual override pair — the RAII-guard target)
- Build/test verification (executed this session): CMakeCache generator read; CTestTestfile.cmake registration read; `crdt_test.exe --gtest_list_tests` + `--gtest_filter=CrdtHeadsTest.TestHeadsAdd` PASSED (83 ms); `cmake --build ... --target crdt_test --config Debug` EXIT=0 relinking `test_bin/Debug/crdt_test.exe`

### Secondary (MEDIUM confidence — canonical milestone research, cited not re-derived)
- `.planning/research/SUMMARY- / PITFALLS- / ARCHITECTURE- / FEATURES- / STACK-dagsync-reliability-2026-12-11.md` — evidence chain, P1–P16 pitfall catalog, component design, feature tiers, branch matrix (STACK's thirdparty-branch logistics superseded by the SuperGenius-only directive per CONTEXT.md)
- `.planning/workstreams/dagsync-reliability/REQUIREMENTS.md`, `ROADMAP.md`, `phases/01-implementation/01-CONTEXT.md` — requirements, success criteria, locked decisions D-01–D-09
- `SuperGenius/CLAUDE.md`, root `AGENTS.md`, `Coding Standards.md` — engineering constraints

### Tertiary (LOW confidence)
- None — no training-data-only claims are load-bearing in this research.

## Metadata

**Confidence breakdown:**
- Implementation patterns: HIGH — every integration point re-read at `file:line` in the working tree this session; the arm/pre-check design is derived from directly-verified vendored behavior (guard, rejection notify, single-block responder)
- Test fleet: HIGH — recipe copied from files read this session; build/test commands executed this session
- Constants (decay H, score smoothing, rollup cadence): MEDIUM — planner-refinable discretion items, explicitly logged as assumptions A1/A2/A5
- Build/CI environment: HIGH — verified by execution (build EXIT=0, test PASS)

**Research date:** 2026-12-11
**Valid until:** ~30 days (stable in-repo code; re-verify line anchors if `graphsync_dagsyncer.cpp`/`crdt_datastore.cpp` change before planning)
