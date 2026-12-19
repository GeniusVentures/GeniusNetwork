---
phase: 03-live-validation
workstream: dagsync-reliability
reviewed: 2026-12-18T21:08:15-05:00
depth: deep
repo: W:\gnus\GeniusNetwork\SuperGenius
branch: dev_prioriteroute
diff_base: 02afc635f
diff_head: ec513b851
commits:
  - 222506cf6 chore: AddRoute no-op re-add logging demoted to trace
  - 60d46ed41 perf(crdt): gate head broadcasts on set change
  - fd65bdf40 feat(03-early): stage subscriptions
  - ec513b851 fix(crdt): rate-limited forced head broadcast for joiner pulls
reviewer: gsd-code-reviewer (primary) + codex/gpt-6.2-astra (second-opinion lane)
files_reviewed: 4
files_reviewed_list:
  - SuperGenius/src/account/GeniusNode.cpp
  - SuperGenius/src/crdt/crdt_datastore.hpp
  - SuperGenius/src/crdt/impl/crdt_datastore.cpp
  - SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp
findings:
  critical: 0
  high: 2
  medium: 1
  low: 2
  info: 4
  total: 9
status: issues_found
---

# Phase 03-Live Validation: Code Review Report

**Reviewed:** 2026-12-18T21:08:15-05:00
**Depth:** deep (per-file analysis + cross-file call-chain tracing into `globaldb.cpp`, `pubsub_broadcaster_ext.cpp`, `AccountMessenger.cpp`, `Blockchain.cpp`, gossip config in `thirdparty/libp2p`, `thirdparty/ipfs-pubsub`)
**Scope:** `git diff 02afc635f..ec513b851 -- src/` (4 files, +168/-12), the four live-session commits
**Status:** issues_found

Severity taxonomy per the output contract (critical/high/medium/low/info). Mapping to GSD tiers: critical+high are blocker-tier (must fix before ship); medium+low are warning-tier (should fix); info is advisory.

## Summary

The four commits are individually coherent and the operator's intent (memory-bounded head re-publish, staged subscriptions, joiner pull path) is largely implemented as documented. Two interactions, however, defeat the reliability goal this workstream exists for:

1. The change gate trusts `broadcaster_->Broadcast` success as "payload published" — but the broadcaster has a pre-existing silent no-op success path (no addresses), and one no-op tick now permanently suppresses identical heartbeats that the old 60 s retry design would have recovered (F-01).
2. The change gate removed periodic re-announcement of unchanged head sets, making the HeadRequest pull the only catch-up mechanism — yet the new processing-channel backfill is a single best-effort shot with no retry (F-02).

Everything the checklist asked to be verified as sound was verified sound: the forced-path's recording of the change-gate hash is correct and intended; no lock-ordering hazards exist (leaf mutex, never held across gossip I/O); the 60 s forced-window flood bound holds (signed HeadRequest handler runs on the single serialized gossip delivery lane; unknown topics are skipped before any map write); both new maps are bounded by local topic names, not attacker-controlled strings. Commit 222506cf6 is purely cosmetic with a correct level guard.

## Findings

### F-01: Silent broadcaster no-op success permanently poisons the change gate

