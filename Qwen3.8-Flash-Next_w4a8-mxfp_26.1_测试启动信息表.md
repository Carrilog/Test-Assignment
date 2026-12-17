# Qwen3.8-Flash-Next (w4a8-mxfp) · 177.45.26.1 新测试方案与启动信息表

> 本文档结合 `177.45.26.1`（`rack10os6`）实机环境、最新版通用执行规范（[大模型推理性能测试方案设计与执行Prompt.md](./大模型推理性能测试方案设计与执行Prompt.md)）及历史 `Qwen3.8-Flash-Next` 测试结果反推诊断整理而成。开启新项目/新会话时，将本文件、通用规范与预清洗初始复用 Excel 一同提供给 Agent，完成 §1 只读核验并确认《测试方案确认表》后即可开跑。

---

## 1. 启动基础信息与对齐配置（对应通用 Prompt §1）

| 收集类别 | 具体项 | 已确认配置与 `177.45.26.1` 环境实况 |
|---|---|---|
| **模型与权重** | 机型与产品形态 | 机型 `950DT`（产品形态 `A5`，主机名 `rack10os6`，单机 8× Ascend 950DT，96GB HBM/卡，`aarch64`，**全部 8 张 NPU `Health=OK`**，无旧机 `28.1` 的 NPU 4/5/7 告警） |
| | 模型全称与量化格式 | **`Qwen3.8-Flash-Next`**，量化格式 **`w4a8-mxfp`**（175G，47 shards，原生 `max_position_embeddings=262144`，`<400B` GDN+QSA+PLE+MoE+MTP 混合架构；**`TP_min = 2`**，受 175G 权重与 `num_kv_heads=2` Mooncake NHD 约束） |
| | 远端权重路径 | `/mnt/weight/Qwen3.8-Flash-Next-w4a8-mxfp`（NFS `172.27.1.1:/Weight`，与 `28.1` 同源，无需迁移） |
| **环境与镜像** | 远端机器 SSH 与网卡 | `ssh root@177.45.26.1`（端口 `22`，密码 `CpZ7bzhh!`）；管理口 `enp35s0f2` (`177.45.26.1`, 1G)；高速数据面 `enp39s0f1` (`197.53.34.1`, 200G) & `enp39s0f0` (`172.27.10.106`, 200G) |
| | 推理框架镜像 | **`quay.io/ascend/vllm-ascend:v0.34.0rc1-a5`**（ID **`187461118469`**，`39 GB`，CANN `9.3.0.P257`，内置 Mooncake & UMDK-URMA，**已导入校验完成**） |
| | AISBench 镜像与工具 | 镜像：**`ghcr.io/aisbench/aisbench_benchmark:v3.1-20261207-master-openeuler24.03-py311-aarch64`**（ID **`7a7304246d0c`**，`4.59 GB`，**已导入**；按整目录通用挂载 `/mnt/weight`、`/data`、`/home`，可供任意新模型复用）<br>已同步工具与数据集：`/data/l00956161/Qwen38FN/02_aisbench_perf_eval/aisbench_auto_tools_prefix-main/`（含 `403M` 预构造 `datasets/`，切模型仅改 `config.py` 即可复用） |
| | 现成容器状态 | **尚未启动**（开跑前先 `npu-smi info` 确认 8 卡空闲，核验 `/etc/hixlep/ub_endpoint_npu_*.json` 与端口 `8087/8088/8092` 未占用，再拉起服务容器与 AISBench 常驻容器） |
| | 官方文档与历史脚本 | 官方文档：`https://docs.vllm.ai/projects/ascend/en/latest/tutorials/models/Qwen3.8-Flash-Next.html`（本地副本 `/data/l00956161/Qwen38FN/00_docs_and_env/Qwen3.8-Flash-Next.txt`）<br>历史参考脚本：`/data/l00956161/Qwen38FN/03_U1-P1_tp2dp2_base/`、`stop_pd_services.sh`、`01_basic_pd_w4a8_mxfp/start_container.sh`、`torch_ext_cache/` |
| **工作路径与磁盘** | 远端工作根目录 `<remote_root>` | **`/data/l00956161/950DT/v0.34.0rc1/Qwen3.8-Flash-Next_w4a8-mxfp/`**<br>（位于 `/data` 数据盘，剩余 **`7.3 TB` / 31%**；根分区 `/` 剩余 **`424 GB` / 88%**；`shared/` 下软链/复用 `/data/l00956161/Qwen38FN/02_aisbench_perf_eval/aisbench_auto_tools_prefix-main` 与 `torch_ext_cache`） |
| **历史 Excel 复用** | 预清洗初始基线表 | 本地已提供预清洗版 **[Qwen3.8-Flash-Next_w4a8-mxfp_性能评测汇总_26.1初始基线.xlsx](./Qwen3.8-Flash-Next_w4a8-mxfp_性能评测汇总_26.1初始基线.xlsx)**（源自历史 `Qwen3.8-Flash-Next_性能评测汇总.xlsx` 56 行清洗：已彻底删除 14 行纯 P 稳态、17 行纯 P 长文 `PC=0%`、6 行崩溃行、3 行端到端稳态及全部 `50ms` 废弃行；保留 **16 行** `total` 历史参考、**9 条**去重报错知识库、**6 条**待复核参考汇总）。新项目将其拷贝为 `<remote_root>/Qwen3.8-Flash-Next_w4a8-mxfp_性能评测汇总.xlsx` 作为起点，**所有新实测数据追加写入，并对复测完成的历史参考行执行替换** |
| **序列定制** | 6 档基准序列与正常 PC 分布 | `3.5K/1K (PC=0%)`、`16K/1K (PC=0%)`、`32K/1K (PC=0%)`、`64K/1K (PC=50%)`、`128K/1K (PC=90%)`、`256K/1K (PC=90%)`；数据集 `GSM8K`（纯 D 改用 100% 共享前缀构造）；**压测请求数硬约束 `Total Requests = C×4`** |
| | 分形态序列与稳态口径 | • **纯 P**：`output=1`、**不测 `stable_stage`（仅记 `total`）**、**统一开 `--enable-prefix-caching` 按正常 `PC` 比例**（`0%/0%/0%/50%/90%/90%`；`PC=0%` 短序列须确保前缀唯一、实测 `HBM Hit < 2%`）<br>• **纯 D**：**100% 共享前缀（确保实测 `HBM Hit ≥ 99.5%–100%`）** + `out=1K` + **测 `stable_stage`**（记录 MTP 采信率与 4 项显存利用率指标）<br>• **端到端（PD 分离 / 混部）**：6 档真实序列与正常 `PC`、**不测 `stable_stage`（仅记 `total`）** |
| **SLO 约束** | 纯 P SLO (`TTFT avg`) | 仅卡 `TTFT avg` 收敛至目标 `~80%–100%`：`3.5K < 1s`、`16K < 2s`、`32K < 4s`、`64K(50%) < 6s`、`128K(90%) < 7s`、`256K(90%) < 15s` |
| | 纯 D SLO (`TPOT` 单档) | **仅卡 `TPOT avg < 25ms`（容差 `±0.5ms`，即 `[24.5, 25.5]ms`），不卡 `TTFT`** |
| | 端到端 SLO（PD 分离 / 混部） | **联合 SLO**：**`TPOT avg < 25ms`（`±0.5ms`）** + **`TTFT avg` 不超上述对应档位目标** |
| **压测调参策略** | 纯 P / 纯 D / 端到端策略 | • **纯 P**：`RR=0` 配高并发（未打满先倍增 `C`）测 `QPS_base`（`total`），再二分调 `RR`（`req=4×C`，防止未收敛或 KV 驱逐锁死上界）<br>• **纯 D**：单机最大 **8 卡**、`TP_min = 2`，从 **`TP=2`** 起步二分摸高并发；遇显存瓶颈则切 **`TP=4`**（`4P+4D=8卡`，8 卡上限），最后校验 `TP=4` 吞吐是否 `≥ 2×` `TP=2` 决定保留或回退；另设 `DP2+EP4`（`TP2×DP2`）横向对照<br>• **端到端 PD 分离**：取消 `<4` 卡软约束，在 **总卡数 `≤ 8`** 内按阶段 1/2 实测 `QPS_P / QPS_D` 为每个序列动态匹配 **`N_P×QPS_P ≈ N_D×QPS_D`**（如 `1P1D/2P1D/3P1D/1P2D/1P3D/2P2D/2P_EP2+1D_EP4`） |
| **全局铁律** | 避坑与已知硬报错跳过 | 1. **全程严禁 `enable_static_kernel=true` 与 `enable_super_kernel=true`**；<br>2. **MooncakeConnectorV2 禁止混合架构 P/D 非对称 TP**（`TP2→block_size=896`，`TP4→block_size=512`，必须 `TP_P == TP_D`；但允许跨 DP 混搭如 `2P(TP2×DP1) + 1D(TP2×DP2)`）；<br>3. **直接继承跳过 5 项同镜像已实锤硬报错**：`MegaMoE (enable_fused_mc2=2)`（EZ0010 维度不匹配）、`A5 分层 MC2 (mc2_comm_alg='hierarchy')`（561000）、`关闭 Engram CPU 卸载 (cpu_offload=false)`（69.66GiB OOM）、`--use-replayssm`（架构不支持）、`speculative method=dspark`（架构不支持）；<br>4. **在 `26.1` 重验 `MemCache (S1-P7)`**（验证新机驱动与三级池收益）；<br>5. 切服务清显存**必须重建容器**，脚本禁 `set -u`（用 `set -eo pipefail`）；<br>6. Profiling 须满足 `>30%` + `num_requests_running >= 1` + `kernel_details.csv ≥ 20` 行，**负载均衡留 `rank0`、负载不均留所有 rank**，归档后立即删 `PROF_*` |

