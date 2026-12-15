# SC#4 Build-Legs Verdict: the moltenvk carry links and runs against the coldstorage-built thirdparty statics

**Plan:** 02-03 (D-15 moltenvk carry / SC#4 build-leg validation)
**Verdict date:** 2026-12-15
**Evidence:** `evidence/tag-build-run-jobs.json` (both runs' jobs, per-step conclusions), `evidence/tag-build-apple-legs.log` (trimmed Apple-leg log sections + non-Apple failure signatures), run URLs below
**Validation target (D-15):** "Mac AND iOS must link and run as expected — not merely 'compiles'."

## The two runs

The operator dispatched the SuperGenius Tag Build (`build-release-tags.yml`, `workflow_dispatch`, `thirdparty_tag=test_coldstorage`, `zkllvm_tag=develop`, `run_tests=true`) twice:

| Run | Id / URL | Dispatched from | Checkout | Runners | Overall |
|---|---|---|---|---|---|
| 1 | [49490546405](https://github.com/GeniusVentures/SuperGenius/actions/runs/49490546405) | tag `test_prioriteroute` (then at 850e5a14c — pre-pin workflow) | 850e5a14c (the carry tip) | GitHub-hosted (the availability probe is blind: the repo endpoint sees 0 runners because the fleet is org-level registered; the org endpoint 403s for the `GNUS_TOKEN_1` PAT → silent hosted fallback) | failure |
| 2 | [49629884517](https://github.com/GeniusVentures/SuperGenius/actions/runs/49629884517) | `dev_prioriteroute` @ 60a2cc16e (workflow WITH self-hosted runner pinning) | tag `test_prioriteroute` (resolved to 60a2cc16e at run time — same SuperGenius source as 850e5a14c; the intervening commits are workflow-only and plan 02-02 test commits) | self-hosted fleet (sg-ubuntu-linux/-3, hp-*-linux-cicd class, SG-I9-WIN11, gv-OSX-Large/-2/-3) | failure |

Both runs' overall `failure` conclusions are entirely accounted for by (a) the release-create step 403 on every leg that reached it (operator-side infra — see "The release-403 class" below) and (b) pre-existing environmental test-failure families on Linux (and, on hosted runners only, OSX) — **none of which is a link, build, or install failure**. The moltenvk carry is validated by the build+link+install+test evidence below, judged per-leg.

## Verdict table — the Apple legs (the SC#4 surface)

| Leg | Run 1 (hosted, checkout 850e5a14c) | Run 2 (self-hosted, checkout 60a2cc16e) | What it proves |
|---|---|---|---|
| build (OSX, Debug) | configure → build → link → install green; ctest 147/148 (only `globaldb_integration_test` failed — a hosted-runner multi-node timeout) | configure → build → link → install green; **ctest 148/148 — 100% tests passed** (incl. the scoped suites) | Mac links AND runs against the coldstorage statics |
| build (OSX, Release) | configure → build → link → install green; ctest 147/148 (only `multi_account_test` failed — a hosted-runner multi-node timeout) | configure → build → link → install green; **ctest 148/148 — 100% tests passed** (incl. the scoped suites) | Mac links AND runs against the coldstorage statics |
| build (iOS, Debug) | configure → build → link → install green (→ release-step 403) | configure → build → link → install green (→ 403) | iOS links and installs — the pipeline maximum |
| build (iOS, Release) | configure → build → link → install green (→ 403) | configure → build → link → install green (→ 403) | iOS links and installs — the pipeline maximum |
| build (iOS, arm64-simulator, Debug) | configure → build → link → install green (→ 403) | configure → build → link → install green (→ 403) | iOS-sim links and installs — the pipeline maximum |
| build (iOS, arm64-simulator, Release) | configure → build → link → install green (→ 403) | configure → build → link → install green (→ 403) | iOS-sim links and installs — the pipeline maximum |

Scoped-suite evidence (OSX, run 2 — the "run" half of SC#4 for the Apple family):

- Run 2 OSX Debug: `graphsync_dagsyncer_test` **Passed 28.42 s**, `crdt_test` **Passed 65.16 s**, `globaldb_integration_test` **Passed 154.84 s**; `100% tests passed out of 148`
- Run 2 OSX Release: `graphsync_dagsyncer_test` **Passed 28.86 s**, `crdt_test` **Passed 46.64 s**, `globaldb_integration_test` **Passed 139.45 s**; `100% tests passed out of 148`

The link wiring is proven by the configure step itself finding the moltenvk static archive at the carried path in every Apple leg of both runs — 12 captured `-- Found Vulkan: …/thirdparty/build/<OSX|iOS>/<Debug|Release>[/arm64-simulator]/moltenvk/lib/libMoltenVK.a (found version "1.4.357")` lines (6 Apple legs × 2 runs; see `tag-build-apple-legs.log`). The `-Wl,-ObjC` link property was exercised by every Mac/iOS link (the build and install steps completed; the install tree includes `SuperGeniusConfig.cmake` in every iOS leg — full-tree install evidence in the log).

**The iOS arm64-simulator legs built, linked, and installed green in BOTH runs** — the planning-time caveat that no tag-build precedent existed for the simulator target is resolved: this plan's two runs are that precedent (on hosted AND self-hosted runners).

## The iOS evidence-ceiling statement

`SuperGenius/build/iOS/CMakeLists.txt` contains `set(TESTING OFF)` (line 31), the workflow's own comment states Android/iOS builds have no test binaries ("their build dirs force TESTING OFF" — build-release-tags.yml:212), and no automated runtime-execution lane for iOS exists anywhere in the pipeline. **Therefore, for iOS, "link and run as expected" is evidenced as configure + build + link + install green — the maximum the pipeline can produce.** Manual runtime evidence on gv-OSX-Large (`lipo -info` / `nm -arch arm64 _vkCreateInstance` on the linked archive, a `vkCreateInstance → 0` smoke binary, or running a built binary in the arm64 simulator, per the moltenvk-static-migration-handoff §2.4 vocabulary) remains available to the operator but is not a pipeline artifact. The Task 2 dispatch request's item-3 supplementary-smoke question was answered by the operator's choice not to perform the manual smoke during the checkpoint window (no smoke transcript was provided) — the ceiling statement above is the complete iOS answer for this phase; the smoke stays an operator-owned optional follow-up.

## The carry/matrix incompatibility record (the PR-time OSX-lane decision — an OPERATOR decision)

The develop rolling thirdparty releases (created 2026-10-14) predate the moltenvk static migration (landed 2026-10-29 on the `dev_db_storage` line only). With the carry on the branch, the `cmake.yml` matrix OSX/iOS legs — which consume the develop rolling thirdparty — would fail at **configure** for layout reasons (`moltenvk/lib/libMoltenVK.a` absent in the old-layout rolling asset), not code reasons. Consequences:

- **This phase:** plan 02-04's matrix dispatches toggle the Apple legs off; Apple validation rides this tag-build `test_coldstorage` lane (done — this verdict).
- **PR time (operator decision, not a phase-internal one):** a PR-triggered full matrix would run OSX red on the layout mismatch until thirdparty develop carries the migration. The operator chooses between (a) accepting a red OSX lane at PR time, (b) timing a thirdparty develop catch-up with the merge, or (c) deferring the carry to merge-time.

## The Windows/Linux non-regression note

The carry is Apple-only by diff (the four CMake files plus the Apple-branch `Vulkan::Vulkan` imported target; `git show --stat` of 21e89e8de / df6b2b232 / 850e5a14c). The local Windows Debug scoped suites stayed green after the carry (Task 1 evidence: `graphsync_dagsyncer_test` 25/25, `crdt_test`, `globaldb_integration_test` — ctest 3/3 in the sanctioned Debug tree). The tag-build runs corroborate: Windows Release build+install+tests green in both runs (run 2 on SG-I9-WIN11: scoped suites `crdt_test` 52.98 s, `globaldb_integration_test` 117.85 s, `graphsync_dagsyncer_test` 36.91 s all Passed; `100% tests passed, 0 tests failed out of 146`); Windows Debug build+install green in both runs. The Linux legs build+install green in both runs; their test failures are pre-existing environmental families (below), the same families in both runs — none plausibly related to an Apple linking change.

## Classification of the non-carry failures (D-11 baseline — documented, not fixed)

**1. The release-403 class — operator-side infra (not a code failure).** Every leg that reached the "Create or check release" step in either run failed it with `HTTP 403: Resource not accessible by personal access token (https://api.github.com/repos/GeniusVentures/SuperGenius/releases)` — the `GNUS_TOKEN_1` PAT lacks release-create permission. Classified as operator-side infrastructure with operator agreement; Apple legs are judged by build+tests only. **Fix trail (operator-directed, landed during the checkpoint window):** SuperGenius `475aa32bd` (tag-build release steps use `GITHUB_TOKEN` — activates on the next dispatch from `dev_prioriteroute`), SuperGenius `02afc635f` (same fix for the `cmake.yml` rolling-release steps — activates when the branch merges to develop/main), thirdparty `bfcec3f` (`dev_db_storage` build.yml release steps — unpushed), GeniusSDK `421293d` (develop `build-release-tag.yml` + `cmake.yml` release steps — unpushed). Precedent: the GeniusWallet 1b3ac32 / PR #300 GITHUB_TOKEN migration. A re-run of an already-completed run would still 403 (reruns pin to the original workflow commit) — a fresh dispatch is the proof vehicle.

**2. The Linux/OSX-hosted test-failure families — pre-existing environmental, identical families in both runs, NOT carry-related.**
- `secure_storage_test` (all 4 Linux legs, both runs): `Failed to execute program org.freedesktop.secrets: Operation not permitted` — no dbus secret service in the AlmaLinux container (`docker-default (enforce)` profile).
- `multi_account_test` / `globaldb_integration_test` (Linux+hosted-OSX instances): `assertWaitForCondition` timeouts on `GeniusNode` `TIMEOUT_TRANSFER`/`TIMEOUT_MINT` multi-node P2P waits. Note: on the self-hosted fleet (run 2) **both OSX legs ran 148/148 green** — the two hosted-OSX failures (one per leg) are this same multi-node-timeout family on hosted hardware.
- `price_manager_test` (Linux x64 Release + aarch64 Release, run 2): live CoinGecko tier-1 fetch blocked (`price fetch blocked: HTTP 403`) — rate-limit/WAF against the CI egress IP.
- Run 1 only, Android legs (all 4): "Configure Linux host" apt 404s (`uuid-dev_2.41.3-3ubuntu2.2_amd64v3.deb` etc.) — stale apt index vs live pool on fresh hosted ubuntu-26.04 images, no `apt-get update` in the step. Gone on the self-hosted fleet in run 2. The optional `apt-get update` hardening for any future hosted fallback is parked by operator choice.

These families are the input to plan 02-04's D-11 baseline documentation and scoped-suite triage; none is a regression this milestone caused (the Nov-24 precedent run 45504484532 on `dev_coldstorage_additions` exhibited the same Linux environmental families; its OSX legs failed ctest too, while this plan's run 2 OSX legs are 148/148 — strictly better than the precedent).

## The SC#4 conclusion

**The develop-side code (dev_prioriteroute + the three-commit moltenvk carry, SGProcessingManager pinned at dc8a994cb) compiles, links, installs, and — on OSX — runs its full ctest suite green against the coldstorage-built thirdparty statics (test_coldstorage release), proven by two operator-dispatched tag-build runs covering all six Apple legs on both GitHub-hosted and self-hosted runners, with the scoped suites (crdt_test / globaldb_integration_test / graphsync_dagsyncer_test) passing on OSX; for iOS the evidence is link+install green, the pipeline's maximum, because `build/iOS/CMakeLists.txt` sets `TESTING OFF` and no automated iOS runtime lane exists.** No link regression appeared on any leg of either run — Apple, Windows, Linux, or Android. The carry/matrix consequence (develop-rolling-thirdparty OSX/iOS legs would fail at configure until thirdparty develop carries the migration) is recorded above as the operator's PR-time decision.
