# Survey: the skuza-oss/vodka fork against larpcity/larp

Date: 2026-12-09. Upstream state: `upstream/main` at `9135afc` (2026-12-09, merge of `larpcity/larp#4129`). Vodka state: `origin/main` at `3de473b` (2026-12-09, tag `v0.4.6`).

Revision 2 (2026-12-09): an upstream issue search for the section 4 rows added facts to rows A9, A10, A17, C1, C12, C13, E2, E4, E9, E10, E11 and H6. Row E3 is split into E3, D29 and G8. Code references for the search are at `upstream/main` `9135afc`.

All sources are primary: git history of the clone at `C:\Users\Raeemax\Projects\vodka`, its source tree, and read-only `gh` output. "Vodka" is the fork. "Upstream" is `larpcity/larp`.

Terms follow `GLOSSARY.md` (branch `wayfinder/architecture`):

- **[GPU mem]**: the change touches GPU memory (heaps, buffers, textures on the graphics adapter).
- **[host mem]**: the change touches host memory (RAM that the process itself owns: caches, translation output, pipeline work, bookkeeping).
- **[Cache: FULL]**: the change touches `crates/larp-shader/`, `shaders/`, `crates/larp-gpu/src/shader_cache.rs`, or blob keys (AGENTS.md section 1).

Status words:

- **Merged**: upstream main has the change. The row cites the upstream commit. "Merged (other code)" means upstream has the same function from a different commit, not the vodka code.
- **Open PR**: an open upstream PR carries the same change. The row cites it.
- **Only in vodka**: upstream main and open upstream PRs do not have it. A closed, unmerged upstream PR does not count as cover. The row names such PRs and similar open PRs.

## 1. Fork facts

| Fact | Value | Source |
| --- | --- | --- |
| GitHub relation | Not a GitHub fork. `isFork: false`, `parent: null`. | `gh repo view skuza-oss/vodka --json defaultBranchRef,licenseInfo,parent,isFork` |
| Default branch | `main` | same `gh` call, and `origin/HEAD -> origin/main` in the clone |
| Branches | One branch: `origin/main`. Tags `v0.1.0` to `v0.4.6`. | `git branch -a`, `git ls-remote origin` |
| License | GPL-3.0 (GitHub key `gpl-3.0`). `LICENSE` holds the GPLv3 text. `CHANGELOG.md:247` says GPL-3.0-or-later. | `gh repo view`, `LICENSE:1-2`, `CHANGELOG.md:247` |
| Merge-base with upstream | None. `git merge-base upstream/main origin/main` prints nothing (exit 1). The histories are not shared. | `git merge-base` |
| Vodka root commit | `ce75e9b` (2026-12-06 01:39 +0100) "base: upstream cnf src_3 (67a25de)". It imports 440 files in one commit. | `git log --reverse origin/main`, `git show --stat ce75e9b` |
| Named base `67a25de` | Not in the upstream object store after `git fetch upstream`. | `git cat-file -t 67a25de` fails |
| Nearest upstream tree | `85b5b41` (2026-12-05), the upstream root commit "Initial import of larp source (commit 1c2a608, GPL-3.0-or-later)". The vodka root differs from it in 32 files, +5120/-608 lines. No other upstream commit from 2026-12-04 to 2026-12-06 is nearer. | `git diff --shortstat 85b5b41 ce75e9b`, tree-diff scan of upstream commits |
| Commits only in vodka | `main`: 66 (the root plus 65). Deduplicated total: 66, because there is one branch. | `git rev-list --count origin/main` |
| Patch-id matches | 0 of 66. `git cherry -v upstream/main origin/main` marks every commit `+`. | `git cherry` |
| Date range | 2026-12-06 01:39 +0100 (`ce75e9b`) to 2026-12-09 02:14 +0100 (`3de473b`) | `git log` |
| Authors | `Antigravity <antigravity@local>` (35 commits), `skuza-oss` (31 commits) | `git log --format='%an <%ae>'` |
| Stop condition | Not met. 66 is below the limit of about 100. This survey is complete. | |

### 1.1 The root commit is not upstream main

The root `ce75e9b` is an upstream snapshot with extra work. These files differ from upstream root `85b5b41`:

- New in the vodka root: `crates/larp-gpu/src/streamline.rs` (820 lines), `crates/larp-gpu/src/nvprofile.rs` (430 lines), `crates/larp-hle/src/mouselook.rs` (1223 lines), `crates/larp-hle/src/modules/gameinput/mnk.rs`, `crates/larp-hle/src/modules/gameinput/menumouse.rs`, `crates/larp-loader/src/callhook.rs`.
- Changed: `crates/larp-gpu/src/dlssfg.rs`, `crates/larp-gpu/src/reflex.rs`, `crates/larp-hle/src/modules/audio.rs`, `crates/larp-hle/src/modules/dsp.rs`, `crates/larp-hle/src/settings.rs`, and others.

Source: `git diff --stat 85b5b41 ce75e9b`. Upstream main today has no `streamline.rs`, `mouselook.rs`, or `crates/larp-gpu/src/nvprofile.rs`. Upstream has its own `apps/larp/src/nvprofile.rs` from `dfb445b`. This survey does not count the root delta as vodka changes.

### 1.2 Upstream references that vodka cites

Vodka commit subjects and `CHANGELOG.md` cite 97 numbers. `gamingwithhomie/larp` redirects to `larpcity/larp` (`gh repo view gamingwithhomie/larp`). Thus the numbers are upstream numbers, except `Androtim/MiniXS#469`, `Androtim/MiniXS#471`, `Androtim/MiniXS#482`, and `skuza-oss/vodka#5`. The survey checked each number with `gh api graphql`. It also checked each merge commit with `git merge-base --is-ancestor`. All merged ones are on upstream main.

The `CHANGELOG.md` "Community Fixes" row (`CHANGELOG.md:232`) and the v0.2.2 section (`CHANGELOG.md:183-197`) cite upstream commit SHAs. All 23 cited SHAs are on upstream main: `d522834`, `4a13f4b`, `037e2b7`, `a3eef66`, `c2821e4`, `eb7ea1f`, `7aecddd`, `7f6b7a3`, `cf2ef8f`, `a7b8618`, `a086408`, `e159429`, `ed3d31d`, `da4376e`, `8a84753`, `de3ab30`, `1903165`, `b7a19c6`, `eae4837`, `11db1ac`, `4e4e005`, `7e0a7f0`, `d6fd4bf`.

## 2. Changes by area

