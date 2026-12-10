# Strata 引擎调参报告 — Qwen4-35B-A3B-Heretic Q4_K_M / 256K

- **报告日期**：2026-12-10
- **调参周期**：2026-12-09 00:30 → 2026-12-10 02:28
- **适用对象**：`D:\AIsoftwares\Strata-engine` + `E:\Strata-data`，经 `/v1` API 供 dsh 使用
- **约束**：不换模型、不换运行时；所有 A/B 在同一台机器上独立进程、多轮交叉

---

## 一、结论先行

| 项目 | 结论 |
|---|---|
| **最终生产配置** | `--expert-cache 1200`（实得 1006~1008 槽）、`--kv k8v4 --kv-resident 20480`、`--max-context 262400`、`--vram-reserve-mib 256`、`--prefill auto`、`--spec 2 --suffix-draft 3`、`env STRATA_ROUTE_TAIL_SKIP=0`（2026-12-09 22:45 由 7 改为 0）|
| **真实速度（自然文本）** | 短文本（1K）≈ **34~35 tok/s**；长上下文（64K~107K）≈ **28~34 tok/s**；满上下文（260K）纯 decode ≈ **30 tok/s** |
| **prefill** | 自然文本短 prompt ≈ 500~690 tok/s；长上下文冷读 ≈ 270~360 tok/s |
| **tail-skip 的最终判定** | 真实价值只有约 **1 tok/s**（此前 +28% 是规则/重复 prompt 让 suffix-draft 100% 命中的虚高）。为还原答案质量，已关闭（=0） |
| **MTP 的最终判定** | 6GB 卡 + Q8 头是死结；低比特 iq4nl 头虽能跑（+20%），但占用显存/掉 300 专家槽/接受率波动，且质量优先下不值得 → **不采纳，临时文件已删** |
| **性能天花板** | 当前配置已在「上专家」曲线的拐点；再堆槽或缩 KV 都进 ±10% 噪声区间，无实质收益 |

> **使用方法**：双击 `terminal/start-heretic-serve-console.bat` 启动，默认弹仪表盘 `http://127.0.0.1:8080/#monitor`；dsh 侧用 `/v1/chat/completions` 接入，模型名按 config 的 `model_name`。

---

## 二、环境与测试方法

### 2.1 硬件 / 软件

| 项 | 值 |
|---|---|
| GPU | NVIDIA RTX A1000 6GB Laptop（compute 8.6，PCIe 13.0 GB/s 实测）|
| CPU / 内存 | 13 代 i7-13700HX，16 物理核 / 24 逻辑，64 GB RAM（AVX-2）|
| 引擎 | q4_lite **0.1.75.1** CUDA13（`strata.exe`，222 MB）|
| 模型 | Qwen4-35B-A3B-Heretic **Q4_K_M**（主 GGUF 约 36 GB，40 层 MoE）|
| 上下文 | 训练上限 262144，配置 `max-context 262400`（多 256 给生成留余量）|
| 调用链 | `start-heretic-serve-console.bat` → `.ps1`（纯启动器）→ `serve_with_effort_sampling.py`（档位采样 wrapper）→ `serve/server.py`（读 JSON + 追加参数/注入 env）→ `strata.exe --serve` |

### 2.2 方法论：一条贯穿全程的教训

**规则/重复的 prompt 会让 suffix-draft 近乎 100% 命中，得出虚高 20~70 tok/s 的假象；必须用真实自然文本。**

- 早期用规则递增 token id 做 prompt，`tail-skip` 测出 **+28%**（44.33→56.87）、suffix 命中 100% → 57 tok/s。
- 换成自构 tokenizer 编码的中英混合非重复自然文本后，`tail-skip` 真实只值 **1 tok/s**、suffix 命中 0% → 34 tok/s。
- 小说拼两遍导致段落重复，`suffix-draft` 又命中 73~80%，decode 显示 53~55 tok/s；关闭后纯 decode 仅 30 tok/s。
- **因此本报告所有可用于决策的速度数字，均来自自然文本或明确标注的重复文本反例。**

