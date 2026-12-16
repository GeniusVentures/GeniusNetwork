# Phase 3: Live Validation - Discussion Log

> **Audit trail only.** Do not use as input to planning, research, or execution agents.
> Decisions are captured in CONTEXT.md — this log preserves the alternatives considered.

**Date:** 2026-12-15
**Phase:** 3-Live Validation
**Areas discussed:** App & SDK delivery lane, Live session protocol, Measurement & acceptance math, Convergence & fleet evidence

---

## App & SDK delivery lane

| Option | Description | Selected |
|--------|-------------|----------|
| Android device (WSL APK) | Standing APK-build directive (WSL Ubuntu, .so in jniLibs), GeniusFunding's primary delivery target, logs via adb pull | |
| Windows desktop app | sgnslog2.log lands directly in the app documents dir — trivial capture, no adb | ✓ |
| Android primary + Windows confirm | Full session on Android plus shorter Windows confirmation run | |

**User's choice:** Windows desktop app
**Notes:** User then defined the division of labor in free text: "You can build/install supergenius and SDK, I can drop the dll into GeniusFunding and run it"

| Option | Description | Selected |
|--------|-------------|----------|
| CI chain (both tag-builds) | SuperGenius tag-build (THIRDPARTY_TAG=test_coldstorage) → GeniusSDK tag-build (supergenius_tag) → Android .so artifact; phase-2-validated lane | |
| Local GeniusSDK build | Build against the local SuperGenius dev_prioritizeroute tree on this host | ✓ |
| Hybrid (local iterate, CI final) | Local for iteration; final evidence session re-run on the CI-chain artifact | |

**User's choice:** Local GeniusSDK build
**Notes:** Agent builds both SuperGenius and GeniusSDK locally and installs the DLL; the operator drops it into GeniusFunding.

| Option | Description | Selected |
|--------|-------------|----------|
| Release DLL | Matches the phase-2 SC#1 arbiter config (146/146 Windows+Release) and shipped-app reality; observability doesn't need Debug | |
| Debug DLL | Matches the D-14 local-loop tree; zero extra build time if current | ✓ (later superseded) |
| Match the app's expectation | Researcher verifies the DLL name/loading convention in the app repo first | |

**User's choice:** Debug DLL — **superseded to Release DLL** in the measurement discussion
**Notes:** The agent surfaced the sink mechanics mid-discussion: non-Release builds define `SGNS_DEBUGLOGS`, which sends all loggers to console sinks (`sgnslog2.log` never appears). The user replied "I can inform logs with the json config, so it doesn't really matter" (levels), and then — once the capture-path question made the file-vs-console distinction concrete — chose the Release DLL for the `sgnslog2.log` file sink, matching the investigation baseline artifact exactly.

## Live session protocol

| Option | Description | Selected |
|--------|-------------|----------|
| Wiped data dir (fresh joiner) | Wipe the app's data dir (FRESH-INSTALL-RECIPE pattern) before the session; reproduces the investigation's fresh-joiner condition | |
| Existing app state | Run with current data; but old-code miscredit history pollutes the comparison | |
| Fresh primary + existing secondary | Wiped-dir comparison run plus a shorter existing-state run | |

**User's choice (free text):** "I recently had the app change package name so it'll probably be inherently wiped."
**Notes:** Fresh-joiner state comes for free via the package-name change; the phase verifies rather than constructs it.

| Option | Description | Selected |
|--------|-------------|----------|
| 1–2 hours | Dozens of rollups, several early ladder rungs; dial-rate math already conclusive | |
| 4–6 hours | Ladder settling into multi-minute rungs toward the 30-min cap | |
| Overnight / unattended | Mirrors the investigation cadence; reaches 30-min-cap rungs | |

**User's choice (free text):** "Until I decide to stop I guess"
**Notes:** Open-ended, operator-decided duration; measurements normalized per-hour over the actual captured window.

| Option | Description | Selected |
|--------|-------------|----------|
| You drop logs, I analyze | User drops raw log files at an agreed path; agent parses and writes the comparison report | |
| Script-assisted collection | Agent stages an evidence-collect script the user runs after the session | |

**User's choice (free text):** "I'll point to dir."
**Notes:** Operator points at the log directory after the session; agent reads from that path and stages evidence into the phase dir.

## Measurement & acceptance math

| Option | Description | Selected |
|--------|-------------|----------|
| Redirect stdout to file | Launch the app from a console with stdout redirection; works with the (then-chosen) Debug DLL | |
| Release DLL for sgnslog2.log | Release writes sgnslog2.log straight into the app's write-base dir — the exact investigation-baseline artifact | ✓ |
| My pattern already captures | The user's run pattern already lands logs somewhere parseable | |

**User's choice:** Release DLL for sgnslog2.log
**Notes:** Supersedes the earlier Debug choice; levels remain JSON-controlled per the user's earlier note.

| Option | Description | Selected |
|--------|-------------|----------|
| Re-parse original logs | Original client sgnslog2.log (+ journal) re-parsed with the same analysis — strongest apples-to-apples | |
| Documented numbers only | Compare against the recorded baseline numbers (86/hour, 3,584, 1,292, ~6) | |
| Partial (client only) | Client log survives, journal gone | |

**User's choice (free text):** "I think they might be available, but you should copy them in case they get overwritten"
**Notes:** The originals are probably still on disk (old-package documents dir); the phase locates and copies them into the evidence dir EARLY — before the session — so nothing overwrites them.

| Option | Description | Selected |
|--------|-------------|----------|
| Committed parser script | Reviewable, re-runnable extraction script in the phase evidence dir | |
| One-off analysis | Extraction runs during verification; nothing committed | ✓ |
| You decide | Planner picks based on evidence shape | |

**User's choice:** One-off analysis

## Convergence & fleet evidence

| Option | Description | Selected |
|--------|-------------|----------|
| Rollup + job accounting | Read convergence off the sync-health rollups and job accounting the phase already built; zero new instrumentation | ✓ |
| Quantified sync progress | Heads synced vs fleet state, DAG depth reached — needs a fleet-side comparison point | |
| Rollup + extractable extras | Rollup primary plus whatever one-off numbers the logs yield | |

**User's choice:** Rollup + job accounting

| Option | Description | Selected |
|--------|-------------|----------|
| Capture hub journal too | Corroborates serving-side credit; operator pulls fleet-side logs | |
| Client log only | All counters/cadence/rollups are app-local; no operator fleet work | |
| Contingency only | Capture only if client-side evidence leaves a question open | ✓ |

**User's choice:** Contingency only

| Option | Description | Selected |
|--------|-------------|----------|
| Fix milestone-caused, document JOIN-family | Milestone-code findings fixed at cause in-phase (Phase-2 SC#1 posture); JOIN-family documented and dispositioned out-of-scope | ✓ |
| Document everything, fix nothing | Milestone closes on the measured improvement as-planned | |
| Decide at the time | The phase records a decision point rather than a rule | |

**User's choice:** Fix milestone-caused, document JOIN-family

## the agent's Discretion

- Exact quantitative thresholds for "ladder-shaped" and "observably improved" (planner/verifier derives from roadmap criteria + actual log data)
- Local Windows Release build mechanics and the build-log provenance capture
- Where the original investigation logs are hunted; trim policy when staging them
- The exact log_config.json level set proposed to the operator (which loggers at which levels)

## Deferred Ideas

None — discussion stayed within phase scope.
