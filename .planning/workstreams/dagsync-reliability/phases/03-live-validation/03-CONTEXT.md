# Phase 3: Live Validation - Context

**Gathered:** 2026-12-15
**Status:** Ready for planning

<domain>
## Phase Boundary

The milestone's evidence loop closes: the real GeniusFunding app (the client whose logs produced the investigation evidence) runs the new SuperGenius code against the untouched staging fleet as a fresh joiner, and the measured pathology is proven gone by **quantified** comparison against the investigation baseline — attribution credit correct (blocks-served credit on the peers that actually served; no fabricated `ever_connected` on the dead peer), dead-peer dial cadence ladder-shaped (escalating toward the 30-min never-connected cap, not the flat 15–40s / 86 dials-per-hour treadmill), and sync health observably improved (no-route distinct from all-peers-exhausted at job level; the 3,584-vs-6 visibility gap closed).

Platform and division of labor: a Windows desktop app session — the agent builds SuperGenius (`dev_prioritizeroute`) and GeniusSDK locally and installs the DLL; the operator drops it into GeniusFunding and runs the live session. Evidence = the app's `sgnslog2.log` plus the new counters/rollups, quantified by one-off analysis and staged in the phase dir. Out of scope: full READY convergence (JOIN-01 genesis bootstrap, JOIN-02 pubsub request lane — deferred v2), staging-fleet changes, firewall/topology changes, new observability code (the phase reads what Phases 1–2 built; only milestone-caused fix-at-cause findings may touch code, per the Phase-2 SC#1 posture).

</domain>

<decisions>
## Implementation Decisions

Numbering continues the workstream's D-series (Phase 1: D-01..D-09; Phase 2: D-10..D-19).

### Platform & delivery lane
- **D-20:** Windows desktop app is the live-validation platform — the operator runs the GeniusFunding app on Windows and owns the session; log capture is direct from the app's write-base directory (no adb/device hop, no WSL APK packaging this phase).
- **D-21:** Local build lane for the evidence binary — the agent builds SuperGenius + GeniusSDK from the local trees; the operator drops the DLL into GeniusFunding and runs it. No CI tag-build chain (no SuperGenius/GeniusSDK tag dispatch) for this phase's evidence artifact; the branch is already CI-validated by Phase 2's arbiter runs, and build provenance is the local build log captured as evidence.
- **D-22:** **Release DLL** — initially picked Debug (local-loop-tree convenience), flipped to Release once the sink mechanics were surfaced: only Release (without `SGNS_PRINT_LOGS`) gives the `sgnslog2.log` file sink in the app's write-base dir — the exact artifact format the investigation baseline came from; Debug builds define `SGNS_DEBUGLOGS`, sending all sinks to console. Log **levels** are operator-controlled via the app's `log_config.json` in either build (`LoadLogConfig` sets levels/flush_on only, never sinks; `InitLoggers` already configures `GraphsyncDAGSyncer`/`CrdtDatastore` at debug level in both branches — the shipped JSON `"err"` values are what gate them). Session-config consequence: the run's `log_config.json` must raise `GraphsyncDAGSyncer` to `debug` (per-peer dial/serve/no-route counter lines are debug-level) and `CrdtDatastore` to `info`-or-above (the WARN sync-health rollup is filtered at `err`); the operator owns setting them.

### Live session protocol
- **D-23:** Fresh-joiner state is inherent — the app recently changed package name, so its data directory is new by construction. The phase **verifies** fresh state (data dir empty at session start: no CRDT DBs, no routes, no accumulated stats) rather than constructing it with a wipe recipe.
- **D-24:** Open-ended, operator-decided session duration — "until I decide to stop". No fixed duration gate; the evidence window is the actual captured log span. All rate-based measurements (dials/hour, no-route lines/hour) are normalized per-hour over the measured window, and the window boundaries are derived from the log timestamps, not assumed.
- **D-25:** Evidence handoff by pointer — after the session, the operator points at the log directory; the agent reads from that path and stages trimmed evidence into the phase evidence dir (raw logs trimmed to relevant sections, per the D-13 pattern).

