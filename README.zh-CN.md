# Qwen4-35B-A3B / Strata 本机部署报告

*[English version](README.md)*

> 所有数字均为本机实测，没有外推。

- 日期：2026-12-07
- 报告版本：v1.0（对应引擎 0.1.75.1 / 上游 README 对应 0.1.74）

**更新（2026-12-10）**：一夜调参产出新的生产配置与完整 A/B 记录——
见 [Strata 引擎调参报告](STRATA-调参报告.md) / [Tuning Report (EN)](STRATA-Tuning-Report-EN.md)。
最终生产配置：`--expert-cache 1200`（实得 1006–1008 专家槽）、`STRATA_ROUTE_TAIL_SKIP=0`、
`--spec 2 --suffix-draft 3`；实测短自然文本 34–35 tok/s、满 260K 上下文约 30 tok/s。
此前 `tail-skip=7` 的"+28%"被证实是重复 prompt 的虚高（真实价值 ≈1 tok/s），MTP 草稿头在 6 GB 卡上否决。

---

## 在一张 RTX A1000 6GB 上跑 Qwen4-35B-A3B：decode 30 tok/s

6 GB 显存跑 35B MoE。上下文塞到 **256K token 时仍稳定在 30.01 tok/s**；
1M 上下文也能跑通（无 OOM），但 decode 掉到 9.95 tok/s。
128K 以内的 prompt，专家缓存能维持在 985 槽以上，decode 31–33 tok/s。

下面每一个数字都是这台机器上实测的。

---

## 测试平台

| 项目 | 配置 |
|---|---|
| 显卡 | NVIDIA RTX A1000 6 GB Laptop（cc 8.6 / sm_86），驱动 597.06，CUDA 13.2 |
| CPU | Intel i7-13700HX，16 核 24 线程，AVX2 |
| 内存 | 2 × 32 GB DDR5-5600 SODIMM，63.7 GiB 可用 |
| 硬盘 | 三星 PM9A1 NVMe，PCIe 4.0 ×4 |
| 系统 | Windows 10 IoT 企业版 LTSC，Build 19044 |
| 引擎 | Strata 0.1.75.1（`strata.exe`，CUDA 13 Windows 构建） |
| 模型 | Qwen4-35B-A3B-Heretic-Q4_K_M.gguf（synthetic0x，hf-mirror） |

6 GB 显存是硬约束：权重装不下，专家全部放在内存，只有 903 个槽缓存进显存。

> 测试时桌面约占 940 MiB 显存（含浏览器等 Electron 应用）。
> 关掉这些能多出约 940 MiB，但 256K 档仍不足以让 MTP 草稿层（需 3.92 GiB）进入显存。

---

## 实测数据

### Decode 与 Prefill 随上下文的衰减

| 上下文填充量 | 专家槽 | Decode | Prefill | Prefill 耗时 | K/V 位置 |
|---|---:|---:|---:|---:|---|
| 8K | 997 | 33.64 tok/s | 865 tok/s | 9.5 s | 显存 |
| 32K | 997 | 33.00 tok/s | 956 tok/s | 34 s | 显存 |
| 128K | 985 | 31.07 tok/s | 867 tok/s | 151 s | 显存 1.29 GiB |
| **256K** | **903** | **30.01 tok/s** | **693 tok/s** | **378 s（6.3 min）** | 锁页内存 1.99 GiB |
| 1M | **307** | **9.95 tok/s** | 210 tok/s | **4974 s（82.9 min）** | 锁页内存 7.97 GiB |

全部使用同一套参数（`--kv k8v4 --kv-resident 20480 --expert-cache auto --prefill auto --spec 2 --suffix-draft 0`，greedy 采样），
decode 与 prefill 取自引擎自己输出的 timings。

### 专家缓存命中率（decode 侧）

| 上下文 | 专家槽 | GPU 侧（resident） | CPU 侧（回退） | 备注 |
|---|---:|---:|---:|---|
| 128K | 985 | 充足 | 极少 | 槽在阈值之上 |
| 256K | 903 | 充足 | 少 | **速度拐点之前** |
| 1M | 307 | 仅 155,924 次 | **2,938,187 次（share 0.56）** | **每 token 全量换槽** |

1M 那轮的引擎日志原文：

```
experts streamed 2718322 (2718322 by DMA, host 17289.1 ms),
resident 155924, on the CPU 2938187 (share 0.56)
```

---

## 速度断崖的机理

单个 token 需要访问 **40 层 × top-8 = 320 个不同专家**。