Most vodka commits are large bundles. A row is one change inside a commit. When the subject does not name the commit for a ported PR, the row names the release bundle and cites the `CHANGELOG.md` line.

### 2.1 Shader translator (`crates/larp-shader/`)

All rows in this area are **[Cache: FULL]**. New modules `postfx.rs`, `f16native.rs`, `interphigh.rs`, `meshexact.rs`, and `meshcounts.rs` are in `larp_shader::sources()` (`crates/larp-shader/src/lib.rs:60-71` in vodka).

| Row | Commit | Main files | What it does | Status upstream |
| --- | --- | --- | --- | --- |
| A1 | `def3cc7` sprint2(shader) | `emit/bitcode/opt.rs`, 7 files in `shaders/replace/` | Adds an `INT_RANGE` DXIL pass (`opt.rs:38`) that removes redundant address clamps and masks. Adds RaytraceVBuffer and `7c649c42` replacements. | Only in vodka |
| A2 | `15818ed` sprint3(shader-lower) | `emit/lower.rs`, `emit/alike.rs`, `resource.rs` | Fast `v_mul_legacy_f32`, sampler waterfall collapse, uniform `v_readfirstlane`. | Only in vodka |
| A3 | `513dffb` sprint3(shader-opt) | `emit/bitcode/opt.rs`, `emit/rect.rs` | LICM and CSE for t252/t253 handles, `rawBufferLoad` vectorization, 4-vertex `rect_list_gs` strip. | Only in vodka. Similar open PRs: `larpcity/larp#782` (LICM), `larpcity/larp#1509` (rawBufferLoad). |
| A4 | `99b03b8` sprint4(shader) | `emit/bitcode.rs`, `emit/bitcode/opt.rs`, `emit/lower.rs` | `FAST_FP` LLVM fast-math flags. Hardware `legacyF32ToF16`, `IBfe`, `UBfe`, `FMax`, `FMad`. | Only in vodka. Similar open PR: `larpcity/larp#1512`. Closed unmerged: `larpcity/larp#758`. |
| A5 | `175d868` sprint5(shader) | `emit/bitcode/opt.rs`, `emit/lower.rs` | Overflow-guard removal, 64/96/128-bit `rawBufferLoad` widening, native `IMad`/`UMulHi`. | Only in vodka |
| A6 | `250f2de` sprint6(shader) | `emit/bitcode.rs`, `emit/bitcode/opt.rs`, `emit/lower.rs` | Native IsNaN/IsInf/IsFinite lowering, f16 round-trip folds, quad-derivative folds, uniform ballot removal. | Only in vodka |
| A7 | `2a524c5` sprint7(shader) | `emit/bitcode/opt.rs` | Float select/phi bitcast removal, native bitfield extracts, linear block merge. | Only in vodka |
| A8 | `c89b114` sprint8(shader) | `emit/bitcode/opt.rs`, `emit/shader.rs` | Guarded select removal, dominator reuse after retype, packed signature order fix. | Only in vodka |
| A9 | `2bfa923` fix(shader) | `emit/bitcode/opt.rs` | `drop_unused_functions` remaps calls only in live blocks. This prevents an out-of-bounds index on a second pass. | Only in vodka. Upstream has the old loop (`crates/larp-shader/src/emit/bitcode/opt.rs:1440` on upstream main). Upstream calls the function once (`opt.rs:1273`). Vodka calls it twice (`opt.rs:752`, `opt.rs:4635`). The bug is latent on upstream: `drop_dead` (`opt.rs:1273`) runs once for each module, through `optimise` (`opt.rs:475`), which `shader.rs:813` calls once. No upstream issue or PR found. |
| A10 | `c3fd1d4` fix(shaders) | `emit/bitcode.rs`, `emit/lower.rs`, 84 files in `shaders/replace/` | Keeps unfused `fmul + fadd` for `SV_Position` math. Restores `precise` on 83 stock RT shaders. `CHANGELOG.md:231` links it to Z-fighting black spots with `DepthFunc = EQUAL`. | Only in vodka. **The bug is only in vodka**: vodka `99b03b8` (row A4) and `175d868` (row A5) caused it. Upstream keeps `v_mac_f32` and `v_mad_*` unfused (`lower.rs:10928-10946`) and emits no LLVM `fast` flags. No upstream issue found. |
| A11 | `16cf2f1` feat(postfx) | `emit/postfx.rs` (new), `emit/by_hash.rs`, `crates/larp-gpu/src/shader_cache.rs` | Toggles that strip depth of field, vignette, aim vignette, dark edges. Adds per-program cache keys. | Only in vodka. Closed unmerged: `larpcity/larp#591`. |
| A12 | `c8f4ca2` heat haze | `emit/postfx.rs`, `crates/larp-gpu/src/shader_cache.rs` | `heat_haze` / `LARP_HEAT_HAZE` patches 6 heat-haze shaders to their zero-haze path. | Only in vodka |
| A13 | `b766927` Round 3 | `emit/meshexact.rs`, `emit/meshcounts.rs`, `emit/interphigh.rs`, `emit/f16native.rs` (new) | `LARP_MESH_EXACT`, `LARP_INTERP_HIGH_HALF`, `LARP_F16_NATIVE` (`CHANGELOG.md:162`). | Only in vodka. Similar open PR for f16 interp modifiers: `larpcity/larp#2095`. |
| A14 | `b766927` Round 3 | `crates/larp-shader/` | Ports of `larpcity/larp#1092`, `larpcity/larp#1140`, `larpcity/larp#1769` (`CHANGELOG.md:162`). | Merged: `44bcc6d`, `bc51e06`, `2d63cd7` |
| A15 | `b766927` Round 3 | `crates/larp-shader/` | Ports of `larpcity/larp#1874`, `larpcity/larp#1860`, `larpcity/larp#1837`, `larpcity/larp#1465` (`CHANGELOG.md:162`). | Open PR: `larpcity/larp#1874`, `larpcity/larp#1860`, `larpcity/larp#1837`. `larpcity/larp#1465` is closed. Its successor `larpcity/larp#4165` is open. |
| A16 | `6640001` v0.2.2 | `emit/lower.rs`, `emit/by_hash/*.rs`, 9 files in `shaders/replace/` | Tiled shadow, water tile, reflection and RT translator fixes (`CHANGELOG.md:183-193`). | Merged: `larpcity/larp#432` (`2fb7dd3`), `larpcity/larp#1249` (`282e5f2`), `larpcity/larp#1090` (`cedb20e`), `larpcity/larp#1293` (`68da316`), `larpcity/larp#1347` (`085f157`), `larpcity/larp#1691` (`e6a5d54`), and `1903165`, `b7a19c6`, `eae4837`, `11db1ac`, `4e4e005`, `7e0a7f0`, `d6fd4bf` |
| A17 | `f9586a2` fix(shader) | `emit/bitcode.rs`, `emit/lower.rs` | Guards non-finite results of `legacy_mul`, `fast_fp`, and `fract` in the water foam simulation (`CHANGELOG.md:94`). | Only in vodka. **The bug is only in vodka**: upstream `fract` always clamps (`lower.rs:5446-5453`), and `legacy_mul` always keeps the zero guard (`lower.rs:5503`). Upstream has no `fast_fp`. No upstream issue found. |
| A18 | `f9586a2` fix(shader) | `emit/lower.rs` | Port of `larpcity/larp#3251` (`rcp_quantized`, `rcp_rounded`). | Merged: `9b3d8db` |
| A19 | `f9586a2` fix(shader) | `emit/by_hash/idle_lds_reads.rs` | Port of `larpcity/larp#3531` (idle LDS reads in water culling). | Open PR: `larpcity/larp#3531` |
| A20 | `efcd2ae` v0.4.0 | `emit/bitcode/opt.rs` and 9 other `larp-shader` files | Port of the `larpcity/larp#3145` DXIL optimizer. | Open PR: `larpcity/larp#3145` |

