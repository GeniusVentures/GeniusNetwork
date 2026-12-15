# D-17 Flaky-Class Audit — Scoped-Suite Sweep Classification

**Phase:** 02-testing-integration-hardening (plan 02-01, Task 2)
**Date:** 2026-12-15
**Scope (D-17):** the milestone surface only — Phase 1's tests plus any scoped-suite test that touches blacklist/backoff timing or multi-node fixtures (SC#2's named classes). NOT a full-suite de-flaking pass.

**Post-Task-1 state:** the blacklist/CID-failure timestamp migration (SuperGenius commit `e6e77cad0`, 02-01 Task 1) moved the four expiry sites in `graphsync_dagsyncer.cpp` (AddToBlackList/IsOnBlackList ms epoch; RecordCIDFailure/HasRecentCIDFailure s epoch) onto the injected steady clock, making every expiry decision ManualClock-controllable in the fake-seam suites. Line numbers below are post-migration.

## 1. Milestone-surface sites (Phase 1's own tests) — classified

| File:line (post-Task-1) | Site | Class | Disposition |
|---|---|---|---|
| `test/src/graphsync/graphsync_dagsyncer_test.cpp:101` | `waitUntil` 5 ms poll, deadline-capped (`steady_clock` deadline) | wait-for-condition | **compliant** — bounded poll on a scenario predicate, never a timing assertion |
| `test/src/graphsync/graphsync_dagsyncer_test.cpp:1009/:1013` (LadderEscalationEverConnected, starts :989) | former 150 ms margin sleep ("hold the renewed window past the override before the fetch starts") | wall-time margin aligned to the flat 100 ms backoff override | **REMOVED by Task 1 commit `e6e77cad0`** — replaced by the paired `clock_.advance(150ms)` idiom (release + expiry-bump clearance) |
| `test/src/graphsync/graphsync_dagsyncer_test.cpp:1161/:1166` (ZombieLateDeliveryCreditsArmingPeer, starts :1145) | former 150 ms margin sleep ("Past the expiry-bump the passing poll just wrote") | same | **REMOVED by Task 1 commit `e6e77cad0`** — same paired-advance conversion |
| `test/src/graphsync/graphsync_dagsyncer_test.cpp:1863` | 1 ms sleep pacing the concurrent-mutation hammer | log-volume pacing only | **benign — kept, documented in-file** ("Paced only to bound the debug-log volume"); not an assertion on time |
| `test/src/crdt/crdt_datastore_sync_health_test.cpp:106` | `waitUntil` 5 ms poll | wait-for-condition | **compliant** |
| `test/src/crdt/crdt_datastore_sync_health_test.cpp:480` (RollupEmitsOnCadence tail) | 1300 ms sleep proving NO third rollup fires while the clock stays frozen | frozen-clock negative assertion (absence proof) | **benign — kept, documented in-file** ("Cadence honored: with the clock frozen again, several more worker ticks emit NO third rollup"); only flaky if the rollup cadence itself is broken, which is the point |
| `test/src/crdt/crdt_datastore_sync_health_test.cpp:521/:528` (GetSyncHealthPureSnapshot, starts :490) | former 150 ms margin sleep ("Past the expiry-bump the passing poll just wrote") | wall-time margin on blacklist expiry under the flat override | **REMOVED by Task 1 commit `e6e77cad0`** — paired-advance conversion; the second advance re-opens the observer-effect window the sleep used to open |
| `test/src/crdt/globaldb_reliability_test.cpp` (whole file) | zero `sleep_for` (verified by grep this session); all waiting via `ASSERT_WAIT_FOR_CONDITION` with 25 s bounds | wait-for-condition | **compliant — the SC#2 end-state shape** (OS-assigned ports + fabricated undialable route + documented teardown) |

