# Phase 2: Testing & Integration Hardening - Research

**Researched:** 2026-12-14
**Domain:** Verification/hardening phase for Phase 1's dagsync-reliability deliverables: CI matrix read-back via `gh` (GitHub Actions, self-hosted runners), cross-branch moltenvk-linking carry (git cherry-pick mechanics + tag-build pipeline consumption of the `test_coldstorage` thirdparty release), flaky-class sweep over the scoped GTest suites (injected-clock vs wall-time assertions, port discipline), counter ground-truth validation design (FakeGraphsync/ManualClock unit layer + GlobaldbReliabilityTest fleet layer + `SyncHealth` job-level surface), and pre-milestone baseline proof in the sanctioned Windows Debug build tree
**Confidence:** HIGH (all load-bearing seams read in the working tree or queried live this session: both CI workflow files read in full; both git histories and the three carry commits diffed in full; the thirdparty `test_coldstorage` release and four CI runs queried read-only via `gh`; the scoped test files grepped and key sections read; the build tree and ctest registrations verified on disk)

## Summary

Phase 2 plans against four surfaces: (1) the SuperGenius CI matrix (`cmake.yml` = "Release Build CI" — `RUN_TESTS` true for Linux, OSX, and Windows+Release; self-hosted runners `sg-ubuntu-linux`/`sg-arm-linux`/`SG-WIN11`/`gv-OSX-Large`), (2) the tag-build pipeline (`build-release-tags.yml` = "SuperGenius Tag Build", which consumes `thirdparty_tag` releases from `GeniusVentures/thirdparty`), (3) the scoped GTest suites' timing/port discipline, and (4) the exact-count assertion surfaces Phase 1 already built. Everything the phase needs to drive exists and was verified this session: `gh` CLI 2.97.0 is installed and authenticated (read-back of run results and job logs verified live against `GeniusVentures/SuperGenius`), the `test_coldstorage` thirdparty release exists with all platform assets, the three moltenvk-linking commits on `dev_coldstorage_additions` are cleanly cherry-pickable, and the local Windows Debug build tree is intact with all three scoped test binaries registered in ctest.

Three findings dominate the plan. **First — the carry/matrix interaction is the phase's biggest planning risk:** the moltenvk static-migration commits exist only on thirdparty's `dev_db_storage` line, NOT on thirdparty `develop`, and the rolling `OSX-develop-Release` release predates the migration (created 2026-10-14; migration landed 2026-10-29). After the carry lands on `dev_prioritizeroute`, the `cmake.yml` OSX/iOS legs — which download the develop rolling thirdparty — would fail to configure (the new `moltenvk/lib/libMoltenVK.a` path does not exist in the old-layout asset), while the tag-build lane with `thirdparty_tag=test_coldstorage` links cleanly (empirically proven by the 2026-11-24 run where the OSX-Release leg reached its ctest step). The plan must sequence the SC#1 matrix runs and the SC#4 carry accordingly (workflow_dispatch leg toggles let the operator disable OSX/iOS on a matrix dispatch). **Second — SC#2's "injected clock for blacklist/backoff" hits a clock-source boundary:** the blacklist and CID-failure timestamps still read the system clock (`GetCurrentTimestampMs`/`GetCurrentTimestamp`), not the injected steady clock, so making the two remaining wall-time margin sleeps (the 150 ms post-expiry-bump pairs) fully clock-deterministic requires a bounded 4-site timestamp migration in `graphsync_dagsyncer.cpp` — a decision the planner must make explicitly against the "smallest diff" discipline. **Third — the SC#1 arbiter is not green at baseline:** the last develop Release Build CI runs all concluded `failure` (e.g. 2026-11-19 run 44603374199: only `build (Windows, Release)` failed, on `processing_datatypes_test` — a GPU/Vulkan processing class, unrelated to crdt/graphsync; the OSX and Linux test lanes were green). D-11's "prove at `f29102810`" mechanic must therefore target whatever the branch's matrix actually fails, and the in-tree incremental checkout loop (verified safe: the 22-commit milestone diff touches 15 files and identical submodule pins) is the cheap way to produce that evidence.

**Primary recommendation:** Plan four workstreams in this order — (a) the D-17/D-19 audit + hardening of the scoped suites (two 150 ms margin sleeps to engineer out, port grep gate), (b) the D-16 exact-count ground-truth tests at all three layers (unit fake seam → `SyncHealth` fixture → fleet), (c) the D-15 moltenvk carry as three cherry-picks (`866cb1e1c` → `7ac87cdad` → `6888b9ca1`) plus the SGProcessingManager pin, validated by an operator-dispatched tag-build with `thirdparty_tag=test_coldstorage` and read back via `gh run view`, and (d) the D-10..D-13 CI evidence loop (baseline proof at `f29102810` in-tree, then operator-triggered matrix runs with OSX/iOS toggled off until the carry's develop-thirdparty mismatch is resolved or accepted). Capture all evidence in the phase dir per D-13.

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions

#### Suite green & baseline policy
- **D-10:** CI is the SC#1 green arbiter. The existing SuperGenius CI full-suite matrix across desktop platforms (`SuperGenius/.github/workflows/cmake.yml` — `RUN_TESTS` true for Linux, OSX, and Windows+Release) IS the "full relevant test suites run green" mechanism. No bespoke local suite-list expansion is built; the phase's suite work is holding that matrix green for changes this milestone caused. The general flakiness some tests already exhibit is tolerated — **Reversibility:** reversible (a policy, not code).
- **D-11:** Pre-existing failures are proven + documented, not fixed. A scoped test failing identically at the pre-milestone commit (`f29102810` / `develop`) is documented baseline — not this milestone's regression, not fixed in this phase. Failures the new code caused are fixed at their cause per SC#1. Pre-existing skips stay and are listed in the baseline; this phase adds no skips or suppressions of its own — **Reversibility:** reversible.

#### CI evidence & local loop
- **D-12:** CI evidence = trigger + read back. The operator pushes/triggers the CI matrix at agreed checkpoints; the phase reads run results back read-only via `gh` CLI (`gh run view` / `gh run watch` — no pushes by agents, per the standing rule that pushes are always manual by the user) and captures what it reads as phase evidence — **Reversibility:** reversible.
- **D-13:** Evidence lives in the phase dir, committed under `phases/02-testing-integration-hardening/` (raw logs trimmed to relevant sections; VERIFICATION and summaries reference them) — **Reversibility:** reversible.
- **D-14:** Local iteration loop is Windows Debug only — the existing `SuperGenius/build/Windows/Debug` tree, test binaries + `ctest`, per the TESTING.md no-scratch-build convention. Release/Linux/OSX validation rides CI — **Reversibility:** reversible.

#### MoltenVK / OSX+iOS build legs
- **D-15:** Carry the moltenvk linking changes from SuperGenius branch `dev_coldstorage_additions` (the iOS and OSX linking changes) onto the working branch. Thirdparty side consumes the existing `test_coldstorage` release tag via the SuperGenius tag-build CI pipeline (`SuperGenius/.github/workflows/build-release-tags.yml`, `THIRDPARTY_TAG`). **Mac AND iOS must link and run as expected** — that is the SC#4 validation target, not merely "compiles" — **Reversibility:** costly — the carry is a cross-branch transplant onto `dev_prioritizeroute`; undoing it after suite evidence references it means reverting link wiring on two platform legs at once.

#### Counter ground-truth validation (SC#3)
- **D-16:** Both layers, exact counts, one surface. Unit-seam tests (`FakeGraphsync` + `ManualClock`) assert exact expected counts — dials to the dead peer, blocks served by the live peer, no-route failures — with `==` on the per-peer counters and on `SyncHealth`; fleet-level exact counts extend `GlobaldbReliabilityTest` (real swarm, CI-covered realism). Coverage includes the failure-reason attribution counts (no-route vs all-peers-exhausted vs in-flight-blocked vs given-up) that ride the same `SyncHealth` struct. OBS-01 log lines are NOT part of measurement validation — counters and SyncHealth only; log-parsing assertions stay out (brittle) — **Reversibility:** reversible (new tests).
- Note: decay-on-read / idle-retention stats (REL-01) stay covered by Phase 1's tests — NOT extended into the ground-truth scenario (user declined the "+ Decay & idle" option).

#### Flaky-class hardening (SC#2)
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

### Deferred Ideas (OUT OF SCOPE)
None — discussion stayed within phase scope.

### Reviewed Todos (not folded)
- "Fix Vulkan capability-probe deadlock/crash in ProcessingManager::Create path" (`.planning/todos/pending/2026-08-10-fix-vulkan-capability-probe-deadlock-in-processingmanager-cr.md`) — matched this phase again only by generic keywords (`supergenius`, area `testing`); Vulkan/ProcessingManager scope is unrelated to CRDT dagsync hardening. Reviewed in Phase 1, reviewed again now, left pending for its own future phase.
</user_constraints>

<phase_requirements>
## Phase Requirements

Phase 2 carries **no new requirement IDs** — it is a verification and hardening phase for Phase 1's deliverables. The Phase 1 IDs exercised here (not re-mapped, per ROADMAP/CONTEXT): **VEND-01/02, ATTR-01/02/03, REL-01/02, OBS-01/02**. VAL-01 remains Phase 3's live-validation requirement and stays out of this phase.

| Exercised ID | How Phase 2 exercises it | Research support (this document) |
|---|---|---|
| VEND-01/02, ATTR-01..03, REL-01/02 | SC#1 suite-green + SC#2 flaky-class hardening over the 34 Phase 1 tests + SC#3 exact-count validation of the counters/stats those requirements built | Q4 (sweep surface), Q6 (ground-truth mechanics), Q8 (local loop) |
| OBS-01/02 | SC#3 validates the counters and `SyncHealth` surface (measurement validation, not log validation — D-16) | Q6 (three-layer exact-count design) |
| (build legs) SC#4 | D-15 moltenvk carry + tag-build `test_coldstorage` validation | Q2 (tag-build mechanics, iOS evidence answer), Q3 (carry mechanics + compatibility matrix) |
</phase_requirements>

## Project Constraints (from AGENTS.md / SuperGenius CLAUDE.md)

Actionable directives the planner must honor (extracted per the researcher contract; these carry the same authority as locked decisions):

- **SuperGenius-only change surface on `dev_prioritizeroute`** — no thirdparty modification, no submodule-pin ceremony beyond the D-15 carry's SGProcessingManager pointer, no vendored `BlockCallback` signature change [CITED: REQUIREMENTS.md build constraint; AGENTS.md]
- **Refactor first, then change behavior; never mix structural rewrites with behavioral changes in one unverifiable diff** [CITED: SuperGenius/CLAUDE.md "Core rule"]
- **One owning module per domain rule / never duplicate domain knowledge** — the counters' single home stays `GraphsyncDAGSyncer`; job accounting stays `CrdtDatastore`; no mirrored structs (Phase 1 already typed SyncHealth members as the dagsyncer's own return types — keep it that way) [CITED: SuperGenius/CLAUDE.md hard invariants 1-2; VERIFIED: crdt_datastore.hpp:113-137]
- **Gates, not promises** — a rule that matters is enforced by ctest, CI, or the code-review gate [CITED: SuperGenius/CLAUDE.md "How to work"] — bears directly on the D-19 grep-gate shape decision
- **C++17, GTest + `addtest()` CMake registration, ctest; tests live in `test/src/` mirroring source tree; no new test framework** [CITED: TESTING.md; VERIFIED: test/src/graphsync/CMakeLists.txt this session]
- **Coding standard** — Ullman braces, PascalCase types/methods, `m_`/trailing-underscore members, Doxygen on new public interfaces [CITED: AGENTS.md conventions]
- **Windows/PowerShell 5.1 edit discipline** — never round-trip UTF-8 sources through PS string variables; file tools for edits; `core.autocrlf=true` [CITED: host environment notes; AGENTS.md]
- **Pushes are ALWAYS manual by the user** — agents never push; CI triggering is operator-owned; the phase only reads results back (D-12) [CITED: CONTEXT.md standing rule]
- **No scratch builds** — verification happens inside the existing `SuperGenius/build/Windows/Debug` tree via its own ctest (D-14) [CITED: .planning/codebase/TESTING.md]
- **Build-system pre-PR checklist applies to any CMakeLists change the carry touches** (artifact routing, submodule guards, etc.) [CITED: SuperGenius/CLAUDE.md Build-System Pre-PR Checklist] — the carry modifies `build/OSX/CMakeLists.txt` and `build/iOS/CMakeLists.txt`; the checklist's Apple-relevant items (per-config output dirs) apply

