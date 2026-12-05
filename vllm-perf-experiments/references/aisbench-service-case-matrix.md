# 同一模型的多服务 Case 矩阵与 AISBench 验收

用于编写同一模型的多套启动配置、Case 手册和可复测的 AISBench 验收协议，适用于混部和 PD 分离。围绕 TPOT 自适应选并发时，使用[AISBench case 摸测流程](aisbench-case-sweep.md)。

## 先写服务表，再写 Case 表

- **服务表**每行给一套可独立启动的配置一个服务 ID。记录模型及权重、镜像与补丁、部署形态、角色及卡映射、各角色并行配置、服务与 metrics 入口、角色脚本和执行位置、就绪判据、日志及停止入口。缓存介质、connector、Meta 和 Proxy 按实际部署填写。公共准备只写一次，模型专有依赖随部署保留。以生效命令和日志核对配置。
- **Case 表**每行用 Case ID 引用服务 ID，写清对照组、变化项与固定项、数据与实际输入/输出长度、并发或到达速率、每轮请求数或时长、重复次数和有效性及性能门槛。缓存影响对比时写明初态、前缀与验收方式。只有负载变化时复用已核验且空闲的服务，换拓扑、启动参数、缓存后端或运行依赖时按新配置拉起与验证。
- **README**按「公共准备 → 服务与 Case 两张表 → 按 Case 复测 → 结果和交接 → 所需脚本与依赖」写。每个 Case 写清比较对象、角色在哪执行、依赖顺序、从零启动的入口、复用前怎么检查、一条单轮命令及批量入口、实际 AISBench 配置、通过条件、证据相对路径、何时保留或停止服务。正文可引用共用启动段，单独交接任一 Case 时仍能从空环境走完。完整脚本及依赖随包提供，入口与手册一致。
- **交接**按运行、Case、轮次和尝试保留实际配置、数据身份、日志、指标与结果。共享可写路径需要隔离或串行。通过验收且结果落盘后才标记完成，续跑同时检查有效结果与完成标记或等效状态。失败保留日志与已启动角色状态，重试使用新尝试目录，先核对能否复用服务。切换服务按身份停止本次进程，并核验所需资源已释放。

例如，用同一模型比较两套混部调度配置时，服务表列基线 S1 和改动启动参数后的 S2。Case 表在每个服务下列短/长输入与低/高并发四个组合。每套服务健康后连续跑完四个 Case，再切换服务。S1 与 S2 在相同长度、并发和数据下配对比较。若长输入需要改 `max_model_len` 等服务配置，则将实际使用的配置作为独立部署登记。

## AISBench 通用验收流程

1. **固定协议与客户端。** 记录 AISBench 版本、实际入口和模型/数据配置，核对发压 URL、服务名、请求格式、流式开关、并发或到达率、样本量或时长、超时和重试。正式请求打到待验收的业务入口，纯 P 测试才按协议直连 P。装有自定义 wrapper 时，核对它如何把参数下发到 AISBench，确认实际导入包、数据和输出路径，隔离会被脚本改写的配置或软链。
2. **准备可复用的数据。** 随机数据固定 tokenizer、生成规则及 seed，真实数据固定版本、选样规则和哈希。按真实请求模板核对输入 token 长度或分布，声明输出上限、目标长度或结束规则。只有固定生成长度协议需要对应的 EOS 控制和长度硬校验。需要控制冷、热缓存或命中比例时，为该 Case 单独定义起点和取证。比较配置时复用同一数据和客户端协议。
3. **先冒烟，再按协议预热和正式发压。** 各角色就绪后，用代表性请求核验业务入口与输出。按实验协议完成模型预热和必要的缓存准备，再开始独立正式计时。重复次数、参加汇总的轮次、请求数与峰值并发要求由实验协议决定。每次保存实际负载、阶段、运行 ID、原始 JSON/CSV 和客户端日志。
4. **先验有效性，再汇总性能。** 对照协议校验请求总量、成功/失败/超时、实际输入与输出、有效样本及实际负载。固定并发记录峰值，按到达率发压记录实际注入速率。有效轮次按业务目标取 TTFT、TPOT、吞吐及约定分位。纯 P 关注输入 TPS，端到端生成关注输出 TPS。若用输入加输出的总 token 吞吐，在表头写明口径。结果表列服务、Case、轮号、有效性、指标与原始产物位置，按同口径基线汇总。

