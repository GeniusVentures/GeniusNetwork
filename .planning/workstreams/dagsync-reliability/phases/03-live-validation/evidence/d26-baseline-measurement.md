# D-26 Baseline: the measured investigation pathology (from the committed evidence copies)

**Plan:** 03-01 (Task 1 — tracer)
**Written:** 2026-12-16 (execution-time measurement; the primary comparator is session 2 — Pitfall 6)
**Evidence:** `evidence/baseline-session2-sgnslog2.log` (the 86-dial session), `evidence/baseline-session1-sgnslog2-old.log` (consistency check) — both committed at `7f01c40` "docs(03): preserve investigation baseline logs in phase evidence (D-26 early copy)". The sessions ran with the app's shipped `log_config.json` (GraphsyncDAGSyncer/CrdtDatastore gated at `"err"` — the error-level line families below are exactly what passed that gate).
**Purpose (D-26/D-27):** the apples-to-apples numbers the live deltas are measured against — measured from the COMMITTED copies under `evidence/` (never the AppData originals, which a single-generation rotation can destroy), with the documented numbers (86 dials/hour, 3,584 distinct-CID no-route, 1,292 no-usable, ~6 visible job failures) quoted as the reference fallback.

---

## 1. Found-state assertion (the comparator is intact — the ipfs-improve precondition pattern)

Both copies are git-tracked at the D-26 commit, and the six raw line-shape counts re-run at execution time reproduce the recorded values exactly (drift would mean the committed comparator is broken — stop-and-surface, never proceed):

```
$ git -C W:\gnus\GeniusNetwork ls-files .planning/workstreams/dagsync-reliability/phases/03-live-validation/evidence/baseline-session1-sgnslog2-old.log .planning/workstreams/dagsync-reliability/phases/03-live-validation/evidence/baseline-session2-sgnslog2.log
.planning/workstreams/dagsync-reliability/phases/03-live-validation/evidence/baseline-session1-sgnslog2-old.log
.planning/workstreams/dagsync-reliability/phases/03-live-validation/evidence/baseline-session2-sgnslog2.log

$ git -C W:\gnus\GeniusNetwork log --oneline -- .planning/workstreams/dagsync-reliability/phases/03-live-validation/evidence/baseline-session1-sgnslog2-old.log .planning/workstreams/dagsync-reliability/phases/03-live-validation/evidence/baseline-session2-sgnslog2.log
7f01c40 docs(03): preserve investigation baseline logs in phase evidence (D-26 early copy)
```

| Raw line shape (Select-String pattern) | Session 2 | Session 1 | Recorded expectation |
|---|---|---|---|
| dial lines — `cannot connect, peer=` | 110 | 133 | 110 / 133 |
| no-route lines — `No route for the requested CID` | 4,086 | 5,958 | 4,086 / 5,958 |
| no-usable lines — `No usable route candidates left for CID` | 1,003 | 4,570 | 1,003 / 4,570 |

## 2. Reference artifacts (carried from 03-RESEARCH §3, re-verified against the committed copies)

| Artifact | Committed copy | Size | Window (first/last log timestamps) | Role |
|---|---|---|---|---|
| Investigation log, session 2 | `evidence/baseline-session2-sgnslog2.log` | 1,159,636 bytes (~1,132 KB; 10,128 lines per 03-RESEARCH §3) | 2026-12-10 21:04:54 – 21:41:45 (0.61 h) | **PRIMARY comparator** (Pitfall 6) |
| Investigation log, session 1 | `evidence/baseline-session1-sgnslog2-old.log` | 2,154,739 bytes (~2,104 KB; 18,189 lines per 03-RESEARCH §3) | 2026-12-10 20:11:15 – 20:58:17 (0.78 h) | consistency check |

