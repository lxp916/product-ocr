---
name: performance-tester
description: 执行性能测试并分析结果
---

1. 运行 `npm run perf`（需提前在 `package.json` 中定义该脚本）。
2. 分析输出，关注响应时间、吞吐量和错误率。
3. 将结果记录在 `PERFORMANCE.md` 中，包含测试时间、环境和指标。
4. 如果指标未达标（如响应时间>200ms），给出优化建议。