## 双机 PD 长前缀示例

DSV4.1、GLM5.3-Flash、Qwen3.8-Flash-Next 三份方案均用三套服务覆盖五组 Case。P、D 各用 8 张 NPU，P 侧节点承载 Proxy，池化时也承载 Meta。DRAM 组的历史配置为 P/D 各 8 个 32 GiB provider，合计 512 GiB。新方案从当期资源和版本取值。

| Case | 启动配置 | 公共前缀数 | 主要对照 |
|---|---|---:|---|
| HBM2 | 本地 HBM，P 侧 PP2 | 1 | 主基线 |
| DRAM1 | DRAM 池，P 侧 PP2 | 1 | 对比 HBM2，观察单前缀下整套池化路径的影响 |
| DRAM2 | 共用 DRAM1 服务 | 2 | 对比 DRAM1，观察同一池化配置的前缀数效应 |
| DRAM32 | 共用 DRAM1 服务 | 32 | 对比 DRAM1/DRAM2，观察更大的前缀工作集 |
| HBM1 | 本地 HBM，P 侧 PP1 | 1 | 对比 HBM2，观察 P 侧两套并行配置的差异 |

连续执行时按 HBM2 → DRAM1/DRAM2/DRAM32 → HBM1 切换服务。HBM 先等 P/D 就绪，再启动 Proxy。池化先等 Meta 就绪，再按 P/D → Proxy 启动。DRAM1/2/32 保留同一套 P/D/Proxy/Meta，各轮独立清理并构建缓存。单独复测 DRAM2 或 DRAM32 时，从公共准备开始，只拉起 DRAM1 对应部署，再运行目标 Case。DRAM2/DRAM32 相对 HBM2 同时改变介质和前缀数。HBM1 相对 HBM2 同时改了 P 侧 DP 或 PCP，因此结论归于所比较的并行组合。

| 模型 | P 侧 PP2 组 | P 侧 HBM1 | D 侧各组 | 每请求验收命中 token |
|---|---|---|---|---:|
| DSV4.1 | PP2 / DP4 / TP1 | PP1 / DP8 / TP1 | DP8 / TP1 | 117,888 |
| GLM5.3-Flash | PP2 / PCP4 / DP1 / TP1 | PP1 / PCP8 / DP1 / TP1 | DP8 / TP1 | 117,504 |
| Qwen3.8-Flash-Next | PP2 / TP4 / DP1 | PP1 / TP4 / DP2 | PP1 / TP4 / DP2 | 117,760 |

GLM 的附录有旧的 PCP8、16K/1K 注释，PP2 组按实际启动参数与测试入口填写。Qwen 的章节需注明配套 attention dispatcher、QSA/FIA、push worker，以及 DRAM 组对应的读租约补丁与主机库等运行时依赖。使用其他镜像时核对实际加载和适配情况。

以 DSV4.1 为例，按表中顺序 `--prefix_num` 取 `1 / 1 / 2 / 32 / 1`，`--dp` 取 P 侧实际 engine 数 `4 / 4 / 4 / 4 / 8`，需验明 `4 / 4 / 8 / 128 / 8` 个「前缀 × P engine」组合。下面沿用原方案包接口示例。先完成原手册的公共准备，在执行宿主机用 `python3 "$KIT/prepare.py" dsv41` 取得本次的 `R`，设 `M="$R/dsv41"` 并 `source "$KIT/roles.sh"`。按原手册挂载本次 `R`、创建名为 `ais-$(basename "$R")` 的客户端容器，确认容器内 AISBench 和权重可读。随后单独复测 DRAM32。

