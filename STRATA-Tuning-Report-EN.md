# Strata Engine Tuning Report — Qwen4-35B-A3B-Heretic Q4_K_M / 256K

- **Report date**: 2026-12-10
- **Tuning period**: 2026-12-09 00:30 → 2026-12-10 02:28
- **Applies to**: `D:\AIsoftwares\Strata-engine` + `E:\Strata-data`, serving dsh via the `/v1` API
- **Constraints**: no model swap, no runtime swap; all A/B tests ran on the same machine, in independent processes with multiple cross-over rounds

---

## I. Conclusions First

| Item | Conclusion |
|---|---|
| **Final production config** | `--expert-cache 1200` (yields 1006~1008 slots), `--kv k8v4 --kv-resident 20480`, `--max-context 262400`, `--vram-reserve-mib 256`, `--prefill auto`, `--spec 2 --suffix-draft 3`, `env STRATA_ROUTE_TAIL_SKIP=0` (changed from 7 to 0 on 2026-12-09 22:45) |
| **Real-world speed (natural text)** | Short text (1K) ≈ **34~35 tok/s**; long context (64K~107K) ≈ **28~34 tok/s**; full context (260K), decode only ≈ **30 tok/s** |
| **prefill** | Short natural-text prompts ≈ 500~690 tok/s; long-context cold reads ≈ 270~360 tok/s |
| **Final verdict on tail-skip** | Real value is only about **1 tok/s** (the earlier +28% was inflated by regular/repetitive prompts making suffix-draft hit 100%). Disabled (=0) to restore answer quality |
| **Final verdict on MTP** | A Q8 head on a 6GB card is a dead end; the low-bit iq4nl head does run (+20%) but consumes VRAM, loses 300 expert slots, has a volatile acceptance rate, and isn't worth it under quality-first → **not adopted, temporary files deleted** |
| **Performance ceiling** | The current config is at the inflection point of the "more experts" curve; adding more slots or shrinking KV both land in the ±10% noise band, with no real gain |

> **How to use**: double-click `terminal/start-heretic-serve-console.bat` to start; the dashboard opens by default at `http://127.0.0.1:8080/#monitor`. On the dsh side, connect via `/v1/chat/completions`, using the `model_name` from the config.

---

## II. Environment and Test Methodology

### 2.1 Hardware / Software

| Item | Value |
|---|---|
| GPU | NVIDIA RTX A1000 6GB Laptop (compute 8.6, PCIe 13.0 GB/s measured) |
| CPU / Memory | 13th-gen i7-13700HX, 16 physical / 24 logical cores, 64 GB RAM (AVX-2) |
| Engine | q4_lite **0.1.75.1** CUDA13 (`strata.exe`, 222 MB) |
| Model | Qwen4-35B-A3B-Heretic **Q4_K_M** (main GGUF ~36 GB, 40-layer MoE) |
| Context | Training limit 262144, configured `max-context 262400` (256 extra as generation headroom) |
| Call chain | `start-heretic-serve-console.bat` → `.ps1` (launcher only) → `serve_with_effort_sampling.py` (effort-sampling wrapper) → `serve/server.py` (reads JSON + appends args / injects env) → `strata.exe --serve` |

### 2.2 Methodology: One lesson that ran through the entire process

**Regular/repetitive prompts make suffix-draft hit nearly 100%, producing an inflated illusion of 20~70 tok/s; real natural text must be used.**

- Early on, prompts made of regularly incrementing token IDs measured `tail-skip` at **+28%** (44.33→56.87) with 100% suffix hits → 57 tok/s.
- After switching to self-encoded, non-repetitive mixed Chinese/English natural text via the tokenizer, `tail-skip` was worth only **1 tok/s** with 0% suffix hits → 34 tok/s.
- Concatenating the novel twice caused repeated paragraphs, so suffix-draft hit 73~80% again and decode showed 53~55 tok/s; with it off, decode-only was just 30 tok/s.
- **Therefore all decision-grade speed figures in this report come from natural text, or from explicitly labeled repetitive-text counterexamples.**

