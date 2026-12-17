# 大模型推理性能测试方案设计与执行 Prompt（v3 · 单机 8 卡适配版）

## 1. 启动前对齐与《测试方案确认表》（执行前门禁）
在执行任何正式部署或压测前，先对照下表核对用户已提供的信息，**仅针对缺失或有歧义的项发出一轮精简问询**（避免重复询问已给信息）：

| 收集类别 | 需收集的目标项 | 默认值 / 参考示例 | 备注与约束 |
|---|---|---|---|
| **模型与权重** | 机型（产品形态）、模型全称、量化格式、权重路径 | `<机型> / <模型全称> / <量化格式>` | 模型须用全称并带量化格式（用于路径归档）；先只读核验远端权重完整性与最小合法 `TP_min` |
| **环境与镜像** | 远端 SSH、推理框架镜像及版本号、AISBench 镜像与工具、官方文档 URL | `vLLM-Ascend <版本>`、`aisbench_auto_tools_prefix` | 同步只读检查根分区/工作盘剩余空间、NPU 健康状态、`/etc/hixlep` 通信文件，并核验 AISBench 镜像内置 `stable_stage.py` 及封装脚本透传情况 |
| **工作路径** | 远端工作根目录 `<remote_root>` | `/home/<机型>/<版本>/<模型全称_量化格式>/`（或数据盘同等三层路径） | 若落盘独立数据盘（如 `/data/...`），须保持相同 `<机型>/<版本>/<模型全称_量化格式>/` 三层结构，严格遵循 §2 排布规则 |
| **序列定制** | 输入/输出长度、Prefix Cache 命中率、数据集、压测请求数 | 参考 `3.5K/16K/32K/64K/128K/256K` (`out=1K`)、`GSM8K`、**请求数必须为并发数的 4 倍（`Total Requests = C×4`）** | 请求数 `= C×4` 为硬约束；纯 D 使用 **100% 共享前缀**确保实测 HBM Hit `≥ 99.5%–100%` |
| **SLO 约束** | SLO 指标、目标值 `T`、判定容差 `[T-Δ, T+Δ]` | 纯 P **仅卡 `TTFT avg`**；纯 D **仅卡 `TPOT avg < 25ms`（`±0.5ms`，不卡 `TTFT`）**；端到端联合卡 `TTFT avg + TPOT avg < 25ms` | `TPOT` 统一只卡 **`25ms` 单档** |
| **压测调参策略** | 纯 P 的 `RR` 调节口径；纯 D 的 TP 切分与并发摸高；端到端配比与并发来源 | 纯 P 调请求频率 `RR`（`total`）；纯 D 从 `TP_min` 起步二分摸高并发并按显存瓶颈切 TP 翻倍（`stable_stage`）；端到端按 `N_P×QPS_P ≈ N_D×QPS_D` 配比并二分摸高并发（`total`） | 单机总卡数硬上限 **`≤ 8` 卡**；明确历史可复用 Excel 与需重测项 |
| **测试范围与拓扑** | 需覆盖的测试阶段、部署形态（PD 分离 / PD 混部）、单机最大卡数、待测并行/特性清单 | 单机最大 **8 卡**；按阶段 0 → 1 → 2 → 3 推进 | 存疑卡数或配比用 `*` 标注，开跑前对齐 |

收集齐必要信息并完成只读环境检查后，先对用户给出的测试用例做**去重与正交性检视**：
1. **去重检视**：识别并剔除无意义重复项（如 `PC=0%` 短序列重复测开/关 PrefixCache、单卡测跨卡特性、已实锤的镜像/算子硬报错重复立项等）；
2. **正交与耦合检视**：用例尽量正交（单变量对照）；若存在多特性/并行/配置间可能耦合或互斥的部分（如 `quantized_all_reduce_config` 与 `enable_flashcomm1` 互斥、MooncakeConnectorV2 限制 P/D 非对称 TP 等），主动列出并与用户讨论拆分或取舍。

讨论对齐后再输出**《测试方案确认表》**（① 基础环境、历史复用边界与路径约定；② 待测序列、显存监控与 SLO 清单；③ 按 §3.2 展开的分阶段执行矩阵）。

> **门禁原则**：必须待用户明确确认《测试方案确认表》后，再启动正式部署与压测。

---

## 2. 文件路径排布规则（树状图规范）
> **三层根目录与命名约定**：
> 1. 远端工作根目录 `<remote_root>` 按 **`<数据盘或/home>/<机型>/<版本>/<模型全称_量化格式>/`** 三层组织（模型采用全称且附带量化类型）。
> 2. 所有压测日志与 Profiling 子目录统一命名为 `<in>_<out>_PC<ratio>_cc<N>[_rr<RR>]`（例如纯 D / 端到端：`128K_1K_PC1.0_cc16`、`128K_1K_PC0.9_cc16`；纯 P：`64K_1_PC0.5_cc32_rr1.2`）。不同测试 Unit 内部目录结构严格一致。
> 3. **部署形态对照**：同时约定 **PD 分离** 与 **PD 混部** 两套脚本、日志与 Profiling 目录结构（多实例按 `prefill0/prefill1`、`decode0/decode1` 或多机 `node0/node1` 区分）。

