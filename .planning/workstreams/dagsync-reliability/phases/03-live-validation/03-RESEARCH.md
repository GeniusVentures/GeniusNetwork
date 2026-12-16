# Phase 3: Live Validation - Research

**Researched:** 2026-12-16
**Domain:** Live-session evidence gathering and quantified log analysis — local Windows Release DLL build lane, GeniusFunding app integration, baseline artifact preservation, one-off log measurement (workstream `dagsync-reliability`)
**Confidence:** HIGH — every load-bearing operational claim was verified by direct read of source at file:line or direct measurement on this machine (2026-12-16); build-duration figures are estimates anchored on observed artifact mtimes

## Summary

The phase's evidence loop is mechanically closed on this machine today. The local Release build lane exists and is fully wired: both `SuperGenius/build/Windows/Release` and `GeniusSDK/build/Windows/Release` are configured VS-2022 trees, the SDK links `sgns::genius_node` from the SuperGenius Release export area (`GeniusSDK/cmake/CommonBuildParameters.cmake:422-462`), and the produced artifact is `GeniusSDK_shared.dll` (63.3 MB) — the exact name the app loads via `DynamicLibrary.open('GeniusSDK_shared.dll')`. But every artifact in the chain is **stale relative to the milestone code**: SuperGenius Release libs date 2026-12-04 20:57-21:03, the GeniusSDK DLL 2026-12-07, and the branch HEAD is 2026-12-15 (`dev_prioritizeroute` @ `02afc635f`). The thirdparty Release statics (2026-12-04) remain valid — only CI-workflow commits (`bfcec3f`) touch the thirdparty tree since — so the rebuild is SuperGenius Release + SDK DLL only, no thirdparty rebuild, honoring the SuperGenius-only change surface.

