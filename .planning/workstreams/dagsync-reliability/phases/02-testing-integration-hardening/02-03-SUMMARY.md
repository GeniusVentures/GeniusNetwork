---
phase: 02-testing-integration-hardening
plan: "03"
workstream: dagsync-reliability
subsystem: build-ci
tags: [moltenvk, apple, tag-build, ci-evidence, carry, sc4]
requires:
  - phase: 01-implementation
    provides: "dev_prioriteroute as the branch the carry lands on (the 22-commit milestone diff)"
provides:
  - "The D-15 moltenvk carry on dev_prioriteroute: three cherry-picked commits (21e89e8de MoltenVK upgrade changes, df6b2b232 MoltenVK iOS upgrade changes, 850e5a14c -ObjC link property) + the SGProcessingManager gitlink pinned at dc8a994cb"
  - "SC#4 validated end-to-end: all 12 Apple leg-instances (6 legs x 2 runs, hosted AND self-hosted) configure->build->link->install green against the test_coldstorage thirdparty statics; OSX ctest 148/148 on both self-hosted legs with the scoped suites passing"
  - "The SC#4 verdict document with the iOS TESTING OFF evidence ceiling, the PR-time OSX-lane operator decision record, and the D-11 classification of the non-carry failure families"
  - "The release-403 operator-infra fix trail recorded across three repos (GITHUB_TOKEN migration at the release create/upload steps)"
affects: [02-04]
actuals:
  tokens: 32600   # chars/4 over the realized diff: SuperGenius carry diff (+21/-9, 5 files) + root evidence diff (112,461 chars across the trio) + this SUMMARY
  tasks: 3
  commits: 7      # SuperGenius 21e89e8de + df6b2b232 + 850e5a14c (Task 1 carry) + root evidence + root SUMMARY + root tracking + root pointer chore
tech-stack:
  added: []
  patterns:
    - "SC#4 evidence shape: one operator-dispatched tag-build lane (thirdparty_tag=test_coldstorage) read back read-only via gh; per-leg verdicts judged by build+link+install+test steps, with job-level 'failure' conclusions decomposed per-step so an operator-infra tail (release-create 403) never masks a build regression"
    - "Hosted-vs-self-hosted corroboration: the same checkout validated on GitHub-hosted runners (run 1) and the self-hosted fleet (run 2), separating environmental test families (which differ by runner class) from link evidence (which must not)"
key-files:
  created:
    - .planning/workstreams/dagsync-reliability/phases/02-testing-integration-hardening/evidence/tag-build-run-jobs.json
    - .planning/workstreams/dagsync-reliability/phases/02-testing-integration-hardening/evidence/tag-build-apple-legs.log
    - .planning/workstreams/dagsync-reliability/phases/02-testing-integration-hardening/evidence/sc4-build-legs-verdict.md
    - .planning/workstreams/dagsync-reliability/phases/02-testing-integration-hardening/02-03-SUMMARY.md
  modified:
    - SuperGenius/build/OSX/CMakeLists.txt
    - SuperGenius/build/iOS/CMakeLists.txt
    - SuperGenius/example/mnn_chunkprocess/CMakeLists.txt
    - SuperGenius/src/processing/CMakeLists.txt
    - SuperGenius SGProcessingManager gitlink (89d161b08 -> dc8a994cb)
    - .planning/workstreams/dagsync-reliability/ROADMAP.md
    - .planning/workstreams/dagsync-reliability/STATE.md