```text
远端工作根目录 <remote_root>/                           # 例: /data/l00956161/950DT/v0.34.0rc1/<模型全称_量化格式>/
├── <模型全称_量化格式>_性能评测汇总.xlsx               # 新生成的干净汇总 Excel（含 §5 所述 3 个 Sheet）
├── shared/                                            # 跨单元共享资源
│   ├── aisbench_auto_tools_prefix/                    # AISBench 压测工具包
│   ├── mem_monitor.py                                 # 1s 轻量显存与 KV 利用率采集脚本（Prometheus + npu-smi）
│   └── hccl_rootinfo.json                             # 本地通信拓扑/公共配置（按需）
└── <unit_id>/                                         # 单个测试单元（如 S1-P1 / S2-D1 / S3-PD1）
    ├── scripts/                                       # 本单元全套可执行脚本
    │   ├── [PD分离] start_prefill.sh / start_decode.sh / start_proxy.sh
    │   ├── [PD混部] start_server.sh
    │   └── run_bench.sh                               # 压测启动脚本（内置显存监控）
    ├── service_logs/                                  # 推理服务与代理运行日志
    │   ├── [PD分离] prefill*.log / decode*.log / proxy.log
    │   └── [PD混部] server.log
    ├── aisbench_logs/                                 # 按序列、并发与频率分文件的压测终端日志与显存采样日志
    │   ├── <in>_<out>_PC<ratio>_cc<N>[_rr<RR>].log
    │   ├── <in>_<out>_PC<ratio>_cc<N>[_rr<RR>]_mem.json
    │   └── ...
    └── profiling/                                     # 仅存最终命中配置的精简 Profiling（严禁与性能压测混采）
        └── <in>_<out>_PC<ratio>_cc<N>[_rr<RR>]/
            ├── [PD分离] prefill/rank<X>/               # 负载均衡仅存 rank0；负载不均存所有 rank
            │   ├── kernel_details.csv
            │   └── trace_view.json
            ├── [PD分离] decode/rank<X>/                # 负载均衡仅存 rank0；负载不均存所有 rank
            │   ├── kernel_details.csv
            │   └── trace_view.json
            └── [PD混部] server/rank<X>/                # 负载均衡仅存 rank0；负载不均存所有 rank
                ├── kernel_details.csv
                └── trace_view.json
```

---

## 3. 通用分阶段测试设计与并发摸高策略（单机最大 8 卡）

```mermaid
flowchart LR
    S0["阶段 0: 兼容性摸底\n(失败仅记日志, 不阻塞后续)"] --> S1["阶段 1: 纯 P 选优与消融\n(开PrefixCache按正常PC, 仅卡TTFT, 记total)"]
    S1 --> S2["阶段 2: 纯 D 选优与消融\n(PC=100%, 仅卡TPOT<25ms, TP切分≤8卡, 记stable_stage)"]
    S2 --> S3["阶段 3: 端到端集成验证\n(PD分离按N_P×QPS_P≈N_D×QPS_D动态配比≤8卡, 记total)"]
```

> **阶段说明**：阶段 0 快速验证兼容性与已知风险点（失败仅记 Sheet 2，不阻塞后续）；阶段 3 的 **PD 分离分别复用阶段 1（纯 P）与阶段 2（纯 D）各自胜出的最优策略（选优标准：满足 SLO 下输出吞吐最大，P 侧对应等效 QPS / 吞吐最大）**，并按单机 `≤ 8` 卡硬约束动态匹配 P/D 实例配比。

### 3.1 分形态测试方法与 SLO 摸高策略（所有单元统一采用）
- **通用执行口径**：
  - 全流程基于 SLO 摸高；**AISBench 压测请求数必须为并发数的 4 倍（`Total Requests = C × 4`）**；**`RR=0` 表示不限速**；日志、显存采样与 Profiling 按 §2 归档。
  - **AISBench 稳态汇总口径**：`stable_stage`（镜像内置 `summarizers/perf/stable_stage.py`）**仅在纯 D 测试时启用**（在线 `--summarizer stable_stage --mode perf`，离线重算 `--mode perf_viz --reuse <ts> --summarizer stable_stage`）；**纯 P、PD 分离、PD 混部均不测 `stable_stage`**（直接使用 `default_perf`，只记 `Stage = total`，严禁向汇总表写入纯 P 或端到端的 `stable_stage` 行）。
  - **生效核验与兜底**：§1 先核验镜像支持 `stable_stage.py` 且外层封装未覆写；纯 D 压测后确认输出 `Stage = stable_stage`，若不支持或样本不足则显式回退 `default_perf` 并如实记 `Stage = total` 且在汇报中说明。
  - **显存与 KV 利用率轻量采集规范（服务于纯 D 显存瓶颈判定）**：每次压测前启动 1s 周期后台轮询脚本（零性能侵入），同时采集：① Prometheus `/metrics` 中的 `vllm:kv_cache_usage_perc`（计算稳态/全程 `Avg(%)` 与 `Peak(%)`）、`vllm:num_requests_waiting`（峰值）及 `vllm:num_preemptions_total`（压测前后差值 Δ）；② `npu-smi info` 的 `HBM_Peak(MB / %)`。结果写入 Sheet 1 新增 4 列。