### 2.2 Replacement shaders (`shaders/replace/`)

All rows in this area are **[Cache: FULL]**.

| Row | Commit | Main files | What it does | Status upstream |
| --- | --- | --- | --- | --- |
| B1 | `ebe88c9` sprint3(hlsl) | 4 files | Native HLSL 6.6 replacements for DoF `456f02b5` and foliage G-buffer `6539386a`/`64ea0f34`. | Only in vodka |
| B2 | `d582f18` sprint4(hlsl) | 84 files | Strips `precise`, disables diagnostic `rt_count` atomics, specializes RayQuery to triangles only. `c3fd1d4` later restores `precise`. | Only in vodka |
| B3 | `491d131` sprint5(hlsl) | 3 files | Replacements for `eae3498e`, `43fc2af1`, `43e24028`. | Only in vodka |
| B4 | `ff9ebc0` sprint6(hlsl) | 6 files | DoF early discard, post-process `7c649c42`, foliage mesh shaders, Wave32 Poisson `a25ed0e3`. | Only in vodka |
| B5 | `7cc0980` sprint7(hlsl) | 4 files | Replacements for ground-cover mesh, PBR mesh, and 2 GI compute shaders. | Only in vodka |
| B6 | `5ffa8f6` sprint8(hlsl) | 7 files | Replacements for material masks, ped meshes, clouds, hair. | Only in vodka |
| B7 | `c446437` Round 1A | 6 RaytraceVBuffer shaders | Removes release `u252` counter atomics (`CHANGELOG.md:157`). | Open PR: `larpcity/larp#995` gates the same `rt_count` atomics in the same 6 shaders. |
| B8 | `c446437` Round 1A | 48 RayQuery shaders | Adds `RAY_FLAG_SKIP_PROCEDURAL_PRIMITIVES` (`CHANGELOG.md:157`). | Open PR: `larpcity/larp#3765` |
| B9 | `ed07de8` Round 2 | 3 files | Port of `larpcity/larp#1418` purple-outline NaN guards. | Open PR: `larpcity/larp#1418` |
| B10 | `efcd2ae` v0.4.0 | 9 files | Ports of `larpcity/larp#3096`, `larpcity/larp#3121`, `larpcity/larp#1965`. | Open PR: all three |

### 2.3 Pipeline creation and the blob cache

Note: vodka does not have the `larpcity/larp#376` test `legacy_windows_blobs_are_ignored_and_incomplete_identity_reuses_only_memory`. `git grep` finds it on upstream main (`crates/larp-gpu/src/pipeline/blobs/tests.rs:252`) and not in vodka. Vodka `ed07de8` rewrites `crates/larp-gpu/src/pipeline/blobs.rs` (+394/-81).

| Row | Commit | Main files | What it does | Status upstream |
| --- | --- | --- | --- | --- |
| C1 | `468eb24` sprint2(d3d12) | `pipeline/host.rs` | `ROOT_CACHE` (`pipeline/host.rs:1668`). Adds `DENY_*` and `DATA_STATIC_WHILE_SET_AT_EXECUTE` root flags. **[Cache: FULL]**: root signature bytes change, and blob names take the root signature (`pipeline/samplers.rs:105`). | Only in vodka. Upstream main has no `DATA_STATIC` flags (`pipeline/host.rs:784-785`, `:809`) and no `DENY_*` flags (`pipeline/host.rs:1355-1377`). No upstream issue or PR for the flags. Closed unmerged `larpcity/larp#3491` covers only the `ROOT_CACHE` part, a structural root signature cache. Its review asked for changes: the gain was about 20-40 ms over a cold start, and the cache key must be kept in step by hand. Vodka's `ROOT_CACHE` key leaves out `NumDescriptorRanges`, `NumDescriptors` and `OffsetInDescriptorsFromTableStart`. |
| C2 | `511cfb4` bench | `pipeline/make.rs` | `LARP_LAZY_PIPELINES=1` for on-demand PSO builds. | Only in vodka |
| C3 | `56d50fe` feat(cli) | `apps/larp/src/translate.rs`, `crates/larp-gpu/src/shader_cache.rs` | `prepare-shaders` subcommand fills the shader cache offline. **[Cache: FULL]** | Only in vodka. Closed unmerged: `larpcity/larp#572`. |
| C4 | `6ac2444` v0.2.1 | `pipeline/make.rs`, `pipeline/host.rs` | Async compile for non-lasting world geometry, depth-only and quad-mask PSOs. `LARP_WAIT_PIPELINES=1` forces sync. | Only in vodka. Similar open PR: `larpcity/larp#2673`. |
| C5 | `6ac2444` v0.2.1 | `pipeline/make.rs` | Logs each sync PSO wait of 50 ms or more. | Only in vodka |
| C6 | `6ac2444` v0.2.1 | `apps/larp/src/hooks.rs` | Series S falls back to native TAAU through `frame_upscaler_pick_mode`. | Merged (other code): `fbd0f96` (`larpcity/larp#281`) |
| C7 | `ed07de8` Round 2 | `pipeline/blobs.rs` | Sharded parallel blob writers and a 256-bucket disk index (`CHANGELOG.md:159`). Ports `larpcity/larp#1684` and `larpcity/larp#1719`. | Open PR: `larpcity/larp#1684`. `larpcity/larp#1719` is closed unmerged. |
| C8 | `c446437` Round 1A | `pipeline/make.rs` | Port of `larpcity/larp#1640` quad-mask base-PSO fallback. | Merged: `d241fd1` |
| C9 | `c446437` Round 1A | `pipeline.rs` | Port of `larpcity/larp#1700` single-pass store classifier. | Open PR: `larpcity/larp#1700` |
| C10 | `08aa0a4` fix(gpu,rr) | `pipeline/samplers.rs` (new) | Port of `larpcity/larp#1858`: one static sampler order. **[Cache: FULL]**: places go into blob names. | Merged: `3a4c0c7`. Vodka and upstream `samplers.rs` differ by +143/-17 lines. |
| C11 | `08aa0a4` fix(gpu,rr) | `pipeline/samplers.rs` | Port of `larpcity/larp#3431` (27 static samplers). **[Cache: FULL]** | Open PR: `larpcity/larp#3431` |
| C12 | `08aa0a4` fix(gpu,rr) | `pipeline/host.rs` | Keeps depth-only shadow-map PSOs (`NumRenderTargets == 0`) sync (`CHANGELOG.md:75-76`). | Only in vodka. **The bug is only in vodka**: it comes from vodka's async geometry PSOs (`6ac2444`, row C4). Upstream has no async geometry class. Open feature request `larpcity/larp#4271` asks to limit async graphics pipelines to depth-tested passes. |
| C13 | `aa9281b` feat(window,pipeline) | `pipeline/make.rs:1299-1304`, `crates/larp-hle/src/runtime.rs:197` | Opts the process and the compile workers out of EcoQoS `EXECUTION_SPEED` throttling. | Only in vodka. Upstream sets only `PROCESS_POWER_THROTTLING_IGNORE_TIMER_RESOLUTION` (`crates/larp-hle/src/runtime.rs:209` on upstream main). Similar open PR: `larpcity/larp#1983` sets the `EXECUTION_SPEED` opt-out for the Title and Layer threads, not for the pipeline workers. No upstream issue found. |
| C14 | `7bb2154` v0.3.2 | `apps/larp/src/run.rs` | Port of `larpcity/larp#2514`: keep compiled pipelines on exit and restart. | Open PR: `larpcity/larp#2514` |

