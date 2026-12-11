# Pitfalls Research: DAG Sync Reliability with Undialable Peers

**Domain:** Peer-reliability tracking and provider failover ordering in a live CRDT DAG syncer (GraphsyncDAGSyncer + CrdtDatastore + vendored ipfs-lite-cpp graphsync)
**Milestone:** v2.4 "DAG Sync Reliability with Undialable Peers" (workstream `dagsync-reliability`)
**Researched:** 2026-12-11
**Confidence:** HIGH for code-cited findings (all claims below were verified by reading `SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp`, `graphsync_dagsyncer.hpp`, `SuperGenius/src/crdt/impl/crdt_datastore.cpp`, `SuperGenius/src/crdt/globaldb/pubsub_broadcaster_ext.cpp`, `thirdparty/ipfs-lite-cpp/ipfs_lite/ipfs/graphsync/**`, and the cited tests). MEDIUM for external-pattern claims (go-libp2p-pubsub scoring verified against `score_params.go` source fetched 2026-12-11; bitswap session patterns from training data, flagged inline).

**How to read phase references below:** no roadmap exists yet (STATE.md: "Defining requirements"). Phase names are functional: *Credit phase* (plumb serving peer into BlockReceivedCallback), *Ordering phase* (per-peer reliability stats ordering routes), *Observability phase* (sync-failure job accounting), *E2E phase* (multi-node fleet validation). The pitfall-to-phase mapping at the end recommends an ordering.

---

## Critical Pitfalls

### Pitfall 1: Miscredited success fabricates connection history — the 86 dials/hour mechanism

**What goes wrong:**
`GraphsyncDAGSyncer::BlockReceivedCallback` (graphsync_dagsyncer.cpp:641) has no sender identity, so it guesses the serving peer with `GetRoute(cid)`, which returns the **first** entry of the CID's route list (graphsync_dagsyncer.cpp `GetRoute`, iterating `routeKeys` in order). Under failover (dead peer A first in the list, live peer B actually serving), every block that B delivers credits **A** with `RecordSuccessfulConnection(A)` (graphsync_dagsyncer.cpp:641-725). That call does two things to A's blacklist entry: resets `failures = 0` and sets `ever_connected = true`.

`ever_connected` is the discriminator between the two backoff ladders in `getBackoffTimeout` (graphsync_dagsyncer.cpp:916): ever-connected peers escalate 5s→30s cap; never-connected peers escalate 10s→**30-min** cap. A misattributed success flips an undialable, never-connected peer onto the short ladder permanently. Each subsequent real dial failure starts the ladder over at 5s. Result: a flat 5-30s retry cadence against a dead peer — the measured **86 dials/hour on a 15-40s cadence vs proper 30-min escalation for its siblings** in the milestone context. The miscredit doesn't just reset a counter; it falsifies a connection-history fact.

**Why it happens:**
The graphsync layer knows the sender — `GraphsyncImpl::onBlock(const PeerId &from, ...)` (graphsync_impl.cpp:223) — but the `BlockCallback` type is `std::function<void(CID, common::Buffer)>` (graphsync.hpp:90) and drops `from` at the last hop (graphsync_impl.cpp:268: `block_cb_(cid, std::move(data))`). The credit bug was born from an assumption comment in `BlockReceivedCallback`: `"//I don't think it should ever land here"` guarding the blacklisted-peer branch — written assuming the route-guess was the serving peer, which it demonstrably is not under failover.

**How to avoid:**
Plumb `from` through the vendored callback (change `BlockCallback` to take the PeerId — see Pitfall 16 for the branch/build logistics) and credit only the actual sender. Guard rails while you're in there: `RecordSuccessfulConnection` should only set `ever_connected = true` on evidence of a *dialed* connection (the getNode wait-loop paths already credit the dialed peer correctly — `RecordSuccessfulConnection(peerID)` in the COMPLETED and request-not-found branches), never from push-path block arrival alone. A push-path block proves the peer *served data*, not that *we dialed it* — consider a separate `served_data` fact distinct from `ever_connected` so block-relay credit can't fabricate dial history.

**Warning signs:**
- Dial rate to a known-dead peer is flat (no exponential growth) — the ladder is being reset every cycle.
- `Recorded successful connection for peer X` log lines for a peer whose address is known-undialable.
- Blacklist entries for undialable peers showing `ever_connected = true` (inspect `blacklist_` in a debugger or add a dump accessor).

**Phase to address:** Credit phase — this is the milestone's target bug; the fix must ship with a counter proving the dial rate dropped (see Pitfall 12).

---

### Pitfall 2: Misattribution is self-reinforcing through route inheritance

**What goes wrong:**
The miscredited peer is not just credited for one CID. `BlockReceivedCallback`'s guessed-`peerID` branch also calls `AddRoute(child_cid, guessedPeer, address)` for **every link** of the received block (graphsync_dagsyncer.cpp:719-722), and `CrdtDatastore` separately calls `InheritRoutes(parent, child)` (crdt_datastore.cpp:418, 434), copying parent route order onto children. So one miscredited block seeds the wrong peer as the *first* route for an entire subtree. The next block for any of those children guesses `GetRoute` again → first entry is the same wrong peer → credit + more child routes. The error compounds: dead peer A ends up as preferred route for CIDs it never served and cannot serve, and every arrival re-arms the loop.

**Why it happens:**
Route lists are ordered (insertion order + `MoveRoutePeerToFront` on loop-observed success), and the guess reads the first entry. Miscredit writes new first entries. Once the loop starts it has no correcting feedback — the only true correction (`MoveRoutePeerToFront(cid, actuallyDialedKey)` in the getNode loop) happens for the directly requested CID, not for the children the push path routes.

**How to avoid:**
Fix attribution at the source (Pitfall 1). Additionally, when the sender peer of a block is *not* in the route list for that CID, add it (a real server is the strongest route evidence there is) rather than only trusting the guessed entry. Never add routes for a guessed peer under failover conditions. Test with an explicit two-peer scenario asserting the dead peer's route position never advances and its blacklist entry never gains `ever_connected`.

**Warning signs:**
- Route lists for child CIDs dominated by a peer that never answered a request.
- After killing the correct provider in a test, sync still "succeeds" while crediting the wrong peer (silent because both are alive in the test — see Pitfall 14).

**Phase to address:** Credit phase (same change, same tests).

---

### Pitfall 3: The callback boundary drops sender identity — relayed and unsolicited blocks