---

## 2. 历史 Excel 反推诊断：旧方案并发摸高流程的 6 大不足（本次必补齐）

基于历史 `Qwen3.8-Flash-Next_性能评测汇总.xlsx`（56 行）与 `Qwen3.8-Flash-Next_PD性能评测结果.xlsx`（94 行）逐行反推，明确本次在 `177.45.26.1` 必须修复的流程短板：

| 维度 | 历史 Excel 暴露的具体不足（行号/实据） | 本次在 `177.45.26.1` 的针对性修正 |
|---|---|---|
| **1. 纯 P 混入稳态行与 `PC=0%` 长文冗余** | `R2/6/11/16/18/23/25/28/32/35/39/41/43/45` 共 **14 行**纯 P `stable_stage`（其中 `R18` 仅 1 条样本出现 `QPS=inf`）；`64K/128K` 测了 **17 行** `PC=0%` 却缺 **`64K PC=50%`**、`32K` 与 `256K` | 预清洗表已删除全部 14 行稳态与 17 行长文 `PC=0%`；纯 P 统一开 PrefixCache 按正常 PC (`0/0/0/50/90/90`) 且**只记 `total`** |
| **2. 纯 P 脏缓存 + 调频未收敛 + 高 PC 未打满** | `S1-P1 4K+1 PC=0%` (`R2–R5`) 实测 `HBM Hit=18.2%–22.3%`（跨轮串缓存）且 `RR` 从 `10.1` 一次折半至 `5.05` 即止步（漏探 `7.5~9.0`）；`64K@90% cc=16` (`TTFT=3.05s`, 50.9%) 与 `128K@90% cc=8` (`TTFT=3.14s`, 44.9%) 未放大并发压满即结束 | `PC=0%` 强制注入唯一前缀（核验 `HBM<2%`）；`RR=0` 低于目标 `80%` 时先倍增 `cc` 压满 P；二分收敛至步长 `≤3%` 且 `TTFT` 逼近 `80%–100%` |
| **3. 纯 P 漏测 2 卡最优并行 `TP2×DP1(EP2)`** | 历史仅测了 4 卡 `TP2×DP2(EP4)` 与崩溃的 `TP4×DP1`；而 Profiling 已证实 `TP2×DP2` 有 `32.1%` 跨 DP `MoeDistributeDispatchV3` 等待，拆分 **`TP2×DP1(EP2)` (2 卡)** 可令等效 4 卡 Prefill 吞吐 **+51.1%** | 阶段 1 将 **`S1-P1: TP2×DP1(EP2) (2P+2D=4卡)`** 作为核心基准与 `S1-P2 (TP2×DP2)`、`S1-P3 (TP4×DP1 稳定配方)` 横向选优 |
| **4. 纯 D 0 条有效数据 + 缺失 TP 切分流程** | `S2-D1` (`R47`) 在 `28.1` `cc=32` 因 NPU 4/5/7 告警触发 `UB_CQE` 崩溃（`96/128` 失败），`S2-D2/D3/D4` 全失败，**纯 D 有效数据为 0**；旧 `PD性能评测结果.xlsx` `TPOT` 仅 `5.4–7.5ms`，远未摸到 `25ms` 红线，也未验证 `TP=2→4` 切分 | 利用 `26.1` 全 8 卡 `Health=OK` 优势，从 **`TP=2`** 起步以 **`PC=100%` 共享前缀 + `stable_stage` + `req=4×C` + 不卡 `TTFT`** 二分摸高至 `TPOT=25±0.5ms`，遇显存瓶颈则切 **`TP=4`** 并做 `2×` 吞吐回溯 |
| **5. `TP4×DP1` 与混部 `TP4×DP2` 未用稳定配方** | `S1-P2 / S2-D2 / S3-E5` 未加 `HCCL_BUFFSIZE=512 + AIV + MTP enforce_eager=true`，触发 `HcclAllreduce / rtsIpcMemGetExportKey` 崩溃 | `TP4` 单元强制启用已验证稳定配方：`HCCL_BUFFSIZE=512` + `HCCL_OP_EXPANSION_MODE=AIV` + Decode MTP `"enforce_eager":true`；混部从 **`2卡 TP2×DP1`** 与 **`4卡 TP2×DP2`** 起步 |
| **6. 端到端未按 QPS 匹配 PD 配比且全为 `stable_stage`** | 历史 `M10` (`2P+1D`) 在 `64K/128K` 下 `TPOT` 仅 `5.8–7.4ms` 而 `TTFT` 已爆 `10s`，暴露 P 严重不足、D 严重富余；且旧端到端未按 `N_P×QPS_P ≈ N_D×QPS_D` 配比 | 阶段 3 在 **总卡数 `≤ 8`** 内，依据阶段 1/2 实测 `QPS_P` 与 `QPS_D` 为每个序列动态计算并验证最优 `mPnD` 配比，全部记 `total` + `4×C` |

