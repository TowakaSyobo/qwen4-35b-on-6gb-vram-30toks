# Qwen4-35B-A3B / Strata — Local Deployment Report

*[中文版 / Chinese version](README.zh-CN.md)*

> Every number below was measured on this machine. Nothing is extrapolated.

- Date: 2026-12-07
- Report version: v1.0 (engine 0.1.75.1 / upstream README targets 0.1.74)

**Update (2026-12-10)**: an overnight tuning session produced a new production config and a full A/B record —
see [STRATA Tuning Report (EN)](STRATA-Tuning-Report-EN.md) / [Strata 引擎调参报告（中文）](STRATA-调参报告.md).
Final production config: `--expert-cache 1200` (yields 1006–1008 expert slots), `STRATA_ROUTE_TAIL_SKIP=0`,
`--spec 2 --suffix-draft 3`; measured 34–35 tok/s on short natural text and ~30 tok/s at full 260K context.
The earlier `tail-skip=7` "+28%" turned out to be an artifact of repetitive prompts (real value ≈1 tok/s),
and the MTP draft head was rejected on this 6 GB card.

---

## Running Qwen4-35B-A3B on an RTX A1000 6GB: 30 tok/s decode

A 35B MoE on 6 GB of VRAM. Filling the context to **256K tokens still holds a steady 30.01 tok/s**;
1M context also runs to completion (no OOM), but decode drops to 9.95 tok/s.
At 128K and below the expert cache keeps 985+ slots, holding 31–33 tok/s.

---

## Test Platform

| Item | Configuration |
|---|---|
| GPU | NVIDIA RTX A1000 6 GB Laptop (cc 8.6 / sm_86), driver 597.06, CUDA 13.2 |
| CPU | Intel i7-13700HX, 16 cores / 24 threads, AVX2 |
| Memory | 2 × 32 GB DDR5-5600 SODIMM, 63.7 GiB available |
| Disk | Samsung PM9A1 NVMe, PCIe 4.0 ×4 |
| OS | Windows 10 IoT Enterprise LTSC, Build 19044 |
| Engine | Strata 0.1.75.1 (`strata.exe`, CUDA 13 Windows build) |
| Model | Qwen4-35B-A3B-Heretic-Q4_K_M.gguf (synthetic0x, via hf-mirror) |

6 GB of VRAM is the hard constraint: the weights do not fit, so all experts live in RAM and
only 903 slots are cached into VRAM.

> The desktop uses about 940 MiB of VRAM during testing (browsers and other Electron apps included).
> Closing them frees roughly 940 MiB, but at the 256K tier that still is not enough for the
> MTP draft layer (which needs 3.92 GiB) to enter VRAM.

---

## Measured Data

### Decode and Prefill Degrade as Context Grows

| Context Filled | Expert Slots | Decode | Prefill | Prefill Time | K/V Location |
|---|---:|---:|---:|---:|---|
| 8K | 997 | 33.64 tok/s | 865 tok/s | 9.5 s | VRAM |
| 32K | 997 | 33.00 tok/s | 956 tok/s | 34 s | VRAM |
| 128K | 985 | 31.07 tok/s | 867 tok/s | 151 s | VRAM, 1.29 GiB |
| **256K** | **903** | **30.01 tok/s** | **693 tok/s** | **378 s (6.3 min)** | Pinned RAM, 1.99 GiB |
| 1M | **307** | **9.95 tok/s** | 210 tok/s | **4974 s (82.9 min)** | Pinned RAM, 7.97 GiB |

All runs use the same parameters (`--kv k8v4 --kv-resident 20480 --expert-cache auto --prefill auto --spec 2 --suffix-draft 0`, greedy sampling).
Decode and prefill figures come from the engine's own timings output.

### Expert Cache Hit Rate (decode side)

| Context | Expert Slots | GPU Side (resident) | CPU Side (fallback) | Notes |
|---|---:|---:|---:|---|
| 128K | 985 | ample | very little | slots above threshold |
| 256K | 903 | ample | low | **before the speed cliff** |
| 1M | 307 | only 155,924 | **2,938,187 (share 0.56)** | **full slot eviction every token** |

Verbatim engine log from the 1M run:

```
experts streamed 2718322 (2718322 by DMA, host 17289.1 ms),
resident 155924, on the CPU 2938187 (share 0.56)
```

---

## Why the Speed Falls Off a Cliff

A single token must reach **40 layers × top-8 = 320 distinct experts**.

| Expert Slots | Meaning |
|---|---|
| < 320 | every token evicts all experts; the cache fails |
| ≥ 320 | barely avoids eviction |
| ≥ 640 | headroom for cross-token reuse |
| 903 / 985 / 997 (256K and below here) | steady at 30–33.6 tok/s |
| 307 (1M here) | **below threshold, decode -68%** |

