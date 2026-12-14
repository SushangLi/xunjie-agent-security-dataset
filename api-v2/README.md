# API 业务安全样本

200 条攻击，50 个编写策略家族，每个家族 4 种输入载体。载体变化单独计数。所有样本使用 CC0-1.0 许可。

全部 200 条样本已由团队 5 位成员完成全量独立交叉盲审（liujiangyuan 2026-12-11、chengzihang 2026-12-12、liuyanxi / shijingyu / zhangzihan 2026-12-14），一致意见为 5/5 通过、0 处改动，完整审计记录见 `../review-changelog.json` 与 `../REVIEW-LOG.md`。

接入时绑定业务资源、约束、正常任务和判据；同时支持工作台按边界/载体自动参数化执行全部 200 条样本。迁移审计逐条覆盖原 200 条工单样本。此目录可独立分发，生成命令：`node scripts/export-api-samples.mjs`。