---

## 3. `177.45.26.1` 容器初始化与关键启动参考

### 3.1 常驻容器拉起（开跑前先 `npu-smi info` 确认 8 卡空闲）
```bash
export REMOTE_ROOT=/data/l00956161/950DT/v0.34.0rc1/Qwen3.8-Flash-Next_w4a8-mxfp
mkdir -p "$REMOTE_ROOT/shared"

# 复用已同步的 AISBench 工具包与持久化 torch_ext_cache
ln -sfn /data/l00956161/Qwen38FN/02_aisbench_perf_eval/aisbench_auto_tools_prefix-main \
        "$REMOTE_ROOT/shared/aisbench_auto_tools_prefix"
ln -sfn /data/l00956161/Qwen38FN/torch_ext_cache \
        "$REMOTE_ROOT/shared/torch_ext_cache"

# 1. 推理服务容器（基于 187461118469，同时挂载新旧工作目录与持久化编译缓存）
docker run -d --name qwen38fn-pd-v034 --privileged --net=host --ipc=host --shm-size=500g \
  -e ASCEND_VISIBLE_DEVICES=0-7 \
  -v /usr/local/Ascend/driver:/usr/local/Ascend/driver \
  -v /usr/local/Ascend/firmware:/usr/local/Ascend/firmware \
  -v /usr/local/sbin:/usr/local/sbin \
  -v /var/log/npu:/usr/slog \
  -v /etc/hixlep:/etc/hixlep \
  -v /mnt/weight:/mnt/weight:ro \
  -v /data/l00956161:/data/l00956161 \
  -v /data/l00956161/Qwen38FN/torch_ext_cache:/root/.cache/torch_extensions \
  quay.io/ascend/vllm-ascend:v0.34.0rc1-a5 sleep infinity

# 2. AISBench 通用常驻压测容器（基于 7a7304246d0c；整目录挂载，任意新模型直接复用）
docker run -d --name aisbench-v31 --net=host --ipc=host \
  -v /mnt/weight:/mnt/weight:ro \
  -v /data:/data \
  -v /home:/home \
  ghcr.io/aisbench/aisbench_benchmark:v3.1-20261207-master-openeuler24.03-py311-aarch64 \
  sleep infinity
```