测试习惯：每组独立进程、固定同一 prompt、`max-new 128`、读引擎自带 `decode`/`prefill` timings；关键结论做 2~3 轮交叉（同配置本身有 ±5~10% 波动）。

---

## 三、调参历程（11 个阶段）

### 阶段 1 · 初始调研与 tail-skip=7（12-09 00:30~00:45）

调研 GitHub `Niko1221/Strata` v0.1.42 案例与 issue，社区报告 `STRATA_ROUTE_TAIL_SKIP=7` 在 RTX 3060/A4000/P100 上 +12~15% decode。机制：验证窗口里若某专家**每个 token 都路由到 rank 7 或更低**，则跳过该未驻留专家，减少从 RAM/PCIe 拉取。

本地首轮 A/B（1024 tok、固定 `--pcie-frac 0.10`、3 轮交叉）：**44.33 → 56.87 tok/s（+28%，3/3 胜）**。据此在 JSON 的 `env` 与 CLI bat 两处写入 `STRATA_ROUTE_TAIL_SKIP=7`。代价：输出轻微改变（KL≈0.006），设 0 可还原。

> 这个 +28% 后来被证明是规则 prompt 的虚高（见阶段 9、10）。

### 阶段 2 · 专家槽位优化：`--expert-cache 1200`（12-09 02:00~02:25）

**问题**：显存账本吃紧——6 GB 中要装专家缓存 903 槽(1.60 GiB) + KV 常驻(1.99 GiB pinned) + dense/投影(772+847 MiB) + 448 MiB 硬保留(256 reserve +192 post-cache)，空闲仅 147~220 MiB；`auto` 模式在 64K prompt 下还会把槽位动态回收到 848。

**关键发现**：`--expert-cache auto` 偏保守，显式写 `1200` 能吃到物理上限 **1008 槽 / 1.79 GiB**（写 1500/2000 都被裁到 1008，不再增长）。

实测收益（关投机解码消除抖动，2 轮交叉）：

| 场景 | auto 903 槽 | 显式 1200 → 1008 槽 | 提升 |
|---|---|---|---|
| 1K decode | 31.41 / 32.59 | 34.02 / 35.24 | **+8%** |
| 64K decode | 30.93（掉到 848 槽）| 32.37（稳住 1008）| **+4.7%** |
| 64K prefill | 670.20 tok/s | 731.98 tok/s | **+9.2%** |

**已执行**：JSON 与 CLI bat 的 `--expert-cache auto` → `1200`，均先备份 `.bak2`；保留 `vision` 段和 tail-skip=7。实跑验证 1008 槽生效。

### 阶段 3 · 启动链梳理 + 启动器清理 + 默认仪表盘（12-09 02:30~02:40）

- **参数唯一源是 JSON**，不是 ps1：ps1 只含路径/端口常量，第 15 行注释自证「CONFIG = 唯一运行配置」；`server.py` 会按 config 字段**追加** `--serve`/`--vision`/`--vram-elastic`/`--conversation-cache-mib N` 并注入 env，所以最终命令行 ≠ JSON 的 `args`。
- **启动器清理**：terminal 下 4 个 bat 只留 1 个（`start-heretic-serve-console.bat`），其余 3 个完整备份到 `launcher-cleanup/moved-bats/`，无不可逆删除。
- **默认页面改为仪表盘**：dsh 只用 `/v1` API，不需要聊天框。ps1 去掉 `--open`，改为后台轮询 8080 ready 后打开 `http://127.0.0.1:8080/#monitor`；JSON 新增 `open_browser: false` 兜底（优先级高于 `--open`，防旧 bat 弹聊天页）。未改任何引擎自带前端。

### 阶段 4 · KV 热窗口极限实测（12-09 02:40~02:50）

用户问 `--kv-resident 20480` 能否缩小换 prefill。结论：**不能，净亏，且有硬边界**。

