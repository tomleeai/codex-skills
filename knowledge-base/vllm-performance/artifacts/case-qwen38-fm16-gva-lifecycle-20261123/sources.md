# Qwen3.8 Flash Next 950DT：512/768 GiB GVA 回移与 256 GiB 读租约实证

来源 `acceptance-950pr-20261123/evidence/RESULTS.md`、`950DT-GVA回移记录.md`、本地 `gva-upstream/vllm-ascend-23060-review.md` 与 `memcache-pr.md`，以及会话《Qwen3.8 Next Flash 950DT：256 GiB 修复 GVA 租约竞态，D1/D2 达标 (2)》《Qwen3.8 Next Flash 950DT：GVA 租约竞态，Memcache PR #760》。逐轮 CSV 来自第一条地址索引对照，后续 256 GiB 现场计数和回归由会话与本地审阅稿互证。项目中的 950PR 脚本迁移只确认静态校验，以上真机证据适用于 950DT。