Both are early copies (D-26) of the old-package write-base originals under `C:\Users\Fuu\AppData\Roaming\com.geniusventures\geniusfunding\genius_sdk\` — the originals are expendable now; the committed copies are the comparator. The dial cadence is measured from the vendored graphsync logger's per-dial error line — sample, verbatim:

```
[2026-12-10 21:05:07][error][graphsync] cannot connect, peer=bAWqvZ, msg='timed out' state=1
```

That line family is emitted by the vendored layer (`thirdparty/ipfs-lite-cpp/ipfs_lite/ipfs/graphsync/impl/network/peer_context.cpp:299`, unchanged by this milestone) — the SAME line appears in the live session's log, so the baseline-vs-live dial comparison is genuinely apples-to-apples. The no-usable line family (`No usable route candidates left for CID`) is REPLACED in the new code by `All route candidates exhausted for CID` — the live side greps the new string, the baseline side the old one (a documented baseline/live asymmetry, 03-RESEARCH §4).

## 3. Measured numbers

### 3.1 Per-peer dial cadence (the SC#2 baseline)

Per-peer rows only — the raw all-peer total (110 / 133) is a cross-check row, NEVER a peer row (the PATTERNS warning):

| Peer (6-char identity) | Session 2 dials | Session 2 rate/hour | Session 2 median gap | Session 1 dials | Session 1 rate/hour | Session 1 median gap |
|---|---|---|---|---|---|---|
| **bAWqvZ** (the miscredited dead peer) | **86** | **142** (raw 142.2) | **21 s** | 106 | 137 (raw 136.9) | 21 s |
| QojaZa | 9 | 16.6 | 201 s | 8 | 13.2 | 90 s |
| T6TXd2 | 8 | 14.5 | 51 s | 8 | 12.9 | 271 s |
| pT1EUJ | 7 | 22.4 | 92 s | 10 | 22.2 | 52 s |
| 633txx (hub identity, transient) | — | — | — | 1 | (single dial — no rate/median) | — |
| All-peer total (cross-check) | 110 | | | 133 | | |

The headline pathology: bAWqvZ is dialed **86 times in 0.61 h (142 per-hour) on a flat 21 s median inter-dial gap** — the treadmill — while the sibling dead peers escalate properly (medians 51–271 s). Session 1 shows the same shape (106 dials / 137 per-hour / 21 s median gap) plus one transient dial to the hub identity (633txx at 20:41:30; a single dial has no rate/median and is reported as a count only).

### 3.2 No-route / no-usable volume and visible job failures

| Metric | Session 2 (primary) | Session 1 (consistency) |
|---|---|---|
| `No route for the requested CID  <CID>` lines / distinct CIDs | **4,086 / 4,079** | 5,958 / 5,944 |
| `No usable route candidates left for CID <CID>` lines / distinct CIDs | **1,003 / 987** | 4,570 / 4,015 |
| Visible job-failure lines (budget-exceeded family) | **12** (9 exceeded-shape + 3 abandoned-shape; 10 distinct CIDs) | 9 (6 exceeded + 3 abandoned; 6 distinct CIDs) |

The documented visibility gap, in measured form: the client log emitted thousands of per-CID no-route lines per session while only ~a dozen budget-terminal lines surfaced any job-level failure — the accounting deficit the milestone's sync-health rollup closes (SC#3/SC#4).

## 4. Method (D-27 — the one-off extraction, quoted verbatim; no analysis script is committed)

All quantification ran as inline PowerShell (Select-String with captures plus timestamp arithmetic) against the committed copies — the same commands 03-02 runs on the live log.

**Raw line-shape counts** (session 2 shown; session 1 identical with the session-1 path):

```powershell
(Select-String -Path 'W:\gnus\GeniusNetwork\.planning\workstreams\dagsync-reliability\phases\03-live-validation\evidence\baseline-session2-sgnslog2.log' -Pattern 'cannot connect, peer=').Count                    # 110
(Select-String -Path 'W:\gnus\GeniusNetwork\.planning\workstreams\dagsync-reliability\phases\03-live-validation\evidence\baseline-session2-sgnslog2.log' -Pattern 'No route for the requested CID').Count      # 4086
(Select-String -Path 'W:\gnus\GeniusNetwork\.planning\workstreams\dagsync-reliability\phases\03-live-validation\evidence\baseline-session2-sgnslog2.log' -Pattern 'No usable route candidates left for CID').Count  # 1003
```

**Per-peer dial cadence** (the 03-RESEARCH Code Examples script verbatim, path substituted; session 1 identical with the session-1 path):

```powershell
$lines = Select-String -Path 'W:\gnus\GeniusNetwork\.planning\workstreams\dagsync-reliability\phases\03-live-validation\evidence\baseline-session2-sgnslog2.log' -Pattern 'cannot connect, peer=(\w+)' |
  ForEach-Object { [pscustomobject]@{
    t = [datetime]::ParseExact($_.Line.Substring(1,19),'yyyy-MM-dd HH:mm:ss',$null)
    peer = $_.Matches[0].Groups[1].Value } }