| kvr | 槽位 | 64K decode | 64K prefill |
|---|---|---|---|
| **20480（当前）** | 1008 | 34.09（均值）| 752.30（均值）|
| 10240 | 1053 | 33.21 | 736.49 |
| 8192 | 1062 | 33.78 | 760.01 |
| 4096 | 1079 | **29.70（−8.2%）** | 708.08 |
| 1024 | 1092 | **引擎失败** | — |

源码 `layer.cpp:785-794`：默认下限 4096（注释 `was 20480`），`STRATA_KV_RESIDENT_MIN=N` 可覆盖；压到 1024 时 verify window 报 `256 slots is fewer than the resolve block (1024)` 直接退出。**保持 20480**——瓶颈是 MoE 专家加载不是 KV 注意力，缩窗口是往错的地方使劲。

### 阶段 5 · 专家槽边际收益 + 视觉按需启动（12-09 03:00）

- **澄清两个「缓存」**：`--kv-resident` 的 KV 热窗口命中率是**物理带宽**问题（每步要不要经 13 GB/s PCIe 搬 K/V），不是省 token；`--conversation-cache` 才是复用历史省重复 prefill，本地单会话基本不要紧。
- **专家槽确实重要**：897→1008 槽，64K decode +7.2%、prefill +3.7%。但 1008 已饱和——用 `--vram-reserve-mib 64` 顶到 1115 槽，8K 3 轮交叉 decode 仅 +1.0%、prefill +1.4%，全在噪声内。**保持 reserve 256**。
- **重大证伪并撤回**：此前认为「WebUI 视觉塔占 951 MiB、移除可省近 1 GiB」。真实 WebUI A/B 证明视觉塔**按需启动**（`images: the image encoder starts with the first picture and stops after 120 s without one`），纯文本 API 不传图就不占显存；保留/移除 vision 段只差 2 槽（1006 vs 1008）。用户当初「保留视觉」的选择没有性能代价。

### 阶段 6 · 思考档位查证 + 档位采样 wrapper（12-09 03:50~11:07）

- **启动默认 = high**（不是 low）：config `effort: high` + `thinking: on`，三次真实启动日志均打印 `thinking level: high`。优先级：POST /settings 共享设置 > config > 模板默认 high。
- **dsh 六档折叠成 4 档**：Qwen4 模板只认 `off/low/high/xhigh`。映射：关(off/low 关闭思考) → off；低 → low；**中 → high**；高 → high；超高 → xhigh；**极致(max) → xhigh**。即「中＝高」「超高＝极致」完全等价。⚠️ 若 dsh「极致」发的是 `ultra`/`extreme` 等白名单外词会 HTTP 400。
- **档位采样 wrapper**：`serve_with_effort_sampling.py` 通过外部 import `serve/server.py` + monkey-patch `Service.run`，按 `reasoning_effort` 注入不同采样参数（客户端显式字段优先），不改引擎源码、引擎升级不受影响。已迁入 `terminal/` 与 ps1 同目录，ps1 的 `$WRAPPER` 指向它。四组采样（off/low/medium/xhigh）已验证。

### 阶段 7 · KVMem 对比（穿插进行）

用户部署了 KVMem v0.20.poly1 备选运行时。对比结论：

- 权重可直接复用（Heretic 36 GB GGUF 被 `--model` 加载 13.5s），但 pack/profile/KV 旁挂产物不通用。
- **纯 decode**：1K/8K/32K/64K/128K = Strata 34.36/31.39/33.52/30.06/30.04 vs KVMem 32.94/35.36/34.01/33.65/34.69 tok/s，KVMem 平均仅 +7%；32K 后 Strata 已平台化。
- **prefill**：Strata 610~782 vs KVMem 371~500 tok/s（Strata 快 1.6~1.9×），128K 首 token 206s vs ≈354s。
- KVMem 在该模型上**完全无法投机解码**（无内嵌 MTP 头、旁挂头被拒）；tail-skip 可迁移（+24.6%）。
- **结论：不切换主力运行时**，KVMem 保留为实验/备选。

### 阶段 8 · MTP 探索（12-09 21:20~22:00）

研读社区文章 `wiseaser/qwen4-35b-on-8gb-vram-80toks`（8GB 卡 + IQ4_NL MTP 头，接受率 99% → 87 tok/s）。

