# Phase 2: Testing & Integration Hardening - Pattern Map

**Mapped:** 2026-12-14
**Files analyzed:** 11 planned surfaces (4 test-file modifications, 1 production modification (Q4 decision), 4 carried CMake files + submodule pin, 1 gate deliverable, 1 evidence-artifact set)
**Analogs found:** 10 / 11 (the phase is verification of Phase 1's own deliverables — the strongest analogs are in-file, in the very fixtures the new tests extend)

**Analog verification (tracked-source gate):** every SuperGenius path named below was verified `git ls-files`-tracked in the `SuperGenius` submodule on branch `dev_prioritizeroute` @ `99dc6498f171d85ac4ad11d4bca7bb0fdcd4deb0` (this session). Paths are written workspace-relative (`SuperGenius/...`); the tracked-check ran inside the submodule. The three carry commits live on SuperGenius branch `dev_coldstorage_additions` (cherry-pick sources, verified via `git show` in 02-RESEARCH.md Q3).

**Phase shape note for the planner:** Phase 2 creates **no new production modules and no new test binaries**. Every test-layer deliverable extends an existing fixture in an existing registered target; the production diff (Q4 option (a)) is a bounded in-file time-source migration; the carry is a commit transplant. Pattern assignment is therefore dominated by *in-file* analogs — the planner's plans should quote these excerpts into the file-editing tasks directly.

## File Classification

| New/Modified File | Role | Data Flow | Closest Analog | Match Quality |
|-------------------|------|-----------|----------------|---------------|
| `SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp` (modify: new exact-count TEST_Fs; remove margin sleeps :1005/:1155) | test (unit-seam) | event-driven (fake scripting) | itself — `FailoverCreditLivePeerServed` (:499-573) + fixture cycle helpers | exact (in-file) |
| `SuperGenius/test/src/crdt/crdt_datastore_sync_health_test.cpp` (modify: job-level SyncHealth exact-count TEST_Fs; remove margin sleep :522) | test (job-level integration) | event-driven (job accounting) | itself — `FailureRecordRetainsReasonAndAttempts` / `GiveUpSetsTerminalStateAndCounter` / `InFlightBlockedSurfacesInJobAccounting` | exact (in-file) |
| `SuperGenius/test/src/crdt/globaldb_reliability_test.cpp` (modify: fleet exact-count scenario(s), `GE`→`==` tightening) | test (fleet integration) | pub-sub (real swarm) | itself — `FailoverCreditRealSwarm` staging (:424-555) + `NodeCollection` recipe (:150-278) | exact (in-file) |
| `SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp` (modify — Q4 option (a): 4 timestamp sites → `steady_now_`) | service (core dagsyncer) | request-response | itself — `RecordPeerServed`/`RecordPeerDialFailure`/`SweepStaleStats`/`GetSteadyClockNow` (`steady_now_` reads :1553/:1565/:1635/:1701) | exact (in-file) |
| `SuperGenius/build/OSX/CMakeLists.txt`, `SuperGenius/build/iOS/CMakeLists.txt`, `SuperGenius/example/mnn_chunkprocess/CMakeLists.txt`, `SuperGenius/src/processing/CMakeLists.txt`, `SGProcessingManager` pin → `dc8a994cb` (D-15 carry) | config (build wiring) | file-I/O | the 3 source commits on `dev_coldstorage_additions`: `866cb1e1c` → `7ac87cdad` → `6888b9ca1` (cherry-pick, not hand-edit) | exact (transplant) |
| Port-defense gate (D-19) — plan verification step (recommended) or committed script | test-infra gate | batch (static source sweep) | plan-step: 02-RESEARCH.md Q5 regex + Pattern 1 capture; committed shape: `SuperGenius/scripts/pre-commit-lint.sh` | role-match |
| Phase-dir evidence artifacts (`evidence/ci-<runid>-jobs.json`, `evidence/ci-<runid>-scoped-suites.log`, `evidence/baseline-f29102810-<test>.log`, `evidence/port-gate-sweep.txt`) | evidence/doc | batch (capture) | `phases/01-implementation/01-VERIFICATION.md` inline-evidence style + 02-RESEARCH.md Patterns 1-2 commands | role-match (doc) |
| Flaky-class sweep edits (scoped test files, D-17) | test hardening | event-driven | `BlacklistBackoffGuard` usage idiom (`graphsync_dagsyncer_test.cpp:1003-1009`); pre-existing RAII guard `multi_node_finality_fault_test.cpp:1622-1632` | exact (in-file) |

Contingency: **no new test binary is planned.** If the planner does introduce a new test source file (not currently in scope), the registration analog is `SuperGenius/test/src/graphsync/CMakeLists.txt` — `addtest(<name> <sources>)` + `target_link_libraries(<name> genius_node_test p2p::p2p_logger logger)` + the per-platform whole-archive link block (MSVC `/WHLEARCHIVE:$<TARGET_FILE:genius_node_test>`, Apple `-force_load`, else `-Wl,--whole-archive`).

## Pattern Assignments

### `SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp` (test, event-driven — D-16 unit layer + D-17 sleep removal)

**Analog:** itself. The new exact-count ground-truth tests are new `TEST_F( GraphsyncDAGSyncerTest, ... )` bodies in the existing 24-test fixture — no fixture, seam, or registration change.

**File-header discipline** (lines 1-24): every test file opens with a `@file/@brief` block stating the fixture recipe and its determinism contract. New tests extend the file's brief; the planner should update the header's test-class inventory comment if the file gains a new scenario class.

**Seam construction — the fixture `SetUp`** (lines ~196-220): pubsub host + in-memory store + fake + injected clock, then `StartSync`:

```cpp
pubsub_ = std::make_shared<sgns::ipfs_pubsub::GossipPubSub>();
auto start_future = pubsub_->Start( 0, {} );   // OS-assigned port (D-09/D-19)
std::chrono::milliseconds startup_duration( 0 );
ASSERT_WAIT_FOR_CONDITION(
    [&start_future]()
    {
        return start_future.wait_for( std::chrono::milliseconds( 0 ) )
            == std::future_status::ready;
    },
    std::chrono::milliseconds( 10000 ),
    "GossipPubSub host startup failed",
    &startup_duration );
ASSERT_TRUE( !start_future.get() ) << "GossipPubSub Start returned an error";

datastore_       = std::make_shared<ipfs_lite::ipfs::InMemoryDatastore>();
fake_graphsync_  = std::make_shared<FakeGraphsync>();
dag_syncer_      = std::make_shared<GraphsyncDAGSyncer>(
    datastore_, fake_graphsync_, pubsub_->GetHost(), clock_.toFn() );   // ManualClock injection
ASSERT_TRUE( dag_syncer_->StartSync() )
    << "StartSync must succeed with the fake graphsync and the real host";
```

**Include-order discipline** (lines 26-61 — binding on every edit): `<chrono>` + `<gtest/gtest.h>` first, then the Boost.Asio guard comment, then `#include <boost/asio/io_context.hpp>` BEFORE anything that pulls `<windows.h>` (`testutil/wait_condition.hpp` → `color_support.hpp`) — WinSock.h v1 vs v2 breaks the build otherwise. Copy this block verbatim into any new test file.

**Core exact-count pattern** — `FailoverCreditLivePeerServed` (lines 499-573), the D-16 template. The scenario drives N dials/M serves via the fake and asserts `==` on the pure snapshots:

```cpp
// ... staging: two fabricated routes, getNode on a ThreadJoinGuard'd worker
ASSERT_EQ( fake_graphsync_->requestLog().front().first.toBase58(), dead_peer_id.toBase58() );
fake_graphsync_->failRequest( cid, FakeGraphsync::ResponseStatusCode::RS_CANNOT_CONNECT );
// ... failover reaches live peer; deliver + complete; wait for getNode done ...
const auto request_log = fake_graphsync_->requestLog();
ASSERT_EQ( request_log.size(), 2 );
EXPECT_EQ( request_log.front().first.toBase58(), dead_peer_id.toBase58() );
EXPECT_EQ( request_log.back().first.toBase58(), live_peer_id.toBase58() );

const auto stats = dag_syncer_->GetPeerStatsSnapshot();
// The registry assigns keys in AddRoute order: dead peer key 0, live
// peer key 1 (peer_stats_ is keyed by the same registry PeerKey).
const auto &dead_stats = stats.at( 0 );
const auto &live_stats = stats.at( 1 );
EXPECT_GE( dead_stats.dial_failures, 1 );
EXPECT_EQ( dead_stats.blocks_served, 0 );
EXPECT_EQ( live_stats.dial_attempts, 1 );
EXPECT_EQ( live_stats.blocks_served, 1 );

// The exact miscredit the old route-guess produced is now
// impossible: the dead peer never gains ever_connected.
const auto dead_snapshot = dag_syncer_->GetBlacklistSnapshot( dead_peer_id );
EXPECT_GE( dead_snapshot.failures, 1 );
EXPECT_FALSE( dead_snapshot.ever_connected );
```

Ground-truth mechanics the planner derives N/M/K from (verified in `fake_graphsync.hpp` faithfulness notes): each `getNode` iteration reaching a peer appends exactly one `requestLog` entry, one `dial_attempts`, and on `RS_CANNOT_CONNECT` one `dial_failures` + one blacklist `failures` bump; each `deliverBlock` on an armed request is exactly one `blocks_served` credit; each `getNode` on a zero-route CID returns `ROUTE_NOT_FOUND` and bumps `skip_no_route` exactly once. The fake keeps **no** one-in-flight guard — ground truth stays in the code under test. Per-CID counting via `countRequestsFor( cid )` (lines ~278-288), never global log size in multi-part scenarios.

**Assertion conventions** (binding): `ASSERT_` for staging preconditions (a failed precondition makes later counts meaningless), `EXPECT_EQ` with a `<<` rationale message for every counter assertion, snapshots read via `GetPeerStatsSnapshot()` / `GetBlacklistSnapshot()` / `GetSkipCounters()` (pure reads — never call `IsOnBlackList` in assertions, it mutates on expiry).

**Margin-sleep sites to remove under Q4 option (a)** — :1005 (`LadderEscalationEverConnected`) and :1155 (`ZombieLateDeliveryCreditsArmingPeer`). Both have the same shape and an in-file comment that already documents the mechanism the migration deletes (quote these comments into the removal task, then delete them with the sleep):

```cpp
// graphsync_dagsyncer_test.cpp:1003-1009 (LadderEscalationEverConnected)
{
    BlacklistBackoffGuard backoff_guard( 100 );
    dag_syncer_->AddToBlackList( peer );
    ASSERT_TRUE( waitUntil( [&]() { return !dag_syncer_->IsOnBlackList( peer ); },
                            std::chrono::milliseconds( 5000 ) ) );
    std::this_thread::sleep_for( std::chrono::milliseconds( 150 ) );
```

```cpp
// graphsync_dagsyncer_test.cpp:1153-1155 (ZombieLateDeliveryCreditsArmingPeer)
// Past the expiry-bump the passing poll just wrote.
std::this_thread::sleep_for( std::chrono::milliseconds( 150 ) );
```

After the clock migration, the replacement pattern is `clock_.advance(...)` past the flat override window plus a `waitUntil` on the observable state — the `RollupEmitsOnCadence` idiom (see Shared Patterns). **Hard ordering (RESEARCH Pitfall 6): never remove the sleeps without the 4-site migration landing first, in its own commit.** Under Q4 option (b) (documented residue), these sites stay and the file-header determinism note gains the accepted-residue sentence.

---

### `SuperGenius/test/src/crdt/crdt_datastore_sync_health_test.cpp` (test, event-driven — D-16 job layer + D-17 sleep removal)

**Analog:** itself. The job-level exact-count tests are new `TEST_F( CrdtDatastoreSyncHealthTest, ... )` bodies in the existing 7-test fixture.

**Job-level assertion pattern** — `FailureRecordRetainsReasonAndAttempts` (lines ~330-400). The public announcement chain drives the datastore; `SyncHealth` is read through `ASSERT_WAIT_FOR_CONDITION` with per-call snapshot reads, then asserted field-by-field:

```cpp
announceRootCID( cid );
std::chrono::milliseconds waited( 0 );
ASSERT_WAIT_FOR_CONDITION(
    [&]()
    {
        const auto                health = crdt_datastore_->GetSyncHealth();
        const auto                it     = health.failure_records.find( cid );
        return it != health.failure_records.end() && it->second.attempts >= 1;
    },
    std::chrono::milliseconds( 10000 ),
    "first failure record never landed",
    &waited );

{
    const auto health = crdt_datastore_->GetSyncHealth();
    const auto &record = health.failure_records.at( cid );
    EXPECT_TRUE( record.error ) << "the record must carry a concrete reason";
    EXPECT_EQ( record.error.message(),
               std::string( "All routes to the CID were exhausted (every candidate was skipped or failed)" ) )
        << "the retained reason is the ALL_ROUTES_EXHAUSTED category string";
    EXPECT_EQ( record.attempts, 1 );
    EXPECT_NE( record.first_failure, std::chrono::steady_clock::time_point{} )
        << "first_failure must be a valid timestamp";
}
```

**Ladder fast-forward pattern** — `GiveUpSetsTerminalStateAndCounter` (lines ~402-460). The 5 s×8 real ladder is compressed via the sanctioned `ScheduleFailedRootRetryForTest` seam; terminal states and counters asserted `==`:

```cpp
// Nine ladder attempts: the 9th exceeds MAX_FAILED_ROOT_RETRIES.
for ( int attempt = 0; attempt < 9; ++attempt )
{
    CrdtDatastore::ScheduleFailedRootRetryForTest( *crdt_datastore_, cid );
}

auto status = crdt_datastore_->GetJobStatus( cid );
ASSERT_TRUE( status.has_value() ) << "the given-up terminal must read as a job status";
EXPECT_EQ( status.value(), CrdtDatastore::JobStatus::GIVEN_UP );
EXPECT_NE( status.value(), CrdtDatastore::JobStatus::FAILED )
    << "given-up must be distinguishable from still-retrying FAILED";

{
    const auto health = crdt_datastore_->GetSyncHealth();
    EXPECT_EQ( health.given_up, 1 );
    EXPECT_EQ( health.given_up_total, 1 );
}
```

**Skip-counter `==` pattern** — `InFlightBlockedSurfacesInJobAccounting` (lines ~560-600): script the fake's one-in-flight state (`fake_graphsync_->setRequestState( cid, ...RequestState::IN_PROGRESS )`), announce, then:

```cpp
const auto health = crdt_datastore_->GetSyncHealth();
ASSERT_EQ( health.failure_records.count( cid ), 1 );
EXPECT_EQ( health.failure_records.at( cid ).error.message(),
           std::string( "A request for this CID is already in flight (the peer was not tried)" ) )
    << "the reason capture records the in-flight-blocked failure";
// The dagsyncer counter surfaces in the aggregate health snapshot.
EXPECT_EQ( health.skip_counters.in_flight_blocked, 1 );

// D-03: accounting, never blame - the never-dialed peer has NO blacklist entry.
const auto snapshot = dag_syncer_->GetBlacklistSnapshot( peer );
EXPECT_EQ( snapshot.failures, 0 );
EXPECT_FALSE( snapshot.ever_connected );
```

**Zero-baseline pattern** — `GetSyncHealthPureSnapshot`'s first block (lines ~495-510): a fresh fixture asserts every `SyncHealth` field to zero/empty before any scenario runs — the exact-count ground-truth tests should open with this same all-fields-`==` shape.

**Margin-sleep site to remove under Q4 option (a)** — :522 (`GetSyncHealthPureSnapshot`), same class as the graphsync pair, same removal rules:

```cpp
BlacklistBackoffGuard backoff_guard( 100 );
dag_syncer_->AddToBlackList( peer );
ASSERT_TRUE( waitUntil( [&]() { return !dag_syncer_->IsOnBlackList( peer ); },
                        std::chrono::milliseconds( 5000 ) ) )
    << "blacklist entry never expired under the flat test backoff";
// Past the expiry-bump the passing poll just wrote.
std::this_thread::sleep_for( std::chrono::milliseconds( 150 ) );
```

**Fixture wiring** (lines ~180-330): real rocksdb per-test at `databasePath_ = "supergenius_crdt_sync_health_test"` (removeAllWithRetry in SetUp, `db_ = nullptr` last in TearDown), `CRDTMirrorBroadcaster` pair (`sender_->SetMirrorCounterPart( broadcaster_ )`) for `announceRootCID`, `CrdtDatastore::New(...)` + `Start()`, and the documented teardown order: `crdt_datastore_->Close()` → `dag_syncer_->Stop()` → reset fake/sender/broadcaster → `pubsub_->Stop()`. The include-order discipline and the anonymous-namespace helpers (`waitUntil`, `makePeerId`, `makeAddresses`, `ThreadJoinGuard`) are duplicated verbatim from the graphsync suite — new edits keep both copies in sync.

---

### `SuperGenius/test/src/crdt/globaldb_reliability_test.cpp` (test, pub-sub — D-16 fleet layer)

**Analog:** itself. Fleet exact-count scenarios either tighten the `GE` assertions in `FailoverCreditRealSwarm` or add a new `TEST_F( GlobaldbReliabilityTest, ... )` reusing `NodeCollection`.

**Deterministic staging pattern** — `FailoverCreditRealSwarm` (lines ~424-500). The order is load-bearing (seed-offline → dead-route-FIRST → one-direction connect → mesh wait → explicit broadcast):

```cpp
auto nodes = std::make_unique<GlobaldbReliabilityTest::NodeCollection>();
nodes->addNode( "globaldb_reliability_failover_publisher" );
nodes->addNode( "globaldb_reliability_failover_joiner" );
// ... topics; publisher seeds while joiner is offline:
const auto entry = GlobaldbReliabilityTest::SeedEntryOn(
    publisher, "/reliability/failover", "FAILOVER_VALUE", { GlobaldbReliabilityTest::kTopic } );
ASSERT_TRUE( GlobaldbReliabilityTest::headListContains( publisher, entry.cid ) );

auto       joinerSyncer = joiner.GetDagSyncer();
const auto deadPeer     = makePeerId( 0xA7 );

// D-08: the fabricated dead route goes in FIRST, while the joiner is
// still offline - the live announcement below can only append AFTER it,
// so the route list is ordered [fabricated-dead, live].
joinerSyncer->AddRoute( entry.cid, deadPeer, { makeUnroutableAddress() } );

// Precondition: the fabricated entry is the joiner's only route so far.
const auto orderBefore = sgns::crdt::GraphsyncDAGSyncerTest::RouteOrderFor( *joinerSyncer, entry.cid );
ASSERT_EQ( orderBefore.size(), 1U );
ASSERT_EQ( orderBefore.front(), deadPeer );

// One-direction dial (publisher dials joiner), then wait for the pubsub
// mesh so the topic subscription is mutual before anything broadcasts.
nodes->connectNodes( 0, 1 );
ASSERT_WAIT_FOR_CONDITION( /* mesh subscription >= 1 */ ... );

// Explicit head broadcast: the announcement carries the publisher's
// PeerInfo, so the LIVE route is appended after the fabricated one.
EXPECT_OUTCOME_TRUE_1( publisher.GetCRDTDataStore()->BroadcastHeadsForTopics( { ...kTopic } ) );
```

**Fleet assertion pattern** (lines ~525-555) — the exact sites D-16 tightens from `GE` to `==` (per Q6's exactness analysis: defensible `==` only where the three variability levers — mesh-join redelivery, rebroadcast backstop, ladder retry — are controlled by construction):

```cpp
// The live publisher served the block (ATTR-01 credit lands on the peer
// whose request was answered, never on the route-list first entry).
const auto liveStats = stats.find( *liveKey );
ASSERT_TRUE( liveStats != stats.end() );
EXPECT_GE( liveStats->second.blocks_served, 1U );

// The fabricated peer was genuinely tried first (the bounded-dials
// baseline for the fleet: one dial, then failover) - and it accumulated
// no serve credit.
const auto deadStats = stats.find( *deadKey );
ASSERT_TRUE( deadStats != stats.end() );
EXPECT_GE( deadStats->second.dial_attempts, 1U );
EXPECT_EQ( deadStats->second.blocks_served, 0U );

// ...and no connection credit anywhere: the blacklist snapshot shows the
// fabricated peer never connected (ATTR-02), only failed.
const auto deadBlacklist = joinerSyncer->GetBlacklistSnapshot( deadPeer );
EXPECT_FALSE( deadBlacklist.ever_connected );
EXPECT_GE( deadBlacklist.failures, 1U );
```

**Fleet node recipe** — `NodeCollection::makeNode` (lines ~205-278): `Start( 0, {}, "0.0.0.0", { "127.0.0.1" } )` (OS-assigned port + advertised loopback — D-09), scheduler-on-host-io-context (the yamux WriteQueue race comment), `GlobalDB::New`, `db->Start()`, and `sgns::test::stopGlobalDBNode` in the destructor. `connectNodes` (lines ~180-202) dials ONE direction only (the two-dials-collide lesson). **Never re-derive node assembly — reuse the collection.** Fleet waits use `ASSERT_WAIT_FOR_CONDITION` with `WAIT_TIMEOUT` (25 s, line ~74) — zero raw `sleep_for` exists in this file; keep it that way.

**Read-access bridge** — the file-local `class GraphsyncDAGSyncerTest` (lines ~119-165) reuses the production header's friend declaration for `RouteOrderFor`/`KeyOfPeer`, plus the `dialAttemptsOf`/`blocksServedOf` helpers (lines ~385-412). New fleet assertions on per-peer counters go through these — never through private-member access or log parsing (D-16).

**Fabricated undialability** — `makeUnroutableAddress()` (lines ~103-109): `/ip4/127.0.0.2/tcp/9` — fast deterministic loopback refusal, deliberately outside the production 40001-40301 band (D-19's reference point).

---

### `SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp` (service, request-response — Q4 option (a): 4-site clock migration)

**Analog:** itself — the file's own `steady_now_` reads. This is a *bounded time-source migration, not a rewrite*: replace the system-clock reads at 4 sites with `steady_now_()`-derived epoch counts, in its own commit (refactor-first rule), existing ladder/expiry tests re-run green before any test-side sleep removal.

**The 4 sites (verified at HEAD `99dc6498f` this session):**

```cpp
// graphsync_dagsyncer.cpp:1233 — AddToBlackList
void GraphsyncDAGSyncer::AddToBlackList( const PeerId &peer ) const
{
    std::lock_guard lock( blacklist_mutex_ );
    uint64_t now = GetCurrentTimestampMs();          // <-- MIGRATE
    ...
```

```cpp
// graphsync_dagsyncer.cpp:1311 — IsOnBlackList (inside the do/while after the find)
uint64_t        now   = GetCurrentTimestampMs();    // <-- MIGRATE
BlacklistEntry &entry = it->second;
...
if ( now - entry.timestamp > timeout )
{
    entry.backoff_attempts++; // Track the number of times we've retried this peer
    entry.timestamp = now;
```

```cpp
// graphsync_dagsyncer.cpp:1462 — RecordCIDFailure
cid_failures_[key]              = GetCurrentTimestamp();   // <-- MIGRATE
```

```cpp
// graphsync_dagsyncer.cpp:1482 — HasRecentCIDFailure
const std::chrono::seconds failure_age{ GetCurrentTimestamp() - it->second };   // <-- MIGRATE
```

**The in-file target pattern** — how every other timestamp in this file already reads the injected clock (`RecordPeerServed` :1546-1558, `RecordPeerDialFailure` :1560-1572):

```cpp
void GraphsyncDAGSyncer::RecordPeerServed( PeerKey peer ) const
{
    uint64_t new_value = 0;
    {
        std::lock_guard<std::mutex> lock( peer_stats_mutex_ );
        auto                       &stats = peer_stats_[peer];
        new_value                   = ++stats.blocks_served;
        stats.last_serve            = steady_now_();
    }
    logger_->debug( "Peer stats: block served (peer_key {}, blocks_served {})", peer, new_value );
}
```

And the sweep/clock-read helpers (`SweepStaleStats` :1629-1662, `ReliabilityScore` :1606-1627, `GetSteadyClockNow` :1699-1702):

```cpp
void GraphsyncDAGSyncer::SweepStaleStats()
{
    const auto now    = steady_now_();
    ...
std::chrono::steady_clock::time_point GraphsyncDAGSyncer::GetSteadyClockNow() const
{
    return steady_now_();
}
```

**Migration mechanics the plan must specify:** `steady_now_()` returns `std::chrono::steady_clock::time_point`; the blacklist/CID-failure entries store `uint64_t` epoch counts (ms / s). The conversion is `duration_cast<milliseconds|seconds>( steady_now_().time_since_epoch() ).count()` — and since `ManualClock`'s `kEpochBase` is a default-constructed (zero) time point (manual_clock.hpp), all arithmetic stays hermetic under tests. The two statics (`GetCurrentTimestamp`/`GetCurrentTimestampMs`, :1444-1455) and their header decls (`graphsync_dagsyncer.hpp:418-419`) become dagsyncer-internal or retire if the last caller goes — verify with a workspace grep before deleting (RESEARCH Q4: only this file calls them). Update the boundary doc at `graphsync_dagsyncer.hpp:45` (currently: "The existing getNode budget and the blacklist/CID-failure timestamps keep their current time sources untouched") — the migration deliberately falsifies that sentence, and the doc must move with the code. Mutex/locking discipline: the blacklist sites already hold `blacklist_mutex_`; CID-failure sites hold `cid_failures_mutex_` — the swap changes no locking.

**Test-side verification pattern for the migrated expiry:** `ManualClock::advance` + `waitUntil`/`ASSERT_WAIT_FOR_CONDITION` on the observable (`IsOnBlackList` flip, counter value), per `RollupEmitsOnCadence`'s `clock_.advance( std::chrono::seconds( 61 ) )` idiom. The `installCountingClock` fixture helper (graphsync_dagsyncer_test.cpp, ~:445-455) shows the `steady_now_` re-assignment seam if a new test needs to count reads.

---

### D-15 moltenvk carry — `build/OSX/CMakeLists.txt`, `build/iOS/CMakeLists.txt`, `example/mnn_chunkprocess/CMakeLists.txt`, `src/processing/CMakeLists.txt`, SGProcessingManager pin (config, file-I/O)

**Analog:** the three source commits on `dev_coldstorage_additions` — `866cb1e1c` "MoltenVK upgrade changes" → `7ac87cdad` "MoltenVK iOS upgrade changes" → `6888b9ca1` "build(cmake): link -ObjC on Apple…". **The pattern is `git cherry-pick` in order, not a hand edit** — the commits carry the load-bearing `-ObjC` rationale in their messages, and RESEARCH.md Q3 verified the parent contexts match `dev_prioritizeroute`'s current files byte-for-byte.

**Current "before" state (verified this session, `build/OSX/CMakeLists.txt:30-31` — the old-layout paths the first cherry-pick replaces):**

```cmake
set(Vulkan_INCLUDE_DIR "${_THIRDPARTY_BUILD_DIR}/moltenvk/build/include")
set(Vulkan_LIBRARY "${_THIRDPARTY_BUILD_DIR}/moltenvk/build/lib/MoltenVK.xcframework/macos-arm64_x86_64/libMoltenVK.a")
```

**The carried replacement (verbatim from `git show 866cb1e1c`, quoted in 02-RESEARCH.md Q3 — the planner should not re-derive it):**

```cmake
# MoltenVK static install: single self-contained archive (prelinks
# ShaderConverter/SPIRV-Cross/SPIRV-Tools) + Vulkan headers.
set(Vulkan_INCLUDE_DIR "${_THIRDPARTY_BUILD_DIR}/moltenvk/include")
set(Vulkan_LIBRARY "${_THIRDPARTY_BUILD_DIR}/moltenvk/lib/libMoltenVK.a")
```

```cmake
# 6888b9ca1 (both Apple build files):
set_property(TARGET Vulkan::Vulkan APPEND PROPERTY INTERFACE_LINK_OPTIONS "-Wl,-ObjC")
```

**Guardrails the plan must carry:** (1) the SGProcessingManager pin moves `89d161b08` → `9ce1e3aa0` → `dc8a994cb` across the three picks — the local submodule working tree is already at `dc8a994` detached, so the picks align the recorded pointer with checked-out state; (2) the carry is Apple-only — Windows Debug rebuild of the scoped targets is the defensive confirmation, expecting no object changes (A2); (3) the SuperGenius Build-System Pre-PR Checklist's Apple-relevant items apply to both build files; (4) **do NOT carry the CI-workflow deltas** from `dev_coldstorage_additions` (cold-storage dispatch inputs, GTEST_FILTER exclusions) — out of milestone scope; (5) after the carry, matrix dispatches must toggle `build_OSX_*`/`build_iOS_*` off (develop-thirdparty layout mismatch — RESEARCH Q3 matrix, Pitfall 1); Apple legs validate exclusively through the tag-build `thirdparty_tag=test_coldstorage` lane.

---

### Port-defense gate (D-19) — plan verification step (recommended) or committed script

**Recommended shape (RESEARCH Q5): plan verification step** — the sweep command runs as a phase verification task, its (zero-match) output captured to `evidence/port-gate-sweep.txt`. The pattern source is 02-RESEARCH.md's Code Examples section; the sweep body:

```powershell
cd W:\gnus\GeniusNetwork\SuperGenius\test\src
Select-String -Path (Get-ChildItem -Recurse -Include *.cpp,*.hpp).FullName `
  -Pattern '(/ip4/[^"'']*/tcp/40[0-9]{3})|(Start\(\s*40[0-9]{3})|(makeAddresses\(\s*40[0-9]{3})|(\bport\b[^;]{0,40}=\s*40[0-9]{3})'
# Expected: ZERO matches (the 543xx/544xx/545xx/546xx pins and 440x/460x
# fabricated ports all sit outside the production band [40001, 40301]).
# Known false-positive contexts to exclude by design when tightening:
# std::chrono::milliseconds( 40000 ) timeouts, numeric literals, hex
# fixtures, and comments that DOCUMENT the band.
```

**Committed-script shape (offered alternative, if the operator wants a standing gate):** the repo's committed-check analog is `SuperGenius/scripts/pre-commit-lint.sh` (tracked, verified). Its conventions to copy: bash + `set -euo pipefail`, hard-fail on missing tooling, enumerate target files explicitly, per-file check loop, explicit exit code with a one-line verdict. Note the host is Windows/PowerShell 5.1 — a committed script must either be bash (CI-side execution) or PowerShell (local execution); the RESEARCH sweep body above is PowerShell. If committed, register nothing in ctest unless the planner chooses "Gates, not promises" enforcement; D-19's deliverable as written (audit + gate output as evidence) is satisfied by the plan-step shape.

### Phase-dir evidence artifacts (evidence/doc, batch capture)

No code analog exists — Phase 1 committed no `evidence/` directory (its run evidence lives inline in `01-VERIFICATION.md`). The pattern sources are 02-RESEARCH.md's Pattern 1 (CI read-back: `gh run list/view/watch --json/--log`, jobs JSON in full + scoped-suite log sections trimmed, run id/URL as canonical pointer) and Pattern 2 (baseline loop: `git status` → `checkout f29102810` → incremental rebuild of scoped targets → capture → checkout back → rebuild → re-confirm 34/34). Artifacts are plain text/JSON committed under `phases/02-testing-integration-hardening/evidence/`; `02-VERIFICATION.md` references them by path. Trim policy is agent's discretion (D-13). See "No Analog Found".

## Shared Patterns

### Injected-clock assertions (SC#2's mechanism, D-16's determinism)
**Source:** `SuperGenius/test/src/crdt/crdt_datastore_sync_health_test.cpp` — `RollupEmitsOnCadence` (lines ~465-500)
**Apply to:** every new/edited test that touches blacklist expiry, backoff windows, rollup cadence, or recency — state transitions and counters via `clock_.advance(...)`, never elapsed wall time (D-06).

```cpp
// Beyond the 60 s rollup interval: exactly one rollup fires. The
// gate seeds last_rollup_ to the construction-time clock, so the
// first rollup lands at construction + interval - never on the
// first worker tick (no zero-data startup line).
clock_.advance( std::chrono::seconds( 61 ) );
std::chrono::milliseconds waited( 0 );
ASSERT_WAIT_FOR_CONDITION( [&]() { return crdt_datastore_->GetSyncHealth().rollup_count >= 1; },
                           std::chrono::milliseconds( 10000 ),
                           "first rollup never fired after the interval elapsed",
                           &waited );
EXPECT_EQ( crdt_datastore_->GetSyncHealth().rollup_count, 1 )
    << "one rollup per interval, never one per worker tick";
```

### RAII backoff-guard on every backoff compression
**Source:** `SuperGenius/test/src/graphsync/blacklist_backoff_guard.hpp` (whole file, 60 lines)
**Apply to:** any scoped test that calls `SetBlacklistBackoffTimeoutForTest` (including all new ground-truth tests that need the flat 100 ms window). The pre-existing inline analog the guard was extracted from — `SuperGenius/test/src/blockchain/multi_node_finality_fault_test.cpp:1622-1632` — is the D-17 audit's reference for "already compliant, no action":

```cpp
sgns::crdt::GraphsyncDAGSyncer::SetBlacklistBackoffTimeoutForTest( 100 );
struct BlacklistBackoffOverrideGuard
{
    ~BlacklistBackoffOverrideGuard()
    {
        sgns::crdt::GraphsyncDAGSyncer::SetBlacklistBackoffTimeoutForTest( 0 );
    }
} blacklist_backoff_override_guard;
```

New code uses the extracted class: `BlacklistBackoffGuard backoff_guard( 100 );` — never the inline pair.

### Wait discipline — never raw sleeps
**Sources:** `waitUntil` (5 ms poll, deadline-capped — graphsync_dagsyncer_test.cpp:87-101, duplicated in crdt_datastore_sync_health_test.cpp:104-119) for unit scenario transitions; `ASSERT_WAIT_FOR_CONDITION` (`testutil/wait_condition.hpp`, with the `waited` duration out-param) for host startup, fleet convergence, and job landing.
**Apply to:** every new wait in every layer. The only sanctioned raw `sleep_for` occurrences in the scoped suites are the three 150 ms margin sleeps this phase removes (graphsync :1005/:1155, sync-health :522 — all gated on the Q4 decision) plus the two documented benign sites (sync-health :479 frozen-clock negative wait; graphsync :1821 log-volume pacing). Fleet layer: zero raw sleeps, `WAIT_TIMEOUT` = 25 s bounds everywhere.

```cpp
/// Deterministic wait on a scenario predicate (5 ms poll); bounded so a
/// scripted transition that never lands fails the test instead of
/// hanging it.
bool waitUntil( const std::function<bool()> &predicate, std::chrono::milliseconds timeout )
{
    const auto deadline = std::chrono::steady_clock::now() + timeout;
    while ( std::chrono::steady_clock::now() < deadline )
    {
        if ( predicate() )
        {
            return true;
        }
        std::this_thread::sleep_for( std::chrono::milliseconds( 5 ) );
    }
    return predicate();
}
```

### Worker-thread containment
**Source:** `ThreadJoinGuard` (graphsync_dagsyncer_test.cpp:120-140, duplicated in sync-health suite)
**Apply to:** every test that runs `getNode` off the test thread — joins on every exit path including ASSERT fatalities.

### Teardown order
**Sources:** graphsync fixture `TearDown` (dagsyncer `Stop()` first, pubsub `Stop()` last); sync-health fixture `TearDown` (`crdt_datastore_->Close()` → `dag_syncer_->Stop()` → resets → `pubsub_->Stop()` → `db_ = nullptr`); fleet `NodeCollection` destructor (`sgns::test::stopGlobalDBNode` per node).
**Apply to:** any new fixture member or scenario — extend the existing order, never reorder it.

### Assertion/purity conventions
**Sources:** all three scoped suites.
**Apply to:** all new tests: `ASSERT_` preconditions / `EXPECT_EQ` + `<<` rationale on counters; snapshots via `GetPeerStatsSnapshot`/`GetBlacklistSnapshot`/`GetSkipCounters`/`GetSyncHealth` only (pure reads — `IsOnBlackList` mutates on expiry, `GetBlacklistSnapshot`'s comment at :1670-1686 pins the read-only preview); fabricated peers via `makePeerId( seed )`; fabricated ports in the 4401-4407/4601-4610 family (never the 40000s production band — D-19).

## No Analog Found

| File | Role | Data Flow | Reason / Pattern Source |
|------|------|-----------|-------------------------|
| `phases/02-testing-integration-hardening/evidence/*` (ci-*-jobs.json, ci-*-scoped-suites.log, baseline-f29102810-*.log, port-gate-sweep.txt) | evidence/doc | batch capture | No committed evidence directory exists anywhere in `.planning/` — Phase 1 kept run evidence inline in `01-VERIFICATION.md`. Use 02-RESEARCH.md Pattern 1 (gh read-back commands, verified live) and Pattern 2 (baseline checkout loop) verbatim as the generation recipes; JSON/log/txt are capture outputs, not code with an analog. |
| Port gate (committed-script variant only) | test-infra gate | batch | No repo precedent for a source-sweep gate script; `scripts/pre-commit-lint.sh` is the closest committed-check analog (role-match). The recommended plan-step variant needs no analog — it is a RESEARCH.md-quoted command + captured output. |

## Metadata

**Analog search scope:** `SuperGenius/test/src/{graphsync,crdt,blockchain}`, `SuperGenius/src/crdt/`, `SuperGenius/build/{OSX,iOS}/`, `SuperGenius/scripts/`, `SuperGenius/example/mnn_chunkprocess/`, git history of `dev_coldstorage_additions` (via 02-RESEARCH.md Q3 full-diff verification), `.planning/workstreams/dagsync-reliability/phases/01-implementation/`
**Files scanned this session:** 8 sources read in targeted ranges (graphsync_dagsyncer_test.cpp ×3 ranges, crdt_datastore_sync_health_test.cpp, globaldb_reliability_test.cpp ×2 ranges, graphsync_dagsyncer.cpp ×3 ranges, fake_graphsync.hpp, manual_clock.hpp, blacklist_backoff_guard.hpp, multi_node_finality_fault_test.cpp, pre-commit-lint.sh, test/src/graphsync/CMakeLists.txt) + 2 grep verifications (sleep sites, moltenvk paths) + git ls-files tracked-gate on 15 paths
**Tracked-source gate:** all named analog paths verified `git ls-files`-tracked in the SuperGenius submodule (`dev_prioritizeroute` @ `99dc6498f`) — no gitignored mirrors named
**Pattern extraction date:** 2026-12-14
**Line-anchor caveat:** line numbers verified at HEAD `99dc6498f`; re-verify anchors if `graphsync_dagsyncer.cpp` or the three test files change before planning (per 02-RESEARCH.md validity note)
