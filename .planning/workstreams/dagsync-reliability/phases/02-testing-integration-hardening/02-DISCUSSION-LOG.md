# Phase 2: Testing & Integration Hardening - Discussion Log

> **Audit trail only.** Do not use as input to planning, research, or execution agents.
> Decisions are captured in CONTEXT.md — this log preserves the alternatives considered.

**Date:** 2026-12-14
**Phase:** 2-Testing & Integration Hardening
**Areas discussed:** Suite scope & baseline, Platform matrix, Ground-truth test, Flaky depth & repeats

---

## Suite scope & baseline

| Option | Description | Selected |
|--------|-------------|----------|
| Three binaries | crdt_test, graphsync_dagsyncer_test, globaldb_integration_test — every test in them runs (not just the Phase 1 filters) | |
| Dependency-driven | Every test binary linking the changed TUs, enumerated via the CMake link graph | |
| Dependency + fleet | Dependency set PLUS the multi-node fleet family — matches SC#1's literal "(crdt, graphsync, multi-node)" | |

**User's choice:** Free-text: "CI Runs a full suite for all desktop platforms as is, I think that is sufficient with some room for the general flakyness some tests exhibit."
**Notes:** CI's existing full-suite matrix is the green arbiter; no bespoke local suite-list expansion. Pre-existing general flakiness is tolerated; the phase holds the matrix green for milestone-caused changes.

| Option | Description | Selected |
|--------|-------------|----------|
| Prove + document | Rerun at pre-milestone commit; identical failure = documented baseline; new-code-caused = fixed at cause | ✓ |
| Fix everything | Any red in scope fixed at cause regardless of origin | |
| Fix if CI-blocking | Pre-existing failures fixed only when they block the CI legs | |

**User's choice:** Prove + document
**Notes:** None.

| Option | Description | Selected |
|--------|-------------|----------|
| Baseline them | Pre-existing skips stay, listed in the baseline doc; the phase adds none of its own | ✓ |
| Reactivate all | Every skip in scoped suites investigated and re-enabled | |
| Zero-skip output | Green requires zero SKIPPED lines in ctest output | |

**User's choice:** Baseline them
**Notes:** None.

---

## Platform matrix

| Option | Description | Selected |
|--------|-------------|----------|
| Reactive (CI-gated) | Carry the coldstorage moltenvk adjustment only if the CI OSX leg actually fails to link | |
| Proactive | Carry the adjustment up front, validate OSX link via CI first | |
| Skip OSX | OSX legs out of scope; Windows + Linux only | |

**User's choice:** Free-text: "thirdparty test_coldstorage release tag can be used with a tag build supergenius CI pipeline, and supergenius dev_coldstorage_additions has changes for linking moltenvk for ios and osx I believe, so we should be able to just grab those changes. Mac and ios must link and run as expected."
**Notes:** Carry the moltenvk linking changes from SuperGenius `dev_coldstorage_additions` (iOS + OSX); thirdparty side uses the existing `test_coldstorage` release tag with the SuperGenius tag-build CI pipeline. Both Mac AND iOS must link and run.

| Option | Description | Selected |
|--------|-------------|----------|
| Trigger + read back | User pushes/triggers at agreed points; phase reads results via read-only gh CLI and captures them | ✓ |
| User captures logs | User triggers and exports logs; phase documents checkpoints and consumes what's handed over | |
| Local-only | Phase proves green locally (Windows tree); CI validation deferred to normal flow | |

**User's choice:** Trigger + read back
**Notes:** No pushes by agents — standing operator rule.

| Option | Description | Selected |
|--------|-------------|----------|
| Phase dir | Committed under phases/02-*/ with raw logs trimmed to relevant sections | ✓ |
| test-data root | The existing root test-data/ convention | |
| Summaries only | VERIFICATION.md tables; raw logs stay in CI | |

**User's choice:** Phase dir
**Notes:** None.

