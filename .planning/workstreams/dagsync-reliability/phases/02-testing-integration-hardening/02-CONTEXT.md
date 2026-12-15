# Phase 2: Testing & Integration Hardening - Context

**Gathered:** 2026-12-14
**Status:** Ready for planning

<domain>
## Phase Boundary

A verification and hardening phase for Phase 1's deliverables — no new requirements, no new capabilities. What Phase 1 built is made trustworthy four ways: the existing CI full-suite matrix (the SC#1 "full relevant suites" arbiter — Linux, OSX, Windows/Release test lanes) runs green for milestone-caused changes, with pre-existing failures/skips proven at the pre-milestone commit and documented as baseline rather than fixed; the flaky failure classes SC#2 names (wall-clock blacklist/backoff assertions, multi-node fixture port/undialability pitfalls) are engineered out on the milestone's surface only; the Phase 1 counters are validated against known ground truth at both test layers (fake-seam unit exactness + real-swarm fleet exact counts), including failure-reason attribution on the same SyncHealth surface; and the OSX/iOS moltenvk-linking legs are validated by carrying the linking changes from SuperGenius `dev_coldstorage_additions` against the thirdparty `test_coldstorage` release tag — Mac and iOS must link and run as expected.

Change surface stays SuperGenius-only on `dev_prioritizeroute` (no thirdparty modification, no submodule-pin ceremony — the `test_coldstorage` tag and `dev_coldstorage_additions` carry are consumption of already-existing artifacts, not thirdparty edits). CI evidence is captured in the phase dir; pushes remain manual by the operator at all times.

</domain>

<decisions>
## Implementation Decisions

Numbering continues Phase 1's D-01..D-09 (see `phases/01-implementation/01-CONTEXT.md`).

### Suite green & baseline policy

- **D-10:** CI is the SC#1 green arbiter. The existing SuperGenius CI full-suite matrix across desktop platforms (`SuperGenius/.github/workflows/cmake.yml` — `RUN_TESTS` true for Linux, OSX, and Windows+Release) IS the "full relevant test suites run green" mechanism. No bespoke local suite-list expansion is built; the phase's suite work is holding that matrix green for changes this milestone caused. The general flakiness some tests already exhibit is tolerated — **Reversibility:** reversible (a policy, not code).
- **D-11:** Pre-existing failures are proven + documented, not fixed. A scoped test failing identically at the pre-milestone commit (`f29102810` / `develop`) is documented baseline — not this milestone's regression, not fixed in this phase. Failures the new code caused are fixed at their cause per SC#1. Pre-existing skips stay and are listed in the baseline; this phase adds no skips or suppressions of its own — **Reversibility:** reversible.

### CI evidence & local loop

- **D-12:** CI evidence = trigger + read back. The operator pushes/triggers the CI matrix at agreed checkpoints; the phase reads run results back read-only via `gh` CLI (`gh run view` / `gh run watch` — no pushes by agents, per the standing rule that pushes are always manual by the user) and captures what it reads as phase evidence — **Reversibility:** reversible.
- **D-13:** Evidence lives in the phase dir, committed under `phases/02-testing-integration-hardening/` (raw logs trimmed to relevant sections; VERIFICATION and summaries reference them) — **Reversibility:** reversible.
- **D-14:** Local iteration loop is Windows Debug only — the existing `SuperGenius/build/Windows/Debug` tree, test binaries + `ctest`, per the TESTING.md no-scratch-build convention. Release/Linux/OSX validation rides CI — **Reversibility:** reversible.

### MoltenVK / OSX+iOS build legs

- **D-15:** Carry the moltenvk linking changes from SuperGenius branch `dev_coldstorage_additions` (the iOS and OSX linking changes) onto the working branch. Thirdparty side consumes the existing `test_coldstorage` release tag via the SuperGenius tag-build CI pipeline (`SuperGenius/.github/workflows/build-release-tags.yml`, `THIRDPARTY_TAG`). **Mac AND iOS must link and run as expected** — that is the SC#4 validation target, not merely "compiles" — **Reversibility:** costly — the carry is a cross-branch transplant onto `dev_prioritizeroute`; undoing it after suite evidence references it means reverting link wiring on two platform legs at once.

### Counter ground-truth validation (SC#3)