| 测试形态 | 部署组网 | 序列、缓存与稳态口径 | 调节变量 | 核心 SLO 约束 | 后续单元 / 配比策略 | Profiling 采集 |
|---|---|---|---|---|---|---|
| **纯 P** | `1P1D`（总卡 `≤8`） | `output = 1`；**统一开 `--enable-prefix-caching` 按正常 `PC` 比例**；**不测 `stable_stage`（仅记 `total`）**；请求数 `= C×4` | 请求频率 `RR`（先 `RR=0` 测 `QPS_base`，再二分调 `RR`；若未打满先升 `C`） | **仅卡 `TTFT avg`**（收敛至目标 `~80%–100%`） | 各单元独立两步调频；`PC=0%` 须防脏缓存 | 命中后按 §4.2 单独复跑采 `5s` 并校验非空 |
| **纯 D** | `1P1D`（总卡 `≤8`） | **`PC = 100%` 共享前缀（HBM Hit `≥99.5%–100%`）**，真实输出长度；**测 `stable_stage`**；请求数 `= 4×C`；记录 **MTP 采信率**与**显存利用率** | 从模型最小合法 `TP_min` 起步，**二分法摸高并发**；存在显存瓶颈且 **`TP < 4`（保证 `1P1D ≤ 8 卡`）** 则切 TP 翻倍，最终回溯校验吞吐是否达切分前 `2×` | **仅卡 `TPOT avg < 25ms`（`±0.5ms`，不卡 `TTFT`）** | 见下方纯 D 流程图（自动寻优 TP 与并发） | 锁定最终 TP/并发后不重启保留预热态，按 §4.2 采 `5s` |
| **端到端** | `PD分离 / PD混部`（总卡 `≤8`） | 真实输入/输出序列与正常 `PC`；**不测 `stable_stage`（仅记 `total`）**；请求数 `= 4×C` | 并发 `C`（`RR=0` 不限速，二分法摸高） | 联合 SLO（`TTFT avg` + **`TPOT avg < 25ms`**） | PD 分离选用 P/D 最优策略，在 **`总卡数 ≤ 8`** 内按各序列实测动态配比，使 **`N_P×QPS_P ≈ N_D×QPS_D`** | 命中后按 §4.2 单独复跑采 `5s` 并校验非空 |

#### (1) 纯 P 测试：`1P1D` + `output=1`，开 PrefixCache 按正常 PC + 不测 `stable_stage` + 两步调频仅卡 `TTFT`
- **前提与参考 SLO 档位（可按需定制）**：强制 `output=1`、**不测 `stable_stage`（仅记 `Stage = total`）**、**`Total Requests = C×4`**；**统一开启 `--enable-prefix-caching` 且各序列 `PC` 比例与正常端到端一致**（`3.5K/16K/32K = 0%`、`64K = 50%`、`128K/256K = 90%`），不再对 `64K/128K/256K` 测 `PC=0%` 冗余项，也不再对 `PC=0%` 短序列重复测关缓存对照；缓存保留/三级池化专项（如 `prefix-cache-retention` / `MemCache`）仅测 `64K/128K/256K` 高复用三档。
- **防失真护栏（针对历史 Excel 暴露的 3 类缺陷）**：
  1. **`PC=0%` 严防脏缓存**：`3.5K/16K/32K` 开启 `--enable-prefix-caching` 时，须确保各请求/多轮二分间前缀唯一（如注入唯一请求 ID 前缀或核查实测 `HBM Hit Rate < 2%`），避免历史遗留的 10%–22% 脏缓存拉低真实 `TTFT`。
  2. **满载打满校验（防 `cc` 过小导致未摸到天花板）**：若 `RR=0` 满压时 `TTFT avg` 低于目标 `80%`（例如历史 `64K@90% cc=16`、`128K@90% cc=8` 仅占目标 45%–51%），**严禁直接结束**——须先逐级翻倍放大压测并发 `C`（如 `8→16→32→64`）直到 `TTFT avg ≥ 80%` 目标或达到引擎安全并发上限，确认真正压满 P 节点后再锁定或进入限频二分。
  3. **防 KV 驱逐锁死二分上界**：若 `RR=0` 满压因并发过高触发 KV Cache 驱逐（实测 `HBM Hit` 显著低于目标 `PC`）导致 `QPS_base` 异常塌缩，以致限频降回正常命中率后 `TTFT avg` 远低于 `80%` 目标，允许以当前达标 `RR` 为下界**向上倍增探测新的无驱逐上界**，直至 `TTFT avg` 真正收敛至目标 `~80%–100%`。

| 场景类型 | 输入长度档位（实测强制 `output=1`） | `<400B` 模型 `TTFT avg` 参考 | `>400B` 模型 `TTFT avg` 参考 | 初始压满并发参考 (`RR=0`) |
|---|---|---|---|---|
| **无复用档 (`PC=0%`)** | `3.5K/4K` / `16K` / `32K` | `<1s` / `<2s` / `<4s` | `<1s` / `<4s` / `<6s` | `cc64~128` / `cc32~64` / `cc32~48` |
| **高复用档 (`PC=50%/90%`)** | `64K (50%)` / `128K (90%)` / `256K (90%)` | `<6s` / `<7s` / `<15s` | `<6s` / `<10s` / `<20s` | `cc32` / `cc16~32` / `cc8~16`（未打满则倍增） |

- **执行步骤**：
  1. **Step A 基线满压测 `QPS_base`（记 `total`，不测稳态）**：设 `RR=0` 配高并发（请求数 `= C×4`）压满 P，测 `QPS_base` 与满压 `TTFT avg`；若满压 `TTFT avg < 80%` 目标且尚未触及引擎并发上限，先翻倍增大并发 `C` 复测确认已真正打满 P，确认打满仍 `<80%` 时再锁定当前上限进入步骤 4。
  2. **Step B 初始化限频区间**：建立 `(0, QPS_base]`，初始 `RR` 取 `QPS_base` **向下保留 1 位小数**（如 `2.413 → 2.4`），保持高并发且 `Total Requests = C×4` 执行压测并记录 `TTFT avg`（`Stage = total`）。
  3. **二分调频与止损**：`TTFT avg` 达标且落入目标 `~80%–100%` 即锁定；超标则更新上界二分下调 `RR`（严禁截断为 `0`）；低于 `80%` 则更新下界二分回调 `RR`（若命中点贴近原 `QPS_base` 且因驱逐导致原 `QPS_base` 偏低，则向上倍增探测新上界）；收敛至最小步长（`0.05–0.1` 或相对步长 `≤ 3%`）取最大达标 `RR` 锁定；若最低有效 `RR` 或单请求仍超 SLO 则标 **`放弃`** 入 Sheet 3。
  4. **Profiling 采集**：锁定命中 `RR` 后按 §4.2 单独复跑，满足 `>30%` 请求且 `vllm:num_requests_running >= 1` 后采 `5s` 并校验非空归档。