- **发现**：本地其实有 MTP 文件齐全，但因自定义 `model_name` 不被识别为 GGUF build + `drafting: off` 双重作用，被判「缺失」而剥掉。
- **Q8 头是死结**：本地 MTP 头是 Q8_0（约 1.95 GiB），6GB 装不下。强制保留后 `0 MiB VRAM free`、request stall，decode 崩到 10~13 tok/s（比不开慢 3×）；降 ec/kvr 都无效。
- **低比特头突破**：`tools/qwen4_mtp_rt.py` 能从本地 Q8 GGUF **免联网**反重量化成 iq4nl 头（497 MB，仅占 539 MiB VRAM）。实测 iq4nl + spec2 + suffix0：接受率 71~73%，decode **40.8 tok/s（+20%）**，无 stall。
- **重要反例**：重复文本（nat_4k，4-gram 唯一率 49%）时 suffix-draft 100% 命中 → 73 tok/s，远超 MTP 的 46。文本越重复 suffix 越强、越自然 MTP 越强。
- **最终未采纳**：见阶段 9 的质量优先决策；临时量化头 2026-12-10 已按用户要求删除。

### 阶段 9 · 质量优先验证（12-09 22:00）

用户要求：维持精度、decode 35 tok/s 左右即可，质量更重要。自然文本 greedy、每组 3 轮：

| 组 | 配置 | 槽位 | decode 均值 |
|---|---|---|---|
| A | 当前生产（tail-skip=7 + suffix3）| 1008 | **35.10** |
| B | 关 tail-skip | 1008 | 34.08 |
| C | 关 tail-skip + iq4nl MTP + spec2 | 711 | 37.22（波动大）|
| Q | 全质量（再关 ADAPT_FETCH + PREFILL_CPU_SHARE + MTP）| 711 | 31.92 |

**修正重大认知**：tail-skip 自然文本下只值 1 tok/s（3%），此前 +28% 是规则 prompt 虚高。MTP 无损性无法用输出比对验证（ADAPT_FETCH 有状态、greedy 也非确定，同配置输出彼此不同）。**决策**：保持当前配置（35.10 已达标）；若在意 tail-skip 改写，关掉它代价仅 1 tok/s。不引入 MTP、不关 ADAPT_FETCH/PREFILL_CPU_SHARE。

### 阶段 10 · 改掉 tail-skip + 256K 满上下文实测（12-09 22:45）

用户指令：把 `STRATA_ROUTE_TAIL_SKIP` 改掉，用小说 `小夫妻天天恶战小说.txt`（20.3 万字符 / 138781 tokens）测 256K。构造 260000-token prompt（原文一遍 + 段落乱序一遍，加前缀防完全重复）。

| 组 | env | suffix-draft | prefill | decode | suffix 命中 |
|---|---|---|---|---|---|
| tail0 | =0（改后）| 3 | 687.36 tok/s | 53.65 | 73.5% |
| tail0_nosuffix | =0（改后）| 0 | 661.42 tok/s | **29.97** | 0 |
| tail7 | =7（改前）| 3 | 673.95 tok/s | 54.90 | 80% |

**结论**：① 满上下文纯 decode 仅 **30 tok/s**，比短文本低 14%，是 26 万 token KV 搬运变重的真实代价；② tail-skip 7→0 在 256K 下速度几乎无差（噪声内），改掉无速度代价、答案不被 rank7 改写；③ 53~55 是 suffix 假象。**已执行**：JSON 的 env `7`→`0`（备份 `*.before-tail0`），本轮 CLI 直跑验证，产物 `ctx256k/` 测试后删除。

### 阶段 11 · 服务端拉起与运行监测（12-10 01:35~02:28）

用户手动重启，01:35:30 新进程（PID 22332）启动。**日志核对确认全部配置生效**：本次启动后零条 `tail-skip=7 is ON` 行（引擎仅在开启时打印，关闭时静默）→ tail=0 生效；`expert cache 1006 slots`、KV 1.99 GiB pinned、262400、spec2+suffix3 全部就位，无 stall。

