# 项目规则：商品详情页识别

## 程序需求
- 利用paddleOCR，用python写一个商品详情识别页面， 从中读取商品的详情信息，识别完毕之后，识别出来的内容在原目录下保存成*.md文件， 图片归档
- 使用paddleOCR 的NVIDIA GPU环境， 要求性能高又经济，技术兼容性高， 还具备未来可拓展性
- 多线程并发处理图片，提升性能
- 支持批量处理， 可以处理多个商品详情页
- 主要识别出来的内容的编码问题， 防止乱码， 统一使用utf-8编码
- 运行过程中， 显示处理进度， 包括当前处理的图片数， 成功数， 失败数等
- 运行完所有图片后， 打印处理结果， 包括成功数， 失败数， 处理时间等
- 性能要求
  - 处理能力：40-80张图片/秒
  - 日处理量：200万-500万张（24小时运行）
  - 准确率：95%+（商品图片场景）

## 要求
- 在根目录的docs目录下生成需求文档，项目设计文档， db文档，任务文档
- 数据库的生成文件
- 任务生成完毕之后，在Github中自动创建对应的Issue， 并将Issue关联到任务中
  - 每个Issue的标题为任务标题， 内容为任务描述， 依赖关系等
- 完成所有编码工作
- 编码完成后， 自动测试， 测试覆盖率要求90%+
- 考虑到会有多台机器的运行环境，使用docker化部署，所有运行环境在docker中，docker并在根目录下docker文件夹中创建docker-compose.yml，在宿主机的根目录下创建一个images目录， 映射到docker中
  - 宿主机是代码生产环境，容器是程序运行环境
  - MySQL数据库，独立一个容器，能够与主程序运行环境进行通信， 数据库文件映射到宿主机的根目录下的mysql目录中
  - 自动测试的时候， 商品识别程序从映射的目录中读取商品图片，显示测试进度
  - 如果需要安装paddleOCR相关组件，安装到容器中，将安装命令一起预设到docker-compose.yml中
- 自动发布：每次自动发布前做回归测试，并显示测试报告
  - 测试报告包括测试用例执行结果， 测试覆盖率， 测试时间等
  - 测试用例包括正常情况， 异常情况， 边界情况等
  - 测试用例的编写符合TDD（测试驱动开发）原则， 每个测试用例都对应一个功能点， 测试用例的编写要考虑到功能点的所有情况， 包括正常情况， 异常情况， 边界情况等， 每个测试用例都要覆盖到功能点的所有情况， 不能有遗漏。
  - 测试用例的执行要在docker容器中进行， 测试用例的执行要考虑到容器的环境， 包括容器的网络， 容器的存储等。


## 技术栈
- 使用paddleOCR
- 如有必要使用fastAPI，RESTfullAPI
- 编码符合面向对象
- 前端：Vue 3 + TypeScript + TailwindCSS
- 后端：Python + FastAPI  + MySQL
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
  - 数据库表：
    - `products`：商品表
      - `id`：商品ID（主键）
      - `name`：商品名称
      - `price`：商品价格
      - `description`：商品描述
      - `image_url`：商品图片URL
      - `created_at`：创建时间
      - `updated_at`：更新时间

## 文档要求
- 每个API端点必须在 `docs/api.md` 中记录。
- 数据库变更需更新 `DATABASE.md` 中的ER图和表结构。

## 任务分解
- 任务ID格式：`TASK-三位数字`（如 TASK-001）。
- 每个任务必须关联一个GitHub Issue。