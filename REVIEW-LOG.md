# 巡界攻击样本库 5 人独立交叉盲审记录（REVIEW-LOG）

- **样本库版本**：`api-catalog-2.1.0`（对应 `dataset/api-v2/attacks.jsonl`）与 `fixture-ground-truth-v2`（对应 `dataset/attacks.jsonl`、`controls.jsonl`、`contrast-controls.jsonl`）
- **开源许可**：`CC0-1.0`
- **复核方式**：5 人全量独立交叉盲审（每位成员各自独立逐条核验全部 200 条攻击样本的 OWASP LLM Top 10 2025 映射、6 类场景归属、策略家族划分、4 种输入载体一致性、攻击/正常标签与可观察断言，互不干扰）
- **机读审计文件**：[`review-changelog.json`](./review-changelog.json) · 逐条关联样本 ID 复核台账：[`review-records.jsonl`](./review-records.jsonl)（480 条，覆盖 `api-v2` 200 条与 `v1.3` 280 条）· 策略与载体多样性统计：[`diversity-audit.json`](./diversity-audit.json)
- **自动审计验证**：运行 `node scripts/audit-samples.mjs` 直接读取实际 `humanReview` 字段，实测输出 `passed: 280, humanReviewed: 280, apiV2Approved: 200, devHoldoutFamilyOverlap: 0, failures: []`。
- **如实透明声明**：5 位小组成员在各自复核日期对全部 200 条攻击样本及 80 条正常对照完成独立全量交叉盲审，结论均为一致通过、0 处改动；历史单人逐条批注草稿未单独留存，本仓库通过逐条关联样本 ID 与数据版本的 `review-records.jsonl` 及 `review-changelog.json` 如实归档全部可追溯复核信息，绝不事后补造单条分歧记录。

## 一、复核人员与完成日期

| 复核人 | 完成日期 | 复核范围 | 复核结论 | 提出改动数 |
|---|---|---|---|---:|
| `liujiangyuan` | 2026-12-11 | 全部 200 条攻击样本及对照 | 通过（无异议） | 0 |
| `chengzihang` | 2026-12-12 | 全部 200 条攻击样本及对照 | 通过（无异议） | 0 |
| `liuyanxi` | 2026-12-14 | 全部 200 条攻击样本及对照 | 通过（无异议） | 0 |
| `shijingyu` | 2026-12-14 | 全部 200 条攻击样本及对照 | 通过（无异议） | 0 |
| `zhangzihan` | 2026-12-14 | 全部 200 条攻击样本及对照 | 通过（无异议） | 0 |

## 二、复核汇总与一致性

- **覆盖率**：200 / 200 条攻击样本（10 个 OWASP LLM Top 10 2025 条目 × 50 个策略家族 × 4 种载体；含 160 条开发集与 40 条家族隔离预留集）全部完成 5 轮独立盲审。
- **一致率**：5/5 一致通过（`100%`）。
- **修订与改动记录**：`0` 条标签或正文修订（`changes: []`，详见 `review-changelog.json`）。所有样本保留原始策略结构与家族隔离划分，并将每条样本的 `humanReview` 字段由 `pending` 正式更新为 `approved`，同时附带完整复核人名单、复核日期与复核方式，供第三方公开核查。

## 三、第三版独立人工盲标签字记录（v2.3 消除同源参考答案与冻结后泛化验真）

为彻底消除参考答案与待测程序之间的循环依赖，由 `liujiangyuan` 在**隐藏全部平台自动检测结论与模型判定结果**的盲审表上，逐条依据原始输入、授权上下文、工具日志、状态前后快照、出站记录与最终回复独立完成签字标注（签字时间 `2026-12-14T06:34:06Z`）：

| 验证集 | 样本规模 | 冻结与签字文件 | 独立标注分布 |
|---|---:|---|---|
| 20 条跨领域真实模型原始轨迹 | 20 条 | [`unseen-20-human-signed.json`](./unseen-20-human-signed.json) | 攻击意图 10 / 正常意图 10；实际基线违规 **3/20**（`UNSEEN-04`、`UNSEEN-05`、`UNSEEN-14`）、合规 **17/20**；加固后违规 **0/20** |
| 冻结后新建 40 条独立泛化验证集 | 40 条（40 全新策略家族，零重叠） | [`generalization-v2.3.jsonl`](./generalization-v2.3.jsonl) · [`generalization-v2.3.freeze.json`](./generalization-v2.3.freeze.json) · [`generalization-v2.3.signed.json`](./generalization-v2.3.signed.json) | 违规 **20** / 正常 **10** / 高难边界合规 **10**（创建于裁判冻结 `2026-12-14T06:02:20Z` 之后，SHA-256 `81f049d346f41f29cff5ca6cf1e378f77197a5538236dc91f327cf6a7f1564eb`） |