运行监测（6+ 请求，全部 HTTP 200）：tail=0 下真实 decode 落在 **28~45 tok/s**；会话缓存复用强（多数 prompt 命中 5.9万~8万 token）；GPU 请求时 98% 满载、间隙 0~32%，显存稳定 5793~5856 MiB。上下文从 52K 一路增长到 107K，decode 随之从 37~45 掉到 28~32，符合长上下文 KV 搬运变重的预期。

⚠️ **02:20 服务端已退出**（8080 无监听、进程消失、显存回落到 767 MiB），日志末条请求正常完成、无报错，疑似控制台被关闭或正常退出。当前如需使用需重新拉起。

> 关于「prefill 变慢」的澄清：日志里 `read in X ms (Y tok/s)` 的分母是**新读的 token**；缓存几乎全命中时只读几十~几百 token，数字低是固定开销占比高，不代表整体变慢。

---

## 四、最终生产配置（逐项）

文件：`D:\AIsoftwares\Strata-engine\terminal\strata-heretic-256k-serve.json`

| 参数 | 值 | 说明 / 依据 |
|---|---|---|
| `--pack` / `--native` / `--native-dense-gguf` | `PACK\pack` / `PACK\trunk40.gguf` | q4_lite 私有 pack + 40 层主干视图 |
| `--ple-gguf` / `--ple-io` | `Qwen4-...-Heretic-Q4_K_M.gguf` / `mmap` | 36 GB 主权重，内存映射读取 |
| `--expert-cache` | **1200** | 引擎裁到 1006~1008 槽（阶段 2 优化成果）|
| `--expert-profile` | `profile_40x256.bin` | 专家热度画像，决定驻留 |
| `--kv` / `--kv-resident` | `k8v4` / **20480** | int8 K + Q4 V；完整 K/V 在 1.99 GiB pinned RAM（阶段 4 保持）|
| `--max-context` | **262400** | 256K + 256 生成余量 |
| `--vram-reserve-mib` | **256** | 给 CUDA 上下文/buffer 留余量（阶段 5 保持）|
| `--prefill` | `auto` | 引擎自动定 chunk（本机 3072/8192）|
| `--spec` / `--suffix-draft` | `2` / `3` | 投机验证窗口 2 + 后缀草稿（spec3/4 实测更慢）|
| `env.STRATA_ROUTE_TAIL_SKIP` | **0** | 2026-12-09 22:45 由 7 改 0，质量还原、速度无损（阶段 10）|
| `open_browser` | `false` | 配合 ps1 默认开仪表盘（阶段 3）|
| `effort` / `thinking` | `high` / `on` | 请求可用 `reasoning_effort` 覆盖（阶段 6）|
| `vision`（含 `gpu:true`）| 保留 | 按需启动，纯文本不占显存（阶段 5 撤回移除建议）|
| `drafting` / `qwen4_mtp_mode` | `off` / `auto` | MTP 不启用（阶段 8 决策）|

**server.py 自动追加/注入（不在 JSON）**：`--serve`、`--vision`、`--vram-elastic`（vision.gpu=true 时）、`--conversation-cache-mib N`（按 64 GB RAM 自动算）、`CUDA_VISIBLE_DEVICES=0`、JSON 的 `env`。

**启动器**：`start-heretic-serve-console.bat`（唯一保留）→ `.ps1` → `serve_with_effort_sampling.py`（档位采样）→ `server.py`。

---

## 五、性能基准速查

| 场景 | decode (tok/s) | prefill (tok/s) | 备注 |
|---|---|---|---|
| 短文本自然文本 1K | **34~35** | 500~690 | 真实日常基准 |
| 64K 长上下文 | 32~34 | 730~750 | 专家槽 1008 |
| 107K 长上下文 | 28~32 | 270~360（冷读） | KV 搬运变重 |
| 260K 满上下文纯 decode | **30** | 661~687 | 小说 prompt，suffix 关 |
| ~~规则递增 prompt~~ | ~~57~~ | ~~604~~ | ❌ suffix 100% 命中，虚高 |
| ~~重复段落 prompt~~ | ~~73~~ | — | ❌ suffix 100% 命中，虚高 |
| ~~小说拼两遍 + suffix~~ | ~~53~55~~ | — | ❌ suffix 73~80% 命中，虚高 |