**Release-dependent guard sites converted to clock advances by Task 1** (their release previously rode wall time — the getNode wait loop's ~100 ms CV polls): RecoveryRetryDeliveryCreditsChildRoutes (advance before the fetcher spin), OrderingPrefersProvenPeer, UnknownPeerRanksBetweenBadAndGood, OrderingSortConsumesSingleSnapshot (all three sections), and SoleRouteBlacklistedPeerStillFetchable — the latter's two layers (flat 100 ms backoff release, then the 4 s CID-suppression elapse) both advance the injected clock, eliminating its former ~4-6 s real-time cost (observed post-migration: 359 ms total). The one remaining real-time exception, by design: ZombieLateDeliveryCreditsArmingPeer keeps its real ~20 s `kTotalFetchTimeout` budget expiry (the budget time source is deliberately untouched — observed 20.5 s in the Task 1 gate run).

## 2. Pre-existing scoped-suite sites — triaged per D-17 (NOT fixed, out of SC#2's named classes)

| File:line | Site | Class | Triage |
|---|---|---|---|
| `test/src/crdt/globaldb_erase_test.cpp:1007` / `:1444` | 8 s / 6 s `sleep_for` | multi-node fixture convergence pacing (pre-existing) | plain pre-convergence waits before bounded predicates; not blacklist/backoff timing; **documented baseline, out of class** |
| `test/src/crdt/crdt_atomic_transaction_test.cpp:75` | 50 ms `sleep_for` | small fixture pacing | **benign, out of class** |
| `test/src/crdt/crdt_datastore_test.cpp:1046` / `:1064` | 10 ms / 50 ms polls inside deadline-bounded loops | wait-for-condition | **compliant** |
| `test/src/blockchain/multi_node_finality_fault_test.cpp:1056` | 300 ms `sleep_for` between `AddPeers` staging rounds | multi-node fixture staging (rationale documented in-file: "the colliding simultaneous open never forms") | **documented staging discipline, out of class** |
| `test/src/blockchain/multi_node_finality_fault_test.cpp:1626-1632` | `SetBlacklistBackoffTimeoutForTest( 100 )` + local-struct `BlacklistBackoffOverrideGuard` whose destructor restores 0 | backoff override with RAII restore | **already compliant — the audit's reference shape** (the Phase-1-research P14 leak class is fixed here; no action) |
| `pubsub_graphsync_test.cpp`, `account_messenger_test.cpp` | zero `sleep_for` matches | — | clean |

## 3. Multi-node fixture discipline record (D-09/D-19)

- **crdt/graphsync suites:** every GossipPubSub host starts with `Start( 0, ... )` — OS-assigned ports. A `Start( <nonzero>` sweep over `test/src/crdt` + `test/src/graphsync` returns one textual match, `globaldb_erase_test.cpp:678` `restartNodePendingStart( 1 )`, which is a node-index argument to a fixture helper, not a listen port.
- **multi-node finality suite:** pinned-unique ports 54301-54304, 54401-54404, 54501-54504, and the 546xx family (54601/54611/54621/54631/54641 + the runner's `kPorts{54631,54632,54633,54634}` at `multi_node_finality_fault_runner.cpp:22`), guarded by a `ReservePorts` bind-probe for collision detection — all outside the production 40001-40301 band.
- **unit fake-seam suites:** fabricated route addresses on the never-dialed `/ip4/10.11.12.13` seam use ports 4401-4407 / 4601-4610 (`makeAddresses` sites in both fixtures) — outside the band, never bound, never dialed.
- **fleet (GlobaldbReliabilityTest):** the fabricated undialable address is `/ip4/127.0.0.2/tcp/9` (`makeUnroutableAddress`, `globaldb_reliability_test.cpp:103-109`) — port 9 (discard), deliberately never a production band nor a listening port; the fast deterministic loopback refusal is the D-08/D-09 shape the fleet embraces.

## 4. Documented teardown orders (SC#2 fixture-discipline clause)

- **graphsync fixture** (`test/src/graphsync/graphsync_dagsyncer_test.cpp:195`, `TearDown`): dagsyncer `Stop()` FIRST (any stray wait loop exits before the graphsync/host members it talks to go away), then `dag_syncer_.reset()`, fake reset, pubsub `Stop()` LAST.
- **sync-health fixture** (`test/src/crdt/crdt_datastore_sync_health_test.cpp:227`, `TearDown`): `crdt_datastore_->Close()` (stops the DAG workers AND the dagsyncer via `CancelAndCloseNow`) → `dag_syncer_->Stop()` → reset fake/sender/broadcaster → `pubsub_->Stop()` → `db_ = nullptr` last.
- **fleet** (`test/src/crdt/globaldb_reliability_test.cpp:271-275`, `~NodeCollection`): `sgns::test::stopGlobalDBNode` per node (the D-09 teardown order), stopping each node's db and pubsub in the collection's destructor.

## 5. D-19 port-context gate — result

The whole-tree sweep over `SuperGenius/test/src` (193 tracked .cpp/.hpp files across 52 subdirectories — the bridge_race incident proves whole-tree is the right scope, since that suite lives outside crdt/graphsync) with the four port-context regexes (multiaddress literals in the band, `Start()` listen ports, `makeAddresses()` arguments, port-named assignments) reports **matches: 0**. The captured output — command, files scanned, match count, provenance — is committed at `evidence/port-gate-sweep.txt`.

The production band reference is `GeniusNode.cpp:375` (`InitNetwork( 40001, ... )` — the seed expands to [40001, 40301] via `GenerateRandomPort` base+300), documented at `network_config_precedence_test.cpp:84` and `bridge_race_fixture.hpp:334-336` (the latter also records the incident class: "40041+i was a *seed*, not a port — GenerateRandomPort() expanded it to 40041-40351, which overlaps both the kernel ephemeral pool and the production default band").

**Known false-positive contexts excluded by the gate's regex design** (documented so a future tightening does not re-litigate): `std::chrono::milliseconds( 40000 )` timeouts (`account_management_test.cpp:402`, `processing_multi_test.cpp:299/:375`, `processing_nodes_test.cpp:577`, `child_tokens_test.cpp:642`), large numeric literals (`184467440737…`), hex-string fixtures, and comments that document the band itself (`network_config_precedence_test.cpp:84`, `bridge_race_fixture.hpp:334-336`, `graphsync_dagsyncer_test.cpp:1044` "40000 > 30000").

**Gate shape (D-19):** audit + this plan-verification sweep only. No port-allocation helper was built, no gate script was committed — D-09's OS-assigned wildcard-bind pattern stays the rule. A standing grep-gate script (ctest-registered or CI-side) is offered to the operator as optional follow-up hardening if durable enforcement is wanted ("Gates, not promises" — the committed-script alternative is explicitly NOT built in this plan, per D-19's no-helper rule).
