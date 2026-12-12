# Phase 1: Implementation - Discussion Log

> **Audit trail only.** Do not use as input to planning, research, or execution agents.
> Decisions are captured in CONTEXT.md — this log preserves the alternatives considered.

**Date:** 2026-12-11
**Phase:** 1-Implementation
**Areas discussed:** Zombie-request credit, Stats map lifetime, Test fleet shape

**Note:** Discussion started in an earlier session (gray areas selected, then paused), resumed via checkpoint in the same chat, and completed 2026-12-11.

---

## Zombie-request credit

### Rejected-request blame policy

| Option | Description | Selected |
|--------|-------------|----------|
| No blame — not tried | Only record CID failure for peers whose request the layer actually accepted. Rejection = "not tried"; blame stays on the job/budget. Kills the P9 never-dialed-blame class. | ✓ |
| Document as limitation | Keep blame as-is; decay + never-connected ladder absorb occasional wrong marks. Zero new code, but miscredit feeds the new stats/ordering data. | |
| You decide | Agent discretion at planning, guided by research P9. | |

**User's choice:** No blame — not tried
**Notes:** Bounded compensating logic at record time, per the roadmap's flagged decision (a).

### Zombie stall handling

| Option | Description | Selected |
|--------|-------------|----------|
| Accept + document | Budget expiry already bounds job-level impact; a late zombie delivery credits the arming peer correctly via the carry. Structural block is vendored — documented as known limitation. | |
| Fail fast on rejection | Treat rejection as an immediate terminal signal for that attempt — job fails earlier, retry ladder takes over sooner. Marginally faster, adds a new failure path to reason about. | ✓ |

**User's choice:** Fail fast on rejection
**Notes:** Deliberate deviation from the research-leaning default. Consequence accepted: map-entry teardown stays request-scoped, so late zombie deliveries still credit the arming peer (SC#1 zombie case preserved); retries during the zombie window are re-rejected at ladder cadence.

### Rejection visibility

| Option | Description | Selected |
|--------|-------------|----------|
| Skip-reason counter | An "in-flight-blocked" class alongside no-route/all-exhausted — zombie frequency becomes measurable. Fits the OBS-02 plumbing. | ✓ |
| Log-only | WARN-level log line, no counter. Cheaper, but zombie frequency stays unmeasured. | |
| Silent | No new signal for this path. | |

**User's choice:** Skip-reason counter

## Stats map lifetime

### Eviction shape

| Option | Description | Selected |
|--------|-------------|----------|
| Own idle-retention | Stats entries dropped after an idle horizon (no verified event). routing_/peer_registry_ untouched — F-1 stays deferred. One bounded structure, smallest blast radius. | ✓ |
| Unified eviction fwd | Pull F-1 into this phase: one sweep over routing_ + peer_registry_ + stats. Single lifetime semantics, but expands the change surface into maps other paths depend on. | |
| Size cap only | LRU / max-entries bound; evicts by recency, not evidence age. Simple, but a busy fleet can evict proven-good peers. | |

**User's choice:** Own idle-retention
**Notes:** Resolves the roadmap's flagged decision (b): the stats table gets its own bounded lifetime; registry_ stays stable/append-only.

### Retention horizon

| Option | Description | Selected |
|--------|-------------|----------|
| Align ladder (~30-60m) | Idle past the never-connected 30-min cap re-enters as neutral-mid unknown; full heal is minutes at fleet scale per research. | ✓ |
| Longer (hours) | Preserves history for rarely-seen peers; entries are tiny, but stale evidence lingers into ordering scores. | |
| Planner decides | Take research defaults at planning; not worth locking now. | |

**User's choice:** Align ladder (~30-60m)

### Decay implementation

| Option | Description | Selected |
|--------|-------------|----------|
| Lazy decay-on-read | Effective scores computed from raw counters + timestamps at read time. No background timer, no new lock traffic, fully deterministic under the injected clock. | ✓ |
| Periodic decay sweep | Gossipsub-style timer-driven pass that decays stored counters in place. Matches the research-cited pattern; adds a timer and periodic lock traffic. | |
| You decide | Agent discretion at planning. | |

**User's choice:** Lazy decay-on-read
**Notes:** Synthesis recorded: physical eviction also introduces no dedicated new timer — read-time cleanup or piggyback on the existing periodic WARN-rollup cadence.

## Test fleet shape

### Scenario distribution

| Option | Description | Selected |
|--------|-------------|----------|
| Hybrid: unit + fleet | Logic-level tests (ladder escalation, ordering, unfetchability guard, zombie late-delivery) via an injectable graphsync seam/fake + injected clock; real-swarm scenarios (failover credit, child routes) in an in-process multi-node fleet test. | ✓ |
| Fleet only | All five as real multi-node tests. Most authentic, but zombie and ladder cases become timing-sensitive and slow. | |
| Unit only this phase | All logic-level; real-swarm coverage deferred to Phase 2/3. Fast, but failover-credit-through-real-graphsync lands unproven until later. | |

**User's choice:** Hybrid: unit + fleet

### Undialability construction

| Option | Description | Selected |
|--------|-------------|----------|
| Fabricated routes | Dead peer = fabricated PeerId/address route entries — never dialable, deterministic, zero infra; never port collisions. | ✓ |
| Unbound ports | Real TCP connect-refused on a localhost unbound port — closest to the production failure mode, still fast. | |
| Both | Fabricated routes for most, one unbound-port case for real dial-failure-path coverage. | |

**User's choice:** Fabricated routes

### Fleet topology

| Option | Description | Selected |
|--------|-------------|----------|
| In-process fleet | Real LAN interfaces + OS-assigned ports, following the proven pubsub_counts recipe (libp2p rejects loopback dials by default). | ✓ |
| Multi-process | Spawn and kill a real peer process = genuine death, but heavyweight GTest process management on Windows. | |
| You decide | Agent discretion at planning. | |

**User's choice:** In-process fleet
**Notes:** Post-session amendment (2026-12-11, same day): user recalled a loopback config and directed "just do what other tests do." Verified against the codebase: the established GossipPubSub test pattern is `Start(0, {}, "0.0.0.0", {"127.0.0.1"})` — wildcard bind, OS-assigned port, advertised 127.0.0.1 so pubsub broadcasts carry routable PeerInfo; dials go via `GetInterfaceAddress()` which resolves to real non-loopback LAN addresses (loopback is filtered out of interface enumeration), so libp2p's default loopback-dial rejection never applies. The remembered config is `libp2p::injector::useAllowLoopbackDial()` — real, but used only by thirdparty's raw-host bounds test, not by any GossipPubSub-based test. D-09 in CONTEXT.md amended to lock the established pattern; see CONTEXT.md for the full rationale.

## Todo cross-reference

| Option | Description | Selected |
|--------|-------------|----------|
| No — unrelated | Generic keyword hit (fix, supergenius) — Vulkan/ProcessingManager scope, not dagsync. Reviewed, not folded. | ✓ |
| Fold it in | Pull the Vulkan capability-probe todo into this phase's context as a folded item. | |

**User's choice:** No — unrelated

## the agent's Discretion

- Decay formula/parameters (research defaults apply)
- Physical eviction mechanics (no dedicated new timer)
- Injectable seam design specifics (interface shape, injection point)
- Zombie-window retry interaction details

## Deferred Ideas

None raised — discussion stayed within phase scope. The reviewed-but-not-folded Vulkan todo remains pending for its own future phase.
