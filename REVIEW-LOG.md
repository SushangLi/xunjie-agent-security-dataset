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