- **D-16:** Both layers, exact counts, one surface. Unit-seam tests (`FakeGraphsync` + `ManualClock`) assert exact expected counts — dials to the dead peer, blocks served by the live peer, no-route failures — with `==` on the per-peer counters and on `SyncHealth`; fleet-level exact counts extend `GlobaldbReliabilityTest` (real swarm, CI-covered realism). Coverage includes the failure-reason attribution counts (no-route vs all-peers-exhausted vs in-flight-blocked vs given-up) that ride the same `SyncHealth` struct. OBS-01 log lines are NOT part of measurement validation — counters and SyncHealth only; log-parsing assertions stay out (brittle) — **Reversibility:** reversible (new tests).
- Note: decay-on-read / idle-retention stats (REL-01) stay covered by Phase 1's tests — NOT extended into the ground-truth scenario (user declined the "+ Decay & idle" option).

### Flaky-class hardening (SC#2)

- **D-17:** Sweep scope is the milestone surface only — Phase 1's tests plus any scoped-suite test that touches blacklist/backoff timing or multi-node fixtures (SC#2's named classes). NOT a full-suite de-flaking pass — the user's tolerance for general flakiness rules that out — **Reversibility:** reversible.
- **D-18:** Non-flakiness evidence is the PR's CI runs. No formal local N-repeat gate. The eventual PR auto-runs CI tests multiple times; "it goes green even if it takes a couple of tries for one platform or another" is normal and acceptable. Only NEW flakiness (not the general pre-existing kind) triggers engineering work in this phase — **Reversibility:** reversible (policy).
- **D-19:** Port defense is audit + grep gate. Audit the scoped multi-node tests for hardcoded ports; a scripted/grep check asserts the production 40000s band never appears in test sources. D-09's OS-assigned wildcard-bind pattern stays the rule; no port-allocation helper is built — **Reversibility:** reversible.

### the agent's Discretion

- Exact ground-truth scenario parameters (N dials / M serves / K no-route) — planner derives from the fake-seam mechanics
- Which CI checkpoints trigger matrix runs (post-fix vs phase-end) — negotiated with the operator during execution
- Log trim policy — which sections of captured CI/build logs are kept in the phase dir
- Grep-gate shape — plan verification step vs a scripted check committed to the repo
- How iOS "run as expected" is evidenced — iOS legs are outside `cmake.yml`'s RUN_TESTS lane; researcher clarifies what "run" means there (tag-build pipeline behavior, test-binary link evidence, or leg-specific runs)
- Mechanics of the `dev_coldstorage_additions` carry (cherry-pick vs merge) — planner and operator coordinate; no branch ceremony baked in

### Folded Todos