**What goes wrong:**
Beyond the first-route guess, two misattribution classes hide in the same missing field. (a) *Relayed blocks:* a responder's message can carry blocks for multiple CIDs; the network layer "attributes every block in a message to the first block's CID, so when one message carries responses for several requests the block's own CID is the real root for all but the first; fall back to it" (graphsync_impl.cpp:227-231 comment). The serving peer for such a block is the message sender, not whatever peer happens to be first in that CID's route list — which may be a third peer added via `InheritRoutes` or pubsub announcement. (b) *Unsolicited blocks:* `onBlock` fires for blocks "the request grabs other blocks as well" (graphsync_impl.cpp:259) and for in-flight data from requests the SuperGenius side has already given up on (the subscription cancel does not stop responder message processing). These arrive with a real `from` peer that may not be in any route list — under the current guess, some unrelated peer gets credit.

**Why it happens:**
Every layer below the boundary has the peer: `peer_context.cpp:698` calls `fb.onBlock(peer, root_cid, cid, bytes)`; `onBlock`'s signature has `from`; then `block_cb_` throws it away. The information exists and is discarded one call before its only consumer.

**How to avoid:**
Extend the callback signature to carry `from` (and consider `root_cid` too — it disambiguates the multi-request message case). In the dagsyncer, split handling: blocks whose `from` matches the in-flight request peer get full credit; blocks with unknown `from` get data-stored but **no peer credit and no route mutation** (or a weak "served" signal only). Design the "unknown sender" case explicitly — silently guessing is exactly the current bug.

**Warning signs:**
- Credit log lines for peers that have no graphsync request outstanding.
- Tests where the responder is a third node not in the route list.

**Phase to address:** Credit phase.

---

### Pitfall 4: Announcement is not serving capability

**What goes wrong:**
Routes are populated from pubsub broadcasts: `PubSubBroadcasterExt::AddMultiCIDInfo` calls `dagSyncer_->AddRoute(cid, peer_id, addr_vector)` (pubsub_broadcaster_ext.cpp:641) for the peer that *announced* the CID. In the staging fleet (5 nodes, star topology, one open port), leaf nodes announce CIDs but are undialable — the route list for every announced CID contains an undialable provider by construction. If the new reliability stats treat "has route" as "can serve", undialable announcers poison ordering forever; worse, `routing_` grows without bound for every announcing peer×CID (already filed as deferred 13-REVIEW F-1: unbounded `routing_` accumulation, no eviction path).

**Why it happens:**
The system has exactly one provider-discovery signal (broadcasts), and it conflates possession-announcement with reachability. There is no bitswap-style "query then verify" step before trusting a provider.