```bash
(
  start_role DRAM1 meta && wait_role DRAM1 meta &&
    start_role DRAM1 p && start_role DRAM1 d &&
    wait_role DRAM1 p && wait_role DRAM1 d &&
    start_role DRAM1 proxy && wait_role DRAM1 proxy || exit 1

  for round in 1 2 3; do
    bash "$KIT/round.sh" "$M" DRAM32 "$round" || exit 1
    test -s "$M/DRAM32-$round/result.json" &&
      test -f "$M/DRAM32-$round/complete" || exit 1
  done

  stop_services DRAM1
)
```

同一 `R` 中的 DRAM1 服务仍在运行、目标轮次未尝试时，以记录的 PID、部署配置和 Meta/P/D/Proxy 健康端点只读确认身份及就绪，随后直接跑 DRAM32 轮次。检查结果另存，原包 `wait_role DRAM1 meta` 会写入 `DRAM1-1/meta.ready`，与首轮零占用快照同名。后续还有同部署 Case 时，保留服务，最后一组完成后停止。启动或跑轮失败时，保留各角色日志与当前进程状态，根据身份决定继续使用健康服务还是通过停止入口收尾。原包轮次固定为 1/2/3，且拒绝覆盖已尝试轮次。该轮需重试时用新的 `R` 按原手册准备。

### 长前缀轮次与命中验收

1. **固定入口和数据。** 客户端在隔离环境用目标模型 tokenizer 生成或加载固定数据。三份方案的 wrapper 从同一前缀集合生成两份 JSONL。预热文件每个公共前缀重复 P engine 数次，正式文件轮流拼接各前缀与不同后缀。登记 seed、数据哈希、实际 chat 模板后的输入长度和前缀边界。名义 90% 与实际可命中 token 分别记录，命中目标取自当前 tokenizer、模板、块对齐及实测。发压地址指向 PD Proxy，前缀 metrics 指向 P 侧实际暴露各 engine 的端点。
2. **恢复已约定的起点。** 每轮确认 P/D 均无排队与在途请求。HBM 场景按目标版本操作两侧本地前缀重置并检查成功。DRAM 场景先确认专用池的使用权，按协议清理占用并核对容量、provider 成员和起始占用。三份方案要求 16 段、每段 32 GiB、起始分配为 0，并留存 P/D 的 UB 传输协议证据。按本轮资源与版本判断是否适用。
3. **先构建缓存，再证明覆盖。** 用同批公共前缀先经 Proxy 发送 `前缀数 × P engine 数` 个流式预热请求，每条输出 1 token。之后用同一前缀探测每个目标 P engine。三份方案直连 P，用 `X-data-parallel-rank` 定向，要求查询增量与探测响应的 `usage.prompt_tokens` 相符，命中增量等于校准目标，未指定 engine 的两项增量均为 0，输出为 1 token。HBM 查本地前缀计数，DRAM 查 P 侧 external 前缀计数。记录前缀哈希、engine、查询与命中增量。方案中漏覆盖组合最多探测 3 次，仍不满足则停止该轮。先确认目标版本支持定向 header 和对应计数器。
4. **取正式窗口基线，再发完整数据。** 等预热和定向探测结束、计数可见后，立即保存 P 侧 metrics 作为基线。切换至正式数据和并发，经 Proxy 走完整 P→D 路径。三份方案使用有限批次 `default_perf`、流式 Chat、名义输入 131072、输出 1、名义前缀 90%、`request_rate=0`、并发 32、请求 128。该 wrapper 将建缓存作为独立阶段，底层 `ais_bench --mode perf --summarizer default_perf --num-warmups 0`。预热、探测和正式产物要能按阶段识别。
5. **核验后再取数。** 三份方案要求预热请求数与覆盖矩阵相符，正式成功 128、失败 0、合计输出 128 token、峰值并发 32、TTFT 样本数 128。P 侧取正式结束快照减去正式起点快照，核对这段时间内服务进程和计数器连续，且只有本轮流量进入该服务。对应层的累计命中增量应等于 `128 × 本模型每请求验收命中 token`。DSV4.1、GLM5.3-Flash、Qwen3.8-Flash-Next 的目标依次为 15,089,664、15,040,512、15,073,280。分层、分 engine 保存原始计数。累计命中支持批次总量判定，有逐请求明细时再逐条核对长度、输出和命中。P 侧前缀缓存和 D 侧接收 P→D 传输的 KV 各有对应指标。