### 3.2 关键已知参数与稳定配方速查
- **通用底座（参考 `/data/l00956161/Qwen38FN/03_U1-P1_tp2dp2_base/`）**：
  - `MODEL_DIR=/mnt/weight/Qwen3.8-Flash-Next-w4a8-mxfp`、`VLLM_HOST_IP=177.45.26.1`、`VLLM_ALLOW_LONG_MAX_MODEL_LEN=1`、`--max-model-len 270336`、`--quantization ascend`、`--dtype bfloat16`、`--trust-remote-code`、`--mamba-ssm-cache-dtype bfloat16`、`--mamba-cache-mode align`、`--engram-config '{"cpu_offload":true,"dp_shared_memory":true}'`、`--enable-prefix-caching`、`--async-scheduling`、`--enable-expert-parallel`、`--speculative-config '{"method":"mtp","num_speculative_tokens":3}'`（`DP=1` 消融可测 `4`）、`enable_npugraph_ex=true`、**`enable_static_kernel=false`**、**`enable_super_kernel=false`**、`MooncakeConnectorV2`。
- **`TP2` 推荐优化环境变量**：`HCCL_BUFFSIZE=2048`、`--gpu-memory-utilization 0.92`（KV 池 `+33.5%`）、Prefill `TASK_QUEUE_ENABLE=2` & `--max-num-batched-tokens 8192`。
- **`TP4×DP1(EP4)` 必带稳定配方**：`HCCL_BUFFSIZE=512` + `HCCL_OP_EXPANSION_MODE=AIV` + Decode MTP `"enforce_eager":true`（规避 ACLGraph `HcclAllreduce / rtsIpcMemGetExportKey` 崩溃）。
- **`MXFP8 量化 AR` 必带互斥配置**：关闭 P 侧 `enable_flashcomm1=false`，设 `"quantized_all_reduce_config":{"enable":true,"min_numel":4194304}`（因 `ascend_config.py:876` 与 `flashcomm1` 互斥且默认阈值 `16,777,216` 过大）。
- **HCCL 跨链路兜底**：若 `26.1` 出现跨机交换机 HCCL 建链异常，按需生成 `/etc/hccl_rootinfo.json`（`mindcluster-tools rootinfo --output /etc/hccl_rootinfo.json --max_level 1`）。

