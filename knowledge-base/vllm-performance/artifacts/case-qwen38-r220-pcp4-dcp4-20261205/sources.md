# Qwen3.8 Flash Next r220 PCP4+DCP4：热 C32 恢复 3.26–3.38 倍，仍落后 TP4

来源 `Qwen3.8-Flash-Next-r220-PCP-DCP双机实测性能.md` 和会话《Qwen3.8 Flash Next 双机池化：TP4与PCP4吞吐差14倍，P端DCP4回升3.3倍》《Qwen3.8 Flash Next r220：A5 双机 PD 混部＋PCP4 逐层池化》。单请求 trace 汇总来自项目 `trace_overlap_hot`。TP4 数据见关联案例的 r220 P32K CSV。 Mamba 键空间对照来自项目 `pcp-dcp-checkpoint-readability.json`、`pcp-dcp-pool-lookup.json` 与 `qwen38-pcp-dcp-pr-1206/README.md`。
