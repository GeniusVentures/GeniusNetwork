# D-11 Baseline: pre-existing failure and skip inventory on the SC#1 arbiter

**Plan:** 02-04 (Task 1 — tracer)
**Written:** 2026-12-15 (execution-time read-back; supersedes the planning-time characterization in 02-RESEARCH.md Q1 where they differ — see "Execution-time corrections")
**Evidence:** `evidence/ci-develop-runlist.json` (the live develop `Release Build CI` run inventory), `evidence/baseline-develop-winrelease-failed.log` (the trimmed Windows+Release failing-lane capture of run 44603374199)
**Purpose (D-11):** define what "green" means on the CI arbiter BEFORE the branch matrix is requested — which failures and skips are pre-milestone, and which lanes even run tests — so Task 2/Task 3 triage classifies against this document instead of papering over either kind.

---

## 1. The pre-existing failure baseline

### The reference run and why it is the anchor

The develop `Release Build CI` run inventory (captured to `evidence/ci-develop-runlist.json`, re-verified at execution time 2026-12-15): the latest ten develop runs are 2026-11-19 (44603374199, `failure`), 2026-11-12 ×2 (`failure`), 2026-11-07 (`failure` / `cancelled`), 2026-11-03 (`failure`), 2026-10-26 (`failure`), 2026-10-23 ×4 (`failure` / `cancelled`). **No newer develop run exists — run 44603374199 has NOT aged out and remains the execution-time baseline sample** (the Nov-19 state from 02-RESEARCH A4 still holds).