### 2.4 GPU submission, barriers and the CPU hot path (`crates/larp-gpu/`)

| Row | Commit | Main files | What it does | Status upstream |
| --- | --- | --- | --- | --- |
| D1 | `fd38bcc` sprint1(cpu) | `barriers.rs`, `draw.rs`, `finals.rs`, `list.rs` | Removes per-draw, per-barrier and per-range allocations. Cuts lock and COM traffic. **[host mem]** | Only in vodka |
| D2 | `2df037d` sprint2(submit) | `heapfeed.rs`, `queue.rs`, `texevents.rs`, `tablefill.rs` | Coalesces copy-queue drains. Early fed-heap DMA. O(1) held queue. One lock for texevents. | Only in vodka. Similar open PR: `larpcity/larp#3570`. |
| D3 | `7a943dd` sprint4(gpu) | `draw.rs`, `indirect.rs`, `list.rs`, `pipeline/host.rs`, 6 files in `shaders/replace/` | Bypasses zero-GS TOPO(19) for 241 pipelines. Skips empty lists. Lazy state replay. **[Cache: FULL]** | Only in vodka |
| D4 | `a7bcea2` sprint5(gpu) | `barriers.rs`, `heapfeed.rs`, `rt.rs` | Command-list coalescing, heapfeed overlap merge, RT BVH barrier batches. | Only in vodka. Similar open PRs: `larpcity/larp#2581`, `larpcity/larp#1444`. |
| D5 | `94e8ede` sprint6(gpu) | `allocators.rs`, `list.rs`, `rt.rs`, `sharpen.rs` | Coalesces maintenance lists. Reuses TLAS work. Zero-copy NIS. | Only in vodka |
| D6 | `3898acf` sprint7(gpu) | `copyback.rs`, `draw.rs`, `rt.rs`, `dlss.rs` | Copy-back tail coalescing, read-only depth-twin sync, fewer RT allocations. | Only in vodka |
| D7 | `354bac4` perf(gpu,subrender) | `apps/larp/src/subrender.rs`, `draw.rs`, `list.rs`, `passes.rs` | Shards hot maps, caches `DispatchMesh` List7, removes recording mutexes (`CHANGELOG.md:88`). | Only in vodka. Similar open PR: `larpcity/larp#2416`. |
| D8 | `bc78273` Wave 1 | `barriers.rs` | Scoped Enhanced `D3D12_BUFFER_BARRIER`s. | Only in vodka |
| D9 | `bc78273` Wave 1 | `regions.rs`, `crates/larp-formats/src/texture.rs` | Ports of `larpcity/larp#1447`, `larpcity/larp#1526`, `larpcity/larp#1716`. | Merged: `796e042`, `9a11900`, `bc0ba8d` |
| D10 | `bc78273` Wave 1 | `host.rs` | Port of `larpcity/larp#1459` (RTV/DSV cache). | Open PR: `larpcity/larp#1459` |
| D11 | `bc78273` Wave 1 | `draw.rs`, `shadow.rs` | Port of `larpcity/larp#1437`. | Open PR: successor `larpcity/larp#4178`. The original is closed. |
| D12 | `bc78273` Wave 1 | `pipeline.rs` | Port of `larpcity/larp#1713` (`OnceLock` plans). | Only in vodka. `larpcity/larp#1713` is closed unmerged. |
| D13 | `c446437` Round 1A | `indirect.rs`, `descriptor/*.rs`, `copyback/readbacks.rs`, `crates/larp-formats/src/texture.rs` | Ports of `larpcity/larp#1477`, `larpcity/larp#1436`, `larpcity/larp#1127`, `larpcity/larp#1735`, `larpcity/larp#1774`, `larpcity/larp#1679` (`CHANGELOG.md:159,163`). | Merged: `81f6c0e`, `e108d24`, `0d9d55f`, `b3d429e`, `590f3e7`, `031bc17` |
| D14 | `c446437` Round 1A | `descriptor/stage.rs`, `staging.rs` | Ports of `larpcity/larp#1864`, `larpcity/larp#1818`, `larpcity/larp#1820` (`CHANGELOG.md:163`). | Open PR: all three. `larpcity/larp#4179` is also open for typed buffer formats. |
| D15 | v0.3.0 bundle | `descriptor/stage.rs`, `host.rs` | Ports of `larpcity/larp#1755`, `larpcity/larp#1712`, `larpcity/larp#1400` (`CHANGELOG.md:159,163`). | Only in vodka. All three are closed unmerged. Similar open PR for part of `larpcity/larp#1712`: `larpcity/larp#2950`. |
| D16 | v0.3.0 bundle | `shadow.rs` | Port of `larpcity/larp#1432` (chunk-stealing `WideBatch`). | Open PR: `larpcity/larp#1432` |
| D17 | `c446437` Round 1A | `rt.rs` | Port of `larpcity/larp#1444`: 2 MiB GPU memory `LiveSlab` for the BLAS live table. **[GPU mem]** | Open PR: `larpcity/larp#1444` |
| D18 | v0.3.0 bundle | `rt.rs:2851` | `LARP_RT_FAST_TRACE` sets `PREFER_FAST_TRACE` for TLAS and static BLAS. | Only in vodka. Closed unmerged (other flag): `larpcity/larp#2814`. |
| D19 | `b766927` Round 3 | `host/cardwait.rs` (new) | `LARP_CARD_WAIT`: card waits in 1 s slices with a device-removal check. | Open PR: `larpcity/larp#3372` has the same behavior in `host.rs`. |
| D20 | `b766927` Round 3 | `host/sweepfree.rs` (new) | `LARP_SWEEP`, `LARP_BURY_LAG=64`: non-blocking retirement. | Only in vodka |
| D21 | `64253c8` Round 3.5 | `host/sendprep.rs` (new), `queue.rs` | `LARP_SEND_AS_PREPARED` splits large submissions into up to 3 closed groups. | Open PR: `larpcity/larp#3326` adds `crates/larp-gpu/src/host/sendprep.rs` with the same function. |
| D22 | `64253c8` Round 3.5 | `cullfirst.rs` (new) | `LARP_CULL_FIRST` keeps the depth-pyramid and culling PSOs. | Only in vodka. Closed unmerged: `larpcity/larp#764`. |
| D23 | `6640001` v0.2.2 | `watch.rs`, `slotfree.rs`, `pager.rs`, `crates/larp-hle/src/modules/placement.rs` | Ports of `larpcity/larp#1587`, `larpcity/larp#1576`, `larpcity/larp#1683`, `larpcity/larp#1223`. | Merged: `56e8ad0`, `419f724`, `c8cbcec`, `5a81338`. Vodka `slotfree.rs` is equal to upstream. |
| D24 | `6640001` v0.2.2 | `pipeline/make.rs`, `rt.rs` | Ports of `larpcity/larp#1642` and `larpcity/larp#1690`. | Open PR: both |
| D25 | `7bb2154` v0.3.2 | `watch.rs:112`, `shadow/cold_skip.rs`, `frame.rs` | 64-way striped write watch, `LARP_DIRTY_4K`, `LARP_COLD_SKIP`, 1.5 ms spin tail, `avrt.dll` MMCSS worker boost (`CHANGELOG.md:120-122`). From `Androtim/MiniXS#482` and Boxon. | Only in vodka |
| D26 | `7bb2154` v0.3.2 | `host/copy_stream.rs`, `heapfeed.rs`, `finals.rs`, `rt.rs`, `allocators.rs`, `overlay` | Ports of `larpcity/larp#1161`, `larpcity/larp#1066`, `larpcity/larp#1073`, `larpcity/larp#1602`, `larpcity/larp#1566`, `larpcity/larp#2167`, `larpcity/larp#2158`, `larpcity/larp#2159`, `larpcity/larp#1926`, `larpcity/larp#1836`, `larpcity/larp#1903`. | Merged: `0402057`, `1045aa3`, `ea831c5`, `73c684b`, `0db921c`, `d30dae3`, `09f9439`, `13e71fe`, `b217c7e`, `3b064ae`, `6390a1a` |
| D27 | `7bb2154` v0.3.2 | `barriers.rs` | Port of `larpcity/larp#2259` (`COPY_SOURCE` around `copy_into_block`). | Open PR: `larpcity/larp#2259` |
| D28 | `3de473b` v0.4.6 | `fence.rs`, `queue.rs` | Port of `larpcity/larp#3033`: held queue entries keep a fence reference. | Merged: `6e1c82a` |
| D29 | `931cd1d`, `6d7e629` | `indirect.rs`, `draw.rs`, `descriptor.rs`, `host.rs`, `barriers.rs`, `shadow.rs`, `copyback/readbacks.rs`, `list.rs`, `rt.rs`, `query.rs`, `halves.rs` | 9 of the 16 community fixes (`CHANGELOG.md:232`): unfilled indirect records, stride buffer lifetime, GPU-owned copy sync, disjoint readback ranges, `Wait32BitValueX` mask, one buffer upload for each submission, RT map `RwLock`, RT transform hoist, idle `query::drawn`. | Merged: `037e2b7`, `a3eef66`, `c2821e4`, `eb7ea1f`, `7f6b7a3`, `a7b8618`, `da4376e`, `8a84753`, `de3ab30` |