```mermaid
flowchart TD
    P0["配置 1P1D, output=1, 开 PrefixCache\n(按正常 PC 比例, 不测 stable_stage, req=C×4)"] --> P1["Step A: 设 RR=0 + 高并发压满 P (记 total)\n测基线 QPS_base 与满压 TTFT avg"]
    P1 --> P1C{"满压 TTFT avg 是否\n低于目标 80%?"}
    P1C -- "是" --> P1M{"并发 C 是否已打满 P\n或触及引擎并发上限?"}
    P1M -- "否 (未打满)" --> P1U["倍增压测并发 C"] --> P1
    P1M -- "是 (确认打满)" --> P6
    P1C -- "否 (进入限频)" --> P2["Step B: 初始化 (0, QPS_base]\n初始 RR 向下保留 1 位小数"]
    P2 --> P2R["保持高并发压测 (Stage=total, req=C×4)\n核验 PC 命中率与实测 TTFT avg"]
    P2R --> P3{"TTFT avg 是否达标且\n落入目标 ~80%-100%?"}
    P3 -- "超标" --> P4{"已降至最低有效 RR\n或单请求仍超 SLO?"}
    P4 -- "是" --> P_AB["标记: 放弃 (入 Sheet 3)"]
    P4 -- "否" --> P4B["更新上界 RR_high, 二分下调 RR\n(严禁设 0)"] --> P2R
    P3 -- "低于 80% 目标" --> P5{"区间已收敛至\n最小步长 (≤3%)?"}
    P5 -- "是 (且未因驱逐低估上界)" --> P6
    P5 -- "否 / 上界因驱逐偏低" --> P5B["更新下界 RR_low, 二分回调或\n倍增上探无驱逐上界"] --> P2R
    P3 -- "落入目标区间" --> P6["锁定命中 RR, 按 §4.2 单独复跑\n活跃态采 5s 并按均衡度非空归档"]
```

#### (2) 纯 D 测试：稳态、`100%` 共享前缀、请求数 `= 4×并发`、仅卡 `TPOT < 25ms`（不卡 `TTFT`）+ TP 切分（单机 `≤ 8` 卡）
- **执行口径**：
  - 从模型最小合法 **`TP = TP_min`** 起步（通用默认 `TP_min = 1`；若模型权重或架构约束最小 `TP`，如 `Qwen3.8-Flash-Next-w4a8-mxfp` 受 175G 权重与 `num_kv_heads=2` 限制，则 `TP_min = 2`）；
  - 启用 **`stable_stage`**、**`PC = 100%` 共享前缀构造**（确保实测 HBM Hit Rate **`≥ 99.5%–100%`**，避免非共享问题文本把 P 侧引入瓶颈）、**请求数 `= 4×并发`**、`RR=0`；
  - **仅卡 `TPOT avg < 25ms`（容差 `±0.5ms`，即命中区间 `[24.5, 25.5]ms`），不卡 `TTFT`**；全程记录 **MTP 采信率**与**显存/KV Cache 利用率**。
- **「存在显存瓶颈」的量化判据**（满足任一条即判定为存在显存瓶颈）：
  1. 并发触及 vLLM 启动日志核算的 KV/Mamba 块池上界 `C_cap`（或 `max_num_seqs` 显存安全上限），此时实测 `TPOT avg < 24.5ms`（算力尚未触及 25ms 红线）；
  2. 压测期间 Prometheus `/metrics` 观测到 **`vllm:kv_cache_usage_perc` 峰值 `≥ 90%–95%`**，或 **`vllm:num_preemptions_total` 增量 `> 0`**（触发显存抢占/重算导致吞吐断崖），或并发继续增加时 **`vllm:num_requests_waiting` 持续 `> 0`** 且 `TPOT` 仍有余量。
- **核心流程（单机最大 8 卡硬上限适配）**：
  1. **二分法摸高并发**：在当前 `TP` 下采用二分法调整并发 `C`（请求数 `= 4×C`，`Stage = stable_stage`）直至达到 `TPOT avg ≈ 25ms (±0.5ms)` 或触及显存瓶颈上限。
  2. **显存瓶颈判断与切 TP（单机 `≤ 8` 卡约束）**：若存在显存瓶颈且 **`TP < 4`**（确保翻倍后 `TP_new ≤ 4`，在单机 `1P1D` 组网下总卡数 `P卡数 + D卡数 ≤ 8`；例如 `TP=1→2→4` 或 `TP=2→4`），则切 TP 翻倍并重新二分摸高并发；若无显存瓶颈或已达 **`TP = 4`**（8 卡上限），进入吞吐收益回溯判断。
  3. **吞吐收益回溯**：若 `TP == TP_min` 直接结束；若 `TP > TP_min`，校验**满足 SLO 下的总输出吞吐是否达到切分前 TP 的 `2` 倍（单卡输出吞吐不下降）**——达到则结束保留当前 `TP`，未达到则回退至切分前 `TP` 并继续回溯判断，直至达标或回退至 `TP == TP_min`。
  4. **结束与 Profiling**：记录最终 `TP` 及命中并发；**不重启服务以保留 Prefix Cache 预热态**，按 §4.2 活跃态采集 `5s` Profiling 并按负载均衡度归档。

