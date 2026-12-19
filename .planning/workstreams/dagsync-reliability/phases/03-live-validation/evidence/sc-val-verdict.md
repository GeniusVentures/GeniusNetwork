# SC Verdict: [one-line verdict statement — completed by Task 2] (VAL-01, live form)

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

<!-- gsd: task-1 core complete; Tasks 2-3 append the judgment, disposition, and final-state layers below -->