key-decisions:
  - "SC#4 verdict rests on BOTH runs: run 1 (49490546405, hosted - the probe-blind fallback) and run 2 (49629884517, self-hosted fleet after the operator's runner-pinning commit 60a2cc16e) each show all six Apple legs configure->build->link->install green; the OSX hosted one-per-leg ctest failures are the multi-node P2P timeout family, and on the self-hosted fleet both OSX legs are 148/148"
  - "The release-create 403 ('HTTP 403: Resource not accessible by personal access token') is classified operator-side infra with operator agreement - Apple legs judged by build+tests only; the fix trail is the GITHUB_TOKEN step-level migration (SuperGenius 475aa32bd tag-build + 02afc635f cmake.yml, both verified pushed via read-only ls-remote; thirdparty bfcec3f and GeniusSDK 421293d unpushed, operator-owned)"
  - "The Linux test failures are D-11 pre-existing environmental families (dbus secure_storage 'org.freedesktop.secrets: Operation not permitted' under docker-default enforce; multi_node P2P assertWaitForCondition timeouts on TIMEOUT_TRANSFER/TIMEOUT_MINT; live CoinGecko 403) - identical families in both runs, not plausibly related to an Apple-only linking diff"
  - "The operator moved tag test_prioriteroute 850e5a14c -> 60a2cc16e between the two dispatches: run 1 checked out the carried HEAD itself (headSha 850e5a14c), run 2 checked out its workflow-only descendant 60a2cc16e - both satisfy the plan's acceptance criterion ('head SHA matches the recorded carried HEAD or its tagged descendant')"
  - "The iOS supplementary-runtime-smoke question resolved to NOT performed (no operator smoke transcript) - the documented link+install ceiling (build/iOS CMakeLists.txt set(TESTING OFF), no automated iOS runtime lane anywhere in the pipeline) is the complete iOS answer; the simulator legs built+linked+installed green in both runs, resolving the no-tag-build-precedent caveat for arm64-simulator"
patterns-established:
  - "Per-step conclusion decomposition for CI verdicts: a job-level 'failure' tail caused by a known operator-infra step is recorded with its fix trail and never counted against the build/link evidence; the jobs JSON evidence captures every step's name+conclusion so the decomposition is auditable"
requirements-completed: []
coverage:
  - id: D1
    description: "The carry is landed as three traceable cherry-picks with the pin aligned and content gates green (Task 1, D-15)"
    verification:
      - kind: other
        ref: "SuperGenius dev_prioriteroute: 21e89e8de -> df6b2b232 -> 850e5a14c ('MoltenVK upgrade changes' / 'MoltenVK iOS upgrade changes' / '-ObjC' subjects); ls-tree HEAD SGProcessingManager = dc8a994cb; Select-String gates: 8 moltenvk/-ObjC matches, 0 MoltenVK.xcframework matches (re-run this session); local Windows Debug scoped suites green (Task 1 executor: ctest 3/3)"
        status: pass
    human_judgment: false
  - id: D2
    description: "The tag-build Apple legs are green on link+install (all legs) and OSX test-run (scoped suites passing) against test_coldstorage (SC#4, D-15, D-12)"
    verification:
      - kind: other
        ref: "Run 49490546405 + run 49629884517: 12/12 Apple leg-instances configure->build->link->install green (12 'Found Vulkan ... moltenvk/lib/libMoltenVK.a (found version 1.4.357)' configure lines captured); OSX run-2 ctest 148/148 both legs with crdt_test/globaldb_integration_test/graphsync_dagsyncer_test Passed; iOS legs' install trees include SuperGeniusConfig.cmake"
        status: pass
    human_judgment: false
  - id: D3
    description: "The evidence trio (jobs JSON, Apple-leg log, verdict doc) captured read-only and committed to the phase dir (D-12/D-13)"
    verification:
      - kind: other
        ref: "evidence/tag-build-run-jobs.json (17+17 jobs, per-step conclusions), evidence/tag-build-apple-legs.log (scoped-suite gate: 11 crdt/globaldb/graphsync match lines), evidence/sc4-build-legs-verdict.md (content gate: 7 matches) - all committed to the root repo"
        status: pass
    human_judgment: false
  - id: D4
    description: "The SC#4 verdict states the iOS TESTING OFF evidence ceiling and the PR-time OSX-lane operator decision explicitly (Task 3)"
    verification:
      - kind: other
        ref: "sc4-build-legs-verdict.md: iOS evidence-ceiling section (build/iOS/CMakeLists.txt:31 set(TESTING OFF), workflow comment line 212, no automated runtime lane), carry/matrix incompatibility record with the three operator options at PR time, SC#4 conclusion sentence"
        status: pass
    human_judgment: false
duration: 45min
completed: 2026-12-15
status: complete
---