### Measurement & baseline
- **D-26:** Original investigation evidence is hunted and **copied into the phase evidence dir early** — before anything can overwrite it (the old-package documents dir likely still holds the original client `sgnslog2.log`; journal forensics if reachable). If the originals are found and parseable, the same analysis runs on both baseline and live logs (strongest apples-to-apples); otherwise the comparison is against the documented numbers: 86 dials/hour at flat 15–40s cadence to the dead peer, 3,584 per-CID "No route" + 1,292 "No usable route candidates" per session vs ~6 visible job failures.
- **D-27:** One-off log analysis — the quantification (per-peer dial timestamps, inter-dial gap sequence, dials/hour, no-route counts, rollup fields) runs during verification as a single pass; no parser script is committed. VERIFICATION presents the extracted numbers with their extraction method stated.

### Convergence & findings
- **D-28:** Convergence is measured from the rollup + job accounting the milestone already built — jobs completed/failed/given-up over the session, the no-route vs all-peers-exhausted split, and head-advance evidence visible in the log. Zero new instrumentation; the SC#3 observability surface IS the measurement.
- **D-29:** Hub fullnode journal is contingency-only — captured solely if client-side evidence leaves an open question (credit looks wrong, a serving peer is unidentifiable); it is not a default evidence leg.
- **D-30:** Findings posture mirrors Phase 2's SC#1: anything attributable to the milestone's own code (wrong credit, ladder not engaging, new crash in the touched surface) is **fixed at cause within this phase**; JOIN-01/02-family findings (genesis bootstrap ordering, off-host pubsub request lane) are documented and dispositioned as out-of-scope, never engineered here.

### the agent's Discretion
- Exact quantitative acceptance thresholds — what numeric shape "ladder-shaped" must show (monotone escalating inter-dial gaps toward the 30-min cap, a dials/hour bound vs the 86/hour baseline) and what delta counts as "observably improved" for SC#3/SC#4 — the planner/verifier derives them from the roadmap criteria and the actual log data.
- The local Windows Release build mechanics (build tree configuration, TESTING.md conventions, GeniusSDK link against the local SuperGenius tree) and the build-log evidence captured for provenance.
- Where the original investigation logs are hunted (old-package documents dir, operator-named locations) and the trim policy when staging them.
- The exact `log_config.json` level set proposed to the operator for the session (which loggers at which levels) — the operator applies it.

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Workstream planning
- `.planning/workstreams/dagsync-reliability/ROADMAP.md` — Phase 3 goal, the four success criteria, and the phase note (staging fleet as the undialable-provider environment; JOIN-01/JOIN-02 explicitly out of scope)
- `.planning/workstreams/dagsync-reliability/REQUIREMENTS.md` — VAL-01, the investigation baseline numbers, the out-of-scope table (no fleet changes, no firewall changes)
- `.planning/workstreams/dagsync-reliability/phases/01-implementation/01-CONTEXT.md` — D-01..D-09 (attribution mechanics, fleet pattern, zombie rules the live evidence validates)
- `.planning/workstreams/dagsync-reliability/phases/02-testing-integration-hardening/02-CONTEXT.md` — D-10..D-19 (esp. D-12/D-13 evidence read-back + phase-dir staging, D-14 local Windows tree, D-15 tag-build lane context)
- `.planning/research/SUMMARY-dagsync-reliability-2026-12-11.md` — the investigation evidence chain, the measured pathology (86 dials/hour, miscredit mechanism, 3,584-vs-6 gap), expected post-fix dial shape

### Source seams (logging & observability — where the live evidence comes from)
- `SuperGenius/src/account/GeniusNode.cpp` — `InitLoggers` (~:1656–1820: sink selection via `SGNS_DEBUGLOGS`; `GraphsyncDAGSyncer`/`CrdtDatastore` configured debug-level in BOTH branches; `logdir = base_path + "/sgnslog2.log"` only when neither `SGNS_DEBUGLOGS` nor `SGNS_CONSOLE_LOG_TESTS`), `LoadLogConfig` (:681: reads `write_base_path_/log_config.json`, sets ONLY levels/flush_on), `ConfigureLogger` (:2519: flush_on at level)
- `SuperGenius/src/base/logger.cpp` — `createLogger` sink selection (`basic_file_sink` when basepath non-empty, else `stdout_color_mt`; `spdlog::get(tag)` first-sink-wins process-wide)
- `SuperGenius/build/CommonBuildParameters.cmake` — the `SGNS_DEBUGLOGS` define gate (non-Release defines it; Release defines it only with `SGNS_PRINT_LOGS`) — why the DLL must be Release for the file sink
- `SuperGenius/src/crdt/impl/crdt_datastore.cpp` — the sync-health WARN rollup gate + line format (:110–:158), `GetSyncHealth` (:2488), give-up accounting
- `SuperGenius/src/crdt/crdt_datastore.hpp` — `SyncHealth` struct, `kSyncHealthRollupInterval{60}` (:815)
- `SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp` — the per-peer counter log lines (dial attempts :1540, blocks served :1552, no-route skip :1577 — all debug level), `GetPeerStatsSnapshot`/skip-counter exposure (:1689)