### 2.5 GPU memory, host memory and texture streaming

| Row | Commit | Main files | What it does | Status upstream |
| --- | --- | --- | --- | --- |
| E1 | `468eb24` sprint2(d3d12) | `texheap.rs`, `descriptor/host.rs`, `cardmem.rs` | 32 MiB texture heap blocks. Lock-free descriptor bitmap and sweep. **[GPU mem]** **[host mem]** | Only in vodka |
| E2 | `4880fc4` sprint8(gpu) | `heaps.rs:66`, `host.rs` | Trims an unused 128 MiB DEFAULT heap after 5 s idle. Coalesces trailing copy-back work. **[GPU mem]** | Only in vodka. Upstream keeps one empty heap of each kind by design (`heaps.rs:34`, `:61`, `:252-253`). Similar open PR: `larpcity/larp#4310` (opt-in `LARP_VRAM_GOVERNOR`) releases empty heaps under pressure, the last empty heap of each kind included. Related open issues: `larpcity/larp#3789`, `larpcity/larp#3296`. |
| E3 | `931cd1d`, `6d7e629` | `pager.rs`, `mips.rs`, `heapfeed.rs`, `staging.rs`, `shadow.rs` | 3 of the 16 community fixes (`CHANGELOG.md:232`): stream budget on cards under 10 GiB, earlier mip and upload return, and a 64 MiB shadow snapshot cap. Rows D29 and G8 hold the other 13. **[GPU mem]** **[host mem]** | Merged: `a086408`, `e159429`, `ed3d31d` |
| E4 | `931cd1d` | `capture.rs:1178` | `LARP_CAPTURE` calls `note_gpu_work` so 1080p PNG captures work (`CHANGELOG.md:231`). | Only in vodka. `note_gpu_work` is not on upstream main. **The bug is only in vodka**: vodka `7a943dd` (skip empty lists, row D3) dropped the capture list. Upstream always closes and runs the list (`capture.rs:1164`). Similar open PR for full-size captures: `larpcity/larp#2448` (`LARP_CAPTURE_FULL`). |
| E5 | `ed07de8` Round 2 | `d3d12ma/shim.cpp`, `poolheap.rs`, `texheap.rs`, `hostmem.rs`, `cardmem.rs` | Size-segregated D3D12MA pools for 8 GB cards (port of `larpcity/larp#1017`). **[GPU mem]** | Open PR: successor `larpcity/larp#2073` changes the same 5 files. `larpcity/larp#1017` is closed. |
| E6 | `ed07de8` Round 2 | `ownedslab.rs` | Port of `larpcity/larp#1717`: 16 MiB GPU-owned copy slabs. **[GPU mem]** | Merged: `45ea36c`. Vodka `ownedslab.rs` is equal to upstream. |
| E7 | `c446437` Round 1A | `staging.rs` | Port of `larpcity/larp#1403`: caps idle staging arenas at 4. **[host mem]** | Only in vodka. `larpcity/larp#1403` is closed unmerged. |
| E8 | `b766927` Round 3 | `descriptor/setnames.rs`, `descriptor.rs` | Gates `PLACED_RAW`/`PLACED_TWINS` behind `diagnostics`. 1M ownerless cap. `LARP_VIEW_SHAPES` ring (`CHANGELOG.md:153`). **[host mem]** | Only in vodka |
| E9 | `b766927` Round 3 | `drivercache.rs:13` (new) | `LARP_DRIVER_CACHE_TRIM` (default on) calls `VirtualUnlock` on the NVIDIA DXCache working set. `CHANGELOG.md:151` claims up to 2,992 MB. **[host mem]** | Only in vodka. Upstream has no `DXCache` code. No upstream issue for a trim. Open issue `larpcity/larp#3977` reports 6-14 s freezes when the driver pages in its `DXCache` files at first use, and proposes to pre-fault them: the opposite of a trim. |
| E10 | `64253c8` Round 3.5 | `cardmem/placeline.rs:17` (new) | `LARP_PLACE_MOVE` moves hot spilled read-only shadows back to GPU memory, up to 64 MiB a frame. **[GPU mem]** | Only in vodka. The behavior is on upstream: when card placement fails (`shadow.rs:291-320`, `:405-422`), the copy goes to system memory (`shadow.rs:4683-4685`), and nothing moves it back. Related open issues: `larpcity/larp#3789`, `larpcity/larp#3296`. No upstream PR found. |
| E11 | `840466e` v0.3.1 | `texlevels.rs`, `texevents.rs`, `host.rs` | `LARP_FILLED_LEVELS` (default on) clamps views to the first mip with all bytes present. **[GPU mem]** | Only in vodka. Closed unmerged: `larpcity/larp#764`. It was open for about 3 minutes, with no review and no reason. On closed issue `larpcity/larp#433`, a tester reported that `LARP_FILLED_LEVELS` had no effect. `larpcity/larp#2811` fixed that issue another way. Upstream still shows unfilled level pages as zeros (`texevents.rs:1146-1172`). |
| E12 | `840466e` v0.3.1 | `descriptor.rs`, `crates/larp-hle/src/modules/dstorage.rs` | Ports of `larpcity/larp#939` and `larpcity/larp#2231`. **[GPU mem]** | Merged: `a398502`, `21c1c03` |
| E13 | `7bb2154` v0.3.2 | `pager.rs`, `mips.rs` | Port of `larpcity/larp#2411`: keeps the 3977 MB stream pool on 8 GB cards. **[GPU mem]** | Open PR: `larpcity/larp#2411` |
| E14 | `7bb2154` v0.3.2 | `mip_bias.rs` (new), `sampler.rs` | Port of `larpcity/larp#2018`: `LARP_MIP_BIAS` under DLSS/FSR. | Open PR: `larpcity/larp#2018` |
| E15 | `efcd2ae` v0.4.0 | `mips.rs`, `heapfeed.rs`, `crates/larp-formats/src/bcpack.rs` | Deferred detile and AVX2 BCPack decode (`CHANGELOG.md:89`). | Only in vodka. Similar open PRs: `larpcity/larp#3045` (deferred detile), `larpcity/larp#1881` (AVX2 BCPack). |
| E16 | `efcd2ae` v0.4.0 | `apps/larp/Cargo.toml`, `apps/larp/src/main.rs` | `mimalloc` global allocator. **[host mem]** | Merged (other code): `feb3edc` (`larpcity/larp#2100`) |
| E17 | `ed07de8`, `b766927` | `crates/larp-hle/src/modules/dstorage.rs`, `xma.rs`, `bcpack.rs` | Ports of `larpcity/larp#1549` (RAM-capped dstorage workers) and `larpcity/larp#1585` (scratch reuse). **[host mem]** | Merged: `a9a94f5`, `99dfaf2` |
| E18 | `3de473b` v0.4.6 | `crates/larp-hle/src/modules/dstorage.rs` | Port of `larpcity/larp#3951`: one file handle for each worker. | Merged: `447b9cb` |