```mermaid
flowchart TD
    D0(["TP = TP_min\n(默认 1; 权重/头数受限如 Qwen3.8 为 2)"]) --> D1["二分法摸高并发 C\n(PC=100%共享前缀, stable_stage, req=4×C, 不卡TTFT)\n同步采集 KV/HBM 利用率与抢占数"]
    D1 --> D2{"达到 TPOT<25ms(±0.5ms)\n或触及显存瓶颈上界?"}
    D2 -- "否 (仍有搜索区间)" --> D1
    D2 -- "是" --> D3{"是否存在显存瓶颈?\n(KV Peak≥90% / Preemptions>0 /\n触及C_cap且TPOT<24.5ms)"}
    D3 -- "是" --> D4{"TP < 4 ?\n(单机 1P1D 总卡数 ≤ 8 硬上限)"}
    D4 -- "是" --> D5["切 TP 翻倍 (1→2→4 或 2→4)\n(对称P/D或验证合法非对称)"] --> D1
    D4 -- "否 (已达 TP=4 上限)" --> D6{"TP == TP_min ?"}
    D3 -- "否" --> D6
    D6 -- "是" --> D9["结束：记录最终 TP 及命中并发\n保留预热态按 §4.2 采 5s Profiling"]
    D6 -- "否" --> D7{"总输出吞吐 ≥ 切分前 TP 的 2 倍?"}
    D7 -- "是" --> D9
    D7 -- "否" --> D8["TP 数量回退至切分前"] --> D6
```

#### (3) 端到端测试（PD 分离动态 QPS 配比 / PD 混部）
- **前提与 PD 配比选优口径（单机最大 8 卡）**：
  - **PD 分离选优规则**：分别复用阶段 1（纯 P）与阶段 2（纯 D）各自胜出的最优并行与特性包，**选优标准为满足 SLO 前提下输出吞吐最大**（P 侧对应等效 QPS / 吞吐最大）。
  - **PD 分离 QPS 配比原则（单机 `≤ 8` 卡动态匹配）**：取消 `< 4` 卡软约束，以 **单机总卡数 `N_P × Cards_P + N_D × Cards_D ≤ 8`** 为硬上限（并遵守框架对 P/D 对称 TP 的要求）。对**每个序列长度**，依据阶段 1/2 实测单实例 `QPS_P` 与 `QPS_D`，选取使 **`N_P × QPS_P ≈ N_D × QPS_D`**（即失配度 `|N_P×QPS_P - N_D×QPS_D| / max(N_P×QPS_P, N_D×QPS_D)` 最小）的合法整数配比 `(N_P, N_D)`（如 `1P1D / 1P2D / 2P1D / 3P1D / 1P3D / 2P2D / 2P(EP2)+1D(EP4)` 等）。
  - **执行口径**：按各序列真实输入/输出长度与正常 `PC` 命中率、固定 `RR=0`、**`Total Requests = C×4`**、**不测 `stable_stage`（仅记 `Stage = total`）**，联合校验 **`TTFT avg` + `TPOT avg < 25ms (±0.5ms)`**。**PD 混部**无 P/D 拆分，按 §2 `[PD混部]` 落盘，Excel 中 `P卡数` / `D卡数` 填 `-`。
- **独立执行步骤**：
  1. **配比核算与服务就绪**：根据阶段 1/2 实测 `QPS_P / QPS_D` 计算当前序列的最优 `mPnD` 配比（`总卡数 ≤ 8`），拉起拓扑并核算 KV Cache Token 上限与安全并发上界。
  2. **确定初始并发**：首轮从 `C=1`（或经验安全值）起步；常规对照单元按同序列继承 `C_base` 双向二分摸高；指定固定同并发对照则沿用上游并发（上游 `放弃` 则联动 `放弃`）。
  3. **联合 SLO 并发收敛**：执行压测（`Stage = total`，`req = C×4`，同步采显存利用率）并联合校验 `TTFT avg` 与 `TPOT avg < 25ms`——达标且触及窗口即锁定 `C_max`；仍有余量则增大并发直至触及 KV 上界 / `max_num_seqs` / 平台期；任一 SLO 超标时，若 `C=1` 不达标标 **`放弃`**（入 Sheet 3），否则二分收敛至相邻整数 `C` 锁定。
  4. **Profiling 采集**：命中锁定后按 §4.2 单独复跑，过 `30%` 且活跃执行时采 `5s` Profiling 并按均衡度归档。

```mermaid
flowchart TD
    E0["由阶段1/2实测 QPS_P 与 QPS_D 计算最优配比\n使 N_P×QPS_P ≈ N_D×QPS_D 且 总卡数 ≤ 8\n(不测 stable_stage 记 total, req=C×4)"] --> E1{"确定并发执行方式"}
    E1 -- "首轮基准/新配比单元" --> E2["设 RR=0, 初始并发 C=1 (或经验安全步进)"]
    E1 -- "后续对照/混部单元" --> E3["设 RR=0, 按同序列以基准 C_base 起步"]
    E1 -- "指定固定同并发复测" --> E4{"上游 Case 是否放弃?"}
    E4 -- "是" --> E_AB1["联动标记: 放弃"]
    E4 -- "否" --> E5["按上游并发执行压测 (Stage=total, req=C×4)"] --> E_PR["按 §4.2 单独复跑\n活跃态采 5s 并按均衡度归档"]
    E2 --> E6["执行端到端压测 (Stage=total, req=C×4)\n记录 TTFT / TPOT / 输出吞吐 / 显存利用率"]
    E3 --> E6
    E6 --> E7{"联合校验 TTFT avg 与 TPOT avg < 25ms"}
    E7 -- "达标且触及目标窗口" --> E_LOCK["锁定最大达标并发 C_max"] --> E_PR
    E7 -- "全部达标且仍有余量" --> E8{"触及 KV 上界 /\nmax_num_seqs / 平台期?"}
    E8 -- "是" --> E_LOCK
    E8 -- "否" --> E9["增大并发 C 探测上界"] --> E6
    E7 -- "任一 SLO 超标" --> E10{"当前并发 C=1\n仍不达标?"}
    E10 -- "是" --> E_AB2["标记: 放弃 (入 Sheet 3)"]
    E10 -- "否" --> E11{"达标 C 与超标 C+1\n是否相邻整数?"}
    E11 -- "否" --> E12["减小 / 二分并发 C"] --> E6
    E11 -- "是" --> E_LOCK
```