| 专家槽 | 含义 |
|---|---|
| < 320 | 每个 token 必然全量换槽，缓存失效 |
| ≥ 320 | 勉强免于换槽 |
| ≥ 640 | 有跨 token 复用余量 |
| 903 / 985 / 997（本机 256K 及以下） | 平稳在 30–33.6 tok/s |
| 307（本机 1M） | **跌破阈值，速度 -68%** |

所以 256K → 1M 不是平滑衰减，而是**一次断崖**：
显存被 7.97 GiB 的 KV 流式窗口占满后，专家槽从 903 直接掉到 307，
56% 的专家计算退回 CPU 执行，decode 从 30.01 掉到 9.95。

---

## 参数清单

| 参数 | 值 | 为什么是这个值 |
|---|---|---|
| exe | `strata.exe` | Strata 0.1.75.1，CUDA 13 Windows 构建 |
| `--pack` | `E:\Strata-data\packs\heretic-q4km\pack` | 转换产出的稠密张量 + 分词器 |
| `--native` | `...\packs\heretic-q4km\trunk40.gguf` | 40 层主干（由原 GGUF 拆分而来） |
| `--native-dense-gguf` | 同上 | 同一个文件 |
| `--ple-gguf` | `E:\Strata-data\Qwen4-35B-A3B-Heretic-Q4_K_M.gguf` | 内嵌 1.6 亿行 PLE 查表 |
| `--ple-io` | `mmap` | **Windows 上必须**；direct I/O 第一个 prompt 就死。实测 PLE 仅 287.5 ms，不是瓶颈 |
| `--expert-profile` | `...\profile_40x256.bin` | 40×256 槽位排序表（10240 pairs） |
| `--expert-cache` | `1200`（serve）/ `auto`（单次测试） | serve 固定约 1006–1008 专家槽驻留显存；`auto` 在 256K 下得 903 槽 |
| `--kv` | `k8v4` | 本机实测比 int8 快 **2.7 倍**（见下节） |
| `--kv-resident` | `20480` | KV 主体移入锁页内存，VRAM 只留流式窗口 |
| `--max-context` | `262400` | = 262144 + 256 生成余量（必须容纳 prompt + max-new） |
| `--vram-reserve-mib` | `256` | 比上游的 384 更激进，连跑 5 轮零异常，多约 70 槽 |
| `--prefill` | `auto` | 引擎自挑分块（256K 下为 8192） |
| `--mtp` | `...\packs\heretic-q4km\mtp\rt` | 256K 下因显存不足被自动跳过 |
| `--spec` | `2` | MTP 窗口 2，上游实测甜点 |
| `--suffix-draft` | `3`（脚本）/ `0`（测试） | 测试用 0 排除重复文本虚高接受率 |
| `--gpu` | `0` | 单卡，索引 0 |

### 命令行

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

启动脚本：`start-heretic-256k.bat`（本机唯一保留的一份，已写入实测注释）。

### 日常使用：serve 模式

日常用常驻服务，而不是一次性测试：

```bat
start-heretic-serve.bat   ->  strata.exe --serve + strata-heretic-256k-serve.json
```

- 参数沿用 256K 最优配置；`--vision` 自动注入，并挂载 `mmproj-Qwen4-35B-A3B-Heretic-BF16.gguf` 支持图像输入。
- 同时兼容 OpenAI `/v1/*` 与 Anthropic `/v1/messages`，任意客户端（含 DeepSeek Harness 等 Agent）把模型 ID 设为 `qwen4-35b-a3b-heretic-q4km`、baseUrl 填 serve 地址 + `/v1` 即可接入。
- 脚本默认不开 MTP：草稿层需 3.92 GiB，6 GB 卡上本来就会被静默跳过。

![真实流量下的 Monitor 面板](images/monitor-256k-serve.png)

**截图说明（真实流量，非跑分）**：累计 47 次请求；decode 均值 35.5 tok/s，prefill 均值 490 tok/s；
专家缓存 901 槽（1.6 GiB）在显存；显存 5.6 / 6 GB；上下文占用 12%（32K / 262K）。
这是**在线均值**——prompt 复用率 92%、平均输出仅 313 token，所以读数比「256K 满上下文 greedy 基准 30.01 tok/s」高；
两个数字描述的是同一台机器。

![Monitor 面板，2026-12-09 真实流量](images/monitor-256k-serve-2026-12-09.png)

**截图说明（2026-12-09，真实流量）**：30 次请求；decode 均值 40.8 tok/s，prefill 均值 502 tok/s；
专家缓存 1,006 槽（1.8 GiB）在显存；显存 5.8 / 6 GB；上下文占用 14%（37K / 262K）；GPU 43 °C / 7 W。
与上图同一条 serve 链路，摄于 2026-12-09 调参会话期间。

---

## 与上游 README 的对照

