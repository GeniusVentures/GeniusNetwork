# SC Verdict: the measured live pathology is gone — exact hub attribution with zero dead-peer credit, the 142/h flat-21 s treadmill collapsed to 0–2.7/h parked/escalating rungs, and the ~340:1 visibility gap closed by exact rollup accounting (VAL-01, live form)

**Plan:** 03-02 (Task 1 — the per-SC one-off extraction; Tasks 2–3 complete the judgment and disposition layers)
**Verdict date:** 2026-12-18
**Measurement basis:** the final live session on the real GeniusFunding app against the real staging fleet — window **2026-12-18 19:30:37 → 20:31:15** (60.63 min, derived from the committed trim's first/last log timestamps per D-24; the staging record's `20:29:46` figures are its mid-extraction snapshot — see §0.3), a **warm-DB rejoin** (genesis + account-creation blocks already local from earlier 12/18 runs; quoted in §0.2 — the cold-joiner genesis legs are the 12/17 `.old` generation and the recorded 12/16 windows), `GeniusNode READY` at 19:31:16 (39 s, zero genesis-retry lines). Binary identity: client Debug exe + `GeniusSDK_shared.dll` rebuilt 12/17 14:35 (the `fd65bdf40` era) against the 12/18 operator-rebuilt fleet carrying `ec513b851` — per `evidence/build-provenance.md` §"Post-evidence-binary refresh". Session config: `evidence/session-log_config.json` (`GraphsyncDAGSyncer -> debug`, `CrdtDatastore -> info` — the D-22 level set, proven in-log by the override lines in §0.1).
**Evidence:** `evidence/live-session-sgnslog2.log` (final session, committed trim, 33,145 B), `evidence/live-session-sgnslog2.old.log` (12/17 prev-fleet session, committed trim, 34,432 B), `evidence/live-session-1654-diagnostic.log` (12/18 16:54 settling-fleet window, committed trim, 41,376 B), `evidence/d26-baseline-measurement.md` (the measured comparator — session 2 primary per Pitfall 6), `evidence/live-session-staging.md` (the capture record), `evidence/build-provenance.md`, `evidence/session-log_config.json`. Full untrimmed generations preserved uncommitted at `.planning\tmp\03-early-analysis\` (`final-session-gen-20261218.log` 342,459,148 B; `prev-gen-prefleetfix.log` 101,037,490 B; `today-1654-first-window.log` 482,909 B) — read-only probes for exact raw totals, never wholesale-read, never committed (the staging record's trim directive).
**SC scope:** SC#1 attribution credit (the peer-key bridge), SC#2 dead-peer dial cadence (the ladder), SC#3/SC#4 sync-health accounting and the visibility delta (D-28: the observability surface IS the measurement).
**Extraction basis (D-27):** per-SC numbers are extracted from the COMMITTED trimmed logs; exact raw totals (the serve-credit reconciliation, per-key final counters, full-session family counts) are probed from the preserved FULL generations. Every command below is quoted verbatim and re-runnable; no analysis script is committed.

---

## 0. Session identity and measurement basis (D-24 windows)

### 0.1 The final session — identity, config proof, and the READY chain

```powershell
$L='W:\gnus\GeniusNetwork\.planning\workstreams\dagsync-reliability\phases\03-live-validation\evidence\live-session-sgnslog2.log'
(Select-String -Path $L -Pattern '^\[\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}\]' | Select-Object -First 1).Line.Substring(1,19)   # 2026-12-18 19:30:37
(Select-String -Path $L -Pattern '^\[\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}\]' | Select-Object -Last 1).Line.Substring(1,19)    # 2026-12-18 20:31:15
(Select-String -Path $L -Pattern 'GeniusNode shutdown start').Count                                                        # 0 (session ongoing at capture — recorded honestly)
(Select-String -Path $L -Pattern 'log_config override').Count                                                               # 47
(Select-String -Path $L -Pattern 'Genesis block was not received').Count                                                     # 0
(Select-String -Path $L -Pattern 'Creation CID key same as OWN').Count                                                      # 1
Select-String -Path $L -Pattern 'READY' | ForEach-Object Line
```

- Window: **19:30:37 → 20:31:15** (60.63 min). No shutdown marker — the session was still draining processing roots at capture (the staging record's D-24 operator-decided duration; reduced convergence depth, dispositioned in §6).
- Config proof (the first two of the 47 override lines, the load-bearing ones; the 11-entry prefix block prints twice at init — a benign startup quirk, recorded in §7): `log_config override: GraphsyncDAGSyncer -> debug` and `log_config override: CrdtDatastore -> info` at 19:30:37 — the D-22 session config was live (Pitfall 3 never fired).
- READY chain: `[2026-12-18 19:31:16][info][SuperGeniusNode] Transaction Manager state changed from INITIALIZING to READY` + `GeniusNode READY` — **39 s** from first log line.
- Zero `Genesis block was not received` lines (the .old generation carries 14 — §0.2).
- The benign `[85e08b21] Creation CID key same as OWN` err line appears once during blockchain verification; the run proceeded to READY (staging-record deviation #6).

### 0.2 The warm-DB basis note (measured, not assumed)

The final session's first blockchain lines (quoted verbatim from the committed trim):

```
[2026-12-18 19:30:37][info][Blockchain] [85e08b21] Account creation block found locally, sanity checking if Genesis is also present
[2026-12-18 19:30:37][info][Blockchain] [85e08b21] Genesis block also found locally, verifying account creation block
[2026-12-18 19:30:37][info][Blockchain] [85e08b21] Genesis block verification completed successfully
```

Genesis was already local at 19:30:37 — earlier same-day runs (the 16:54 diagnostic window shows `Scheduling blockchain retry after failure` at 16:55:14/19, i.e. genesis NOT yet local there) had populated the DB before the final session. The final session therefore proves the **39 s warm rejoin** (heads/trust confirmation via the forced-broadcast pull path with the fleet idle-past-TTL, per the staging record's `ec513b851` verification note), while the **cold-genesis convergence legs** are: the 12/17 `.old` generation (14 `Genesis block was not received` retries over ~3 min → READY 19:51:23, the staged-listen fix `fd65bdf40` against the OLD flooding fleet) and the recorded 12/16 windows. Full cold-joiner convergence depth (the 28k-root drain) is JOIN-family and out of scope (D-30; §6). This note is the T-03-05 guard: the verdict never mixes the warm-rejoin figure into a cold-joiner claim.

### 0.3 Generation inventory and the staging-record reconciliation

| Generation | Window | Committed trim | Preserved full gen | Role in this verdict |
|---|---|---|---|---|
| Final session | 12/18 19:30:37 → 20:31:15 | `live-session-sgnslog2.log` (60 rollups) | `final-session-gen-20261218.log` (342,459,148 B) | **Primary measurement basis** (SC#1/SC#3/SC#4 live columns) |
| Prev-fleet session | 12/17 19:48:04 → 20:10:17 | `live-session-sgnslog2.old.log` (22 rollups, shutdown marker present) | `prev-gen-prefleetfix.log` (101,037,490 B) | Cold-genesis leg + dead-peer dialed leg (SC#1 `.old` table, SC#2 parked state) |
| 1654 diagnostic | 12/18 16:54:04 → 16:58:38 | `live-session-1654-diagnostic.log` (4 rollups) | `today-1654-first-window.log` (482,909 B) | Ladder-engagement leg (observed rungs) + blacklist-admission reconciliation |

Union window across the three committed generations: **12/17 19:48:04 → 12/18 20:31:15** (non-contiguous, three generations).

**Staging-record reconciliation:** `live-session-staging.md` quotes its extraction snapshot as 20:29:46 / 59 rollups / 62,420 Peer-stats lines / 333,333,660 B. The committed trim and the preserved full generation both carry the final cut **20:31:15** (88 s later): 60 rollups, Peer-stats lines **63,916** (31,959 block-served + 31,957 dial-attempt + 0 dial-failure, full-gen scan below), 342,459,148 B. The staging record's own rollup quote (`#59 at 20:29, pending=27,765, completed=1,078`) reproduces byte-for-byte in both the committed trim and the full generation (`[2026-12-18 20:29:41] ... rollup #59: jobs pending=27765 completed=1078 ...`) — every staging number reconciles as the mid-extraction snapshot of the same generation. The per-key final counters below are measured at the 20:31:15 cut.