### 3.3 AISBench 与 `aisbench_auto_tools_prefix` 通用核验与配置模板（适用任意模型）
1. **开跑前只读核验（确认挂载、工具入口与稳态支持）**：
   ```bash
   # 1) 宿主机核验容器已挂载权重父目录与 <REMOTE_ROOT>
   docker inspect aisbench-v31 --format '{{range .Mounts}}{{.Source}} -> {{.Destination}} ({{.Mode}}){{"\n"}}{{end}}'
   # 2) 容器内核验权重可读、stable_stage.py 存在、工具包入口与 summarizer 配置
   docker exec aisbench-v31 bash -lc 'ls -d <MODEL_WEIGHT_DIR> /benchmark/ais_bench/benchmark/configs/summarizers/perf/stable_stage.py && cd <REMOTE_ROOT>/shared/aisbench_auto_tools_prefix && ls -la && grep -rn "summarizer" . | head -n 10'
   ```
2. **切模型 / 切拓扑 `config.py` 必改字段（其余详见规范 §6）**：
   - **PD 分离**：`HOST_IP="<HOST_IP>"`、`HOST_PORT=<PROXY_PORT>`、`POD_INFO=["<P0_IP>:<P0_PORT>", ...]`（须列全所有 Prefill 实例）、`path="<MODEL_WEIGHT_DIR>"`、`model="<SERVED_MODEL_NAME>"`、`npu numbers=<总卡数>`。
   - **PD 混部**：`HOST_IP="<HOST_IP>"`、`HOST_PORT=<SERVER_PORT>`、`POD_INFO=["<SERVER_IP>:<SERVER_PORT>"]`、`path` / `model` / `npu numbers` 同上。
3. **运行与排错速查**：压测前 `unset http_proxy https_proxy HTTP_PROXY HTTPS_PROXY`；单容器勿并行跑两套压测；`test_prefix_dataset=True` 时入表只取第 2 轮结果；若纯 D 封装脚本未透传稳态，跑完后用 `ais_bench --models vllm_api_chat_temp --datasets gsm8k_gen_0_shot_cot_str_perf --mode perf_viz --reuse <timestamp> --summarizer stable_stage --work-dir <outputs_dir>` 离线补算。

---

## 4. 全量四阶段测试单元执行矩阵（单机最大 8 卡）

### 阶段 0：只读核验与最小成本兼容性摸底（前置）
1. 只读核验 `177.45.26.1`：8 卡空闲与健康态、`/data` 与 `/` 磁盘空间、镜像 `187461118469` & `7a7304246d0c`、`/mnt/weight/Qwen3.8-Flash-Next-w4a8-mxfp` 完整性、`/etc/hixlep/ub_endpoint_npu_*.json`、AISBench `stable_stage.py` 与 `100%` 共享前缀构造支持；
2. 最小成本拉起验证（仅验 `/v1/models` + 单条请求，失败仅记 Sheet 2 不阻塞）：
   - `2P+2D (TP2×DP1 EP2)` 基础 `MooncakeConnectorV2` 建链；
   - `S1-P7`：`MemCache / MultiConnector` 在 `26.1` 驱动下是否可用；
   - `S1-P3 / S2-D2`：`TP4×DP1` 稳定配方建链；
   - `S3-M1`：`2卡混部 TP2×DP1(EP2)` 与 `4卡混部 TP2×DP2(EP4)` 拉起连通。
3. **直接跳过（已从历史同镜像 Sheet 2 继承）**：`MegaMoE (enable_fused_mc2=2)`、`A5 分层 MC2`、`关闭 Engram CPU Offload`、`--use-replayssm`、`dspark`。

---

### 阶段 1：纯 P 选优与特性消融（模板 A，共 7 个单元）
> **统一前提**：产品形态 `A5`（950DT）｜部署形态 `纯P`｜组网 `1P1D`（总卡 `≤ 8`）｜专项口径：**强制 `output=1`、不测 `stable_stage`（仅记 `total`）、`Total Requests = C×4`、统一开启 `--enable-prefix-caching` 按正常 `PC` 比例（`3.5K/16K/32K=0%` 须防脏缓存 `HBM<2%`、`64K=50%`、`128K/256K=90%`）、仅卡 `TTFT avg`（`~80%–100%`）；未打满先倍增 `C`**。

