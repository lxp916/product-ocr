# 项目规则：商品详情页识别

## 技术栈
- 前端：Vue 3 + TypeScript + TailwindCSS
- 后端：Python + FastAPI  + PostgreSQL
- 测试：Jest + Vue Testing Library
- 后端使用 pytest

## 代码规范
- 代码命名规则：小驼峰
  - 组件：`myComponent.vue`
  - 视图：`myView.vue`
  - 路由：`myRoute`
  - 状态管理：`myState`
  - 工具函数：`myFunction`
  - API服务：`myService`
  - TypeScript类型定义：`MyType`
  - 常量定义：`MY_CONSTANT`
- 代码风格：使用Airbnb JavaScript Style Guide。
- 代码格式化：使用Prettier格式化所有代码。
- 前端代码目录结构：
  - `src/components`：Vue组件
  - `src/views`：页面视图
  - `src/router`：路由配置
  - `src/store`：Vuex状态管理
  - `src/utils`：工具函数
  - `src/services`：API服务
  - `src/types`：TypeScript类型定义
  - `src/constants`：常量定义
  - `src/assets`：静态资源（如图片、字体）
- 后端代码三层结构（Model-View-Controller模式,应用表示层,商业逻辑层,数据访问层）目录结构：
  - `app`：FastAPI应用主目录
  - `app/models`：数据库模型（如 `user`、`task`）
  - `app/services`：服务层（如业务逻辑）
  - `app/repositories`：仓库层（如数据库操作）
  - `app/routes`：API路由
  - `app/utils`：工具函数
  - `app/tests`：测试目录
    - `app/tests/unit`：单元测试
    - `app/tests/integration`：集成测试
    - `app/tests/end2end`：端到端测试

- 使用函数式组件和Hooks，避免类组件。
- 后端API路由遵循RESTful风格，路径使用kebab-case。
- 数据库模型命名使用单数形式（如 `user`、`task`）。
- 数据库字段命名使用snake_case（如 `user_id`、`task_name`）。
- 数据库字段类型：
  - 整数：`Integer`
  - 字符串：`String`（最大长度255）
  - 文本：`Text`
  - 时间戳：`Timestamp`（自动记录创建时间和更新时间）
  - 枚举：`Enum`（如任务状态：`pending`、`completed`）



## 文档要求
- 每个API端点必须在 `docs/api.md` 中记录。
- 数据库变更需更新 `DATABASE.md` 中的ER图和表结构。

## 任务分解
- 任务ID格式：`TASK-三位数字`（如 TASK-001）。
- 每个任务必须关联一个GitHub Issue。