上游用 8 GB RTX 3060 + UD-IQ4_XS，达到日常 70 tok/s、100K 上下文 80.5 tok/s、15K prompt prefill 1483 tok/s。
本机 6 GB + Q4_K_M，256K 上下文 30.01 tok/s。差异来源如下：

| 维度 | 上游（8 GB） | 本机（6 GB） | 影响 |
|---|---|---|---|
| 显存 | 8192 MiB | 6144 MiB | 专家槽 1675（带 MTP）vs 903 |
| 量化 | UD-IQ4_XS | Q4_K_M | 专家总尺寸大 15–20%，**这是最大差距** |
| CPU | i5-12490F，6C12T | i7-13700HX，16C24T | 本机 CPU 回退更强，但救不了 |
| 内存 | 31.8 GiB 可用 | 63.7 GiB 可用 | 本机更宽裕 |
| MTP | 可用（1675 槽） | 被跳过 | 本机无投机加速 |
| 桌面显存占用 | 150–180 MiB | 约 940 MiB | 本机少约 760 MiB |
| 专家 profile | 真实路由统计（82 KB） | neutral 均匀占位 | 本机命中率偏低 |
| Decode @100K | 80.5 tok/s | 31.07 tok/s | 约 2.6 倍差距 |

**结论**：速度差距的主因是**量化档位（IQ4_XS vs Q4_K_M）与显存（8 vs 6 GB）**，不是调参不到位。
本机在同等上下文长度下已达该量化档的合理水平，剩余空间见下节。

---

## 优化尝试：两项候选全部实测否决

对照上游 README 逐项比对后，实测了引擎中两个相关开关：

| 候选 | 实测结果 | 判定 |
|---|---|---|
| `--expert-cache-per-layer` | decode 30.05（持平）、prefill 639.4（**-7.7%**）、800 槽（22/层） | ❌ 否决 |
| `--kv int8`（上游推荐 128K–600K 档） | decode **11.20**（慢 **2.7 倍**）、878 槽、KV 2.58 GiB | ❌ 否决 |

### 为什么 `--expert-cache-per-layer` 反而变慢

引擎日志：`per-layer slots use each layer's blob: 843 uniform slots (1.60 GiB) -> 880 slots, 22 per layer (1.56 GiB)`。
总槽从 903 降到 800，每层固定配额导致跨层复用失效。
CPU 回退确实减少（`CPU experts 3.47 distinct / 3.47 routed per layer`），但抵不过损失。
**这是槽不足时的急救开关**（如 1M 的 307 槽），槽充足时纯亏。

### 为什么 `--kv int8` 慢 2.7 倍

槽数只差 25 个（878 vs 903），远在 320 阈值之上，**与槽无关**。瓶颈在 KV 存储格式：

- `k8v4` = INT8 的 K + rotated Q4_0 的 V，**816 B/cell**，V 侧有优化融合 kernel
- `int8` = int8 codes + 每 64 值一个 fp16 scale，**1024 B/cell**，每步都要做大规模反量化

256K 上下文每 token 要过一遍全部 KV，反量化开销压垮解码循环。
**上游的 int8 建议建立在 8 GB + IQ4_XS 上，搬到 6 GB + Q4_K_M 就失效了。**

---

## 上下文档位（本机实测版）

上游给的是显存/内存的通用估算，本机实测如下（KV 落点为锁页内存开销）：

| 上下文 | 参数 | K/V 位置 | 实测 decode | 建议 |
|---|---|---|---|---|
| ≤ 32K | `--kv k8v4 --kv-resident 20480` | 显存 | 33.0–33.6 tok/s | 日常短对话 |
| 128K | 同上 | 显存 1.29 GiB | 31.07 tok/s | **综合最优** |
| 256K | 同上 | 锁页内存 1.99 GiB | 30.01 tok/s | **长文档推荐** |
| 512K–1M | 同上 | 锁页内存 4–8 GiB | 约 20 → 9.95 tok/s | 仅能力验证 |

上游的锁页开销估算（int8 约 10.30 MiB/1K、k8v4 约 7.96 MiB/1K）与本机吻合：
256K × 7.96 MiB/1K ≈ 2.0 GiB，实测 1.99 GiB。

---

## 测试方法

- 每次测试都是**全新进程**，避免会话间状态残留。
- 生成 16 个新 token（decode 侧），填充文本为 `bench_*.txt`（由 pack 导出的 tokenizer 编码的真实中文段落，1,044,480 tokens 取前缀）。
- `--suffix-draft 0` 排除重复文本导致的接受率虚高。
- decode 与 prefill 取自引擎 `timings` 输出，未解析日志。
- 同一档位至少复跑一次确认稳定性（128K/256K 为单次基准，per-layer 与 int8 为对照复跑）。
- 上下文文件由 `make_bench.py` 生成；tokenizers 不认 Strata 自定义分词器，故改用引擎包内 `tokenizer.json`。