### 3.2 测试单元设计表标准模板（输出《测试方案确认表》时直接套用）

#### 模板 A：单侧选优与特性消融（适用于纯 P / 纯 D 阶段）
> 表前须统一声明前提：`产品形态`、`部署形态`、`组网 (默认 1P1D, 总卡数 ≤ 8)`、`卡数 (P/D 分配)`，以及专项口径（**请求数均 `= C×4`**；**纯 P：`output=1`、开 PrefixCache 按正常 PC 比例、不测 `stable_stage` 记 `total`、调 `RR` 仅卡 `TTFT`**；**纯 D：`PC=100%` 共享前缀、测 `stable_stage`、`RR=0` 二分并发仅卡 `TPOT < 25ms`（不卡 `TTFT`）+ 显存瓶颈触发 `TP` 翻倍至最高 `TP=4` 与 `2×` 吞吐回溯**）。

| 单元 ID | 并行策略 | 测试大类 | 特性开关与核心启动参数 | 卡数 (P+D) | 序列 / PC 要求 | 摸高/调参策略 | 测试目的 |
|---|---|---|---|---:|---|---|---|
| `<ID-1>` | `<候选并行策略 1>` | `<阶段-并行基准>` | `<基础配置 / 关键参数>` | `<N (Np+Nd)>` | `<按确认表>` | `纯P: 测QPS+二分RR / 纯D: TP_min起步二分摸高` | `<基准验证>` |
| `<ID-2>` | `<候选并行策略 2>` | `<阶段-并行消融>` | `<基础配置 / 关键参数>` | `<N (Np+Nd)>` | `<按确认表>` | `纯P: 测QPS+二分RR / 纯D: 显存瓶颈触发TP切分或DP对照` | `<策略对比选优>` |
| `<ID-3>` | `<复用胜出最优并行>` | `<阶段-特性消融/叠加>` | `<基础配置 +/- 单一特性开关与参数>` | `<N (Np+Nd)>` | `<按确认表>` | `纯P: 测QPS+二分RR / 纯D: 继承C_base双向摸高` | `<单变量收益验证>` |

#### 模板 B：端到端部署与跨形态对照（适用于 PD 分离动态配比 / PD 混部）
> PD 分离配比硬上限 **`总卡数 ≤ 8`**，按各序列实测 `QPS_P / QPS_D` 使 **`N_P × QPS_P ≈ N_D × QPS_D`**；待阶段 1/2 实测后动态定型的配比以 `*` 标出。

| 单元 ID | 部署形态 | 组网 | 并行策略 | 测试大类 | 特性开关 | 卡数 | P卡数 | D卡数 | 序列 / PC 要求 | 并发策略 | 测试目的 |
|---|---|---|---|---|---|---:|---:|---:|---|---|---|
| `<ID-1>` | `PD分离` | `<动态 mPnD*>` | `<P/D 各自最优并行>` | `PD分离-QPS配比` | `<P/D 各自最优特性包>` | `<≤8*>` | `<Np*>` | `<Nd*>` | `<按确认表>` | `从头二分摸高 (total, req=C×4)` | `<QPS匹配最优配比验证>` |
| `<ID-2>` | `PD混部` | `<单机混部>` | `<并行策略>` | `PD混部-基准` | `<配置说明>` | `<≤8>` | `-` | `-` | `<按确认表>` | `从头二分摸高 (total, req=C×4)` | `<混部 vs QPS匹配分离对比>` |

---

## 4. 执行、Profiling、显存监控与异常处理原则
1. **硬约束、正交与去重规范**：
   - 全程**严禁开启 `enable_static_kernel=true` 与 `enable_super_kernel=true`**；脚本禁止 `set -u`（统一 `set -eo pipefail`）；每轮单元切换前彻底重建容器释放 HBM 并清理 `torch_compile_cache`，长耗时压测放远端后台 `nohup` 运行。
   - **正交与耦合审查**：用例设计尽量正交（单变量对照）；开跑前主动指出互斥/耦合项并与用户对齐。
   - **去重原则**：① `PC=0%` 序列不重复测开/关 PrefixCache 对照；② 跨卡/EP 特性不在单卡重复立项；③ 同镜像已证实硬报错项直接继承 Sheet 2 结论跳过（宿主机驱动依赖项如 MemCache 在换新机时可按需重验）；④ 小 Chunked Prefill 等调优仅针对实测出现 TPOT 抖动/超标的序列条件触发。
2. **Profiling 活跃采集、非空核验与按均衡度留存规范（与性能压测严格隔离）**：
   - 性能压测期间**严禁开启 Profiling**；采集前先检查磁盘剩余空间，避免写满根分区。
   - 每轮 Case / 单元纯性能测试完成后，按相同命中配置单独复跑一次（纯 D 不重启以保留预热态）：**必须同时确认「已处理请求数 > 30%」且目标端口 Prometheus `/metrics` 中 `vllm:num_requests_running >= 1`** 后再触发 `/start_profile`，统一采集 `5s`；若低频/高命中场景总时长不足，适当放大复跑请求数确保窗口充足。
   - **非空校验与按负载均衡度留存**：
     - **负载均衡时**：每个角色仅抽取保留 **`rank0`** 的 `kernel_details.csv` 与 `trace_view.json`（归档至 `profiling/<case>/<角色>/rank0/`），删除其余 rank；
     - **负载不均时**（如 EP/DP 负载倾斜或各 rank 耗时差异明显）：**保留所有 rank** 的 `kernel_details.csv` 与 `trace_view.json`（归档至 `profiling/<case>/<角色>/rank<X>/`）；
     - 归档前须校验主角色 `kernel_details.csv` 非空（有效算子行数 `≥ 20` 且总耗时 `> 0`）且 `trace_view.json` 非空，严禁采空（失败自动重采 1 次）；确认归档完整后，**立即删除原始 `PROF_*` 中间大文件**。
