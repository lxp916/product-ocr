---
name: ui-generator
description: 根据设计文档生成UI组件代码
---

请按照以下步骤生成UI：
1. 阅读 `ARCHITECTURE.md` 中的UI设计部分。
2. 使用React + TypeScript + TailwindCSS生成组件。
3. 组件文件保存到 `src/components/` 目录，文件名使用PascalCase。
4. 为组件添加必要的Props类型定义和注释。
5. 如果涉及页面路由，更新 `src/App.tsx` 中的路由配置。