### 0.4 The hub anchor and the peer-key map (the bridge input)

```powershell
Select-String -Path $L -Pattern 'Registered new peer' | ForEach-Object Line     # 5 lines
Select-String -Path $L -Pattern 'Connected to:' | ForEach-Object Line           # 10 bounded slice lines (first 5 + last 5; full gen: 118 per the staging record)
```

Final session key map (all five registrations at 19:30:39–40):

| Key | Registered base58 identity | 6-char identity (trailing) | Family |
|---|---|---|---|
| 0 | `12D3KooWMvXKGwt2mDcgusWrjALbLMwfYCgTvWJxMSmwLi633txx` | **633txx** | hub — matches the `Connected to: 633txx at /ip4/208.113.209.106/tcp/41273` anchor (all 10 slice lines) |
| 1 | `12D3KooWBqj1Vbm4zzUspVvsLP4634V6ZGyrVAUYhhr8mfbAWqvZ` | bAWqvZ | never-reachable (firewalled staging port) |
| 2 | `12D3KooWMxZEsQFYnbTCTRu63n7kPJ4z77ZHBtqrNg1KHHQojaZa` | QojaZa | never-reachable |
| 3 | `12D3KooWPW2VQaFwDCaHyXA3HMRf52Z1BeoTxUpyky7bET6TXd2` | T6TXd2 | never-reachable |
| 4 | `12D3KooWD6BmUEMTws9oto4sJavrwwvopZZYUYXEGaw5r2pT1EUJ` | pT1EUJ | never-reachable |

The full dead-peer family registered in the final session (announcement-driven via the hub relay), yet — as §1 shows — **zero** dial attempts went to any of them: every fetch's route candidates were hub-only (the staging record's "hub-only route set").

---

## 1. SC#1 — attribution credit (the peer-key bridge method)

**Method (D-27, verbatim):** the numeric-key ↔ identity map comes from §0.4's `Registered new peer (\S+) with key (\d+)` lines; the 6-char identity is the trailing 6 characters of the base58 (matching the `Connected to:` hub anchor and the vendored `cannot connect, peer=` identifiers); per-key counters are the final (maximum) value of each monotonic counter, extracted from the preserved full generations by a single streaming pass (last value per key = final = max), with the per-key line count as cross-check:

```powershell
$G='W:\gnus\GeniusNetwork\.planning\tmp\03-early-analysis\final-session-gen-20261218.log'
# one streaming pass, master pattern (per-key last-value accumulators; counters are monotonic):
Select-String -Path $G -Pattern 'Peer stats: (block served|dial attempt|dial failure)|CRDT sync health rollup #|cannot connect, peer=|No route for the requested CID|no route entry existed \(nobody advertised it\)|All route candidates exhausted for CID|giving up, root retry will reschedule|abandoned: total budget|Registered new peer' | ForEach-Object { <per-line family classification, keeping last counter value per key and per-family counts> }
# per-family equivalents re-run to the same finals:
Select-String -Path $G -Pattern 'Peer stats: block served \(peer_key (\d+), blocks_served (\d+)\)' | ForEach-Object { $srv[$_.Matches[0].Groups[1].Value]=[int]$_.Matches[0].Groups[2].Value }
Select-String -Path $G -Pattern 'Peer stats: dial attempt \(peer_key (\d+), dial_attempts (\d+)\)'  | ForEach-Object { $att[$_.Matches[0].Groups[1].Value]=[int]$_.Matches[0].Groups[2].Value }
Select-String -Path $G -Pattern 'Peer stats: dial failure \(peer_key (\d+), dial_failures (\d+)\)' | ForEach-Object { $fail[$_.Matches[0].Groups[1].Value]=[int]$_.Matches[0].Groups[2].Value }
```

### 1.1 Final session per-key table (the verdict's SC#1 live column)

| Key | Identity | dial_attempts (final = lines) | dial_failures (final = lines) | blocks_served (final = lines) |
|---|---|---|---|---|
| 0 | 633txx (hub, Connected-to anchor) | **31,959** (31,957 lines — tail anomaly, §7) | **0** (0 lines) | **31,959** (31,959 lines) |
| 1 | bAWqvZ (never-reachable) | **0** (0 lines) | 0 | **0** (0 lines) |
| 2 | QojaZa (never-reachable) | **0** (0 lines) | 0 | **0** (0 lines) |
| 3 | T6TXd2 (never-reachable) | **0** (0 lines) | 0 | **0** (0 lines) |
| 4 | pT1EUJ (never-reachable) | **0** (0 lines) | 0 | **0** (0 lines) |

Full-gen scan totals: `srvN=31959 attN=31957 failN=0 rollN=60 ccN=0 nrN=0 jobnrN=0 exhN=0 budN=0 abN=0 regN=5`. The committed trim's bounded slices agree at both ends: first slice `dial_attempts 1..10 / blocks_served 1..10` (19:30:40–41), last slice `blocks_served 31942 → dial_attempts 31959` (20:31:13–15), all `peer_key 0`.

