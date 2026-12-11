# Requirements: DAG Sync Reliability with Undialable Peers

**Defined:** 2026-12-11
**Workstream:** dagsync-reliability (milestone v2.4)
**Core Value:** A node syncing CRDT data converges through reachable provider peers without degradation from undialable ones — dead peers are cheap to skip, proven peers are preferred, and sync health stays observable.

## Milestone Context

Evidence base: two-day production investigation (client `sgnslog2.log` + fullnode journal forensics) of a GeniusWallet app syncing from the staging fleet. Root cause measured, not hypothesized: `GraphsyncDAGSyncer::BlockReceivedCallback` credits `GetRoute(cid)`'s first route entry instead of the actual serving peer — 86 dials/hour to one dead peer on a flat 15–40s cadence (the ever-connected 30s-cap ladder) while three sibling dead peers properly escalated to 30-min backoff; child routes propagated to the wrong peer; 3,584 distinct-CID "No route" + 1,292 "No usable route candidates" per session; serial external-root worker paced by 20s `kTotalFetchTimeout`.

Design constraint (operator directive): undialable providers are EXPECTED as the network grows. The sync layer must tolerate them. No firewall/topology changes.

Build constraint (operator note): `thirdparty/` is currently built from the coldstorage line (`dev_db_storage` @ `8f0e194`, which carries the moltenvk fix `da17826` and a develop merge `3e11cb5`); this milestone develops against develop branches; the vendored ipfs-lite-cpp `BlockCallback` signature change must land on the coldstorage-built line and be link-proven BEFORE develop-side SuperGenius work.

Research: `.planning/research/*-dagsync-reliability-2026-12-11.md` (STACK / FEATURES / ARCHITECTURE / PITFALLS / SUMMARY).

## v1 Requirements

Requirements for milestone v2.4. Each maps to roadmap phases.

### Vendored Plumbing

- [ ] **VEND-01**: The graphsync block-delivery callback carries the serving peer's `PeerId` to its consumer (peer-aware `BlockCallback` signature extension in the vendored ipfs-lite-cpp layer; no wire-format change)
- [ ] **VEND-02**: The peer-aware callback lands on a thirdparty branch cut from the currently-built coldstorage line (`dev_db_storage`), with the ipfs-lite-cpp submodule bumped, thirdparty rebuilt, and a link proof against develop-side SuperGenius captured before any dagsyncer source change

### Provider Attribution

- [ ] **ATTR-01**: A node credits the peer that actually served a block — `RecordSuccessfulConnection` and `ClearCIDFailure` target the serving peer, never a route-list guess
- [ ] **ATTR-02**: A dead provider's blacklist state escalates uninterrupted under failover — no fabricated `ever_connected`, so the dial cadence to a never-reachable peer follows the 10s→30min ladder instead of the 30s-cap treadmill
- [ ] **ATTR-03**: Child-route propagation after a served block routes unfetched links to the actual serving peer (subtree fetchability no longer depends on publisher dialability)

### Reliability Ordering

- [ ] **REL-01**: The syncer maintains per-peer reliability statistics in a new table (own mutex, decayed counters, fed only by verified serve/fail events — never by route-list guesses)
- [ ] **REL-02**: A node orders route candidates by demonstrated reliability before fetching — advisory-only, so ordering never combines with blacklist/suppression to make a CID unfetchable

### Sync Observability

- [ ] **OBS-01**: A node's per-peer dial/served/no-route counters are visible in logs in the same phase as the attribution fix — the fix's effect must be measurable without manual log forensics (dial cadence to dead peers demonstrably drops to ladder shape)
- [ ] **OBS-02**: A no-route root failure surfaces at job level with a distinct, aggregated reason (distinguishable from all-peers-exhausted), so a stalled sync is visible from its accounting

### Validation

- [ ] **VAL-01**: An E2E multi-node test with deliberately undialable providers proves a fresh joiner converges through the reachable peer — head equality plus a bounded dial count to the dead peers

## v2 Requirements

Deferred to a future milestone. Tracked but not in current roadmap.

### Joiner Bootstrap

- **JOIN-01**: A fresh joiner receives the genesis and account-creation blocks without the pubsub request lane (blockchain-topic subscription ordering fix — the chicken-and-egg deadlock observed in the same investigation)
- **JOIN-02**: The pubsub BlockRequest/BlockResponse lane delivers responses off-host (zero responses observed across ~1,700 requests in two sessions; needs its own investigation)

## Out of Scope

Explicitly excluded. Documented to prevent scope creep.

| Feature | Reason |
|---------|--------|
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
| VEND-01 | TBD | Pending |
| VEND-02 | TBD | Pending |
| ATTR-01 | TBD | Pending |
| ATTR-02 | TBD | Pending |
| ATTR-03 | TBD | Pending |
| REL-01 | TBD | Pending |
| REL-02 | TBD | Pending |
| OBS-01 | TBD | Pending |
| OBS-02 | TBD | Pending |
| VAL-01 | TBD | Pending |

**Coverage:**
- v1 requirements: 10 total
- Mapped to phases: 0
- Unmapped: 10 ⚠️ (roadmap creation pending)

---
*Requirements defined: 2026-12-11*
*Last updated: 2026-12-11 after initial definition*