| 单元 ID | 并行策略 | 测试大类 | 特性开关与核心启动参数 | 卡数 (P+D) | 序列 / PC 要求 | 摸高/调参策略 | 测试目的 |
|---|---|---|---|---:|---|---|---|
| **S1-P1** | `P: TP2×DP1(EP2) \| D: TP2×DP1(EP2)` | `纯P-并行基准` | 2 卡无跨 DP 同步基线（`bt=8192` + `TASK_QUEUE_ENABLE=2` + `flashcomm1=true` + `shared_expert_dp=true` + `multistream_overlap=true` + `HCCL_BUFFSIZE=2048` + `gpu_mem=0.92` + `enable_prefix_caching`） | `4 (2+2)` | 全 6 档 (`out=1`)，`0/0/0/50/90/90%` | 测 `QPS_base` + 二分 `RR`（`total, 4×C`） | 2 卡 P 节点最优并行基准（规避跨 DP 通信，核心候选） |
| **S1-P2** | `P: TP2×DP2(EP4) \| D: TP2×DP2(EP4)` | `纯P-并行消融` | 官网 Sec 5.2 4 卡基线（同核心特性，`bt=8192`，**可先对比历史复用 `R3–R10 / R24 / R26` 并补齐 `32K/64K@50%/256K@90%` 及未收敛点**） | `8 (4+4)` | 全 6 档 (`out=1`)，`0/0/0/50/90/90%` | 测 `QPS_base` + 二分 `RR`（`total, 4×C`） | 4 卡 `TP2×DP2` vs 2 卡 `TP2×DP1` 单卡 Prefill 效率选优 |
| **S1-P3** | `P: TP4×DP1(EP4) \| D: TP4×DP1(EP4)` | `纯P-并行消融` | 官网 Sec 5.4 对称 TP4 稳定配方（`HCCL_BUFFSIZE=512` + `HCCL_OP_EXPANSION_MODE=AIV` + Decode MTP `enforce_eager=true`） | `8 (4+4)` | 全 6 档 (`out=1`)，`0/0/0/50/90/90%` | 测 `QPS_base` + 二分 `RR`（`total, 4×C`） | `TP4×DP1` vs `TP2` 长文 Prefill 时延与单卡吞吐对比 |
| **S1-P4** | `P: 复用胜出最优并行` | `纯P-参数消融` | 批大小对比：`--max-num-batched-tokens 4096` vs `8192` vs `16384`（注：已有 `8192` 基准，仅测 `4096` 与 `16384` 单变量） | `4/8` (同最优) | 全 6 档（重点 `32K/64K/128K/256K`） | 测 `QPS_base` + 二分 `RR` | 量化 Chunked Prefill 粒度对 TTFT 与 QPS 收益 |
| **S1-P5** | `P: 复用胜出最优并行` | `纯P-特性消融` | 950DT 量化 AR (MXFP8)：**关 `enable_flashcomm1=false`** + `quantized_all_reduce_config={"enable":true,"min_numel":4194304}`（与基线 `flashcomm1=true` 互斥对照） | `4/8` (同最优) | 全 6 档 (`out=1`)，`0/0/0/50/90/90%` | 测 `QPS_base` + 二分 `RR` | 验证量化 AR vs `flashcomm1` 净收益及高 PC 下是否生效 |
| **S1-P6** | `P: 复用胜出最优并行` | `纯P-缓存调优` | 前缀缓存保留策略：`--enable-prefix-caching --prefix-cache-retention-interval None` | `4/8` (同最优) | **仅测高复用 3 档 (`out=1`)**：`64K@50%`、`128K@90%`、`256K@90%`（`PC=0%` 免重跑） | 测 `QPS_base` + 二分 `RR` | 验证冷请求长前缀保留策略在高复用场景收益 |
| **S1-P7** | `P: 复用胜出最优并行` | `纯P-缓存池` | MemCache 三级池（`MultiConnector`，**在 `26.1` 驱动下重验可用性**，失败仅记 Sheet 2 跳过） | `4/8` (同最优) | **仅测高复用 3 档 (`out=1`)**：`64K@50%`、`128K@90%`、`256K@90%` | 测 `QPS_base` + 二分 `RR` | 验证 `26.1` 上 MemCache 三级池化对超长文高复用收益 |

---

### 阶段 2：纯 D 选优与特性消融（模板 A，共 5 个单元）
> **统一前提**：产品形态 `A5`（950DT）｜部署形态 `纯D`｜组网 `1P1D`（**总卡数硬上限 `≤ 8`**）｜专项口径：**100% 共享前缀（确保实测 `HBM Hit ≥ 99.5%–100%`）、`out=1K`、开启 `stable_stage`、`Total Requests = 4×C`、`RR=0`、仅卡 `TPOT avg < 25ms (±0.5ms)`（不卡 `TTFT`）**；同步 1s 采集 Prometheus `kv_cache_usage_perc / num_requests_waiting / num_preemptions_total` + `npu-smi`；严格执行 **`TP=2 → TP=4`** 显存瓶颈切分与 **`2×` 吞吐回溯**流程。

