---
phase: 02-testing-integration-hardening
plan: "04"
workstream: dagsync-reliability
subsystem: build-ci
tags: [ci-arbiter, sc1, d11-baseline, flake-triage, tag-build, evidence, f29102810]
requires:
  - phase: 02-testing-integration-hardening
    provides: "02-03's final branch state (dev_prioritizeroute @ 02afc635f, pushed) + the tag-build lane (test_coldstorage, run_tests=true, self-hosted fleet) this plan's verdict rides"
provides:
  - "The D-11 pre-milestone baseline (evidence/d11-baseline.md): the develop CI failure and skip inventory with the scoped-suite flake family (section 5) — what 'green' means on the arbiter, anchored at the exact base commit f29102810"
  - "The SC#1 verdict (evidence/sc1-verdict.md): full relevant suites green for the right reasons — Windows+Release 146/146 and OSX Debug/Release 148/148 on the tag-build arbiter run 49629884517, scoped suites green on all four Linux lanes with the single aarch64-Debug globaldb instance dispositioned as lane-conditional pre-existing-family flakiness, zero skips added by the phase"
  - "The f29102810 identical-failure proof loop executed and restored (evidence/baseline-f29102810-repro.log): the aarch64-Debug failure reproduces at NEITHER the final HEAD nor the pre-milestone base locally; the tree is restored green at 02afc635f"
  - "The operator's revised-arbiter directive recorded (Release Build CI deferred to PR time with the thirdparty develop catch-up; tag-build lane accepted as phase-end arbiter; PR-time answer (b)) — the PR's own Release Build CI runs become the D-18 repeat evidence"
affects: []
actuals:
  tokens: 48000   # chars/4 over the realized diff: root evidence diff 173,991 chars (7 files) + this SUMMARY + tracking edits
  tasks: 3
  commits: 5      # root: 5f2a203 (Task 1 evidence, prior executor) + 8742d57 (Task 2 capture) + 0ad38fd (Task 3 evidence) + SUMMARY + tracking; measured 71b94a7..HEAD
tech-stack:
  added: []
  patterns:
    - "D-11 proof loop shape: in-tree historical checkout in the SANCTIONED build tree (record status+hashes -> checkout f29102810 -> incremental rebuild of the scoped targets -> run + capture -> checkout back -> rebuild -> green re-confirm), with the submodule working dir deliberately left at the carry pin (dc8a994cb — Apple-only diff, inert for the Windows build) so the gitlink mismatch is carried, not resolved"
    - "Non-reproducible-lane-flake triage: the rigid 'absent at base = milestone-caused' fork presumes local reproducibility; when the failure is absent at BOTH commits and confined to one CI lane, the honest classification is lane-conditional flakiness in the documented multi-node wait family — surfaced as a reasoned deviation with the full evidence chain, never a silent reclassification"
key-files:
  created:
    - .planning/workstreams/dagsync-reliability/phases/02-testing-integration-hardening/evidence/ci-branch-run-jobs.json
    - .planning/workstreams/dagsync-reliability/phases/02-testing-integration-hardening/evidence/ci-branch-run-scoped-suites.log
    - .planning/workstreams/dagsync-reliability/phases/02-testing-integration-hardening/evidence/baseline-f29102810-repro.log
    - .planning/workstreams/dagsync-reliability/phases/02-testing-integration-hardening/evidence/sc1-verdict.md
    - .planning/workstreams/dagsync-reliability/phases/02-testing-integration-hardening/02-04-SUMMARY.md
  modified:
    - .planning/workstreams/dagsync-reliability/phases/02-testing-integration-hardening/evidence/d11-baseline.md (section 5 added by the Task 3 triage)
    - .planning/workstreams/dagsync-reliability/ROADMAP.md
    - .planning/workstreams/dagsync-reliability/STATE.md