Test practice: each group in an independent process, the same fixed prompt, `max-new 128`, reading the engine's built-in `decode`/`prefill` timings; key conclusions crossed 2~3 rounds (the same config itself fluctuates ±5~10%).

---

## III. Tuning History (11 Stages)

### Stage 1 · Initial research and tail-skip=7 (12-09 00:30~00:45)

Researched the GitHub `Niko1221/Strata` v0.1.42 case and its issues; community reports put `STRATA_ROUTE_TAIL_SKIP=7` at +12~15% decode on RTX 3060/A4000/P100. Mechanism: in the verify window, if a given expert is routed to rank 7 or lower for every token, skip that non-resident expert, reducing pulls from RAM/PCIe.

First local A/B (1024 tok, fixed `--pcie-frac 0.10`, 3 cross-over rounds): **44.33 → 56.87 tok/s (+28%, 3/3 wins)**. Based on this, `STRATA_ROUTE_TAIL_SKIP=7` was written in both the JSON `env` and the CLI bat. Cost: slightly altered output (KL≈0.006), restorable by setting `0`.

> This +28% was later proven to be inflated by regular prompts (see Stages 9, 10).

### Stage 2 · Expert-slot optimization: `--expert-cache 1200` (12-09 02:00~02:25)

**Problem**: the VRAM budget was tight — within 6 GB, expert cache 903 slots (1.60 GiB) + resident KV (1.99 GiB pinned) + dense/projection (772+847 MiB) + 448 MiB hard reservation (256 reserve +192 post-cache) left only 147~220 MiB free; `auto` mode would also dynamically reclaim slots down to 848 under a 64K prompt.

**Key finding**: `--expert-cache auto` is conservative; explicitly setting `1200` reaches the physical ceiling of **1008 slots / 1.79 GiB** (1500/2000 are both clipped to 1008, with no further growth).

Measured gains (speculative decoding off to remove jitter, 2 cross-over rounds):

| Scenario | auto 903 slots | explicit 1200 → 1008 slots | Gain |
|---|---|---|---|
| 1K decode | 31.41 / 32.59 | 34.02 / 35.24 | **+8%** |
| 64K decode | 30.93 (dropped to 848 slots) | 32.37 (held at 1008) | **+4.7%** |
| 64K prefill | 670.20 tok/s | 731.98 tok/s | **+9.2%** |

**Executed**: `--expert-cache auto` → `1200` in both the JSON and the CLI bat, each backed up as `.bak2` first; kept the `vision` section and `tail-skip=7`. A live run verified 1008 slots in effect.

### Stage 3 · Launch-chain review + launcher cleanup + dashboard by default (12-09 02:30~02:40)

- **JSON is the single source of truth for parameters, not ps1**: ps1 only holds path/port constants, and its line-15 comment self-documents `CONFIG = 唯一运行配置` ("CONFIG = the only runtime config"); `server.py` appends `--serve`/`--vision`/`--vram-elastic`/`--conversation-cache-mib N` per config fields and injects env, so the final command line ≠ the JSON `args`.
- **Launcher cleanup**: of the 4 bats under terminal, only 1 was kept (`start-heretic-serve-console.bat`); the other 3 were fully backed up to `launcher-cleanup/moved-bats/`, with no irreversible deletions.
- **Default page changed to the dashboard**: dsh uses only the `/v1` API and needs no chatbox. ps1 dropped `--open` and now polls 8080 in the background for readiness before opening `http://127.0.0.1:8080/#monitor`; JSON gained `open_browser: false` as a backstop (higher priority than `--open`, preventing old bats from popping the chat page). No engine-bundled frontend was modified.

### Stage 4 · KV hot-window limit testing (12-09 02:40~02:50)

The user asked whether `--kv-resident 20480` could be shrunk in exchange for prefill. Conclusion: **no — a net loss, with a hard floor**.