The baseline artifacts D-26 hunts for are **FOUND and parseable**: the old-package app write-base `C:\Users\Fuu\AppData\Roaming\com.geniusventures\geniusfunding\genius_sdk\` holds both investigation logs — `sgnslog2.log` (1,132 KB, session 2: 2026-12-10 21:04-21:41) and `sgnslog2.old.log` (2,104 KB, session 1: 20:11-20:58). Re-running the investigation's measurement on them reproduces the documented pathology exactly: peer `bAWqvZ` dialed **86 times in session 2 (142/hour over the 0.6h window; 106 dials / 137/h in session 1) on a median 21s inter-dial gap** — the flat treadmill — while sibling dead peers escalated properly (8-10 dials each). The dial line itself is `[error][graphsync] cannot connect, peer=<6char>, msg='timed out' state=1` from the **vendored** layer (`thirdparty/ipfs-lite-cpp/.../peer_context.cpp:299`) — unchanged by the milestone — so the *same* dial-counting method works on both baseline and live logs. No archived fullnode journal was found on this machine; the hub journal stays contingency-only (D-29).

The measurement surface is richer on the live side: the new debug-level per-peer counter lines and the 60s WARN sync-health rollup (exact formats verified at file:line below), plus a `Registered new peer {base58} with key {N}` debug line that bridges the numeric `peer_key` of the counter lines to the 6-char identities in the vendored dial lines. Two mechanical traps dominate everything else: (1) the app **re-stages `log_config.json` from the bundled asset on every launch** (`genius_sdk.dart` `stageSdkNodeConfigs` — truncating write), so the session's level change must be made in the app's **source asset** followed by an app rebuild — editing the staged file in the data dir is futile; (2) the app's package rename (`ai.gnus`, commit `5a5816c`, 2026-12-15) post-dates the last built exe (2026-12-04), so **the app must be rebuilt anyway** — and running the stale pre-rename exe would both break the fresh-joiner property AND rotate/destroy the baseline logs (single-generation rotation, `GeniusNode.cpp:4546-4586`).

**Primary recommendation:** copy the two baseline logs into the phase evidence dir FIRST (before any app run), rebuild SuperGenius Release (INSTALL) + GeniusSDK_shared from `dev_prioritizeroute`, rebuild the GeniusFunding app from the renamed HEAD with the session `log_config.json` asset (`GraphsyncDAGSyncer: debug`, `CrdtDatastore: info`), stage the DLL beside the runner exe, and run the one-off analysis over both log generations with the line formats pinned in section 4.

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions (D-20..D-30)
- **D-20:** Windows desktop app is the live-validation platform — the operator runs the GeniusFunding app on Windows and owns the session; log capture is direct from the app's write-base directory (no adb/device hop, no WSL APK packaging this phase).
- **D-21:** Local build lane for the evidence binary — the agent builds SuperGenius + GeniusSDK from the local trees; the operator drops the DLL into GeniusFunding and runs it. No CI tag-build chain for this phase's evidence artifact; build provenance is the local build log captured as evidence.
- **D-22:** **Release DLL** — only Release (without `SGNS_PRINT_LOGS`) gives the `sgnslog2.log` file sink in the app's write-base dir. Log **levels** are operator-controlled via the app's `log_config.json`; the session's `log_config.json` must raise `GraphsyncDAGSyncer` to `debug` and `CrdtDatastore` to `info`-or-above; the operator owns setting them.
- **D-23:** Fresh-joiner state is inherent (package-name change) — the phase **verifies** fresh state (data dir empty at session start) rather than constructing it with a wipe recipe.
- **D-24:** Open-ended, operator-decided session duration; rate-based measurements normalized per-hour over the measured window; window boundaries derived from log timestamps.
- **D-25:** Evidence handoff by pointer — the operator points at the log directory; the agent stages trimmed evidence into the phase evidence dir (raw logs trimmed to relevant sections, per the D-13 pattern).
- **D-26:** Original investigation evidence is hunted and **copied into the phase evidence dir early** — before anything can overwrite it. If found and parseable, the same analysis runs on both baseline and live logs; otherwise the comparison is against the documented numbers (86 dials/hour at flat 15-40s cadence, 3,584 per-CID "No route" + 1,292 "No usable route candidates" per session vs ~6 visible job failures).
- **D-27:** One-off log analysis — the quantification runs during verification as a single pass; no parser script is committed. VERIFICATION presents the extracted numbers with their extraction method stated.
- **D-28:** Convergence is measured from the rollup + job accounting the milestone already built. Zero new instrumentation.
- **D-29:** Hub fullnode journal is contingency-only — captured solely if client-side evidence leaves an open question.
- **D-30:** Findings posture mirrors Phase 2's SC#1: milestone-caused findings fixed at cause within this phase; JOIN-01/02-family findings documented and dispositioned as out-of-scope, never engineered here.

### the agent's Discretion
- Exact quantitative acceptance thresholds ("ladder-shaped", "observably improved") — planner/verifier derives from roadmap criteria and actual log data.
- Local Windows Release build mechanics (build tree configuration, GeniusSDK link against the local SuperGenius tree) and build-log evidence.
- Where the original investigation logs are hunted and the trim policy when staging them.
- The exact `log_config.json` level set proposed to the operator — the operator applies it.

### Deferred Ideas (OUT OF SCOPE)
None — discussion stayed within phase scope. (JOIN-01/JOIN-02 are milestone-level out-of-scope per REQUIREMENTS.md, not phase deferrals.)
</user_constraints>

<phase_requirements>
## Phase Requirements

| ID | Description | Research Support |
|----|-------------|------------------|
| VAL-01 | An E2E multi-node test with deliberately undialable providers proves a fresh joiner converges through the reachable peer — head equality plus a bounded dial count to the dead peers. Live form: the real GeniusFunding app against the staging fleet as the fresh joiner (REQUIREMENTS.md traceability; ROADMAP Phase 3 note) | Sections 1-7: the build lane produces the new-code DLL (D-21); the app rebuild + package rename gives the fresh joiner (D-23 verified in §2); the staging fleet provides real dead peers + reachable hub (§6); the measurement surface (§4) quantifies dial cadence, attribution credit, and sync health from the live `sgnslog2.log` against the found baseline artifacts (§3) |
</phase_requirements>

## Architectural Responsibility Map

| Capability | Primary Tier | Secondary Tier | Rationale |
|------------|-------------|----------------|-----------|
| Build the new-code evidence binary | Agent (local build lane) | Operator (provenance acceptance) | D-21: agent builds, operator runs; the build log is the provenance artifact |
| Deliver the DLL into the app | Operator | Agent (staging instructions) | D-21 division of labor: "I can drop the dll into GeniusFunding and run it" |
| Apply the session log levels | Operator | Agent (proposes the exact JSON) | D-22: operator owns setting them; the mechanics (asset + rebuild) are in §5 |
| Run the live session, decide duration | Operator | — | D-20/D-24: operator owns the session |
| Preserve the baseline artifacts | Agent (copies into evidence dir EARLY) | Operator (confirms the source path) | D-26: copy before anything can overwrite |
| Quantify both log generations | Agent (one-off analysis at verification) | — | D-27: single pass, no committed parser |
| Hub journal (contingency) | Operator (fleet-side access) | Agent (formulates the question) | D-29: only if client-side evidence leaves an open question |
| Fix milestone-caused findings | Agent (at cause, in SuperGenius) | — | D-30: SuperGenius-only change surface; JOIN-family documented not engineered |

## Research Findings

### 1. Local Windows Release Build Lane (D-21/D-22)

**Build tree state (all VERIFIED by direct inspection, 2026-12-16):**

| Component | Path | State | Evidence |
|-----------|------|-------|----------|
| SuperGenius Release tree | `SuperGenius/build/Windows/Release` | Configured (VS 17 2022, `.sln`, full per-module `.vcxproj`s) — artifacts **STALE** | `CMakeCache.txt` (`CMAKE_GENERATOR:INTERNAL=Visual Studio 17 2022`); `SuperGenius/lib/*.lib` mtimes 2026-12-04 20:57-21:03 |
| GeniusSDK Release tree | `GeniusSDK/build/Windows/Release` | Configured — DLL **STALE** | `CMakeCache.txt` (`SUPERGENIUS_DIR:STRING=W:/gnus/GeniusNetwork/SuperGenius`); `src/Release/GeniusSDK_shared.dll` 63.3 MB, 2026-12-07 14:19 |
| Thirdparty Release statics | `thirdparty/build/Windows/Release` | **VALID — no rebuild needed** | ipfs-lite-cpp libs 2026-12-04 16:57; only CI-workflow commit `bfcec3f` since (git log) |
| SuperGenius branch | `dev_prioritizeroute` | HEAD `02afc635f` (2026-12-15, Phase-2 final) | `git log` — the Phase-1/2 code is 12-04..12-15, all post-dating the built libs |

SuperGenius tree is clean except ` M docs` (submodule pointer) and untracked `test-data/` — neither affects the build. GeniusSDK is on `develop` @ `421293d` (the unpushed Phase-2 CI-token commit; SDK source is untouched by this milestone).

**Link chain (how the SDK consumes SuperGenius):** `GeniusSDK/cmake/CommonBuildParameters.cmake:422-462` sets `SUPERGENIUS_BUILD_DIR = ${SUPERGENIUS_DIR}/build/${BUILD_PLATFORM_NAME}/${CMAKE_BUILD_TYPE}` and `SuperGenius_DIR = ${SUPERGENIUS_BUILD_DIR}/SuperGenius/lib/cmake/SuperGenius/`, then `find_package(SuperGenius CONFIG REQUIRED)`. The exported package exists at `SuperGenius/build/Windows/Release/SuperGenius/lib/cmake/SuperGenius/` with `sgns::genius_node` as a **STATIC IMPORTED** target (`SuperGeniusTargets.cmake:99-100`). The SDK's DLL target is `GeniusSDK_shared` — `add_library(GeniusSDK_shared SHARED ...)`, `OUTPUT_NAME GeniusSDK_shared`, `target_link_libraries(GeniusSDK_shared PUBLIC sgns::genius_node)` (`GeniusSDK/src/CMakeLists.txt:32-50`). On Windows the DLL statically embeds the SuperGenius libs + thirdparty statics — one self-contained 63-70 MB DLL, no SuperGenius DLL to ship.

**Produced artifact names/paths (VERIFIED on disk):**
- Build output: `GeniusSDK/build/Windows/Release/src/Release/GeniusSDK_shared.dll`
- Install output (identical copy): `GeniusSDK/build/Windows/Release/GeniusSDK/bin/GeniusSDK_shared.dll`
- The app loads it by **bare name** `GeniusSDK_shared.dll` (see §2) — Windows DLL search order makes the exe directory the natural drop point.

**Build commands (per `.planning/codebase/TESTING.md` conventions — build inside the existing tree, never scratch):**

```powershell
# 1. SuperGenius Release rebuild + export-package refresh (VS multi-config):
cmake --build W:\gnus\GeniusNetwork\SuperGenius\build\Windows\Release --config Release --target INSTALL
#    (INSTALL refreshes build/Windows/Release/SuperGenius/{include,lib,lib/cmake} — what find_package consumes)

# 2. GeniusSDK Release DLL:
cmake --build W:\gnus\GeniusNetwork\GeniusSDK\build\Windows\Release --config Release --target GeniusSDK_shared

# 3. Capture the build log as provenance (D-21) — e.g.:
cmake --build ... --config Release --target INSTALL 2>&1 | Tee-Object build-supergenius-release.log
```

No CMake reconfigure is needed (both caches already point at the right trees); if Phase-2's committed CMake/workflow files changed any inputs, the build reconfigures itself. `BUILD_TESTING` is ON in both trees but the targeted build (`--target INSTALL` / `--target GeniusSDK_shared`) skips test binaries.

**Realistic durations (ESTIMATE — anchored on observed mtimes, not a timed run):** the 2026-12-15 local Debug incremental compiled the changed crdt modules and linked three test binaries in ~3 minutes (objs 19:05:16-19:05:30; `crdt_test.exe` 19:05:40, `graphsync_dagsyncer_test.exe` 19:07:48, `globaldb_integration_test.exe` 19:08:00). The Release rebuild over ~30 commits of milestone changes recompiles the same surface plus every dependent module and relinks `genius_node` + the 63 MB DLL: estimate **20-45 min for SuperGenius Release + 5-15 min for the SDK DLL link**. Budget an hour wall-clock for the pair and let the build log carry the actual timings.

**ABI probe gate (free sanity check):** the app's `open()` probes `GeniusSDKGetNodeState`, `GeniusSDKGetTransactionManagerState`, `GeniusSDKRegisterChild` before binding (`genius_sdk.dart` `open()`). A stale DLL fails loudly at load — the same probe can be run before delivery: `objdump -p GeniusSDK_shared.dll | findstr /C:GeniusSDKRegisterChild /C:GeniusSDKInit` (the app repo's own STACK.md:47 idiom).

### 2. GeniusFunding App Integration

The app is a Flutter Windows desktop app at `W:\gnus\GeniusFunding\src\app` (repo branch `dev_sdkint`, HEAD `5a5816c` 2026-12-15 16:07). All app mechanics VERIFIED by direct read of `lib/processing/genius_sdk.dart`:

- **DLL load:** `sdkLibraryName = 'GeniusSDK_shared'` (:34); Windows branch does `DynamicLibrary.open('$sdkLibraryName.dll')` in `_openPlatformLibrary` — a bare name, so the Windows loader search order applies: **exe directory first**. The drop point is the runner dir: `W:\gnus\GeniusFunding\src\app\build\windows\x64\runner\Release\` (the investigation's DLL — 2026-11-19 20:53, develop-line — still sits beside the exe there).
- **Write-base dir:** `_defaultBasePath()` = `getApplicationSupportDirectory()` + `genius_sdk\` with trailing separator. On Windows `getApplicationSupportDirectory()` resolves to `%APPDATA%\<CompanyName>\<ProductName>` from the exe's version resource (`windows/runner/Runner.rc`).
- **Node start is automatic:** `main.dart:58` — `ProcessingSessionCubit(sdkFactory: GeniusSdkFfi.new)..start()` — `start()` calls `open()` + `initialize()` at app launch (no UI gate). `initialize()` requires the `GENIUS_DEV_CONFIG` dart-define (owner-issued, gitignored, **exists** at `W:\gnus\GeniusFunding\tool\genius_dev_config.json`, 163 bytes) — without it the app boots to an honest error state.
- **Config staging:** `stageSdkNodeConfigs(basePath)` copies the four bundled assets (`sgns_config.json`, `network_config.json`, `crdt_config.json`, `log_config.json`) into the base path **on every launch, unconditionally, truncating write** (the GeniusWallet "every-start rewrite" idiom). Consequence: **editing the staged `log_config.json` in the data dir is futile — it is overwritten from the bundled asset at each app start.** The session's level change must land in the app's source asset (`src/app/assets/log_config.json`) and flow through an app build. (The staged file at the old data dir hashes identical to the current source asset — the staging chain is verified end-to-end.)
- **Base path → node plumbing:** `GeniusSDKInit(base_path, dev_config)` → `config_from_file.BaseWritePath = base_path` (`GeniusSDK/src/GeniusSDK.cpp:135`) → `write_base_path_(dev_config.BaseWritePath)` (`SuperGenius/src/account/GeniusNode.cpp:322`). The trailing-separator base path is load-bearing and proven (the wallet ships the same shape; doubled separators normalize).
- **`GeniusSDKLoadLogConfig()`** exists in the SDK C ABI (`GeniusSDK.cpp:793-802`) and in the app's generated bindings (`genius_sdk.g.dart:725`) — a runtime log-level reload hook — but **the app never calls it** (grep: only the generated binding references it). Log levels apply once at node init; there is no mid-session lever from the app UI.

**Package rename (D-23 verification):** commit `5a5816c` "chore(app): rename application id to ai.gnus.geniusfunding" (2026-12-15 16:07) changed `Runner.rc` CompanyName `com.geniusventures` → `ai.gnus` (ProductName stays `geniusfunding`). Verified on disk:

| Identity | AppSupport data dir | State |
|----------|--------------------|-------|
| OLD (`com.geniusventures\geniusfunding`) | `C:\Users\Fuu\AppData\Roaming\com.geniusventures\geniusfunding\` | Holds the investigation evidence (§3); last touched 2026-12-10 |
| NEW (`ai.gnus\geniusfunding`) | `C:\Users\Fuu\AppData\Roaming\ai.gnus\geniusfunding\` | **Does not exist** — fresh by construction (verified 2026-12-16) |

On first run of the rebuilt app, the new dir is created (`_defaultBasePath()` creates recursively) and receives: the 4 staged configs, `secure_storage_id`, a fresh `SuperGNUSNode.Node.3.7.333Qm...` RocksDB dir, and empty `sgnslog.log`/`sgnslog2.log`. **Fresh-joiner is inherent and verifiable: check the dir is absent (or contains only that first-run set) before/after session start — no CRDT DBs, no routes, no accumulated stats.** Note: the node-identity component of the dir name (`QmaH5DP6...`) may repeat the old sessions' value if the dev config deterministically regenerates the same account — identity reuse does not impair fresh-joiner semantics (empty CRDT state, empty routing table, zero stats); document if observed.

**CRITICAL — the app must be REBUILT:** the built exe (`build/windows/x64/runner/Release/geniusfunding.exe`) is dated 2026-12-04 21:04 — **pre-rename**. Running the stale exe keeps the `com.geniusventures` identity: it writes to the OLD data dir (not a fresh joiner) AND its node start rotates the baseline logs (§7 pitfall 1 — the .old generation is destroyed). The app rebuild is therefore a hard prerequisite for both SC fresh-state and baseline preservation, and it is needed anyway to carry the session `log_config.json` asset. Build/run from `src/app`:

```powershell
# from W:\gnus\GeniusFunding\src\app  (DEV_JSON read without PS string round-trip):
$dev = [IO.File]::ReadAllText('W:\gnus\GeniusFunding\tool\genius_dev_config.json')
flutter build windows --release --dart-define="GENIUS_DEV_CONFIG=$dev"
# then run the built exe directly, or: flutter run -d windows --release --dart-define="GENIUS_DEV_CONFIG=$dev"
```

Flutter 3.41.9 is installed and was used for the prior builds. The app's own repo docs confirm the run idiom (`flutter run -d windows` + `--dart-define=GENIUS_DEV_CONFIG=...`; the app repo's `wsl_build_apk_debug.sh` shows the dart-define shape for the Android leg).

### 3. Baseline Artifact Hunt (D-26) — FOUND

**Primary artifacts (VERIFIED on disk 2026-12-16 — copy into phase evidence dir EARLY, before any app run):**

| Artifact | Path (under `C:\Users\Fuu\AppData\Roaming\`) | Size | mtime | Content |
|----------|----|------|-------|---------|
| Investigation log, session 2 | `com.geniusventures\geniusfunding\genius_sdk\sgnslog2.log` | 1,132 KB | 2026-12-10 21:41 | 2026-12-10 21:04:54-21:41:45, 10,128 lines |
| Investigation log, session 1 | `com.geniusventures\geniusfunding\genius_sdk\sgnslog2.old.log` | 2,104 KB | 2026-12-10 20:58 | 2026-12-10 20:11-20:58, 18,189 lines |
| Investigation node DB | `com.geniusventures\geniusfunding\genius_sdk\SuperGNUSNode.Node.3.7.333QmaH5DP...` | dir | 2026-12-10 21:34 | staging-net (333) node dir from the sessions |
| Pre-fix data-dir shape | `com.geniusventures\geniusfunding\genius_sdkSuperGNUSNode.Node.3.7.144QmaH5DP...` | dir | 2026-12-09 16:01 | the old concatenated base-path form, net_id 144 (pre G-02-2) |
| Wallet-era logs (NOT the investigation) | `C:\Users\Fuu\Documents\sgnslog2.log` (7 KB, 2026-07-10), `sgnslog2.old.log` (7 KB), `sgnslog2lost.old.log` (1,080 KB, 2026-05-05) | — | — | GeniusWallet's Documents-based write base; too old — the investigation client is the GeniusFunding app (the 03-CONTEXT "old-package documents dir" guess is corrected by this finding: the app's write base is AppSupport, not Documents) |

The two app logs are the "two sessions" the workstream documents (REQUIREMENTS.md; ~1,700 pubsub requests across two sessions). No archived **fullnode journal** was found anywhere under `.planning/`, the repo root, or the old data dir (searched 2026-12-16) — the hub journal remains operator-side contingency per D-29.

**Measured baseline (re-derived 2026-12-16 from the found artifacts — the D-26 strongest-form comparison):**

| Metric | Session 1 (`sgnslog2.old.log`, 20:11-20:58, 0.77h) | Session 2 (`sgnslog2.log`, 21:04-21:41, 0.60h) |
|--------|------|------|
| `No route for the requested CID` lines / distinct CIDs | 5,958 / 5,944 | 4,086 / 4,079 |
| `No usable route candidates left for CID` lines / distinct | 4,570 / 4,015 | 1,003 / 987 |
| Dials to `bAWqvZ` (the miscredited dead peer) | 106 (137/h) | **86 (142/h)** |
| `bAWqvZ` median inter-dial gap | 21 s | 21 s |
| Dials to siblings `QojaZa` / `T6TXd2` / `pT1EUJ` | 8 / 8 / 10 | 9 / 8 / 7 |
| Visible job-failure lines (budget-exceeded family) | ~12 | ~12 (6+3+2+1 deduped shapes) |

The documented fallback numbers (86 dials/hour; 3,584 distinct-CID no-route; 1,292 no-usable; ~6 visible job failures) sit in the same family as the measured session-2 figures (the investigation's exact windows evidently differed; only ONE `.old` generation survives rotation, so any 12-09 sessions are already gone). The planner should treat **the found artifacts' measured numbers as the primary baseline** and the documented numbers as the reference fallback — both are quoted in the phase dir via this table.

**Where the baseline numbers came from (line-format ground truth):** the client logs contain **zero** dial-event lines from the SuperGenius logger (`grep -i dial` = 0 in both) — the dial cadence is measured from the **vendored graphsync logger's** per-dial error line `[error][graphsync] cannot connect, peer=bAWqvZ, msg='timed out' state=1` (format at `thirdparty/ipfs-lite-cpp/ipfs_lite/ipfs/graphsync/impl/network/peer_context.cpp:299`, logging the peer's short string `str` on every failed dial). Because the milestone changes nothing in thirdparty, **this line appears identically in the live session's log** — the baseline-vs-live dial comparison is genuinely apples-to-apples (see §4).

### 4. Measurement Surface — Log-Line Ground Truth (both sides)

**Timestamp pattern (both baseline and live):** `[%Y-%m-%d %H:%M:%S][%l][%n] %v` — `SuperGenius/src/base/logger.cpp:9` `setGlobalPattern`. It is applied unconditionally by the public `createLogger(tag, basepath)` wrapper (`logger.cpp:58-72`) — the fractional-seconds debug pattern (:12) is never selected in this path. WARN renders as `warning` in `%l` (observed in baseline `[warning][GossipPubSub]` lines). One-second timestamp resolution: inter-dial gaps below 1s quantize; the ladder rungs being measured are 10s→30min, far above it.

**NEW-code lines the live analysis parses (all VERIFIED in `SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp` on `dev_prioritizeroute`):**

| Line (format string, level, logger) | Source site | Fires when |
|---|---|---|
| `Peer stats: dial attempt (peer_key {}, dial_attempts {})` — debug, GraphsyncDAGSyncer | :1533-1541 (`RecordPeerDialAttempt`) | once per route-candidate dial attempt in the getNode loop (:473) |
| `Peer stats: block served (peer_key {}, blocks_served {})` — debug | :1543-1553 (`RecordPeerServed`) | on attributed block delivery (:590/:605 io-thread, :1011 loop-side) — **the SC#1 credit evidence** |
| `Peer stats: dial failure (peer_key {}, dial_failures {})` — debug | :1555-1565 | connection-class failures (RS_CANNOT_CONNECT family) |
| `Skip reason: no route entry existed (no_route {})` — debug | :1567-1571 | per no-route fetch short-circuit |
| `Skip reason: candidate skipped by connection blacklist (skipped_blacklist {})` — debug | :1577-1581 | blacklisted candidate skipped |
| `Skip reason: candidate skipped by CID-failure suppression (...)`, `... in-flight blocked ...`, `... budget exhausted ...` — debug | :1583-1607 | the other skip classes |
| `Registered new peer {} with key {}` — debug | :167 (`RegisterPeer`) | **the peer_key↔PeerId bridge** — full base58 identity with the numeric registry key |
| `Fetch for CID {} failed: no route entry existed (nobody advertised it)` — error | :364 | job-level no-route terminal (OBS-02, `Error::ROUTE_NOT_FOUND`) |
| `All route candidates exhausted for CID {} (every candidate was skipped or failed)` — error | :748 | all-peers-exhausted terminal (OBS-02, `Error::ALL_ROUTES_EXHAUSTED`) |
| `No route for the requested CID  {}` — error (two spaces after CID) | :1403/:1413 (`GetRoute`/`GetRouteKeys`) | **unchanged from old code — the apples-to-apples no-route counter** |
| `Fetch for CID {} exceeded the total {}s budget (last peer {}) - giving up, root retry will reschedule` — error | :698 | budget terminal |
| `Fetch for CID {} abandoned: total budget of {}s exhausted across route peers` — error | :417 | budget terminal (pre-loop) |

**NEW sync-health rollup (VERIFIED, `SuperGenius/src/crdt/impl/crdt_datastore.cpp:110-158`, logger tag `CrdtDatastore` at `crdt_datastore.hpp:722`, level WARN, cadence `kSyncHealthRollupInterval = 60` s at `crdt_datastore.hpp:815`):**

```
CRDT sync health rollup #N: jobs pending={} completed={} failed={} retrying={} given_up={} (given_up_total={}) | skip counters: no_route={} skipped_blacklist={} skipped_cid_suppression={} budget_exhausted={} in_flight_blocked={} | failure_records={} | peer stats entries={}
```

Renders as `[timestamp][warning][CrdtDatastore] CRDT sync health rollup #1: ...` — one per 60 s of live time (the SC#3/SC#4 accounting surface; `rollup_count` also readable via `GetSyncHealth()`).

**OLD-code (baseline) lines — what the investigation counted (all observed verbatim in the found logs):**
- `[error][GraphsyncDAGSyncer] No route for the requested CID  <CID>` — 4,086/5,958 per session (format string unchanged in new code at :1403/:1413 — same counter both sides).
- `[error][GraphsyncDAGSyncer] No usable route candidates left for CID <CID>` — 1,003/4,570 — **REPLACED in the new code** by the `All route candidates exhausted...` line; the live analysis greps the new string, the baseline analysis greps the old one.
- `[error][graphsync] cannot connect, peer=<6char>, msg='timed out' state=1` — the per-dial line (vendored, unchanged — see §3).
- `[info][GossipPubSub] Connected to: 633txx at /ip4/208.113.209.106/tcp/41273` + `Current connections: N` — the periodic (30 s) connection status block (GossipPubSub logger at `info` in the shipped config) — useful as a session-liveness metronome and hub-identity anchor.
- `[info][SuperGeniusNode] log_config override: <logger> -> <level>` — one per logger at startup: the in-log proof of which session config was active (the live session's evidence will show `GraphsyncDAGSyncer -> debug`).

**The peer-identity bridge (SC#1/SC#2 analysis method):** the new counter lines key peers by the **numeric registry index** (`using PeerKey = size_t`, `graphsync_dagsyncer.hpp:50`), while the vendored dial line uses a 6-char base58 prefix. Three anchors close the gap in the live log alone: (1) `Registered new peer <base58> with key <N>` gives the full mapping at debug level; (2) the full base58's 6-char prefix matches the vendored `cannot connect, peer=` identities; (3) temporal pairing — a `Peer stats: dial attempt (peer_key N)` is immediately followed by the vendored `cannot connect, peer=<6char>` for the same dial. The live analysis therefore proves: which numeric peer accumulated `blocks_served` (the hub — SC#1), which numeric peer only accumulated `dial_attempts`/`dial_failures` with zero serve credit (the dead peers — no fabricated credit), and the per-peer inter-dial-gap sequence (the ladder — SC#2).

**Log-format stability vs tests (focus 7, VERIFIED):** no test asserts any log-line string — greps for `Peer stats:`, `Skip reason:`, `CRDT sync health rollup` across `SuperGenius/test/src/{graphsync,crdt}/*.cpp` return nothing; the sync-health tests assert `rollup_count`/`SyncHealth` fields via the API (`crdt_datastore_sync_health_test.cpp:446-482`) and D-16 explicitly kept log-parsing assertions out of measurement validation. Nothing couples the executable's log formats to test expectations; the one-off analysis is free to parse them.

### 5. Session Log-Level Configuration

**Mechanics (all VERIFIED):**
- `LoadLogConfig` (`GeniusNode.cpp:681-737`) reads `write_base_path_ + "/log_config.json"` at node init, sets per-logger levels and `flush_on(level)` ONLY (never sinks), logging `log_config override: {} -> {}` at info per entry.
- Sink selection is compile-time: the `sgnslog2.log` file sink exists only when neither `SGNS_DEBUGLOGS` nor `SGNS_CONSOLE_LOG_TESTS` is defined (`GeniusNode.cpp:1691-1696`); `SGNS_DEBUGLOGS` is defined for all non-Release builds and for Release-with-`SGNS_PRINT_LOGS` (`SuperGenius/build/CommonBuildParameters.cmake:24-28`). A plain **Release** DLL build gets the file sink — D-22's premise holds.
- Release defaults already configure `GraphsyncDAGSyncer` and `CrdtDatastore` at `debug` (`GeniusNode.cpp` Release `#else` branch, `ConfigureLogger(..., spdlog::level::debug)`) — the shipped JSON's `"err"` values are the only gate.
- The shipped `W:/gnus/GeniusFunding/src/app/assets/log_config.json` sets `GraphsyncDAGSyncer: "err"` and `CrdtDatastore: "err"` (plus `SuperGeniusNode: "info"`, `GossipPubSub: "info"`, `Blockchain: "info"`, everything else `"err"`) — this exact file is what gated the investigation sessions (staged copy hashes identical).
- The app **re-stages the asset into the data dir on every launch** (§2) — the operator cannot drop a modified file into the data dir and expect it to survive the next start. The session config lands as: edit `src/app/assets/log_config.json` → app rebuild → every launch re-stages it. (The operator's "I can inform logs with the json config" works — the editable copy is the source asset, not the staged file.)

**Proposed session `log_config.json` diff (the agent's proposal per D-22; the operator applies):**

```json
"GraphsyncDAGSyncer": "debug",   // was "err" — dial/serve/skip counter lines, Registered-new-peer bridge
"CrdtDatastore": "info",         // was "err" — the WARN rollup passes at info/warn; "err" filters WARN out
```

Keep everything else as shipped (in particular `graphsync: "err"` — the `cannot connect` dial lines are error-level and pass the `"err"` gate unchanged; `GossipPubSub: "info"` and `SuperGeniusNode: "info"` keep the status metronome and startup/shutdown markers). Level semantics: setting a logger to `X` passes messages at `X` or more severe — `"err"` filters out WARN; `"debug"` passes debug-and-above.

**Flush behavior:** `LoadLogConfig` sets `flush_on(level)` per logger — at `debug`, every debug message flushes the file (crash-safe, higher I/O); the vendored `graphsync` at `err` flushes on error lines. Evidence loss on a hard crash is bounded to sub-level messages per logger.

### 6. Staging Fleet Expectations

Verified from the app's bundled configs and the baseline logs:

- **Bootstrap hub:** `/dns4/sg-fullnode-1s.gnus.ai/tcp/41273/ipfs/12D3KooWMvXKGwt2mDcgusWrjALbLMwfYCgTvWJxMSmwLi633txx` (`assets/network_config.json`) — observed resolving to `/ip4/208.113.209.106/tcp/41273`, logged as `Connected to: 633txx` (the hub's 6-char key; also the `633txx` dial peer of the one transient connect in session 1). The app's GossipPubSub status block printed `Current connections: 1` for the whole session — the hub is the only live connection.
- **Net identity:** `sgns_config.json` — net_id 333 (staging), 4 trusted peers, bootstrapper node, node_type Full; the node dir naming `SuperGNUSNode.Node.3.7.333QmaH5DP...` confirms the 3.7/333 staging identity.
- **Dead peers:** the sessions dialed four never-reachable peers — `bAWqvZ` (the miscredited one), `QojaZa`, `T6TXd2`, `pT1EUJ` — matching the four firewalled staging ports (41729/42181/42795/43118) in REQUIREMENTS.md's out-of-scope table. Their addresses are not logged client-side (announcements carry them into the routing table, not into the log at these levels).
- **How dead peers enter route lists:** GossipPubSub broadcast → `PubSubBroadcasterExt::OnMessage` decodes the BroadcastMessage, filters blacklisted announcers, then `AddMultiCIDInfo` → `dagSyncer_->AddRoute(cid, peer_id, addr_vector)` (`pubsub_broadcaster_ext.cpp:128-281`, `:625-641`) — announcement-driven route population; the 60 s rebroadcast re-adds them (the recovery analog, per REQUIREMENTS out-of-scope note). The hub relays what the (firewalled) announcers published.
- **App's own listen address:** port_seed 43501 → observed listening at `/ip4/192.168.46.124/tcp/43702` with UPnP-advertised external `/ip4/174.105.208.201/tcp/43702`.
- **Expected live-session shape (the pathology environment):** the app connects to the hub; announcements seed route lists containing the dead peers; fetches fail over; with the new code the dead peers escalate the never-connected ladder (10 s→30 min cap) while the hub earns serve credit. JOIN-01/JOIN-02 remain the known convergence ceilings (out of scope) — the criterion is the quantified improvement, not full READY.

### 7. Session Protocol (consolidated runbook — the plan's backbone)

1. **(Agent, EARLY — before any app run)** Copy baseline artifacts into `.../03-live-validation/evidence/`: both `sgnslog2.log` + `sgnslog2.old.log` (and optionally a listing of the old data dir). Trim policy (D-25/D-13 pattern): keep the two logs whole (1-2 MB each — already "relevant sections"), capture a directory manifest for the rest. [VERIFIED paths in §3]
2. **(Agent)** Rebuild SuperGenius Release + INSTALL, then GeniusSDK_shared Release, capturing build logs as provenance (§1 commands). Record `git rev-parse HEAD` of both trees and the thirdparty pin in the evidence dir.
3. **(Operator, with agent's proposal)** Edit `src/app/assets/log_config.json` (two level changes, §5) and rebuild the app from the renamed HEAD with the `GENIUS_DEV_CONFIG` dart-define (§2 commands). The rebuild is mandatory regardless — the built exe predates the package rename.
4. **(Operator)** Drop the fresh `GeniusSDK_shared.dll` beside the runner exe (`build/windows/x64/runner/Release/`). Optional pre-flight: the ABI probe (§1) and one cold start that lands on `ai.gnus\geniusfunding\genius_sdk\` — verify the fresh-dir contents (D-23: only the staged configs + fresh node dir; no prior CRDT state).
5. **(Operator)** Run the open-ended session; stop when satisfied (D-24). If the session spans multiple app restarts, copy the log dir after each stop — rotation holds only ONE previous generation (§7 pitfall 1).
6. **(Operator)** Point at the log dir (D-25). **(Agent)** Stage trimmed evidence, run the one-off analysis over both generations (D-27), present quantified deltas vs the §3 baseline table with the extraction method stated.

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Dial/serve/no-route measurement | A committed parser/log-analysis tool | One-off PowerShell/select-string pass at verification (D-27) | The decision locks this: no committed parser; the line formats are pinned in §4 and the baseline numbers already reproduced with plain `Select-String` + timestamp arithmetic |
| Log-level control mid-session | App-code calls to `GeniusSDKLoadLogConfig` or a new UI lever | The `log_config.json` source-asset edit + app rebuild (§5) | Zero app-code changes this phase; the load path is init-time and the asset re-staging makes the source edit the single control point |
| Fresh-joiner state | A wipe recipe / data-dir migration | The inherent package-rename fresh dir (D-23, §2 verified) | The new `ai.gnus` dir does not exist; first run creates it empty — verification, not construction |
| Baseline comparison numbers | Re-deriving the 86/hour, 3,584, 1,292 figures from scratch | The found artifacts + §3 measured table | The artifacts are located and parseable; the documented numbers remain the fallback |
| DLL delivery tooling | A new staging script | Manual copy beside the exe (the investigation's own procedure; the app repo's macOS `stage_sdk_artifacts.cmake` is the precedent for scripted staging if wanted later) | Windows leg is one file copy; YAGNI |

**Key insight:** every hard part of this phase is already built — the counters (Phase 1), their ground-truth validation (Phase 2), the write-base/sink mechanics, the fresh-dir rename, and the baseline artifacts. The phase's engineering content is sequencing (copy baseline first; rebuild app before any run) and the one-off analysis.

## Common Pitfalls

### Pitfall 1: Single-generation log rotation destroys evidence
**What goes wrong:** `GeniusNode::RotateLogFiles` (`GeniusNode.cpp:4546-4586`, called at :330 before logger init on EVERY node start) renames `sgnslog2.log` → `sgnslog2.old.log`, deleting any existing `.old` first. Only ONE previous session survives; a second restart loses the first.
**Why it happens:** the rotation is start-of-run, one generation, no size cap.
**How to avoid:** copy the baseline logs into the phase evidence dir before ANY app run (D-26, step 1 of §7); after a multi-restart live session, copy the log dir after every stop. Also: never hold the log file open (editor/tail) across an app restart — the delete/rename fails on a Windows open handle (rotation catches filesystem_error and continues, silently leaving both generations behind — treat a missing rotation as a red flag).
**Warning signs:** `sgnslog2.log` mtime older than session start; two runs claimed but only one log generation present.

### Pitfall 2: The stale exe breaks BOTH fresh-state and baseline
**What goes wrong:** running the pre-rename exe (2026-12-04, `com.geniusventures` identity) writes to the OLD data dir — rotating the baseline logs (pitfall 1) and running as a NON-fresh joiner (existing CRDT DBs and stats).
**How to avoid:** rebuild the app from the renamed HEAD before the session (mandatory anyway for the log-config asset, §2). Verify the run landed on `ai.gnus\geniusfunding\genius_sdk\` (the startup `log_config override:` lines inside `sgnslog2.log` prove the right dir was live).
**Warning signs:** session data appearing under `com.geniusventures`.

### Pitfall 3: Editing the staged log_config.json does nothing
**What goes wrong:** the operator's intuition ("I can inform logs with the json config") meets the every-launch asset re-staging (`stageSdkNodeConfigs`, truncating write) — an in-place edit of the data-dir file is overwritten at the next start.
**How to avoid:** the editable copy is the SOURCE asset `W:\gnus\GeniusFunding\src\app\assets\log_config.json`; edit + rebuild (§5). Confirm the applied levels from the in-log `log_config override: GraphsyncDAGSyncer -> debug` lines.
**Warning signs:** the live `sgnslog2.log` shows no `Peer stats:` lines.

### Pitfall 4: Debug-level volume over an open-ended session
**What goes wrong:** `GraphsyncDAGSyncer` at debug emits per-event lines beyond the counters — `Return node for CID {} instance={}` on every cache-hit getNode, `Skipping blacklisted peer...`, 30 s IN_PROGRESS updates per in-flight request, plus per-line flushes (`flush_on(debug)`). The baseline's 10K lines/36 min at err could scale to tens of MB/hour; a many-hour session produces very large files.
**How to avoid:** accept it (disk has room; trim at staging per D-25) — the level set is load-bearing for the counters. Derive rate metrics per-hour over timestamp-bounded windows (D-24), so file size never enters the math. If volume ever becomes a problem, `CrdtDatastore` can go to `warn` instead of `info` (the rollup still passes) — but `GraphsyncDAGSyncer` must stay at `debug`.
**Warning signs:** multi-GB `sgnslog2.log`.

### Pitfall 5: "Cannot connect" is the vendored logger — don't gate it off
**What goes wrong:** the SC#2 dial-cadence method depends on `[error][graphsync] cannot connect, peer=...` — if someone "quiets" the `graphsync` logger below err (it ships at `"err"`, which already passes), the per-dial evidence vanishes while the counter lines remain.
**How to avoid:** leave `graphsync: "err"` exactly as shipped; the dial lines and the counter lines are complementary evidence (counter = attempts, vendored line = failures with identity).
**Warning signs:** dial-attempt counters climbing with zero `cannot connect` lines.

### Pitfall 6: Mistaking session 1's numbers for session 2's (or either for the documented fallback)
**What goes wrong:** three baselines exist — measured session 1 (106 dials/5,958 no-route), measured session 2 (86 dials/4,086), documented fallback (86/hour, 3,584, 1,292, ~6) — and mixing them muddies the SC#4 delta.
**How to avoid:** the analysis states which baseline each delta uses; recommend session 2 (`sgnslog2.log`, the 86-dial session the documented number came from) as the primary comparator, session 1 as the consistency check, documented numbers as fallback only (§3 table).

### Pitfall 7: Attribution ambiguity from unsolicited/relayed blocks (analysis-side)
**What goes wrong:** SC#1 asks for "correct credit" — but unsolicited blocks are stored WITHOUT credit by design (VEND-02), and the hub may serve blocks whose armed attribution belongs to the hub itself — a naive "served blocks must equal fetched CIDs" check produces false negatives.
**How to avoid:** the SC#1 assertions are the directional ones the counters support: the dead peers' `blocks_served`/`dial_failures` split (zero serve credit, escalating dial failures) vs the hub's serve credit (nonzero, growing); the dead peers never appear as the arming peer of serve-credit lines. Match the Phase-2 D-16 ground-truth semantics — counters, not log-derived invariants the code doesn't promise.

### Pitfall 8: The 12-04 thirdparty tree moved forward in git
**What goes wrong:** assuming the built statics match the current thirdparty HEAD (`bfcec3f`, 2026-12-15) — the statics predate it. If any non-workflow commit had landed since 12-04, linking would be against stale statics.
**How to avoid:** already verified safe — the only commit since the build is the CI-token workflow change (`git log --since=2026-12-04` = `bfcec3f` only). Record this check's output in the evidence dir at build time (one command, closes the question for the verifier).

## Runtime State Inventory

> Not a rename/refactor phase for THIS repo, but the phase lives on runtime state; captured here per the checklist.

| Category | Items Found | Action Required |
|----------|-------------|------------------|
| Stored data | Old-package app data dir `com.geniusventures\geniusfunding\genius_sdk\` (both investigation logs, node DBs); wallet-era `Documents\sgnslog*.log` family | Copy investigation logs into phase evidence EARLY (D-26); leave wallet-era files untouched |
| Live service config | The staging fleet (operator-side; out of scope) — log_config applied ops-side | None (out-of-scope table) |
| OS-registered state | None relevant (no services/tasks/scheduled items for the app found) | None |
| Secrets/env vars | `GENIUS_DEV_CONFIG` at `W:\gnus\GeniusFunding\tool\genius_dev_config.json` (gitignored, 163 bytes) — must be passed as a dart-define at app build | Never copy its contents into the phase evidence dir; reference by path only |
| Build artifacts | `GeniusSDK_shared.dll` in the app runner dir (2026-11-19, develop-line — the investigation binary); stale SuperGenius/GeniusSDK Release trees | Replace the runner-dir DLL with the fresh build; rebuild Release trees (§1) |

## State of the Art

Not applicable — no external technology adoption this phase; the "state" is the milestone's own Phase-1/2 deliverable surface, verified current on `dev_prioritizeroute` @ `02afc635f`.

## Code Examples

### One-off dial-cadence analysis (the SC#2 method — reproduced on baseline 2026-12-16)

```powershell
# Per-peer dial counts, rate, and inter-dial gaps from a session log:
$lines = Select-String -Path <log> -Pattern 'cannot connect, peer=(\w+)' |
  ForEach-Object { [pscustomobject]@{
    t = [datetime]::ParseExact($_.Line.Substring(1,19),'yyyy-MM-dd HH:mm:ss',$null)
    peer = $_.Matches[0].Groups[1].Value } }
$lines | Group-Object peer | ForEach-Object {
  $g = $_.Group | Sort-Object t
  $gaps = for ($i=1; $i -lt $g.Count; $i++) { ($g[$i].t - $g[$i-1].t).TotalSeconds }
  [pscustomobject]@{ peer=$_.Name; dials=$_.Count
    rate = [math]::Round($_.Count / ($g[-1].t - $g[0].t).TotalHours, 1)
    median_gap_s = ($gaps | Sort-Object)[[int][Math]::Floor($gaps.Count/2)] } }
# Baseline result (session 2): bAWqvZ 86 dials / 142 per-hour / 21 s median gap.
# Ladder acceptance shape: gaps for the dead peer escalate monotonically toward
# the 30-min cap (10s -> ... -> 1800s), dials/hour collapses vs baseline.
```

### Attribution-credit extraction (the SC#1 method, live logs only)

```powershell
# 1. Build the numeric-key -> identity map:
Select-String -Path <live-log> -Pattern 'Registered new peer (\S+) with key (\d+)'
# 2. Serve credit per numeric peer (dead peers must show 0):
Select-String -Path <live-log> -Pattern 'Peer stats: block served \(peer_key (\d+), blocks_served (\d+)\)'
# 3. Dial attempts/failures per numeric peer (dead peers: attempts grow, failures grow, served 0):
Select-String -Path <live-log> -Pattern 'Peer stats: dial (attempt|failure) \(peer_key (\d+), \w+ (\d+)\)'
# 4. Cross-check identities against the vendored dial-failure lines (6-char prefix of the base58 from step 1):
Select-String -Path <live-log> -Pattern 'cannot connect, peer=(\w+)'
```

### Sync-health rollup extraction (the SC#3/SC#4 method, live logs)

```powershell
# One rollup per 60 s; last line of the session gives the terminal accounting:
Select-String -Path <live-log> -Pattern 'CRDT sync health rollup #(\d+): jobs pending=(\d+) completed=(\d+) failed=(\d+) retrying=(\d+) given_up=(\d+)'
# Job-level no-route vs all-exhausted split (new OBS-02 lines):
(Select-String -Path <live-log> -Pattern 'no route entry existed \(nobody advertised it\)').Count
(Select-String -Path <live-log> -Pattern 'All route candidates exhausted for CID').Count
# Apples-to-apples no-route volume vs baseline (line format unchanged):
(Select-String -Path <live-log> -Pattern 'No route for the requested CID  ').Count   # two spaces
```

### Session window boundaries (D-24)

```powershell
# Window = first/last log timestamps; session markers:
Select-String -Path <live-log> -Pattern 'GeniusNode shutdown start'          # operator stop
Select-String -Path <live-log> -Pattern 'log_config override'                # node init (session start)
```

## Assumptions Log

| # | Claim | Section | Risk if Wrong |
|---|-------|---------|---------------|
| A1 | Build durations: SuperGenius Release incremental ~20-45 min, SDK DLL ~5-15 min (anchored on Debug-incremental and 12-04 Release mtimes — no timed Release run performed) | §1 | Scheduling only; the build log records the real figure |
| A2 | The dead peers in the live session will again be `bAWqvZ`/`QojaZa`/`T6TXd2`/`pT1EUJ`-family identities (fleet unchanged) — identity-to-port mapping is NOT client-visible | §6 | None — the analysis is identity-agnostic; the ladder assertion is per-never-connected-peer |
| A3 | The bootstrap DNS still resolves to a reachable hub at session time (observed `208.113.209.106:41273` on 2026-12-10; DNS may differ) | §6 | Session can't start — operator-side contingency, out of scope |
| A4 | The rebuilt app's first run regenerates a node identity possibly equal to the old sessions (deterministic dev config) — assessed as harmless to fresh-joiner semantics | §2 | None for the SCs; documented if observed |
| A5 | Hub journal remains available operator-side if needed (D-29 contingency) — not verified from this machine | §3 | Contingency leg unavailable; client-side evidence must stand alone (it did for the investigation) |
| A6 | `flutter build windows --release` from the renamed HEAD produces a working exe with the `ai.gnus` identity (version-resource → path_provider mapping inferred from the observed old-identity dir and the rename diff) | §2 | Fresh-dir property fails visibly at first run (data lands under `com.geniusventures`) — detected by the D-23 verification step, not silently |

## Open Questions (RESOLVED)

1. **Exact ladder acceptance thresholds** — RESOLVED: delivered as 03-02-PLAN's flagged assumptions (A-SC2-RATE/GAP/SHAPE, A-SC3-VISIBILITY, A-SC4-DELTA, A-EDGE-BOUNDARY, A-EDGE-PRECISION) with derived numeric bars (≤30 dials/h, ≥60 s median gap, ≥5x quarter-to-quarter escalation, rollup-cadence and order-of-magnitude visibility bars). The session-length guidance (target ≥2 h) is carried in 03-01's operator checkpoint. — what numeric shape "ladder-shaped" must show (monotone-escalating gaps toward the 30-min cap; a dials/hour bound vs 86/hour) and the SC#3/SC#4 delta. Planner's discretion per CONTEXT; the roadmap text and the §3 table are the inputs. Discussion-log guidance observed: 1-2 h sessions give dozens of rollups and early rungs; 4-6 h lets the ladder settle toward multi-minute rungs — recommend the operator target ≥2 h unless they want deep-ladder evidence.
2. **Whether the asset `log_config.json` edit is committed to the app repo or applied as an uncommitted working-tree edit** — RESOLVED: operator-applied per 03-01 Task 3 ("OQ2 resolved: operator-applied"); the phase records the exact JSON used as evidence either way. — the app repo is the operator's; a committed change affects every later run. (SuperGenius-only change surface is not violated either way — this is app-side config, not milestone code.)
3. **Trim policy for the live logs** (D-25) — RESOLVED: whole-generation staging per 03-01 Task 3 (the OQ3 recommendation adopted verbatim: keep both generations whole if ≤ a few MB; trim to the sync-relevant window only if unwieldy; always keep the rollup lines and the full dial/counter line sets).

## Environment Availability

| Dependency | Required By | Available | Version | Fallback |
|------------|------------|-----------|---------|----------|
| CMake + VS 17 2022 toolchain | Release rebuilds | ✓ | VS 2022 (CMakeCache generator string) | — |
| Thirdparty Release statics | SuperGenius/SDK link | ✓ | built 2026-12-04; git-clean since (§1) | rebuild thirdparty (explicitly out of scope this milestone) |
| Flutter SDK | app rebuild | ✓ | 3.41.9 (channel user-branch) | — |
| `GENIUS_DEV_CONFIG` | app node init | ✓ | `tool/genius_dev_config.json` (163 bytes, gitignored) | operator reissues |
| Staging fleet (hub reachable) | live session | ✓ (as of 2026-12-10 evidence) | net 333 | operator-side; out of scope |
| Old-package data dir (baseline) | D-26 copy | ✓ | `com.geniusventures\geniusfunding\genius_sdk\` | documented numbers fallback |
| `gh` CLI (read-only) | none this phase (D-21: no CI lane) | not exercised | — | — |
| Disk headroom | debug-level log volume | ✓ (unmeasured but ample) | — | trim at staging |

**Missing dependencies with no fallback:** none identified.

## Security Domain

`security_enforcement: true`, ASVS level 1, block on high — assessed for this phase's actual surface (no new code paths in SuperGenius; no network-facing changes):

| ASVS Category | Applies | Standard Control |
|---------------|---------|-----------------|
| V2 Authentication | no | — (node identity unchanged; staging trust fields via sgns_config.json) |
| V3 Session Management | no | — |
| V4 Access Control | no | — |
| V5 Input Validation | no | (no new input surfaces; the one-off analysis reads files with read-only tooling) |
| V6 Cryptography | no | — (no crypto changes) |
| V8/V9 Data protection (adjacent) | yes (evidence hygiene) | The `GENIUS_DEV_CONFIG` contents must never enter the phase evidence dir (reference by path only); logs may contain peer IDs/addresses — staging-network data, non-sensitive; no secrets observed in the baseline log line shapes |

**Threat patterns:** none new. The phase's only handling rule: evidence staging must not exfiltrate the gitignored dev config, and baseline artifacts are copied with read-only intent (no modification of the source dir — the operator's live-app state stays intact).

## Package Legitimacy Audit

No external packages are installed this phase (no npm/pypi/crates/pub additions; the app's dependency lock is untouched — its pubspec carries an explicit no-ad-hoc-dependencies rule). Not applicable.

## Sources

### Primary (HIGH confidence — direct reads/measurements this session, 2026-12-16)
- Build trees: `SuperGenius/build/Windows/Release/{CMakeCache.txt,SuperGenius/lib/*,install_manifest.txt}`; `GeniusSDK/build/Windows/Release/{CMakeCache.txt,src/Release/GeniusSDK_shared.dll,GeniusSDK/bin/GeniusSDK_shared.dll}`; `thirdparty/build/Windows/Release/ipfs-lite-cpp/lib/*`; git state of all three repos
- `GeniusSDK/cmake/CommonBuildParameters.cmake:422-462`; `GeniusSDK/src/CMakeLists.txt:32-50`; `SuperGenius/build/Windows/Release/SuperGenius/lib/cmake/SuperGenius/SuperGeniusTargets.cmake:99-100`; `SuperGenius/build/CommonBuildParameters.cmake:24-28`
- `SuperGenius/src/account/GeniusNode.cpp` — :322 (write_base_path_), :330 + :4546-4586 (RotateLogFiles), :681-737 (LoadLogConfig), :1691-1696 (file-sink gate), Release branch (:1727-1729 debug defaults), :2519-2531 (ConfigureLogger/flush_on)
- `SuperGenius/src/base/logger.cpp:9,12,28-54,58-72` (pattern + sink selection); `SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp` — :50-52 (hpp) PeerKey=size_t, :145-167 RegisterPeer, :364, :417, :473, :698, :748, :1011, :1403/:1413, :1533-1607 (counter lines); `SuperGenius/src/crdt/impl/crdt_datastore.cpp:110-158` (rollup); `crdt_datastore.hpp:722,815`
- `thirdparty/ipfs-lite-cpp/ipfs_lite/ipfs/graphsync/impl/network/peer_context.cpp:285-310` (the unchanged per-dial error line)
- `SuperGenius/src/crdt/globaldb/pubsub_broadcaster_ext.cpp:128-281,625-641` (announcement → AddRoute)
- App: `W:/gnus/GeniusFunding/src/app/lib/processing/genius_sdk.dart` (:34, :60-96, :171-234, :258-268, :387-393, :417-431), `lib/main.dart:58`, `assets/{log_config,network_config,sgns_config}.json`, `windows/runner/Runner.rc`, `pubspec.yaml`; app git (`5a5816c`, `dev_sdkint`); `W:/gnus/GeniusFunding/.planning/research/STACK.md:33-88,136-157`
- Machine state: old/new data dirs (§2/§3), baseline logs measured (dial cadence, no-route/no-usable counts, distinct-CID counts, logger distribution), `tool/genius_dev_config.json` existence, Flutter 3.41.9
- Test-format decoupling: greps over `SuperGenius/test/src/{graphsync,crdt}/*.cpp` (no log-string assertions); `crdt_datastore_sync_health_test.cpp:446-482` (API-level assertions)
- `.planning/codebase/TESTING.md` (build-tree convention); `.planning/config.json` (nyquist off, security on)

### Secondary (MEDIUM)
- Path-provider CompanyName→AppSupport mapping (inferred from the observed `com.geniusventures\geniusfunding` layout + the Runner.rc rename diff — A6)
- Build-duration estimates (A1)

### Tertiary (LOW)
- None load-bearing

## Metadata

**Confidence breakdown:**
- Build lane: HIGH — trees, caches, artifacts, and link chain all opened/verified; durations estimated (A1)
- App integration: HIGH — every mechanic read at file:line and cross-checked against on-disk state; the exe-rebuild requirement follows from measured dates
- Baseline artifacts: HIGH — found, sized, and the documented pathology re-measured from them
- Measurement surface: HIGH — every line format quoted verbatim from source; the dial line's vendored origin confirms cross-side comparability
- Fleet expectations: HIGH for config/bootstrap/route mechanics; MEDIUM for live-time reachability (A3)

**Research date:** 2026-12-16
**Valid until:** the machine/fleet state holds — re-verify the baseline-log presence immediately before the session copy step (rotation risk) and the git HEADs at build time