### App side (GeniusFunding — sibling repo, outside this workspace root)
- `W:/gnus/GeniusFunding/src/app/assets/network_config.json` — the staging bootstrap peer (`/dns4/sg-fullnode-1s.gnus.ai/tcp/41273/ipfs/12D3KooW...`); the fleet side of the live session
- `W:/gnus/GeniusFunding/src/app/assets/log_config.json` — the shipped per-logger level map (`GraphsyncDAGSyncer: "err"`, `CrdtDatastore: "err"` — the gate D-22's session config raises)
- GeniusWallet precedent (log-capture mechanics, package/documents-dir layout): `W:/gnus/GeniusNetwork/GeniusWallet/.planning/reference/FRESH-INSTALL-RECIPE.md` — where `sgnslog.log`/`sgnslog2.log` land per package; useful for locating the old-package investigation logs per D-26

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- The Phase 1/2 observability surface IS the measurement instrument: `GetSyncHealth` (jobs pending/completed/failed/retrying/given-up + skip counters), `GetPeerStatsSnapshot` (per-peer dial attempts/failures, blocks served), the 60s WARN sync-health rollup, and the debug-level per-peer counter lines — all already validated against known ground truth in Phase 2 (D-16)
- `sgnslog2.log` file-sink mechanics (Release + no `SGNS_PRINT_LOGS`): logs land at `<app write-base>/sgnslog2.log` with the app passing its documents dir as base path — the same artifact the investigation baseline came from
- The local Windows build trees (SuperGenius `build/Windows/` Debug tree per D-14; this phase adds the Release leg) and GeniusSDK's local link against the SuperGenius tree
- The investigation baseline numbers documented in REQUIREMENTS/research as the fallback comparison (D-26)

### Established Patterns
- Pushes are ALWAYS manual by the operator; agents never push (standing rule, reaffirmed every phase)
- Evidence lives in the phase dir, committed with the phase's docs (D-13); raw logs trimmed to relevant sections
- CI is the green arbiter for suite work (D-10) — but this phase's evidence artifact is local-build + live-session, not CI-run, per D-21
- The staging fleet is running and configured; log_config applied ops-side (out-of-scope table) — the phase changes nothing fleet-side

### Integration Points
- GeniusSDK DLL → GeniusFunding app FFI load (the operator's drop point); the DLL carries the `dev_prioritizeroute` code (attribution, stats, ordering, observability)
- The app's write-base dir hosts both `log_config.json` (levels) and `sgnslog2.log` (evidence) — one directory to point at after the session (D-25)
- The app bootstraps from `sg-fullnode-1s.gnus.ai:41273` (reachable hub); the firewalled staging ports (41729/42181/42795/43118) provide the real undialable peers — no fleet-side setup needed

</code_context>

<specifics>
## Specific Ideas

- Division of labor (verbatim): "You can build/install supergenius and SDK, I can drop the dll into GeniusFunding and run it"
- Log levels (verbatim): "I can inform logs with the json config, so it doesn't really matter" — the operator owns the session's `log_config.json`; the phase proposes the needed logger levels, the operator applies them
- Fresh state (verbatim): "I recently had the app change package name so it'll probably be inherently wiped" — verify, don't construct
- Duration (verbatim): "Until I decide to stop I guess" — open-ended session, normalized measurements
- Evidence handoff (verbatim): "I'll point to dir."
- Baseline preservation (verbatim): "I think they might be available, but you should copy them in case they get overwritten" — copy the originals into the phase evidence dir EARLY, before the session, not after

</specifics>

<deferred>
## Deferred Ideas

None — discussion stayed within phase scope.

</deferred>

---

*Phase: 3-Live Validation*
*Context gathered: 2026-12-15*
