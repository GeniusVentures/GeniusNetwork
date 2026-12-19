# API Coverage — Phase 03 Live Validation

> Seal-time record for the `api-coverage.verify-pre` gate (ai-integration capability).
> Full coverage by default. Opt-outs are explicit, reasoned decisions.
> Ruling: **no external API / SDK / service is integrated in this phase.**

The gate's detector fired on verb+noun co-occurrence (`wiring` / `consumes` + `sdk`) over
`03-01-PLAN.md:133`, which describes the GeniusSDK CMake wiring (`SUPERGENIUS_DIR` /
`SUPERGENIUS_BUILD_DIR` at `GeniusSDK/cmake/CommonBuildParameters.cmake:422-462`) against
the in-repo SuperGenius Release export area — a build-lane statement about the project's
own native library, not an external integration. The ruling is recorded here so future
gate runs evaluate against a decided matrix instead of the token heuristic.

| capability | decision | reason |
|---|---|---|
| External API / SDK / service (gate scope) | OPT-OUT | none integrated — the phase validates in-repo DAG-sync code against the internal staging fleet; every surface exercised in the live sessions is the project's own stack |
| GeniusSDK (the signal's "sdk" noun) | OPT-OUT | in-repo native library built from the SuperGenius submodule (`GeniusSDK_shared` DLL rebuild + ABI probe, plan 03-01); not an external API/SDK/service in the gate's scope |
| Staging fleet protocol (libp2p pubsub, graphsync, CRDT/globaldb) | OPT-OUT | the fleet and the GeniusFunding app speak the project's own protocol stack over the private staging network; no third-party wire surface is consumed |

Precedent shape: `rocksdb-backup` phase 10 `COVERAGE.md` (s3d admin HTTP API) — the
distinction is the point: that phase integrated an external HTTP API; this phase's "SDK"
is in-repo C++.