---

## 仍可突破空间

| 路径 | 预期收益 | 成本 |
|---|---|---|
| MTP 换 IQ4/Q4 草稿头（约 1.0 GiB） | draft 层进显存，30 → 40+ tok/s | 下载约 1 GB |
| 真实 `--expert-profile` + `--serve --expert-profile-save` 自学习 | 提升命中率，prefill 更省 | 纯本地，零下载 |
| 换 UD-IQ4_XS 权重 | 槽数大增，可上 60+ tok/s | 下载约 18 GB + 重新 split/iq_pack |

当前 `profile_40x256.bin` 是 `qwen4_neutral_profile.py` 生成的**均匀排名占位表**
（日志：`10240 ranked pairs, built for 10240 slots`），并非真实路由频率统计——这是目前最大的一处未榨干。

---

## 打包与复现步骤

从原始 GGUF 到可启动的 pack，共四步。所有工具脚本都在引擎仓库里。

### 第 1 步：拆分主干，剥出 PLE

```bash
python qwen4_split_gguf.py \
  --in  Qwen4-35B-A3B-Heretic-Q4_K_M.gguf \
  --trunk trunk40.gguf
```

为什么必须拆：原 GGUF 里含 `attn_qkv_gate` 合并张量，`iq_pack` 直接吃会被拒。
拆出 40 层主干（trunk40.gguf），PLE（1.6 亿行查表）留在原文件里，由 `--ple-gguf` 单独加载。

### 第 2 步：构建 native pack

```bash
python iq_pack.py --compat-bf16 \
  --trunk trunk40.gguf \
  --out   pack/
```

实测约 3 秒完成：901 个索引张量、252 个 canonical 张量转 native、arena 0.75 GiB、83 处量化转换；
专家与 PLE 字节不变；产出 `native_experts.txt`（v3，40×256 = 19.5 GB）与 dense 782 MB。

### 第 3 步：转换 MTP 草稿头

```bash
python mtp_qwen4_rt.py \
  --in  mtp-Qwen4-35B-A3B-Heretic-Q8_0.gguf \
  --out mtp/rt/
```

### 第 4 步：生成专家 profile（启动前置条件）

```bash
python qwen4_neutral_profile.py \
  --layers 40 --slots 256 \
  --out profile_40x256.bin
```

⚠️ 这一步不能省：native pack 强制要求 `--spec ≥ 2`，而 `--spec` 又需要 `--expert-profile`。
注意这份 neutral profile 只是**均匀排名占位表**；要获得真实命中率，
请用 `--serve` 配合 `--expert-profile-save` 让引擎自学习，下次启动时替换。

### 第 5 步：启动

用上面的「参数清单」或 `start-heretic-256k.bat` 启动即可。
验证标准：日志出现 `expert cache 903 slots`、`decode ... 30.01 tok/s`、无 `out of memory`。

---

## 踩坑清单（复现必读）

1. `--max-context` 必须 ≥ prompt + `--max-new`，否则启动即报
   `positive --max-new and --max-context must fit the prompt and generation`。
2. `--ple-io` 在 Windows 必须是 `mmap`，`direct` 第一个 prompt 即崩。
3. `iq_pack` 不能直接吃原始 GGUF（含 `attn_qkv_gate` 合并张量），
   必须先 `qwen4_split_gguf.py` 拆出 trunk40。
4. native (IQ) pack 强制要求 `--spec ≥ 2`，而 `--spec` 又需要 `--expert-profile`，
   故必须先生成 profile 才能启动。
5. 大页申请在本机被系统拒绝（`VirtualAlloc error 1314`），退化为 4 KB 页，不影响功能。
6. MTP 草稿层需 3.92 GiB，`STRATA_MTP_KEEP=1` 在 6 GB 卡上会直接失败。
7. 后台跑测试时不要给输出加 `grep` 管道——非 TTY 下 4 KB 块缓冲会吞掉进度行，改用 `> log 2>&1` 落盘。
8. `--max-context` 超过 262144 的警告来自 GGUF 内一个**过期键**；
   模型真实 `max_position_embeddings = 1048576` 且无 rope scaling，警告可忽略。

---

## 一句话总结

**256K 是这台 6 GB 显存机器的物理上限，30.01 tok/s 已贴着该量化档的天花板；
1M 能装但不可用，除非换 UD-IQ4_XS 权重 + 更小的 MTP 草稿头。**