### 2.6 Upscaling, frame generation, ray tracing settings and display

| Row | Commit | Main files | What it does | Status upstream |
| --- | --- | --- | --- | --- |
| F1 | `accc12a` sprint1(gpu) | `dlss.rs`, `dlssfg.rs`, `streamline.rs`, `rt.rs`, `sampler.rs`, `planes.rs` | 1080p swap chain. `LARP_RT` toggle. DLSS Preset K, mip bias, reactive mask. 6-slot frame-generation ring for MFGUnlocker. | Only in vodka. Closed unmerged: `larpcity/larp#676` (`LARP_RT`). Upstream has its own MFG unlocker in `crates/larp-gpu/src/mfg.rs` (`ee741fe`). |
| F2 | `779af6e` feat(dlss) | `rr.rs`, `rr/convert.rs`, `rr/gbuffer.rs` (new) | DLSS Ray Reconstruction (port of `larpcity/larp#930`). | Only in vodka. Closed unmerged: `larpcity/larp#930`, `larpcity/larp#576`. |
| F3 | `779af6e` feat(dlss) | `streamline.rs:427`, `scripts/get-runtimes.ps1` | `dlssg_sm86` INT8 DLSS-G on RTX 20/30. | Only in vodka. Upstream main has no `sm86` text. Open PR `larpcity/larp#3414` only stops a clash with a third-party DLSSG-SM86 proxy. |
| F4 | `08aa0a4` fix(gpu,rr) | `apps/larp/src/run.rs:385`, `rr.rs`, `rr/convert.rs` | Keeps the title denoisers under RR. `LARP_TITLE_DENOISERS`. Wires a reactive mask into RR. | Only in vodka |
| F5 | `69079db` feat(gpu) | `sharpen.rs`, removes `crates/larp-gpu/src/nis/` | Replaces NIS with RCAS (default 0.2) and CAS. `LARP_SHARPENER`. | Only in vodka. Similar open PR: `larpcity/larp#487` adds RCAS beside NIS. |
| F6 | `aa9281b` | `host.rs` | Port of `larpcity/larp#1650` (borderless under Wine). | Merged: `1eba13b` |
| F7 | `aa9281b` | `host.rs` | Port of `larpcity/larp#2533` (per-monitor DPI). | Open PR: `larpcity/larp#2533` |
| F8 | `aa9281b` | `host.rs`, `crates/larp-game/src/settings.rs` | Borderless default, `Windowed` mode, `WM_ACTIVATE` topmost handling. Uses `larpcity/larp#116` and `larpcity/larp#804`. | Only in vodka. Both PRs are closed unmerged. Upstream has its own `LARP_DISPLAY_MODE` (`6ad6d87`). |
| F9 | `81effbd` v0.4.5 | `hdr.rs`, `crates/larp-hle/src/modules/display.rs` | HDR10 output with `XDisplayTryEnableHdrMode` and `G2084`. | Merged (other code): upstream `hdr.rs` from `dfb445b`. Vodka and upstream `hdr.rs` differ by +36/-172. |
| F10 | `81effbd` v0.4.5 | `planes.rs`, `overlay.rs`, `fsrfg.rs:55` | Two-plane HDR UI in PQ, PQ overlays, `TRANSFER_PQ` for FSR frame generation. | Only in vodka |
| F11 | `0567485` feat(overlay) | `overlay.rs`, `overlay/perf.rs` | `LARP_OVERLAY_THEME` themes for F9, F10 and the pipeline banner. | Only in vodka |
| F12 | `7bb2154` v0.3.2 | `crates/larp-game/src/settings.rs` | Port of `larpcity/larp#86` first-person view. | Merged: `3c852b9` |

