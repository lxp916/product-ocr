---
name: github-task-creator
description: 根据TASKS.md中的任务列表在GitHub上创建对应的Issue
---

请执行以下步骤：

1. 读取项目根目录下的 `TASKS.md` 文件，解析所有状态为“待处理”且尚未关联Issue的任务。
2. 对于每个任务，使用GitHub CLI（`gh`）或OpenCode内置的GitHub API调用，在当前仓库中创建一个Issue，标题为任务标题，内容包含任务描述、依赖关系。
3. 记录每个新创建的Issue编号，并更新 `TASKS.md` 中对应任务的“关联Issue”列。
4. 提交更新后的 `TASKS.md` 到当前分支（如果分支不存在则创建新分支），并创建Pull Request，标题为“docs: 同步任务与Issue关联”。