| Option | Description | Selected |
|--------|-------------|----------|
| Debug only | The existing build/Windows/Debug tree — test binaries + ctest, no scratch builds | ✓ |
| Debug + Release | Debug for iteration plus local Release validation | |
| Add WSL Linux | Debug + Release + WSL Linux leg for CI parity | |

**User's choice:** Debug only
**Notes:** CI covers the other configs.

---

## Ground-truth test

| Option | Description | Selected |
|--------|-------------|----------|
| Unit seam | New GTests on FakeGraphsync + ManualClock; exact == assertions on counters and SyncHealth | |
| Fleet extension | Extend GlobaldbReliabilityTest with exact-count assertions in the real swarm | |
| Both layers | Unit-seam exactness plus fleet-level exact counts — Phase 1's two-layer pattern | ✓ |

**User's choice:** Both layers
**Notes:** None.

| Option | Description | Selected |
|--------|-------------|----------|
| SC#3 literal | The three counts: dials to dead peer, blocks served by live peer, no-route failures | |
| + Failure reasons | Also assert skip-reason / failure-reason attribution counts riding the same SyncHealth struct | ✓ |
| + Decay & idle | Also validate decay-on-read scores and idle retention | |

**User's choice:** + Failure reasons
**Notes:** Decay/idle (REL-01) stays covered by Phase 1's tests, not extended here.

| Option | Description | Selected |
|--------|-------------|----------|
| Counters only | Log lines stay SC#1 observability; no log-parsing assertions | ✓ |
| Logs too | Also capture and parse log output, asserting the same numbers in debug lines / WARN rollup | |

**User's choice:** Counters only
**Notes:** Log-parsing tests are brittle.

---

## Flaky depth & repeats

| Option | Description | Selected |
|--------|-------------|----------|
| Milestone surface | Phase 1's tests plus scoped-suite tests touching blacklist/backoff timing or multi-node fixtures | ✓ |
| Fix-what-flakes | Run scoped suites N times; engineer out only observed flakes | |
| Full sweep | Every test in the scoped suites audited for the flaky classes | |

**User's choice:** Milestone surface
**Notes:** Consistent with the user's tolerance for general flakiness.

| Option | Description | Selected |
|--------|-------------|----------|
| 3 green repeats | Three consecutive green local runs; CI runs count when they land | |
| 5 green repeats | Five consecutive green runs | |
| Overnight soak | An overnight/soak repeat of the scoped suites | |

**User's choice:** Free-text: "Multiple greens would take a while honestly, CI rebuilds multiple times, i think this will be established at the eventual PR which will auto run tests as well. Lets just make sure it goes green even if it takes a couple of tries for one platform or another, this is normal, and unless it's a new flakyness I'm not concerned."
**Notes:** No formal N-repeat gate. Non-flakiness is established at the eventual PR (CI auto-runs tests, multiple rebuilds). A couple of tries per platform is normal. Only NEW flakiness is a concern.

| Option | Description | Selected |
|--------|-------------|----------|
| Audit + grep gate | Audit scoped multi-node tests for hardcoded ports + grep check that the 40000s band never appears in test sources | ✓ |
| Port helper | Also build a pinned-unique port allocation helper | |
| Review only | Manual fixture review, no scripted check | |

**User's choice:** Audit + grep gate
**Notes:** D-09's OS-assigned wildcard-bind pattern stays the rule.

---

## the agent's Discretion

- Exact ground-truth scenario parameters (N dials / M serves / K no-route)
- Which CI checkpoints trigger matrix runs (post-fix vs phase-end)
- Log trim policy for captured CI/build logs
- Grep-gate shape (plan verification step vs scripted check)
- How iOS "run as expected" is evidenced (iOS is outside cmake.yml's RUN_TESTS lane)
- Mechanics of the dev_coldstorage_additions carry (cherry-pick vs merge)

## Deferred Ideas

None — discussion stayed within phase scope. The Vulkan capability-probe todo was reviewed again (generic keyword match) and left pending, as in Phase 1.