| kvr | Slots | 64K decode | 64K prefill |
|---|---|---|---|
| **20480 (current)** | 1008 | 34.09 (mean) | 752.30 (mean) |
| 10240 | 1053 | 33.21 | 736.49 |
| 8192 | 1062 | 33.78 | 760.01 |
| 4096 | 1079 | **29.70 (−8.2%)** | 708.08 |
| 1024 | 1092 | **engine failure** | — |

Source `layer.cpp:785-794`: default floor 4096 (comment `was 20480`), overridable via `STRATA_KV_RESIDENT_MIN=N`; at 1024 the verify window reports `256 slots is fewer than the resolve block (1024)` and exits immediately. **Keep 20480** — the bottleneck is MoE expert loading, not KV attention; shrinking the window pushes in the wrong place.

### Stage 5 · Expert-slot marginal gains + on-demand vision (12-09 03:00)

- **Clarified two "caches"**: the `--kv-resident` KV hot-window hit rate is a **physical-bandwidth** issue (whether K/V must move over 13 GB/s PCIe each step), not token savings; `--conversation-cache` is what reuses history to save repeated prefill, and barely matters for a single local session.
- **Expert slots do matter**: 897→1008 slots gave 64K decode +7.2% and prefill +3.7%. But 1008 is saturated — pushing to 1115 slots with `--vram-reserve-mib 64` gave only +1.0% decode and +1.4% prefill over 3 cross-over rounds at 8K, all within noise. **Keep reserve 256**.
- **Major falsification and rollback**: we had believed "the WebUI vision tower uses 951 MiB; removing it saves nearly 1 GiB." Real WebUI A/B proved the vision tower **starts on demand** (`images: the image encoder starts with the first picture and stops after 120 s without one`); a text-only API with no images uses no VRAM; keeping/removing the `vision` section differs by only 2 slots (1006 vs 1008). The user's original choice to "keep vision" carried no performance cost.

### Stage 6 · Reasoning-effort verification + effort-sampling wrapper (12-09 03:50~11:07)

- **Startup default = high (not low)**: config `effort: high` + `thinking: on`, and three real startup logs all printed `thinking level: high`. Priority: `POST /settings` shared settings > config > template default high.
- **dsh's six levels collapse into 4**: the Qwen4 template only accepts `off/low/high/xhigh`. Mapping: Off (`off/low` disables thinking) → `off`; Low → `low`; **Medium → high**; High → `high`; Very High → `xhigh`; **Max → xhigh**. Thus "Medium = High" and "Very High = Max" are fully equivalent. ⚠️ If dsh's "Max" sends an off-whitelist term such as `ultra`/`extreme`, it will return HTTP 400.
- **Effort-sampling wrapper**: `serve_with_effort_sampling.py` externally imports `serve/server.py` + monkey-patches `Service.run` to inject different sampling parameters by `reasoning_effort` (explicit client fields take priority), without touching engine source and unaffected by engine upgrades. It has been moved into `terminal/` alongside ps1, with ps1's `$WRAPPER` pointing to it. All four sampling groups (`off/low/medium/xhigh`) are verified.

### Stage 7 · KVMem comparison (interleaved)

The user deployed KVMem v0.20.poly1 as an alternative runtime. Comparison results:

- Weights are directly reusable (the Heretic 36 GB GGUF loaded via `--model` in 13.5s), but pack/profile/KV sidecar artifacts are not interchangeable.
- **Decode-only**: 1K/8K/32K/64K/128K = Strata 34.36/31.39/33.52/30.06/30.04 vs KVMem 32.94/35.36/34.01/33.65/34.69 tok/s; KVMem averaged only +7%; Strata had already plateaued after 32K.
- **prefill**: Strata 610~782 vs KVMem 371~500 tok/s (Strata 1.6~1.9× faster); 128K first token 206s vs ≈354s.
- KVMem cannot do speculative decoding at all on this model (no embedded MTP head, sidecar head rejected); tail-skip is transferable (+24.6%).
- **Conclusion: do not switch the primary runtime**; keep KVMem as an experiment/backup.

### Stage 8 · MTP exploration (12-09 21:20~22:00)

Studied the community article `wiseaser/qwen4-35b-on-8gb-vram-80toks` (8GB card + IQ4_NL MTP head, 99% acceptance → 87 tok/s).