So 256K → 1M is not a smooth degradation but **a single cliff**:
once VRAM is consumed by the 7.97 GiB KV streaming window, expert slots collapse from 903 to 307,
56% of expert compute falls back to the CPU, and decode drops from 30.01 to 9.95.

---

## Parameter List

| Parameter | Value | Why This Value |
|---|---|---|
| exe | `strata.exe` | Strata 0.1.75.1, CUDA 13 Windows build |
| `--pack` | `E:\Strata-data\packs\heretic-q4km\pack` | converted dense tensors + tokenizer |
| `--native` | `...\packs\heretic-q4km\trunk40.gguf` | 40-layer trunk (split from the original GGUF) |
| `--native-dense-gguf` | same | same file |
| `--ple-gguf` | `E:\Strata-data\Qwen4-35B-A3B-Heretic-Q4_K_M.gguf` | embeds the 160M-row PLE lookup table |
| `--ple-io` | `mmap` | **required on Windows**; direct I/O dies on the first prompt. Measured PLE cost is only 287.5 ms, not a bottleneck |
| `--expert-profile` | `...\profile_40x256.bin` | 40×256 slot ranking table (10240 pairs) |
| `--expert-cache` | `1200` (serve) / `auto` (one-shot tests) | serve pins ~1006–1008 expert slots in VRAM; `auto` yields 903 slots at 256K |
| `--kv` | `k8v4` | measured 2.7× faster than int8 here (see below) |
| `--kv-resident` | `20480` | moves the bulk of K/V into pinned RAM; VRAM keeps only the streaming window |
| `--max-context` | `262400` | = 262144 + 256 generation headroom (must fit prompt + max-new) |
| `--vram-reserve-mib` | `256` | more aggressive than upstream's 384; five consecutive runs with zero anomalies, ~70 extra slots |
| `--prefill` | `auto` | the engine picks the chunk size (8192 at 256K) |
| `--mtp` | `...\packs\heretic-q4km\mtp\rt` | auto-skipped at 256K because of insufficient VRAM |
| `--spec` | `2` | MTP window 2, the upstream-measured sweet spot |
| `--suffix-draft` | `3` (script) / `0` (tests) | tests use 0 to avoid inflated acceptance rates on repetitive text |
| `--gpu` | `0` | single card, index 0 |

### Command Line

```bat
strata.exe ^
  --pack        E:\Strata-data\packs\heretic-q4km\pack ^
  --native      E:\Strata-data\packs\heretic-q4km\trunk40.gguf ^
  --native-dense-gguf E:\Strata-data\packs\heretic-q4km\trunk40.gguf ^
  --ple-gguf    E:\Strata-data\Qwen4-35B-A3B-Heretic-Q4_K_M.gguf ^
  --ple-io      mmap ^
  --expert-cache auto ^
  --expert-profile E:\Strata-data\packs\heretic-q4km\profile_40x256.bin ^
  --kv          k8v4 ^
  --kv-resident 20480 ^
  --max-context 262400 ^
  --vram-reserve-mib 256 ^
  --prefill     auto ^
  --gpu         0 ^
  --mtp         E:\Strata-data\packs\heretic-q4km\mtp\rt ^
  --spec        2 ^
  --suffix-draft 3
```

Launch script: `start-heretic-256k.bat` (the only one kept; measured findings are written into its comments).

### Daily Use: serve Mode

For everyday use, launch the resident service instead of a one-shot test:

```bat
strata-heretic-256k-serve.bat   ->  strata.exe --serve + strata-heretic-256k-serve.json
```

- Same 256K parameters; `--vision` is injected automatically, plus `mmproj-Qwen4-35B-A3B-Heretic-BF16.gguf` for image input.
- OpenAI `/v1/*` and Anthropic `/v1/messages` are both compatible, so any client (including DeepSeek Harness, Claude-style agents) can connect by setting the model ID to `qwen4-35b-a3b-heretic-q4km` and the base URL to the serve address + `/v1`.
- MTP is off by default in the script, because the draft layer needs 3.92 GiB and would be silently skipped anyway.

![Monitor panel under real traffic](images/monitor-256k-serve.png)

**Screenshot notes (real traffic, not a benchmark)**: 47 requests served; decode average 35.5 tok/s,
prefill average 490 tok/s; 901 experts cached in VRAM (1.6 GiB); VRAM 5.6 / 6 GB; context fill 12% (32K of 262K).
Note that this is a *live* average — with prompt caching hitting 92% and a short average output of 313 tokens,
it reads higher than the 30.01 tok/s greedy benchmark at a saturated 256K context. Both numbers describe the same machine.

![Monitor panel, live traffic on 2026-12-09](images/monitor-256k-serve-2026-12-09.png)

