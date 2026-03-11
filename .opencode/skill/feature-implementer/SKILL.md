---
name: feature-implementer
description: 根据Issue描述和TASKS.md实现具体功能
---

当在GitHub Issue中被调用时（如通过 `/opencode implement` 评论），请执行：

1. 解析当前Issue编号，从 `TASKS.md` 中找到v对应的任务描述和依赖。
2. 基于最新的主分支创建一个新的功能分支：`feature/<issue-id>-<简短描述>`。
3. 根据任务描述和相关设计文档（`ARCHITECTURE.md`、`DATABASE.md`）实现代码。
4. 为新功能编写单元测试（如果尚未存在）。
5. 运行 `npm test` 确保测试通过。
6. 提交所有更改，提交信息格式：`feat: 完成Issue #<issue-id> 描述`。
7. 推送分支到远程仓库，并创建一个Pull Request，PR描述自动总结变更内容，并链接到原始Issue。