- **Finding**: the local MTP files were actually complete, but because the custom `model_name` wasn't recognized as a GGUF build, combined with `drafting: off`, they were judged "missing" and stripped.
- **Q8 head is a dead end**: the local MTP head is Q8_0 (~1.95 GiB), which doesn't fit in 6GB. Force-keeping it gave `0 MiB VRAM free`, request stalls, and decode collapsed to 10~13 tok/s (3× slower than off); lowering ec/kvr didn't help.
- **Low-bit breakthrough**: `tools/qwen4_mtp_rt.py` can re-quantize the local Q8 GGUF into an `iq4nl` head **offline** (497 MB, occupying just 539 MiB VRAM). Measured `iq4nl` + spec2 + suffix0: acceptance 71~73%, decode **40.8 tok/s (+20%)**, no stalls.
- **Important counterexample**: with repetitive text (`nat_4k`, 4-gram uniqueness 49%), suffix-draft hit 100% → 73 tok/s, far above MTP's 46. The more repetitive the text, the stronger suffix; the more natural, the stronger MTP.
- **Ultimately not adopted**: see the quality-first decision in Stage 9; temporary quantized heads deleted on 2026-12-10 per the user's request.

### Stage 9 · Quality-first verification (12-09 22:00)

User requirement: maintain precision, ~35 tok/s decode is fine, quality matters more. Natural text, greedy, 3 rounds per group:

| Group | Config | Slots | Mean decode |
|---|---|---|---|
| A | Current production (tail-skip=7 + suffix3) | 1008 | **35.10** |
| B | tail-skip off | 1008 | 34.08 |
| C | tail-skip off + iq4nl MTP + spec2 | 711 | 37.22 (volatile) |
| Q | Full quality (ADAPT_FETCH + PREFILL_CPU_SHARE + MTP also off) | 711 | 31.92 |