Run [44603374199](https://github.com/GeniusVentures/SuperGenius/actions/runs/44603374199) (2026-11-19T19:55:47Z, event `push`, displayTitle "Merge pull request #405 from GeniusVentures/fix/trust-genesis-bootstrap") has **headSha `f2910281031a6cd2b4ebc3d264d44480f113b07e` — the exact pre-milestone base commit `dev_prioriteroute` was cut from.** The baseline failure evidence is therefore anchored at the pre-milestone tree itself, which is precisely the commit the D-11 identical-failure proof loop (Task 3 / Q7) checks out. Of its 17 jobs, the ONLY failure is `build (Windows, Release)`.

### The Windows+Release lane's failure inventory (execution-time, authoritative)

The failing lane ran the full ctest: **`97% tests passed, 4 tests failed out of 145`** (Total Test time 1678.49 sec). The four failing suites, with signatures (full detail in `evidence/baseline-develop-winrelease-failed.log`):

| Suite (ctest) | Failing case(s) | Assertion signature | Class |
|---|---|---|---|
| `processing_datatypes_test` (#123) | **37 of 41** `ProcessingDatatypesTest.*` (Texture/Bool/Buffer/Float/Int/Mat2-4/Vec2-4/Tensor/Image/Audio/Ml/Volume/StringConformance Validation+Processing) | `SEH exception with code 0xc0000094` and `C++ exception "resource deadlock would occur"` thrown in the test body | GPU/Vulkan MNN processing class — **NOT a crdt/graphsync/globaldb scoped suite** (the class the plan named) |
| `crdt_test` (#95) | **1 of 52**: `CrdtDatastoreTest.FinalHeadBroadcastFiltersUnseenAncestors` | `crdt_datastore_test.cpp(783): Value of: waitForCondition(... GetHeadHeight( final_cid, "topic" ) ...)` — `Actual: false`, `Expected: true` (23.45 s) | multi-node head-broadcast waitForCondition timeout — **this IS a scoped suite** |
| `price_manager_test` (#113) | 1 of 32: `LocalPriceManagerTest.NConcurrentRequestsCollapseIntoOneCall` | `price_manager_test.cpp(409): Value of: ok[1]` — `Actual: false` | concurrent-collapse wait (price family) |
| `processing_subtask_queue_channel_pubsub_test` (#115) | 1 of 6: `ProcessingSubTaskChannelPubSubTest.QueueChannelImpostorEnvelopeIgnored` | `processing_subtask_queue_channel_pubsub_test.cpp(548): Expected equality of 1 and requestedNodeIds2.count("NODE_HONEST") — Which is: 0` | multi-node pubsub wait |

**Scoped-suite status on that lane:** `globaldb_integration_test` (#96) **Passed** (220.25 s); `crdt_test` failed the one case above; `graphsync_dagsyncer_test` **did not exist** — the ctest target is milestone-added (`test/src/graphsync/CMakeLists.txt` at `f29102810` registers only `pubsub_graphsync_test`, which Passed, #101, 24.76 s). No pre-milestone CI baseline exists for `graphsync_dagsyncer_test`; its baselines are the milestone's own local 34/34 (01-VERIFICATION.md) and 02-03's tag-build evidence.

### The green lanes of the reference run (the positive baseline)

- `build (OSX, Debug)` and `build (OSX, Release)`: **success** — full ctest ran and passed on both (RUN_TESTS lanes).
- `build (Linux, Debug/Release, Linux-x86_64)` and `build (Linux, Debug/Release, Linux-aarch64)`: **success** — all four RUN_TESTS lanes green (with the aarch64-Debug exclusion set below applied).
- `build (Windows, Debug)`: success — build/install only; the RUN_TESTS gate excludes this lane from testing.
- All six iOS and four Android legs: success — build/install only (no test lanes exist for either).
- `worker-tests`, `resolve-runners`: success.

Corroborating pre-existing environmental families on the Linux lanes (already documented in phase evidence): `evidence/sc4-build-legs-verdict.md` records the Linux tag-build lanes' `secure_storage_test` (no dbus secret service in the AlmaLinux container), multi-node timeout family (`multi_account_test`/`globaldb_integration_test` on hosted hardware), and `price_manager_test` live CoinGecko 403 class — identical families across two independent runs and the Nov-24 precedent run 45504484532. Task 2's Linux-lane triage classifies against those entries in addition to this document.

### Execution-time corrections to the planning-time characterization

02-RESEARCH.md Q1 characterized run 44603374199's Windows+Release failure as "the failing tests are `ProcessingDatatypesTest.*` … NOT any crdt/graphsync suite". **The full read-back shows four failing suites, one of which (`crdt_test`) is a scoped suite.** The research statement was incomplete (it named the dominant failure class, not the whole lane). This document and `baseline-develop-winrelease-failed.log` are the authoritative baseline. Consequences, stated for Task 2/Task 3 triage:

1. A `crdt_test` failure on the branch's Windows+Release lane whose signature matches `FinalHeadBroadcastFiltersUnseenAncestors` (waitForCondition timeout at `crdt_datastore_test.cpp:783`-shaped site) classifies against THIS baseline entry — documented pre-existing, not fixed in this phase — and is then subject to Task 3's D-11 proof (identical at `f29102810`) if doubt remains.
2. The counter-evidence is already in phase evidence: tag-build run 2 (49629884517, checkout 60a2cc16e — test-relevant source identical to final HEAD 02afc635f) ran Windows+Release ctest **146/146 green**, `crdt_test` Passed. A same-signature failure appearing only on the develop-thirdparty matrix lane (and not the tag-build lane) is strong evidence for the environmental/multi-node-wait family, not for a milestone regression.
3. The plan's expected "Windows+Release lane accepted red-with-baseline" note must be read as covering ALL FOUR baseline failures above, not only the processing class.

## 2. The pre-existing skip baseline (verbatim from `SuperGenius/.github/workflows/cmake.yml`)

**The RUN_TESTS lane gate** (build job env, cmake.yml:174) — quoted verbatim:

```yaml
RUN_TESTS: ${{ matrix.target == 'Linux' || matrix.target == 'OSX' || (matrix.target == 'Windows' && matrix.build-type == 'Release') }}
```

Structural facts that follow: **Windows+Debug builds without running tests** (its job is build/install evidence only — never citable as suite evidence, Pitfall 5); **iOS and Android never run tests** (their build dirs force `TESTING OFF`; no automated runtime lane exists for either).

**The ctest invocations** — the "Run tests" step (non-Linux lanes), verbatim:

```
run: ctest . -j ${{ env.CTEST_JOBS }} -C ${{ matrix.build-type }} --output-on-failure -LE requires_foundry
```

`-LE requires_foundry` deterministically excludes the Foundry-dependent e2e suites (`bridge_race_*`) on every RUN_TESTS lane — per the workflow's own comment: without the label exclusion those suites only "pass" via the fixture's runtime `GTEST_SKIP` PATH probe and would silently run for real (failing) if Foundry ever lands on a runner.

**The aarch64-Debug Linux exclusion set** — the "Run tests (Linux)" step applies, only when `matrix.abi == aarch64 && matrix.build-type == Debug` (the MNN `VulkanInstance` ctor asserts when `vkCreateInstance` fails on the ARM runner's EL8 lavapiipe ICD; Debug-only because `NDEBUG` compiles the assert out). Verbatim:

```bash
CTEST_EXCLUDE_REGEX="processing_datatypes_test|processing_conformance_cancellation_test|processing_conformance_hashing_test|processing_conformance_migration_test|processing_conformance_regression_test|processing_conformance_security_test"
GTEST_FILTER_VALUE="*-AccountManagement.SetPayoutAddress:ProcessingNodesTest.PostProcessing:ProcessingNodesModuleTest.SinglePostProcessing"
```

i.e. on Linux aarch64 Debug only: the six whole processing suites above are dropped from ctest, and three mixed suites are narrowed to exclude `AccountManagement.SetPayoutAddress`, `ProcessingNodesTest.PostProcessing`, and `ProcessingNodesModuleTest.SinglePostProcessing`. x86_64 Debug/Release and aarch64 Release keep full coverage. The scoped suites (crdt/graphsync/globaldb) are NOT excluded on any lane.

**The thirdparty develop-rolling tag resolution** (the root of 02-04 Task 2's Apple-leg toggle-off) — the build job env and the "Download thirdparty release" step resolve, verbatim:

```yaml
RESOLVED_BRANCH: ${{ (github.event_name == 'workflow_dispatch' && inputs.tag) || ((github.event.pull_request.head.ref || github.ref_name) == 'main' && 'main' || 'develop') }}
```

```bash
tag="${{ matrix.id }}-$RESOLVED_BRANCH-${{ matrix.build-type }}"
gh release download "$tag" --repo GeniusVentures/thirdparty -p "$FILE_NAME"
```

Every non-main ref (including `dev_prioriteroute`) resolves to `develop`, so the matrix consumes the **develop rolling thirdparty releases** (`OSX-develop-Release`, `Windows-develop-Debug`, …) — which predate the moltenvk static migration (the carry/matrix incompatibility recorded in `evidence/sc4-build-legs-verdict.md`: the Apple legs would fail at configure for layout reasons, not code reasons).

## 3. The D-11 policy statement

- Failures proven **identical at the pre-milestone commit `f29102810`** (via the in-tree checkout loop of Task 3 / Q7) are **documented baseline**: not this milestone's regression, and not fixed in this phase.
- **Pre-existing skips stay** (Section 2's inventory: `-LE requires_foundry`, the aarch64-Debug exclusion set, the structural RUN_TESTS lane gate) — they are the arbiter's standing configuration, not this phase's doing.
- **This phase adds no skips or suppressions of its own**: the phase's commits add no gtest skip macros, no ctest `-E` additions, no `GTEST_FILTER` exclusions, and touch no `cmake.yml` test-lane configuration (the 02-03 carry/GITHUB_TOKEN commits touch `.github/workflows` release/runner plumbing only, not test-lane config). Any green achieved by suppression fails this plan's review (SC#1).
- The tolerated pre-existing failure/flakiness kind is documented (this file + sc4-build-legs-verdict.md's environmental families); **only NEW flakiness triggers engineering work** (D-18) — and the eventual PR's own CI runs are the repeat evidence.

## 4. The pre-milestone base identity

- **Base commit:** `f29102810` (develop; the merge commit of PR #405 "fix/trust-genesis-bootstrap") — the commit `dev_prioriteroute` was cut from. The reference baseline run 44603374199 checked out exactly this commit (headSha above), so its Windows+Release failures ARE the pre-milestone state's failures.
- **The Phase-1 milestone span** (cited from `01-VERIFICATION.md`): `git rev-list --count f29102810..99dc6498f` → **22 commits** (plans 01-01..01-04 plus the 01-05/01-06 gap-closure pairs CR-01..CR-04), 15 files, 5334 insertions / 34 deletions; local baseline **34/34** scoped tests green in the sanctioned Debug tree.
- **Phase-2 additions on the branch since** (execution-time `git log --oneline f29102810..HEAD`): `e6e77cad0` (02-01 clock migration), the three-commit moltenvk carry `21e89e8de`/`df6b2b232`/`850e5a14c` (SGProcessingManager pinned at `dc8a994cb`), the 02-02 test commits `2e0c125bb`/`db73c9c75`/`0f10b0891`, `60a2cc16e` (02-03 self-hosted runner pinning, tag `test_prioriteroute`), and `475aa32bd` + `02afc635f` (GITHUB_TOKEN release-step fixes, operator-directed during the 02-03 checkpoint). Current HEAD **`02afc635f`** = 32 commits above `f29102810`, and **origin/dev_prioriteroute is already at `02afc635f`** (verified via `git ls-remote` this session — the Task 2 dispatch needs no push).

## 5. The scoped-suite flake family (added by 02-04 Task 3 — the D-18 tolerated kind)

The multi-node `waitForCondition`/`assertWaitForCondition` timeout family also produces **scoped-suite flakes on single CI lanes**, documented here as the tolerated pre-existing kind (D-11/D-18: not fixed in this phase; only NEW flakiness triggers engineering; the eventual PR's own CI runs are the repeat evidence):

| Instance | Lane / run | Suite + case | Signature |
|---|---|---|---|
| Baseline anchor (pre-milestone, at the exact base commit `f29102810`) | develop `Release Build CI`, Windows+Release, run 44603374199 (2026-11-19) | `crdt_test` — 1 of 52: `CrdtDatastoreTest.FinalHeadBroadcastFiltersUnseenAncestors` | `crdt_datastore_test.cpp(783)` waitForCondition timeout (23.45 s) — §1 above |
| Phase-end instance (the final tree, test-source-identical `60a2cc16e`) | tag-build run 49629884517 (2026-12-15), Linux aarch64 Debug, runner `sg-arm-linux` ONLY | `globaldb_integration_test` — 1 of 32: `GlobalDBErasePrunedMeshTest.FreshNodeBootstrapsPrunedHistoryServedByFullNode` | two 25 000 ms `Timed out waiting for condition` waits (`globaldb_erase_test.cpp:1423` + the preceding bootstrapped-heads wait) → ladder-count (`GetFailedRootRetryCountForTest` 1 vs 0) and `entryApplied` equality failures; the `All route candidates exhausted for CID` / `graphsync stream read error` multi-node P2P noise in the same window |

**The D-11 proof loop's result for the phase-end instance** (`evidence/baseline-f29102810-repro.log`): the failure does NOT reproduce locally at EITHER commit — HEAD `02afc635f` (`globaldb_integration_test` Passed 96.29 s) or the base `f29102810` (Passed 88.96 s; the exact fixture OK in 7.9 s) — while the same suite Passed on the SAME runner in the Release config (95.39 s) and on every other lane of the run. The failing test file `test/src/crdt/globaldb_erase_test.cpp` is byte-identical between `f29102810` and HEAD (the fixture exists at `f29102810:globaldb_erase_test.cpp:1310`; the `GetFailedRootRetryCountForTest` seam pre-exists at `f29102810:crdt_datastore.hpp:430`). **Classification: lane-conditional flakiness in this pre-existing family — not a deterministic milestone regression (local green at both commits rules that out), not fixed in this phase.** The plan's rigid "absent at f29102810 → milestone-caused" fork does not fit a non-reproducible lane flake; the reasoning is recorded in the repro log (a surfaced deviation, not a silent reclassification).

---

*This baseline was captured and committed BEFORE the branch matrix run was requested (the tracer ordering): what "green" means on the arbiter is now documented from live CI evidence. §5 appended 2026-12-15 by the Task 3 triage (commit follows in this plan's evidence commit).*
