# Requirements: DAG Sync Reliability with Undialable Peers

**Defined:** 2026-12-11
**Workstream:** dagsync-reliability (milestone v2.4)
**Core Value:** A node syncing CRDT data converges through reachable provider peers without degradation from undialable ones — dead peers are cheap to skip, proven peers are preferred, and sync health stays observable.

## Milestone Context

Evidence base: two-day production investigation (client `sgnslog2.log` + fullnode journal forensics) of a GeniusWallet app syncing from the staging fleet. Root cause measured, not hypothesized: `GraphsyncDAGSyncer::BlockReceivedCallback` credits `GetRoute(cid)`'s first route entry instead of the actual serving peer — 86 dials/hour to one dead peer on a flat 15–40s cadence (the ever-connected 30s-cap ladder) while three sibling dead peers properly escalated to 30-min backoff; child routes propagated to the wrong peer; 3,584 distinct-CID "No route" + 1,292 "No usable route candidates" per session; serial external-root worker paced by 20s `kTotalFetchTimeout`.

Design constraint (operator directive): undialable providers are EXPECTED as the network grows. The sync layer must tolerate them. No firewall/topology changes.

Build constraint (operator directive, revised 2026-12-11): **SuperGenius-only change surface — no thirdparty modification.** All work lands on the SuperGenius `dev_prioritizeroute` branch (already cut from `develop` by the operator). `thirdparty/` stays as currently built (coldstorage line `dev_db_storage`; compatible with develop-side SuperGenius, with the known exception that moltenvk-linking build legs may need adjustments carried from the coldstorage branch). Submodule pins are NOT part of this milestone — the operator rotates branches routinely, so no branch ceremony is baked into the plan. Design consequence: attribution uses per-request bookkeeping in SuperGenius (arm a CID→serving-peer map on successful `RequestNode`; the vendored layer's one-in-flight-request-per-CID guard makes late deliveries attributable) rather than a vendored `BlockCallback` signature extension. Known fragilities to engineer around (from research): unsolicited blocks have no request context (store without credit), and stale map entries must be torn down with their requests.

Research: `.planning/research/*-dagsync-reliability-2026-12-11.md` (STACK / FEATURES / ARCHITECTURE / PITFALLS / SUMMARY).

## v1 Requirements

Requirements for milestone v2.4. Each maps to roadmap phases.

### Attribution Carry

- [x] **VEND-01**: A successful `RequestNode` arms a per-CID serving-peer map so a delivered block is attributable to the peer whose in-flight request it answered (late zombie-request deliveries included — the vendored layer's one-in-flight-per-CID guard makes the mapping unambiguous)
- [x] **VEND-02**: Unattributable blocks are handled safely — unsolicited blocks (no request context) are stored without credit and without route mutation, and stale map entries are torn down with their requests so credit never lands on a recycled entry

### Provider Attribution

- [x] **ATTR-01**: A node credits the peer that actually served a block — `RecordSuccessfulConnection` and `ClearCIDFailure` target the serving peer, never a route-list guess
- [x] **ATTR-02**: A dead provider's blacklist state escalates uninterrupted under failover — no fabricated `ever_connected`, so the dial cadence to a never-reachable peer follows the 10s→30min ladder instead of the 30s-cap treadmill
- [x] **ATTR-03**: Child-route propagation after a served block routes unfetched links to the actual serving peer (subtree fetchability no longer depends on publisher dialability)

### Reliability Ordering

- [x] **REL-01**: The syncer maintains per-peer reliability statistics in a new table (own mutex, decayed counters, fed only by verified serve/fail events — never by route-list guesses)
- [x] **REL-02**: A node orders route candidates by demonstrated reliability before fetching — advisory-only, so ordering never combines with blacklist/suppression to make a CID unfetchable

### Sync Observability

- [x] **OBS-01**: A node's per-peer dial/served/no-route counters are visible in logs in the same phase as the attribution fix — the fix's effect must be measurable without manual log forensics (dial cadence to dead peers demonstrably drops to ladder shape)
- [x] **OBS-02**: A no-route root failure surfaces at job level with a distinct, aggregated reason (distinguishable from all-peers-exhausted), so a stalled sync is visible from its accounting

### Validation

- [x] **VAL-01**: An E2E multi-node test with deliberately undialable providers proves a fresh joiner converges through the reachable peer — head equality plus a bounded dial count to the dead peers

## v2 Requirements

Deferred to a future milestone. Tracked but not in current roadmap.

### Joiner Bootstrap

- **JOIN-01**: A fresh joiner receives the genesis and account-creation blocks without the pubsub request lane (blockchain-topic subscription ordering fix — the chicken-and-egg deadlock observed in the same investigation)
- **JOIN-02**: The pubsub BlockRequest/BlockResponse lane delivers responses off-host (zero responses observed across ~1,700 requests in two sessions; needs its own investigation)

## Out of Scope

Explicitly excluded. Documented to prevent scope creep.

| Feature | Reason |
|---------|--------|
| Vendored ipfs-lite-cpp `BlockCallback` signature extension (research Option A) | Operator directive: SuperGenius-only change surface this milestone (no thirdparty rebuild); Option A remains documented in research as a future carry upgrade if the map proves insufficient |
| Opening staging firewall ports (41729/42181/42795/43118) | Operator directive: the network design must tolerate undialable nodes — tolerance, not topology change |
| Full gossipsub-style peer scoring (P1–P7 penalty system) | Anti-feature per research: spec's own tuning guidance is "TBD"; mis-tuning silently degrades sync |
| Permanent peer bans / route erasure on failure | Prior bug class in this codebase: erasing the only route turned a temporary backoff into an unfetchable CID |
| Parallel provider racing (requesting N peers simultaneously) | Vendored graphsync layer structurally forbids it; bitswap deliberately avoids it |
| DHT / provider-record topology work | Out of scope — the 60s pubsub rebroadcast is the recovery analog |
| Server-side deployment changes | The staging fleet is running and configured (log_config applied ops-side); this milestone is fetch-layer code only |

## Traceability

Which phases cover which requirements. Updated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| VEND-01 | Phase 1 | Complete |
| VEND-02 | Phase 1 | Complete |
| ATTR-01 | Phase 1 | Complete |
| ATTR-02 | Phase 1 | Complete |
| ATTR-03 | Phase 1 | Complete |
| REL-01 | Phase 1 | Complete |
| REL-02 | Phase 1 | Complete |
| OBS-01 | Phase 1 | Complete |
| OBS-02 | Phase 1 | Complete |
| VAL-01 | Phase 3 | Complete |
| JOIN-01 | Future milestone | Deferred (v2) |
| JOIN-02 | Future milestone | Deferred (v2) |

**Coverage:**
- v1 requirements: 10 total
- Mapped to phases: 10
- Deferred v2 requirements in table: 2 (JOIN-01, JOIN-02 — future milestone, tracked above)
- Unmapped: 0 ✓ (roadmap revised 2026-12-11 — 3 phases, full coverage; Phase 2 is a verification/hardening phase carrying no new requirements — it exercises Phase 1's deliverables; VAL-01 is satisfied in Phase 3 by live validation: the real GeniusFunding app against the staging fleet replaces/augments the synthetic E2E fleet test)

---
*Requirements defined: 2026-12-11*
*Last updated: 2026-12-11 — traceability re-mapped during v2.4 roadmap revision (3 phases)*