## Architectural Responsibility Map

| Capability | Primary Tier | Secondary Tier | Rationale |
|---|---|---|---|
| SC#1 suite-green arbiter | GitHub Actions matrix (`cmake.yml`) | Local Windows Debug ctest (D-14 iteration) | D-10 locks CI as the arbiter; the local tree is the fix-iteration loop only |
| CI evidence capture | `gh` CLI read-back (operator triggers) | Phase-dir committed artifacts (D-13) | D-12: agents read, never push |
| SC#4 moltenvk validation | Tag-build pipeline (`build-release-tags.yml`, `thirdparty_tag=test_coldstorage`) | Carry commits on `dev_prioritizeroute` | The tag-build is the only lane that consumes the coldstorage-built statics |
| D-15 carry mechanics | `git cherry-pick` on the SuperGenius submodule | SGProcessingManager submodule pin (dc8a994cb) | The three carry commits are self-contained; merge would drag the whole cold-storage milestone |
| SC#2 flaky-class hardening | Scoped test files + (decision) blacklist timestamp clock migration in `graphsync_dagsyncer.cpp` | — | The margin sleeps are the class; the clock source is the enabler |
| D-19 port gate | Grep over `test/src` (plan step or committed script) | — | Audit + gate per D-19; no port-allocation helper |
| SC#3 ground truth (unit) | `GraphsyncDAGSyncerTest` fixture (FakeGraphsync + ManualClock) | — | The deterministic seam Phase 1 built |
| SC#3 ground truth (job level) | `CrdtDatastoreSyncHealthTest` fixture (full stack: RocksDB + GossipPubSub + FakeGraphsync + ManualClock + real CrdtDatastore) | — | The only fixture where `SyncHealth` failure-reason attribution is drivable end-to-end |
| SC#3 ground truth (fleet) | `GlobaldbReliabilityTest` (real swarm) | — | D-16's fleet layer; deterministic staging already proven |
| D-11 baseline proof | In-tree checkout of `f29102810` + incremental rebuild in the sanctioned Debug tree | — | The build tree compiles the working tree; a separate worktree would need a forbidden scratch build |

## Answers to the Eight Research Questions

### Q1 — CI matrix mechanics (D-10, D-12)