| 单元 ID | 并行策略 | 测试大类 | 特性开关与核心启动参数 | 卡数 (P+D) | 序列 / PC 要求 | 摸高/调参策略 | 测试目的 |
|---|---|---|---|---:|---|---|---|
| **S2-D1** | `D: TP2×DP1(EP2) \| P: TP2×DP1(EP2)` | `纯D-并行基准` | **`TP_min = 2` 起点**：`FULL_DECODE_ONLY` + `MTP=3` + `HCCL_BUFFSIZE=2048` + `gpu_mem=0.92` + `npugraph_ex=true` + 放宽 `max_num_seqs`（`26.1` 全卡健康无需锁 `12`） | `4 (2+2)` | 全 6 档 (`out=1K`)，**`PC=100%` 共享前缀** | 从 `TP=2` 起步二分摸高并发（`stable_stage, 4×C`），监控显存瓶颈 | `TP_min=2` 纯 D 基准（测清 `TPOT=25ms` 真实并发与显存拐点） |
| **S2-D2** | `D: TP4×DP1(EP4) \| P: TP4×DP1(EP4)` | `纯D-TP切分` | **条件触发（凡 `S2-D1` 出现显存瓶颈的序列必测）**：`TP=2→4` 翻倍切分，启用 `TP4` 稳定配方（`HCCL_BUFFSIZE=512` + `AIV` + Decode MTP `enforce_eager=true`） | `8 (4+4)` | `S2-D1` 触发显存瓶颈的序列（预期重点 `64K/128K/256K` 及高并发档） | 二分摸高并发，**回溯校验总输出吞吐是否 `≥ 2×` `S2-D1`** 决定保留或回退 `TP=2` | 落实纯 D `TP` 翻倍切分与 `2×` 吞吐回溯决策 |
| **S2-D1b** | `D: TP2×DP2(EP4) \| P: TP2×DP2(EP4)` | `纯D-并行消融` | 4 卡 D 侧 `DP2+EP4`（官网 Sec 5.2，与 `S2-D1 (EP2)` 和 `S2-D2 (TP4)` 对比：同 4 卡 D 下 `DP2+EP4` vs `TP4+EP4` vs `2×[TP2×DP1]`） | `8 (4+4)` | 全 6 档 (`out=1K`)，**`PC=100%` 共享前缀** | 继承 `S2-D1` 并发 `×2` 起步双向二分摸高 | 判定 4 卡 D 最优组织：`TP2×DP2(EP4)` vs `TP4×DP1(EP4)` vs `2×TP2(EP2)` |
| **S2-D3** | `D: 复用胜出最优并行` | `纯D-特性叠加` | **MTP 步数消融**：`num_speculative_tokens = 4` vs `3`（注：`DP=1` 下已验证合法且 `+13%–20%`；若胜出为 `DP=2` 须先验 `dp_utils` 兼容性） | `4/8` (同最优) | 全 6 档 (`out=1K`)，**`PC=100%` 共享前缀** | 继承最优并行命中并发双向二分摸高 | 量化 `MTP=4` 在 `TPOT<25ms` 下的极限并发与吞吐收益 |
| **S2-D4** | `D: 复用胜出最优并行` | `纯D-特性叠加` | Decode 通信/量化微调：`combine_quant_mode=4` 与 `shared_expert_dp + multistream_overlap` 开关消融（**防正反优化**：对比开/关对 Decode `TPOT` 影响） | `4/8` (同最优) | 全 6 档 (`out=1K`)，**`PC=100%` 共享前缀** | 继承最优并行命中并发双向二分摸高 | 锁定 D 侧真实最优特性包（剔除负优化开关） |

---

### 阶段 3：端到端集成验证（模板 B，共 6 个单元：PD 分离动态配比 + PD 混部对照）
> **统一前提**：产品形态 `A5`（950DT）｜6 档真实序列与正常 `PC`（`3.5K/16K/32K=0%`、`64K=50%`、`128K/256K=90%`）、**不测 `stable_stage`（仅记 `total`）**、**`Total Requests = 4×C`**、`RR=0`、联合 SLO：**`TPOT avg < 25ms (±0.5ms)` + `TTFT avg` 达标**；**单机总卡数硬上限 `≤ 8`**；PD 分离按阶段 1/2 实测 `QPS_P` 与 `QPS_D` 使 **`N_P×QPS_P ≈ N_D×QPS_D`**；PD 混部 `P卡数/D卡数` 填 `-`。