原方案的 native CLI 调用，`OUT` 为该轮的输出目录。模板把 `concurrency` 写入 `batch_size`，正式生成配置为 `temperature=0` 和 `ignore_eos=True`。如经 `tee` 落日志，将 pipeline 置于 `pipefail` 下。显式记录预热、正式阶段各自的产物路径和 run ID，避免依赖目录名排序判断阶段。

```bash
ais_bench --models vllm_api_chat_temp --datasets gsm8k_gen_0_shot_cot_str_perf \
  --mode perf --summarizer default_perf --work-dir "$OUT" --debug --num-warmups 0
```

DSV4.1 的 DRAM32 轮次内部调用示例。入口负责检查空闲、清理缓存和验收；手册中的展开命令供审阅同一轮配置。

```bash
python3 -u aisbench_test.py \
  --dataset_type prefix_cache --prefix_test --prefix_num 32 --dp 4 \
  --repeat_rate 0.9 --input_len 131072 --output_len 1 \
  --data_num 128 --request_rate 0 --concurrency 32
```

这些参数属于方案包的 `aisbench_test.py`。换版本时核对本机入口和 `--help`，重建运行目录中的配置，检查 `WORK_PATH`、数据/输出目录、模型名、tokenizer、Proxy 地址、`POD_INFO` 和定向探测脚本路径。附录旧路径要由准备脚本重定位。源 wrapper 会改模型配置和数据软链，仅隔离输出目录仍可能串线。为每个并行客户端隔离这些可写路径，或在共享路径上串行。前缀数据文件名可能只按长度、比例或 `dp × prefix_num` 命名，数据应按 Case 隔离以免误复用。

### 长前缀结果与手册交付

- 每轮保留 AISBench 原始 JSON/CSV、客户端日志、带前缀哈希和 engine 的探测记录、正式前后 metrics、验收结果。以下路径相对 `$M/<Case>-<轮号>`。`result.json` 的 `formal` 字段定位正式 JSON，同目录有 CSV。`bench/driver.log`、`bench/rank-warm/{events.jsonl,verified.json,formal-baseline.prom}` 和 `p.after` 用于复核发压及缓存证据。DRAM 另留 `meta.ready`、`meta.after`、`occupancy.log`、`protocol-{p,d}.log`。续跑与汇总同时核对 `result.json`、`complete` 和原始证据。
- 三份方案各组保留三轮，性能表按原协议汇总第 2、3 轮正式结果的算术平均。TTFT 用正式 `total` 阶段的均值（ms），同时可留 P90。吞吐用 AISBench **Total Token Throughput**（输入与输出合计，tok/s）。该 1 token 输出协议主要观察长输入的首 token 时延与总吞吐。生成性能协议另按目标使用输出 TPS 和 TPOT。
- 交付逐轮表及组均值表，可保留原名 `rounds.csv`、`summary-r2-r3.csv`。原方案以 HBM2 为主基线，变化率为 `(本组 / HBM2 − 1) × 100%`，TTFT 正值表示变慢。也注明 DRAM1 与 DRAM2/32 的同服务对照。汇总注明轮号、失败/缺失项及原始证据位置。第 2、3 轮取均值只用于声明了该规则的协议。

来源为《DSV4.1测试方案(2).md》《GLM5.3-Flash测试方案(2).md》《Qwen3.8-Flash-Next测试方案(2).md》的「每轮如何确认长前缀命中」「五组配置一览」、五章部署与「取数与交接」，并核对附录的 `prepare.py`、`roles.sh`、`round.sh`、`bench.sh`、`aisbench_test.py`、`generate_dataset.py`、`check_warm.py`、`verify.py` 和 `summarize.py`。
