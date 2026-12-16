# Phase 3: Live Validation - Pattern Map

**Mapped:** 2026-12-16
**Files analyzed:** 10 artifact surfaces (1 sibling-repo app-asset modification, 7 phase-dir evidence artifacts, 1 phase verification doc, 1 contingency class with no planned file)
**Analogs found:** 8 / 10 (2 no-analog — both by design: the operator-owned live session itself and the D-30 contingency fix)

**Tracked-source gate (#3645):** every analog path named below was verified `git ls-files`-tracked in its owning repo this session: root repo (`.planning/workstreams/dagsync-reliability/phases/{02,03}/**`, `.planning/workstreams/ipfs-improve/phases/04-repin-cross-repo-verification/**`, `.planning/codebase/TESTING.md`), the `GeniusWallet` submodule (`assets/log_config.json`, `.planning/reference/FRESH-INSTALL-RECIPE.md`), the `SuperGenius` submodule (`GeniusNode.cpp`, `logger.cpp`, the crdt/graphsync sources), and — outside the workspace root — the sibling `GeniusFunding` repo (`src/app/assets/log_config.json`, `src/app/assets/network_config.json`, `src/app/lib/processing/genius_sdk.dart`, all tracked on branch `dev_sdkint`). No gitignored or mirror paths are named.

**Honest scope note (read this first — the phase creates NO source files):** This is a live-validation phase, not a feature phase. The expected SuperGenius/GeniusSDK change surface is **zero** — the milestone's Phase-1/2 code IS the instrument, and D-28 locks "zero new instrumentation." The only file the phase may *modify* anywhere is the GeniusFunding app's `log_config.json` **asset** (a 2-entry level change, operator-owned per D-22/OQ2 — app-side config, not milestone code). Everything else the phase produces is **evidence and analysis artifacts** in the phase dir. The analog set is therefore structurally thin by design — exactly like ipfs-improve Phase 4 (the strongest shape precedent: a "pin-and-verify" phase whose PATTERNS.md carried the same honest-scope note and mapped doc/evidence artifacts instead of code). Do not pad this map; the planner should treat 03-RESEARCH.md's verified command blocks (§1 build commands, §7 runbook, § Code Examples) as the executable pattern source and the analogs below as the shape/style/discipline source.

**Already-landed state the planner must account for (found-state):** the D-26 early copy is **DONE** — commit `7f01c40` "docs(03): preserve investigation baseline logs in phase evidence (D-26 early copy)" landed both baseline logs (`evidence/baseline-session1-sgnslog2-old.log`, 2,154,739 bytes; `evidence/baseline-session2-sgnslog2.log`, 1,159,636 bytes) on the root branch `dev_persisprocresults`. Do NOT re-plan the copy; plan a **found-state assertion + measurement re-derivation** task instead (the ipfs-improve 04-01 precondition pattern, below). Parseability of the committed copies was re-verified this session and reproduces 03-RESEARCH §3 exactly:

```
baseline-session1-sgnslog2-old.log : dials=133 noroute=5958 nousable=4570
baseline-session2-sgnslog2.log     : dials=110 noroute=4086 nousable=1003
```

(the dial counts are the all-peer totals: session 2 = 86 `bAWqvZ` + 9/8/7 siblings; session 1 = 106 + 8/8/10 + 1 transient hub dial = 133 — the analysis task counts per-peer, never the raw total).

## File Classification

| New/Modified File | Role | Data Flow | Closest Analog | Match Quality |
|-------------------|------|-----------|----------------|---------------|
| `W:/gnus/GeniusFunding/src/app/assets/log_config.json` (modify: 2 level entries — `GraphsyncDAGSyncer: "debug"`, `CrdtDatastore: "info"`; operator-owned per D-22, OQ2) | config (shipped app asset) | file-I/O (re-staged from this asset into the app write-base on every launch) | `GeniusWallet/assets/log_config.json` (byte-identical logger map, in-workspace); staging mechanic: `W:/gnus/GeniusFunding/src/app/lib/processing/genius_sdk.dart` `stageSdkNodeConfigs` | exact (shape) / cross-repo |
| `evidence/baseline-session{1,2}-sgnslog2*.log` (ALREADY committed, `7f01c40`) | evidence (baseline artifact copies) | file-I/O (copy, keep whole) | themselves — the in-phase D-26 commit; naming: ipfs-improve `baseline-<target>.log` | exact (in-place) |
| `evidence/live-session-sgnslog2.log` (+ `live-session-sgnslog2.old.log` if multi-restart) (NEW — D-25 staged, trimmed) | evidence (live-session artifact) | file-I/O (copy + trim) | ipfs-improve `repin-<target>.log` (the post-change capture that pairs by name with `baseline-<target>.log`); trim discipline: D-13 / phase-02 captures | role-match |
| `evidence/build-supergenius-release.log`, `evidence/build-geniussdk-release.log` (NEW — D-21 build provenance) | evidence (build transcript) | batch (build capture) | `phases/02-testing-integration-hardening/evidence/tag-build-apple-legs.log` (committed build-log evidence); `baseline-f29102810-repro.log` (transcript-with-reasoning) | role-match |
| `evidence/build-provenance.md` (NEW — git HEADs of the three trees, thirdparty-currency check output, DLL artifact identity/size/mtime) | evidence (provenance doc) | file-I/O | ipfs-improve `baseline-summary.md` provenance tables + `rebuild-install-audit.txt`; phase-02 `sc4-build-legs-verdict.md` | role-match |
| `evidence/session-log_config.json` (NEW — the exact JSON the session ran with, per OQ2) | evidence (config snapshot) | file-I/O (byte-copy) | the app asset itself; `GeniusWallet/assets/log_config.json` | exact (copy-of) |
| `evidence/d26-baseline-measurement.md` (NEW — the baseline numbers re-derived from the committed copies; the table VERIFICATION's deltas cite) | evidence (measurement doc) | batch (one-off log analysis) | `phases/02-testing-integration-hardening/evidence/d11-baseline.md` (the workstream's baseline-doc convention) | exact (structural) |
| `evidence/sc-val-verdict.md` (or per-SC set) (NEW — the quantified SC#1–SC#4 verdict: baseline vs live tables, extraction method, dispositions) | evidence (SC verdict) | batch (quantified comparison) | `phases/02-testing-integration-hardening/evidence/sc1-verdict.md` (the workstream's SC-verdict convention) | exact (structural) |
| `03-VERIFICATION.md` (phase dir) | verification doc | batch (records command transcripts + quantified deltas) | `phases/01-implementation/01-VERIFICATION.md` (workstream convention); skeleton: ipfs-improve `04-VERIFICATION.md` | exact (structural) |
| SuperGenius source files (D-30 contingency ONLY — no planned file) | service | n/a (contingency) | — none by design; if triggered, the in-file analogs in `02-PATTERNS.md` (counter sites, tests) govern | none (by design) |

**Contingency gate (D-30):** the phase touches SuperGenius source **only** if a milestone-caused finding appears mid-session (wrong credit, ladder not engaging, new crash in the touched surface). JOIN-01/02-family findings are documented and dispositioned out-of-scope, never engineered. If triggered, the fix lands on `dev_prioriteroute` under the Phase-2 SC#1 posture (fix at cause, zero skips/suppressions) and the in-file analogs already mapped in `02-PATTERNS.md` apply unchanged.

## Pattern Assignments

### `W:/gnus/GeniusFunding/src/app/assets/log_config.json` (config, shipped app asset — D-22 session levels)

**Analog:** `GeniusWallet/assets/log_config.json` — byte-identical in structure (the app's four staged assets are documented in `genius_sdk.dart` as "byte-copies of the GeniusWallet checkout's publicly-committed network-topology files"). The wallet file is the in-workspace, git-tracked twin; the edit target is the sibling repo's copy, tracked on `dev_sdkint`.

**File shape** (`GeniusWallet/assets/log_config.json:1-12`, verbatim — a single `"loggers"` object mapping 39 logger tags to level strings):

```json
{
    "loggers": {
        "SuperGeniusNode": "info",
        "GeniusNode": "err",
        "GlobalDB": "err",
        "GraphsyncDAGSyncer": "err",
        "graphsync": "err",
        "PubSubBroadcasterExt": "err",
        "CrdtDatastore": "err",
        "CrdtHeads": "err",
        ...
        "GossipPubSub": "info",
        ...
        "Blockchain": "info",
        ...
    }
}
```

**The session diff — exactly two entries change** (03-RESEARCH §5, the agent's proposal per D-22; the operator applies):

```json
"GraphsyncDAGSyncer": "debug",   // was "err" — dial/serve/skip counter lines, Registered-new-peer bridge
"CrdtDatastore": "info",         // was "err" — the WARN rollup passes at info/warn; "err" filters WARN out
```

Everything else stays as shipped — in particular `graphsync: "err"` **must not** be raised or lowered (the vendored `cannot connect, peer=...` dial lines are error-level and pass the `"err"` gate; Pitfall 5), and `GossipPubSub: "info"` / `SuperGeniusNode: "info"` keep the session metronome and the `log_config override:` startup proof lines.

**Why the edit must land in THIS file (the re-staging mechanic)** — `W:/gnus/GeniusFunding/src/app/lib/processing/genius_sdk.dart` `stageSdkNodeConfigs` (~:57-70 asset list, ~:100-110 the truncating write, verbatim):

```dart
const List<String> sdkNodeConfigAssetPaths = <String>[
  'assets/sgns_config.json',
  'assets/network_config.json',
  'assets/crdt_config.json',
  'assets/log_config.json',
];
...
final File staged = File(
  '$basePath${Platform.pathSeparator}$fileName',
);
// writeAsString defaults to FileMode.write (truncating): the
// every-start rewrite.
await staged.writeAsString(contents);
```

Consequence (03-RESEARCH Pitfall 3): editing the *staged* copy in the app's data dir is futile — it is overwritten from this source asset at every launch. The session's level change lands as: **edit the source asset → app rebuild → every launch re-stages it**. The in-log proof that it took: `[info][SuperGeniusNode] log_config override: GraphsyncDAGSyncer -> debug` at session start.

**Edit discipline for the plan task:**
- JSON is 4-space-indented, level strings are lowercase `"err"/"info"/"debug"` (per `LoadLogConfig`'s spdlog level parser — `SuperGenius/src/account/GeniusNode.cpp:681-737` reads `write_base_path_/log_config.json` and sets levels/`flush_on` ONLY, never sinks).
- **Operator-owned file** (D-22; OQ2): the agent proposes the diff, the operator applies it in their repo — committed or uncommitted working-tree edit is the operator's choice; the phase records the exact JSON used as `evidence/session-log_config.json` either way. The plan task stages the evidence copy, never edits the sibling repo directly.
- Precedent for a shipped-asset level edit shape: the rocksdb-backup workstream's `07-PATTERNS.md` mapped `GeniusWallet/assets/crdt_config.json` with `GeniusWallet/assets/log_config.json:1-5` as the nested-object shape analog — same edit class, same discipline (value-only change, no key/structure change).

---

### `evidence/baseline-session{1,2}-sgnslog2*.log` (evidence, baseline copies — D-26, ALREADY DONE)

**Analog:** themselves (committed `7f01c40`, root branch `dev_persisprocresults`), with the naming discipline from ipfs-improve Phase 4.

**The in-phase commit precedent** (verbatim from `git log -- .planning/workstreams/dagsync-reliability/phases/03-live-validation/evidence/` this session):

```
7f01c40 (HEAD -> dev_persisprocresults) docs(03): preserve investigation baseline logs in phase evidence (D-26 early copy)
```

Commit-message shape to reuse for the phase's later evidence commits: `docs(03): <what> (<decision-id>)` — the phase-number prefix + the decision anchor, matching the root repo's `docs(03)` convention already established. Stage by exact path (`git add .planning/workstreams/dagsync-reliability/phases/03-live-validation/evidence/<file>`), never `git add -A` (the surgical-staging discipline from ipfs-improve `04-PATTERNS.md`; the root tree carries unrelated dirt — e.g. `cmake_output.txt`, test-data dirs — that must never ride an evidence commit).

**Naming pairs** (ipfs-improve `baseline-<target>.log` / `repin-<target>.log` convention, applied here): the committed baselines are `baseline-session1-sgnslog2-old.log` / `baseline-session2-sgnslog2.log`; the live captures should pair by name — `live-session-sgnslog2.log` (+ `live-session-sgnslog2.old.log` for a second generation) — so baseline/live pairs are diffable by name and the session number is explicit. Both generations whole (1–2 MB each; already "relevant sections" per 03-RESEARCH §7 step 1); trim only if the live volume makes the dir unwieldy (OQ3: always keep the rollup lines and the full dial/counter line sets).

**The found-state assertion for the planner's first task** (ipfs-improve 04-01 `<precondition>` pattern — assert the recorded state before touching anything, STOP and report on drift): both files exist in `evidence/`, are git-tracked, and their line-shape counts match the recorded measurement (the parseability check above — the task re-runs it as its automated verify). The originals under `C:\Users\Fuu\AppData\Roaming\com.geniusventures\geniusfunding\genius_sdk\` are now safe to lose (rotation destroys at most the un-copied generations).

---

### `evidence/build-supergenius-release.log` + `evidence/build-geniussdk-release.log` (evidence, build transcripts — D-21 provenance)

**Analog:** `phases/02-testing-integration-hardening/evidence/tag-build-apple-legs.log` — the workstream's committed build-log-as-evidence precedent (a captured build/lane log, trimmed or whole, committed under the phase `evidence/` dir and cited by filename from the verdict/VERIFICATION docs). Secondary: `baseline-f29102810-repro.log` (transcript that includes reasoning, not just output — the "commands + outputs + conclusion" shape from ipfs-improve 04-01 Task 1 step 2).

**Capture command shape** (03-RESEARCH §1, with the Tee-Object idiom the workstream already uses):

```powershell
# 1. SuperGenius Release rebuild + export-package refresh (VS multi-config):
cmake --build W:\gnus\GeniusNetwork\SuperGenius\build\Windows\Release --config Release --target INSTALL
# 2. GeniusSDK Release DLL:
cmake --build W:\gnus\GeniusNetwork\GeniusSDK\build\Windows\Release --config Release --target GeniusSDK_shared
# 3. Capture the build log as provenance (D-21) — e.g.:
cmake --build ... --config Release --target INSTALL 2>&1 | Tee-Object build-supergenius-release.log
```

**Discipline to copy from the phase-02/tag-build precedent:**
- Build inside the **existing configured trees** (`.planning/codebase/TESTING.md` convention; both caches already point at the right trees — no reconfigure, no scratch tree, never `git worktree add`). Targeted targets only (`INSTALL` / `GeniusSDK_shared`) — `BUILD_TESTING` is ON in both trees but targeted builds skip test binaries.
- The transcript must show **real compile output** (the ipfs-improve Pitfall 1 warning sign: a seconds-fast "success" with zero compiler lines = wrong project/target).
- Record the build's HEAD identity inside or beside the log: `git -C SuperGenius rev-parse HEAD` (expected `02afc635f` or later), `git -C GeniusSDK rev-parse HEAD` (`421293d` or later), and the thirdparty-currency check `git -C thirdparty log --since=2026-12-04 --oneline` (expected `bfcec3f` only — Pitfall 8: proves the 12-04 statics are still valid).
- Write transcripts with `-Encoding ascii` (PowerShell 5.1 BOM quirk — the ipfs-improve 04-01 step-2 idiom).

---

### `evidence/build-provenance.md` (evidence, provenance doc)

**Analog:** ipfs-improve `baseline-summary.md` provenance tables (the "Baseline exe provenance" / "Deployed lib" tables: artifact → length/mtime → state) + `rebuild-install-audit.txt`; phase-02 `sc4-build-legs-verdict.md` (the workstream's verdict-doc-with-artifact-identity shape).

**Shape to copy** (adapted from ipfs-improve `baseline-summary.md`, verbatim structure — provenance first, then the identity facts the verifier re-checks):

```markdown
## Evidence-binary provenance (D-21: local build lane, no CI)

| Artifact | Path | Size | Built (mtime) | Source HEAD |
|---|---|---|---|---|
| GeniusSDK_shared.dll (build) | GeniusSDK/build/Windows/Release/src/Release/GeniusSDK_shared.dll | <size> | <mtime> | SuperGenius <sha>, GeniusSDK <sha> |
| GeniusSDK_shared.dll (install) | GeniusSDK/build/Windows/Release/GeniusSDK/bin/GeniusSDK_shared.dll | <size> | <mtime> | (identical copy — hash <sha256>) |

## Thirdparty currency check (Pitfall 8)
git -C thirdparty log --since=2026-12-04 --oneline  →  bfcec3f (CI-workflow only) — statics remain valid; no rebuild.
```

Include the ABI probe row (03-RESEARCH §1, the app repo's own STACK.md idiom): `objdump -p GeniusSDK_shared.dll | findstr /C:GeniusSDKRegisterChild /C:GeniusSDKInit` → expected non-empty (the app's `open()` probes these symbols — a stale DLL fails loudly at load).

---

### `evidence/session-log_config.json` (evidence, config snapshot — OQ2)

**Analog:** the app asset itself (byte-copy). Capture discipline: copy the file the operator actually ran with — if they committed the edit, copy from the source asset; if uncommitted, copy from the working tree (or the app's write-base staged copy, which is byte-identical by the re-staging mechanic). Verify the copy contains `"GraphsyncDAGSyncer": "debug"` and `"CrdtDatastore": "info"`. **Never** let `tool/genius_dev_config.json` content near this evidence (Security Domain: path-reference only).

---

### `evidence/d26-baseline-measurement.md` (evidence, measurement doc)

**Analog:** `phases/02-testing-integration-hardening/evidence/d11-baseline.md` — the workstream's own baseline-doc convention. Copy its header block verbatim shape:

```markdown
# D-26 Baseline: the measured investigation pathology (from the committed evidence copies)

**Plan:** 03-0X (Task N — tracer)
**Written:** <date> (execution-time measurement; the primary comparator is session 2 — Pitfall 6)
**Evidence:** `evidence/baseline-session2-sgnslog2.log` (the 86-dial session), `evidence/baseline-session1-sgnslog2-old.log` (consistency check), `evidence/session-log_config.json`-era shipped config
**Purpose (D-26/D-27):** the apples-to-apples numbers the live deltas are measured against — measured from the found artifacts, with the documented numbers (86/h, 3,584, 1,292, ~6) quoted as the reference fallback.
```

**Content skeleton to copy from d11-baseline.md:** (1) the reference-artifact section (what each log is, window, size — the 03-RESEARCH §3 table carries this); (2) the measured-numbers table (per-peer dial counts/rates/median gaps, no-route/no-usable lines and distinct-CID counts, visible job failures — one column per session); (3) the method section (the extraction commands, verbatim, per D-27's "extraction method stated"); (4) the policy statement (session 2 = primary comparator, session 1 = consistency check, documented numbers = fallback — Pitfall 6); (5) the footer note that the baseline was captured/committed BEFORE any live-session run (the tracer ordering, mirroring d11-baseline.md's closing line).

**The measurement command shapes** (03-RESEARCH Code Examples — the D-27 one-off method, no committed parser): the dial-cadence PowerShell (Select-String `'cannot connect, peer=(\w+)'` → timestamp parse → per-peer Group-Object → dials/rate/median-gap), the distinct-CID no-route counts, and the session-window derivation (first/last timestamps). The doc quotes the commands AND their outputs; the baseline session-2 expected results are pinned in 03-RESEARCH §3 (bAWqvZ 86 dials/142-per-hour/21 s median; siblings 9/8/7; 4,086/4,079 and 1,003/987 no-route/no-usable; ~12 visible job failures).

---

### `evidence/sc-val-verdict.md` (evidence, SC verdict — the phase's quantified conclusion)

**Analog:** `phases/02-testing-integration-hardening/evidence/sc1-verdict.md` — the workstream's SC-verdict convention, structurally exact. Copy its skeleton:

1. **Title** — `# SC Verdict: <one-line verdict statement> (<measurement basis>)` (sc1: "# SC#1 Verdict: the full relevant suites run green for the right reasons (CI arbiter, D-10)").
2. **Header block** — `**Plan:** 03-0X (Task N)` / `**Verdict date:**` / `**Measurement basis:** <live session identity — window from log timestamps, app build identity, DLL provenance, session config>` / `**Evidence:**` (the evidence-file pointers) / the measurement-scope line (which SCs this doc rules on).
3. **The verdict table** — the per-lane table's phase-3 analog: one row per success criterion, baseline column vs live column vs delta:

```markdown
| SC | Baseline (measured session 2) | Live session | Delta | Evidence |
|---|---|---|---|---|
| SC#1 attribution credit | dead peer 86 dials, 0 serve credit (old code miscredited `ever_connected`) | hub blocks_served=<N>, dead peers served=0, dial_failures>0 | <quantified> | `live-session-sgnslog2.log` counter lines, per-key map |
| SC#2 ladder cadence | 86 dials / 142 per-hour / 21 s median gap (flat) | dials=<N> / <rate>/h / gap sequence <…→1800 s> | <quantified> | inter-dial gap extraction |
| SC#3/SC#4 sync health | 4,086 no-route vs ~6 visible failures (the visibility gap) | rollup terminal: jobs completed/failed/given_up, no-route vs all-exhausted split | <quantified> | rollup lines + job-level terminal lines |
```

4. **The method statements** (per-SC: the exact Select-String patterns and the peer-key↔identity bridge — `Registered new peer {base58} with key {N}` → `Peer stats: block served (peer_key N, blocks_served M)` → 6-char prefix cross-check against `cannot connect, peer=`).
5. **Policy statements** (SC#7-analog sections): the acceptance-threshold statement (the ladder shape actually applied — monotone-escalating gaps toward the 30-min cap, the dials/hour bound vs the 86/h baseline — derived from ROADMAP criteria, per the planner's discretion), the D-30 disposition statement (any finding classed milestone-caused / JOIN-family / pre-existing), the D-29 contingency status (hub journal captured or not needed).
6. **The deviation record** (surfaced, not silent — sc1-verdict's signature section): any operator deviation (session length, restarts, config variance), any parse anomaly, any baseline/live asymmetry (e.g. the REPLACED `No usable route candidates left` line — live greps `All route candidates exhausted`, baseline greps the old string).
7. **Operator-owned follow-ups** (surfaced, not executed — D-20/D-29/D-30 items that remain operator-side).

---

### `03-VERIFICATION.md` (verification doc)

**Analog:** `phases/01-implementation/01-VERIFICATION.md` (the workstream's own convention — the frontmatter, the Observable Truths table, the prohibition checks, the behavioral spot-check rows). Secondary skeleton: ipfs-improve `04-VERIFICATION.md` (the 9-section order, per 04-PATTERNS.md's quote).

**Frontmatter** (01-VERIFICATION.md:1-46 shape — phase/workstream/verified/status/score/covered_digest/covered_files/gaps/re_verification):

```yaml
---
phase: 03-live-validation
workstream: dagsync-reliability
verified: <ISO timestamp>
status: <status>
score: <N>/<N> must-haves verified
covered_digest: v2:sha256:<digest>
covered_files:
  - .planning/workstreams/dagsync-reliability/phases/03-live-validation/evidence/baseline-session2-sgnslog2.log
  - .planning/workstreams/dagsync-reliability/phases/03-live-validation/evidence/live-session-sgnslog2.log
  - .planning/workstreams/dagsync-reliability/phases/03-live-validation/evidence/build-supergenius-release.log
  - .planning/workstreams/dagsync-reliability/phases/03-live-validation/evidence/build-geniussdk-release.log
  - .planning/workstreams/dagsync-reliability/phases/03-live-validation/evidence/build-provenance.md
  - .planning/workstreams/dagsync-reliability/phases/03-live-validation/evidence/d26-baseline-measurement.md
  - .planning/workstreams/dagsync-reliability/phases/03-live-validation/evidence/sc-val-verdict.md
  - .planning/workstreams/dagsync-reliability/phases/03-live-validation/03-0X-PLAN.md
  - .planning/workstreams/dagsync-reliability/phases/03-live-validation/03-0X-SUMMARY.md
gaps: []
re_verification:
  previous_status: none
---
```

(covered_files lists the evidence artifacts as the phase's "modified files" — the ipfs-improve convention for evidence-only phases, where gitlinks/logs stood in for source files.)

**Section skeleton** (from 01-VERIFICATION.md, adapted): Phase Goal line (quote ROADMAP Phase 3) → Verification Method (goal-backward, adversarial; the one-off analysis re-run by the verifier with the stated method) → Environment Evidence (build provenance: HEADs, DLL hash/size, thirdparty currency; app identity: the `ai.gnus` fresh-dir verification) → **the SC#1–SC#4 quantified tables** (each row's Evidence cell quotes actual extracted numbers with the extraction command) → Prohibition Checks (all automated) → Required Artifacts → Key Link Verification (the evidence chain: baseline copies → build provenance → session config → live capture → quantified deltas) → Behavioral Spot-Checks → Requirements Coverage (VAL-01) → Anti-Patterns Found / Human Verification Required (the operator's session testimony — D-20/D-24) / Gaps Summary → footer.

**Spot-check row shape** (01-VERIFICATION.md / ipfs-improve convention — exact command → observed output → status):

```
| Live dial cadence: bAWqvZ-family peer | Select-String live-session-sgnslog2.log 'cannot connect, peer=(\w+)' + gap arithmetic | <N> dials / <rate>/h / gaps <seq> | ✓ PASS |
```

---

## Shared Patterns

### Operator checkpoint task shape (D-20/D-21/D-22/D-24/D-25)
**Source:** `phases/02-testing-integration-hardening/02-04-PLAN.md` Task 2 — `<task type="checkpoint:human-action">` with the preparation/resume split.
**Apply to:** the live-session plan's operator task. Copy the structure: (preparation, agent) record the preconditions (DLL built + provenance captured; app rebuilt from renamed HEAD; session-config proposal drafted verbatim), draft the operator request verbatim for execute-phase to surface — for this phase: apply the `log_config.json` asset edit (2 entries), rebuild the app with the `GENIUS_DEV_CONFIG` dart-define, drop the DLL beside the runner exe, run the open-ended session, copy the log dir after each stop if restarting, then point at the log dir (D-25); (resume, agent) read from the pointed path, stage trimmed evidence, run the analysis. `autonomous: false` in the plan frontmatter (the 02-04 precedent for any operator-owned gate).

### Tracer-first evidence task (D-26 measurement re-derivation)
**Source:** `02-04-PLAN.md` Task 1 (tracer: read-back to committed evidence, end-to-end, zero operator dependency) + ipfs-improve `04-01-PLAN.md` Task 1 (the `<precondition>` found-state assertion, `<reversibility rating="reversible">`, read_first blocks, STOP-and-report on drift).
**Apply to:** the phase's first task — assert the found state (both baseline files tracked at `7f01c40`, counts reproduce), re-derive the baseline measurement from the **committed copies** (not the AppData originals — they may rotate), write `d26-baseline-measurement.md`. The tracer ordering from d11-baseline.md's closing line: the baseline is measured and committed BEFORE the live session exists.

### Never-push + evidence-commit discipline (D-13/standing rule)
**Source:** all prior VERIFICATION prohibition tables; the `7f01c40` commit precedent this phase.
**Apply to:** every evidence commit — `docs(03): <what> (<decision-id>)` message shape, stage by exact path, no pushes ever (operator-owned), no CI dispatch at all this phase (D-21 — unlike phase 2, there is not even an `gh` verb; the provenance is local build logs).

### One-off analysis, no committed parser (D-27)
**Source:** 03-RESEARCH § Code Examples (the executable pattern source, like ipfs-improve's E1–E8) + the "Don't Hand-Roll" table.
**Apply to:** the analysis/verdict tasks. Select-String + timestamp arithmetic only; commands quoted verbatim in the measurement/verdict docs; **no script file committed** — if the executor is tempted to save a `.ps1`, it goes in a temp path or is inlined in the doc, never in the repo (D-27 lock).

### Context-budget guards (large-log discipline)
**Source:** ipfs-improve `04-01-PLAN.md` context guard ("NEVER read a baseline log wholesale; summarize with Select-String...") + d11-baseline.md ("ledger filled from Select-String extraction after the runs - never read wholesale").
**Apply to:** every task touching the 1–2 MB baseline logs and the potentially tens-of-MB live log (Pitfall 4). All counts/sequences via `Select-String -Pattern` with captures; `Get-Content` whole-file reads are prohibited in plan actions.

### PowerShell 5.1 file-handling landmines (host constraint)
**Source:** the host-environment notes + ipfs-improve 04-01 Task 1 step 2 (`-Encoding ascii` for transcripts).
**Apply to:** all transcript/evidence writes: `Tee-Object` for command capture; `[IO.File]::ReadAllText` (never string round-trips) when a file's content must flow into a command (the app-build `--dart-define=GENIUS_DEV_CONFIG=$dev` idiom from 03-RESEARCH §2); file edits via file-edit tools; `git add` by explicit path.

### Evidence hygiene (Security Domain)
**Source:** 03-RESEARCH § Security Domain (V8/V9).
**Apply to:** `GENIUS_DEV_CONFIG` contents never enter the evidence dir (path-reference only); the old AppData dir is read with copy-only intent (the operator's live-app state stays intact); peer IDs/addresses in logs are staging-network data (non-sensitive, stageable).

## No Analog Found

Files/mechanics with no close match in the codebase (planner uses 03-RESEARCH.md verified commands instead):

| File / Mechanic | Role | Data Flow | Reason |
|------|------|-----------|--------|
| The live session itself (operator runs the app; open-ended duration; D-25 pointer handoff) | n/a (operator-owned execution) | event-driven (live P2P) | No codebase analog — the session is human-owned by D-20/D-24. The plan encodes the handoff (checkpoint task + resume-from-pointer); the "evidence" is the operator's pointed-at log dir. Human Verification Required section in 03-VERIFICATION.md carries the operator testimony. |
| App rebuild + DLL drop + ABI probe mechanics | utility (build ops, operator-side) | batch | No existing script encodes them — the commands exist only in 03-RESEARCH §1/§2 (and the app repo's own STACK.md idiom for the probe). Inline them into plan actions; do not invent a staging script (Don't Hand-Roll row: manual copy, YAGNI). |
| Quantitative acceptance thresholds (ladder shape, dials/hour bound, SC#3/SC#4 delta) | n/a (planner discretion per CONTEXT) | n/a | Locked as agent's-discretion inputs, derived from ROADMAP SC text + the §3 baseline table. No codebase analog; the planner states them in must_haves so VERIFICATION can check them mechanically. |
| D-30 contingency SuperGenius fix | service (contingency) | n/a | No planned file by design. Candidate surface = the Phase-1/2 files (`graphsync_dagsyncer.cpp`, `crdt_datastore.cpp` + their tests); if triggered, the in-file analogs in `02-PATTERNS.md` govern and the fix follows the Phase-2 SC#1 posture (fix at cause, no suppressions). JOIN-01/02-family findings: documented, dispositioned out-of-scope, never engineered (D-30). |

## Metadata

**Analog search scope:**
- `.planning/workstreams/dagsync-reliability/phases/{01-implementation,02-testing-integration-hardening,03-live-validation}/` — CONTEXT/RESEARCH/PATTERNS/PLAN/VERIFICATION + the two evidence dirs (the workstream's own conventions: plan frontmatter, tracer/checkpoint task shapes, d11-baseline.md, sc1-verdict.md, tag-build-apple-legs.log, the 7f01c40 commit)
- `.planning/workstreams/ipfs-improve/phases/04-repin-cross-repo-verification/` — the verify-only phase precedent (honest-scope note, baseline-*.log/repin-*.log naming, baseline-summary.md provenance tables, 04-01 tracer plan shape, 04-VERIFICATION.md skeleton)
- `.planning/workstreams/rocksdb-backup/milestones/v1.1-phases/07-supergenius-build-wiring-config-gate/07-PATTERNS.md` — the shipped-asset config edit precedent
- Sibling repo `W:\gnus\GeniusFunding` — `src/app/assets/log_config.json`, `src/app/lib/processing/genius_sdk.dart` (staging mechanic read in full relevant ranges), git state
- `GeniusWallet/assets/log_config.json` (the in-workspace byte-identical asset twin) + `.planning/reference/FRESH-INSTALL-RECIPE.md` (log-location reference)
- `.planning/codebase/TESTING.md` (build-tree convention for the Release builds)

**Files scanned:** ~18 planning/evidence/plan/verification docs + 2 app-repo sources + 1 wallet asset; 3 docs read in full (d11-baseline.md, sc1-verdict.md, 04-01-PLAN.md head), remainder in targeted ranges
**Parseability validation:** committed baseline evidence copies re-measured this session — counts reproduce 03-RESEARCH §3 exactly (session 1: 133 dial lines / 5,958 / 4,570; session 2: 110 / 4,086 / 1,003)
**Pattern extraction date:** 2026-12-16
**Tracked-source gate:** PASS — all named file analogs git-tracked in their owning repos (root, GeniusWallet submodule, SuperGenius submodule, GeniusFunding sibling repo); no mirror/gitignored paths emitted