key-decisions:
  - "The operator's revised-arbiter directive (verbatim in the capture and the verdict): Release Build CI cancelled for this phase - deferred to PR time together with the thirdparty develop catch-up (moltenvk layout) it depends on; the tag-build test_coldstorage lane (run 49629884517, checkout 60a2cc16e) is the accepted phase-end SC#1 arbiter; the PR-time OSX-lane decision answered (b) - the PR's own Release Build CI runs are the D-18 repeat evidence"
  - "The aarch64-Debug globaldb_integration_test failure (GlobalDBErasePrunedMeshTest.FreshNodeBootstrapsPrunedHistoryServedByFullNode, two 25 s multi-node wait timeouts) is classified lane-conditional flakiness in the PRE-EXISTING multi-node waitForCondition-timeout family: not reproducible locally at f29102810 OR the final HEAD, the test file byte-identical at both commits, the same suite green on the same runner in Release config, and the family's precedent anchored at the exact base commit (the baseline run 44603374199's crdt_test flake) - no fix engineered (D-11/D-18: pre-existing family, documented)"
  - "The plan's rigid A/B triage fork ('absent at f29102810 -> milestone-caused -> fix at cause') does not fit a non-reproducible lane flake - the reasoning is surfaced as a recorded deviation in the repro log and the verdict, not silently reinterpreted"
  - "Run coverage stated honestly: the arbiter run checked out 60a2cc16e (test_prioriteroute at run time); the two commits to final HEAD 02afc635f touch only .github/workflows files (verified by name-only diff), so the ctest evidence covers the phase's final test state"
  - "Zero-added-skips verified: the phase's 22-file SuperGenius surface adds no gtest skip macros, no ctest -E entries, no GTEST_FILTER exclusions, and touches no test-lane configuration; the skips in force (-LE requires_foundry, the aarch64-Debug MNN/Vulkan exclusion set, the RUN_TESTS lane gate) are pre-existing and cited verbatim in d11-baseline.md"
patterns-established:
  - "Per-lane scoped-suite capture format: every RUN_TESTS lane's scoped-suite ctest completion lines + summary + FAILED block + the failing cases' gtest assertion signatures, with lane identity (runner name, checkout line) and run id/URL as the canonical pointer - the triage's auditable input"
requirements-completed: []
coverage:
  - id: D1
    description: "The pre-milestone baseline documented before any branch read-back (Task 1 tracer, D-11)"
    verification:
      - kind: other
        ref: "evidence/d11-baseline.md (+ ci-develop-runlist.json, baseline-develop-winrelease-failed.log): the Windows+Release 4-suite failure inventory at the exact base commit f29102810 (run 44603374199), the skip inventory verbatim (-LE requires_foundry, the aarch64-Debug exclusion set, RUN_TESTS gate), the D-11 policy, the base identity - committed at 5f2a203 BEFORE the branch capture"
        status: pass
    human_judgment: false
  - id: D2
    description: "The phase-end matrix evidence captured read-only and triaged first-pass (Task 2, D-12/D-13) - under the operator's revised arbiter route"
    verification:
      - kind: other
        ref: "evidence/ci-branch-run-jobs.json (17 jobs, per-step conclusions) + evidence/ci-branch-run-scoped-suites.log (7 RUN_TESTS lanes' scoped suites + FAILED blocks + signatures + the exclusion banner + the deviation record); all agent verbs read-only (gh run view --json jobs/--log only); committed at 8742d57"
        status: pass
    human_judgment: false
  - id: D3
    description: "Every scoped-suite failure fixed at cause or proven against the pre-milestone commit (Task 3 A/B, D-11/SC#1)"
    verification:
      - kind: other
        ref: "evidence/baseline-f29102810-repro.log: the one scoped failure (aarch64-Debug globaldb) ran the full loop - local green at HEAD (96.29 s), checkout f29102810 (status preconditions asserted), rebuild, suite green at base (88.96 s; the exact fixture OK 7.9 s), restore (HEAD 02afc635f, 3/3 green re-confirmed); classified per the deviation-recorded reasoning; d11-baseline.md section 5 added"
        status: pass
    human_judgment: false
  - id: D4
    description: "The SC#1 verdict written with the per-lane table, the OSX routing, the zero-added-skips statement, the D-18 statement, and the operator's recorded PR-time answer (Task 3 C)"
    verification:
      - kind: other
        ref: "evidence/sc1-verdict.md passes the plan's content gate (17 Select-String matches vs the required 5); the post-write verify block: branch dev_prioritizeroute @ 02afc635f, local scoped suites 3/3 green (exit 0)"
        status: pass
    human_judgment: false
duration: 80min
completed: 2026-12-15
status: complete
---

# Phase 2 Plan 04: CI-Arbiter Verdict (SC#1) Summary

**One-liner:** The SC#1 verdict landed on the operator's revised arbiter — tag-build run 49629884517 (self-hosted, `test_coldstorage`, checkout `60a2cc16e` = test-source-identical to final HEAD `02afc635f`): Windows+Release **146/146** and OSX Debug/Release **148/148** full ctest green, scoped suites green on all four Linux lanes with the single aarch64-Debug `globaldb_integration_test` instance dispositioned as lane-conditional flakiness in the pre-existing multi-node wait family (proven non-reproducible at both `f29102810` and HEAD via the in-tree checkout loop, tree restored green), the D-11 baseline (failure + skip + flake-family inventory) committed before the read-back, zero skips added by the phase, and the operator directive recorded verbatim (Release Build CI deferred to PR time; PR-time answer (b)).