**Severity:** high
**File:** `SuperGenius/src/crdt/impl/crdt_datastore.cpp:2081-2094` (interaction with `SuperGenius/src/crdt/globaldb/pubsub_broadcaster_ext.cpp:371-376`)
**Description:** `CrdtDatastore::Broadcast` records `lastBroadcastHeadHash_[topic]` (and `lastForcedBroadcastTime_[topic]` on the forced path) whenever `broadcaster_->Broadcast` returns success, per the comment "hash is recorded only after the broadcaster accepted the payload, so a failed send retries on the next tick." But "success" does not mean "published": `PubSubBroadcasterExt::Broadcast` returns `outcome::success()` **without publishing anything** when the peer info carries no addresses ("No addresses found for broadcasting.", `pubsub_broadcaster_ext.cpp:371-376`) — including the entire `peerInfo == none` fallback path that `RebroadcastHeads`/`BroadcastHeadsForTopics` hit whenever `GetPeerInfo()` fails (the pre-existing warn "broadcasts will retry per-call" documents that this path recurs and was designed to be retried per tick).
**Evidence:** After a no-op "success", the hash is recorded at `crdt_datastore.cpp:2089`; every subsequent heartbeat with the identical head set then exits early at `crdt_datastore.cpp:2067-2069` — forever, until the head set changes. Pre-gate behavior re-attempted every rebroadcast tick (default 60 s, `crdt_options.hpp:46`) and would publish once the node's addresses became available (early-boot windows before listeners/observed/relay addresses are populated, `BasicHost::getPeerInfo()` in `thirdparty/libp2p/src/host/basic_host/basic_host.cpp:47`). The forced path partially masks this for pull-capable joiners but also burns its 60 s window on the no-op.
**Fix:** Return `outcome::failure` from the no-addresses branch of `PubSubBroadcasterExt::Broadcast` (restores the gate's own "failed send retries" invariant; `RebroadcastHeads`/`BroadcastHeadsForTopics` already log failures). Thorough alternative: have the broadcaster report whether it actually published and record the gate hash only then. (Confirmed by codex finding 1.)

### F-02: One-shot best-effort RequestHeads backfill has no retry, and the change gate removed the safety net

**Severity:** high
**File:** `SuperGenius/src/account/GeniusNode.cpp:973-980` (supporting: `SuperGenius/src/account/AccountMessenger.cpp:170-174`)
**Description:** The processing-channel backfill is a single call to `account_->RequestHeads(...)`, whose failure (most plausibly `Error::NO_RESPONSE_RECEIVED` when `HasRequestPeers()` is false on a fresh joiner — "Expected until a peer has grafted onto the requests topic" per the existing `Blockchain.cpp` precedent) is only debug-logged. No retry is scheduled. Because 60d46ed41 suppresses peers' periodic re-announcement of unchanged head sets, a missed backfill means quiet-channel heads that existed before this node's boot are unrecoverable unless they later change or someone re-pulls. Nodes restarting with persisted trust (no park/re-entry cycle) get exactly one attempt; nodes that park in `WAITING_FOR_TRUST_GENESIS` get a second attempt only on trust-confirmation re-entry into `INITIALIZING_TRANSACTIONS`.
**Evidence:** `AccountMessenger::RequestHeads` returns failure when no request-topic peer exists (`AccountMessenger.cpp:170-174`); the new code discards it at `GeniusNode.cpp:974-980`; the cited "trust-bootstrap logging pattern" (`RequestTrustBootstrapHeads`, `GeniusNode.cpp:1543-1600`) actually **retries on an interval** (`trust_bootstrap_sync_interval_`) — the new code borrows its logging but not its retry. Additionally, the comment "a suppressed requester still receives the recent copy via mcache replay" (`crdt_datastore.hpp:760-763`) overstates a guarantee: mcache replay requires the joiner to have grafted into the topic mesh; it is likely, not assured, for a fresh subscriber.
**Fix:** Mirror `RequestTrustBootstrapHeads`: schedule the processing-channel pull on an interval (or bounded backoff) until success and/or first processing head observed, clearing the handle on success; soften the mcache-replay comment to "best effort". (Confirmed by codex finding 2.)

### F-03: Processing branch of a shared head sealed during the deferral window is permanently unrecoverable

**Severity:** medium
**File:** `SuperGenius/src/account/GeniusNode.cpp:843-860, 964-980` (mechanism at `SuperGenius/src/crdt/impl/crdt_datastore.cpp:1199-1222` and `:1438-1442`)
**Description:** The staged-listen deferral creates a window (INITIALIZING_DATABASE → INITIALIZING_TRANSACTIONS) in which FullNode-topic walks filter processing-named links (`GetLinksToFetch`: `topicNames_.find(link_name)`), yet the walked shared head is sealed (`markResolved`, terminal, never erased) and stored. When the processing listen later arms, re-announcements of the same head are skipped via `HasBlock`/`isResolved` (`HandleCIDBroadcast`), so that head's processing branch can never be fetched — even if the F-02 backfill succeeds. The in-code comment documents and accepts this ("pre-registration this content is unearnable anyway"), and the ordering claims themselves are accurate.
**Evidence:** Verified end-to-end: `AddTopicName(trust_topic)` at `GeniusNode.cpp:858` precedes `AddListenTopic(trust_topic)` at `:859` (and `GlobalDB::AddListenTopic` itself enrolls vocabulary before subscribing, `globaldb.cpp:717-727`); the processing channel's vocabulary is enrolled only at `:973`; seal/skip mechanics confirmed at `crdt_datastore.cpp:1199-1222` (HasBlock/isResolved skips) and `UpdateCRDTHeads` (`markResolved`), with the never-erased seal marker design noted at `crdt_datastore.cpp:1213-1218`.
**Fix:** If pre-boot processing history must be recoverable: enroll the processing-channel **name** into the walk vocabulary at INITIALIZING_DATABASE (`AddTopicName` only — the subscription can stay deferred) so shared-head walks fetch the branch pre-init, then recover via a guarded/forced walk after filters exist. Otherwise keep the accepted tradeoff, fix F-02 so the accepted-loss surface is not widened, and record the accepted limit in the phase docs. (Confirmed by codex finding 3.)

### F-04: TOCTOU between gate check and post-success record allows duplicate publishes (benign)

**Severity:** low
**File:** `SuperGenius/src/crdt/impl/crdt_datastore.cpp:2047-2070, 2084-2094`
**Description:** The gate check and the post-success record take `lastBroadcastHeadMutex_` in separate scopes, with `EncodeBroadcast` + gossip publish in between unlocked. A rebroadcast-tick broadcast and a delivery-lane forced broadcast for the same topic can both pass their checks and both publish; the last hash recorded may not be the last set published. No announcement is lost (each published set was actually published; the next tick re-evaluates against the recorded hash), and remote gossip seen-cache (1.5 min) drops identical duplicates — so consequences are bounded to redundant payloads.
**Evidence:** Lock scopes verified in source: the mutex is a leaf lock, never held across broadcaster I/O; all forced calls are serialized on the single gossip delivery lane (`gossip_pubsub.hpp` delivery-lane comment), so two signed requests cannot race the forced limiter — only timer-thread vs delivery-lane interleavings exist. No lock-ordering hazard found.
**Fix:** Optional hardening: coalesce per-topic in-flight broadcasts (per-topic flag or pending-snapshot queue) so publication per topic is serialized while the mutex stays released during gossip I/O. Acceptable to document as benign instead. (Confirmed by codex finding 4, severity adjusted medium → low as no correctness break is reachable.)

### F-05: Gate maps have no eviction when topics retire

**Severity:** low
**File:** `SuperGenius/src/crdt/crdt_datastore.hpp:756, 765`
**Description:** `lastBroadcastHeadHash_` and `lastForcedBroadcastTime_` are only ever inserted (`crdt_datastore.cpp:2089, 2092`), never erased. Growth is bounded by **local** topic names — attacker-supplied topic strings in a HeadRequest cannot create entries because `BroadcastHeadsForTopics` skips topics absent from the local heads map (`crdt_datastore.cpp:1838-1843`) before `Broadcast` is called — but if local topics churn (per-account address topics across account switches, per-network channels), stale entries accumulate for the datastore's lifetime.
**Evidence:** All three `Broadcast` call sites keyed by raw topic name consistently (`RebroadcastHeads` from `GetTopicNames()`, `BroadcastHeadsForTopics` from head-map-filtered requested topics, writes via `pendingBroadcastTopics_`); no erase path exists for either map.
**Fix:** Erase a topic's gate entries when the topic's heads are retired/erased, or prune entries older than a bound on insert. Low urgency given bounded key space. (Confirmed by codex finding 6.)

### F-06: Full head-set hashing before the forced-window check; full head-list fetch per request

**Severity:** info
**File:** `SuperGenius/src/crdt/impl/crdt_datastore.cpp:2034, 1797-1866` (`HashHeadSet` at `:46-75`)
**Description:** `HashHeadSet` (CID `toString` + sort + FNV-1a) runs before the forced-window check, so suppressed pulls still pay it; and `BroadcastHeadsForTopics` calls `heads_->GetList()` with no topic filter, fetching the **full** head list per incoming HeadRequest (the publish rate is bounded to one per topic per 60 s, but per-request processing is not). The GetList-per-request cost is pre-existing (`GlobalDB::RequestHeadBroadcast` chain predates this phase); the hashing cost is new.
**Evidence:** `crdt_datastore.cpp:2034` computes the hash unconditionally; `BroadcastHeadsForTopics` at `:1812` uses `heads_->GetList()` while `RebroadcastHeads` demonstrates the filtered form `heads_->GetList(topics_to_broadcast)` at `:1751`.
**Fix:** Check the forced window before hashing; pass the requested topics into `GetList(topics)`. (Confirmed by codex finding 5, recorded as info: performance-only, out of v1 core scope.)

### F-07: "Broadcasted N heads" success log fires even when the forced broadcast was suppressed

**Severity:** info
**File:** `SuperGenius/src/crdt/impl/crdt_datastore.cpp:1856-1861`
**Description:** Suppression inside `Broadcast` returns `outcome::success()`, so `BroadcastHeadsForTopics` logs "Broadcasted {} heads for topic {}" even when nothing was published. For an operator-paced debugging workstream this is actively misleading during live triage (an operator sees "broadcasted" while the joiner sees nothing).
**Fix:** Have `Broadcast` report whether it published (out-param or distinct result) and log suppression accurately at the call site.

### F-08: Test seam is dead code; neither new gate has direct test coverage

**Severity:** info
**File:** `SuperGenius/src/crdt/crdt_datastore.hpp:624-625`, `SuperGenius/src/crdt/impl/crdt_datastore.cpp:2098-2103`
**Description:** `SetForcedBroadcastMinIntervalForTest` is declared and defined but referenced by no test in `SuperGenius/test` or `GeniusSDK`. No test exercises the change gate (identical set suppressed, changed set published) or the forced rate limiter (within window suppressed, zero-interval seam publishes). Existing suites touch the path only incidentally (`BroadcastHeadsForTopics` calls in `globaldb_erase_test.cpp` / `globaldb_reliability_test.cpp`).
**Fix:** Add a focused unit test using the seam: (1) identical re-broadcast suppressed via the change gate, changed set published; (2) forced broadcast within 60 s suppressed, after `SetForcedBroadcastMinIntervalForTest(0)` every forced call publishes; (3) forced publish records the change-gate hash (next identical heartbeat suppressed).

### F-09: Suppressed-forced debug log fires once per suppressed request under flood

**Severity:** info
**File:** `SuperGenius/src/crdt/impl/crdt_datastore.cpp:2054-2058`
**Description:** Each suppressed HeadRequest logs a debug line inside the window. A flood of signed requests within one 60 s window produces a per-request log echo — the same firehose class 222506cf6 just fixed for `AddRoute`, albeit bounded by request rate rather than redelivery loops.
**Fix:** Demote to trace, or log the suppression once per window expiry.

## Checklist questions from the review scope (verified)

- **Change-gate + forced interaction (forced path records the change-gate hash):** Intended and correct. The forced publish just published the identical set; suppressing the next identical heartbeat is exactly the gate's purpose, and a *failed* forced publish records nothing (`crdt_datastore.cpp:2082-2086` returns before the record block), so retries remain possible. Not a defect — the defect is what "success" means (F-01).
- **Concurrency / lock ordering:** No hazards. `lastBroadcastHeadMutex_` is a leaf mutex held only for map lookups and writes, never across `EncodeBroadcast` or gossip publish; no other lock is taken while it is held. The rebroadcast timer and CRDT write events converge on the same rebroadcast thread (`UpdateCRDTHeads` queues `pendingBroadcastTopics_` and notifies `rebroadcastCv_`), and all HeadRequest handling is serialized on the single gossip delivery lane — so the forced limiter cannot be raced by concurrent requesters. Residual timer-vs-lane duplication is F-04 (benign).
- **fd65bdf40 state-machine ordering:** Sound. Vocabulary-before-listen holds (`GeniusNode.cpp:858-859`, plus `GlobalDB::AddListenTopic` enrolling first at `globaldb.cpp:717-727`); the interim bootstrap-membership filter is installed before the first listen on private nodes (`GeniusNode.cpp:821-838`), so the earlier FullNode listen opens no ungated ingest window; the deferred processing listen arms at the top of INITIALIZING_TRANSACTIONS **before** the trust gate parks the node — parked nodes keep the listen armed (subscriptions persist), and trust-confirmation re-enters INITIALIZING_TRANSACTIONS (`GeniusNode.cpp:1051, 1069-1073`) for a second backfill attempt. WAITING states do reach the re-entry path; FATAL never needs to. Residual caveats are F-02/F-03.
- **Best-effort one-shot RequestHeads:** Not acceptable as-is — F-02.
- **Signed-HeadRequest flood:** Bounded. `HandleHeadRequest` verifies the signature before dispatch (`AccountMessenger.cpp:1845-1853`); the per-topic 60 s TTL holds (serialized lane, check under the same mutex as the record); unknown topics are skipped before any map write, so no attacker-driven map growth. A signing key is free to create, but the amplification bound is one publish per topic per window per server — the pre-gate heartbeat baseline. Residual per-request processing cost is F-06 (pre-existing chain).
- **Map growth:** Bounded by local topic names (see F-05). No unbounded growth.
- **222506cf6 log demotion:** Cosmetic and correct. The guard `logger_->level() <= spdlog::level::trace` is equivalent to `== trace` (trace is the lowest enum value), matching the codebase's existing guard idiom (`crdt_datastore.cpp:1789`); no behavior change.
- **Comment accuracy checks:** gossip `message_cache_lifetime` default is 2 minutes (`thirdparty/libp2p/include/libp2p/protocol/gossip/gossip.hpp:64-66`, not overridden by `GossipPubsub::GetDefaultConfig`), and the rebroadcast default is 60 s (`crdt_options.hpp:46`) — both in-code claims are accurate; the mcache-*replay guarantee* claim is overstated (F-02).

## Second opinion (codex)

- **Lane:** required per the codex-review skill; run succeeded (no fail-closed condition).
- **Invocation:** `codex -a never exec --ephemeral -m gpt-6.2-astra -c model_reasoning_effort="low" -s read-only --skip-git-repo-check -o %TEMP%\copilot-review-out.md -` with a self-contained ASCII prompt (four commit descriptions, full diff `02afc635f..ec513b851 -- src/`, the evaluation questions, and repo-verified context facts). Run from `W:\gnus\GeniusNetwork`.
- **Model:** gpt-6.2-astra, reasoning effort low, read-only sandbox.
- **Verdict:** CHANGES REQUIRED, 6 findings.
- **Dispositions (each independently re-verified against the actual source):**
  - Codex #1 (high, silent broadcaster success poisons the gate) — **confirmed**, F-01.
  - Codex #2 (high, one-shot backfill can permanently miss quiet heads) — **confirmed**, F-02.
  - Codex #3 (medium, sealed shared-head branch unrecoverable) — **confirmed**, F-03; note the in-code comment already documents the acceptance, so the actionable half is F-02.
  - Codex #4 (medium, gate check-then-act race) — **confirmed with severity adjustment to low** (F-04): no correctness break is reachable; duplicates are dropped by remote seen-cache; forced requests cannot race each other on the serialized delivery lane.
  - Codex #5 (low, hashing before limiter check + per-request full head-list fetch) — **confirmed, recorded as info** (F-06): performance-only, out of v1 core scope.
  - Codex #6 (low, map retention without eviction) — **confirmed**, F-05.
- **Rejected claims:** none — every codex finding survived source verification. Findings F-07, F-08, F-09 are the primary reviewer's own additions beyond the codex lane.

---

_Reviewed: 2026-12-18T21:08:15-05:00_
_Reviewer: gsd-code-reviewer, with codex/gpt-6.2-astra second-opinion lane (findings independently verified against source)_
_Depth: deep_