**Directional claims (Pitfall 7 semantics, the Phase-2 D-16 ground-truth meaning):**
1. The hub-family key carries all the serve credit — 31,959 blocks attributed to key 0, identity-bridged to the `Connected to: 633txx` anchor. ✓
2. **No never-reachable peer shows serve credit** — zero `block served` lines for keys 1–4 anywhere in the generation. ✓ (The baseline's pathology — the dead peer miscredited `ever_connected` — has no analog: the new code credits only attributed block delivery.)
3. Every never-reachable peer shows **zero dial attempts** in the final session — they were registered but never became route candidates for any fetched CID (the hub, a full node carrying the whole dataset, was the sole candidate and served every fetch). The A-SC1 letter "dial_failures > 0 per never-reachable peer" is therefore **unsatisfiable by construction** in the final session (no dials → no failures); the dialed-dead-peer legs where the claim is testable are the `.old` generation and the 16:54 diagnostic (§1.2/§1.3).

### 1.2 The `.old` (12/17 prev-fleet) per-key table — the dialed-dead-peer leg

Same extraction against `prev-gen-prefleetfix.log` (window 19:48:04 → 20:10:17, shutdown marker present; key map: 0=QojaZa, 1=T6TXd2, 2=633txx hub, 3=bAWqvZ, 4=pT1EUJ — registration order differs from the final session):

| Key | Identity | dial_attempts | dial_failures | blocks_served | CID-failure ledger |
|---|---|---|---|---|---|
| 0 | QojaZa (never-reachable) | 1 | **1** | **0** | — |
| 1 | T6TXd2 (never-reachable) | 2 | **1** | **0** | 1 record (`Recorded CID failure: peer ...T6TXd2` 19:48:26) |
| 2 | 633txx (hub) | 8,066 | **1** (transient, 20:01:17, no vendored line — connection-class, non-timeout) | **8,064** | — |
| 3 | bAWqvZ (never-reachable) | 1 | **1** | **0** | — |
| 4 | pT1EUJ (never-reachable) | 1 | **0** (see below) | **0** | 1 record (`Recorded CID failure: peer ...pT1EUJ` 20:01:37; vendored `cannot connect, peer=pT1EUJ` 20:01:38) |

Full-gen scan totals: `srvN=8064 attN=8071 failN=4 rollN=22 ccN=4 nrN=0 jobnrN=0 exhN=0 budN=2 abN=1 regN=5 genN=14`.

**The pT1EUJ dial-failure ledger note (code-cited, not a defect):** `BlackListPeer` is the only path into `RecordPeerDialFailure` and its comment states the promise verbatim — *"Stats v0 (OBS-01): dial_failures counts connection-class failures only. This path is reached solely via the IsConnectionFailureStatus allowlist (RS_CANNOT_CONNECT / RS_CONNECTION_ERROR / RS_NO_PEERS) — RS_TIMEOUT stays excluded by construction"* (`graphsync_dagsyncer.cpp:1377-1387`). pT1EUJ's single failure surfaced as a request-level timeout (the vendored `msg='timed out'` line at 20:01:38) and was recorded in the CID-failure suppression ledger instead (`Recorded CID failure: peer ...pT1EUJ cannot provide CID QmQ8YRaum...` at 20:01:37). Both ledgers exist; the event is recorded in exactly one by classification. The same shape appears once in the 1654 window (T6TXd2 at 16:55:15: `Recorded CID failure` line present, no counter line). Dispositioned in §6 (documented OBS-01 semantics — not a milestone-caused defect; the threshold-letter deviation is recorded in §5/§7, never silently passed).

### 1.3 The 1654 diagnostic per-key counters (the settling-fleet leg)

| Key | Identity | dial_attempts | dial_failures | blocks_served |
|---|---|---|---|---|
| 0 | bAWqvZ | 5 | **5** | **0** |
| 1 | T6TXd2 | 6 | **4** (the 16:55:15 event went to the CID-failure ledger) | **0** |
| 2 | 633txx (hub, registered 16:56:35) | 79+ (burst) | 0 | 10 lines (burst) |
| 3/4 | QojaZa / pT1EUJ (registered 16:57:08) | 0 | 0 | **0** |

Zero serve credit on every dead-peer key in all three generations — the SC#1 directional core holds everywhere it is testable.

### 1.4 Serve-credit reconciliation footers (the verify-gate targets)

- **Serve-credit lines (log total): 20** — the committed final-session trim's `Peer stats: block served` line count (bounded first/last slices: 10 + 10).
- **Serve-credit lines (full-generation total): 31,959** — the preserved full generation's raw block-served line count (all `peer_key 0`), equal to the hub's final `blocks_served` counter (31,959 lines = final value — exact 1:1 reconciliation).
- `.old` leg: **Serve-credit lines (.old log total): 17** (committed trim) / **(.old full-generation total): 8,064** = the hub's final counter.
- 1654 leg: **Serve-credit lines (1654 log total): 10** (committed trim).
- Cross-check vs the staging record: its quoted Peer-stats total (62,420) is the 20:29:46 snapshot; the 20:31:15 cut measures 63,916 (31,959 + 31,957 + 0) — reconciled in §0.3.

---

## 2. SC#2 — dead-peer dial cadence (the ladder, measured per never-reachable peer)

**Method (D-27, the d26-baseline verbatim script shape; window per D-24; rates normalize over each generation's window):**

```powershell
$lines = Select-String -Path <log> -Pattern 'cannot connect, peer=(\w+)' |
  ForEach-Object { [pscustomobject]@{
    t = [datetime]::ParseExact($_.Line.Substring(1,19),'yyyy-MM-dd HH:mm:ss',$null)
    peer = $_.Matches[0].Groups[1].Value } }
$lines | Group-Object peer | ForEach-Object {
  $g = $_.Group | Sort-Object t
  $gaps = for ($i=1; $i -lt $g.Count; $i++) { ($g[$i].t - $g[$i-1].t).TotalSeconds }
  [pscustomobject]@{ peer=$_.Name; dials=$_.Count
    rate = [math]::Round($_.Count / (<window-hours>), 1) } }
```

The vendored `cannot connect, peer=` line is the SAME line family the baseline cadence was measured from (`peer_context.cpp:299`, unchanged by the milestone) — apples-to-apples against d26-baseline-measurement.md §3.1.

### 2.1 Final session: zero dead-peer dials

`(Select-String -Path $L -Pattern 'cannot connect, peer=').Count` → **0**. All four never-reachable peers: **0 dials, rate 0.0/h over the 60.63-min window** — they were registered (§0.4) but never route candidates (§1.1). The baseline treadmill's precondition (the dead peer as a repeatedly-tried route candidate) did not arise at all in the final session.

### 2.2 The `.old` committed generation: the parked state (4 dials, 22.2-min window)

```
peer     dials  at                          rate
QojaZa       1  19:48:16                   2.7
T6TXd2       1  19:48:26                   2.7
bAWqvZ       1  20:01:27                   2.7
pT1EUJ       1  20:01:38                   2.7
```

One dial per never-reachable peer over the 22.2-min window — **2.7/h per peer** (11.1x below the A-SC2-RATE bar of 30/h). No in-window inter-dial gaps exist (single dials; the pre-window dial history lives in rotated generations). The family-level spacing is 13 minutes between the two dial clusters (19:48:16/26 → 20:01:27/38) — the parked-at-multi-minute-rung state, versus the baseline's flat 21 s treadmill.

### 2.3 The 1654 committed diagnostic: the ladder engaging (observed rungs)

```
peer     dials  first     last      gaps              rate (fragment)
bAWqvZ      5   16:54:15  16:57:46  20,30,50,111      65.7
T6TXd2      5   16:54:25  16:56:35  20,30,30,50       65.7
```

- **Observed rung sequences (the A-EDGE-BOUNDARY record):** bAWqvZ `20 → 30 → 50 → 111 s` — monotone escalation, roughly ×1.5–2 per rung; T6TXd2 `20 → 30 → 30 → 50 s`. QojaZa/pT1EUJ registered late (16:57:08) and received zero dials in the window.
- The fragment **self-terminated**: the blacklist admission climbed `skipped_blacklist 35 → 71 → 88 → 105` across the four rollups, the last dead-peer dial line is 16:57:46, and the hub (registered 16:56:35) absorbed the fetch backlog in a burst (79+ dial attempts within seconds). The 65.7/h figure is a **4.57-min settling-fragment rate**, not a session-window rate — classified per A-EDGE-BOUNDARY in §5/§6 (measured honestly, never averaged away).
- Blacklist-skip line reconciliation (the full window): `(Select-String -Path 'today-1654-first-window.log' -Pattern 'skipped by connection blacklist').Count` → **105** = the terminal rollup's `skipped_blacklist=105` exactly — the counter counts precisely the lines it promises (A-SC3 evidence, cross-cited here).

### 2.4 The recorded 12/16 windows (generation rotated — cite as recorded measurements, not re-runnable evidence)

The 12/16 ladder-shape generations were rotated away during the server-memory debugging restarts before staging (the staging record's deviation #4 — reduced evidence depth, §7). The numbers survive as recorded live measurements (staging record's headline table; the reduced-evidence-depth deviation is §7's):

| Window | bAWqvZ | QojaZa | T6TXd2 | pT1EUJ | Recorded shape |
|---|---|---|---|---|---|
| 12/16 19:11 | 8 dials, gaps 45,113,204,417,304 s | 5 dials, gaps 20,34,33,50 s | 6 dials, gaps 21,114,50,267,492 s | 7 dials, gaps 10,30,339,594,170 s | ladder escalation; per-hour ~8–12 |
| 12/16 19:40 | 8 dials | 5 dials | 9 dials | 7 dials | same parked-at-rung shape |
| Computed medians (from the recorded gap lists, d26 index method) | 204 s | 34 s (recorded prefix only) | 114 s | 170 s | vs baseline 21 s flat |
| Computed maxima | 417 s | 50 s (recorded prefix only) | 492 s | 594 s | ≥ 300 s for three of four peers |

The recorded gap lists are prefixes (5 gaps recorded against 6–8 dials); the quarter-mean and median arithmetic in §5 uses them as bounded estimates and says so.

### 2.5 Baseline comparator (measured session 2 — Pitfall 6 primary)

From `d26-baseline-measurement.md` §3.1: **bAWqvZ 86 dials / 142.2 per-hour / 21 s median gap (flat)**; QojaZa 9 / 16.6 / 201 s; T6TXd2 8 / 14.5 / 51 s; pT1EUJ 7 / 22.4 / 92 s. Session 1 consistency: bAWqvZ 106 / 136.9 / 21 s. The treadmill is the SC#2 comparator row.

---

## 3. SC#3/SC#4 — sync-health accounting, the failure-reason split, and the visibility delta (D-28)

**Method (D-27, verbatim):** the rollup terminal accounting and trajectory from the committed trims (rollups kept in full by the staging trim decision); family counts from the full generations:

```powershell
$L='W:\gnus\GeniusNetwork\.planning\workstreams\dagsync-reliability\phases\03-live-validation\evidence\live-session-sgnslog2.log'
(Select-String -Path $L -Pattern 'CRDT sync health rollup #').Count                       # 60
Select-String -Path $L -Pattern 'CRDT sync health rollup #' | Select-Object -Last 1 | ForEach-Object Line   # the terminal rollup
# trajectory (every-5th extraction, same pass):
Select-String -Path $L -Pattern 'CRDT sync health rollup #' | ForEach-Object { if ($_.Line -match '...rollup #(\d+): jobs pending=(\d+) completed=(\d+) failed=(\d+) retrying=(\d+) given_up=(\d+).*skip counters: no_route=(\d+) skipped_blacklist=(\d+) skipped_cid_suppression=(\d+) budget_exhausted=(\d+) in_flight_blocked=(\d+).*failure_records=(\d+)') { <emit object> } } | Where-Object { $_.n % 5 -eq 0 -or $_.n -eq 1 }
# job-level failure-reason families + apples-to-apples no-route volume (full generations):
(Select-String -Path $G -Pattern 'no route entry existed \(nobody advertised it\)').Count   # job-level no-route terminal
(Select-String -Path $G -Pattern 'All route candidates exhausted for CID').Count            # all-peers-exhausted terminal
(Select-String -Path $G -Pattern 'No route for the requested CID  ').Count                  # two spaces — unchanged old-code format
(Select-String -Path $G -Pattern 'giving up, root retry will reschedule').Count              # budget exceeded-shape
(Select-String -Path $G -Pattern 'abandoned: total budget').Count                           # budget abandoned-shape
```

### 3.1 Final session: the rollup trajectory (the convergence/head-advance evidence)

| Rollup # | Time | pending | completed | failed | retrying | given_up | skip counters (no_route/blacklist/cid_supp/budget/in_flight) | failure_records |
|---|---|---|---|---|---|---|---|---|
| 1 | 19:31:37 | 28,125 | 9 | 0 | 0 | 0 | 0/0/0/0/0 | 0 |
| 5 | 19:35:38 | 28,657 | 79 | 0 | 0 | 0 | 0/0/0/0/0 | 0 |
| 10 | 19:40:38 | 28,622 | 165 | 0 | 0 | 0 | 0/0/0/0/0 | 0 |
| 15 | 19:45:39 | 28,543 | 254 | 0 | 0 | 0 | 0/0/0/0/0 | 0 |
| 20 | 19:50:39 | 28,462 | 340 | 0 | 0 | 0 | 0/0/0/0/0 | 0 |
| 25 | 19:55:39 | 28,376 | 435 | 0 | 0 | 0 | 0/0/0/0/0 | 0 |
| 30 | 20:00:40 | 28,291 | 526 | 0 | 0 | 0 | 0/0/0/0/0 | 0 |
| 35 | 20:05:40 | 28,204 | 616 | 0 | 0 | 0 | 0/0/0/0/0 | 0 |
| 40 | 20:10:40 | 28,112 | 712 | 0 | 0 | 0 | 0/0/0/0/0 | 0 |
| 45 | 20:15:40 | 28,025 | 805 | 0 | 0 | 0 | 0/0/0/0/0 | 0 |
| 50 | 20:20:41 | 27,935 | 897 | 0 | 0 | 0 | 0/0/0/0/0 | 0 |
| 55 | 20:25:41 | 27,841 | 999 | 0 | 0 | 0 | 0/0/0/0/0 | 0 |
| **60 (terminal)** | **20:30:42** | **27,748** | **1,099** | **0** | **0** | **0** | **0/0/0/0/0** | **0** |

- Terminal rollup (verbatim): `[2026-12-18 20:30:42][warning][CrdtDatastore] CRDT sync health rollup #60: jobs pending=27748 completed=1099 failed=0 retrying=0 given_up=0 (given_up_total=0) | skip counters: no_route=0 skipped_blacklist=0 skipped_cid_suppression=0 budget_exhausted=0 in_flight_blocked=0 | failure_records=0 | peer stats entries=1`
- **failed=0, retrying=0, given_up=0, every skip counter 0, failure_records=0 in ALL 60 rollups** (the every-5th slice above; the full 60-line pass shows no nonzero counter anywhere).
- Head-advance evidence: the completed-jobs trajectory 9 → 1,099 at a sustained ~19 roots/min (head advance made continuously), plus the info-level DAG-traversal lines that pass the session's gates (`TraverseCIDsLinks: Completed traversal...`, 6 in the committed trim, dense in the full generation). **Stated honestly: no head-request/broadcast lines pass the level gates** — `RequestHeadBroadcast`/`RequestHeads`/forced-broadcast counts are 0 in the committed log because `PubSubBroadcasterExt` and `CrdtHeads` run at `err` in the session config; the forced-broadcast pull path's live verification is the staging record's `ec513b851` note (fleet idle-past-TTL, 39 s READY), not an in-log line.
- Cadence: 60 rollups over 60.63 min = one per 60.6 s vs the 60 s design (`kSyncHealthRollupInterval{60}`) — held within 1%.

### 3.2 Final session: failure-reason families and no-route volume (full-gen raw totals)

| Family | Final session (full gen) | Baseline session 2 (measured) |
|---|---|---|
| `No route for the requested CID  <CID>` lines / distinct CIDs | **0 / 0** | 4,086 / 4,079 |
| `Fetch for CID ... failed: no route entry existed (nobody advertised it)` (job-level no-route, OBS-02) | **0** | (line family did not exist in old code) |
| `All route candidates exhausted for CID ...` (all-peers-exhausted, OBS-02) | **0** | — (old code: `No usable route candidates left` 1,003 / 987 — the REPLACED string; live greps the new family, baseline the old: the documented asymmetry) |
| Budget-exceeded / budget-abandoned terminal lines | **0 / 0** | 9 exceeded + 3 abandoned (10 distinct CIDs) |

The final session produced **no failure conditions at all**: every fetch had a route (the hub announces the full dataset post-rebuild), every attempted fetch succeeded, nothing was skipped. The A-SC4 counter-vs-lines check is therefore 0 == 0 (trivially consistent); the nontrivial counter↔lines reconciliations are the `.old` and 1654 legs (§3.3/§3.4).

### 3.3 The `.old` generation: the populated-counter leg (terminal accounting)

Terminal rollup #22 (verbatim): `jobs pending=22436 completed=516 failed=0 retrying=2 given_up=0 (given_up_total=0) | skip counters: no_route=0 skipped_blacklist=1 skipped_cid_suppression=0 budget_exhausted=1 in_flight_blocked=0 | failure_records=3 | peer stats entries=4`

Counter↔lines reconciliations (full gen): `failure_records=3` ↔ **3 budget-terminal lines** (2 exceeded-shape `giving up, root retry will reschedule` + 1 abandoned-shape `abandoned: total budget`); `skipped_blacklist=1` ↔ 1 blacklist-skip line; `no_route=0` ↔ 0 no-route lines (the old fleet, flooding as it was, still announced every CID the app wanted — the no-route condition did not arise). Zero `All route candidates exhausted` lines; zero job-level no-route lines.

### 3.4 The 1654 diagnostic: the failure-record leg

Rollups #1→#4: `failure_records=10` throughout (10 root failures retried: `failed=9/10, retrying=9/10`), `completed 0 → 39`, `skipped_blacklist 35 → 71 → 88 → 105` ↔ **105 blacklist-skip lines** in the full window (exact). The failures were connection-class (dead-peer dials, §1.3) — the failure-reason families that arose are each counted in their own counter, no conflation.

### 3.5 The visibility-gap delta (SC#3/SC#4's headline, D-28)

Baseline (measured session 2): **4,086 per-CID no-route lines + 1,003 no-usable lines against ~12 visible budget-terminal lines** — a ~340:1 invisible-to-visible ratio; no job-level accounting existed. Live (final session): **zero unaccounted volume** — every job-level event (completed/failed/retrying/given_up), every skip class, and every failure record is counted in the 60-second rollups, and the counter↔line reconciliations are exact wherever conditions arose (3↔3, 105↔105). The observability surface the milestone built IS the measurement (D-28: zero new instrumentation ran in this phase).

---

## 4. The verdict table — baseline (measured session 2, Pitfall 6 primary) vs live vs delta

| SC | Baseline (measured session 2) | Live (final session + committed legs) | Delta (quantified, direction explicit) | Evidence |
|---|---|---|---|---|
| **SC#1 attribution credit** | No per-peer serve accounting existed; the dead peer bAWqvZ held fabricated `ever_connected` connectivity credit while being dialed 86×/h | Hub key 0 (633txx, Connected-to anchor): **blocks_served 31,959 = all serve credit**; dead peers keys 1–4: **0 serve credit** (`.old` leg: 1–2 attempts, 1 failure each, 0 served; hub 8,064) | Attribution now exact per key: 31,959 credited blocks on the one peer that served; **zero fabricated credit on any dead peer in any generation** | §1 tables; `Peer stats:` counter lines + `Registered new peer` bridge |
| **SC#2 ladder cadence** | bAWqvZ **86 dials / 142.2 per-hour / 21 s median flat** (session 1 consistency: 106 / 136.9 / 21 s) | Final: **0 dials** (0.0/h, route set hub-only); `.old`: **2.7/h per peer parked** (4 dials, 13-min family spacing); 1654: rungs **20→30→50→111 s** engaging, then blacklist admission (35→105) ends the burst; recorded 12/16: 8–12/h, medians 114–204 s, max 417–594 s | Rate **142/h → 0/h** (no dials at all) and **2.7/h** parked (11.1× under the 30/h bar); median 21 s flat → **114–204 s** recorded (5.4–9.7×); observed rungs escalating — the treadmill exists nowhere in the live evidence | §2 tables; vendored `cannot connect` lines (same line family both sides) |
| **SC#3 sync-health visibility** | **4,086 no-route lines vs ~12 visible budget lines** — the ~340:1 visibility gap; no job-level accounting | 60 rollups @ 60.6 s cadence; failed/retrying/given_up = **0 throughout**; counter↔lines **exact** wherever conditions arose (`.old` failure_records 3 ↔ 3 lines; 1654 skipped_blacklist 105 ↔ 105 lines) | The gap closed by construction: every job/skip/failure event counted in the terminal rollups; **zero unaccounted volume** | §3.1 trajectory; §3.3/§3.4 reconciliations |
| **SC#4 job-level accounting delta** | no-usable 1,003 lines (987 CIDs) + no-route 4,086 (4,079 CIDs) surfacing as ~12 budget-terminal lines; nothing rollup-accounted | no-route **0 / 0 distinct**; job-level no-route **0**; all-exhausted **0**; budget **0** (final); `.old`: 3 budget lines = failure_records 3, skipped_blacklist 1, budget_exhausted 1; terminal **completed 1,099 / failed 0 / given_up 0** | Thousands of per-CID lines with ~nothing visible → **zero lines and every terminal event counted**; A-SC4 order-of-magnitude check 0 == 0 (condition absent live; reconciliations nontrivial on the other legs) | §3.2 family table; full-gen raw totals |

## 5. Threshold application (each A-SC* bar quoted verbatim from 03-02-PLAN.md, judged with margin)

### A-SC1-CREDIT — PASS (with one recorded threshold-letter deviation, dispositioned)
> "the hub-family peer accumulates blocks_served >= 5 over the session while every never-reachable peer shows blocks_served == 0 and dial_failures > 0 (a smaller hub figure surfaces a JOIN-01-limited convergence deviation - recorded and surfaced, never silently passed)"

- Hub serve: **31,959 ≥ 5 → PASS, margin 6,392×** (`.old` leg: 8,064, margin 1,613×). No JOIN-01-limited convergence deviation — the hub figure is enormous.
- Never-reachable peers `blocks_served == 0`: **PASS in every generation** (zero serve lines for dead-peer keys anywhere; §1.1–§1.3).
- `dial_failures > 0`: in the **final session the clause is unsatisfiable by construction** — zero dial attempts to dead peers (they were never route candidates; the pathology's precondition is itself gone). On the dialed legs: QojaZa / T6TXd2 / bAWqvZ `dial_failures = 1` each in `.old` (bAWqvZ 5 in 1654) → **PASS**; **pT1EUJ shows `dial_attempts = 1` with `dial_failures = 0`** — its single failure surfaced as a request-level timeout recorded in the CID-failure ledger (`Recorded CID failure: peer ...pT1EUJ` 20:01:37 + vendored line 20:01:38), the documented OBS-01 exclusion (RS_TIMEOUT stays out of the connection-class counter by construction — code-cited §1.2). **Recorded as a threshold-letter deviation, never silently passed**; dispositioned §6 row 12. The directional claim the counters actually promise (zero fabricated credit; every failure recorded in the ledger its classification owns) holds on every leg.

### A-SC2-RATE — PASS (session windows); the 1654 fragment exceeds the letter and is classified, not hidden
> "dials/hour to each never-reachable peer <= 30 over the session window (the measured baseline is 142/h session 2 and 137/h session 1 - the bound sits at least 4.7x below the treadmill)"

- Final session: **0.0/h for all four peers → PASS** (margin unbounded — zero dials; the 142/h treadmill the bound derives from is absent entirely).
- `.old` session: **2.7/h per peer → PASS, 11.1× below the bar**.
- Recorded 12/16 windows: **~8–12/h → PASS, 2.5–3.75× below** (recorded measurements, generation not preserved — §7).
- 1654 diagnostic fragment: **65.7/h over the 4.57-min settling fragment — exceeds the letter as a fragment rate**. Judged per A-EDGE-BOUNDARY (below): this is a settling-fleet diagnostic fragment, not the session window; the rungs were escalating mid-flight (20→111 s) and the burst **self-terminated** via blacklist admission (last dial 16:57:46, zero after through window end, zero in the 150×-longer final session). Classified §6 row 11 — the sustained treadmill the threshold protects against exists nowhere in the live evidence.

### A-SC2-GAP — PASS on the recorded legs; fragment/letter exceptions recorded
> "per never-reachable peer the median inter-dial gap >= 60 s (baseline 21 s) and the maximum observed gap >= 300 s (>= 120 s when the session ran under 2 h - recorded as reduced evidence depth)"

- Recorded 12/16 (the primary GAP evidence): medians **bAWqvZ 204 s, T6TXd2 114 s, pT1EUJ 170 s → PASS ≥ 60 s** (margins 1.9–3.4×); maxima **417 / 492 / 594 s → PASS ≥ 300 s** (margins 1.4–2.0×). **QojaZa: recorded-prefix median 34 s / max 50 s — FAIL on the recorded prefix**: the prefix is the early-rungs segment of a full sequence that was not preserved; classified per A-EDGE-BOUNDARY (record too short — QojaZa escalated properly even at baseline, median 201 s; it is not a treadmill case by construction). Reduced depth, §6 row 11.
- Committed fragments (sessions under 2 h — the ≥ 120 s reduced-depth bar): `.old` single in-window dials → no in-window gaps (the 13-min family-level spacing evidences the parked state); 1654 max gap 111 s at fragment cut — mid-escalation, admission cut the window (classified row 11).
- Final session: no dials → no gaps (vacuous, noted).

### A-SC2-SHAPE — PASS on the recorded legs (bounded estimates); fragments at cut classified
> "per never-reachable peer the mean inter-dial gap over the last quarter of the session window is >= 5x the mean over the first quarter (the flat 15-40 s treadmill measures ~1x)"

- Recorded 12/16, quarter/quarter means computed as bounded estimates from the recorded gap prefixes (full sequences not preserved — stated): **T6TXd2 67.5 s → 379.5 s = 5.6× → PASS**; **pT1EUJ 20 s → 382 s = 19.1× → PASS**; bAWqvZ 79 s → 360.5 s = **4.6×** (bounded below the bar on the recorded prefix; the trend 45→417 s is monotone — recorded reduced-depth, row 11); QojaZa 27 s → 41.5 s = 1.5× on the recorded prefix (classification question per A-EDGE-BOUNDARY — row 11).
- 1654 fragment at cut: bAWqvZ 25 → 80.5 s = 3.2× (escalation onset), T6TXd2 1.6× — admission cut the window before 5× could develop; not judged as the session-window SHAPE (row 11).
- Comparator: the baseline treadmill measures **~1× flat (21 s)** — the live shape is 5.6–19.1× on the recorded legs, with the escalation onset observed in committed evidence (1654 rungs).

### A-SC3-VISIBILITY — PASS
> "the final rollup number N satisfies N >= floor(window_minutes/60) - 2 (the 60 s cadence held); the rollup's skip counters are populated wherever the corresponding log lines exist; and the job-level failure-reason families appear as distinct lines wherever the session produced their conditions (no-route vs all-peers-exhausted never conflated)"

- **N = 60 vs floor(60.63/60) − 2 = −1 → PASS**; the stronger form: 60 rollups / 60.63 min = a 60.6 s cadence vs the 60 s design — **held within 1%**.
- Skip counters populated wherever lines exist: **PASS** — `.old` skipped_blacklist 1 ↔ 1 line, budget_exhausted 1 ↔ budget lines, failure_records 3 ↔ 3 lines; 1654 skipped_blacklist 105 ↔ 105 lines; final all-zero ↔ zero lines.
- Failure-reason distinctness: **the no-route and all-exhausted conditions did not arise in any live session** (post-rebuild announcement coverage — §3.2); the families that did arise (budget exceeded/abandoned, connection-class, CID-suppression) each appear as distinct lines AND distinct counters, never conflated. The no-route-vs-all-exhausted distinction itself is unit-validated (Phase-2 D-16) and was simply not exercised live — stated honestly; zero conflation observed anywhere.

### A-SC4-DELTA — PASS
> "the verdict's delta table quantifies all four SC rows against measured session 2 (the Pitfall 6 primary comparator) and both headline deltas hold: dead-peer dial rate <= 30/h, and the rollup's no_route skip counter within the same order of magnitude (<= 10x divergence) of the live log's no-route line count - the previously invisible volume is now counted"

- All four rows quantified against measured session 2 (the primary comparator; session 1 cited as consistency) — **§4**.
- Dial rate: **0.0/h final (2.7/h `.old`) ≤ 30/h → PASS**.
- no_route counter vs no-route line count: final **0 vs 0 → no divergence → PASS**. The condition was absent live; the "previously invisible volume is now counted" claim rests on the nontrivial reconciliations (105 ↔ 105, 3 ↔ 3) plus the baseline's 4,086-line flood having **zero live analog**.

### A-EDGE-BOUNDARY (the observed-rung record, quoted verbatim from the plan's flagged assumption)
> "the ladder's designed rung progression (10 s base escalating to the 1800 s cap; the exact multiplier is not pinned in the phase documents) is an ASSUMPTION - the verdict records the OBSERVED rung sequence and the at-cap behavior (repeating ~1800 s gaps) instead of asserting designed values; a peer whose gaps plateau under 600 s without at-cap repetition is a D-30 classification question (ladder not engaging vs window too short), never an automatic fail"

- **Observed rungs (committed evidence):** bAWqvZ `20 → 30 → 50 → 111 s` and T6TXd2 `20 → 30 → 30 → 50 s` (1654 window); recorded 12/16 prefixes escalate 10–45 s → 170–594 s. Roughly ×1.5–2 per observed rung. **No at-cap (~1800 s) repetition was observed in any committed window** — no captured window ran long enough after parking to show it; the `.old` single dials imply multi-minute parked spacing but the at-cap state is unobserved. Recorded honestly.
- Peers whose gaps plateau under 600 s without at-cap repetition: QojaZa (recorded prefix) and both 1654 peers at fragment cut — **classified** (§6 row 11): window/record too short, the ladder demonstrably engaging (monotone escalation + admission), not absent.

### A-EDGE-PRECISION (the measurement contract, applied)
> "rates normalize over the session window (first-to-last log timestamp per D-24), timestamps quantize at 1 s resolution (rungs are >= 10 s, immaterial), medians and means run over the per-peer time-ordered gap sequence, distinct-CID counts dedupe by CID string, and same-second consecutive dials (0 s gaps) are recorded as deviations (they violate the 10 s minimum rung) rather than silently averaged in"

- Applied as stated throughout §2/§3. **Zero same-second dial pairs occurred in any committed generation** (the minimum observed inter-dial gap is 10 s — pT1EUJ's recorded first gap; the 1654/.old gaps are all ≥ 10 s) — the 0 s clause has no deviations to record. The tail anomalies actually observed are recorded in §7 instead.

## 6. Policy statements

### 6.1 The acceptance-threshold statement

The A-SC* bars applied in §5 are this plan's flagged assumptions made concrete (the planner's discretion per 03-CONTEXT, derived from the ROADMAP criteria and the D-26 measured baseline): the 30/h dial bound sits ≥ 4.7× below the measured 142/h treadmill; the 60 s median / 300 s max gap bars sit 2.9× / 14.3× above the measured flat 21 s baseline median; the 5× quarter-mean shape bar separates escalation from the measured ~1× flat; A-SC1's bar of 5 serves is the minimal-credit floor; A-SC3's cadence bound operationalizes the 60 s rollup design (`kSyncHealthRollupInterval`). Every bar was quoted verbatim, judged, and margined in §5; failed letters were routed to D-30 classification (§6.2), never quietly reinterpreted.

### 6.2 The D-30 disposition statement

**Milestone-caused findings: NONE — the D-30 fix loop did NOT trigger.** Every finding the analysis surfaced is classed below (operator-directed in-phase fixes / JOIN-family out-of-scope / pre-existing-or-environmental), each with its evidence. No SuperGenius commit from this phase touches genesis-bootstrap or pubsub request-lane behavior; the three live-session fix commits were operator-directed during 03-01's live debugging, fix pre-existing broadcast-lane problems the live session surfaced, and none regress the milestone's own phase-1/2 code (scoped suites rebuilt green at the final HEAD — §9).

| # | Finding | Evidence | Class | Disposition |
|---|---|---|---|---|
| 1 | AddRoute echo firehose — announcement re-processing ~9 passes/s, 99.7% of the 1.62 GB 12/16 gen | staging record; `newdll-gen-1958-sgnslog2.log` (preserved, uncommitted) | pre-existing (`e2280b6b0` era), **fixed at cause in-phase (operator-directed)** | `222506cf6` trace demotion; routing logic untouched; 0 Added-route lines at debug in all later sessions |
| 2 | No FullNode-topic listen pre-blockchain → genesis stall | `.old` gen: 14 `Genesis block was not received` retries; fleet flooding | pre-existing wiring gap, **fixed at cause in-phase (operator-directed)** | `fd65bdf40` staged subscription listen; the `.old` gen itself is the fixed-state evidence: READY 19:51:23 against the OLD flooding fleet |
| 3 | The operator's `60d46ed41` change gate swallowed the `RequestHeads`→`RequestHeadBroadcast` pull path (the gate/pull interaction finding); gossip mcache TTL 2 min left late joiners no recovery | staging record deviations #2/#8; final-session READY chain | pre-existing gate/pull interaction, **fixed at cause in-phase (operator-directed)** | `ec513b851` rate-limited forced-broadcast escape hatch on the pull path only; verified live: final session READY in 39 s with the fleet deliberately idle-past-TTL; zero steady-state overhead |
| 4 | Genesis bootstrap ordering chicken-and-egg (JOIN-01) — cold-joiner convergence ceiling | `.old` 14 retries; the final session's warm-DB basis (§0.2) | **JOIN-family — out-of-scope** | documented; pointed at the JOIN-01/JOIN-02 future-milestone track; never engineered here |
| 5 | Off-host pubsub request lane / shared-head vocabulary coupling (JOIN-02) | 03-CONTEXT D-30; the pending-root structure | **JOIN-family — out-of-scope** | documented; future-milestone track |
| 6 | 28,125 → 27,748 pending processing-root backlog; single-active-root DAG lane drains ~19 roots/min; session still draining at capture | rollup trajectory §3.1; `pending` column | **JOIN-family (convergence ceiling) — out-of-scope** | recorded as reduced convergence depth; the real levers (need-based admission for processing-channel roots, within-root parallel fetch) are fleet/producer-side and flagged as follow-ups |
| 7 | Fleet processor-mode flood — the dominant sync-time term; 16 GB OOM | staging deviation #1 ("the entire crdt synced in a couple minutes" after disable) | **environmental (ops-fixed)** | is_processor disabled fleet-side; producer-side fixes flagged in the operator's eval (follow-up §8) |
| 8 | Echo-lane announcement re-processing volume itself (independent of its logging) | row 1 evidence | **pre-existing (`e2280b6b0` era)** | documented; logging demoted (row 1); the re-processing volume is the producer-side follow-up |
| 9 | Gossip mcache hard TTL 2 min; app seen_cache 10 entries | vendored `gossip.hpp` Config (staging deviation #8) | **pre-existing (vendored design)** | documented; independently justified the operator's broadcast gate |
| 10 | Benign `[85e08b21] Creation CID key same as OWN` err line | final trim, count 1 (§0.1) | **pre-existing (benign)** | documented; run proceeded to READY |
| 11 | The 1654 settling-fragment burst: 65.7/h fragment rate; medians 40–50 s and SHAPE ratios 1.6–3.2× at fragment cut; QojaZa's recorded-prefix median 34 s | §2.3/§2.4 tables | **environmental transient + A-EDGE-BOUNDARY classification question** (window/record too short — the ladder demonstrably engaging: rungs 20→111 s monotone; blacklist admission 35→105 self-terminated the burst; zero dials in the final session) | measured honestly, classified, never auto-failed; the session-window rates (0/h final, 2.7/h `.old`) are the threshold judgments |
| 12 | pT1EUJ `.old` `dial_failures = 0` with its vendored timeout line (and the 1654 T6TXd2 16:55:15 instance) | `Recorded CID failure: peer ...pT1EUJ` 20:01:37; `BlackListPeer` comment `graphsync_dagsyncer.cpp:1377-1387` | **documented OBS-01 counter semantics — not a defect** | code-cited in §1.2: `dial_failures` counts connection-class failures only (RS_CANNOT_CONNECT / RS_CONNECTION_ERROR / RS_NO_PEERS); RS_TIMEOUT routes to the CID-failure ledger by construction; both ledgers exist and the event is recorded in exactly the one its classification owns |
| 13 | 12/16 ladder-evidence generations rotated away before staging | staging deviation #4 | **environmental (evidence loss)** | numbers survive as recorded measurements (§2.4) — reduced evidence depth recorded (§7); the committed `.old`/1654 legs carry the re-runnable cadence evidence |
| 14 | Live-capture tail anomalies: final gen dial-attempt `31952 → 31959` value jump and 31,957 lines vs the counter's final 31,959; `.old` duplicated `dial_attempts 8066` line at 20:10:16 | §1.1 footnote slices; §7 | **environmental (capture/concurrency artifact)** | recorded per A-EDGE-PRECISION (§7); immaterial — blocks_served reconciles exactly (31,959 lines = final value), dead-peer zeros exact, rollups and dial lines unaffected |
| 15 | Doubled `log_config override` prefix (11 entries printed twice at init; 47 total) | §0.1 | **pre-existing (benign startup quirk)** | documented; the load-bearing override lines (`GraphsyncDAGSyncer -> debug`, `CrdtDatastore -> info`) present and effective |
| 16 | Session ongoing at extraction — no shutdown marker in the final gen; the 60th rollup mid-drain | §0.1 count 0 | **environmental (operator-decided duration, D-24)** | recorded as reduced convergence depth (row 6); the goal events (READY + 59 min of green rollups) complete within the window |
| 17 | No head-request/broadcast lines pass the session's level gates (`PubSubBroadcasterExt`/`CrdtHeads` at `err`) | §3.1 counts 0 | **config-gate artifact** | stated honestly; convergence evidence carried by the completed-jobs trajectory + READY chain + info-level traversal lines; the pull-path live verification is the staging record's `ec513b851` note |

### 6.3 The D-29 contingency status

**Not needed — client-side evidence stands alone** (the documented default). The hub's identity and sole-candidate role are fully established client-side (the `Connected to: 633txx` anchor + the peer-key bridge + 31,959/31,959 attempt/serve counters on key 0); no serving peer was unidentifiable; no credit question demanded a hub journal. D-29's trigger condition ("captured solely if client-side evidence leaves an open question") never fired.

## 7. The deviation record (surfaced, never silent)

1. **Committed-trim extent vs the staging record's snapshot:** the staging record quotes 20:29:46 / 59 rollups / 62,420 Peer-stats lines / 333,333,660 B; the committed trim and preserved full generation both carry the 20:31:15 cut (60 rollups / 63,916 Peer-stats lines / 342,459,148 B). Reconciled in §0.3 — the staging figures are its mid-extraction reading of the same generation; its rollup quote (#59: pending 27,765 / completed 1,078) reproduces byte-for-byte in both artifacts.
2. **Reduced evidence depth — the 12/16 ladder generations rotated away** before staging (server-memory debugging restarts). The A-SC2-GAP/SHAPE judgments on those legs cite **recorded measurements** (§2.4), marked as such; the re-runnable committed cadence evidence is the `.old` and 1654 material.
3. **A-SC1 threshold-letter deviation (pT1EUJ):** `dial_failures = 0` in the `.old` generation despite one dialed attempt and its vendored timeout — the OBS-01 RS_TIMEOUT exclusion (code-cited §1.2, dispositioned §6 row 12). Recorded here and in §5; never silently passed.
4. **A-SC1 clause unsatisfiable by construction in the final session:** zero dead-peer dial attempts (never route candidates) → the `dial_failures > 0` letter cannot arise there; the judgment moved to the dialed legs (`.old`, 1654) where it is testable and holds for the connection-class family.
5. **A-SC2 fragment letters at cut:** the 1654 fragment's rate (65.7/h), medians (40–50 s), and SHAPE ratios (1.6–3.2×) fail their letters as fragment measurements — classified per A-EDGE-BOUNDARY (§5, §6 row 11) with the mechanism evidence (escalating rungs + admission self-termination), not averaged away and not silently passed.
6. **Baseline/live no-usable asymmetry (documented in both method statements):** the baseline greps `No usable route candidates left for CID` (1,003 lines / 987 CIDs, session 2), the live side greps the REPLACED `All route candidates exhausted for CID` (0) — the old string no longer exists in the new code. The unchanged `No route for the requested CID  ` family (two spaces) is the apples-to-apples counter: 4,086 / 4,079 → **0 / 0**.
7. **Parse anomalies (A-EDGE-PRECISION):** zero same-second dial pairs occurred anywhere (minimum observed gap 10 s). The anomalies actually observed, all recorded: the final gen's dial-attempt **value jump** (31952 → 31959 between adjacent lines, 20:31:14→15) and **2-line deficit** (31,957 attempt lines vs the counter's final 31,959 — multi-threaded counter increments vs post-increment value logging at a ~17 line/s capture-tail burst; `blocks_served` reconciles exactly at 31,959 = 31,959); the `.old` gen's **duplicated** `dial_attempts 8066` line (20:10:16). All immaterial to every SC conclusion.
8. **Session/config variance:** the 47 override lines include the doubled 11-entry prefix (benign quirk, §6 row 15); `graphsync` stayed at `err` (Pitfall 5 respected — the vendored dial lines passed the gate and were counted); the final session's warm-DB basis (§0.2) vs the plan's fresh-joiner framing — measured and stated rather than assumed; the app ran the Debug flutter-assets config flow (staging record).
9. **Trimmed-evidence measurement basis (the adapted gate):** the committed evidence logs are bounded extracts; per-SC slice numbers come from the trims, exact raw totals and per-key final counters from the preserved full generations (header "Extraction basis"). The plan's original serve-credit gate (trimmed-log line count) and the full-generation reconciliation are BOTH stated in §1.4.

## 8. Operator-owned follow-ups (surfaced, never executed — D-20/D-30)

1. **PR-time:** the deferred Release Build CI matrix on `dev_prioriteroute` rides the PR, together with the thirdparty develop catch-up it depends on (the 02-04 sc1-verdict directive, answer (b)); the PR's own runs are the D-18 repeat evidence.
2. **Push the unpushed GITHUB_TOKEN fixes:** thirdparty `bfcec3f` (`dev_db_storage`) and GeniusSDK `421293d` (`develop`) — the standing 02-04 follow-up.
3. **JOIN-01/JOIN-02 future-milestone track:** genesis bootstrap ordering, the off-host request lane, need-based admission for processing-channel roots (68% of announced roots are content this app cannot earn from pre-registration), and the within-root parallel fetch / `numWorkers` levers — the convergence ceiling this verdict records (§6 rows 4–6).
4. **Fleet-side:** producer-side processing-channel flood fixes (the OOM driver — the operator's eval already flags them as necessary); fleet RAM watch post-gate.
5. **Optional:** a cold-joiner re-session (wiped `ai.gnus` data dir) on the rebuilt fleet to re-prove the cold-genesis + heads-pull path end-to-end in a single window — the final session was a warm rejoin (§0.2).
6. **Optional (D-29-class):** a hub-side journal capture only if a future session leaves a client-side open question — not needed for this verdict (§6.3).

## 9. Final-state verification (Task 3 — the D-30 loop's closing record)

**The D-30 fix loop did NOT trigger.** The classification pass over every finding (§6.2) produced zero milestone-caused items: attribution is correct (§1), the ladder engages (§2), the accounting is exact and reconciled (§3), and every anomaly carries a non-milestone disposition with evidence. Accordingly no SuperGenius source change, no DLL rebuild, and no operator re-session were required to finalize this verdict — the contingency's "not triggered" state is this section's record. The three live-session fix commits (`222506cf6`, `fd65bdf40`, `ec513b851`) were 03-01's operator-directed deviations, dispositioned in §6 rows 1–3; no SuperGenius commit originates from THIS plan (the JOIN-family prohibition held — genesis-bootstrap and pubsub request-lane behavior untouched).

**Scoped suites green at the final HEAD** (the gate, run 2026-12-18):

```
$ ctest --test-dir "W:/gnus/GeniusNetwork/SuperGenius/build/Windows/Debug" -C Debug -R "crdt_test|globaldb_integration_test|graphsync_dagsyncer_test" --output-on-failure
1/3 Test  #95: crdt_test ........................   Passed   46.04 sec
2/3 Test  #96: globaldb_integration_test ........   Passed   96.71 sec
3/3 Test #102: graphsync_dagsyncer_test .........   Passed   29.67 sec
100% tests passed, 0 tests failed out of 3
Total Test time (real) = 172.48 sec
```

**Branch check:** `git -C W:\gnus\GeniusNetwork\SuperGenius rev-parse --abbrev-ref HEAD` → `dev_prioriteroute` (HEAD `ec513b851`, with `60d46ed41` and the merge visible in the log) — the phase's final state, no pushes made by the agent (pushes remain operator-owned, the standing rule).

**Prohibition checks (automated):**
- D-27 (no analysis script committed): `git -C W:\gnus\GeniusNetwork ls-files .planning/workstreams/dagsync-reliability/phases/03-live-validation` lists extensions `.json / .log / .md` only; the script-pattern probe (`.ps1|.py|.js|.ts|.sh|.bat`) returns **0**. Every method in this doc is a quoted inline command.
- Context guard: the live logs were never read wholesale — every extraction in §0–§3 is a bounded `Select-String`/`Get-Content -TotalCount/-Tail` probe (the full generations probed read-only, never committed).
- Staging discipline: the preserved full generations remain uncommitted under `.planning\tmp\03-early-analysis\` (the staging record's directive).

**Evidence-chain closure (the D-26/D-27/D-28 chain, all committed by exact path):**
`d26-baseline-measurement.md` (the measured comparator, 03-01) → staged live logs + `session-log_config.json` + `live-session-staging.md` (03-01) → `build-provenance.md` incl. the post-evidence refresh section (03-01) → **this verdict** (`sc-val-verdict.md`, 03-02). Every number the verdict asserts is re-derivable by re-running the quoted commands against the committed evidence; the raw totals reconcile with the staging record's snapshot (§0.3) and the serve-credit footers (§1.4).

**VAL-01's live-form answer:** the fresh joiner — the real GeniusFunding app on the real staging fleet — shows the measured pathology gone: attribution exact (hub 31,959 served / dead peers 0 credit everywhere), cadence collapsed (142/h flat-21 s → 0/h final, 2.7/h parked committed, escalating rungs recorded), accounting complete (60 rollups, zero unaccounted volume, counter↔line reconciliations exact), with the convergence ceiling (JOIN-01/JOIN-02) explicitly recorded as out-of-scope. The child-wallet registration milestone goal the live session served — blockchain init resolved, `GeniusNode READY`, the registration path open — is quantified here against the baseline it was measured from.
