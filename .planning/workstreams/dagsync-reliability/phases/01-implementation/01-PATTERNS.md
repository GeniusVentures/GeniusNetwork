# Phase 1: Implementation - Pattern Map

**Mapped:** 2026-12-11
**Files analyzed:** 14 (8 modified, 6 new)
**Analogs found:** 14 / 14 (every file has an in-repo analog; 3 sub-patterns within them have no in-repo precedent and are flagged in "No Analog Found")

**Workstream:** dagsync-reliability (milestone v2.4 — DAG Sync Reliability with Undialable Peers)
**Branch:** `dev_prioritizeroute` (SuperGenius-only change surface; `thirdparty/` untouched)

## File Classification

| New/Modified File | Role | Data Flow | Closest Analog | Match Quality |
|-------------------|------|-----------|----------------|---------------|
| `SuperGenius/src/crdt/graphsync_dagsyncer.hpp` (MOD) | service (interface header) | request-response + event-driven | itself — one-map-one-mutex member block (`:281-298`), `Error` enum (`:44-53`), test-seam Doxygen (`:176-193`) | exact (self-extension) |
| `SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp` (MOD) | service (implementation) | request-response + event-driven | itself — `getNode` loop (`:247-280`), `BlockReceivedCallback` credit block (`:693-727`), self-locking leaf helpers (`:1137-1160`) | exact (self-extension) |
| `SuperGenius/src/crdt/crdt_datastore.hpp` (MOD) | model / service | batch (worker queue) + request-response | itself — `JobStatus` enum (`:92-97`), `FailedRootRetry` struct + ladder constants (`:719-731`) | exact (self-extension) |
| `SuperGenius/src/crdt/impl/crdt_datastore.cpp` (MOD) | service (implementation) | batch / event-driven (single DAG worker) | itself — `MarkJobFailedLocked` (`:2169-2176`), give-up branch (`:2178-2196`), `GetJobStatus` snapshot (`:2340-2356`) | exact (self-extension) |
| `SuperGenius/src/crdt/globaldb/globaldb.hpp` + `globaldb.cpp` (MOD) | facade (accessor) | request-response | itself — `GetCRDTDataStore()` precedent (`globaldb.hpp:390`), `m_dagSyncer` concrete member (`:455-459`) | exact (self-extension) |
| `SuperGenius/test/src/graphsync/CMakeLists.txt` (MOD) | config (build) | N/A | itself — `addtest(pubsub_graphsync_test ...)` block (`:1-24`) | exact |
| `SuperGenius/test/src/crdt/CMakeLists.txt` (MOD) | config (build) | N/A | itself — `addtest(globaldb_integration_test ...)` registration (`:49-56`) | exact |
| `SuperGenius/test/src/graphsync/fake_graphsync.hpp/.cpp` (NEW) | test double | request-response (scripted) | `SuperGenius/test/src/crdt/crdt_custom_dagsyncer.hpp/.cpp` (DAGSyncer double) + vendored `Graphsync` interface it implements | role-match (same role, different interface — the interface contract itself is exact) |
| `SuperGenius/test/src/graphsync/manual_clock.hpp` (NEW) | test utility (time source) | N/A (time source) | `SuperGenius/src/coinprices/PriceRetryPolicy.hpp:59-69` (production injected-clock) + `test/src/price_manager/price_manager_test.cpp:186-211` (fixture clock) | role-match |
| `SuperGenius/test/src/graphsync/blacklist_backoff_guard.hpp` (NEW) | test utility (RAII guard) | N/A | `SuperGenius/test/src/blockchain/multi_node_finality_fault_test.cpp:1618-1633` (inline guard for the EXACT same seam) | exact |
| `SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp` (NEW) | test (unit, logic-level) | request-response + event-driven | `SuperGenius/test/src/graphsync/pubsub_graphsync_test.cpp:93-139` (per-fixture GossipPubSub host) + `crdt_custom_dagsyncer`-driven fixtures | role-match |
| `SuperGenius/test/src/crdt/globaldb_reliability_test.cpp` (NEW — name planner's discretion; follows `globaldb_erase_test.cpp` convention) | test (integration fleet) | pub-sub + request-response | `SuperGenius/test/src/crdt/globaldb_erase_test.cpp` (`EraseNodeCollection`: makeNode `:165-216`, connectNodes `:141-163`, teardown `:216-230`) | exact (same target binary shape) |

**Tracked-source gate:** all analogs above are canonical source-tree files under `SuperGenius/src/`, `SuperGenius/test/src/`, `SuperGenius/test/testutil/`, and one vendored interface header in `thirdparty/ipfs-lite-cpp/` (read-only contract reference). No `.gsd/capabilities` mirror, build output, or gitignored install artifact is cited. (Git commands are prohibited in this mapper session per host rules; every path was instead verified on disk by direct file reads this session.)

---

## Pattern Assignments

### `SuperGenius/src/crdt/graphsync_dagsyncer.hpp` (MOD — service interface header)

**Analog:** the file itself; plus `SuperGenius/src/coinprices/PriceRetryPolicy.hpp` for the injected-clock shape.

**1. One-map-one-mutex member block — the pattern the NEW `request_attribution_` + `attribution_mutex_` and `peer_stats_` + `peer_stats_mutex_` members must copy** (`graphsync_dagsyncer.hpp:281-298`):

```cpp
        // New peer registry - stores unique peers and their addresses
        std::vector<PeerEntry>    peer_registry_;
        std::map<PeerId, PeerKey> peer_index_; // Maps PeerIds to registry indices
        mutable std::mutex        registry_mutex_;

        // Routing table that references peers in the registry
        mutable RouteMapType routing_;
        mutable std::mutex   routing_mutex_;

        mutable std::map<Multihash, BlacklistEntry> blacklist_;
        mutable std::mutex                          blacklist_mutex_;

        // Track CID-specific failures per peer to avoid re-requesting CIDs that peers don't have
        mutable std::map<std::pair<Multihash, CID>, uint64_t> cid_failures_; // peer+cid -> timestamp of failure
        mutable std::mutex                                    cid_failures_mutex_;

        // Track last graphsync response code per CID to distinguish connectivity from content failures
        mutable std::map<CID, ResponseStatusCode> request_status_;
        mutable std::mutex                        request_status_mutex_;
```

Convention to preserve: `mutable` on both map and mutex (accessed from `const` methods like `getNode`/`IsOnBlackList`), private section, one comment line above each pair. The new maps go in the same private block; never hold two of these mutexes simultaneously.

**2. `Error` enum — where `ALL_ROUTES_EXHAUSTED` and `IN_FLIGHT_BLOCKED` get appended** (`graphsync_dagsyncer.hpp:44-53`):

```cpp
        enum class Error : uint8_t
        {
            CID_NOT_FOUND = 0,     ///< The requested CID wasn't found
            ROUTE_NOT_FOUND,       ///< Route for the CID wasn't found
            PEER_BLACKLISTED,      ///< The peer that has the CID is blacklisted
            TIMED_OUT,             ///< The request has timed out
            DAGSYNCER_NOT_STARTED, ///< Start wasn't called, or StopSync was called
            GRAPHSYNC_IS_NULL,     ///< Graphsync member is nullptr
            HOST_IS_NULL,          ///< Graphsync member is nullptr
        };
```

Append trailing values only (no renumbering — wire-compatible `uint8_t`); every new value gets a matching `OUTCOME_CPP_DEFINE_CATEGORY_3` case (see the .cpp assignment below) and a `///<` doc comment.

**3. Injected clock — production-side shape for the new trailing ctor parameter `SteadyClockFn`** (`SuperGenius/src/coinprices/PriceRetryPolicy.hpp:59-69` — the in-repo precedent for a defaulted `std::function<time_point()>` ctor param):

```cpp
    class RateLimitHoldOff
    {
    public:
        /// @brief Injectable clock for hermetic tests.
        using Clock = std::function<std::chrono::system_clock::time_point()>;

        /// @param now Clock source; defaults to the real system clock.
        explicit RateLimitHoldOff( Clock now = [] { return std::chrono::system_clock::now(); } )
            : now_( std::move( now ) )
        {
        }
```

Copy this shape with `std::chrono::steady_clock::time_point` (the phase's timing state is steady-clock based). The existing 3-arg constructor at `graphsync_dagsyncer.hpp:75-77` gains ONE trailing defaulted parameter — the sole production call site (`globaldb.cpp:346`) stays untouched.

**4. Test-facing accessor Doxygen style — for the new pure snapshot accessors (`GetBlacklistSnapshot`, `GetPeerStatsSnapshot`, skip counters)** (`graphsync_dagsyncer.hpp:176-193`):

```cpp
        /**
         * @brief Test-only configuration seam for the blacklist backoff timeout
         *        (developer directive 2026-09-03).
         * @param override_ms flat backoff timeout in MILLISECONDS; 0 restores
         *        production defaults (5000*2^failures capped at 30000 ms
         *        ever-connected, 10000*2^failures capped at 1800000 ms
         *        never-connected).
         * @note The value is milliseconds so tests may configure a sub-second
         *       backoff and observe blacklist expiry within a test window.
         *       No production caller may invoke this method.
         */
        static void SetBlacklistBackoffTimeoutForTest( uint64_t override_ms );
```

Also see `CID_FAILURE_SUPPRESSION` at `:206` — new phase constants (`kIdleHorizon`, decay parameters) follow the same `static constexpr` + comment-block style explaining WHY the value (the comment documents the interplay with other constants — copy that discipline).

---

### `SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp` (MOD — service implementation)

**Analog:** the file itself. Five load-bearing sites:

**1. Error category — new enum values need matching cases** (`graphsync_dagsyncer.cpp:30-52`):

```cpp
OUTCOME_CPP_DEFINE_CATEGORY_3( sgns::crdt, GraphsyncDAGSyncer::Error, e )
{
    switch ( e )
    {
        case sgns::crdt::GraphsyncDAGSyncer::Error::CID_NOT_FOUND:
            return "The Requested CID was not found";
        // ... one case per value ...
        case sgns::crdt::GraphsyncDAGSyncer::Error::HOST_IS_NULL:
            return "The host member is null";
    }
    return "Unknown error";
}
```

**2. `getNode` route loop — the ordering site and the pre-check/arm insertion points** (`graphsync_dagsyncer.cpp:247-283`; function head at `:225`):

```cpp
        BOOST_OUTCOME_TRY( auto route_keys, GetRouteKeys( cid ) );
        //   ^ ordering: stable_sort the LOCAL copy immediately after this line (REL-02)

        const auto fetch_deadline = std::chrono::steady_clock::now() + kTotalFetchTimeout;

        for ( const auto peer_key : route_keys )
        {
            if ( std::chrono::steady_clock::now() >= fetch_deadline )
            {
                logger_->error( "Fetch for CID {} abandoned: total budget of {}s exhausted across route peers",
                                cid.toString().value(),
                                std::chrono::duration_cast<std::chrono::seconds>( kTotalFetchTimeout ).count() );
                return outcome::failure( Error::ROUTE_NOT_FOUND );
            }

            BOOST_OUTCOME_TRY( auto peerEntry, GetPeerById( peer_key ) );
            auto &peerID  = peerEntry.first;
            auto &address = peerEntry.second;

            if ( IsOnBlackList( peerID ) )
            {
                logger_->debug( "Skipping blacklisted peer {} for CID {}", peerID.toBase58(), cid.toString().value() );
                continue;
            }

            if ( HasRecentCIDFailure( peerID, cid ) )
            {
                logger_->debug( "Skipping peer {} for CID {} due to recent CID-specific failure",
                                peerID.toBase58(),
                                cid.toString().value() );
                continue;
            }
            //   ^ skip gates run AFTER the sort (advisory-only composition, REL-02)

            ClearRequestStatus( cid );
            auto subscription = RequestNode( peerID, address, cid );
            //   ^ pre-check + ArmAttribution + RecordPeerDialAttempt land immediately
            //     BEFORE this call (D-01/D-02 pre-check; VEND-01 arm rule)
```

Terminal no-route return at `:477-478` (`"No usable route candidates left for CID {}"` + `Error::ROUTE_NOT_FOUND`) — the site that must distinguish `ALL_ROUTES_EXHAUSTED` via the per-fetch skip counters. File-local timeout constants for reference: `kInProgressRequestTimeout` 120 s (`:20`), `kTotalFetchTimeout` 20 s (`:27`) — these stay on the REAL clock (research scope discipline).

**3. `BlockReceivedCallback` — the credit site being retargeted** (`graphsync_dagsyncer.cpp:693-727`; function head at `:659`; store-then-credit order):

```cpp
        if ( AddCIDBlock( cid, node.value() ) )
        {
            logger_->error( " Block received without CRDT asking for it explicitly " );
        }
        // ... link logging ...
        if ( auto maybe_route_info = GetRoute( cid ) )     // <-- :701, the route-list GUESS to replace
        {
            auto &[peerID, address] = maybe_route_info.value();
            logger_->debug( "Seeing if peer {} has links to AddRoute", peerID.toBase58() );
            if ( IsOnBlackList( peerID ) )
            {
                //I don't think it should ever land here
                logger_->debug( "Peer {} was blacklisted", peerID.toBase58() );
            }
            else
            {
                RecordSuccessfulConnection( peerID );       // <-- :712, retarget to armed-map peer (ATTR-01)

                // Clear any CID failure record for this peer and CID since they successfully provided it
                ClearCIDFailure( peerID, cid );             // <-- :715, same retarget

                auto [links_to_fetch, _1] = TraverseCIDsLinks( *node.value() );
                for ( const auto &[cid, _2] : links_to_fetch )
                {
                    logger_->trace( "Adding route for peer {} and CID {}", peerID.toBase58(), cid.toString().value() );
                    AddRoute( cid, peerID, address );        // <-- :721, child routes to serving peer (ATTR-03)
                }
            }
        }
```

The map-hit branch replaces `GetRoute(cid)` with the attribution lookup; the map-miss branch (unsolicited, VEND-02) keeps the store-only behavior — i.e. the code above the `if` stays, everything inside the attribution-`if` changes target.

**4. Self-locking leaf helpers — the exact pattern for `ArmAttribution` / `LookupAttribution` / `TeardownAttributionIfGeneration` and the `RecordPeer*` stats helpers** (`graphsync_dagsyncer.cpp:1137-1160`):

```cpp
    void GraphsyncDAGSyncer::RecordCIDFailure( const PeerId &peer, const CID &cid ) const
    {
        std::lock_guard<std::mutex> lock( cid_failures_mutex_ );
        auto                        key = std::make_pair( peer.toMultihash(), cid );
        cid_failures_[key]              = GetCurrentTimestamp();
        logger_->debug( "Recorded CID failure: peer {} cannot provide CID {}",
                        peer.toBase58(),
                        cid.toString().value() );
    }

    bool GraphsyncDAGSyncer::HasRecentCIDFailure( const PeerId &peer, const CID &cid ) const
    {
        std::lock_guard<std::mutex> lock( cid_failures_mutex_ );
        auto                        key = std::make_pair( peer.toMultihash(), cid );
        auto                        it  = cid_failures_.find( key );

        if ( it == cid_failures_.end() )
        {
            return false; // No failure recorded
        }
        ...
```

Style: `const` methods, `std::lock_guard` scoped exactly to the map access, short single-purpose helpers, no other map's lock held, logging after state mutation but never heavier work under the lock. (Note this file uses both `std::lock_guard lock(...)` CTAD and `std::lock_guard<std::mutex> lock(...)` spellings — either matches house style.)

**5. Blacklist internals the new code must NOT copy but must interoperate with:**

- `getBackoffTimeout` ladders (`:940-984`) — 5000 ms base / 30 s cap (ever-connected) vs 10000 ms base / 1800000 ms cap (never-connected), test override short-circuit first. The pure `GetBlacklistSnapshot` accessor must COMPUTE `getBackoffTimeout(failures-1, ever_connected)` without writing anything.
- `IsOnBlackList`'s mutating expiry branch (`:986-1044`, expiry write at ~`:1013-1021`) — the P13 observer-effect anti-pattern; health reads must never route through it:

```cpp
            if ( now - entry.timestamp > timeout )
            {
                // Timeout expired, so peer is NOT currently blacklisted
                // We don't reset failures, but we do allow this peer to be tried again
                entry.backoff_attempts++; // Track the number of times we've retried this peer
                entry.timestamp = now;
```

- `RecordSuccessfulConnection` (`:1037-1047`) — existing-entry-only asymmetry (the P6 bug the first-event-creates-entry stats rule fixes):

```cpp
    // Record successful connections
    void GraphsyncDAGSyncer::RecordSuccessfulConnection( const PeerId &peer ) const
    {
        std::lock_guard lock( blacklist_mutex_ );
        if ( auto it = blacklist_.find( peer.toMultihash() ); it != blacklist_.end() )
        {
            BlacklistEntry &entry  = it->second;
            entry.ever_connected   = true;
            entry.failures         = 0;
            entry.backoff_attempts = 0; // Reset backoff on successful connection
            logger_->debug( "Recorded successful connection for peer {}", peer.toBase58() );
        }
    }
```

- `BlackListPeer` routes-kept invariant (`:1050-1058`) — preserve verbatim; `RecordPeerDialFailure` hooks in beside `AddToBlackList`:

```cpp
    outcome::result<void> GraphsyncDAGSyncer::BlackListPeer( const PeerId &peer ) const
    {
        // Routes are kept: getNode already skips blacklisted peers, and erasing the
        // only route to a CID turned a temporary backoff into an unfetchable CID
        // until the sender's next rebroadcast re-added it.
        AddToBlackList( peer );
        return outcome::success();
    }
```

- `IsConnectionFailureStatus` (`:1187-1203`) — RS_TIMEOUT deliberately excluded from connection-blacklisting; `RecordPeerDialFailure` must respect the same allowlist (stats v0 only counts connection-class failures on the blacklist path).

**6. `RequestNode` progress-callback lambda — the capture the generation-extended teardown mirrors** (`graphsync_dagsyncer.cpp:131-146`; empty selector at `:145` is load-bearing for the attribution keying argument):

```cpp
        auto subscription = graphsync_->makeRequest(
            peer,
            std::move( address ),
            root_cid,
            {},
            extensions,
            [weakptr = weak_from_this(), root_cid]( const ResponseStatusCode      code,
                                                    const std::vector<Extension> &extensions )
            {
                if ( auto self = weakptr.lock() )
                {
                    self->SetRequestStatus( root_cid, code );
                    self->RequestProgressCallback( code, extensions );
                }
            } );
```

The new teardown capture adds `generation` to this lambda's capture list and calls `TeardownAttributionIfGeneration(root_cid, generation)` on terminal statuses.

**7. `StartSync` host-null requirement** (`:585-617`) — `graphsync_->start( dagService_, blockCallback )` installs the BlockCallback; `host_ == nullptr` fails StartSync. This is why unit tests need a real host from a `GossipPubSub` (see the unit-test assignment below).

---

### `SuperGenius/src/crdt/crdt_datastore.hpp` (MOD — model/service)

**Analog:** the file itself.

**1. `JobStatus` enum — where `GIVEN_UP` (or equivalent terminal state) lands** (`crdt_datastore.hpp:92-97`):

```cpp
        enum class JobStatus
        {
            PENDING,
            COMPLETED,
            FAILED
        };
```

**2. `FailedRootRetry` struct + ladder constants — the shape to mirror for the new `FailureRecord`** (`crdt_datastore.hpp:717-731`; note the mutex-guard comment convention):

```cpp
        // Local retry of failed external root fetches. Waiting for the sender's next
        // rebroadcast (60s default) to retry made one transient dial failure stall CRDT
        // sync longer than most consumer timeouts.
        struct FailedRootRetry
        {
            std::chrono::steady_clock::time_point next_attempt;
            uint32_t                              attempts = 0;
        };

        // Exponential backoff (5s, 10s, 20s, 40s, capped at 60s): quick recovery from
        // startup races without sustained request pressure on a struggling network.
        static constexpr std::chrono::seconds FAILED_ROOT_RETRY_BASE_DELAY{ 5 };
        static constexpr std::chrono::seconds FAILED_ROOT_RETRY_MAX_DELAY{ 60 };
        static constexpr uint32_t             MAX_FAILED_ROOT_RETRIES = 8;
        std::map<CID, FailedRootRetry>        failedRootRetries_; // guarded by dagWorkerMutex_
```

Anchors for neighbors: `pending_jobs_` (`std::map<CID, JobStatus>`) at `:715`, `dagWorkerMutex_` at `:678`, worker sleep `threadSleepTimeInMilliseconds_` 500 ms at `:660`, `numberOfDagWorkers = 1` at `:663`. New observability state (`FailureRecord` map, skip-reason counters, `GetSyncHealth()`) is declared beside `pending_jobs_` and guarded by the SAME `dagWorkerMutex_` — no new mutex for job accounting.

---

### `SuperGenius/src/crdt/impl/crdt_datastore.cpp` (MOD — service implementation)

**Analog:** the file itself. Four sites:

**1. The three `MarkJobFailed` call sites that gain the reason parameter** (`crdt_datastore.cpp:1186-1215`, function `HandleRootCIDBlock`):

```cpp
    outcome::result<void> CrdtDatastore::HandleRootCIDBlock( const CID &aCid )
    {
        logger_->debug( "{}: begin for root CID {}", __func__, aCid.toString().value() );
        auto root_job_result = CreateRootJob( aCid );
        if ( root_job_result.has_failure() )
        {
            MarkJobFailed( aCid );
            return root_job_result.as_failure();
        }
        ...
        auto links_result = GetLinksToFetch( root_job_result.value() );
        if ( links_result.has_failure() )
        {
            MarkJobFailed( aCid );
            return links_result.as_failure();
        }
        ...
        auto fetch_result = FetchNodes( root_job_result.value(), links_result.value() );
        if ( fetch_result.has_failure() )
        {
            MarkJobFailed( aCid );
            return fetch_result.as_failure();
        }
```

Each call site already holds the failure result — pass its `.error()` through (OBS-02 reason capture).

**2. `MarkJobFailed` / `MarkJobFailedLocked` — the reason-capture extension point** (`crdt_datastore.cpp:2159-2176`):

```cpp
    void CrdtDatastore::MarkJobFailed( const CID &cid )
    {
        {
            std::lock_guard lock( dagWorkerMutex_ );
            // Only external root jobs reach MarkJobFailed (HandleRootCIDBlock).
            MarkJobFailedLocked( cid, /*schedule_retry=*/true );
        }
        dagWorkerCv_.notify_all();
    }

    void CrdtDatastore::MarkJobFailedLocked( const CID &cid, bool schedule_retry )
    {
        pending_jobs_[cid] = JobStatus::FAILED;
        if ( schedule_retry )
        {
            ScheduleFailedRootRetryLocked( cid );
        }
    }
```

Note the Locked-suffix convention for methods called with `dagWorkerMutex_` already held — new failure-record mutation follows it (`MarkJobFailedLocked` gains the reason; a `FailureRecord` write joins `pending_jobs_[cid] = ...` under the same lock).

**3. The give-up branch that becomes an explicit terminal state** (`crdt_datastore.cpp:2178-2196`):

```cpp
    void CrdtDatastore::ScheduleFailedRootRetryLocked( const CID &cid )
    {
        auto &entry = failedRootRetries_[cid];
        ++entry.attempts;
        if ( entry.attempts > MAX_FAILED_ROOT_RETRIES )
        {
            // Give up locally; the sender's periodic rebroadcast remains as backstop.
            failedRootRetries_.erase( cid );
            logger_->warn( "ScheduleFailedRootRetry: giving up local retries for CID {}", cid.toString().value() );
        }
        else
        {
            // attempts <= 8, so the shift cannot overflow.
            entry.next_attempt = std::chrono::steady_clock::now() +
                                 std::min( FAILED_ROOT_RETRY_BASE_DELAY * ( 1U << ( entry.attempts - 1 ) ),
                                           FAILED_ROOT_RETRY_MAX_DELAY );
        }
        failedRootRetryCount_.store( failedRootRetries_.size(), std::memory_order_relaxed );
    }
```

The give-up branch sets `JobStatus::GIVEN_UP` + a monotonic counter instead of (or in addition to) the log-only warn; the `failedRootRetryCount_` atomic-mirror pattern (`:731` in the .hpp) is the precedent for the new give-up/skip counters exposed to `GetSyncHealth()` without locking.

**4. `GetJobStatus` — the shape `GetSyncHealth()` copies (lock-scope snapshot, cheap aggregation, no side effects)** (`crdt_datastore.cpp:2340-2356`):

```cpp
    outcome::result<CrdtDatastore::JobStatus> CrdtDatastore::GetJobStatus( const CID &cid )
    {
        auto has_block = dagSyncer_->HasBlock( cid );
        if ( has_block.has_value() && has_block.value() )
        {
            return JobStatus::COMPLETED;
        }

        std::lock_guard lock( dagWorkerMutex_ );
        auto            it = pending_jobs_.find( cid );
        if ( it != pending_jobs_.end() )
        {
            return it->second;
        }
        return outcome::failure( boost::system::error_code{} );
    }
```

`GetSyncHealth()` = same structure generalized: aggregate counts computed under the lock (or from atomic mirrors), returned by value; never dials, never mutates, never reads through `IsOnBlackList`. The periodic WARN rollup hooks the worker loop cadence (`threadSleepTimeInMilliseconds_` 500 ms tick, steady-clock gate read via the injected clock — D-06).

---

### `SuperGenius/src/crdt/globaldb/globaldb.hpp` + `globaldb.cpp` (MOD — facade accessor)

**Analog:** the file itself — the `GetCRDTDataStore()` precedent (`globaldb.hpp:390`):

```cpp
        outcome::result<std::unordered_set<std::string>> GetMonitoredTopics() const;

        std::shared_ptr<crdt::CrdtDatastore> GetCRDTDataStore();
```

The new `GetDagSyncer()` returns `std::shared_ptr<GraphsyncDAGSyncer>` and mirrors this accessor's placement (public section, after the other getters, before `private:`) and one-line doc comment style. The member it exposes is already the concrete type (`globaldb.hpp:452-459`):

```cpp
        /// Concrete DAGSyncer (never the base interface) so EraseEntry can
        /// stage through GraphsyncDAGSyncer::StageBlockRemoval -- test doubles
        /// keep their own implementations untouched.
        std::shared_ptr<GraphsyncDAGSyncer>               m_dagSyncer = nullptr;
```

Production construction site (must stay untouched thanks to the defaulted clock parameter) — `globaldb.cpp:340-347`:

```cpp
        // Run Graphsync response handling on the executor that owns the pubsub host's stream queues.
        auto graphsync = std::make_shared<GraphsyncImpl>( host,
                                                          std::move( scheduler ),
                                                          graphsyncnetwork,
                                                          generator,
                                                          m_pubsub->GetAsioContext() );
        auto dagSyncer = std::make_shared<GraphsyncDAGSyncer>( ipfsDataStore, graphsync, host );
        m_dagSyncer    = dagSyncer;
```

This is the ONLY production construction of `GraphsyncDAGSyncer` in `SuperGenius/src` — the trailing defaulted clock parameter keeps it source-compatible.

---

### `SuperGenius/test/src/graphsync/fake_graphsync.hpp/.cpp` (NEW — test double)

**Analogs:** `SuperGenius/test/src/crdt/crdt_custom_dagsyncer.hpp/.cpp` (in-tree test-double conventions) + the vendored interface it implements.

**1. Interface to implement — the vendored 4-virtual `Graphsync` contract** (`thirdparty/ipfs-lite-cpp/ipfs_lite/ipfs/graphsync/graphsync.hpp:77-118`, read-only reference):

```cpp
    /// Graphsync protocol interface
    class Graphsync
    {
    public:
        enum class RequestState: uint8_t
        {
            IN_PROGRESS,
            COMPLETED,
            FAILED
        };
        virtual ~Graphsync() = default;

        /// New nodes received go through this callback
        using BlockCallback = std::function<void( CID cid, common::Buffer data )>;

        /// Starts instance and subscribes to blocks
        virtual void start( std::shared_ptr<merkledag::MerkleDagService> service, BlockCallback callback ) = 0;

        /// Stops the instance. Active requests will be cancelled and return
        /// RS_REJECTED_LOCALLY to their callbacks
        virtual void stop() = 0;

        virtual IPFS::outcome::result<Graphsync::RequestState> getRequestState( const CID &root_cid ) const = 0;

        /// Request progress subscription data
        using RequestProgressCallback =
            std::function<void( ResponseStatusCode code, std::vector<Extension> extensions )>;

        /// Initiates a new request to graphsync network
        virtual Subscription makeRequest( const libp2p::peer::PeerId                               &peer,
                                          boost::optional<std::vector<libp2p::multi::Multiaddress>> address,
                                          const CID                                                &root_cid,
                                          gsl::span<const uint8_t>                                  selector,
                                          const std::vector<Extension>                             &extensions,
                                          RequestProgressCallback                                   callback ) = 0;
    };
```

Note `getRequestState` returns `IPFS::outcome::result<RequestState>` (the fake's miss case returns `Error::REQUEST_NOT_FOUND` failure, mirroring `GraphsyncImpl::getRequestState`). `Subscription` has a public default constructor (nothing to cancel) — returning a default-constructed `Subscription` is valid.

**2. Test-double header conventions — class doc, `@note` test-only markers, scripting surface docs** (`crdt_custom_dagsyncer.hpp:24-31` and `:74-87`):

```cpp
    /**
     * @brief Test implementation of DAGSyncer for unit testing
     */
    class CustomDagSyncer : public DAGSyncer
    {
    public:
        using IpfsDatastore        = ipfs_lite::ipfs::IpfsDatastore;
        ...
```

```cpp
        /**
         * @brief Arm the test-only root-fetch stall: getNode calls (the DAG
         *        worker's fetch-a-root entry, CrdtDatastore::CreateRootJob)
         *        block inside the worker thread until ReleaseRootFetchStall
         *        runs. Default behavior is completely unchanged while the
         *        stall is never armed.
         * @note Test-only; no production code path can reach this double.
         */
        void ArmRootFetchStall();
```

`FakeGraphsync`'s scripting surface (`deliverBlock`, `completeRequest`, `failRequest`, `setRejectNext`, `requestLog()`) gets the same `@brief`/`@note` treatment — "Test implementation of Graphsync for unit testing" header doc, "Test-only" notes on the scripting members.

**3. Call-log state pattern — the `requested_cids_` analog for the fake's `request_log_`** (`crdt_custom_dagsyncer.cpp:89-92`, state under own mutex):

```cpp
    void CustomDagSyncer::InitCIDBlock( const CID &cid )
    {
        std::lock_guard lock( state_mutex_ );
        requested_cids_.insert( cid );
    }
```

The double keeps its own `state_mutex_` guarding all scripted state (states map, held callbacks, request log, block callback) — `CustomDagSyncer`'s private `state_mutex_` + set members (`crdt_custom_dagsyncer.hpp:139-142`) is the layout precedent. `deliverBlock` must invoke the captured `BlockCallback` from the TEST thread — the production callback (`graphsync_dagsyncer.cpp:592-600`, weak_from_this-captured lambda posted on the io thread) is thread-safe by design, so synchronous delivery is a faithful simulation (research Pattern 1).

**4. Destructor releases armed state — the double's teardown discipline** (`crdt_custom_dagsyncer.cpp:18-21`):

```cpp
    CustomDagSyncer::~CustomDagSyncer()
    {
        ReleaseRootFetchStall();
    }
```

The fake's destructor should likewise neutralize held callbacks so a test that ends mid-script cannot fire into a dead fixture.

---

### `SuperGenius/test/src/graphsync/manual_clock.hpp` (NEW — test utility, time source)

**Analogs:** fixture-clock pattern in `price_manager_test.cpp`; advance-time assertions in `price_facade_test.cpp`; production clock-injection in `PriceRetryPolicy.hpp`.

**1. Fixture-owned clock member + capture-lambda injection** (`SuperGenius/test/src/price_manager/price_manager_test.cpp:186-211`):

```cpp
    // Construct the manager INSIDE the test body scope, never as a
    // fixture-lifetime member: the manager must die before the fixture's
    // fakes and the clock lambda capture (destruction-order safety).
    sgns::LocalPriceManager MakeManager( std::chrono::milliseconds window = std::chrono::milliseconds( 0 ) )
    {
        return sgns::LocalPriceManager(
            tier1_, tier2_, window, [this]() { return now_; } );
    }
    ...
    std::chrono::system_clock::time_point now_ = kEpochBase;
```

with the fixed epoch base (`price_manager_test.cpp:36-39`):

```cpp
    // Fixed epoch base for all timestamp arithmetic — no system_clock::now()
    const auto kEpochBase = std::chrono::system_clock::time_point{} + std::chrono::seconds( 1727712000 );
```

**2. Advance-time assertion style — no sleeps, only `now +=` between state checks** (`SuperGenius/test/src/price_facade/price_facade_test.cpp:228-241`):

```cpp
TEST( PriceRetryPolicyTest, RateLimitHoldOffWithInjectableClock )
{
    auto       now = std::chrono::system_clock::time_point{} + std::chrono::hours( 1000 );
    auto       nowFn = [&now]() { return now; };
    sgns::RateLimitHoldOff holdOff( nowFn );

    EXPECT_FALSE( holdOff.IsHeldOff() ); // before any trigger
    holdOff.TriggerHoldOff( std::chrono::seconds( 60 ) );
    EXPECT_TRUE( holdOff.IsHeldOff() );
    now += std::chrono::seconds( 59 );
    EXPECT_TRUE( holdOff.IsHeldOff() );
    now += std::chrono::seconds( 2 ); // 61s total
    EXPECT_FALSE( holdOff.IsHeldOff() );
```

`ManualClock` wraps this idiom into a small class (own `now_`, `advance()`, `now()`; thread-safe if the rollup reads it from the worker thread — take the mutex discipline from `CustomDagSyncer`'s `state_mutex_`). The production contract it satisfies is `SteadyClockFn = std::function<std::chrono::steady_clock::time_point()>` (`PriceRetryPolicy.hpp:59-69` excerpt above, steady_clock variant). Tests assert decay/retention via `clock.advance(...)` + counter/score reads — never wall time (the phase's SC#3 rule).

---

### `SuperGenius/test/src/graphsync/blacklist_backoff_guard.hpp` (NEW — test utility, RAII guard)

**Analog (exact seam, exact restore value):** the inline guard in `SuperGenius/test/src/blockchain/multi_node_finality_fault_test.cpp:1618-1633`:

```cpp
    // 2026-09-03 developer directive (round-4 gap closure): activate the
    // test-only GraphsyncDAGSyncer blacklist-backoff seam to exercise the
    // boot-window masking hypothesis ... A flat 100 ms backoff lets fetchers retry
    // the restarting peer within the window; production defaults are unchanged.
    // The RAII guard restores the override to 0 on every exit path (including
    // ASSERT fatalities) so later tests in this binary (PublisherLoss and the
    // audit) inherit no sub-second backoff.
    sgns::crdt::GraphsyncDAGSyncer::SetBlacklistBackoffTimeoutForTest( 100 );
    struct BlacklistBackoffOverrideGuard
    {
        ~BlacklistBackoffOverrideGuard()
        {
            sgns::crdt::GraphsyncDAGSyncer::SetBlacklistBackoffTimeoutForTest( 0 );
        }
    } blacklist_backoff_override_guard;
```

The new header extracts this into a reusable `BlacklistBackoffGuard( uint64_t override_ms )` (ctor sets, dtor restores to 0 — "0 restores production defaults" is the documented contract at `graphsync_dagsyncer.hpp:176-193`). For the ctor-set/dtor-restore full form, copy `SyncingExitWindowGuard` (`SuperGenius/test/src/account/transaction_manager_pending_lifecycle_test.cpp:1049-1071`):

```cpp
namespace
{
    /// Restores the process-wide SYNCING-exit window when a test scope ends,
    /// including fatal-assertion paths (the knob is static, like the
    /// missing-tx attempt cap).
    class SyncingExitWindowGuard
    {
    public:
        explicit SyncingExitWindowGuard( std::chrono::milliseconds timeout )
        {
            sgns::TransactionManagerPendingLifecycleTestAccess::SetSyncingExitTimeout( timeout );
        }

        ~SyncingExitWindowGuard()
        {
            sgns::TransactionManagerPendingLifecycleTestAccess::RestoreSyncingExitTimeout();
        }
    };
} // namespace
```

Add deleted copy/move (research's guard sketch) — neither in-tree guard needs it because they're block-scoped locals, but the header form should delete copies defensively. Per the roadmap constraint, this header lands in the SAME change that first touches `graphsync_dagsyncer`; optionally retrofit the finality-fault test's inline pair to use it.

---

### `SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp` (NEW — unit test, logic-level)

**Analogs:** `pubsub_graphsync_test.cpp` (host + scheduler recipe, same directory/target), `crdt_erase_test.cpp` (null-host construction), `wait_condition.hpp` (waits).

**1. Per-fixture GossipPubSub host — the lightest in-tree way to satisfy `StartSync`'s non-null host** (`SuperGenius/test/src/graphsync/pubsub_graphsync_test.cpp:93-139`):

```cpp
    auto pubs1        = std::make_shared<sgns::ipfs_pubsub::GossipPubSub>();
    auto start1Future = pubs1->Start( 0, {} );
    ...
    std::chrono::milliseconds resultTime;
    assertWaitForCondition(
        [&start1Future, &start2Future]() { start1Future.get(); start2Future.get(); return true; },
        std::chrono::milliseconds( 2000 ),
        "Pubsub nodes initialization failed",
        &resultTime
    );
    // GraphSync writes to libp2p streams from its scheduler thread, and libp2p is
    // single-threaded per host, so each scheduler has to run on its own host's
    // io_context. One shared private context here races both hosts' yamux WriteQueue.
    auto io_context  = pubs1->GetAsioContext();
    auto scheduler   = std::make_shared<libp2p::basic::SchedulerImpl>(
        std::make_shared<libp2p::basic::AsioSchedulerBackend>( io_context ),
```

Unit-fixture recipe: one `GossipPubSub` + `Start(0, {})` (unit half does NOT need the address-advertisement form — that is fleet-only), pass `pubsub->GetHost()` into `GraphsyncDAGSyncer( ipfsDatastore, fakeGraphsync, host, manualClock )`. In-memory `IpfsDatastore` construction follows `crdt_custom_dagsyncer.hpp`'s includes (`ipfs_lite/ipfs/impl/in_memory_datastore.hpp`).

**2. Never-started instance for pure-state tests** (blacklist snapshot / stats table without any host) — `SuperGenius/test/src/crdt/crdt_erase_test.cpp:102-110`:

```cpp
            // Never-started instance: null graphsync/host is inert for
            // markResolved / isResolved / StageBlockRemoval (StopSync is
            // null-guarded).
            dagSyncer = std::make_shared<GraphsyncDAGSyncer>( ipfsStore, nullptr, nullptr );
```

The ladder-escalation and announcement-invariance scenarios can use this null form (public surface `AddToBlackList`/`AddRoute` need no started graphsync); the fetch/credit scenarios need the started form above.

**3. Test registration — the same CMakeLists this file joins** (`SuperGenius/test/src/graphsync/CMakeLists.txt:1-24`):

```cmake
addtest(pubsub_graphsync_test
    pubsub_graphsync_test.cpp
)

target_include_directories(pubsub_graphsync_test PRIVATE ${AsyncIOManager_INCLUDE_DIR})

target_link_libraries(pubsub_graphsync_test
    genius_node_test
	p2p::p2p_logger
	logger
)

if(MSVC)
    target_link_options(pubsub_graphsync_test PUBLIC /WHOLEARCHIVE:$<TARGET_FILE:genius_node_test>)
elseif(APPLE)
    target_link_options(pubsub_graphsync_test PUBLIC -force_load "$<TARGET_FILE:genius_node_test>")
else()
    target_link_options(pubsub_graphsync_test PUBLIC
        "-Wl,--whole-archive"
        "$<TARGET_FILE:genius_node_test>"
        "-Wl,--no-whole-archive"
    )
endif()
```

New entry: `addtest(graphsync_dagsyncer_test fake_graphsync.cpp graphsync_dagsyncer_test.cpp)` + the same `target_link_libraries` / whole-archive closure block (copy verbatim, target name swapped). `addtest()` auto-links `gtest_main`/`gmock_main`, emits xunit XML, sets TIMEOUT 600, and copies `vulkan-1.dll` on Windows — never hand-roll any of that (`SuperGenius/cmake/functions.cmake:8-60`).

**4. Assertion style — `ASSERT_WAIT_FOR_CONDITION` for the rare real-time waits** (`SuperGenius/test/testutil/wait_condition.hpp:76-102` + usage at `globaldb_erase_test.cpp:150-155`):

```cpp
            ASSERT_WAIT_FOR_CONDITION(
                [&] { return from_host->connectedness( to_info ) == libp2p::Host::Connectedness::CONNECTED; },
                std::chrono::seconds( 10 ),
                "redelivery nodes form one connected libp2p pair",
                nullptr );
```

Most unit scenarios assert synchronously against the fake's scripted state and `ManualClock` — the only real-time costs are the zombie test's one ~20 s budget expiry and the unfetchability guard's ~4-5 s suppression/ladder waits (documented, accepted; sequence those cases last).

---

### `SuperGenius/test/src/crdt/globaldb_reliability_test.cpp` (NEW — multi-node fleet test; name planner's discretion)

**Analog (copy verbatim):** `SuperGenius/test/src/crdt/globaldb_erase_test.cpp` — the D-09 fleet pattern, including the node recipe, connection wait, and teardown order.

**1. `makeNode` — the full per-node recipe** (`globaldb_erase_test.cpp:165-216`):

```cpp
        EraseNode makeNode( const std::string &basePath, bool start )
        {
            EraseNode node;
            node.basePath = basePath;

            sgns::crdt::KeyPairFileStorage keyStore( basePath + "/key" );
            auto                           keyPair = keyStore.GetKeyPair().value();
            node.pubsub                            = std::make_shared<sgns::ipfs_pubsub::GossipPubSub>( keyPair );
            const std::string listenIp             = "0.0.0.0";
            const auto        startError           = node.pubsub->Start( 0, {}, listenIp, { "127.0.0.1" } ).get();
            EXPECT_FALSE( startError ) << "Could not start GlobalDB test node: " << startError.message();
            if ( startError )
            {
                return node;
            }

            // GraphSync writes to libp2p streams from its scheduler thread, and libp2p
            // is single-threaded per host, so the scheduler has to run on the host's
            // io_context. A private one here races yamux's WriteQueue.
            auto io        = node.pubsub->GetAsioContext();
            auto scheduler = std::make_shared<libp2p::basic::SchedulerImpl>(
                std::make_shared<libp2p::basic::AsioSchedulerBackend>( node.pubsub->GetAsioContext() ),
                libp2p::basic::Scheduler::Config{ std::chrono::milliseconds( 100 ) } );
            auto graphsyncnetwork = std::make_shared<sgns::ipfs_lite::ipfs::graphsync::Network>( node.pubsub->GetHost(),
                                                                                                 scheduler );
            auto generator        = std::make_shared<sgns::ipfs_lite::ipfs::graphsync::RequestIdGenerator>();

            auto globaldb_ret = sgns::crdt::GlobalDB::New( io,
                                                           basePath + "/CommonKey",
                                                           node.pubsub,
                                                           sgns::crdt::CrdtOptions::DefaultOptions(),
                                                           graphsyncnetwork,
                                                           scheduler,
                                                           generator );
            ...
            node.db = std::move( globaldb_ret.value() );

            if ( start )
            {
                node.db->Start();
            }
            return node;
        }
```

Load-bearing details (do not "improve"): `Start( 0, {}, "0.0.0.0", { "127.0.0.1" } )` — wildcard bind + advertised 127.0.0.1 so pubsub broadcasts carry a routable PeerInfo; scheduler built on the pubsub's asio context. Base dirs under the binary's directory via `boost::dll::program_location().parent_path()` + per-test-name suffix + `sgns::test::removeAllWithRetry( basePath )` (`addNode`, `:107-115`). The `EraseNode` struct itself (move-only, `pubsub` + `db` members, `:93-105`) is the node-holder shape.

**2. `connectNodes` — one-direction dial + connectedness wait** (`globaldb_erase_test.cpp:135-163`):

```cpp
        /// Dials @p to_idx from @p from_idx (ONE direction only: two dials
        /// inside the same gossip heartbeat collide on the shared source
        /// tuple, the multi_node_finality_fault_test ConnectAndWaitForPeers
        /// lesson) and waits for a connected host pair.
        void connectNodes( size_t fromIdx, size_t toIdx )
        {
            ...
            auto &from = nodes_[fromIdx];
            auto &to   = nodes_[toIdx];
            ASSERT_TRUE( from.pubsub && to.pubsub );
            from.pubsub->AddPeers( { to.pubsub->GetInterfaceAddress() } );
            auto from_host = from.pubsub->GetHost();
            auto to_info   = to.pubsub->GetHost()->getPeerInfo();
            ASSERT_WAIT_FOR_CONDITION(
                [&] { return from_host->connectedness( to_info ) == libp2p::Host::Connectedness::CONNECTED; },
                std::chrono::seconds( 10 ),
                "redelivery nodes form one connected libp2p pair",
                nullptr );
        }
```

**3. Teardown order — collection destructor + `stopGlobalDBNode`** (`globaldb_erase_test.cpp:216-230` + `SuperGenius/test/testutil/globaldb_node_shutdown.hpp:13-37`):

```cpp
        ~EraseNodeCollection()
        {
            for ( auto &node : nodes_ )
            {
                // Always clear the interruption seam before teardown: a hook
                // left armed from a failed case must never leak further.
                sgns::crdt::GlobalDB::SetEraseInterruptHookForTest( nullptr );
                sgns::test::stopGlobalDBNode( node.db, node.pubsub );
            }

            nodes_.clear();
        }
```

```cpp
    inline void stopGlobalDBNode( std::shared_ptr<crdt::GlobalDB> &db,
                                  const std::shared_ptr<ipfs_pubsub::GossipPubSub> &pubsub )
    {
        // PubSub drops its context in Stop(), but GraphSync retains host sockets
        // until the database is released. Keep their reactor alive through both.
        const auto contextKeepalive = pubsub ? pubsub->GetAsioContext() : nullptr;
        if ( db )
        {
            // Drain CRDT workers before PubSub releases its publishing state.
            db->ShutdownNow();
        }
        if ( pubsub )
        {
            // Late stream completions borrow GraphSync's scheduler. Retain the
            // database (and scheduler) until the networking thread has joined.
            pubsub->Stop();
        }
        db.reset();
    }
```

**4. Suite scaffold** — soralog `SetUpTestSuite` + `WAIT_TIMEOUT` (25 s) constants (`globaldb_erase_test.cpp:55-84`, `:231-244`); CID fabrication helper `makeUnseenCid` (`:76-84`) is the shape for fabricating the undialable peer's test CIDs; fabricated routes per D-08 go through the public `AddRoute(cid, fabricatedPeerId, fabricatedMultiaddress)`.

**5. Registration — join the existing fleet binary** (`SuperGenius/test/src/crdt/CMakeLists.txt:49-56`):

```cmake
addtest(globaldb_integration_test
    globaldb_integration.cpp
    globaldb_erase_test.cpp
)


target_link_libraries(globaldb_integration_test
    crdt_globaldb
)
```

Add the new file to the `addtest(globaldb_integration_test ...)` source list (matches RESEARCH.md's verified build command `--target globaldb_integration_test`). Fleet assertions reach the dagsyncer through the new `GlobalDB::GetDagSyncer()` accessor.

---

## Shared Patterns

### Concurrency: one map + one mutex + self-locking leaf helpers
**Source:** `SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp:1137-1160` (excerpt in the dagsyncer.cpp assignment above); member layout at `graphsync_dagsyncer.hpp:281-298`.
**Apply to:** the new attribution map, the new stats table, and every new helper that touches them. Rules: one mutex per map; helpers lock exactly their own map's mutex and do nothing else under it; NEVER hold two of `registry_`/`routing_`/`blacklist_`/`cid_failures_`/`request_status_`/`attribution_`/`peer_stats_` simultaneously; no callbacks (`AddRoute`, `BlackListPeer`, `RecordSuccessfulConnection`) or logging-heavy work under a lock. Both `getNode` (single DAG worker, `crdt_datastore.hpp:663`) and `BlockReceivedCallback` (libp2p io thread) mutate the new maps.

### Error handling: `outcome::result<T>` + extended error category
**Source:** `OUTCOME_CPP_DEFINE_CATEGORY_3` at `graphsync_dagsyncer.cpp:30-52`; enum at `graphsync_dagsyncer.hpp:44-53`.
**Apply to:** every new failure mode (`ALL_ROUTES_EXHAUSTED`, `IN_FLIGHT_BLOCKED`) — new enum value + category case + Doxygen `///<`. Never overload an existing value's meaning; return `outcome::failure(Error::...)` distinct from budget expiry per D-02.

### Injectable clock (trailing defaulted ctor parameter)
**Source:** `SuperGenius/src/coinprices/PriceRetryPolicy.hpp:59-69` (production form); `test/src/price_manager/price_manager_test.cpp:186-211` and `test/src/price_facade/price_facade_test.cpp:228-241` (test form).
**Apply to:** `GraphsyncDAGSyncer`'s new `SteadyClockFn` parameter and every decay/retention/rollup test. Only NEW timing state reads through it; existing blacklist/cid-failure/getNode-budget clocks stay untouched (research scope discipline).

### RAII guard for process-global test seams
**Source:** `multi_node_finality_fault_test.cpp:1618-1633` (exact seam + flat-0 restore); `transaction_manager_pending_lifecycle_test.cpp:1049-1071` (ctor-set/dtor-restore).
**Apply to:** `blacklist_backoff_guard.hpp` AND every new test that touches `SetBlacklistBackoffTimeoutForTest` — including the unfetchability-guard unit test and the fleet's bounded-dials-to-dead-peer scenario.

### GossipPubSub fleet recipe (D-09)
**Source:** `globaldb_erase_test.cpp:165-216` (makeNode), `:135-163` (connectNodes), `:216-230` + `globaldb_node_shutdown.hpp:13-37` (teardown).
**Apply to:** the new fleet test verbatim — `Start(0, {}, "0.0.0.0", {"127.0.0.1"})`, one-direction `AddPeers` + 10 s `connectedness` wait, `stopGlobalDBNode` order. Embraced side effect: route lists may contain 127.0.0.1 (fast dial rejection = free failover exercise) — never treat as a bug.

### Waiting: `ASSERT_WAIT_FOR_CONDITION` (10 ms poll, caller source location)
**Source:** `SuperGenius/test/testutil/wait_condition.hpp:76-102`; usage `globaldb_erase_test.cpp:150-155`.
**Apply to:** all real-time waits in new tests (host startup futures, connectedness, convergence). Never ad-hoc sleep loops; never wall-clock assertions for decay/ladder logic (use `ManualClock` + counter/state asserts).

### Test registration: `addtest()` (never hand-rolled)
**Source:** `SuperGenius/cmake/functions.cmake:8-60` + `SuperGenius/test/src/graphsync/CMakeLists.txt:1-24`.
**Apply to:** `graphsync_dagsyncer_test` (new target in test/src/graphsync) and the fleet file (appended to `globaldb_integration_test`). Whole-archive link closure for `genius_node_test` on MSVC/Apple/Linux per the existing block.

### Doxygen on new public interfaces
**Source:** `graphsync_dagsyncer.hpp:163-175` (`StageBlockRemoval` block — multi-paragraph rationale style); `:176-193` (test-seam doc); `crdt_custom_dagsyncer.hpp:74-87` (double's scripting-surface doc).
**Apply to:** every new public method (`GetDagSyncer`, `GetSyncHealth`, snapshot accessors, `FakeGraphsync` scripting surface) — `@brief`/`@param`/`@return`/`@note` per project convention.

---

## No Analog Found

Sub-patterns with no close in-repo match (planner: use the RESEARCH.md-specified design verbatim — it carries the exact code shape):

| Sub-pattern | File | Role | Reason / RESEARCH.md fallback |
|-------------|------|------|-------------------------------|
| `std::stable_sort` advisory ordering call | `graphsync_dagsyncer.cpp` (after `:247`) | service logic | No `stable_sort` usage exists anywhere in `SuperGenius/src/crdt` (verified by grep, empty). Closest in-file order manipulation is `MoveRoutePeerToFront`'s find/erase/insert under `routing_mutex_` (`:1094-1120`); `<algorithm>` is already included (`:10`). Use RESEARCH.md Pattern 4's exact call (score-descending comparator over the LOCAL route-key copy). |
| Pure (non-mutating) blacklist snapshot accessor | `graphsync_dagsyncer.hpp/.cpp` | service accessor | Every existing blacklist read (`IsOnBlackList`) mutates on expiry — that is precisely the P13 defect being avoided. The lock-and-copy-without-side-effects SHAPE exists (`GetJobStatus`, `crdt_datastore.cpp:2340-2356`); the `BlacklistSnapshot` struct + computed `backoff_timeout_ms` is fully specified in RESEARCH.md Code Examples. |
| Attribution arm/generation state machine | `graphsync_dagsyncer.hpp/.cpp` | service logic | Structurally new (no existing per-CID request→peer map). The concurrency envelope (map + mutex + self-locking leaf helpers) has the exact in-file analog (`cid_failures_`, `:1137-1160`); arm rule, generation guard, and teardown sites are fully specified in RESEARCH.md Pattern 2 with verified anchors. |

---

## Metadata

**Analog search scope:** `SuperGenius/src/crdt/**` (graphsync_dagsyncer, crdt_datastore, globaldb), `SuperGenius/src/coinprices/`, `SuperGenius/test/src/{graphsync,crdt,account,blockchain,price_manager,price_facade}/`, `SuperGenius/test/testutil/`, `SuperGenius/cmake/functions.cmake`, `thirdparty/ipfs-lite-cpp/ipfs_lite/ipfs/graphsync/` (interface contract only, read-only).

**Files read:** 16 direct reads (graphsync_dagsyncer.hpp/cpp, crdt_datastore.hpp/cpp, globaldb.hpp/cpp, crdt_custom_dagsyncer.hpp/cpp, globaldb_erase_test.cpp, crdt_erase_test.cpp, pubsub_graphsync_test.cpp, multi_node_finality_fault_test.cpp, transaction_manager_pending_lifecycle_test.cpp, price_manager_test.cpp, price_facade_test.cpp, PriceRetryPolicy.hpp, globaldb_node_shutdown.hpp, wait_condition.hpp, graphsync.hpp, both test CMakeLists + functions.cmake); ~10 targeted greps for exact line anchors and analog discovery (RAII guards, injected clocks, stable_sort).

**Line anchors:** all excerpt line numbers re-verified in the working tree this session (2026-12-11) via grep; they match RESEARCH.md's verified anchors.

**Tracked-source note:** no mirror paths emitted; all analogs are canonical source-tree files. Git verification commands were not run in this session (prohibited by host environment rules for this mapper); the orchestrator's commit pass is the natural checkpoint.

**Pattern extraction date:** 2026-12-11