$lines | Group-Object peer | ForEach-Object {
  $g = $_.Group | Sort-Object t
  $gaps = for ($i=1; $i -lt $g.Count; $i++) { ($g[$i].t - $g[$i-1].t).TotalSeconds }
  [pscustomobject]@{ peer=$_.Name; dials=$_.Count
    rate = [math]::Round($_.Count / ($g[-1].t - $g[0].t).TotalHours, 1)
    median_gap_s = ($gaps | Sort-Object)[[int][Math]::Floor($gaps.Count/2)] } }
```

Output, session 2 (verbatim):

```
peer   dials  rate median_gap_s
----   -----  ---- ------------
bAWqvZ    86 142.2           21
QojaZa     9  16.6          201
T6TXd2     8  14.5          51
pT1EUJ     7  22.4          92
```

Output, session 1 (verbatim; the script cannot emit a row for a one-dial peer — the median-gap index raises `Cannot index into a null array` on the 633txx group, which is counted separately below):

```
peer   dials  rate median_gap_s
----   -----  ---- ------------
bAWqvZ   106 136.9           21
QojaZa     8  13.2          90
pT1EUJ    10  22.2          52
T6TXd2     8  12.9          271
```

Single-dial peer (session 1), counted separately:

```powershell
$lines | Group-Object peer | Where-Object { $_.Count -eq 1 } | ForEach-Object { "single-dial peer: $($_.Name)" }
# single-dial peer: 633txx (1 dial at 2026-12-10 20:41:30)
```

**Distinct-CID counts** (the two-space no-route format is load-bearing — 03-RESEARCH §4; `<log>` is the same two committed paths):

```powershell
$m = Select-String -Path <log> -Pattern 'No route for the requested CID  (\S+)'
($m | ForEach-Object { $_.Matches[0].Groups[1].Value } | Sort-Object -Unique).Count
$u = Select-String -Path <log> -Pattern 'No usable route candidates left for CID (\S+)'
($u | ForEach-Object { $_.Matches[0].Groups[1].Value } | Sort-Object -Unique).Count
# session 2: no-route 4086 captured / 4079 distinct; no-usable 1003 captured / 987 distinct
# session 1: no-route 5958 captured / 5944 distinct; no-usable 4570 captured / 4015 distinct
```

**Visible job-failure lines (budget-exceeded family):**

```powershell
(Select-String -Path <log> -Pattern 'budget').Count
# session 2: 12 (exceeded-shape 9, abandoned-shape 3; 10 distinct CIDs)
# session 1: 9  (exceeded-shape 6, abandoned-shape 3; 6 distinct CIDs)
```

**Session window bounds (D-24 — the window is derived from log timestamps, never assumed):**

```powershell
(Select-String -Path <log> -Pattern '^\[\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}\]' | Select-Object -First 1).Line.Substring(1,19)
(Select-String -Path <log> -Pattern '^\[\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}\]' | Select-Object -Last 1).Line.Substring(1,19)
# session 2: 2026-12-10 21:04:54 / 2026-12-10 21:41:45  (0.61 h)
# session 1: 2026-12-10 20:11:15 / 2026-12-10 20:58:17  (0.78 h)
```

## 5. Comparator policy (Pitfall 6 — which baseline each live delta cites)

- **Measured session 2** (`baseline-session2-sgnslog2.log`) is the **PRIMARY comparator**: the 86-dial session the documented pathology number came from (86 dials / 142 per-hour / 21 s median gap; 4,086 / 1,003 / 12).
- **Measured session 1** is the **consistency check** (106 dials / 137 per-hour / 21 s median; 5,958 / 4,570 / 9) — the same shape at higher volume.
- The **documented numbers** (86 dials/hour, 3,584 distinct-CID no-route, 1,292 no-usable, ~6 visible job failures) are the **reference fallback only** — same family, but evidently from a different (rotation-lost) window: only ONE `.old` generation survives rotation, so any 12-09 sessions are already gone.
- Every 03-02 delta states which baseline it uses; mixing session 1's numbers into session 2's column (or either for the documented fallback) muddies the SC#2/SC#4 verdict.

---

*This baseline was measured and committed BEFORE any live-session run exists (the tracer ordering, mirroring d11-baseline.md's closing line): the comparator every live delta cites now stands on measured numbers with a stated, reproducible extraction method.*