## Performance

- **Started:** 2026-12-15 (Task 1 tracer executed by the prior executor, commit `5f2a203`; this continuation resolved the Task 2 checkpoint under the operator's directive and executed Tasks 2-3)
- **Completed:** 2026-12-15
- **Duration:** ~80 min agent-active across the two sessions (the operator-gated run window was the 02-03 checkpoint's own dispatch, already complete)
- **Tasks:** 3 / 3
- **Files:** 4 evidence files created + 1 baseline extended + SUMMARY + 2 tracking files; **no production source files touched** (the plan's no-code intent held — no fix-at-cause was needed)

## Accomplishments

**Task 1 (tracer, prior executor, commit `5f2a203`) — the D-11 baseline:**
- `evidence/d11-baseline.md` + `ci-develop-runlist.json` + `baseline-develop-winrelease-failed.log`: the develop `Release Build CI` run inventory (44603374199 still the latest develop run — not aged out), the Windows+Release failure inventory at the exact pre-milestone base (`f29102810`: 4 failing suites including ONE scoped-suite flake — `crdt_test` 1/52 `FinalHeadBroadcastFiltersUnseenAncestors`), the skip baseline cited verbatim from cmake.yml (`-LE requires_foundry`, the aarch64-Debug MNN/Vulkan exclusion set with its banner, the RUN_TESTS lane gate), the D-11 policy, and the base identity with the 22-commit Phase-1 span. Executed before any branch read-back (the tracer ordering).

**Task 2 (checkpoint resolved by operator directive) — the revised-route capture, commit `8742d57`:**
- The Task 2 checkpoint was resolved NOT by the planned Release Build CI dispatch but by the **operator's revised-arbiter directive** (verbatim quote recorded in the capture): "Release Build CI is not needed for this leg, a tag build is good enough…" — the matrix is deferred to PR time with the thirdparty develop catch-up; the tag-build lane is the accepted arbiter; the PR-time decision from 02-03's verdict is answered (b).
- Read back run **49629884517** (the operator's own dispatch from the 02-03 window): jobs JSON (17 jobs, per-step conclusions — the release-step 403 tails decomposed from real failures), every RUN_TESTS lane's scoped-suite ctest lines, each lane's FAILED block, the aarch64-Debug `globaldb_integration_test` failing case with its full gtest assertion signature (`GlobalDBErasePrunedMeshTest.FreshNodeBootstrapsPrunedHistoryServedByFullNode` — two 25 000 ms wait timeouts at `globaldb_erase_test.cpp:1423`-shaped sites, then the ladder-count/`entryApplied` equalities those timeouts cause), the MNN/Vulkan exclusion banner (cited as pre-existing baseline skip), and the environmental-family signatures (dbus secrets, CoinGecko 403, multi-node waits).
- First-pass triage: 7 RUN_TESTS lanes — Windows+Release / OSX Debug / OSX Release GREEN; the four Linux lanes scoped-GREEN except aarch64-Debug `globaldb_integration_test` → Task 3. Honest correction recorded: the continuation brief expected `secure_storage_test` on aarch64-Debug too; the actual read-back shows the lane's single failure is the scoped one (the dbus family appears only on the x86_64 lanes).

**Task 3 (triage to completion) — the proof loop and the verdict, commit `0ad38fd`:**
- **D-14 local reproduction FIRST:** scoped suites 3/3 green at HEAD in the sanctioned tree (`globaldb_integration_test` Passed 96.29 s) — the failure is not Windows-Debug-reproducible, so not milestone-caused by the plan's own rule.
- **The f29102810 loop (Q7 preconditions as explicit steps):** status asserted (only ` M docs` + `?? test-data/`; no dirty tracked non-submodule file; the SGProcessingManager gitlink delta carried, working dir left at `dc8a994cb` — Apple-only, inert for Windows) → checkout `f29102810` (no force needed) → incremental rebuild (`crdt_test` + `globaldb_integration_test`; `graphsync_dagsyncer_test` does not exist at the base — milestone-added, noted) → **suite green at the base** (88.96 s; the exact failing fixture OK in 7.9 s) → **restore** (`dev_prioritizeroute` @ `02afc635f` verified; scoped targets rebuilt; 3/3 green re-confirmed). Transcript with hashes at every step: `evidence/baseline-f29102810-repro.log`.
- **Classification (the reasoned deviation):** the failure reproduces at NEITHER commit → lane-conditional flakiness in the pre-existing multi-node waitForCondition-timeout family (precedent at the exact base commit: the baseline's `crdt_test` flake, run 44603374199); the test file is byte-identical between base and HEAD (verified — `globaldb_erase_test.cpp` is not in the milestone's 22-file surface; the `GetFailedRootRetryCountForTest` seam pre-exists at `f29102810:crdt_datastore.hpp:430`); the same suite Passed on the same runner in Release config. No fix engineered (D-11/D-18); the family entry added to `d11-baseline.md` §5 with both citations.
- **The SC#1 verdict** (`evidence/sc1-verdict.md`): the per-lane table (each row with run id + evidence citation; Windows+Debug cited as build-only, Pitfall 5), the OSX-lane routing statement (tag-build `test_coldstorage` per D-10/D-15; Release Build CI deferred to PR time per the directive; PR-time answer (b) recorded), the zero-added-skips statement, the D-18 statement (PR CI runs = repeat evidence; no new flakiness beyond the documented family), the SC#1 conclusion, and the deviation record (the directive verbatim, the 403 classification with the three-repo GITHUB_TOKEN fix trail, the `60a2cc16e` coverage statement).
- **The plan's verify block ran clean:** the verdict content gate (17 matches ≥ 5), the branch/HEAD check (`dev_prioritizeroute` @ `02afc635f` — the checkout loop left no mixed state), and the local scoped-suite ctest (3/3 green, exit 0).

## Task Commits

| Task | Repo | Commit | Type | Key files |
|---|---|---|---|---|
| 1 - the D-11 baseline | root (`dev_persisprocresults`) | `5f2a203` | docs | evidence/d11-baseline.md, ci-develop-runlist.json, baseline-develop-winrelease-failed.log (prior executor) |
| 2 - the capture | root | `8742d57` | docs | evidence/ci-branch-run-jobs.json, ci-branch-run-scoped-suites.log |
| 3 - the proof + verdict | root | `0ad38fd` | docs | evidence/baseline-f29102810-repro.log, evidence/sc1-verdict.md, d11-baseline.md §5 |
| SUMMARY | root | (this plan's SUMMARY commit) | docs | 02-04-SUMMARY.md |
| tracking | root | (this plan's tracking commit) | docs | ROADMAP.md, STATE.md |

No SuperGenius commits by this plan (the f29102810 loop moved HEAD temporarily and restored it; the root gitlink at `02afc635f` — recorded at `71b94a7` — is unchanged; verified ` m` content-only dirt before each commit).

## Deviations from Plan

**1. [Operator-directed - revised evidence route] The Task 2 checkpoint resolved by directive, not by the planned matrix dispatch**
- **Found during:** Task 2 (the checkpoint hand-off)
- **Issue:** The plan's Task 2 asked the operator to dispatch the `Release Build CI` matrix on `dev_prioriteroute` (Apple legs off) plus an optional tag-build re-dispatch. The operator instead directed: Release Build CI is not needed for this leg — it requires the thirdparty merge/build and will be done at PR time; the tag build is good enough.
- **Resolution (operator directive, verbatim in both captures):** the matrix is CANCELLED for this phase, deferred to PR time with the thirdparty develop catch-up; the tag-build run 49629884517 (the operator's own 02-03 dispatch, `run_tests=true`, checkout `60a2cc16e`) is the accepted phase-end arbiter; the PR-time OSX-lane decision is answered (b) (time the thirdparty catch-up with the PR — the PR's own Release Build CI runs are the D-18 repeat evidence). Verified read-only that no Release Build CI run exists on the branch (consistent). D-12 held — no push, no dispatch, no tags/releases by the agent; gh usage read-only.
- **Files modified:** evidence/ci-branch-run-scoped-suites.log (the deviation block), evidence/sc1-verdict.md (the deviation record)
- **Commit:** 8742d57 / 0ad38fd

**2. [Reasoned deviation - triage fork] The rigid A/B fork did not fit the non-reproducible lane flake**
- **Found during:** Task 3 A/B (the proof loop)
- **Issue:** The plan's fork: "identical signature at f29102810 → documented baseline; a different or ABSENT failure → milestone-caused → fix at cause". The aarch64-Debug globaldb failure is ABSENT at `f29102810` locally — but equally absent at the final HEAD locally (and present only on one CI lane), so "milestone-caused" would be the wrong reading of the fork's else-branch.
- **Resolution:** classified as lane-conditional flakiness in the pre-existing multi-node waitForCondition-timeout family, on the evidence chain: local green at both commits, the byte-identical pre-milestone test file (with the seam pre-existing), the same-runner Release-config pass, the family's baseline anchor at the exact base commit (run 44603374199's `crdt_test` flake), and the multi-node P2P noise signature in the failure window. Surfaced (not silent) in the repro log, the baseline §5, and the verdict's deviation record. No fix engineered — a fix at the family's cause is pre-existing scope (D-11/D-18).
- **Files modified:** evidence/baseline-f29102810-repro.log, evidence/d11-baseline.md §5, evidence/sc1-verdict.md
- **Commit:** 0ad38fd

**3. [Documentation] Two brief-vs-log corrections, recorded honestly**
- The continuation brief listed `secure_storage_test` among the aarch64-Debug failures; the actual read-back shows that lane's single failure is `globaldb_integration_test` (the dbus family hits only the x86_64 lanes). Recorded in the capture. NOT a STOP condition (the scoped-suite failure matched the brief exactly).
- The plan documents (and the brief) spell the SuperGenius branch `dev_prioriteroute`; the actual branch is **`dev_prioritizeroute`** (with a z). The first restore attempt used the documents' spelling and was safely rejected by git (tree stayed detached at `f29102810`); the correctly-spelled checkout followed. Erratum recorded in the repro log; no state was ever lost.
- **Commits:** 8742d57 / 0ad38fd

**4. [Transient - no residue] The first MSBuild pass at f29102810 exited 1**
- **Found during:** Task 3 step 3 (the incremental rebuild)
- **Issue:** The first `cmake --build` invocation after the CMake re-generation exited 1 (the re-run of the same command exited 0 with both scoped binaries linked and the suites green). A one-pass regeneration hiccup, not a source error — the identical re-run succeeded.
- **Resolution:** documented in the repro log's transcript; no code change (there is no code in this plan).
- **Commit:** 0ad38fd

**Auth gates:** none (the Task 2 checkpoint was the operator's dispatch decision — resolved by the directive recorded above; the agent performed only read-only `gh` queries and local git/ctest). **Out-of-scope discoveries:** none (pre-existing root-repo dirt left as found: the GeniusSDK/GeniusWallet/thirdparty gitlink ` M` entries are the operator's unpushed fix commits documented in 02-03; SuperGenius' ` m` is content-only).

## Known Stubs

None - no placeholders, no skipped tests, no unwired data sources; every verdict claim cites a run id, an evidence file path, a commit hash, or a locally re-executed ctest line.

## Operator-owned follow-ups (surfaced, not executed — D-12)

1. **PR time (the directive's own consequence):** the Release Build CI matrix rides the PR together with the thirdparty develop catch-up (moltenvk layout merge); those PR runs are the D-18 repeat evidence for the dispositions in this verdict.
2. **Push the two unpushed GITHUB_TOKEN fixes:** thirdparty `bfcec3f` (`dev_db_storage`), GeniusSDK `421293d` (`develop`) — unchanged from 02-03's list.
3. **Optional:** a fresh tag-build dispatch from `dev_prioriteroute` at the exact final tree (`02afc635f`) — would prove the release steps green under `GITHUB_TOKEN` (fix active on the next dispatch; the current run 49629884517 predates it) and give final-HEAD-tagged evidence if the `60a2cc16e`-checkout statement is ever questioned.

## Self-Check: PASSED

Re-verified at the committed state (2026-12-15): the five plan artifacts exist on disk (`d11-baseline.md`, `ci-develop-runlist.json`, `baseline-develop-winrelease-failed.log` from Task 1; `ci-branch-run-jobs.json`, `ci-branch-run-scoped-suites.log` from Task 2; `baseline-f29102810-repro.log`, `sc1-verdict.md`, `d11-baseline.md` §5 from Task 3); the commits `5f2a203` / `8742d57` / `0ad38fd` are on `dev_persisprocresults` (`git log` verified); the run 49629884517 identity re-verified live read-only (workflow_dispatch, headSha `60a2cc16e`, 17 jobs) with lane results matching the capture (Windows+Release 146/146; OSX 148/148 both; Linux summaries 2/2/1/2-of-146/140); the SuperGenius tree is on `dev_prioritizeroute` @ `02afc635f` with the scoped suites 3/3 green (45.91/95.40/28.98 s, exit 0 — the final verify re-run) and the root gitlink unchanged; no push, no dispatch, no tag/release creation, no git worktree anywhere in this continuation (D-12; T-02-11 mitigations held).