**Workflow identity and triggers.** `SuperGenius/.github/workflows/cmake.yml` is the workflow named `Release Build CI`. Triggers: `push` to `develop`/`main` only (with `paths-ignore: .github/**, Readme.md`), `pull_request` targeting `develop`/`main`, and `workflow_dispatch` with per-leg boolean inputs named `build_<matrix.id>_<build-type>` (e.g. `build_OSX_Release`, `build_iOS_Debug`) plus a `tag` input [VERIFIED: SuperGenius/.github/workflows/cmake.yml:1-57]. **Consequence for this phase:** `dev_prioritizeroute` is NOT a push trigger — the operator reaches the matrix for the branch either by opening a PR (`dev_prioritizeroute` → `develop`) or by `workflow_dispatch` run on the branch (checkout has no `ref:` override, so a dispatch checks out the selected branch's `github.sha`). A dispatch also allows disabling individual legs via the boolean inputs — load-bearing for the carry sequencing (Q3).

**Matrix and the RUN_TESTS lane.** Matrix: `target: [OSX, Windows]` × `build-type: [Debug, Release]` plus include entries for iOS (`OS64` Debug/Release and `arm64-simulator` `SIMULATORARM64` Debug/Release), Linux x86_64/aarch64 (containers `ghcr.io/geniusventures/almalinux-8:latest`), and Android (runner `linux_x64`). The env block, verbatim [VERIFIED: cmake.yml:131]:
```yaml
RUN_TESTS: ${{ matrix.target == 'Linux' || matrix.target == 'OSX' || (matrix.target == 'Windows' && matrix.build-type == 'Release') }}
```
So the desktop test lanes are: Linux x86_64 Debug/Release, Linux aarch64 Debug/Release, OSX Debug/Release, Windows+Release. **Windows Debug builds but runs no tests; iOS/Android never run tests.** Runners are self-hosted and currently hard-pinned self-hosted (resolve-runners `pick` block: `sg-ubuntu-linux`, `sg-arm-linux`, `SG-WIN11`, `gv-OSX-Large`) [VERIFIED: cmake.yml:60-126].

**ctest invocation.** Non-Linux lanes: `ctest . -j $CTEST_JOBS -C <build-type> --output-on-failure -LE requires_foundry` where `CTEST_JOBS = max(8, cores)` [VERIFIED: cmake.yml "Run tests" step]. The Linux lane wraps ctest in `dbus-run-session` + `gnome-keyring` unlock and, on aarch64 Debug only, applies a workflow-level exclusion set (`CTEST_EXCLUDE_REGEX` for six processing suites + `GTEST_FILTER="*-AccountManagement.SetPayoutAddress:ProcessingNodesTest.PostProcessing:ProcessingNodesModuleTest.SinglePostProcessing"`) for the MNN VulkanInstance assert class [VERIFIED: cmake.yml "Run tests (Linux)" comment block]. These are the pre-existing CI-level skips D-11's baseline list must cite verbatim. `-LE requires_foundry` excludes Foundry-dependent e2e suites deterministically [VERIFIED: cmake.yml comment on the Run tests step].

**Thirdparty consumption in this workflow.** `gh release download "$tag" --repo GeniusVentures/thirdparty -p "$FILE_NAME"` where, for non-tag runs, `tag = "<matrix.id>-$RESOLVED_BRANCH-<build-type>"` and `RESOLVED_BRANCH` resolves to `develop` for every non-main ref — i.e. **the matrix on the milestone branch consumes the develop rolling thirdparty releases** (`OSX-develop-Release`, `Windows-develop-Debug`, …) [VERIFIED: cmake.yml "Download thirdparty release" step]. This is the mechanical root of the Q3 carry-matrix incompatibility.

**Repo slug.** `git -C SuperGenius remote -v` → `git@github.com:GeniusVentures/SuperGenius.git` — the org/repo slug is **`GeniusVentures/SuperGenius`** [VERIFIED: this session].

**gh read-back surface (verified live this session, read-only).** `gh` 2.97.0 is installed and authenticated (`gh auth status`: logged in as `itsafuu`, token scopes include `repo`). Executed and working:
- `gh run list --repo GeniusVentures/SuperGenius [--workflow "Release Build CI"] [--branch develop] --json databaseId,conclusion,createdAt,headBranch` — returns the run inventory [VERIFIED: executed 2026-12-14; returned runs including 44603374199, 45504484532]
- `gh run view <id> --repo GeniusVentures/SuperGenius --json displayTitle,event,workflowName,jobs,status,conclusion` — returns per-job conclusions with job names like `build (OSX, Release)`, `build (Windows, Release)` [VERIFIED: executed against 45504484532 — 17 jobs listed]
- `gh run view <id> --log-failed` / `--log` — full step logs; greppable for failed test names and env values [VERIFIED: executed; extracted "The following tests FAILED" content and step env]
- `gh run watch <id> --repo ...` — live follow (D-12's named verb; not exercised this session, same CLI surface)
- `gh run view --job <job-id> --log` targets one job's log directly.

**Evidence artifacts available for capture (D-13):** run id + URL, the jobs JSON (conclusions per leg), the scoped-suite log sections from `--log` (crdt/graphsync/globaldb ctest output), failed-step output via `--log-failed`, and failure-only artifacts the workflow already uploads (node logs `test_bin/**/sgnslog*.log`, macOS crash reports, 14-day retention) [VERIFIED: cmake.yml "Upload node logs" / "Collect macOS crash diagnostics" steps]. Recommended trim policy (agent's discretion): keep the jobs JSON in full + only the scoped-suite and failing-step log sections, with the run id/URL as the canonical pointer.

**Current baseline state of the arbiter (D-11 targeting input).** Last develop `Release Build CI` runs: 2026-11-19 (44603374199) `failure`, 2026-11-12 ×2 `failure`, 2026-11-07 `failure`/`cancelled`, 2026-11-03 `failure` [VERIFIED: gh run list this session]. The 2026-11-19 run's jobs: OSX Debug/Release **success**, Linux x86_64/aarch64 Debug/Release **success**, Windows Debug success (no tests), **Windows Release failure** — the failing tests are `ProcessingDatatypesTest.*` in `processing_datatypes_test` (GPU/Vulkan texture-processing class), NOT any crdt/graphsync suite [VERIFIED: `gh run view 44603374199 --log-failed` this session]. So the pre-existing baseline failure class on the SC#1 arbiter is a processing-suite failure on the Windows+Release lane; the crdt/graphsync suites are green on the OSX and Linux lanes. Branch-level matrix runs for `dev_prioritizeroute` do not exist yet (the branch's runs would only appear via PR/dispatch).

### Q2 — Tag-build pipeline and iOS "run as expected" (D-15)

**Workflow identity and inputs.** `SuperGenius/.github/workflows/build-release-tags.yml` is `SuperGenius Tag Build`, `workflow_dispatch` ONLY, with inputs: `tag` (required — used as the checkout `ref`), `thirdparty_tag` (optional — "defaults to main tag if not specified; `main`/`develop` pull the rolling branch releases"), `zkllvm_tag`, per-leg build toggles, and `run_tests` (default **false**) [VERIFIED: build-release-tags.yml:1-100].

**THIRDPARTY_TAG consumption.** The "Download thirdparty release" step sets `THIRDPARTY_TAG: ${{github.event.inputs.thirdparty_tag || github.event.inputs.tag}}`, computes `DOWNLOAD_TAG` (the literal tag, or `<target-id>-<branch>-<type>` for `main`/`develop`), then `gh release download "${DOWNLOAD_TAG}" --repo GeniusVentures/thirdparty -p "${FILE_NAME}"` and extracts it into `THIRDPARTY_BUILD_DIR` [VERIFIED: build-release-tags.yml "Download thirdparty release" step]. **The `test_coldstorage` release exists and is consumable:** `gh release view test_coldstorage --repo GeniusVentures/thirdparty` → tag `test_coldstorage`, created 2026-10-28, with 16 assets including `OSX-Release.tar.gz` (211 MB), `OSX-Debug.tar.gz`, `iOS-Release.tar.gz`, `iOS-Debug.tar.gz`, `iOS-arm64-simulator-Release/Debug.tar.gz`, `Windows-Release/Debug.tar.gz` — asset names match the download step's `FILE_NAME` pattern exactly [VERIFIED: gh release view this session]. A sibling `test_coldstorage_rtti` release also exists; D-15 names `test_coldstorage`, which is also the older of the two.

**Empirical precedent (the proof shape for SC#4).** Run 45504484532 (2026-11-24, `workflow_dispatch`, headBranch `dev_coldstorage_additions`) used `tag: test_coldstorage` and `thirdparty_tag: test_coldstorage` [VERIFIED: `gh run view --log` this session — "Building for tag: test_coldstorage" / "Using thirdparty tag: test_coldstorage"]. Its `build (OSX, Release)` job **configured, built, linked, installed, and reached the "Run tests" step** — i.e. the complete link-against-coldstorage-statics chain succeeded on OSX with the moltenvk wiring in place (that branch carries it); the job then failed at ctest level (test failures, not link). That run is the mechanical template for this phase's SC#4 evidence — same pipeline, same thirdparty tag, but with `dev_prioritizeroute` + the carry as the SuperGenius side.

**OSX vs iOS — what "run as expected" can mean.**
- **OSX:** with `run_tests: true`, the tag-build's `RUN_TESTS` env includes OSX (verbatim: `inputs.run_tests && (matrix.target == 'Linux' || matrix.target == 'OSX' || (matrix.target == 'Windows' && matrix.build-type == 'Release'))`), so the OSX legs execute the full `ctest . -j N -C <type> --output-on-failure -LE requires_foundry` suite [VERIFIED: build-release-tags.yml env + "Run tests" step]. For OSX, "links and runs as expected" CAN be evidenced by an actual ctest run on the tag-build lane — the strongest available form.
- **iOS:** `build/iOS/CMakeLists.txt` contains, verbatim, `set(TESTING OFF)` [VERIFIED: `git show dev_prioritizeroute:build/iOS/CMakeLists.txt` — the `set(TESTING OFF)` line and the old `Vulkan_*` paths read this session; see Q3 for the verbatim path citation], and the workflow's own comment states "Android/iOS builds have no test binaries (their build dirs force TESTING OFF)" [VERIFIED: build-release-tags.yml RUN_TESTS comment]. The RUN_TESTS gate also structurally excludes iOS. **There is no automated runtime-execution lane for iOS anywhere in the pipeline.** Therefore, for iOS, "link and run as expected" is evidenced as: the `build (iOS, Debug)`, `build (iOS, Release)`, `build (iOS, arm64-simulator, Debug/Release)` jobs completing configure → `cmake --build` → `cmake --install` green (compile + link + install evidence), which is the maximum the pipeline can produce. If the operator wants literal runtime evidence beyond that, the only options are manual on `gv-OSX-Large` (e.g. the moltenvk handoff's verification vocabulary — `lipo -info`/`nm -arch arm64 _vkCreateInstance` on the linked archive, a `vkCreateInstance → 0` smoke binary, or running a built binary in the arm64 simulator) — operator-owned, not a pipeline artifact [CITED: moltenvk-static-migration-handoff.md §2.4]. Recommendation: scope SC#4's iOS clause to link+install green on the tag-build legs, with the OSX ctest run as the "run" evidence for the Apple family, and record the iOS-testing-OFF fact as the documented reason (the planner should state this explicitly in the plan so VERIFICATION checks the right thing).

**Dispatch mechanics without a new push.** The tag-build checks out `ref: ${{ github.event.inputs.tag }}` [VERIFIED: build-release-tags.yml checkout step]. `actions/checkout` accepts any ref, so the operator can dispatch with `tag: dev_prioritizeroute` (branch already on origin — no push needed). Caveat: the "Create or check release" step will then create a GitHub release named after the branch (RELEASE/RELEASE_TAG resolve non-empty for any non-empty `inputs.tag`). The cleaner alternative is the operator pushing a real SuperGenius tag at the carried HEAD (pushes are manual by the user per the standing rule — consistent). The Nov-24 precedent used a real SuperGenius tag (`test_coldstorage` at `41776b0c0`, the `dev_coldstorage_additions` head) [VERIFIED: git tag + gh logs this session].

### Q3 — The `dev_coldstorage_additions` carry (D-15)

**Branch topology (verified this session).** Merge-base of `dev_coldstorage_additions` and `dev_prioritizeroute` is `e28cdca1f` (PR #404). `dev_prioritizeroute` = `f29102810` (develop, PR #405) + the 22 milestone commits (15 files, 5334 insertions / 34 deletions). `dev_coldstorage_additions` carries the ENTIRE cold-storage milestone on top of the merge-base (~100+ commits: phases 07-19, plus `dev_blockstore`/`dev_ipfsrework` merges) [VERIFIED: `git log dev_prioritizeroute..dev_coldstorage_additions`, `git diff --stat f29102810 dev_prioritizeroute`]. **A merge would transplant the whole cold-storage milestone — categorically the wrong tool. The carry must be commit-selective.**

**The moltenvk-linking carry is exactly three commits** [VERIFIED: `git show --stat` this session]:
1. `866cb1e1c` "MoltenVK upgrade changes" — `build/OSX/CMakeLists.txt` (6 lines: the path swap, quoted verbatim below), `example/mnn_chunkprocess/CMakeLists.txt` (2 lines: dead `XCFRAMEWORK_PATH` removal), `src/processing/CMakeLists.txt` (4 lines: same cleanup), `SGProcessingManager` submodule pin `89d161b08` → `9ce1e3aa0`.
2. `7ac87cdad` "MoltenVK iOS upgrade changes" — `build/iOS/CMakeLists.txt` (6 lines: the same path swap for iOS), `SGProcessingManager` pin `9ce1e3aa0` → `dc8a994cb`.
3. `6888b9ca1` "build(cmake): link -ObjC on Apple…" — `build/OSX/CMakeLists.txt` + `build/iOS/CMakeLists.txt` (5 insertions each): `set_property(TARGET Vulkan::Vulkan APPEND PROPERTY INTERFACE_LINK_OPTIONS "-Wl,-ObjC")` with the ObjC-category-loader rationale comment.

The core path swap, verbatim (OSX; iOS is the same shape) [VERIFIED: `git show 866cb1e1c`]:
```cmake
-set(Vulkan_INCLUDE_DIR "${_THIRDPARTY_BUILD_DIR}/moltenvk/build/include")
-set(Vulkan_LIBRARY "${_THIRDPARTY_BUILD_DIR}/moltenvk/build/lib/MoltenVK.xcframework/macos-arm64_x86_64/libMoltenVK.a")
+# MoltenVK static install: single self-contained archive (prelinks
+# ShaderConverter/SPIRV-Cross/SPIRV-Tools) + Vulkan headers.
+set(Vulkan_INCLUDE_DIR "${_THIRDPARTY_BUILD_DIR}/moltenvk/include")
+set(Vulkan_LIBRARY "${_THIRDPARTY_BUILD_DIR}/moltenvk/lib/libMoltenVK.a")
```

**The SGProcessingManager side of the carry (the `Vulkan::Vulkan` imported target).** The submodule commits between the two pins are `f283695` "Moltenvk upgrade changes" (the `cmake/CommonBuildParameters.cmake` change: `_MVK_LIB` from `"${_THIRDPARTY_BUILD_DIR}/MoltenVK/build/lib/MoltenVK.xcframework/macos-arm64_x86_64/libMoltenVK.a"` → `"${_THIRDPARTY_BUILD_DIR}/moltenvk/lib/libMoltenVK.a"`, includes from `Vulkan-Headers/include` → `moltenvk/include`) plus `dc8a994` (comment clarification) and two F-01 docs commits [VERIFIED: `git -C SGProcessingManager log/diff 89d161b08..dc8a994cb` this session]. **The local submodule working tree is ALREADY checked out at `dc8a994` (detached)** — the carry's pin target — while `dev_prioritizeroute` HEAD records `89d161b08` [VERIFIED: `git -C SGProcessingManager rev-parse HEAD`; `git -C SuperGenius status --short` shows ` M SGProcessingManager`]. Carrying the pin therefore ALIGNS the recorded pointer with the locally checked-out state; no submodule fetch is needed (the commits exist locally).

**Cherry-pick is the clean carry — recommended.** The three commits' parent contexts match `dev_prioritizeroute`'s current files byte-for-byte: `build/OSX/CMakeLists.txt` and `build/iOS/CMakeLists.txt` on the branch still carry the old paths, verbatim [VERIFIED: `git show dev_prioritizeroute:build/OSX/CMakeLists.txt` / `build/iOS/CMakeLists.txt` — the `set(Vulkan_INCLUDE_DIR "${_THIRDPARTY_BUILD_DIR}/moltenvk/build/include")` lines are present, and `build/iOS/CMakeLists.txt` contains `set(TESTING OFF)`]. Sequence: `git cherry-pick 866cb1e1c 7ac87cdad 6888b9ca1` (in order; the second depends on the first's pin, the third on both path swaps). Cherry-pick preserves the original commit messages (which carry the load-bearing `-ObjC` rationale). The alternative shapes — a single squashed manual edit of the four CMake files + `git add SGProcessingManager` (after confirming the submodule is at `dc8a994`), or `git checkout dev_coldstorage_additions -- <4 files>` + pin update — produce the identical tree with less history; both are acceptable if the operator prefers one commit, but cherry-pick is the recommended default for traceability (agent's-discretion item "carry mechanics").

**What is deliberately NOT carried:** the CI-workflow deltas on `dev_coldstorage_additions` — `.github/workflows/build-release-tags.yml` (169 lines: the `cold_storage` dispatch input, `COLD_STORAGE_ARGS`, `SGNS_TEST_P99_BOUND_MS`, OSX GTEST_FILTER exclusions) and `.github/workflows/cmake.yml` (98 lines: cold-storage-ON legs) [VERIFIED: `git diff dev_prioritizeroute 41776b0c0 --stat -- <workflow paths>`]. Those belong to the cold-storage milestone; the current `build-release-tags.yml` on `dev_prioritizeroute` already has every input this phase needs (`tag`, `thirdparty_tag`, `run_tests`, leg toggles) [VERIFIED: file read this session]. Also NOT carried: GeniusSDK/GeniusWallet cmake path updates from the moltenvk migration (separate repos, outside the milestone's SuperGenius-only surface) [CITED: moltenvk-static-migration-handoff.md §1].

**Thirdparty tags (verified).** `git -C thirdparty tag -l` includes `test_coldstorage` (→ `1209fb5d7eaa…`, commit "fix(superbuild): minio-cpp dependency ordering + deterministic httplib features", an ancestor of the local `dev_db_storage` HEAD `8f0e194`) and `test_coldstorage_rtti` (→ `4a97e95f…`) [VERIFIED: this session]. The SuperGenius repo ALSO has a `test_coldstorage` tag at `41776b0c0` = `dev_coldstorage_additions` head — two distinct tags with the same name in two repos; the Nov-24 dispatch used both [VERIFIED: git + gh logs]. The SuperGenius tag-build consumes the thirdparty one via `thirdparty_tag`; the SuperGenius-side `tag` input needs its own ref (a new tag on the carried HEAD, or the branch name — see Q2).

**CRITICAL carry-compatibility matrix (the phase's top planning risk).** Thirdparty's moltenvk static-migration commits (`4c1f508` "MoltenVK upgrade and cmake build usage", 2026-10-29; `da17826` "fix(moltenvk): the merged static archive could be silently skipped at install", 2026-11-23) are contained ONLY in `dev_db_storage` — NOT in thirdparty `develop` (head `2c4f012`, 2026-11-11) [VERIFIED: `git branch -a --contains` this session]. The rolling `OSX-develop-Release` thirdparty release was created 2026-10-14 — BEFORE the migration [VERIFIED: `gh release view OSX-develop-Release` this session]. Consequences, stated plainly:

| Branch state | `cmake.yml` matrix OSX/iOS legs (develop rolling thirdparty, OLD layout) | Tag-build with `thirdparty_tag=test_coldstorage` (NEW layout) |
|---|---|---|
| `dev_prioritizeroute` WITHOUT carry | links (old paths match old layout) — current state; Nov-19 develop run OSX green [VERIFIED via gh] | would fail configure/link (old paths, new-layout asset) |
| `dev_prioritizeroute` WITH carry | **would fail configure** (`moltenvk/lib/libMoltenVK.a` absent in the old-layout rolling asset) | **links** — the Nov-24 run shape proves this wiring against this exact release [VERIFIED via gh] |

Mitigations for the plan: (a) sequence SC#1 matrix dispatches with `build_OSX_Debug/Release` and `build_iOS_*` toggled **off** while the carry is on the branch, and validate the Apple legs exclusively through the tag-build `test_coldstorage` lane (which is precisely SC#4's declared target: "links against the coldstorage-built statics"); (b) note honestly that a full PR-triggered matrix (all legs, no toggles) after the carry would run OSX and fail on the develop-thirdparty layout mismatch — resolving THAT requires a thirdparty develop-line update (out of milestone scope per REQUIREMENTS) or accepting a red OSX lane at PR time; this is an operator decision to surface, not a phase-internal one. Also note Windows/Linux/Android legs are unaffected by the carry (the change is Apple-only: the diff is confined to `build/OSX|iOS/CMakeLists.txt`, two Apple-gated `if(APPLE)` cleanups, and the SGProcessingManager APPLE-branch imported target) [VERIFIED: diffs read in full].

### Q4 — Flaky-class sweep surface (D-17, SC#2)

Complete inventory of the scoped suites' wall-time and port surface (scoped suites = `test/src/crdt`, `test/src/graphsync`, the multi-node blockchain tests, `account_messenger_test.cpp`; every `sleep_for`/`Sleep(` occurrence grepped this session):

**Phase 1's own tests (in-sweep by definition):**
| File:line | Site | Class | State vs SC#2 |
|---|---|---|---|
| `graphsync_dagsyncer_test.cpp:97` | `waitUntil` 5 ms poll (bounded, deadline-capped) | benign wait-for-condition | compliant — not a timing assertion |
| `graphsync_dagsyncer_test.cpp:1005` | 150 ms sleep "the renewed window past the override before the fetch starts" (admission-pacing pair #1) | **wall-time reliance aligned to the flat 100 ms backoff override** | SC#2 target — the class to engineer out (see the clock-source note below) |
| `graphsync_dagsyncer_test.cpp:1155` | 150 ms sleep "Past the expiry-bump the passing poll just wrote" (admission-pacing pair #2) | same | SC#2 target |
| `graphsync_dagsyncer_test.cpp:1821` | 1 ms sleep pacing the concurrent-mutation hammer ("Paced only to bound the debug-log volume") | volume pacing, not an assertion | compliant |
| `crdt_datastore_sync_health_test.cpp:105` | `waitUntil` 5 ms poll | benign | compliant |
| `crdt_datastore_sync_health_test.cpp:479` | 1300 ms sleep proving NO third rollup fires (frozen-clock negative assertion) | negative wait (bounded) | borderline-acceptable — asserts absence with generous margin; only flaky if the rollup cadence is broken (which is the point) |
| `crdt_datastore_sync_health_test.cpp:522` | 150 ms sleep "Past the expiry-bump the passing poll just wrote" | **wall-time reliance on blacklist expiry (flat 100 ms override)** | SC#2 target — same class as the graphsync pair |
| `globaldb_reliability_test.cpp` | zero `sleep_for`; all waiting via `ASSERT_WAIT_FOR_CONDITION` (25 s bounds) | compliant | OS-assigned ports + fabricated undialable route + documented teardown — already the SC#2 end-state shape |

**Pre-existing scoped-suite tests (audit surface per D-17 — "any scoped-suite test that touches blacklist/backoff timing or multi-node fixtures"):**
| File:line | Site | Class | Notes |
|---|---|---|---|
| `globaldb_erase_test.cpp:1007` / `:1444` | 8 s / 6 s `sleep_for` | multi-node fixture convergence pacing (pre-existing) | not blacklist/backoff timing; plain pre-convergence waits before bounded predicates; in-scope for audit, out of SC#2's named classes — planner triages |
| `crdt_atomic_transaction_test.cpp:75` | 50 ms sleep | small fixture pacing | benign |
| `crdt_datastore_test.cpp:1046/:1064` | 10 ms / 50 ms polls inside deadline-bounded loops | wait-for-condition | compliant |
| `multi_node_finality_fault_test.cpp:1056` | 300 ms sleep between `AddPeers` staging rounds ("the colliding simultaneous open never forms") | multi-node fixture staging (documented rationale) | SC#2's "documented teardown/staging" vocabulary — already documented in-file |
| `multi_node_finality_fault_test.cpp:1626/1631` | `SetBlacklistBackoffTimeoutForTest( 100 )` + local-struct RAII guard (`BlacklistBackoffOverrideGuard` destructor restores 0) | backoff override | **already RAII-guarded** — the Phase-1-research leak class (P14) is fixed here; no action beyond the audit note [VERIFIED: read this session] |
| `pubsub_graphsync_test.cpp`, `account_messenger_test.cpp` | zero `sleep_for` matches | — | clean |

**Port discipline in the scoped suites (D-19 audit input).** Every GossipPubSub in the scoped suites starts with `Start( 0, …)` (OS-assigned) — zero `Start( <nonzero>` matches in crdt/graphsync [VERIFIED: grep this session]. The multi-node finality suite uses **pinned-unique ports** 54301-54304, 54401-54404, 54501-54504, and the 546xx family (54601/54611/54621/54631/54641 + the runner's `kPorts{54631,54632,54633,54634}` with a `ReservePorts` bind-probe for collision detection) — all outside the production band [VERIFIED: grep + `multi_node_finality_fault_runner.cpp:22`]. The unit suites' fabricated route addresses use ports 4401-4407 / 4601-4610 on `/ip4/10.11.12.13` (never dialed — the fake seam) [VERIFIED: `makeAddresses` sites]. The fleet's fabricated undialable address is `/ip4/127.0.0.2/tcp/9` (port 9, discard — "never a production band nor a listening port on this host") [VERIFIED: globaldb_reliability_test.cpp:102-109]. **No scoped test uses a port in the production band.**

**Pre-existing fail/skip baseline (for D-11 targeting).** From the Nov-19 develop matrix run: Windows+Release fails on `processing_datatypes_test` (`ProcessingDatatypesTest.*` — GPU/Vulkan class) [VERIFIED via gh this session]; the workflow-level skips are: aarch64-Debug MNN exclusions (`CTEST_EXCLUDE_REGEX` + `GTEST_FILTER` list, quoted in Q1) and the `-LE requires_foundry` label [VERIFIED: cmake.yml]. On the local Windows Debug tree, the 34/34 Phase 1 baseline is green [CITED: 01-VERIFICATION.md]. The branch-level (dev_prioritizeroute) matrix state has no runs yet — the phase's first matrix run establishes it.

**The SC#2 clock-source note (planner decision required).** The two remaining 150 ms margin sleeps exist because blacklist expiry runs on the **system clock**: `GetCurrentTimestampMs()` at the `AddToBlackList`/`IsOnBlackList` sites (`graphsync_dagsyncer.cpp:1233`, `:1311`) and `GetCurrentTimestamp()` for CID-failure suppression (`:1462`, `:1482`) [VERIFIED: grep this session] — the injected `steady_now_` covers only the sort score read (:389), stats recency (:1553/:1565/:1635/:1640), and `GetSteadyClockNow` (:1701) [VERIFIED: same grep; graphsync_dagsyncer.hpp:45 documents the boundary, verbatim: "The existing getNode budget and the blacklist/CID-failure timestamps keep their current time sources untouched"]. Phase 1 deliberately deferred that migration as P7 hardening debt [CITED: 01-RESEARCH.md Pattern 1 scope discipline]. SC#2's wording ("assert state transitions and counters via the injected clock rather than elapsed wall time") is only literally satisfiable for blacklist/backoff if the planner either (a) migrates those 4 timestamp sites to `steady_now_()` — a bounded, dagsyncer-local production change (both static helpers are used only inside `graphsync_dagsyncer.cpp`; the TransactionManager's same-named methods are unrelated) [VERIFIED: workspace grep — 11 matches, only the dagsyncer pair + TransactionManager's own], which makes expiry fully `ManualClock`-deterministic and deletes the margin sleeps; or (b) keeps the flat-override + `waitUntil` + margin-sleep pattern and documents the margin sleeps as the accepted residue (they are generous: 150 ms vs a 100 ms override, and the `waitUntil` polls are deadline-bounded). Option (a) is the honest SC#2 end-state; option (b) is the smallest-diff end-state. The research recommends (a) — 4 sites, one file, all call sites verified — but flags it as a behavior-adjacent production change that must land as its own commit per the refactor-first rule, with the existing ladder/expiry tests re-run green.

### Q5 — Port defense (D-19)

**The production band, verified.** `GeniusNode.cpp:374-375`: `// Default port_seed (40001); Phase-1 config layer overrides from network_config.json when present.` / `if ( !InitNetwork( 40001, node_type_ ) )` [VERIFIED: grep this session]. The seed expands to **[40001, 40301]** — documented verbatim in `test/src/account/network_config_precedence_test.cpp:84` ("default port_seed (40001) resolves into [40001, 40301]") and in `test/src/bridge_race/bridge_race_fixture.hpp:334-336`, which also records the incident class: "40041+i was a *seed*, not a port -- GenerateRandomPort() expanded it to 40041-40351, which overlaps both the kernel ephemeral pool (32768-60999) and the production default band" [VERIFIED: grep this session].

**Current test-source state:** zero port-shaped uses of the band (Q4 inventory). Naive `\b40[0-9]{3}\b` greps over `test/src` produce false positives that must be excluded by design: `std::chrono::milliseconds( 40000 )` timeouts (`account_management_test.cpp:402`, `processing_multi_test.cpp:299/:375`, `processing_nodes_test.cpp:577`, `child_tokens_test.cpp:642`), large numeric literals (`184467440737…`), hex-string fixtures, and comments that *document* the band (`network_config_precedence_test.cpp:84`, `bridge_race_fixture.hpp:334-336`, `graphsync_dagsyncer_test.cpp:1036` "40000 > 30000") [VERIFIED: grep this session].

**Recommended gate shape (agent's-discretion item, prescriptive answer).** A port-context regex over `SuperGenius/test/src/**/*.{cpp,hpp}` — sweep the whole test tree (the incident class was in `bridge_race`, outside the crdt/graphsync dirs, proving the whole-tree sweep is the right scope):
```
(/ip4/[^\"']*/tcp/40[0-9]{3})          # multiaddress literals in the band
|(Start\(\s*40[0-9]{3})                # pubsub/host listen ports in the band
|(makeAddresses\(\s*40[0-9]{3})        # fabricated-address helper args
|(\bport\b[^;]{0,40}=\s*40[0-9]{3})    # port-named assignments
```
plus an optional tightening to the precise band `\b40(0[1-9]|[1-2][0-9]{2}|30[01])\b` when comment/chrono contexts are excluded. Expected result today: **zero matches** (the 543xx/544xx/545xx/546xx pins and 440x/460x fabricated ports all sit outside the band) — the gate's job is keeping it zero.

**Committed-check options (D-19 discretion):** (a) a plan verification step — the grep command above run as part of the phase's verification, output captured as evidence; (b) a small committed script (e.g. `SuperGenius/scripts/` or a ctest-registered check) making the gate standing. CLAUDE.md's "Gates, not promises" favors (b) for durable enforcement, but D-19 frames the deliverable as "audit + grep gate" with the shape at planner discretion, and the phase's smallest-diff discipline is real. **Recommendation: (a) for this phase** (the audit table + captured grep output committed in the phase dir satisfies D-19 as written), with (b) explicitly offered to the operator as follow-up hardening if they want a standing gate. No port-allocation helper is built either way (D-19).

### Q6 — Counter ground-truth validation (D-16, SC#3)

**The assertion surfaces (all pure snapshots, all `==`-assertable).** Per-peer: `GetPeerStatsSnapshot()` returns `std::map<PeerKey, PeerReliabilityStats>` with `dial_attempts / dial_failures / blocks_served` [VERIFIED: graphsync_dagsyncer.hpp:118-126 — struct read verbatim this session]. Skip reasons: `GetSkipCounters()` returns `SkipReasonCounters` with, verbatim [VERIFIED: graphsync_dagsyncer.hpp:148-158]: `in_flight_blocked`, `no_route`, `skipped_blacklist`, `skipped_cid_suppression`, `budget_exhausted`. Blacklist: `GetBlacklistSnapshot(peer)` → `failures / backoff_attempts / backoff_timeout_ms / ever_connected` [VERIFIED: hpp:129-136]. Job level: `CrdtDatastore::GetSyncHealth()` → `SyncHealth` with, verbatim [VERIFIED: crdt_datastore.hpp:113-137]: `pending`, `completed`, `failed`, `retrying`, `given_up`, `skip_counters`, `peer_stats`, `failure_records` (`std::map<CID, FailureRecord>` — `error`/`first_failure`/`last_failure`/`attempts`), `given_up_total`, `rollup_count` [VERIFIED: decl at crdt_datastore.hpp:366, impl at crdt_datastore.cpp:2488]. Phase 1 already asserts exact `==` on several of these (e.g. `EXPECT_EQ( live_stats.dial_attempts, 1 )`, `EXPECT_EQ( live_stats.blocks_served, 1 )` in `FailoverCreditLivePeerServed`; `EXPECT_EQ( health.skip_counters.in_flight_blocked, 1 )` in the sync-health suite) [VERIFIED: read this session] — the ground-truth tests extend a proven pattern, not a new one.

**Unit layer (FakeGraphsync + ManualClock, `GraphsyncDAGSyncerTest` fixture) — what the mechanics force.** The fixture builds a real `GossipPubSub` host + in-memory datastore + the fake + `ManualClock` injected via the ctor's `steadyNow` [VERIFIED: graphsync_dagsyncer_test.cpp SetUp, read this session]. The fake's ground-truth primitives: `requestLog()` records every `makeRequest(peer, cid)` in order (the dial truth — one entry per per-peer `getNode` iteration); `deliverBlock(cid, data)` fires the captured `BlockCallback` (a serve event); `failRequest(cid, RS_CANNOT_CONNECT)` is a connection-class failure; `setRequestState`/`completeRequest`/`silentCleanup`/`setRejectNext`/`failStaleRequest` script the state machine [VERIFIED: fake_graphsync.hpp read in full this session]. The fake deliberately keeps NO one-in-flight guard of its own ("ground truth stays in the code under test") — so consecutive `getNode` calls each dial [VERIFIED: fake_graphsync.hpp faithfulness notes]. Therefore the deterministic scenario math: **N dials to the dead peer = N `getNode` attempts that reach it before the blacklist/CID-suppression gates skip it** (each attempt contributes exactly one `requestLog` entry, one `dial_attempts`, and — on connection-class failure — one `dial_failures` and a `failures` bump); **M serves = M `deliverBlock` calls on armed requests** (the exactly-once gate: callback credits + generation-matched teardown, loop-side COMPLETED armed-lookup miss — pinned by `RecoveryRetryDeliveryCreditsChildRoutes`); **K no-route = K `getNode` calls on CIDs with zero route entries** (each returns `ROUTE_NOT_FOUND` and bumps `skip_no_route` exactly once). Caveats the scenario design must respect: the 4 s real `CID_FAILURE_SUPPRESSION` and the real 20 s `kTotalFetchTimeout` budget are wall-clock constants the fake cannot compress [CITED: 01-RESEARCH.md Pitfall 6]; the blacklist expiry window rides the flat-override + `SetBlacklistBackoffTimeoutForTest` seam (see Q4's clock note).

**Job-level layer (the `CrdtDatastoreSyncHealthTest` fixture) — the failure-reason attribution home.** This fixture is a full stack: real RocksDB + real `GossipPubSub` + `FakeGraphsync` + `ManualClock` + a real `CrdtDatastore` wired through a mirror broadcaster, with `announceRootCID()` driving the public `Broadcast → Next → HandleCIDBroadcast → EnqueueRootCID` chain a remote peer's announcement drives [VERIFIED: crdt_datastore_sync_health_test.cpp:180-330 read this session]. It is the only fixture where the D-16 failure-reason taxonomy is end-to-end drivable with exact counts: no-route (announcement for a CID with no route entries → `ROUTE_NOT_FOUND` → `skip_counters.no_route`), all-peers-exhausted (routes exist, every candidate skipped/failed → `ALL_ROUTES_EXHAUSTED`, distinct error in `failure_records`), in-flight-blocked (the vendored-guard rejection path → `IN_FLIGHT_BLOCKED` + counter), and given-up (8 ladder attempts → `JobStatus::GIVEN_UP`, `given_up`/`given_up_total` in `SyncHealth`) — Phase 1's `NoRouteDistinctFromAllRoutesExhausted`, `InFlightBlockedSurfacesInJobAccounting`, and the CR-02/CR-03 regressions already pin each reason individually [VERIFIED: test list read this session; CITED: 01-VERIFICATION.md]. The ladder's real 5 s base delay is fast-forwarded by the sanctioned `CrdtDatastore::ScheduleFailedRootRetryForTest` seam [VERIFIED: crdt_datastore.hpp:473, crdt_datastore.cpp:2888; used at sync-health test :409/:429/:645/:731]. Constants for exactness: `FAILED_ROOT_RETRY_BASE_DELAY{5}`, `MAX_FAILED_ROOT_RETRIES = 8`, `kSyncHealthRollupInterval{60}` [VERIFIED: crdt_datastore.hpp:796/:798/:815].

**Fleet layer (`GlobaldbReliabilityTest`) — what a deterministic seeded scenario yields.** The deterministic staging machinery exists and is proven: publisher seeds while the joiner is offline (the put's announcement finds no subscribers, so the joiner's only live route arrives with the explicit `BroadcastHeadsForTopics` AFTER the fabricated dead route is in place); the fabricated dead route goes in FIRST via `AddRoute` with a precondition assert on route order; one-direction `connectNodes` + mesh-subscription waits precede the explicit broadcast [VERIFIED: globaldb_reliability_test.cpp:424-500 read this session]. Current assertions are bounds (e.g. `EXPECT_GE( deadStats->second.dial_attempts, 1U )`, `EXPECT_GE( liveStats->second.blocks_served, 1U )`, `EXPECT_EQ( deadStats->second.blocks_served, 0U )`, and the e2e test's documented `2 ≤ deadDialsFinal ≤ 4` ladder bound) [VERIFIED: read this session]. Exact-count tightening analysis: in `FailoverCreditRealSwarm`'s shape the joiner's first fetch only happens after the announcement appends the live route (announcement-triggered enqueue), so a single `getNode` pass dials dead once (fast loopback-family rejection), fails, then dials live and serves — making `dial_attempts(dead) == 1`, `dial_attempts(live) == 1`, `blocks_served(live) == 1` defensible exact values; the variability levers that currently justify `GE` are (i) gossip mesh-join announcement redelivery (re-enqueue is gated by `pending_jobs_` state and the `IsCIDInCache` restart branch), (ii) the rebroadcast backstop, and (iii) the retry ladder firing if the live route arrives late (the e2e scenario deliberately lets the ladder fire — hence its 2..4 band). For D-16's fleet exactness: either tighten the failover/child-route scenarios to `==` (controlling levers i-iii by construction), or add one new fleet scenario engineered for exactness (dead-route-only first phase with a bounded, observed dial count, then live-route injection and `==` assertions on both peers' counters and the joiner's `SyncHealth`). The `0`-side exactness is already pinned (`blocks_served(dead) == 0`, `ever_connected == false`). OBS-01 log lines stay out of all of this (D-16: counters and SyncHealth only).

### Q7 — Baseline proof mechanics (D-11)

**The build tree compiles the working tree — this is the anchor fact.** `SuperGenius/build/Windows/Debug/CMakeCache.txt` pins every source dir to `W:/gnus/GeniusNetwork/SuperGenius/...` (e.g. `ProofSystem_SOURCE_DIR`, `SGProcessingManager_SOURCE_DIR` — the in-repo working tree) [VERIFIED: CMakeCache read this session]. Therefore a historical-commit test run must be produced by moving the **working tree** to that commit (or by standing up a second build tree, which the TESTING.md no-scratch-build convention forbids). A `git worktree add` alone is NOT sufficient evidence — the existing build tree would not see the worktree's sources.

**Recommended mechanic (cheap, safe on this host — verified conditions):**
1. Record state: `git -C SuperGenius status --short` (currently ` M SGProcessingManager`, ` M docs`, `?? test-data/` — no dirty tracked non-submodule files) [VERIFIED: this session] and the HEAD hash.
2. `git -C SuperGenius checkout f29102810` — **verified safe:** the 22-commit milestone diff touches 15 files (none of which are dirty in the working tree), and `f29102810` pins `SGProcessingManager` at `89d161b08` — byte-identical to `dev_prioritizeroute`'s pin — so the checkout does not move the dirty submodule gitlink; the submodule working dir stays at `dc8a994` (its Apple-only diff is inert for the Windows build) [VERIFIED: `git ls-tree f29102810 SGProcessingManager` + `git diff --stat f29102810 dev_prioritizeroute` this session].
3. Incremental rebuild of the scoped targets in the sanctioned tree: `cmake --build SuperGenius\build\Windows\Debug --target crdt_test graphsync_dagsyncer_test globaldb_integration_test --config Debug` — the 15-file diff makes this a minutes-scale rebuild.
4. Run the scoped failing test (binary or ctest `-R`), capture the output verbatim.
5. `git -C SuperGenius checkout dev_prioritizeroute`, rebuild the same targets, re-run the 34/34 confirmation.
6. Evidence: the checkout transcript (hashes), the test output at both commits, and the identical-failure-signature comparison (same test, same assertion) — committed to the phase dir per D-13.

**Alternative (if the failure signature needs the pre-milestone state of a file the dirty tree blocks):** `git stash push` first — not currently needed (no dirty tracked files). **Cost:** two incremental rebuilds. **What the evidence must state:** how the historical run was produced (commit hash + in-tree checkout in the sanctioned build tree), because the Debug tree is commit-pinned only through the working tree.

### Q8 — Local iteration loop (D-14)

Verified on disk this session:
- Build tree: `SuperGenius/build/Windows/Debug` (multi-config, generator `Visual Studio 17 2022`, cmake/ctest resolve from `C:\Strawberry\c\bin` on PATH) [VERIFIED: CMakeCache + Phase 1 research re-confirmed].
- Scoped test binaries present at `test_bin\Debug\`: `crdt_test.exe`, `globaldb_integration_test.exe`, `graphsync_dagsyncer_test.exe` [VERIFIED: directory listing this session].
- ctest registration verified: `ctest -N -C Debug -R "crdt_test|globaldb_integration_test|graphsync_dagsyncer_test"` → `Test #95: crdt_test`, `Test #96: globaldb_integration_test`, `Test #102: graphsync_dagsyncer_test` [VERIFIED: executed this session].
- Commands (the D-14 loop):
  - Build: `cmake --build "W:\gnus\GeniusNetwork\SuperGenius\build\Windows\Debug" --target <target> --config Debug`
  - One test: `& "SuperGenius\build\Windows\Debug\test_bin\Debug\<bin>.exe" --gtest_filter=<Fixture.Test>`
  - Suite: `ctest --test-dir "SuperGenius\build\Windows\Debug" -C Debug -R "crdt_test|globaldb_integration_test|graphsync_dagsyncer_test" --output-on-failure`
- No scratch builds (TESTING.md convention; D-14 locks Windows-Debug-only local validation — Release/Linux/OSX ride CI) [CITED: .planning/codebase/TESTING.md].

## Standard Stack

### Core
| Tool | Version | Purpose | Why Standard |
|---|---|---|---|
| `gh` CLI | 2.97.0 (authenticated, `repo` scope) | D-12 read-only CI read-back (`run list/view/watch`, `--log`, `--log-failed`), release queries (`release view/list`) | Verified live this session against `GeniusVentures/SuperGenius` and `GeniusVentures/thirdparty` |
| `git` (SuperGenius submodule + thirdparty + SGProcessingManager) | host git | D-11 baseline checkout, D-15 cherry-pick carry, branch/tag inspection | All mechanics verified this session |
| CMake + ctest (Strawberry-bundled, VS 17 2022) | existing tree | D-14 build + suite runs in the sanctioned Debug tree | Registration verified this session |
| GTest (`addtest()`) | ~1.14 vendored | All new ground-truth/hardening tests | House framework; new tests extend existing targets |
| GitHub Actions workflows (`cmake.yml`, `build-release-tags.yml`) | as-read | SC#1 arbiter; SC#4 tag-build lane | Read in full this session |

### Supporting
| Tool | Version | Purpose | When to Use |
|---|---|---|---|
| `ASSERT_WAIT_FOR_CONDITION` / `assertWaitForCondition` | testutil | All fleet/sync waits (10 ms poll, deadline-bounded) | Every new wait in tests — never raw sleeps |
| `BlacklistBackoffGuard` (test/src/graphsync) | Phase 1 asset | Flat-backoff override with RAII restore | Every test touching `SetBlacklistBackoffTimeoutForTest` |
| `FakeGraphsync` / `ManualClock` | Phase 1 assets | Unit-layer ground truth | D-16 unit scenarios |
| `ScheduleFailedRootRetryForTest` | Phase 1 seam | Fast-forward the failed-root ladder | D-16 given-up scenarios (avoids real 5 s×8 waits) |
| `GlobalDB::GetDagSyncer()` | Phase 1 accessor | Fleet-layer counter assertions | D-16 fleet scenarios |

### Alternatives Considered
| Instead of | Could Use | Tradeoff |
|---|---|---|
| Cherry-pick the 3 moltenvk commits | Squash-carry / path-checkout of the 4 files + pin | Identical tree, less history; cherry-pick keeps the `-ObjC` rationale messages — recommended |
| In-tree checkout for D-11 baseline | `git worktree` + second build tree | Worktree needs a scratch build (forbidden by convention); in-tree is minutes-cheap and verifiable |
| Plan-step grep gate (D-19) | Committed script + ctest registration | Standing enforcement vs smallest diff; recommend plan-step this phase, script as offered follow-up |
| Tag-build dispatch with `tag: dev_prioritizeroute` | Operator pushes a real SuperGenius tag at the carried HEAD | No-push dispatch is possible (branch on origin) but creates a branch-named release; a real tag is cleaner and pushes are operator-owned anyway |

**Installation:** none — zero new packages. The phase is entirely in-repo + already-installed host tooling.

## Package Legitimacy Audit

> This phase installs **no external packages** — no npm/PyPI/crates lookups were performed or needed (repo-local C++/CI research). All tooling (`gh`, `git`, `cmake`, `ctest`) was verified present and functional on this host by direct execution. No packages discovered via web search or training data; no registry legitimacy checks apply.

## Architecture Patterns

### System Architecture Diagram — the phase's evidence loops

```text
[Operator] --push/trigger--> (GitHub Actions: GeniusVentures/SuperGenius)
    |                             |
    |                     +-------+--------------------------------+
    |                     v                                    v
    |        cmake.yml "Release Build CI"            build-release-tags.yml
    |        (SC#1 arbiter)                          "SuperGenius Tag Build" (SC#4)
    |        matrix: OSX/Linux/Win+Release           workflow_dispatch inputs:
    |        RUN_TESTS -> ctest -LE requires_foundry   tag=<SuperGenius ref>
    |        thirdparty: <id>-develop-<type>           thirdparty_tag=test_coldstorage
    |        (develop rolling, OLD moltenvk layout)    (coldstorage statics, NEW layout)
    |                     |                                    |
    |                     v                                    v
    |             [gh run list/view/watch]  <--- read-only D-12 read-back --- [Phase agent]
    |             [gh run view --log*]                                          |
    |                     |                                                      v
    |                     +--> phase dir artifacts (D-13): run id, jobs JSON,    |
    |                          scoped-suite log sections, baseline docs          |
    |                                                                            |
    +<-- evidence requests (checkpoints negotiated per D-12 discretion) --------+

[Local Windows Debug tree (D-14)]                      [D-15 carry: cherry-picks
  cmake --build --target <scoped targets>               866cb1e1c -> 7ac87cdad -> 6888b9ca1
  ctest -R / --gtest_filter                             + SGProcessingManager pin dc8a994cb]
  |            ^                                        onto dev_prioritizeroute
  |            |                                                 |
  v            |                                                 v
[D-11 baseline: in-tree checkout f29102810          [SC#2/D-17 sweep: margin sleeps out,
 rebuild -> run -> capture -> checkout back          port gate, teardown docs]
 (identical-failure proof)]
```

### Recommended Project Structure (phase artifacts)

```text
.planning/workstreams/dagsync-reliability/phases/02-testing-integration-hardening/
├── 02-RESEARCH.md                 # this file
├── evidence/                      # D-13: captured CI/build evidence (trimmed)
│   ├── ci-<runid>-jobs.json       # gh run view --json jobs output
│   ├── ci-<runid>-scoped-suites.log   # trimmed ctest sections
│   ├── baseline-f29102810-<test>.log  # D-11 identical-failure proof
│   └── port-gate-sweep.txt        # D-19 grep output (expected: zero matches)
└── 02-VERIFICATION.md             # references the evidence artifacts

SuperGenius/ (code changes, all existing files)
├── src/crdt/impl/graphsync_dagsyncer.cpp   # (decision) 4 timestamp sites -> steady_now_
├── test/src/graphsync/graphsync_dagsyncer_test.cpp  # margin sleeps removed (with the above)
├── test/src/crdt/crdt_datastore_sync_health_test.cpp # margin sleep removed; ground-truth tests
├── test/src/crdt/globaldb_reliability_test.cpp       # fleet exact-count scenario(s)
├── build/OSX/CMakeLists.txt + build/iOS/CMakeLists.txt  # D-15 carry (cherry-picked)
├── example/mnn_chunkprocess/CMakeLists.txt + src/processing/CMakeLists.txt  # carry cleanups
└── SGProcessingManager (submodule pin -> dc8a994cb)
```

### Pattern 1: CI evidence capture (D-12/D-13)
**What:** operator triggers; agent reads back and commits trimmed artifacts.
**When to use:** every matrix/tag-build checkpoint.
```powershell
# Read-back surface (all verified executable this session, read-only):
gh run list --repo GeniusVentures/SuperGenius --workflow "Release Build CI" --branch dev_prioritizeroute --limit 5 --json databaseId,conclusion,createdAt
gh run view <runId> --repo GeniusVentures/SuperGenius --json jobs
gh run view <runId> --repo GeniusVentures/SuperGenius --log-failed   # failing steps only
gh run view <runId> --repo GeniusVentures/SuperGenius --log | Select-String -Pattern "crdt_test|globaldb_integration_test|graphsync_dagsyncer_test|The following tests FAILED"
```
Trim policy (discretion): keep jobs JSON + scoped-suite log sections + failing-step excerpts; the run id/URL is the canonical pointer to the full log (14-day artifact retention covers crash/node-log artifacts).

### Pattern 2: Baseline proof loop (D-11)
**What:** in-tree checkout of the pre-milestone commit, incremental rebuild in the sanctioned tree, identical-failure capture, restore.
**When to use:** for every scoped-suite failure suspected pre-existing.
```powershell
git -C W:\gnus\GeniusNetwork\SuperGenius status --short          # record (expect only submodule/test-data dirt)
git -C W:\gnus\GeniusNetwork\SuperGenius checkout f29102810
cmake --build W:\gnus\GeniusNetwork\SuperGenius\build\Windows\Debug --target crdt_test --config Debug
ctest --test-dir W:\gnus\GeniusNetwork\SuperGenius\build\Windows\Debug -C Debug -R "<failing-suite>" --output-on-failure
# capture output; then restore:
git -C W:\gnus\GeniusNetwork\SuperGenius checkout dev_prioritizeroute
cmake --build ... --target <scoped targets> --config Debug   # rebuild back; re-confirm 34/34
```
Safety preconditions verified this session: identical SGProcessingManager pin at both commits; no dirty tracked files; 15-file diff.

### Pattern 3: The moltenvk carry (D-15)
**What:** three cherry-picks + the submodule pin, in order, on `dev_prioritizeroute`.
```powershell
git -C W:\gnus\GeniusNetwork\SuperGenius\SGProcessingManager rev-parse HEAD   # expect dc8a994cb... (already checked out locally)
git -C W:\gnus\GeniusNetwork\SuperGenius cherry-pick 866cb1e1c 7ac87cdad 6888b9ca1
# Windows Debug rebuild + scoped suites stay green (the diff is Apple-only -> Windows object files unchanged)
```
**Validation (operator dispatch, agent read-back):** tag-build with `tag: <SuperGenius ref at carried HEAD>`, `thirdparty_tag: test_coldstorage`, legs toggled to OSX/iOS only; expect `build (OSX, *)` green (optionally `run_tests: true` for the ctest lane) and `build (iOS, *)` green (link+install; no test lane exists — Q2). Capture per Pattern 1.

### Pattern 4: Exact-count ground-truth test (D-16)
**What:** a scenario whose expected counters are derived from the mechanics, asserted with `==` on every surface.
**Shape (unit layer):**
```cpp
// Ground truth by construction: N getNode attempts at the dead route,
// M deliverBlock calls on armed requests, K no-route lookups.
EXPECT_EQ( deadStats.dial_attempts, N );
EXPECT_EQ( deadStats.dial_failures, N );
EXPECT_EQ( deadStats.blocks_served, 0 );
EXPECT_EQ( liveStats.dial_attempts, 1 );
EXPECT_EQ( liveStats.blocks_served, M );
EXPECT_EQ( syncer.GetSkipCounters().no_route, K );
EXPECT_EQ( syncer.GetSkipCounters().in_flight_blocked, J );
```
**Shape (job layer):** the `CrdtDatastoreSyncHealthTest` fixture + `announceRootCID` + `SyncHealth` field-by-field `==` (reason taxonomy per Q6). **Shape (fleet layer):** the `FailoverCreditRealSwarm` staging (seed-offline → dead-route-first → announce) with `==` tightened from `GE` where the variability levers are controlled by construction (Q6 analysis).

### Anti-Patterns to Avoid
- **Believing a green tag-build OSX job "runs" iOS** — iOS has `TESTING OFF`; its evidence ceiling is link+install (Q2).
- **Running the full `cmake.yml` matrix on the carried branch with OSX enabled** — the develop rolling thirdparty has the old moltenvk layout; the leg fails at configure for layout reasons, not code reasons (Q3 matrix). Toggle OSX/iOS off on dispatches; surface the PR-time consequence to the operator.
- **Merging `dev_coldstorage_additions`** — drags the entire cold-storage milestone (~100+ commits) onto the dagsync branch.
- **Suppressing/skipping a test to achieve green** — D-11 forbids adding skips; SC#1 requires fixing at cause.
- **Log-parsing assertions for OBS-01** — D-16 explicitly excludes log lines from measurement validation.
- **Round-tripping UTF-8 sources through PowerShell strings** during any test-file edit (host landmine).

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---|---|---|---|
| CI result inspection | Custom GitHub API scripts | `gh run list/view/watch --json/--log` | Installed, authenticated, verified this session; D-12's named tool |
| Historical-commit test runs | A second build tree / worktree build | In-tree checkout + incremental rebuild in the sanctioned Debug tree | The no-scratch-build convention; minutes-cheap; conditions verified (Q7) |
| The moltenvk link fix | Re-deriving the CMake wiring | Cherry-pick the three existing commits (+ pin) | The commits carry the `-ObjC` category-loader rationale; already proven against `test_coldstorage` (Nov-24 run) |
| Coldstorage statics consumption | Building thirdparty locally / modifying thirdparty | The existing `test_coldstorage` release via the tag-build's `thirdparty_tag` | D-15's locked lane; release verified present with all assets |
| Wait-for-condition in new tests | Raw sleep loops | `ASSERT_WAIT_FOR_CONDITION` / `waitUntil` | House pattern; deadline-bounded |
| Backoff compression | Manual set/reset of the override | `BlacklistBackoffGuard` (RAII) | The P14 leak class; guard exists |
| Fleet node assembly | New node recipes | The `NodeCollection`/`makeNode` recipe in `globaldb_reliability_test.cpp` | Encodes the scheduler-on-host-io, address-advertisement, and teardown lessons |

**Key insight:** every deceptively-simple piece of this phase (CI read-back, baseline checkout safety, the carry, exact-count staging) already has a proven in-repo or on-host pattern; the phase's risk concentrates in the carry/matrix sequencing decision (Q3) and the SC#2 clock-source decision (Q4), both of which are judgment calls this research has surfaced rather than infrastructure gaps.

## Common Pitfalls

### Pitfall 1: The carry silently breaks the SC#1 arbiter's Apple legs
**What goes wrong:** after the cherry-picks, a routine full-matrix run (PR-triggered or dispatch without toggles) fails OSX/iOS at configure — `moltenvk/lib/libMoltenVK.a` does not exist in the develop rolling thirdparty asset.
**Why:** the moltenvk static migration is only on thirdparty `dev_db_storage`; the rolling develop releases predate it (2026-10-14 vs 2026-10-29).
**How to avoid:** sequence matrix dispatches with `build_OSX_*`/`build_iOS_*` toggled off while the carry is on the branch; validate Apple through the tag-build `test_coldstorage` lane; surface the PR-time OSX consequence to the operator as an explicit decision.
**Warning signs:** tag-build OSX configure failure mentioning `libMoltenVK.a` (wrong thirdparty tag) or matrix OSX configure failure at the `Vulkan_LIBRARY` path (develop rolling asset).

### Pitfall 2: Treating a tag-build dispatch as agent-permitted
**What goes wrong:** an agent dispatches the workflow (or pushes a tag) — violating the standing rule that pushes/triggers are operator-owned.
**Why:** the workflows are dispatchable via `gh workflow run` with the authenticated token.
**How to avoid:** the phase ONLY reads (`gh run list/view/watch`); dispatch requests go to the operator at the negotiated checkpoints (D-12).
**Warning signs:** any `gh workflow run` / `git push` in an agent transcript.

### Pitfall 3: Baseline checkout dirt or submodule surprise
**What goes wrong:** checkout of `f29102810` refuses (dirty tracked files) or silently moves a submodule the local build depends on.
**Why:** working-tree state drifts (submodule pointers, untracked test-data).
**How to avoid:** record `git status --short` before/after; verified preconditions (identical SGProcessingManager pin; only submodule/test-data dirt); stash only if tracked dirt appears.
**Warning signs:** `error: Your local changes would be overwritten by checkout`.

### Pitfall 4: Exact fleet counts asserted where the ladder can fire
**What goes wrong:** `dial_attempts(dead) == 2` asserted in a scenario where the failed-root ladder's 5 s base delay can fire an extra retry before the live route lands — flaky by construction.
**Why:** the ladder is real wall time in fleet tests (no `ScheduleFailedRootRetryForTest` at the fleet layer).
**How to avoid:** engineer the ordering (live route arrives before the first ladder step, as `FailoverCreditRealSwarm` does) or keep the documented band for ladder-exposed scenarios (the e2e test's 2..4 shape) and put exactness in ladder-free scenarios.
**Warning signs:** fleet exact-count tests failing only under CI load.

### Pitfall 5: Windows Debug lane mistaken for suite-green evidence
**What goes wrong:** citing a green Windows Debug matrix job as SC#1 evidence — it builds but runs no tests (`RUN_TESTS` excludes Windows+Debug).
**Why:** the env gate is `Linux || OSX || (Windows && Release)`.
**How to avoid:** evidence per lane must cite only the RUN_TESTS lanes (OSX Debug/Release, Linux all, Windows+Release).
**Warning signs:** verification text citing "Windows Debug tests green".

### Pitfall 6: The margin sleeps "fixed" without the clock migration
**What goes wrong:** deleting the 150 ms sleeps without migrating the blacklist timestamps to the injected clock leaves the tests racy (the expiry-bump the sleep waits past still happens at wall time).
**Why:** the sleeps exist BECAUSE expiry is system-clock-driven (Q4's clock-source note).
**How to avoid:** migrate the 4 timestamp sites first (own commit, tests green), then remove the sleeps and assert the transition via the ManualClock; or keep the sleeps and document them as accepted residue. Never do the second without the first.
**Warning signs:** admission-window tests failing intermittently after a "cleanup" commit.

## Code Examples

### The port gate (D-19) — recommended pattern
```powershell
# Port-context sweep over the whole test tree (zero expected matches today):
cd W:\gnus\GeniusNetwork\SuperGenius\test\src
Select-String -Path (Get-ChildItem -Recurse -Include *.cpp,*.hpp).FullName `
  -Pattern '(/ip4/[^"'']*/tcp/40[0-9]{3})|(Start\(\s*40[0-9]{3})|(makeAddresses\(\s*40[0-9]{3})|(\bport\b[^;]{0,40}=\s*40[0-9]{3})'
# Production band reference: GeniusNode.cpp:375 InitNetwork(40001) -> [40001, 40301]
# (network_config_precedence_test.cpp:84; bridge_race_fixture.hpp:334-336)
```

### Evidence capture (D-12/D-13)
```powershell
gh run view <runId> --repo GeniusVentures/SuperGenius --json jobs | Out-File evidence\ci-<runId>-jobs.json
gh run view <runId> --repo GeniusVentures/SuperGenius --log |
  Select-String -Pattern "crdt_test|globaldb_integration_test|graphsync_dagsyncer_test" |
  Out-File evidence\ci-<runId>-scoped-suites.log
```

### The carry (D-15)
```powershell
git -C W:\gnus\GeniusNetwork\SuperGenius\SGProcessingManager rev-parse HEAD   # dc8a994cb... expected
git -C W:\gnus\GeniusNetwork\SuperGenius cherry-pick 866cb1e1c 7ac87cdad 6888b9ca1
cmake --build W:\gnus\GeniusNetwork\SuperGenius\build\Windows\Debug --target crdt_test graphsync_dagsyncer_test globaldb_integration_test --config Debug
ctest --test-dir W:\gnus\GeniusNetwork\SuperGenius\build\Windows\Debug -C Debug -R "crdt_test|globaldb_integration_test|graphsync_dagsyncer_test" --output-on-failure
```

### Blacklist timestamp migration (SC#2 decision — option (a))
```cpp
// graphsync_dagsyncer.cpp — the four sites (verified line numbers at HEAD 99dc6498f):
// :1233  uint64_t now = GetCurrentTimestampMs();          (AddToBlackList area)
// :1311  uint64_t now   = GetCurrentTimestampMs();          (IsOnBlackList area)
// :1462  cid_failures_[key] = GetCurrentTimestamp();        (RecordCIDFailure)
// :1482  const std::chrono::seconds failure_age{ GetCurrentTimestamp() - it->second };
// Replace the time source with steady_now_()-derived epoch counts (own commit,
// refactor-then-behave: existing ladder/expiry tests green before the test-side change).
```

## State of the Art

Not applicable — a repo-local verification phase; no external ecosystem adoption. The one external-behavior dependency (GitHub Actions semantics: workflow_dispatch ref selection, `actions/checkout` ref flexibility, `gh` CLI surface) was verified empirically this session rather than from documentation.

## Assumptions Log

| # | Claim | Section | Risk if Wrong |
|---|---|---|---|
| A1 | Tag-build dispatch with `tag: dev_prioritizeroute` (branch as ref) works mechanically — `actions/checkout` accepts any ref | Q2 | Low-moderate: if the team's conventions forbid branch-name releases, the operator pushes a real tag instead (both documented; the Nov-24 precedent used a real tag) |
| A2 | The carry's Windows-side effect is nil (Apple-only diff → no Windows relink) | Q3/Pattern 3 | Low: the diff is confined to Apple CMake branches; verified by reading the diffs — but a defensive scoped-target rebuild is cheap and in the pattern |
| A3 | Exact `== 1` fleet counts are defensible in `FailoverCreditRealSwarm`'s shape | Q6 | Low: if mesh-join redelivery injects extra dials in CI, tighten scenario staging or keep the documented band for that scenario; the ground-truth fleet scenario can be designed ladder-free |
| A4 | The 2026-11-19 develop run is representative of the current baseline (no runs since) | Q1 | Low: the phase's own first branch matrix run supersedes it; the baseline-proof mechanic (Q7) targets actual observed failures, not the assumed class |
| A5 | Migrating the 4 blacklist timestamp sites to the injected clock is behavior-preserving for production (in-memory entries, steady clock is valid for expiry math) | Q4 | Low-moderate: entries are never persisted; steady_clock is monotonic — but it is a production behavior-adjacent change needing its own commit + green suites; flagged for the planner's explicit decision |
| A6 | The `OSX-develop-*` rolling releases retain the old moltenvk layout (inferred from tag containment + creation date, NOT from asset inspection) | Q3 | Low: the inference rests on verified branch containment and the release's creation date preceding the migration; if wrong, the matrix/carry conflict disappears (harmless direction) — the warning text includes how to recognize either outcome |

**No HIGH-risk assumptions:** all load-bearing mechanics (gh surface, tag/release existence, commit identities and diffs, build-tree state, test surfaces) were verified by direct execution or file read this session.

## Open Questions (RESOLVED)

All four questions are resolved in the phase plans; each entry below carries its resolution pointer.

1. **SC#2 clock migration — do it or document the residue?** What we know: the 4-site migration makes the margin sleeps removable and SC#2 literally true; it is a bounded, single-file, dagsyncer-local change (verified call sites). What's unclear: whether the operator wants any production diff in a "hardening" phase beyond the carry. Recommendation: plan it as its own task with a go/no-go checkpoint; the fallback (keep + document the two sleeps) is explicitly compliant with D-17's "milestone surface only" tolerance. **RESOLVED - 02-01-PLAN.md, "Decisions and recorded assumptions" (the Q4 clock-source decision):** option (a) taken - the 4-site migration is 02-01 Task 1 per the orchestrator's binding guidance; the fallback exists but is documented as not taken.
2. **PR-time OSX lane strategy after the carry.** What we know: the mismatch is structural until thirdparty develop carries the moltenvk migration. What's unclear: the operator's preferred PR story (red OSX accepted vs thirdparty develop catch-up timed with the merge vs deferring the carry to merge-time). Recommendation: surface at the first CI checkpoint negotiation (D-12 discretion); the phase's own dispatches can avoid the conflict entirely via leg toggles. **RESOLVED - 02-03-PLAN.md Tasks 2-3:** surfaced as an explicit operator decision in the tag-build dispatch request and recorded in evidence/sc4-build-legs-verdict.md (the PR-time consequence record); the operator's answer is captured in 02-04-PLAN.md Tasks 2-3 (sc1-verdict.md).
3. **Which CI checkpoints trigger matrix runs** — the D-12-discretion item left to execution-time negotiation (post-carry vs phase-end vs both); the research's evidence-capture pattern works for any choice. **RESOLVED - both checkpoints:** the post-carry tag-build (02-03-PLAN.md Task 2) and the phase-end branch matrix plus optional final-state tag-build (02-04-PLAN.md Tasks 2-3).
4. **Fleet exactness scope** — tighten the two existing scenarios vs add one new exact-count scenario (Q6 analysis supports both; planner picks per effort). **RESOLVED - 02-02-PLAN.md Task 3:** tighten the two existing fleet scenarios, no new fleet TEST_F - the scenario inventory stays at 3 and EndToEndConvergenceBoundedDials keeps its documented ladder band.

## Environment Availability

| Dependency | Required By | Available | Version | Fallback |
|---|---|---|---|---|
| `gh` CLI (authenticated, repo scope) | D-12 read-back, release queries | ✓ | 2.97.0 | — (verified live) |
| git (SuperGenius/SGProcessingManager/thirdparty repos) | D-11, D-15 | ✓ | host git | — |
| Windows Debug build tree + ctest | D-14 loop | ✓ | VS 17 2022; 3 scoped suites registered (#95/#96/#102) | — |
| Thirdparty statics (local, `dev_db_storage` line) | Local linking | ✓ | built tree; `test_coldstorage` tag is an ancestor of local HEAD | — |
| `test_coldstorage` thirdparty release (remote) | SC#4 tag-build lane | ✓ | created 2026-10-28; all 16 platform assets verified | — |
| Self-hosted CI runners (`gv-OSX-Large`, `SG-WIN11`, `sg-ubuntu-linux`, `sg-arm-linux`) | Matrix + tag-build execution | ✓ (online as of the Nov-24 runs; resolved per-dispatch by the workflows' `pick` blocks) | — | Workflow falls back/pins per its own resolve-runners logic |
| Tag-build dispatch authority | SC#4 trigger | ✗ (agent) — operator-owned by standing rule | — | Request at negotiated checkpoints (D-12) |

**Missing dependencies with no fallback:** none for the phase's agent-executable work (the one operator-owned step — CI dispatch — is a designed delegation, not a blocker).
**Missing dependencies with fallback:** none.

## Security Domain

> ASVS Level 1 (`security_enforcement: true`, `security_asvs_level: 1`, `security_block_on: "high"`) [VERIFIED: .planning/config.json]. This phase adds no new attack surface: no new inputs parsed, no wire changes, no new endpoints; it hardens tests and carries Apple link wiring.

| ASVS Category | Applies | Standard Control |
|---|---|---|
| V2 Authentication | no | No auth surfaces; `gh` auth is host-side, read-only scope usage |
| V3 Session Management | no | — |
| V4 Access Control | no | No new exposed APIs |
| V5 Input Validation | yes (bounded) | The D-19 grep gate validates test sources against the production-port band (defense against accidental production-port capture by tests); no new runtime input paths |
| V6 Cryptography | no | No crypto changes; PeerId/multihash handling untouched |

| Pattern | STRIDE | Standard Mitigation |
|---|---|---|
| Supply-chain via CI thirdparty consumption (`THIRDPARTY_TAG`) | Tampering | Out of phase scope (operator-owned dispatch, private org releases); the phase consumes the pre-agreed `test_coldstorage` tag only and never dispatches itself |
| Test-port capture of production ports (DoS on prod nodes from CI) | DoS | The D-19 gate — the phase's deliverable |
| Baseline checkout mixing states (wrong commit tested) | Tampering (evidence integrity) | Q7's record-checkout-capture-restore loop with hashes in the evidence |

## Sources

### Primary (HIGH confidence — direct reads/executions this session, 2026-12-14)
- `SuperGenius/.github/workflows/cmake.yml` — read in full: triggers (:1-57), resolve-runners self-hosted pins (:60-126), RUN_TESTS env (:131), matrix (:146-278), thirdparty/zkLLVM download steps, Run tests / Run tests (Linux) steps incl. `-LE requires_foundry` and the aarch64-Debug MNN exclusion block, node-log + macOS-crash artifact steps
- `SuperGenius/.github/workflows/build-release-tags.yml` — read in full: dispatch inputs (tag/thirdparty_tag/zkllvm_tag/run_tests, leg toggles), "Download thirdparty release" step (THIRDPARTY_TAG resolution), OSX/iOS/Linux/Windows configure steps, optional test stage with the RUN_TESTS mirror comment, release create/upload steps
- `SuperGenius/src/crdt/graphsync_dagsyncer.hpp` — :45 (SteadyClockFn + boundary doc), :56-66 (BlacklistEntry), :103-110 (AttributionEntry), :116-127 (PeerReliabilityStats/PeerStatsSnapshot), :129-136 (BlacklistSnapshot), :146-158 (SkipReasonCounters), :165-172 (GetPeerStatsSnapshot/GetBlacklistSnapshot docs), :259-297 (accessors, kStatsIdleHorizon/kStatsDecayFloor, CID_FAILURE_SUPPRESSION), :418-419 (GetCurrentTimestamp/Ms decls), :541 (steady_now_)
- `SuperGenius/src/crdt/impl/graphsync_dagsyncer.cpp` — grep-verified clock sites: :137/:143 (ctor + clock binding), :389 (sort clock read), :1233/:1311 (GetCurrentTimestampMs blacklist sites), :1444/:1451 (statics), :1462/:1482 (cid_failures sites), :1553/:1565/:1635/:1640/:1701 (steady_now_ sites), :1293 (SetBlacklistBackoffTimeoutForTest)
- `SuperGenius/src/crdt/crdt_datastore.hpp` — :93-98 (JobStatus incl. GIVEN_UP), :101-111 (FailureRecord), :113-137 (SyncHealth — read verbatim), :366 (GetSyncHealth decl), :473 (ScheduleFailedRootRetryForTest), :796/:798 (FAILED_ROOT_RETRY_BASE_DELAY{5}/MAX_FAILED_ROOT_RETRIES=8), :815 (kSyncHealthRollupInterval{60}); `impl/crdt_datastore.cpp` :2488 (GetSyncHealth impl), :2888 (ScheduleFailedRootRetryForTest impl)
- `SuperGenius/test/src/graphsync/fake_graphsync.hpp` — read in full (scripting surface + faithfulness notes)
- `SuperGenius/test/src/graphsync/manual_clock.hpp` — read in full (kEpochBase, advance, toFn)
- `SuperGenius/test/src/graphsync/graphsync_dagsyncer_test.cpp` — fixture (:152-498), FailoverCreditLivePeerServed (:499-573), sleep sites :97/:1005/:1155/:1821 with comments, full 24-test list, makeAddresses/requestLog helpers
- `SuperGenius/test/src/crdt/crdt_datastore_sync_health_test.cpp` — fixture (:180-330: full-stack wiring + announceRootCID + serveBlockFromPeer), sleep sites :105/:479/:522 with context, 7-test list, skip-counter `==` sites (:500-504, :576)
- `SuperGenius/test/src/crdt/globaldb_reliability_test.cpp` — read in full: fabricated PeerId/address helpers (:85-110), NodeCollection/makeNode/connectNodes/teardown (:150-278), all three fleet tests with their assertion surfaces and the documented 2..4 dial bound (:806-823)
- `SuperGenius/test/src/graphsync/CMakeLists.txt` — addtest registrations read
- `SuperGenius/test/src/crdt/` + multi-node greps — complete sleep/port inventories (Q4 tables); `multi_node_finality_fault_test.cpp` :1626-1631 RAII guard read; `multi_node_finality_fault_runner.cpp:22` kPorts
- Git history (executed): SuperGenius `remote -v`, `branch -a`, `merge-base`, `log` both directions, `show --stat/--full-diff` of `866cb1e1c`/`7ac87cdad`/`6888b9ca1`, `ls-tree` submodule pins at HEAD/`f29102810`/`41776b0c0`, `diff --stat` branch/file surfaces; SGProcessingManager `rev-parse`, `log/diff 89d161b08..dc8a994cb`; thirdparty `tag -l`, `branch --contains 4c1f508/da17826`, `show -s` dates, `merge-base --is-ancestor`, `status`
- gh CLI (executed, read-only): `gh --version`/`auth status`; `gh run list` (repo + workflow/branch filters); `gh run view 45504484532 --json jobs` + `--log` (tag-build dispatch inputs + per-job conclusions); `gh run view 44603374199 --json jobs` + `--log-failed` (develop matrix baseline); `gh release list`/`gh release view test_coldstorage`/`gh release view OSX-develop-Release` on `GeniusVentures/thirdparty`
- Build tree (executed): `SuperGenius/build/Windows/Debug` listing, `test_bin\Debug` scoped binaries, CMakeCache source-dir pins, `ctest -N -C Debug -R <scoped>` registrations
- `.planning/config.json` — `nyquist_validation: false` (Validation Architecture section skipped per contract), `security_enforcement: true`/level 1/block high, `commit_docs: true`
- `GeniusNode.cpp:374-375` (port seed 40001) + `network_config_precedence_test.cpp:84` + `bridge_race_fixture.hpp:334-336` (band [40001, 40301] + incident class)

### Secondary (MEDIUM confidence — canonical planning docs, cited not re-derived)
- `.planning/workstreams/dagsync-reliability/phases/01-implementation/01-RESEARCH.md` — Phase 1 patterns carried forward (test-seam decisions D-06/D-08/D-09, pitfalls P13/P14, the P7 clock-migration deferral)
- `.planning/workstreams/dagsync-reliability/phases/01-implementation/01-VERIFICATION.md` — the 34/34 baseline, branch/HEAD/commit-span evidence, open advisories WR-03/WR-11, suite/binary inventory
- `.planning/workstreams/dagsync-reliability/phases/01-implementation/01-CONTEXT.md` — D-01..D-09
- `.planning/codebase/TESTING.md` — build-tree + ctest convention, no-scratch-build rule
- `moltenvk-static-migration-handoff.md` — the migration's consumer-surface inventory, verification vocabulary (lipo/nm/vkCreateInstance smoke), GeniusSDK/GeniusWallet scope note
- `SuperGenius/CLAUDE.md`, root `AGENTS.md` — engineering constraints (gates-not-promises, refactor-first, pre-PR checklist)

### Tertiary (LOW confidence)
- None — no training-data-only claims are load-bearing. A6's layout inference is explicitly labeled and bounded.

## Metadata

**Confidence breakdown:**
- CI/tag-build mechanics: HIGH — both workflow files read in full; gh read-back and release queries executed live
- Carry mechanics: HIGH — the three commits diffed in full; branch topology, submodule pins, and applicability contexts verified; the matrix-compatibility conflict established from verified branch containment + release dates (with the one inferential step logged as A6)
- Flaky-class sweep: HIGH — complete grep inventory with per-site classification; all load-bearing sites read with context
- Ground-truth validation design: HIGH — all three assertion surfaces and fixtures read this session; exactness mechanics derived from verified code behavior; fleet-exactness caveat documented honestly
- Baseline/local-loop mechanics: HIGH — build tree, ctest registrations, and checkout-safety preconditions verified on disk

**Research date:** 2026-12-14
**Valid until:** ~30 days for repo-local facts (re-verify the develop CI baseline state and runner availability at execution time — those are live-state facts by nature; re-verify line anchors if `graphsync_dagsyncer.cpp`/`crdt_datastore.cpp` change before planning)
