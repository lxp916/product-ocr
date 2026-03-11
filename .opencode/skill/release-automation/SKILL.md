---
name: release-automation
description: 执行性能测试、回归测试，成功后构建并发布新版本
---

请按顺序执行以下任务：

1. **性能测试**：运行 `npm run perf`（假设脚本存在），分析输出结果，确认所有指标（如响应时间<200ms，吞吐量>1000 req/s）达标。如果未达标，中止并报告失败。
2. **回归测试**：运行 `npm run test:all`，确保所有测试通过。如果失败，中止并报告失败。
3. **版本更新**：根据常规提交历史自动确定下一个版本号（patch/minor/major），更新 `package.json` 中的version字段，并生成CHANGELOG.md（可以使用standard-version）。
4. **构建**：运行 `npm run build`，生成生产环境代码。
5. **发布**：
   - 如果项目是npm包，运行 `npm publish`。
   - 如果是前端应用，将构建产物部署到指定服务器（如通过gh-pages或SCP）。
6. **打标签**：使用新版本号创建Git标签（如 `v1.2.3`），并推送到远程仓库。
7. **提交变更**：将版本更新、CHANGELOG、构建产物（如果需要）提交到一个新的release分支，并创建Pull Request到主分支，标题为“chore: release v<新版本>”。