### 2.7 HLE: input, audio, storage

| Row | Commit | Main files | What it does | Status upstream |
| --- | --- | --- | --- | --- |
| G1 | `17d0a9a`, `95ecba2` bench | `crates/larp-hle/src/modules/gameinput/mnk.rs` | `LARP_BENCH_AUTO_ENTER` for unattended runs. `74d76f8` removes it again. | Only in vodka (removed in vodka) |
| G2 | `b766927` Round 3 | `crates/larp-hle/src/modules/audio.rs`, `apu.rs`, `placement.rs` | XMA thread at time-critical priority with MMCSS "Pro Audio". FTZ/DAZ (`LARP_DENORMALS`). 60 ms lead buffer and pooled scratch (`CHANGELOG.md:146-149`). | Only in vodka. Similar open PRs: `larpcity/larp#2022` (Pro Audio), `larpcity/larp#1955` (FTZ/DAZ). |
| G3 | `efcd2ae` v0.4.0 | `crates/larp-hle/src/modules/audio.rs` | Port of `larpcity/larp#2458`: 2 XMA workers. | Open PR: `larpcity/larp#2458` |
| G4 | `74d76f8` feat(input) | `crates/larp-hle/src/native_actions.rs`, `vehicle.rs`, `mouselook.rs`, `crates/larp-game/src/prompts*.rs`, `crates/larp-formats/src/gfx.rs` | Native keyboard and mouse actions, per-seat vehicle controls, key-cap prompts, live F10 Controls editor (+10,000 lines). | Only in vodka. Similar open PR for boats and aircraft yaw: `larpcity/larp#1954`. Upstream has key-cap prompts from `dfb445b`. |
| G5 | `3de473b` v0.4.6 | `crates/larp-game/src/prompts.rs`, `crates/larp-formats/src/abc.rs` | Port of `larpcity/larp#3135`: prompts follow the last device. | Open PR: `larpcity/larp#3135` |
| G6 | `3de473b` v0.4.6 | `crates/larp-hle/src/modules/gameinput/playstation.rs` | Native HID for DualSense and DualShock 4 without SDL3. | Merged (other code): upstream `playstation.rs` from `b8c34eb`. The files differ by +2762/-418. |
| G8 | `931cd1d`, `6d7e629` | `crates/larp-hle/src/modules/xgamesave.rs`, `crates/larp-formats/src/bcpack.rs`, `crates/larp-hle/src/modules/dstorage/store.rs`, `apps/larp/src/heap_events.rs`, `crates/larp-game/src/hooks.rs` | 4 of the 16 community fixes (`CHANGELOG.md:232`): save slot recovery and identity checks, BC7 dictionary index decode, view finish hang. | Merged: `d522834`, `4a13f4b`, `7aecddd`, `cf2ef8f` |
| G7 | `7bb2154` v0.3.2 | `crates/larp-hle/src/modules/*`, `fence.rs` | Ports of `larpcity/larp#2485`, `larpcity/larp#2151`, `larpcity/larp#2215`, `larpcity/larp#2217`, `larpcity/larp#2287`, `larpcity/larp#2392`. | Merged: `f4223d7`, `56e9807`, `1a28577`, `0d5e92c`, `87e3ce9`, `6e5e678` |

### 2.8 Launcher, build and release

