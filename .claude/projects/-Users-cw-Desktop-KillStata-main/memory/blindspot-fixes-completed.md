---
name: blindspot-fixes-completed
description: 2026-07-28 五个 Blindspot（3/4/5/6/9）已全部修复
metadata:
  type: project
---

五个结构性盲点已在 2026-07-28 全部修复完成：

- **B3**：`analysis-state.ts` 零测试 + 依赖反转。新增 `runtime/dataset-state.ts`，移出 5 个只读查询 + 6 个类型；`runtime/` 和 `session/` 不再导入 `@/tool/analysis-state`；补 facade 测试锁死 API。
- **B4**：`data-import.ts` God Module 拆分。从 1 个 2190 行文件拆为 3 个文件（`schema.ts`、`import-runner.ts`、`index.ts`）。
- **B5**：工具描述 `.txt` 与 zod schema 一致性测试。新增 17 个契约测试 + 5 个例外列表。
- **B6**：`.bak` 文件已不存在（前期已清理）。
- **B9**：环境变量统一注册。`ENV_DEFINITIONS` + 类型安全 `Env.get<K>()`；替换 `runtime-config.ts` 和 `heterogeneity-runner.ts` 中的 `process.env` 读取。

所有变更：typecheck 全绿（0 新增错误）、相关测试全 pass（26/26）。
