# Release build provenance for the live-session binary (D-21/D-22)

**Plan:** 03-01 (Task 2 — the Release build lane)
**Written:** 2026-12-16 (execution-time capture)
**Evidence:** `evidence/build-supergenius-release.log` (247,287 bytes), `evidence/build-geniussdk-release.log` (4,703 bytes) — both full transcripts with `[start ...]` / `[end ... exit code: N; duration: N s]` markers, captured with `Out-File -Encoding ascii`.
**Purpose (D-21/D-22):** prove the live-session binary is the milestone's `dev_prioriteroute` code — built locally in the existing configured Release trees (no CI lane, no reconfigure, no thirdparty rebuild), with the ABI the app probes, so the operator's drop delivers code the pre-milestone DLL cannot be.

---

## 1. Pre-build state (recorded before the SuperGenius build)

| Item | State |
|---|---|
| SuperGenius HEAD | `02afc635f2eae013a4c421007d053c58a1717da1` (`02afc635f`, branch `dev_prioriteroute`, the Phase-2 final state — as expected) |
| GeniusSDK HEAD | `421293d094681dc56fdcf5c50b16e68cfdba5b5e` (`421293d`, branch `develop` — SDK source untouched by this milestone) |
| Stale build-output DLL | `GeniusSDK\build\Windows\Release\src\Release\GeniusSDK_shared.dll` — 66,370,560 bytes, mtime 2026-12-07 14:19:56 (the artifact this task replaces) |
| SuperGenius/GeniusSDK tree dirt | only ` M docs` (submodule pointer) + untracked `test-data/` in SuperGenius; GeniusSDK clean — unchanged at task end (zero source changes, the D-28/D-30 posture) |

## 2. Build runs (existing trees, targeted targets — no reconfigure, no test binaries, thirdparty never a target)

| Build | Command | Result | Duration (transcript markers) |
|---|---|---|---|
| SuperGenius Release + export refresh | `cmake --build W:\gnus\GeniusNetwork\SuperGenius\build\Windows\Release --config Release --target INSTALL` | **exit 0** (log end line: `[end 2026-12-16 18:36:49] exit code: 0; duration: 1148 s`) | 1148 s (18:17:42 → 18:36:49) — inside the research A1 estimate (20-45 min) |
| GeniusSDK Release DLL | `cmake --build W:\gnus\GeniusNetwork\GeniusSDK\build\Windows\Release --config Release --target GeniusSDK_shared` | **exit 0** (log end line: `[end 2026-12-16 18:38:41] exit code: 0; duration: 17 s`) | 17 s (18:38:24 → 18:38:41) |

**Why the SDK build is fast (and still a real relink):** the SDK's own source is untouched (`421293d` since before the stale DLL), so MSVC recompiled one file (`GeniusSDK.cpp` — the cmake generate stamp re-ran first because `GeniusSDK/cmake/CommonBuildParameters.cmake` is newer than the stamp) and relinked the DLL against the freshly installed SuperGenius export-area statics (the INSTALL above finished 18:36:49; the SDK link ran 18:38:40). The transcript shows the real link steps (`Creating library ...GeniusSDK_shared.lib and object ...GeniusSDK_shared.exp`, `GeniusSDK_shared.vcxproj -> ...\src\Release\GeniusSDK_shared.dll`) — this is not the "seconds-fast success with zero compile lines" warning sign. The DLL's size and content changed (66,370,560 → 64,329,216 bytes), proving new static input was embedded.

**SuperGenius transcript — milestone's changed files (the verify probe, actual match shape):** `Select-String -Pattern 'graphsync_dagsyncer\.cpp|crdt_datastore\.cpp|GeniusNode\.cpp'` matches the MSVC compile-echo lines for all three (`  graphsync_dagsyncer.cpp`, `  crdt_datastore.cpp`, `  GeniusNode.cpp`) plus genuine compiler diagnostics referencing the source — e.g. `W:\...\SuperGenius\src\account\GeniusNode.cpp(923,34): warning C4834: discarding return value of function with [[nodiscard]] attribute` (also at :4967, in both `genius_node.vcxproj` and `genius_node_test.vcxproj`) — i.e. real compilation of the milestone's core files, with the `.vcxproj ->` output lines and the `-- Installing: ...supergeniusTargets-release.cmake` export-package refresh closing the lane. The other expected libs (`crdt_globaldb.lib`, `secure_storage.lib`, ...) appear via their `-- Installing:` lines in the same transcript.

## 3. Evidence-binary provenance (D-21: local build lane, no CI)

| Artifact | Path | Size | Built (mtime) | SHA-256 | Source HEADs |
|---|---|---|---|---|---|
| GeniusSDK_shared.dll (build output — **the delivery artifact**) | `GeniusSDK\build\Windows\Release\src\Release\GeniusSDK_shared.dll` | 64,329,216 bytes | 2026-12-16 18:38:40 | `29238D4E126DFFA7122FAD30DDA4C772C792E87DDAEB0438E3065F3EE16E87E4` | SuperGenius `02afc635f`, GeniusSDK `421293d` |
| GeniusSDK_shared.dll (install copy) | `GeniusSDK\build\Windows\Release\GeniusSDK\bin\GeniusSDK_shared.dll` | 66,370,560 bytes | 2026-12-07 14:19:56 | `8C8C320E0EC898D745BE091468C1AEC9336709372AF06F5426C288B5029EC9A6` | (stale 2026-12-07 copy — NOT refreshed: the plan's SDK build lane targets `GeniusSDK_shared` only, never the SDK `INSTALL` target; the hashes above differ, proving the install copy is the old artifact. The operator's drop source is the build-output DLL.) |