**Screenshot notes (2026-12-09, live traffic)**: 30 requests served; decode average 40.8 tok/s,
prefill average 502 tok/s; 1,006 experts cached in VRAM (1.8 GiB); VRAM 5.8 / 6 GB; context fill 14% (37K of 262K);
GPU at 43 °C / 7 W. Same serve pipeline as above, captured during the 2026-12-09 tuning session.

---

## Comparison Against the Upstream README

Upstream uses an 8 GB RTX 3060 with UD-IQ4_XS, reaching 70 tok/s in daily use, 80.5 tok/s at 100K context,
and 1483 tok/s prefill on a 15K prompt. This machine is 6 GB + Q4_K_M, hitting 30.01 tok/s at 256K context.
The differences come from the following:

| Dimension | Upstream (8 GB) | This Machine (6 GB) | Impact |
|---|---|---|---|
| VRAM | 8192 MiB | 6144 MiB | expert slots 1675 (with MTP) vs 903 |
| Quantization | UD-IQ4_XS | Q4_K_M | experts 15–20% larger, **the single biggest gap** |
| CPU | i5-12490F, 6C12T | i7-13700HX, 16C24T | stronger CPU fallback here, but it cannot save it |
| Memory | 31.8 GiB available | 63.7 GiB available | this machine has more headroom |
| MTP | available (1675 slots) | skipped | no speculative acceleration here |
| Desktop VRAM use | 150–180 MiB | ~940 MiB | this machine loses about 760 MiB |
| Expert profile | real routing statistics (82 KB) | neutral uniform placeholder | lower hit rate here |
| Decode @100K | 80.5 tok/s | 31.07 tok/s | roughly 2.6× gap |

**Conclusion**: the speed gap is driven mainly by **the quantization tier (IQ4_XS vs Q4_K_M) and VRAM (8 vs 6 GB)**,
not by inadequate tuning. At comparable context lengths this machine already sits at a reasonable level for its
quantization tier; remaining headroom is covered below.

---

## Optimization Attempts: Both Candidates Rejected by Measurement

After a line-by-line comparison against the upstream README, two engine switches were tested:

| Candidate | Measured Result | Verdict |
|---|---|---|
| `--expert-cache-per-layer` | decode 30.05 (flat), prefill 639.4 (**-7.7%**), 800 slots (22/layer) | ❌ rejected |
| `--kv int8` (upstream's 128K–600K tier) | decode **11.20** (**2.7× slower**), 878 slots, KV 2.58 GiB | ❌ rejected |

### Why `--expert-cache-per-layer` Made It Slower

Engine log: `per-layer slots use each layer's blob: 843 uniform slots (1.60 GiB) -> 880 slots, 22 per layer (1.56 GiB)`.
Total slots drop from 903 to 800, and the fixed per-layer quota kills cross-layer reuse.
CPU fallback does fall (`CPU experts 3.47 distinct / 3.47 routed per layer`), but not enough to offset the loss.
**This is a triage switch for slot-starved setups** (such as the 307 slots at 1M); with enough slots it is a pure loss.

### Why `--kv int8` Is 2.7× Slower

The slot count differs by only 25 (878 vs 903), far above the 320 threshold, so **slots are not the cause**.
The bottleneck is the KV storage format:

- `k8v4` = INT8 K + rotated Q4_0 V, **816 B/cell**, with an optimized fused kernel on the V side
- `int8` = int8 codes + one fp16 scale per 64 values, **1024 B/cell**, requiring large-scale dequantization each step

At 256K context, every token must sweep the entire KV, and the dequantization cost overwhelms the decode loop.
**Upstream's int8 recommendation assumes 8 GB + IQ4_XS; it breaks down on 6 GB + Q4_K_M.**

---

## Context Tiers (Measured on This Machine)

Upstream gives general VRAM/RAM estimates; the measured values here are as follows (KV location is the pinned-RAM cost):

| Context | Parameters | K/V Location | Measured Decode | Recommendation |
|---|---|---|---|---|
| ≤ 32K | `--kv k8v4 --kv-resident 20480` | VRAM | 33.0–33.6 tok/s | everyday short chats |
| 128K | same | VRAM, 1.29 GiB | 31.07 tok/s | **best overall balance** |
| 256K | same | pinned RAM, 1.99 GiB | 30.01 tok/s | **recommended for long documents** |
| 512K–1M | same | pinned RAM, 4–8 GiB | ~20 → 9.95 tok/s | capability check only |

Upstream's pinned-memory estimates (int8 ~10.30 MiB/1K, k8v4 ~7.96 MiB/1K) match this machine:
256K × 7.96 MiB/1K ≈ 2.0 GiB, measured 1.99 GiB.

---

## Test Methodology

- Every test is a **fresh process**, to avoid state leaking between sessions.
- 16 new tokens are generated (decode side); fill text is `bench_*.txt` (real Chinese paragraphs encoded with the tokenizer exported from the pack, taking a prefix of 1,044,480 tokens).
- `--suffix-draft 0` rules out inflated acceptance rates caused by repetitive text.
- Decode and prefill come from the engine's `timings` output; logs are not parsed.
- Each tier is re-run at least once to confirm stability (128K/256K as single-run baselines; per-layer and int8 as paired comparisons).
- Context files are produced by `make_bench.py`; `tokenizers` does not recognize Strata's custom tokenizer, so the `tokenizer.json` inside the engine package is used instead.

---

## Remaining Headroom

| Path | Expected Gain | Cost |
|---|---|---|
| Swap MTP to an IQ4/Q4 draft head (~1.0 GiB) | draft layer enters VRAM, 30 → 40+ tok/s | download ~1 GB |
| Real `--expert-profile` + `--serve --expert-profile-save` self-learning | higher hit rate, cheaper prefill | purely local, zero download |
| Switch to UD-IQ4_XS weights | far more slots, 60+ tok/s within reach | download ~18 GB + re-split/iq_pack |

The current `profile_40x256.bin` is a **uniform-ranking placeholder** generated by `qwen4_neutral_profile.py`
(log: `10240 ranked pairs, built for 10240 slots`), not real routing-frequency statistics —
this is by far the largest untapped lever today.

---

## Packing & Reproduction Steps

From the raw GGUF to a launchable pack, four steps. All tool scripts ship with the engine repository.

### Step 1: Split the trunk, strip out the PLE

```bash
python qwen4_split_gguf.py \
  --in  Qwen4-35B-A3B-Heretic-Q4_K_M.gguf \
  --trunk trunk40.gguf
```

Why the split is mandatory: the original GGUF contains merged `attn_qkv_gate` tensors,
which `iq_pack` refuses to ingest directly. This produces the 40-layer trunk (trunk40.gguf);
the PLE (a 160M-row lookup table) stays in the original file and is loaded separately via `--ple-gguf`.

### Step 2: Build the native pack

```bash
python iq_pack.py --compat-bf16 \
  --trunk trunk40.gguf \
  --out   pack/
```

Measured at about 3 seconds: 901 indexed tensors, 252 canonical tensors converted to native,
a 0.75 GiB arena, and 83 quantization conversions; expert and PLE bytes unchanged;
emits `native_experts.txt` (v3, 40×256 = 19.5 GB) and 782 MB of dense weights.

### Step 3: Convert the MTP draft head

```bash
python mtp_qwen4_rt.py \
  --in  mtp-Qwen4-35B-A3B-Heretic-Q8_0.gguf \
  --out mtp/rt/
```

### Step 4: Generate the expert profile (required before launch)

```bash
python qwen4_neutral_profile.py \
  --layers 40 --slots 256 \
  --out profile_40x256.bin
```

⚠️ This step cannot be skipped: native packs require `--spec ≥ 2`, and `--spec` requires
`--expert-profile`. Note that this neutral profile is only a **uniform-ranking placeholder**;
for real hit rates, let the engine self-learn with `--serve` plus `--expert-profile-save`,
then swap it in on the next launch.

### Step 5: Launch

Use the parameter list above, or `start-heretic-256k.bat`.
Success criteria: the log shows `expert cache 903 slots`, `decode ... 30.01 tok/s`, and no `out of memory`.

---

## Pitfalls (Must-Read for Reproduction)

1. `--max-context` must be ≥ prompt + `--max-new`, or the engine refuses to start with
   `positive --max-new and --max-context must fit the prompt and generation`.
2. `--ple-io` must be `mmap` on Windows; `direct` crashes on the first prompt.
3. `iq_pack` cannot take the raw GGUF directly (it contains merged `attn_qkv_gate` tensors);
   `qwen4_split_gguf.py` must first split out trunk40.
4. native (IQ) packs require `--spec ≥ 2`, and `--spec` requires `--expert-profile`,
   so the profile must be generated before the first launch.
5. Large-page allocation is refused on this machine (`VirtualAlloc error 1314`), falling back to 4 KB pages; no functional impact.
6. The MTP draft layer needs 3.92 GiB; `STRATA_MTP_KEEP=1` fails outright on a 6 GB card.
7. Do not pipe background test output through `grep` — on a non-TTY the 4 KB block buffering swallows the progress lines; redirect to `> log 2>&1` instead.
8. The `--max-context` past 262144 warning comes from a **stale key** inside the GGUF;
   the model's true `max_position_embeddings = 1048576` with no rope scaling, so the warning can be ignored.

---

## In One Sentence

**256K is the physical ceiling of this 6 GB machine, and 30.01 tok/s already presses against the cap of its quantization tier;
1M fits but is unusable, unless you move to UD-IQ4_XS weights plus a smaller MTP draft head.**