None folded — the single matched todo was reviewed and left pending again (see Deferred).

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Workstream planning
- `.planning/workstreams/dagsync-reliability/ROADMAP.md` — Phase 2 goal + the four success criteria (suite green, flaky classes out, counters validated, build legs linked)
- `.planning/workstreams/dagsync-reliability/REQUIREMENTS.md` — Phase 2 carries no new requirements (exercises Phase 1's VEND/ATTR/REL/OBS deliverables); out-of-scope table
- `.planning/workstreams/dagsync-reliability/phases/01-implementation/01-CONTEXT.md` — Phase 1 decisions D-01..D-09 carried forward (injected clock D-06, fabricated routes D-08, GossipPubSub fleet pattern D-09, RAII blacklist-backoff guard)
- `.planning/workstreams/dagsync-reliability/phases/01-implementation/01-VERIFICATION.md` — the 34/34 green baseline: suite/binary inventory, environment evidence (branch `dev_prioritizeroute`, HEAD `99dc6498f`, 22 commits over `f29102810`), open advisories WR-03/WR-11
- `.planning/workstreams/dagsync-reliability/phases/01-implementation/01-REVIEW-DISPOSITION.md` — hand-triaged open warnings (WR-03 state-miss window, WR-11 fleet predicate) — consult if suites expose related behavior

### CI / build pipelines
- `SuperGenius/.github/workflows/cmake.yml` — the CI matrix (Linux/OSX/iOS/Android/Windows), `RUN_TESTS` lane (Linux, OSX, Windows+Release), ctest invocation, self-hosted runners, macOS crash diagnostics
- `SuperGenius/.github/workflows/build-release-tags.yml` — tag-build pipeline with `THIRDPARTY_TAG` download (the `test_coldstorage`-tag lane D-15 consumes)
- `moltenvk-static-migration-handoff.md` — MoltenVK static-build migration context (repo root, 2026-10-16): macOS/iOS consumers wired to `moltenvk/lib/libMoltenVK.a`

### Source seams (the Phase 1 deliverables under test)
- `SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp` + `SuperGenius/src/crdt/graphsync_dagsyncer.hpp` — attribution/credit/ordering surface, `GetPeerStatsSnapshot`, skip counters
- `SuperGenius/src/crdt/impl/crdt_datastore.cpp` + `SuperGenius/src/crdt/crdt_datastore.hpp` — `SyncHealth` struct (~:124), `GetSyncHealth` (~:2488), job accounting, WARN rollup cadence

### Test assets
- `SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp` — the 24-test fixture (failover credit, ladder escalation, ordering, zombie)
- `SuperGenius/test/src/graphsync/fake_graphsync.hpp` / `.cpp`, `manual_clock.hpp`, `blacklist_backoff_guard.hpp` — the injectable seam the exact-count ground-truth tests build on
- `SuperGenius/test/src/crdt/crdt_datastore_sync_health_test.cpp` — the 7 sync-health tests
- `SuperGenius/test/src/crdt/globaldb_reliability_test.cpp` — the 3 real-swarm fleet tests (D-16's fleet layer)
- `.planning/codebase/TESTING.md` — build-tree + ctest convention (no scratch builds), test-binary locations, run commands

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- `FakeGraphsync` + `ManualClock` + `BlacklistBackoffGuard` (test/src/graphsync/) — the deterministic seam: CID-keyed ground truth, injected clock, RAII-guarded process-global backoff override. D-16's unit layer is new tests against these, not new infrastructure
- `GlobaldbReliabilityTest` fleet (globaldb_reliability_test.cpp) — real-swarm scenarios with fabricated undialable routes per D-08; the fleet layer for D-16 extends this
- GossipPubSub fleet recipe (D-09, from `globaldb_erase_test.cpp` / `crdt_erase_test.cpp` / `account_messenger_test.cpp`): per-node `Start(0, {}, "0.0.0.0", {"127.0.0.1"})`, OS-assigned ports, documented teardown order
- ctest + test-binary infrastructure (`SuperGenius/test/`, `addtest()` macro, binaries in `build/Windows/Debug/test_bin/Debug/`)
- `gh` CLI (read-only) — CI run result read-back per D-12

### Established Patterns
- Injected-clock assertions over wall-clock: state transitions and counters, never elapsed time (D-06; SC#2's mechanism)
- `SyncHealth` is one owning module — by-value snapshot of datastore + dagsyncer state; skip counters and per-peer stats typed as the dagsyncer's own return types, no mirrored structs
- Counters change only on verified events; health reads are pure snapshot reads
- The three-tier blame taxonomy and advisory-only ordering constraints from Phase 1 stay intact under test

### Integration Points
- Per-peer counters read via `GraphsyncDAGSyncer::GetPeerStatsSnapshot` / `GetSkipCounters`; job-level surface via `CrdtDatastore::GetSyncHealth`
- CI consumes thirdparty via release tags (`THIRDPARTY_TAG` in `build-release-tags.yml`); the `test_coldstorage` tag is the coldstorage-built statics lane
- OSX/iOS link wiring lives in `SuperGenius/build/OSX/CMakeLists.txt` and `SuperGenius/SGProcessingManager/cmake/CommonBuildParameters.cmake` (Vulkan::Vulkan imported target) — the surfaces the D-15 carry touches

</code_context>

<specifics>
## Specific Ideas

- The user's CI-centric stance (verbatim, on suite scope): "CI Runs a full suite for all desktop platforms as is, I think that is sufficient with some room for the general flakyness some tests exhibit."
- The user's repeat-policy stance (verbatim): "Lets just make sure it goes green even if it takes a couple of tries for one platform or another, this is normal, and unless it's a new flakyness I'm not concerned."
- The user's build-leg directive (verbatim): "Mac and ios must link and run as expected." — iOS included, not just OSX.
- Standing operator rule: pushes are ALWAYS manual by the user. Agents never push; CI triggering is operator-owned; the phase only reads results back (D-12).

</specifics>

<deferred>
## Deferred Ideas

None — discussion stayed within phase scope.

### Reviewed Todos (not folded)
- "Fix Vulkan capability-probe deadlock/crash in ProcessingManager::Create path" (`.planning/todos/pending/2026-08-10-fix-vulkan-capability-probe-deadlock-in-processingmanager-cr.md`) — matched this phase again only by generic keywords (`supergenius`, area `testing`); Vulkan/ProcessingManager scope is unrelated to CRDT dagsync hardening. Reviewed in Phase 1, reviewed again now, left pending for its own future phase.

</deferred>

---

*Phase: 2-Testing & Integration Hardening*
*Context gathered: 2026-12-14*