**Binary-identity check (the new code is embedded):** the four string literals that exist only in the milestone's Phase-1/2 code are present in the fresh DLL's binary (ASCII scan of the build-output DLL):

```
CRDT sync health rollup          -> FOUND at byte 51563520   (crdt_datastore.cpp rollup, the SC#3/SC#4 surface)
Peer stats: dial attempt         -> FOUND at byte 51593656   (graphsync_dagsyncer.cpp counter lines, the SC#1/SC#2 surface)
Registered new peer              -> FOUND at byte 51589864   (the peer_key<->identity bridge line)
All route candidates exhausted   -> FOUND at byte 51591616   (the OBS-02 replacement terminal line)
```

A pre-milestone DLL cannot contain any of these — the static embed of the `dev_prioriteroute` `sgns::genius_node` libs is proven at the binary level, independent of the build transcript.

## 4. Thirdparty currency check (Pitfall 8)

Command and output, verbatim (2026-12-16):

```
$ git -C W:\gnus\GeniusNetwork\thirdparty log --since=2026-12-04 --oneline
bfcec3f (HEAD -> dev_db_storage) ci(build): use GITHUB_TOKEN for release create/upload steps
8f0e194 (origin/dev_db_storage) Bump openssl to LTS 3.5.10

$ git -C W:\gnus\GeniusNetwork\thirdparty show -s --format='%h %ci %s' 8f0e194
8f0e194 2026-12-04 18:41:27 -0500 Bump openssl to LTS 3.5.10
```

**Recorded deviation from the plan's expectation** ("expect exactly bfcec3f"): the check returns `bfcec3f` **plus** `8f0e194` — an openssl LTS 3.5.10 submodule-pointer bump committed 2026-12-04 18:41, i.e. after the 2026-12-04 16:54 thirdparty statics build. Investigated and classified **benign to this lane**: openssl is consumed exclusively from the as-built install area (`thirdparty\build\Windows\Release\...` / the openssl install dir), per both CMakeCaches (the SuperGenius and GeniusSDK caches resolve openssl from the built install area, never from the submodule source tree); the pointer bump moves only the submodule checkout, not the built artifacts. The 2026-12-04 statics therefore remain valid and **no thirdparty rebuild was performed** — the thirdparty build tree was never a build target (the plan's prohibition holds).

## 5. ABI probe (the delivery gate)

Command and output, verbatim:

```
$ objdump -p W:\gnus\GeniusNetwork\GeniusSDK\build\Windows\Release\src\Release\GeniusSDK_shared.dll | findstr /C:GeniusSDKRegisterChild /C:GeniusSDKInit
        [ 281] GeniusSDKInit
        [ 282] GeniusSDKInitWithKey
        [ 283] GeniusSDKInitWithMnemonic
        [ 292] GeniusSDKRegisterChild
```

Non-empty — the export table carries `GeniusSDKInit` and `GeniusSDKRegisterChild` (the symbols the app's `DynamicLibrary.open()` probes before binding; `objdump` resolved on PATH at `C:\Strawberry\c\bin\objdump.exe`, no fallback needed).

## 6. Conclusion

The evidence binary is provably the milestone code: built from SuperGenius `02afc635f` / GeniusSDK `421293d` in the existing Release trees (exit 0 both, real compile/link output in the transcripts, export package refreshed at 18:36), the fresh DLL (2026-12-16 18:38:40, 64,329,216 bytes) embeds the new-code string literals, the thirdparty statics it links are the still-valid 2026-12-04 build (currency check recorded, the one benign deviation analyzed above), and the ABI the app probes is exported. The build-output DLL at `GeniusSDK\build\Windows\Release\src\Release\GeniusSDK_shared.dll` is the artifact the operator drops beside the runner exe (Task 3).

## Post-evidence-binary refresh (2026-12-17/18, operator-paced live debugging)

- SuperGenius branch dev_prioriteroute advanced 02afc635f -> ec513b851 during the live session:
  - 222506cf6 chore: AddRoute no-op re-add logging demoted to trace (6.6 MB/s echo firehose; operator direction)
  - fd65bdf40 feat: staged subscriptions - FullNode listen at DB init, processing deferred post-blockchain (operator direction; unblocked genesis against the old flooding fleet)
  - 60d46ed41 perf: head-broadcast change gate (operator commit; fleet memory fix)
  - ec513b851 fix: rate-limited forced head broadcast for joiner pulls (completes the gate; verified live 12/18 19:30 run, READY in 39 s)
- Client evidence binary: GeniusFunding Debug exe + GeniusSDK_shared.dll rebuilt 12/17 14:35 (fd65bdf40 era; ec513b851 is server-response-side and rides the operator-rebuilt 12/18 fleet binaries)
- Scoped Debug suite rebuild at ec513b851: exit 0, 196 s (crdt_test, globaldb_integration_test, graphsync_dagsyncer_test) - see debug-scoped-rebuild.log
- Review remediation (2026-12-18, operator-directed): CR-01 `1fe1e71d7` (broadcaster no-address branch returns failure) + CR-02 `1440813ae` (processing-channel head backfill retries until accepted). Scoped Debug suites rebuilt at 1440813ae (56 s) and ctest re-run green: 3/3 Passed (45.21/96.45/29.47 s). SuperGenius final phase state: dev_prioriteroute @ 1440813ae.
- Fleet (operator-owned): is_processor disabled 12/17 (16 GB OOM resolved); RAM OOM-class -> ~1 GB/node -> ~500 MB total after the change gate