**How to avoid:**
Keep announcement → route (it's the only discovery mechanism — the BlackListPeer "routes are kept" lesson forbids erasing), but make reliability stats *evidence-based only*: a peer's reliability starts unknown and is updated by dial outcomes and served blocks, never by announcements. Ordering should treat unknown peers as neutral (middle of the pack), not unreliable — see Pitfall 5.

**Warning signs:**
- Route lists where most entries are known-undialable addresses.
- Stats showing "providers" that have zero dial attempts recorded.

**Phase to address:** Ordering phase (stats design); the F-1 eviction question should be flagged for deeper research in the same phase.

---

### Pitfall 5: Reputation cold-start — pure exploitation starves new and recovering peers of evidence

**What goes wrong:**
If route ordering is strict by reliability score, a peer with no history (new node, restarted node, freshly-healed partition) has no score and is ranked last. It therefore never gets dialed, never accrues positive evidence, and stays last forever — deadlock of the reputation system. In the current code the blacklist backoff expiry is the *only* exploration mechanism: `IsOnBlackList` deliberately flips to false when the timeout expires and permits a retry ("Peer {} blacklist timeout expired, allowing retry (attempt {}, failures {})"). A second, independent suppression layer (a low score that also skips peers) compounds with the blacklist and can make a CID unfetchable even when routes exist — the exact failure the `CID_FAILURE_SUPPRESSION` comment guards against: "when the failing peer is the only route (common in small meshes), a long suppression makes the CID unfetchable for the whole window even after the peer recovers" (graphsync_dagsyncer.hpp, `CID_FAILURE_SUPPRESSION{4}` rationale).

**Why it happens:**
Exploit-only ordering is locally optimal. The existing system avoids it by accident (move-to-front + short suppressions), and the go-libp2p-pubsub scoring system avoids it deliberately with bounded positive scores, decay, and `OpportunisticGraftThreshold` (a small *positive* score threshold that triggers grafting under-represented peers back into the mesh — score_params.go, fetched 2026-12-11).

**How to avoid:**
- Order unknown-reliability peers neutrally (above known-bad, below proven-good).
- Keep the blacklist-expiry retry as the mandatory exploration probe; never let stats-based ordering *skip* a peer the blacklist has already released.
- Preserve the invariant already documented in the header: every suppression window must stay strictly shorter than the failed-root retry cadence (CID_FAILURE_SUPPRESSION=4s vs the 5s-base-doubling-to-60s root retry ladder — graphsync_dagsyncer.hpp comment). Any new stat-driven skip must obey the same bound or local retries no-op.
- Consider a periodic "probe the second-best peer" cadence (bounded exploration), or probabilistic selection among top-N rather than argmax.

**Warning signs:**
- A newly added dialable node receives zero dials for CIDs it announces.
- Route ordering unchanged for hours despite fleet state changes.

**Phase to address:** Ordering phase.

---

### Pitfall 6: Stale stats never decay; successes no-op for unknown peers; partition healing

**What goes wrong:**
Three lifecycle bugs to avoid replicating. (a) *Asymmetric update:* `RecordSuccessfulConnection` only mutates **existing** blacklist entries (`find` → no-op if absent, graphsync_dagsyncer.cpp:1033) — failures always create state, successes only edit it. Copy this asymmetry into new stats and a peer that fails once before ever succeeding carries permanent negative state. (b) *No decay:* current counters (`failures`, `cid_failures_` timestamps) have no time-decay — `cid_failures_` entries only age out when *checked* past `CID_FAILURE_SUPPRESSION` (4s, short by design), but `blacklist_` `failures`/`backoff_attempts` persist for the process lifetime and entries are never erased (noted in the WR-06 comment: "entries are never erased"). Peer-reliability stats without decay mean a peer that was slow yesterday is slow forever, and a peer that was good last month is good forever. (c) *Partition healing:* after a network partition, both sides hold stats reflecting the partition (peer X "failed" 200 times) rather than peer quality. When connectivity returns, X's stale failures suppress it exactly when you most need it.

**Why it happens:**
Every failure is recorded; nothing forgets. go-libp2p-pubsub solves this with `DecayInterval`/`DecayToZero` (counters decay linearly to 1% of value over the decay duration; default interval ≥1s) and `RetainScore` ("time to remember counters for a **disconnected** peer" — bounded retention after disconnect so reconnects don't inherit ancient history, but brief disconnects also don't wipe it) — score_params.go, verified.

**How to avoid:**
- EWMA or decayed counters for both positive and negative evidence, with a bounded retention after peer disconnect.
- Decay parameters chosen so a peer's score fully heals in minutes, not hours (the fleet is 5 nodes; there is no population to wait on).
- Make successes first-class (create/refresh entries) so positive evidence can outweigh stale negatives.
- On dial *success* (connection established), clear or heavily discount stale failure state — dial success is the strongest partition-healed signal available.

**Warning signs:**
- Stats map entries whose last-update timestamp is older than the fleet's uptime.
- A recovered node still ranked last after being demonstrably reachable.

**Phase to address:** Ordering phase (stats design).

---

### Pitfall 7: Wall-clock arithmetic in backoff and suppression state

**What goes wrong:**
The existing timing state mixes clock domains. Blacklist timestamps use `GetCurrentTimestampMs()` — **system (wall) clock** milliseconds (graphsync_dagsyncer.cpp:1078); `cid_failures_` uses `GetCurrentTimestamp()` — system-clock **seconds** (graphsync_dagsyncer.cpp:1086); the getNode budgets and failed-root retries use `steady_clock`. All the age comparisons are unsigned: `now - entry.timestamp > timeout` (IsOnBlackList), `failure_age > CID_FAILURE_SUPPRESSION` (HasRecentCIDFailure). An NTP step *backwards* makes the subtraction wrap to ~2^64 — every entry instantly "expired", blacklist and CID-suppression silently disabled. A step *forward* instantly stales every suppression. New per-peer reliability stats that copy the existing `GetCurrentTimestamp*` pattern inherit a silent corruption mode that no test will catch (test machines have stable clocks).

**Why it happens:**
Wall clock is the "obvious" timestamp; the bug only fires in production where NTP corrections happen.

**How to avoid:**
All new reliability/bookkeeping timestamps: `std::chrono::steady_clock` (the failed-root ladder already does — `ScheduleFailedRootRetryLocked` uses `steady_clock::now()`). Don't convert to unsigned deltas at storage; store time_points or compute with signed durations. Flag the existing wall-clock sites as a small hardening item to fix in the same phase that touches them (low cost, prevents flaky behavior in the field).

**Warning signs:**
- Blacklist behaving as if always-expired (or never-expiring) after a host clock adjustment.
- Any new code calling `GetCurrentTimestampMs()` for ordering/age logic.

**Phase to address:** Ordering phase (new stats) + a small hardening item wherever old sites are touched.

---

### Pitfall 8: Collapsing the blame taxonomy into one score

**What goes wrong:**
The current code has a deliberate three-tier blame taxonomy, each learned from a bug:
1. **Per-peer connectivity** (`blacklist_`): only connection-class failures (see Pitfall 9's exclusion rules) escalate the peer across all CIDs.
2. **Per-(peer, CID) content availability** (`cid_failures_`, 4s suppression): a peer that can't serve one CID is skipped for *that CID only* — one bad peer for one CID must not poison the peer.
3. **Per-CID last response code** (`request_status_`): distinguishes connectivity from content failures at decision time.

A single "reliability score" per peer merges these: a peer that legitimately pruned old data (light/archive node — rocksdb-backup v1.2 made pruning a real state) would look *unreliable* globally, when it is perfectly reliable for everything it still holds. The old unfetchable-CID and blacklist-everything bugs return in new clothes.

**Why it happens:**
One number is simpler to order by. The existing split looks redundant until the first peer with partial data appears.

**How to avoid:**
Keep all three granularities. Add the per-peer stat as a *fourth* signal (ordering hint), computed from dial outcomes and served blocks, and keep `cid_failures_` as the hard content-level suppression. Explicitly document (in code comments, mirroring the existing style) which signal decides what: blacklist = "skip dialing", CID failure = "skip this peer for this CID", reliability score = "order the rest".

**Warning signs:**
- Design docs describing a single scalar per peer.
- A test where a peer fails for one CID and its route position drops for unrelated CIDs.

**Phase to address:** Ordering phase (design gate before implementation).

---

### Pitfall 9: Bookkeeping artifacts classified as peer faults

**What goes wrong:**
Three existing paths blame peers for local state-machine artifacts — study them before adding new failure-recording sites, because each is a live misattribution mechanism the new stats will amplify:
- *Request-not-found → blacklist:* the getNode wait loop's "request state not found" branch calls `BlackListPeer(peerID)` (graphsync_dagsyncer.cpp, `Request state not found for CID {} from peer {}` path) — the request record *vanishing* (a bookkeeping outcome) escalates the peer on the **connection** ladder, even though nothing about the connection failed.
- *Zombie IN_PROGRESS blocks failover and blames the innocent peer:* `makeRequest` rejects a new request when `tracked_requests_[root_cid]` is IN_PROGRESS (graphsync_impl.cpp:117-126) — but tracked requests are keyed by CID only, survive the SuperGenius 20s `kTotalFetchTimeout` by 2-3 minutes (`kCleanupIntervalMs`=120000, `kRequestActivityTimeoutMs`=180000, graphsync_impl.hpp:112/115), and subscription cancellation does not remove them. After the loop gives up on dead peer A, the failover request to B is *rejected* (never sent), the loop then polls `getRequestState(cid)` which still returns A's stale IN_PROGRESS entry, waits until the total budget expires, and executes `RecordCIDFailure(B, cid)` — **B is blamed for a request that was never sent to it**.
- *Async rejection status lands on the wrong peer:* rejected requests notify `RS_REJECTED_LOCALLY` asynchronously (`LocalRequests::asyncNotifyRejectedRequests`, local_requests.cpp:108) through the `RequestProgressCallback` — which, like BlockCallback, carries no peer identity. `SetRequestStatus(cid, code)` is keyed by CID, so a rejection scheduled during peer A's attempt can be read and attributed during peer B's wait. The `RequestProgressCallback` signature has the same missing-sender problem as `BlockCallback`.

**Why it happens:**
Failure state is recorded at the point of *observation* (the wait loop) rather than the point of *causation* (the request), and request identity is CID-only at every boundary. `IsConnectionFailureStatus` (graphsync_dagsyncer.cpp:1187) shows the intended discipline — it deliberately excludes `RS_TIMEOUT` ("a timeout means the peer was slow to answer… Blacklisting on timeout excludes the peer for an escalating backoff (up to 30 min) — fatal when it is the only route for a CID") — but nothing enforces that discipline for new failure sources.

**How to avoid:**
- Classify every new failure signal at record time: dial-refused / connection error / protocol response / local bookkeeping / budget exhaustion. Only connection-class faults touch the per-peer connectivity ladder (extend `IsConnectionFailureStatus`'s allowlist philosophy, don't bypass it).
- Budget exhaustion (the `fetch_deadline` branch) should account against the *fetch job*, not the last-tried peer — the current `RecordCIDFailure(peerID, cid)` there is the innocent-B path above.
- Thread request identity (request_id → peer) through `onResponse` (it already receives `peer`) if stats need per-request blame; do not key request blame by CID alone.
- Consider making the IN_PROGRESS zombie window smaller than the fetch budget (e.g., explicit cancel removing the tracked entry) — otherwise the credit fix alone won't stop wasted no-op retry cycles.

**Warning signs:**
- CID-failure records for peers with zero dial attempts in the same window.
- Route retry loops that burn the full 20s budget with no wire traffic (no-op retries).
- `makeRequest: already in progress` traces during failover.

**Phase to address:** Credit phase (callback identity) + Ordering phase (failure classification). Flag for deeper research: whether the vendored `tracked_requests_` keying needs a (cid, peer) composite — that's a thirdparty change with blast radius beyond this milestone.

---

### Pitfall 10: Herd concentration onto the one good peer after the credit fix

**What goes wrong:**
Today the miscredit bug perversely *spreads* load (dead peers get dialed alongside the hub). Fix attribution and every node's stats converge on the hub (the only dialable provider in the star topology) as first choice for every CID — all dials, all fetch load concentrates on one peer. This is *correct* for this topology (there is no alternative), but it changes the hub's load profile the moment the fleet upgrades, and if a second dialable peer ever appears, argmax ordering sends it zero traffic (Pitfall 5). The subtler herd: all 5 nodes run the same ordering algorithm over the same evidence, so they synchronize their choices — the "thundering herd" here is correlated fleet behavior, not per-node concurrency (getNode is serialized on the single CRDT DAG worker, so within a node there is no herd).

**Why it happens:**
Deterministic argmax ordering over shared evidence. bitswap's session machinery addresses the same problem by sending `want-have` queries to a broad set of peers but `want-block` only to the current best ("broadcast reduction" — boxo bitswap client docs exist for this; MEDIUM confidence, training data + repo doc-title evidence).

**How to avoid:**
- Accept hub concentration for this topology, but add per-peer in-flight/concurrency accounting so the observability surface (feature 3) can show hub load — concentration you can see is a capacity decision; concentration you can't is an outage waiting.
- Prefer "top-N with tie-breaking" or jittered ordering over strict argmax so a second dialable peer gets probe traffic.
- Keep per-CID move-to-front stickiness (it decorrelates different CIDs' histories).

**Warning signs:**
- Hub's serve-rate or connection count spiking after the fix deploys.
- All nodes' route orders identical for every CID.

**Phase to address:** Observability phase (load counters) + E2E phase (fleet-scale validation under the star topology).

---

### Pitfall 11: Oscillation and starvation through compounding suppression layers

**What goes wrong:**
Each existing suppression was tuned in isolation with a documented invariant: CID_FAILURE_SUPPRESSION (4s) must stay below the root retry cadence (5s base doubling to 60s) or "local retries against a sole route no-op" (graphsync_dagsyncer.hpp comment); blacklist caps differ by connection history; the fetch budget (20s) must be under the graphsync activity sweep (120s+) per the `kInProgressRequestTimeout` comment. Adding a reliability-ordering layer inserts a *fourth* ordering/suppression interaction. Failure modes: (a) *oscillation* — two similar peers swap rank every fetch because each success demotes the other's evidence; (b) *starvation compounding* — a peer released by the blacklist (backoff expired) is still skipped by stats ordering, so the "allowing retry" release is fictional; the peer can never regain rank; (c) *invariant violation* — a stats-driven skip longer than the root retry cadence makes the retry ladder burn its budget on skipped peers, reproducing the exact no-op-retry waste the CID_FAILURE_SUPPRESSION comment warns about.

**Why it happens:**
Every layer is individually reasonable; the composition is untested. There is no cross-layer timeout budget today — the invariants live as prose comments at each constant.

**How to avoid:**
- Write the invariant table (all windows/budgets in one place: 4s CID suppression, 5-30s/10s-30min blacklist ladders, 20s fetch budget, 5s-60s root retry ladder, 120s/180s graphsync sweeps) and require every new constant to state which existing window it must sit above/below.
- Ordering must be *advisory* (order candidates) and never add skips; suppression stays the job of the existing two mechanisms. This is the minimal-interaction design and matches the milestone feature list ("order route candidates", not "filter").
- Tests must include the sole-route case (one route, one peer, all suppression layers active) and assert the CID is still fetched within a bounded number of retry ladders — the past bug ("erasing the only route to a CID turned a temporary backoff into an unfetchable CID", BlackListPeer comment) is the canonical regression.

**Warning signs:**
- A peer flipping between rank 1 and rank 2 across consecutive fetches of the same root.
- Retry-ladder iterations where every candidate is skipped (fetch fails ROUTE_NOT_FOUND with zero dials).

**Phase to address:** Ordering phase (design gate) + E2E phase (sole-route regression test).

---

### Pitfall 12: The silent-reset class — failures that leave no accounting

**What goes wrong:**
The milestone's third feature exists because this class is endemic here:
- `SeedNextExternalRoot` (crdt_datastore.cpp:187): on `HandleRootCIDBlock` failure, the branch resets `activeRootCID_` and notifies the CV with **no log line at all** — the pop from `pendingRootQueue_` has already happened, so a no-route root silently vanishes from the queue's perspective.
- Root-fetch failure accounting bottoms out at a single `logger_->warn("ScheduleFailedRootRetry: giving up local retries for CID {}")` (crdt_datastore.cpp:2186) after 8 attempts, then the CID is erased from `failedRootRetries_` — the sender's rebroadcast is the only backstop and nothing records that the node is now knowingly incomplete.
- `failedRootRetryCount_` exists as an atomic counter but is exposed only via `GetFailedRootRetryCountForTest` (crdt_datastore.cpp:2726) — production has no reader.
- `unexpected_blocks` is collected and never surfaced (graphsync_dagsyncer.hpp member, no consumer).
- The credit bug itself was measurable only by manual dial-log analysis (the 86 dials/hour number) — no counter existed for dials, dial failures, miscredits, or blacklist entries.

**Why it happens:**
Failures are handled (retry, skip, reset) at every layer, but "handled" is treated as terminal — nobody records that a resource was spent and a goal was missed. Debug/trace-level logs carry the story but default log levels don't, and logs aren't queryable state.

**How to avoid:**
- Counters before fixes: dial attempts / dial failures per peer, blocks-served-per-peer, miscredit-impossible-by-construction, no-route fetch failures, retry-ladder give-ups, budget-exhausted fetches. The credit phase cannot *prove* its effect without them — ship the minimal counter set with the credit fix, not after ordering.
- Every `logger_->warn` that represents a terminal state (giving up, no usable route) should have a matching monotonic counter and a health surface (the milestone's feature 3).
- The "looks converged" trap: a node that gave up on roots reports healthy. Completeness accounting (pending vs fetched vs given-up roots) is the operator-facing cure.

**Warning signs:**
- A state reset branch with no logger call (grep for `reset()` near `notify_all`).
- Any `...ForTest` accessor with no production counterpart.
- Metrics conversations that start with "we could grep the logs".

**Phase to address:** Observability phase — but the *minimal* counter set (dials per peer, blocks served per peer, no-route resets) must land in the Credit phase or the fix is unverifiable.

---

### Pitfall 13: Observer-effect accessors — reading state mutates it

**What goes wrong:**
`IsOnBlackList` is `const` but mutates: on timeout expiry it writes `entry.timestamp = now` and increments `entry.backoff_attempts` (graphsync_dagsyncer.cpp, `IsOnBlackList`). The feature-3 observability work will want to expose blacklist state — if it reads through `IsOnBlackList`, every metrics poll resets the expiry timestamp and **restarts the backoff window**, silently extending blacklists. Worse, two concurrent readers (getNode probing + a health endpoint) interact through this hidden write. Tests polling `IsOnBlackList` to await expiry also mutate the entry they're observing (mostly benign today only because the expiry branch is the one they await).

**Why it happens:**
The expiry side effect was cheaper than a separate "tick" call when the only caller was the fetch loop.

**How to avoid:**
Add pure read accessors (`GetBlacklistSnapshot(peer)` / stats dump) that compute remaining time without mutating. Keep the mutating path only for the genuine retry-attempt site (getNode). Rule for new stats code: read paths never write; if a value must age, age it lazily with a computed remaining-time, or tick it in one owner thread.

**Warning signs:**
- Metrics endpoint code calling `IsOnBlackList`.
- Blacklist durations stretching in lockstep with a polling interval.

**Phase to address:** Observability phase (must precede any metrics surface that reads blacklist state).

---

### Pitfall 14: Timing-dependent assertions and leaky test seams

**What goes wrong:**
The production backoff ladders (5s→30s, 10s→30-min) are untestable in CI, so the code already carries a test seam: `SetBlacklistBackoffTimeoutForTest` — a **process-global static atomic** (`blacklist_backoff_override_ms_for_test_`, graphsync_dagsyncer.hpp) used in `multi_node_finality_fault_test.cpp:1626-1631` as a manual set(100)/set(0) pair with no RAII guard. Three traps: (a) an assertion failure between set and reset leaks a 100ms flat backoff into every later test in the process (blacklist behavior silently altered fleet-wide for the rest of the run); (b) it is global across all GraphsyncDAGSyncer instances, so it composes badly with any future parallel fixture; (c) assertions on *time* (backoff expiry, suppression windows) are the most flaky test class in a suite that already fights port and timing races. New reliability stats will multiply timing-sensitive assertions (decay, windows, ordering after elapsed time) unless the clock is injectable.

**Why it happens:**
Wall-clock and production-tuned constants are the default; seams get bolted on per-constant after the first flaky test.

**How to avoid:**
- RAII guard for the existing override (set in ctor, restore in dtor) the moment the file is touched.
- Give the new stats an injectable clock (a `std::function<steady_clock::time_point()>` or scheduler dependency — graphsync itself already runs on an injectable `Scheduler`, and the tests build their own, e.g. base_crdt_test.cpp:105-109). Time-varying behavior then tests as logic, not sleeps.
- Assert on *state transitions and counters*, never on elapsed wall time (the suite's own `assertWaitForCondition` pattern — poll-with-timeout, 10ms interval — is the house style; keep it).
- Keep the flat-override philosophy (deterministic, non-exponential) for any new suppression constant that needs one.

**Warning signs:**
- Tests with `sleep_for` aligned to production constants.
- Any new test calling a static setter without a guard object.
- Flaky-test triage blaming "machine slowness" near backoff windows.

**Phase to address:** Credit phase (guard the existing seam while in the file) + Ordering phase (injectable clock with the stats).

---

### Pitfall 15: Port collisions in multi-node tests

**What goes wrong:**
This codebase has *documented* production incidents of exactly this class:
- `child_registration.cpp:199-207`: "two different (seed, address) pairs can collide on the SAME derived port (observed: genesis seed 40001 and child seed 40003 both deriving 40299, leaving the child unable to hear the genesis validator-registry broadcast and never reaching READY)" — port *seeds* are not ports; `GenerateRandomPort` hashes them with node addresses.
- `bridge_race_fixture.hpp:335-341`: "The old 40041+i was a *seed*, not a port — GenerateRandomPort() expanded it to 40041-40351, which overlaps both the kernel ephemeral pool (32768-60999) and the production default band (GeniusNode.cpp:273, seed 40001 -> 40001-40301), and every bridge_race target derived the same 11 ports because DeriveNodeKey() yields the same addresses."

A reliability milestone needs multi-node tests *by design* (undialable provider scenarios require ≥3 nodes). A port collision in them manifests as a peer that can't dial — indistinguishable from the failure mode under test, producing tests that fail for the wrong reason or, worse, pass because the collision produced the "undialable" peer the test wanted.

**Why it happens:**
Legacy fixtures pass explicit ports/seeds; the port-derivation scheme makes uniqueness non-obvious.

**How to avoid:**
- Follow `pubsub_graphsync_test.cpp`'s `Start(0, {})` pattern (OS-assigned ephemeral ports) for all new graphsync fixtures, or pin unique explicit ports per node (`40001 + id` as child_registration.cpp now does).
- Never pass a port *seed* thinking it's a port; avoid the 40001-40301 production band entirely in tests.
- For "undialable peer" scenarios, create undialability *deliberately* (a node whose listen address is a firewalled/unbound port, or a fabricated PeerId/address route added via `AddRoute`) — not by hoping a real node fails to bind.

**Warning signs:**
- A new fixture passing a number in the 40000s to a Start/config call.
- Tests that only pass when run serially.

**Phase to address:** E2E phase (test infrastructure), with the pattern locked in from the first multi-node fixture.

---

### Pitfall 16: Vendored-dependency signature change across a branch-skewed build

**What goes wrong:**
The clean fix for the credit bug changes `Graphsync::BlockCallback` (graphsync.hpp:90) — a type alias in the **vendored thirdparty fork** (`thirdparty/ipfs-lite-cpp`, namespace `sgns::ipfs_lite`). The change ripples to: graphsync.hpp (alias), graphsync_impl.cpp (`start`, `block_cb_` member, the `onBlock` call site at :268), graphsync_impl.hpp, `GraphsyncDAGSyncer::StartSync`/`BlockReceivedCallback`, and the vendored acceptance test (thirdparty/.../graphsync_acceptance_test.cpp:34, 155). Environment facts make this non-trivial: thirdparty is **built from the coldstorage branch while the milestone develops against develop**, and moltenvk linking needs coldstorage adjustments. A signature change made on one branch while SuperGenius code that *consumes* the new signature is written on another is a classic cross-repo drift trap: either the develop build links a stale thirdparty (compile error or, if ABI-compatible-looking, silent behavior mismatch) or the coldstorage branch accumulates unrelated develop work.

**Why it happens:**
Submodule branch skew between the consumer and the vendored dependency.

**How to avoid:**
- Land the thirdparty signature change first (small, self-contained, with the acceptance test updated), on the branch the build actually consumes, then build SuperGenius against it.
- Keep the change *additive where possible*: prefer extending `BlockCallback` to `void(PeerId, CID, Buffer)` in one atomic commit with all call sites updated (the fork is in-repo; a hard break is honest and greppable) over parallel old/new callback paths that linger.
- Verify the SuperGenius develop branch builds against the updated thirdparty in CI before starting the dagsyncer-side work — don't discover the skew at link time (the workspace has fresh scars: `sgproc_build_errors.txt`, `cmake_output.txt`).
- Budget for the moltenvk/coldstorage linking adjustment the milestone context already flags.

**Warning signs:**
- SuperGenius PR referencing a thirdparty symbol that the built thirdparty lib doesn't have.
- Two branches each carrying half of the callback contract.

**Phase to address:** Credit phase, as its own plan/step (the thirdparty leg is the phase's critical path).

---

## Technical Debt Patterns

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|----------|-------------------|----------------|-----------------|
| Guess serving peer from route list (current `GetRoute` first entry) | No thirdparty signature change | Fabricated `ever_connected`, 86 dials/hour to dead peers, self-reinforcing wrong routes | Never — this is the bug being fixed |
| Key request state by CID only (`tracked_requests_`, `request_status_`) | Simple maps | Zombie IN_PROGRESS blocks failover; async statuses attributed to the wrong peer | Only until per-request identity is needed — it now is |
| Process-global static test override without RAII | One-line test seam | Cross-test contamination on assertion failure | Acceptable legacy; add the guard when touched |
| Wall-clock timestamps for suppression/backoff arithmetic | No clock plumbing | Unsigned underflow on clock step silently disables suppression | Never for new code; migrate old sites opportunistically |
| Unbounded `routing_` / `blacklist_` / `cid_failures_` maps (deferred F-1) | No eviction logic | Memory growth + stale state on long-lived public nodes; per-peer stats multiply it | 5-node staging fleet, process-lifetime — flag, don't fix silently in this milestone |
| const-but-mutating accessors (`IsOnBlackList`) | Lazy expiry without a ticker | Observer effect: metrics/test reads restart backoff windows | Only with a single caller — feature 3 ends that |
| Stats with no decay/retention | Simple counters | Heroes/villains frozen in history; partition healing impossible | Never for the new reliability stats |

## Integration Gotchas

| Integration | Common Mistake | Correct Approach |
|-------------|----------------|------------------|
| Vendored ipfs-lite-cpp (thirdparty, coldstorage branch) | Change `BlockCallback` on develop, discover link/branch skew late | Land thirdparty change first on the built branch; update acceptance test in same commit; then SuperGenius-side work |
| libp2p host threading | New peer-stats work done inline on graphsync callbacks | Callbacks run on the host's single-threaded io_context (see base_crdt_test.cpp:104-108 comment: graphsync writes from its scheduler thread; blocking there freezes the node) — mutate stats under the existing mutexes, never do slow work (logging included) at trace volume |
| PubSub broadcaster route announcements | Treating announced routes as serving capability | Routes = discovery only; reliability evidence = dials + served blocks only |
| CrdtDatastore retry ladder (5s→60s, 8 attempts) | New suppression windows longer than the ladder cadence | Every new skip/window must be shorter than the root-retry cadence (the documented CID_FAILURE_SUPPRESSION invariant) |
| GeniusSDK consumers of SuperGenius static lib | Changing dagsyncer behavior visible at the SDK surface without checking builds | Keep getNode's outcome contract unchanged (same error codes, ROUTE_NOT_FOUND semantics); ordering/suppression are internal |
| Existing multi-node test fleet | Adding undialability via port collisions or shutdown races | Deliberate undialability (fabricated routes or unbound ports); OS-assigned ports (`Start(0, {})`); respect the base_crdt_test teardown order (db_ before pubs_, io_context lifetime comments) |

## Performance Traps

| Trap | Symptoms | Prevention | When It Breaks |
|------|----------|------------|----------------|
| Dialing dead peers per CID per retry ladder | Flat ~15-40s dial cadence to undialable peers (the measured 86/hour) | Correct credit + never-connected ladder intact; no-route fetch short-circuits | Already broken in staging |
| No-op retry cycles against zombie IN_PROGRESS requests | 20s budget burned with zero wire traffic; retry ladder iterations consume budget | Explicit cancel or (cid, peer) tracking at graphsync layer; budget-exhaustion blames the job not the peer | 2-3 min window after every undelivered request |
| Serialized single DAG worker × 20s budget per stuck CID | All CRDT operations (consensus publishes, registrations) queue behind fetches | Keep the budget hard-capped; ensure skip decisions (blacklist/CID failure) happen *before* budget spend (they do — top-of-loop checks) | Grows linearly with unfetchable CIDs |
| O(n) route-list dedup + per-(peer,CID) stats maps | Lock contention under routing_mutex_ / new stats mutex at fleet scale | Route lists are tiny (≤5 peers here); stats keyed by peer (not peer×CID) for the ordering signal; per-CID state stays in existing maps | Tens of providers per CID (not this fleet) |
| Polling wait loop (100ms CV wait per check) | CPU idle cost per in-flight fetch | Existing pattern; acceptable — don't add more polling threads for stats (decay lazily or on a scheduler tick) | Negligible at this scale |

## Security Mistakes

| Mistake | Risk | Prevention |
|---------|------|------------|
| Trusting pubsub announcement peer-ids for reliability credit | A malicious announcer harvests "provider" credit for CIDs it never serves, or seeds routes that crowd out honest providers | Credit only on *served blocks from the actual connection* (the `from` peer of onBlock), never on announcement |
| Blame misattribution as a remote DoS lever | An attacker who causes request rejections (zombie IN_PROGRESS) makes victims accumulate CID failures/blacklist entries for peers they never dialed — suppressing honest providers | Classify failure sources; only wire-confirmed connection failures touch the per-peer ladder |
| Reliability ordering gamed by selective serving | A peer serves the minimum to stay ranked first while withholding (or slowly serving) bulk content | Keep per-CID content failures (`cid_failures_`) independent of the per-peer score; ordering never overrides content suppression |
| Stats/state dumps leaking peer addresses | Metrics surface exposing fleet topology/addresses to untrusted observers | Keep the observability surface at counter granularity (counts, rates), not full route/address dumps, in any externally reachable surface |

## UX / Operator Pitfalls

| Pitfall | User Impact | Better Approach |
|---------|-------------|------------------|
| "Converged" status with silently-given-up roots | Operator believes node is synced; data is missing until sender rebroadcasts | Completeness accounting: pending vs fetched vs given-up root counts (feature 3's core) |
| Credit/failover decisions logged at debug/trace only | The 86-dials/hour class of bug is invisible at default log levels | Counters + warn-level terminal events; debug logs for decisions, counters for the story |
| Retry-ladder give-up as a single warn line | Nothing queryable; log rotation erases the evidence | Monotonic counters per outcome (gave-up, no-route, budget-exhausted) with a health accessor |
| Blacklist state readable only in a debugger | Operators can't answer "why isn't node X syncing from peer Y" | Pure snapshot accessors (see Pitfall 13) surfaced via the observability phase |

## "Looks Done But Isn't" Checklist

- [ ] **Provider credit:** often missing coverage of the *push path* — fixing only the getNode loop's (already-correct) dialed-peer credit while `BlockReceivedCallback` still guesses. Verify: a test where the serving peer is *not* the first route entry and the dead first-entry peer's blacklist entry gains no success and no `ever_connected`.
- [ ] **Provider credit:** often missing the *unknown-sender* case. Verify: unsolicited/relayed blocks (sender not in route list) store data without crediting or adding routes for a guessed peer.
- [ ] **Reliability ordering:** often missing the sole-route invariant. Verify: one route, one peer, all suppression layers active → CID still fetched within bounded retries (the BlackListPeer "unfetchable CID" regression).
- [ ] **Reliability ordering:** often missing the *released-but-starved* case. Verify: a peer whose blacklist backoff expired actually gets dialed again (stats ordering must not veto the blacklist's release).
- [ ] **Observability:** often missing production readers for new counters (the `GetFailedRootRetryCountForTest` pattern). Verify: every new counter has a non-test consumer (log line at warn level, health accessor, or both).
- [ ] **Observability:** often missing the *observer-effect* check. Verify: polling the new health surface does not change blacklist/suppression timings (snapshot before/after).
- [ ] **Test seams:** often missing the RAII restore. Verify: a test that asserts mid-override (fails) leaves the process at production backoff for subsequent tests.
- [ ] **Multi-node tests:** often missing deliberate undialability. Verify: the "undialable provider" is undialable by construction, not by port accident.
- [ ] **Thirdparty change:** often missing the acceptance-test update and cross-branch build proof. Verify: coldstorage-built thirdparty + develop SuperGenius compile+link together before the dagsyncer work starts.

## Recovery Strategies

| Pitfall | Recovery Cost | Recovery Steps |
|---------|---------------|----------------|
| Miscredited connection history (fabricated `ever_connected`) | LOW | Correct credit going forward heals as entries expire; optionally clear `ever_connected` for peers with zero recorded dials at upgrade time |
| Self-reinforcing wrong routes (children routed to dead peer) | LOW | Once credit is correct, `MoveRoutePeerToFront` and fresh broadcasts repair order; no migration needed (routes are transient state, never persisted) |
| Zombie IN_PROGRESS blame (innocent peer CID-failures) | LOW | `cid_failures_` entries age out in 4s by design; recovery is automatic — but re-diagnose dial-rate metrics after the fix to confirm |
| Stats with no decay deployed | MEDIUM | Add decay with a versioned reset (clear stats on upgrade) — stale scores heal on restart; ship decay before fleet scale-out |
| Observer-effect accessor in a metrics path | MEDIUM | Replace with pure snapshot; affected blacklists self-correct as timestamps age — audit for peers stuck blacklisted far beyond ladder caps |
| Test seam leaked override | LOW | RAII guard; re-run the affected suite; treat any "impossibly fast blacklist expiry" test result as contamination symptom |
| Thirdparty branch skew | HIGH | Revert consumer-side changes, rebuild thirdparty from the branch actually consumed, re-apply; verify with a fresh-clone CI build on both branches |
| Silent given-up roots discovered late | MEDIUM | Re-trigger the sender's rebroadcast (or forced walk — `RequestForcedWalk` exists for retained heads); add the completeness counter so the gap is visible |

## Pitfall-to-Phase Mapping

Recommended phase structure (the roadmapper should attach deeper-research flags where noted):

| Pitfall | Prevention Phase | Verification |
|---------|------------------|--------------|
| P1 Fabricated connection history | Credit phase (the fix itself) | Dial-rate counter per peer drops from ~86/hour to ladder-shaped (<10/hour) against a dead peer; dead peer's entry never sets `ever_connected` |
| P2 Route-inheritance feedback loop | Credit phase | Two-peer failover test: dead peer's route position never advances for child CIDs |
| P3 Dropped sender identity / relayed & unsolicited blocks | Credit phase (thirdparty leg first) | Test with serving peer absent from the route list: data stored, no credit, no route mutation |
| P4 Announcement ≠ serving | Ordering phase (stats evidence rules) | Stats show zero reliability updates from announcement-only peers |
| P5 Cold-start starvation | Ordering phase (neutral unknowns + keep blacklist release) | New dialable node receives probe dials within one retry ladder |
| P6 No decay / asymmetric updates / partition healing | Ordering phase | Stats heal within minutes after simulated recovery; successes create state |
| P7 Wall-clock arithmetic | Ordering phase (steady_clock mandate) | Code review gate: no new `GetCurrentTimestamp*` in ordering logic; optional hardening of old sites |
| P8 Collapsed blame taxonomy | Ordering phase (design gate) | Peer-prunes-one-CID test: peer's rank unaffected for other CIDs |
| P9 Bookkeeping artifacts as peer faults | Credit + Ordering phases | Failure-classification audit; budget-exhaustion blames job not peer; no CID-failure records for undialed peers |
| P10 Herd concentration | Observability + E2E phases | Hub load counter visible; top-N/jitter ordering present if a 2nd dialable peer exists |
| P11 Compounding suppression layers | Ordering (design) + E2E (sole-route test) | Sole-route fetch still succeeds within bounded retries; no skip-veto over blacklist release |
| P12 Silent reset / no accounting | Observability phase — minimal counters must land with Credit phase | Every terminal state has a counter; no-route resets visible; completeness surface exists |
| P13 Observer-effect accessors | Observability phase (before metrics surface) | Snapshot reads don't alter timings (before/after equality test) |
| P14 Timing-dependent assertions / leaky seams | Credit (RAII guard) + Ordering (injectable clock) | Failing mid-override test leaves clean state; stats decay tested without sleeps |
| P15 Port collisions in multi-node tests | E2E phase (fixture conventions) | All new fixtures use OS-assigned or pinned-unique ports; undialability is constructed, not accidental |
| P16 Thirdparty branch skew | Credit phase, thirdparty leg first (flag for deeper research) | Fresh-clone build proof: coldstorage thirdparty + develop SuperGenius compile and link |

**Deeper-research flags for the roadmapper:**
- Thirdparty change logistics (P16): which branch the CI actually builds, whether the coldstorage/develop moltenvk adjustment interacts — needs a build-plan-level investigation before the Credit phase's thirdparty leg is estimated.
- Zombie IN_PROGRESS / `tracked_requests_` (cid, peer) keying (P9): a vendored-layer behavioral change with blast radius beyond this milestone — scope decision (fix vs. document as known limitation) belongs in the Credit phase's context step.
- F-1 route-map eviction (P4): already deferred tech debt; the Ordering phase should decide explicitly whether stats add enough growth pressure to pull it forward.

## Sources

- `SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp` + `graphsync_dagsyncer.hpp` — read in full; all cited prior-art comments verified in context (WR-06 exponent clamp, `ever_connected` ladders, `CID_FAILURE_SUPPRESSION`=4s rationale, BlackListPeer routes-kept rationale, `IsConnectionFailureStatus` RS_TIMEOUT exclusion, "I don't think it should ever land here", `kInProgressRequestTimeout`/`kTotalFetchTimeout` rationale). **HIGH**
- `thirdparty/ipfs-lite-cpp/ipfs_lite/ipfs/graphsync/graphsync.hpp:90` (BlockCallback signature), `impl/graphsync_impl.cpp:100-268` (makeRequest rejection, onResponse, onBlock), `impl/graphsync_impl.hpp:112,115` (cleanup constants), `impl/local_requests.cpp` (newRejectedRequest, asyncNotifyRejectedRequests), `impl/network/peer_context.cpp:698` (onBlock has peer). **HIGH**
- `SuperGenius/src/crdt/impl/crdt_datastore.cpp` (worker loop :100-130, `SeedNextExternalRoot` :187-212, `HandleRootCIDBlock` :1186, failed-root ladder :2163-2260, test-only accessor :2726). **HIGH**
- `SuperGenius/src/crdt/globaldb/pubsub_broadcaster_ext.cpp:624-660` (announcement → AddRoute). **HIGH**
- Test prior art: `SuperGenius/test/src/multiaccount/regtest/child_registration.cpp:199-207` (port-collision incident), `SuperGenius/test/src/bridge_race/bridge_race_fixture.hpp:335-341` (seed-vs-port + ephemeral overlap), `SuperGenius/test/src/blockchain/multi_node_finality_fault_test.cpp:1626-1631` (override usage), `SuperGenius/test/src/graphsync/pubsub_graphsync_test.cpp` (`Start(0,{})` pattern), `SuperGenius/test/testutil/storage/base_crdt_test.cpp:95-160` (scheduler-on-host-thread comment, teardown order). **HIGH**
- `libp2p/go-libp2p-pubsub` `score_params.go` (fetched 2026-12-11): graduated thresholds (Gossip/Publish/Graylist ordering), DecayInterval/DecayToZero/RetainScore, BehaviourPenalty threshold-before-penalty, parameter validation. Pattern-level grounding for reputation lifecycle pitfalls. **HIGH for the pattern claims** (source read directly)
- `ipfs/boxo` bitswap client (broadcast-reduction doc referenced by commit title; session peer-selection details from training data). **MEDIUM — flag for validation if the ordering phase wants to borrow the want-have/want-block split**
- go-legs (`filecoin-project/go-legs`, fetched 2026-12-11): subscriber tracks per-publisher sync state, `AllowPeer` gate, `SetLatestSync` for partial state — adjacent pattern for per-provider state. **MEDIUM**