# Phase 2 Plan 03: MoltenVK Carry + SC#4 Build-Leg Validation Summary

**One-liner:** The three-commit moltenvk carry (cherry-picks `21e89e8de` → `df6b2b232` → `850e5a14c` + the SGProcessingManager pin `dc8a994cb`) landed on `dev_prioriteroute` and was validated by TWO operator-dispatched tag-build runs against `test_coldstorage` — all 12 Apple leg-instances (hosted AND self-hosted) configure→build→link→install green with 12 captured `Found Vulkan … moltenvk/lib/libMoltenVK.a` configure lines, OSX ctest 148/148 on both self-hosted legs (scoped suites passing), the release-403 class classified as operator-side infra with its three-repo GITHUB_TOKEN fix trail, and the SC#4 verdict documenting the iOS `TESTING OFF` evidence ceiling plus the PR-time OSX-lane operator decision.

## Performance

- **Started:** 2026-12-15 (Task 1 carry executed earlier in the phase window; this continuation completed Task 2's read-back and Task 3)
- **Completed:** 2026-12-15
- **Duration:** ~45 min agent-active (the operator-gated CI window spanned ~13 h wall-clock: run 1 07:43–19:08 UTC, run 2 19:39–20:53 UTC)
- **Tasks:** 3 / 3
- **Files:** 4 created (evidence trio + SUMMARY), 4 SuperGenius files + 1 gitlink modified by the carry, 2 tracking files updated

## Accomplishments

**Task 1 (tracer, executed by the prior executor) - the carry (`21e89e8de`, `df6b2b232`, `850e5a14c`, SuperGenius `dev_prioriteroute`):**
- The three moltenvk-linking commits cherry-picked in order from `dev_coldstorage_additions`, original messages preserved (the `-ObjC` category-loader rationale rides the commit message of `850e5a14c`); the SGProcessingManager gitlink recorded at `dc8a994cb`, aligned with the locally checked-out submodule state (the pre-carry ` M SGProcessingManager` dirt resolved by the pin).
- Content gates re-verified this session at the branch tip: `ls-tree HEAD SGProcessingManager` → `dc8a994cb…`; 8 `moltenvk/lib/libMoltenVK.a` + `-ObjC` matches across the two Apple build files; zero `MoltenVK.xcframework` residue; the two dead-`XCFRAMEWORK_PATH` cleanups present (`example/mnn_chunkprocess`, `src/processing`).
- Local Windows Debug scoped suites green post-carry (the Apple-only diff changed no Windows object): `ctest -R "crdt_test|globaldb_integration_test|graphsync_dagsyncer_test"` 3/3 Passed.
- The operator pushed the branch through the carry tip and tagged `test_prioriteroute` (initially at `850e5a14c`, later moved to `60a2cc16e` — see Deviation 3).

**Task 2 (operator dispatch checkpoint + read-back) - the two tag-build runs:**
- Run 1 **49490546405** (dispatched from the tag at `850e5a14c`, pre-pin workflow): landed entirely on GitHub-hosted runners — the availability probe is blind (the repo endpoint sees 0 runners because the fleet is org-level registered; the org endpoint 403s for the `GNUS_TOKEN_1` PAT), so the workflow silently fell back to hosted. All 6 Apple legs + both Windows legs configure→build→link→install green (no link regression anywhere); OSX ctest 147/148 per leg (one multi-node timeout each: `globaldb_integration_test` on Debug, `multi_account_test` on Release); Linux environmental families; all 4 Android legs failed in "Configure Linux host" on apt 404s (hosted-image stale index); every leg reaching it failed "Create or check release" with the PAT 403.
- Run 2 **49629884517** (dispatched from `dev_prioriteroute` @ `60a2cc16e` — the workflow WITH self-hosted runner pinning; checkout `ref: test_prioriteroute` resolved to `60a2cc16e`, same SuperGenius source): all 17 jobs on the self-hosted fleet (spot-verified runner names: `gv-OSX-Large-2/-3`, `SG-I9-WIN11`, `sg-ubuntu-linux3`). **OSX Debug and OSX Release: 100% tests passed out of 148** — the two suites that failed on hosted runners passed here; the scoped suites passed on both legs (`graphsync_dagsyncer_test` 28.42/28.86 s, `crdt_test` 65.16/46.64 s, `globaldb_integration_test` 154.84/139.45 s). All 4 iOS legs (device + arm64-simulator, Debug + Release): configure→build→link→install green (warm ccache on the gv-OSX fleet, ~2–4 m; full install tree incl. `SuperGeniusConfig.cmake`); Android legs green through install (the hosted apt-404 class gone); Windows Release 146/146 tests + Windows Debug build+install green; Linux legs build+install green with the same environmental test families as run 1; release-step 403 on every leg.
- Evidence captured read-only (D-12: only `gh run list/view` — no dispatch, no push, no release creation): `evidence/tag-build-run-jobs.json` (both runs' 17-job JSON with per-step conclusions, D-13-trimmed), `evidence/tag-build-apple-legs.log` (the trimmed Apple-leg sections: checkout-resolution lines, runner identities, the 12 `Found Vulkan` moltenvk-static lines, OSX ctest scoped-suite + summary lines, iOS install-tree lines, the 403 signature, and the non-Apple failure signatures for the D-11 baseline).

**Task 3 - the SC#4 verdict (`evidence/sc4-build-legs-verdict.md`):**
- The verdict table (both runs, all 6 Apple legs × 2 runner classes), the iOS evidence-ceiling statement (`build/iOS/CMakeLists.txt:31 set(TESTING OFF)`; the workflow's own no-test-binaries comment; no automated iOS runtime lane — link+install is the pipeline maximum; the operator's supplementary-smoke question answered "not performed", the ceiling statement is the complete iOS answer), the carry/matrix incompatibility record (develop rolling thirdparty predates the moltenvk migration → `cmake.yml` Apple legs would fail at configure for layout reasons; the PR-time consequence recorded as the operator's three-option decision), the Windows/Linux non-regression note, the D-11 classification of every non-carry failure family with signatures, and the SC#4 conclusion sentence.
- The iOS arm64-simulator "no tag-build precedent" planning caveat is RESOLVED: both runs' simulator legs built+linked+installed green (hosted and self-hosted).

## Task Commits

| Task | Repo | Commit | Type | Key files |
|---|---|---|---|---|
| 1 - the carry | SuperGenius (`dev_prioriteroute`) | `21e89e8de` | build | build/OSX/CMakeLists.txt, example/mnn_chunkprocess/CMakeLists.txt, src/processing/CMakeLists.txt, SGProcessingManager pin 89d161b08→9ce1e3aa0 |
| 1 - the carry | SuperGenius (`dev_prioriteroute`) | `df6b2b232` | build | build/iOS/CMakeLists.txt, SGProcessingManager pin 9ce1e3aa0→dc8a994cb |
| 1 - the carry | SuperGenius (`dev_prioriteroute`) | `850e5a14c` | build | build/OSX/CMakeLists.txt, build/iOS/CMakeLists.txt (-ObjC INTERFACE_LINK_OPTIONS) |
| 2/3 - evidence trio + verdict | root (`dev_persisprocresults`) | (this plan's evidence commit) | docs | evidence/tag-build-run-jobs.json, evidence/tag-build-apple-legs.log, evidence/sc4-build-legs-verdict.md |
| SUMMARY | root | (this plan's SUMMARY commit) | docs | 02-03-SUMMARY.md |

Operator-owned commits landed during the checkpoint window (recorded as deviations, NOT plan commits): `60a2cc16e` (runner pinning), `475aa32bd` (tag-build GITHUB_TOKEN), `02afc635f` (cmake.yml GITHUB_TOKEN) on SuperGenius; `bfcec3f` on thirdparty `dev_db_storage`; `421293d` on GeniusSDK `develop`.

## Deviations from Plan

**1. [Operator-directed - out of plan] Run 1 burned GitHub-hosted minutes; a second dispatch was needed**
- **Found during:** Task 2 read-back
- **Issue:** The plan expected ONE operator dispatch. Run 1 (dispatched from the tag at `850e5a14c`, whose workflow predates the runner pinning) fell back silently to GitHub-hosted runners — the availability probe is blind: the repo endpoint sees 0 runners (the fleet is org-level registered) and the org endpoint 403s for `GNUS_TOKEN_1`. Every hosted leg also hit the release-403, and the Android hosted legs failed on apt 404s.
- **Resolution (operator-directed):** the operator carried `60a2cc16e` (`ci(tag-build): pin runner resolution and FB_* fallbacks to self-hosted labels`, from `dev_coldstorage_additions`) onto the branch and re-dispatched. Run 2 ran all 17 jobs on the self-hosted fleet; the hosted-only failure classes (Android apt 404; the hosted OSX multi-node timeouts) are gone or passed. Both runs are kept as evidence — the hosted run doubles as the cross-runner-class corroboration of the link evidence.
- **Files modified:** SuperGenius/.github/workflows/build-release-tags.yml
- **Commit:** 60a2cc16e (operator-owned)

**2. [Operator-directed - out of plan] The GITHUB_TOKEN release-step migration across three repos**
- **Found during:** Task 2 read-back (the release-403 signature on every leg of both runs)
- **Issue:** "Create or check release" fails with `HTTP 403: Resource not accessible by personal access token` — the `GNUS_TOKEN_1` PAT lacks release-create permission (operator-side infra; pre-agreed classification: Apple legs judged by build+tests only).
- **Resolution (operator-directed, GeniusWallet 1b3ac32 / PR #300 precedent):** step-level `GH_TOKEN: ${{ github.token }}` on the release create/upload steps (the PAT stays for cross-repo downloads + ghcr pull): SuperGenius `475aa32bd` (tag-build) and `02afc635f` (cmake.yml rolling-release) — **both verified pushed** via read-only `ls-remote` (origin/dev_prioriteroute = `02afc635f`; note: the continuation brief listed them as unpushed — the operator pushed them after the brief was written); thirdparty `bfcec3f` (`dev_db_storage`) and GeniusSDK `421293d` (`develop`) — **unpushed, operator-owned**. Activation: the tag-build fix on the next dispatch from `dev_prioriteroute`; the cmake.yml fix on merge to develop/main; a re-run of an old run would still 403 (reruns pin to the original workflow commit).
- **Files modified:** SuperGenius/.github/workflows/build-release-tags.yml, SuperGenius/.github/workflows/cmake.yml, thirdparty build.yml, GeniusSDK build-release-tag.yml + cmake.yml
- **Commits:** 475aa32bd, 02afc635f, bfcec3f, 421293d (operator-owned)

**3. [Documentation] The tag `test_prioriteroute` moved between the two dispatches**
- **Found during:** Task 2 read-back
- **Issue:** The plan's Task 2 acceptance criterion requires the run's head SHA to match the recorded carried HEAD or its tagged descendant. The operator tagged at `850e5a14c` (run 1: headSha IS `850e5a14c` — the carried HEAD itself) and later moved the tag to `60a2cc16e` (run 2: dispatch ref `60a2cc16e`, checkout `ref: test_prioriteroute` resolving to `60a2cc16e` — a workflow-only + 02-02-test-commits descendant of the carry; same SuperGenius source).
- **Resolution:** both runs satisfy the criterion; the checkout-resolution lines for both are captured in `evidence/tag-build-apple-legs.log`. No action needed — recorded so the verdict's citations stay auditable.
- **Commits:** n/a (tag move, operator-owned)

**4. [Interpretation] Job-level conclusions are `failure` — the plan's "every OSX and iOS job at conclusion success" gate is satisfied per-step, not per-job**
- **Found during:** Task 2 read-back
- **Issue:** The plan's Task 2 acceptance criterion ("evidence/tag-build-run-jobs.json shows every OSX and iOS job (device and simulator) at conclusion success") was written before the release-403 class was known. Every job that reaches the release step ends `failure` at job level because of the PAT 403 — including jobs whose configure/build/link/install/test steps are all green.
- **Resolution:** the gate's substance (build/link/install green, OSX tests executed with the scoped suites passing) is verified from the per-step conclusions — captured in the jobs JSON and spot-verified against the logs; the 403 tail is classified operator-side infra with the fix trail (Deviation 2), pre-agreed with the operator ("judge Apple legs by build+tests only"). This interpretation is recorded here and in the verdict doc's run table.
- **Files modified:** evidence/sc4-build-legs-verdict.md (the classification section)
- **Commit:** (this plan's evidence commit)

**5. [Documentation] The thirdparty cleanliness gate sees pre-existing nested-submodule dirt**
- **Found during:** Task 3 verify
- **Issue:** The plan's gate `git -C thirdparty status --short` fails when ANY line is printed. The actual tree prints pre-existing nested-submodule markers (` m flutter`, ` m openssl`, ` ? MNN`, ` ? fmt`, ` ? libp2p`, `?? .planning/research/`) — the same pre-existing dirt the 02-01/02-02 executors observed and left as found.
- **Resolution:** the gate's substance (no thirdparty modification BY THIS PLAN — D-15) holds: the carry touched only SuperGenius paths, no thirdparty build command appears in any transcript, and the root thirdparty gitlink is untouched by this plan. The dirt predates the phase and is out of scope (SCOPE BOUNDARY).
- **Files modified:** none (documentation only)

**Auth gates:** none (the operator-owned dispatch checkpoint was the Task 2 `checkpoint:human-action` — resolved by the operator dispatching both runs; the agent performed only read-only `gh` queries). **Out-of-scope discoveries:** none (pre-existing dirt left exactly as found: SuperGenius ` M docs` + untracked `test-data/`; root gitlinks for GeniusSDK/GeniusWallet/thirdparty unmodified by this plan).

## Known Stubs

None - no placeholders, no skipped tests, no unwired data sources; every verdict claim cites a run id, an evidence file path, or a Task 1 commit.

## Operator-owned follow-ups (surfaced, not executed — D-12)

1. **Push the two unpushed GITHUB_TOKEN fixes:** thirdparty `bfcec3f` (`dev_db_storage`) and GeniusSDK `421293d` (`develop`). (The SuperGenius pair `475aa32bd`/`02afc635f` is already pushed — verified via read-only `ls-remote`.)
2. **Optionally re-dispatch the tag-build** from `dev_prioriteroute` to prove the release steps green under `GITHUB_TOKEN` and publish the release artifacts (the fix activates on the next dispatch; reruns of the old runs stay 403).
3. **Optionally grant the PAT org-runner read** so the resolve-runners probe can see the org-level fleet (diagnostics-only now that pinning is in).
4. **Parked by operator choice:** the `apt-get update` hardening in the Android "Configure Linux host" step for any future hosted fallback.
5. **The standing PR-time OSX-lane decision** (accept a red develop-rolling OSX lane / time a thirdparty develop catch-up / defer the carry to merge-time) — recorded in the verdict doc for the eventual PR conversation.

## Self-Check: PASSED

Re-verified at the committed state (2026-12-15): the three carry commits sit on `dev_prioriteroute` with their original subjects (`21e89e8de` / `df6b2b232` / `850e5a14c`); `ls-tree HEAD SGProcessingManager` = `dc8a994cb…`; the Select-String content gates pass (8 moltenvk/`-ObjC` matches, 0 `MoltenVK.xcframework` matches); both runs' job-level data captured in `evidence/tag-build-run-jobs.json` (17+17 jobs, per-step conclusions) and spot-verified live read-only (OSX 148/148 both run-2 legs incl. the scoped suites; iOS install trees; the 403 signature; the Linux dbus/CoinGecko/multi-node signatures; run-1 hosted paths `/home/runner/work/...` vs run-2 self-hosted runner names; run-2 checkout "HEAD is now at 60a2cc1" and run-1 "HEAD is now at 850e5a1"); `evidence/tag-build-apple-legs.log` carries 11 scoped-suite match lines; `evidence/sc4-build-legs-verdict.md` passes its content gate (7 matches); no credential-shaped strings in any captured evidence (T-02-08 scan: 0); thirdparty untouched by this plan. No push, no dispatch, no tag creation, no release creation by the agent anywhere in this continuation (D-12) - the operator dispatched both runs and pushed the branch/tag.