**Major correction**: tail-skip is worth only 1 tok/s (3%) on natural text; the earlier +28% was inflated by regular prompts. MTP losslessness cannot be verified by output comparison (ADAPT_FETCH is stateful, greedy isn't deterministic, so same-config outputs differ from one another). **Decision**: keep the current config (35.10 already meets target); if tail-skip's rewriting is a concern, turning it off costs only 1 tok/s. No MTP, and no disabling ADAPT_FETCH/PREFILL_CPU_SHARE.

### Stage 10 · Removing tail-skip + 256K full-context measurement (12-09 22:45)

User instruction: change `STRATA_ROUTE_TAIL_SKIP`, then test 256K with the novel `小夫妻天天恶战小说.txt` (203,000 characters / 138781 tokens). Constructed a 260000-token prompt (one pass of the original text + one pass of shuffled paragraphs, with prefixes added to prevent exact duplication).

| Group | env | suffix-draft | prefill | decode | suffix hits |
|---|---|---|---|---|---|
| tail0 | `=0` (after change) | `3` | 687.36 tok/s | 53.65 | 73.5% |
| tail0_nosuffix | `=0` (after change) | `0` | 661.42 tok/s | **29.97** | 0 |
| tail7 | `=7` (before change) | `3` | 673.95 tok/s | 54.90 | 80% |

**Conclusions**: ① full-context decode-only is just **30 tok/s**, 14% below short text — the real cost of moving 260K tokens of KV; ② tail-skip 7→0 makes almost no speed difference at 256K (within noise), so removing it costs nothing in speed and stops rank7 from rewriting answers; ③ 53~55 was a suffix illusion. **Executed**: JSON env `7`→`0` (backed up as `*.before-tail0`), verified via direct CLI runs this round, artifacts `ctx256k/` deleted after testing.

### Stage 11 · Server startup and runtime monitoring (12-10 01:35~02:28)

The user restarted manually; a new process (PID 22332) started at 01:35:30. **Log verification confirmed all config took effect**: zero `tail-skip=7 is ON` lines after this startup (the engine prints them only when enabled, and is silent when off) → tail=0 in effect; `expert cache 1006 slots`, KV 1.99 GiB pinned, 262400, spec2+suffix3 all in place, with no stalls.

Runtime monitoring (6+ requests, all HTTP 200): with tail=0, real decode landed at **28~45 tok/s**; strong session-cache reuse (most prompts hit 59K~80K tokens); GPU at 98% during requests and 0~32% between them, with VRAM steady at 5793~5856 MiB. Context grew from 52K to 107K, and decode dropped from 37~45 to 28~32 accordingly, as expected from heavier long-context KV movement.

⚠️ **The server exited at 02:20** (no listener on 8080, process gone, VRAM fell back to 767 MiB); the last logged request completed normally with no errors — likely the console was closed or it was a normal exit. To use it now, it must be started again.

> Clarification on "prefill got slower": in the log, the denominator of `read in X ms (Y tok/s)` is the **newly read tokens**; when the cache nearly fully hits, only tens to hundreds of tokens are read, so a low figure reflects a high fixed-overhead share, not an overall slowdown.

---

## IV. Final Production Config (Item by Item)

File: `D:\AIsoftwares\Strata-engine\terminal\strata-heretic-256k-serve.json`

| Parameter | Value | Notes / Basis |
|---|---|---|
| `--pack` / `--native` / `--native-dense-gguf` | `PACK\pack` / `PACK\trunk40.gguf` | q4_lite private pack + 40-layer trunk view |
| `--ple-gguf` / `--ple-io` | `Qwen4-...-Heretic-Q4_K_M.gguf` / `mmap` | 36 GB main weights, memory-mapped read |
| `--expert-cache` | **1200** | Engine clips it to 1006~1008 slots (Stage 2 optimization) |
| `--expert-profile` | `profile_40x256.bin` | Expert heat profile, determines residency |
| `--kv` / `--kv-resident` | `k8v4` / **20480** | int8 K + Q4 V; full K/V in 1.99 GiB pinned RAM (Stage 4, kept) |
| `--max-context` | **262400** | 256K + 256 generation headroom |
| `--vram-reserve-mib` | **256** | Headroom for CUDA context/buffers (Stage 5, kept) |
| `--prefill` | `auto` | Engine picks the chunk size automatically (3072/8192 on this machine) |
| `--spec` / `--suffix-draft` | `2` / `3` | Speculative verify window 2 + suffix draft (spec3/4 measured slower) |
| `env.STRATA_ROUTE_TAIL_SKIP` | **0** | Changed from 7 to 0 on 2026-12-09 22:45; restores quality at no speed cost (Stage 10) |
| `open_browser` | `false` | Pairs with ps1 opening the dashboard by default (Stage 3) |
| `effort` / `thinking` | `high` / `on` | Requests can override via `reasoning_effort` (Stage 6) |
| `vision` (incl. `gpu:true`) | Kept | Starts on demand; text-only uses no VRAM (Stage 5 withdrew the removal advice) |
| `drafting` / `qwen4_mtp_mode` | `off` / `auto` | MTP disabled (Stage 8 decision) |

**Auto-appended / injected by server.py (not in JSON)**: `--serve`, `--vision`, `--vram-elastic` (when `vision.gpu=true`), `--conversation-cache-mib N` (computed from 64 GB RAM), `CUDA_VISIBLE_DEVICES=0`, and the JSON `env`.

**Launcher**: `start-heretic-serve-console.bat` (the only one kept) → `.ps1` → `serve_with_effort_sampling.py` (effort sampling) → `server.py`.

---

## V. Quick Performance Reference

| Scenario | decode (tok/s) | prefill (tok/s) | Notes |
|---|---|---|---|
| Short natural text 1K | **34~35** | 500~690 | Real everyday baseline |
| 64K long context | 32~34 | 730~750 | 1008 expert slots |
| 107K long context | 28~32 | 270~360 (cold read) | Heavier KV movement |
| 260K full context, decode only | **30** | 661~687 | Novel prompt, suffix off |
| ~~Regular incrementing prompt~~ | ~~57~~ | ~~604~~ | ❌ suffix 100% hits, inflated |
| ~~Repeated-paragraph prompt~~ | ~~73~~ | — | ❌ suffix 100% hits, inflated |
| ~~Novel concatenated twice + suffix~~ | ~~53~55~~ | — | ❌ suffix 73~80% hits, inflated |

**Estimation guidance for dsh**: natural language/code at **30~35**, long context at **28~32**; treat any 50+ figure as suspect for suffix hits first.

---

## VI. Rejected / Withdrawn Decisions (Key Lessons)

| Decision | Verdict | Reason |
|---|---|---|
| Keep tail-skip=7 for speed | ❌ Changed to 0 | Real value only 1 tok/s; +28% was inflated; rewrites answers |
| Shrink `--kv-resident` for prefill | ❌ | 10240/8192/4096 were all net losses; 1024 triggers engine failure |
| Remove the `vision` section to save 1 GiB | ❌ Withdrawn | Vision tower starts on demand, text-only uses no VRAM, only 2 slots difference |
| Lower `--vram-reserve-mib` to 64 for more slots | ❌ | 1115 slots only +1%, within noise, and shrinks verify-buffer headroom |
| `reserve 300` to guarantee 200 MiB free | ❌ Reverted to 256 | free vs reserve is non-linear (measured 300 gave only 150 MiB free) |
| `--spec` 3 / 4 | ❌ | 31.6 / 29.9, both slower than spec 2 |
| Q8 MTP head on a 6GB card | ❌ | Stalls, decode 10~13 tok/s |
| Low-bit iq4nl MTP head | ❌ Not adopted | +20% but loses 300 slots, volatile acceptance, not worth it under quality-first |
| Switch to the KVMem runtime | ❌ | prefill 1.6~1.9× slower, no speculative decoding, only +7% decode on average |

---

## VII. Open Items and Recommendations

1. **The server is currently stopped** (exited at 02:20). To use it, double-click `start-heretic-serve-console.bat` again; `tail-skip=0` is already on disk and takes effect on restart.
2. **Note on exceeding the training length**: `--max-context 262400 > training limit 262144`, a warning is printed at every startup; the safe prompt ceiling is about 262144 − generation length. Truly exceeding it requires `--rope-scaling yarn --rope-scale 1` (not enabled).
3. **dsh effort levels**: select "Very High" to max out thinking; confirm "Max" doesn't send `ultra`/`extreme` (otherwise HTTP 400). Use `/api-monitor` or `GET /api/requests?id=<id>` to inspect the actual `reasoning_effort`.
4. **Long-context slowdown is physically inevitable**: to hold 30+ tok/s, controlling per-turn context length (starting a new session when appropriate) is more effective than tweaking parameters.
5. **Temporary artifacts already cleaned**: the 256K test directory `ctx256k/` and the MTP quantized heads `mtp-rt-iq4nl`/`mtp-rt-q4_0` have all been deleted; what remains is reproducible scripts, reports, and backups.

---

## VIII. Artifact Index (all in workspace `D:\AIsoftwares\userwork\2026-12-09-00-30-40\`)

| Directory | Contents |
|---|---|
| `mtp-bench/` | `REPORT.md` (full MTP report), `QUALITY-REPORT.md` (quality + 256K), A/B/C/Q group logs, scripts |
| `slots-bench/` | `REPORT.md` (slot optimization), `run_slots.sh`/`run_experts.sh`, KV-window logs for each setting |
| `kvmem-bench/` | `REPORT.md`, `run_ab.sh`, KVMem vs Strata logs |
| `launcher-cleanup/` | `STARTUP-PARAMS.md` (parameter table + 11-section call chain), `moved-bats/` (3 relocated bats) |
| `webui-check/` | Vision-tower A/B, temporary configs and logs for effort smoke tests |
| `terminal-bak-backup/` | Production config backups from each round (incl. `*.before-tail0`) |
| `.workbuddy/memory/2026-12-09.md` | Stage-by-stage work log (raw record) |
| This report `STRATA-Tuning-Report-EN.md` | Global summary (English version of `STRATA-调参报告.md`) |