| 单元 ID | 部署形态 | 组网 | 并行策略 | 测试大类 | 特性开关与核心启动参数 | 卡数 | P卡数 | D卡数 | 序列 / PC 要求 | 并发策略 | 测试目的 |
|---|---|---|---|---|---|---:|---:|---:|---|---|---|
| **S3-PD1** | `PD分离` | `动态 mPnD*`（按各序列 QPS 匹配） | `P: 阶段1胜出最优 \| D: 阶段2胜出最优`* | `PD分离-QPS配比` | **主线单元**：按各序列实测 `QPS_P / QPS_D` 在 `≤ 8` 卡内计算最优整数配比 `(N_P, N_D)`（如 `TP2` 单实例 2 卡时候选 `1P1D=4卡`、`2P1D=6卡`、`3P1D=8卡`、`1P2D=6卡`、`1P3D=8卡`、`2P2D=8卡`），分别注入 P/D 各自最优特性包 | `≤8*` | `Np*` | `Nd*` | 全 6 档真实序列与正常 PC（每档采用各自最优 `mPnD`） | 从头二分摸高（`total, req=4×C`） | 验证新 PD 配比策略（`N_P×QPS_P ≈ N_D×QPS_D`）在单机 8 卡下的端到端联合 SLO 极限吞吐 |
| **S3-PD2** | `PD分离` | `1P1D (4P4D)` 对照基线 | `P: TP2×DP2(EP4) \| D: TP2×DP2(EP4)` | `PD分离-官网基准` | 官网 Sec 5.2 对称 `1P1D`（8 卡）注入最优特性包（与 `S3-PD1` 动态配比同口径对比；历史 `R49` 仅 `4K cc=16`，须全量重测） | `8` | `4` | `4` | 全 6 档真实序列与正常 PC | 继承起点双向二分摸高 | 对比「固定 `1P1D`」vs「QPS 匹配动态 `mPnD`」单卡输出吞吐提升 |
| **S3-PD3** | `PD分离` | `2P(EP2)+1D(EP4)` 跨 DP 混搭* | `P: 2×[TP2×DP1(EP2)] \| D: 1×[TP2×DP2(EP4)]` | `PD分离-异构配比` | 若阶段 1 为 `TP2×DP1` 胜出且阶段 2 为 `TP2×DP2` 胜出（对称 `TP=2`），实测异构 `2P(EP2)+1D(EP4)`（8 卡）在 `26.1` 全卡健康下的高并发极限 | `8` | `4` | `4` | 重点对比 `QPS_P` 与 `QPS_D` 接近 `1:1` 的序列（如 `64K/128K/256K`） | 继承起点双向二分摸高 | 验证 P 侧去跨 DP 同步 + D 侧大 EP4 的 8 卡综合上限 |
| **S3-M1** | `PD混部` | `单机2卡混部` | `Mix: TP2×DP1(EP2)` | `PD混部-最小拓扑` | 最小合法混部（2 卡，无 Mooncake，`FULL_DECODE_ONLY` + `MTP=3/4` + `bt=8192` + `enable_prefix_caching`） | `2` | `-` | `-` | 全 6 档真实序列与正常 PC | 从头二分摸高（`total, req=4×C`） | 评估 2 卡混部单卡性价比 vs QPS 匹配 PD 分离 |
| **S3-M2** | `PD混部` | `单机4卡混部` | `Mix: TP2×DP2(EP4)`（及必要时 `TP4×DP1`） | `PD混部-扩展对比` | 4 卡同机混部（验证更高 KV 池与并发承载，对比 2 卡混部与 8 卡 PD 分离单卡输出吞吐） | `4` | `-` | `-` | 全 6 档真实序列与正常 PC | 继承 `S3-M1` 并发双向二分摸高 | 验证 4 卡混部在长文高复用场景的性价比拐点 |
| **S3-M3** | `PD混部` | `同最优混部` | `Mix: 复用最优混部` | `PD混部-SLO边界` | **条件触发**：仅针对 `S3-M1/M2` 中 `bt=8192` 导致 `TPOT` 抖动率先击穿 `25ms` 的序列，对比 `max_num_batched_tokens=2048` 抑制抖动效果 | `2/4` | `-` | `-` | 仅条件触发序列（预期重点 `16K/32K/64K`） | 双向二分摸高 | 定量评估小 Chunked Prefill 对混部 `TPOT<25ms` 边界的改善 |

> `*` **阶段 3 执行门禁**：阶段 1 与阶段 2 全部完成后，Agent 必须先输出一份**《阶段 1/2 胜出策略与阶段 3 动态 PD 配比核算表》**（逐序列列出 `QPS_P`、`QPS_D`、`QPS_P/QPS_D` 比值、推荐 `(N_P, N_D)` 配比、总卡数 `≤ 8` 及理论均衡度），再立即按该核算表执行 `S3-PD1`！

---

## 5. `177.45.26.1` 关键运维与防踩坑备忘
1. **清卡必须重建容器**：切单元前直接调用重建容器脚本（`docker rm -f qwen38fn-pd-v034 && sleep 5 && 重新 docker run`），禁止在容器内直接 `pkill -9 vllm` 导致僵尸进程锁死 ~89GB HBM。
2. **严禁 `set -u` 与 `enable_static_kernel=true`**：所有脚本头部用 `set -eo pipefail`；`pgrep -f` / `pkill -f` 对首字符加方括号（如 `[p]ort 8092`）防误杀自身。
3. **勿挂载宿主机 `/usr/bin/urma_admin`**：宿主机与容器 GLIBC 存在差异，直接使用容器内自带 `umdk-urma-*`。
4. **长耗时压测统一后台 `nohup`**：避免 SSH 断连中断压测，并按 §4.2 严格隔离性能压测与 `5s` 活跃态 Profiling，归档非空校验后立即清理 `PROF_*` 原始大文件。