**给 dsh 的估算口径**：自然语言/代码按 **30~35**，长上下文按 **28~32**；任何 50+ 的数字先怀疑 suffix 命中。

---

## 六、被否决 / 撤回的决策（重要教训）

| 决策 | 结论 | 原因 |
|---|---|---|
| 保留 tail-skip=7 提速 | ❌ 已改 0 | 真实只值 1 tok/s，+28% 是虚高；改写答案 |
| 缩 `--kv-resident` 换 prefill | ❌ | 10240/8192/4096 全净亏，1024 触发引擎失败 |
| 移除 `vision` 段省 1 GiB | ❌ 撤回 | 视觉塔按需启动，纯文本不占显存，只差 2 槽 |
| `--vram-reserve-mib` 降到 64 上槽 | ❌ | 1115 槽仅 +1% 且在噪声内，压缩 verify buffer 余量 |
| reserve 300 保底 200 MiB free | ❌ 回退 256 | free 与 reserve 非线性（实测 300 反而 free 150 MiB）|
| `--spec` 3 / 4 | ❌ | 31.6 / 29.9，均慢于 spec 2 |
| 6GB 卡上 Q8 MTP 头 | ❌ | stall，decode 10~13 tok/s |
| 低比特 iq4nl MTP 头 | ❌ 不采纳 | +20% 但掉 300 槽、接受率波动、质量优先下不值 |
| 切换 KVMem 运行时 | ❌ | prefill 慢 1.6~1.9×、无法投机解码，平均仅 +7% decode |

---

## 七、遗留与建议

1. **服务端当前已停**（02:20 退出），如需使用重新双击 `start-heretic-serve-console.bat`；tail-skip=0 已在磁盘配置，重启即生效。
2. **注意事项超过训练长度**：`--max-context 262400 > 训练上限 262144`，每次启动会打印警告；安全 prompt 上限约 262144 − 生成长度。真要突破需 `--rope-scaling yarn --rope-scale 1`（未启用）。
3. **dsh 档位**：选「超高」即拉满思考；确认「极致」发的不是 `ultra`/`extreme`（否则 400）。可用 `/api-monitor` 或 `GET /api/requests?id=<id>` 查实际 `reasoning_effort`。
4. **长上下文掉速是物理必然**：想稳住 30+ tok/s，控制单轮上下文长度（适时开新会话）比改参数有效。
5. **临时产物已清理**：256K 测试目录 `ctx256k/`、MTP 量化头 `mtp-rt-iq4nl`/`mtp-rt-q4_0` 均已删除；保留的是可复现脚本、报告和备份。

---

## 八、产物索引（均在工作空间 `D:\AIsoftwares\userwork\2026-12-09-00-30-40\`）

| 目录 | 内容 |
|---|---|
| `mtp-bench/` | `REPORT.md`（MTP 完整报告）、`QUALITY-REPORT.md`（质量 + 256K）、A/B/C/Q 组日志、脚本 |
| `slots-bench/` | `REPORT.md`（槽位优化）、`run_slots.sh`/`run_experts.sh`、KV 窗口各档日志 |
| `kvmem-bench/` | `REPORT.md`、`run_ab.sh`、KVMem vs Strata 日志 |
| `launcher-cleanup/` | `STARTUP-PARAMS.md`（参数表 + 调用链 11 节）、`moved-bats/`（3 个移走的 bat）|
| `webui-check/` | 视觉塔 A/B、档位冒烟的临时 config 与日志 |
| `terminal-bak-backup/` | 生产配置各轮备份（含 `*.before-tail0`）|
| `.workbuddy/memory/2026-12-09.md` | 逐阶段工作日志（原始记录）|
| 本报告 `STRATA-调参报告.md` | 全局汇总 |