3. **服务拉起失败快速跳过（严禁长时间排障）**：若某一测试单元在拉起服务时出现异常，**不要尝试排查或修复**，立即保留原始报错日志写入 Sheet 2（报错排查表）并**直接跳过该单元**，继续执行后续无依赖单元；压测过程中的异常同样保留原始报错日志入表。

---

## 5. Excel 汇总表、历史数据复用与交付规范
> **交付与复用规范**：
> 1. **必须生成一份全新的干净汇总 Excel**（置于 `<remote_root>/` 根目录，含 3 个 Sheet），严禁直接污染覆盖旧表。
> 2. **历史数据复用与清洗规则**：可从预清洗后的历史基线 Excel 继承有效数据（在 `配置文件` 列保留 `[历史复用]` 标注），**彻底删除全部无效历史数据**（包括：全部纯 P `stable_stage` 行、纯 P 长文 `PC=0%` 旧口径行、端到端 `stable_stage` 行、已废弃的 `TPOT<50ms` 档行、`Failed Requests > 0` 崩溃行及早期截断探针）；当新环境对某历史参考点完成复测后，**用新实测结果替换旧参考行**。
> 3. **Sheet 1** 将下表 ①–④ 组字段**按序平铺为单行完整表头**（共 **106 列**，全量采集 AISBench 终端指标 + 4 列显存监控指标 + 4 列远端绝对路径；若新版 AISBench 新增终端列一并追加保留；纯 P 与端到端只记 `total` 行，纯 D 记 `stable_stage` 行）；**Sheet 2 / Sheet 3** 严格按下方表头输出。

| Sheet | 字段分组 | 包含列（表头按序平铺展开） |
|---|---|---|
| **Sheet 1：性能结果表** | ① 环境与任务元数据（13 列） | `产品形态` \| `模型` \| `卡数` \| `P卡数` \| `D卡数` \| `组网` \| `并行策略` \| `测试大类` \| `特性开关` \| `序列长度` \| `目标PC命中率` \| `请求频率(RR)` \| `Stage(total/stable_stage)` |
| **Sheet 1：性能结果表** | ② `Performance Parameters`（64 列） | 以下 8 项每项按 `<指标>_{Avg, Min, Max, Median, P75, P90, P99, N}` 展开：`E2EL(ms)`、`TTFT(ms)`、`TPOT(ms)`、`ITL(ms)`、`InputTokens`、`OutputTokens`、`OutputTokenThroughput(token/s)`、`PrefillTokenThroughput(token/s)` |
| **Sheet 1：性能结果表** | ③ `Common Metric`（12 列） | `Benchmark Duration(ms)` \| `Total Requests` \| `Failed Requests` \| `Success Requests` \| `Concurrency` \| `Max Concurrency` \| `Request Throughput(req/s)` \| `Total Input Tokens` \| `Total Generated Tokens` \| `Input Token Throughput(token/s)` \| `Output Token Throughput(token/s)` \| `Total Token Throughput(token/s)` |
| **Sheet 1：性能结果表** | ④ 缓存、显存监控、派生指标与索引（17 列） | `HBM Hit Rate(%)` \| `HBM(hit/query)` \| `External Hit Rate(%)` \| `External(hit/query)` \| `KV Cache利用率_Avg(%)` \| `KV Cache利用率_Peak(%)` \| `抢占次数(Preemptions)` \| `HBM峰值占用(MB/%)` \| `平均单卡输出吞吐(tps)` \| `平均单卡总吞吐(tps)` \| `QPM` \| `MTP采信率(平均接收长度)` \| `配置文件` \| `执行脚本路径` \| `vLLM-Ascend日志路径` \| `AISBench日志路径` \| `Profiling落盘路径` |
| **Sheet 2：报错排查表** | 全量字段（13 列） | `产品形态` \| `模型` \| `组网` \| `并行策略` \| `测试大类` \| `特性开关` \| `卡数` \| `P卡数` \| `D卡数` \| `序列长度` \| `原始报错日志` \| `配置文件` \| `原始报错日志路径` |
| **Sheet 3：摸高与复用汇总表** | 全量字段（10 列） | `case 编号` \| `部署形态` \| `并行策略` \| `SLO 约束` \| `基线QPS / 起始并发` \| `命中RR / 命中并发` \| `实测关键指标(TTFT/TPOT/MTP采信率)` \| `KV估算BS上限` \| `Profiling(是/否)` \| `状态(完成/放弃)` |

> **填表辅助说明**：
> - Sheet 1 末尾 4 列路径字段均填写**完整远端绝对路径**（未采 Profiling 填 `-`），复用自历史节点的数据须在路径前标注 `[28.1历史]`。
> - Sheet 3 的 `case 编号` 按 `<unit_id>_<序列>_<SLO档位>` 构成；不适用 `KV估算BS上限` 的场景（如纯 P）填 `-`；若纯 D 因触及显存上界并受限于 8 卡最大 `TP=4` 而锁定 `C_max`，状态填 `完成` 并在指标中注明触顶原因与 `TP` 回溯结论。