| Row | Commit | Main files | What it does | Status upstream |
| --- | --- | --- | --- | --- |
| H1 | `f779d93` | `launcher/` (Tauri v2, about 14,000 lines), `scripts/build-release.ps1`, `scripts/get-runtimes.ps1` | Desktop launcher, runtime downloader, packager. | Only in vodka. Upstream has no `launcher/` tree. |
| H2 | `5eb70a9` | `launcher/src-tauri/src/runtimes.rs`, `launcher/src/controls.ts` | Installs MFG-Unlocker v1.7.3 from the launcher. | Only in vodka. Upstream has a built-in unlocker (`ee741fe`). |
| H3 | `33685ab` | `launcher/` | Frameless title bar and Ember theme. | Only in vodka |
| H4 | `a160592` | `launcher/` | New launcher shell, Archivo font, UI zoom. | Only in vodka |
| H5 | `dd127ce` | `launcher/src-tauri/`, `apps/larp/Cargo.toml` | GitHub Releases auto-updater with SHA-256 check. Renames `larp.exe` to `vodka.exe`. | Only in vodka |
| H6 | `55c5f0b` | `crates/larp-gpu/build.rs:14` | Builds `D3D12MemAlloc.cpp` with `_DISABLE_CONSTEXPR_MUTEX_CONSTRUCTOR` against a `0xc0000005` in `MSVCP140.dll!_Mtx_lock` (`CHANGELOG.md:214`). | Only in vodka. Upstream `crates/larp-gpu/build.rs:15-22` builds the file without the define. No upstream issue or PR found. |
| H7 | `3de473b` | `launcher/src-tauri/src/process.rs` | The launcher reads `crashes.log` and explains common exit codes. | Only in vodka. Similar open PR: `larpcity/larp#1870`. |
| H8 | `bfe064a`, `6ce8461`, `25cf06f`, `e18f763`, `aea66b5`, `8c515cb` | `CHANGELOG.md`, `README.md`, launcher version | Release notes and version bumps. | Only in vodka |
| H9 | `6d7e629` | `README.md`, `launcher/` | Rebrand to VODKA. | Only in vodka |

## 3. Totals

| Status | Rows | Of these |
| --- | ---: | --- |
| Merged | 24 | 4 rows are "Merged (other code)": C6, E16, F9, G6 |
| Open PR | 26 | |
| Only in vodka | 70 | 16 rows name a similar open PR with other code. 13 rows name a closed, unmerged upstream PR. 4 rows fix bugs that only vodka has: A10, A17, C12, E4. |
| **All rows** | **120** | From 65 commits after the root |

| Mark | Rows |
| --- | --- |
| **[Cache: FULL]** | A1 to A20, B1 to B10, C1, C3, C10, C11, D3 |
| **[GPU mem]** | D17, E1, E2, E3, E5, E6, E10, E11, E12, E13 |
| **[host mem]** | D1, E1, E3, E7, E8, E9, E16, E17 |

Other facts that relate to AGENTS.md:

- Vodka adds many `LARP_*` variables. Examples: `LARP_HEAT_HAZE`, `LARP_DRIVER_CACHE_TRIM`, `LARP_SWEEP`, `LARP_CARD_WAIT`, `LARP_PLACE_MOVE`, `LARP_RT_FAST_TRACE`, `LARP_MESH_EXACT`, `LARP_DIRTY_4K`, `LARP_COLD_SKIP`, `LARP_SHARPENER`, `LARP_OVERLAY_THEME`. AGENTS.md section 3 lists env-var sprawl as a non-goal.
- Vodka does not have the `larpcity/larp#376` blob test (section 2.3).
- Vodka benchmark numbers in `CHANGELOG.md` are vodka's own claims. This survey did not measure them.

## 4. "Only in vodka" changes for a closer look

This list gives reasons only. It makes no decision to adopt.

1. **A9 `2bfa923`**: a small out-of-bounds fix in `drop_unused_functions`. Upstream has the old loop and is safe only while it calls the function once. Upstream calls it once (row A9).
2. **A17 `f9586a2`**: non-finite guards that `CHANGELOG.md:94` links to an expanding white foam band on water. The bug is only in vodka (row A17). **[Cache: FULL]**
3. **A10 `c3fd1d4`**: unfused `SV_Position` math against Z-fighting black spots with `DepthFunc = EQUAL`. The bug is only in vodka (row A10). **[Cache: FULL]**
4. **H6 `55c5f0b`**: a one-line build define against a `_Mtx_lock` crash on old VC++ runtimes.
5. **C13 `aa9281b`**: an EcoQoS `EXECUTION_SPEED` opt-out so Alt-Tab does not slow pipeline compiles. Upstream opts out of timer throttling only. Similar open PR: `larpcity/larp#1983` (row C13).
6. **C12 `08aa0a4`**: sync shadow-map PSOs against blocky shadows in the first 30 s. The bug is only in vodka (row C12).
7. **E4 `931cd1d`**: a one-call fix (`note_gpu_work`) for `LARP_CAPTURE`. The bug is only in vodka (row E4).
8. **E9 `b766927`**: a host memory trim of the driver cache working set, with a claim of up to 2,992 MB. Open issue `larpcity/larp#3977` proposes the opposite (row E9).
9. **E2 `4880fc4`**: a GPU memory trim of an unused 128 MiB DEFAULT heap. Similar open PR: `larpcity/larp#4310` (row E2).
10. **E11 `840466e`**: `LARP_FILLED_LEVELS` against black close-up terrain. Its upstream PR `larpcity/larp#764` is closed unmerged. A tester on `larpcity/larp#433` reported no effect (row E11).
11. **E10 `64253c8`**: `placeline` moves hot read-only shadows back to GPU memory. Related open issues: `larpcity/larp#3789`, `larpcity/larp#3296` (row E10).
12. **C1 `468eb24`**: `DATA_STATIC` and `DENY_*` root signature flags. They change blob keys. No upstream PR covers the flags (row C1).
13. **A1 to A8, B1 to B6**: the sprint 1 to 8 DXIL passes and native HLSL replacements. `CHANGELOG.md:236` claims more than 28,000 fewer static DXIL instructions. All are **[Cache: FULL]**.

## 5. Method

1. `git remote add upstream https://github.com/larpcity/larp.git` and `git fetch upstream` in the vodka clone. No other change to the clone.
2. `git merge-base upstream/main origin/main`: no output. The histories are not shared.
3. Tree comparison: `git diff --shortstat <upstream commit> ce75e9b -- crates apps shaders` for each upstream commit from 2026-12-04 to 2026-12-06.
4. `git cherry -v upstream/main origin/main` for patch-id matches.
5. `gh api graphql` for each cited number. `git merge-base --is-ancestor` for each merge commit.
6. `git grep` on `origin/main` and `upstream/main` for each vodka identifier and `LARP_*` variable.
7. `gh pr list -R larpcity/larp --state all --search` for each vodka-only change. `gh pr view` for the related PRs.
8. Read-only `gh` calls only. No comments, reactions or pushes.
9. Revision 2: `gh issue list -R larpcity/larp --state all --search` with 2 to 12 keyword sets for each section 4 row, `gh issue view 2714`, and `gh pr view` for `larpcity/larp#3491` and `larpcity/larp#764`. Code reads at `upstream/main` `9135afc`.