全部完成后，输出各阶段横向对比结论、纯 D `TP` 切分与吞吐回溯决策表、阶段 3 各序列 QPS 配比表、关键 Profiling 瓶颈摘要、跳过单元报错清单与后续摸高建议。

---

## 6. 附录：AISBench 与 `aisbench_auto_tools_prefix` 使用指南

### 6.1 怎么用
1. **主力压测（`aisbench_auto_tools_prefix`）**：进入 AISBench 容器的 `<remote_root>/shared/aisbench_auto_tools_prefix/`，首次先只读核验 `config.py` 与入口脚本 `--help`（严禁盲猜参数），改好配置后启动。工具会自动用权重 Tokenizer 合成定长/指定 `PC` 数据集、`PC>0%` 先发一轮 `output=1` 预热、再调底层 `ais_bench` 压测并拉 `/metrics` 计算 `Prefix cache hit summary`。
2. **纯 D 离线重算稳态（仅封装脚本写死 `default_perf` 时补跑）**：不重打推理服务，直接复用历史明细重算 `stable_stage`：
   ```bash
   ais_bench --models <model_cfg> --datasets <dataset> --mode perf_viz --reuse <timestamp> --summarizer stable_stage --work-dir <outputs_dir>
   ```
   > 纯 P 与端到端按 §3.1 统一使用 `default_perf`（只记 `total`），无需重算 `stable_stage`。

### 6.2 关键注意事项（挂载与运行防坑）
- **权重与目录通用挂载**：AISBench 容器必须**整目录只读挂载权重父目录**（如 `-v /mnt/weight:/mnt/weight:ro`，**禁挂单模型子目录**，避免切新模型找不到 Tokenizer），并与宿主机保持**同绝对路径挂载工作区/数据盘**（如 `-v /data:/data`、按需 `-v /home:/home`），确保 `<remote_root>`、`datasets/`、`outputs/` 与日志不断链；开跑前用 `docker inspect` 确认挂载覆盖目标权重与工作目录。
- **网络与代理**：容器须 `--net=host --ipc=host`；压测前 `unset http_proxy https_proxy HTTP_PROXY HTTPS_PROXY`，防本地请求误走外部代理。
- **单容器禁并行**：工具会将配置与数据集软链到容器内固定路径（`vllm_api_chat_temp.py`、`gsm8k/test.jsonl`），同一容器严禁并发跑两个压测任务。
- **双轮日志与脏缓存防呆**：`test_prefix_dataset=True` 会跑两轮 `ais_bench`，**第 1 轮（`max_out_len=1`）仅为预热，正式入表只取第 2 轮**；`PC=0%` 或不重启连跑换点时须切换 `seed`（或唯一前缀），确保实测 `HBM Hit < 2%`。

### 6.3 核心参数配置
- **连通与通用项（`config.py` / `temp_api.py`）**：`HOST_IP` / `HOST_PORT`（PD 分离填 Proxy，PD 混部直连推理端口）、`POD_INFO`（填**全部** Prefill 实例或混部节点 `["<IP>:<PORT>", ...]`，漏填会导致 HBM 命中率不准）、`path`（容器内权重绝对路径）、`model`（须与 `--served-model-name` 一致）、`npu numbers`（折算单卡吞吐）、`temperature=0`、`ignore_eos=True`、`Total Requests = C×4`。

| 测试形态 | `output_len` | `dataset_type` | `repeat_rate` | `test_prefix_dataset` | `request_rate` | `summarizer`（对应 Stage） | 关键说明 |
|---|---|---|---|---|---|---|---|
| **纯 P (`PC=0%`)** | `1` | `normal` | `0.0` | `False` | `0` → 二分 `RR` | `default_perf` (`total`) | 换 `seed`/唯一前缀，验 `HBM<2%` |
| **纯 P (`PC=50%/90%`)** | `1` | `prefix_cache` | `0.5` / `0.9` | `True` | `0` → 二分 `RR` | `default_perf` (`total`) | `dp_size` 对齐 P 侧 DP 数 |
| **纯 D (`PC=100%`)** | 真实长度（如 `1024`） | `prefix_cache` | `1.0`（共享前缀） | `True` | `0`（调 `C`） | `stable_stage` | 验 `HBM ≥ 99.5%`，只取第 2 轮 |
| **端到端（分离/混部）** | 真实长度（如 `1024`） | `0%` 用 `normal`；`>0%` 用 `prefix_cache` | 按正常 `PC` | `>0%` 设 `True` | `0`（调 `C`） | `default_perf` (`total`) | 联合校验 `TTFT + TPOT` |

### 6.4 需关注的核心文件

| 类别 | 关键文件 / 路径 | 关注要点 |
|---|---|---|
| **配置与入口** | `<tools>/config.py`、入口脚本、`temp_api.py` → `/benchmark/ais_bench/.../vllm_api_chat_temp.py` | 切模型必改 `HOST/POD_INFO/path/model`；核验是否硬编码 `default_perf` |
| **合成数据集** | `<datasets>/prefix-*.jsonl`、`<datasets>/*-repeatRate*.jsonl` → `/benchmark/ais_bench/datasets/gsm8k/test.jsonl` | 确认长度、样本数（`C×4`）与前缀软链指向正确 |
| **终端日志与汇总** | `aisbench.log` / `aisbench_all.log`（归档至 `<unit_id>/aisbench_logs/<case>.log`）、`aisbench_result.csv` | 提取 `Performance Parameters`、`Common Metric` 与 `Prefix cache hit summary` |
| **明细与稳态源** | `<work-dir>/<timestamp>/performances/<abbr>/`（含 `gsm8k_plot.html`）、`.../summarizers/perf/stable_stage.py` | 离线 `--reuse` 依赖此目录；开跑前核验镜像内置 `stable_stage.py` |
