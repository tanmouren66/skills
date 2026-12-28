---
name: dayima-python-conventions
description: Apply Dayima engineering conventions when implementing or reviewing Python services, FastAPI routes, Pydantic schemas, entity-specific Crud classes, SQL, Redis serialization, transactions, background jobs, environment configuration or Chinese code documentation in Dayima projects. Use for Python backend design and refactoring, including API contract changes shared with frontend clients.
---

# Dayima Python Conventions

## 工作方式

1. 先读目标项目适用的 `AGENTS.md`、`pyproject.toml`、锁文件、相邻模块和调用方，确认 Python 版本、项目根目录、框架、配置加载方式与现有错误契约。
2. 延用仓库已选的工具和层次。uv 工程使用原有锁文件和项目环境，生成内容从源定义修改。不要为统一风格升级依赖或重写未涉及的模块。
3. 新增或修改业务代码时按 [Python 命名与注释](references/python-core.md) 编写，包括内部业务函数、数据模型和关键字段。
4. 有 HTTP 接口时按 [Web 接口](references/web.md) 同步处理后端、前端、流式订阅、示例及契约。Pydantic 实体、Crud、SQL、Redis、异步任务和环境配置按 [持久化与运行配置](references/persistence-and-runtime.md) 处理。
5. 按用户授权范围验证并说明结果。用户明确要求只开发不测试时，不启动服务、不运行测试、构建、检查或迁移。区分已编写的代码与实际执行过的操作。

## 共用规则

- 函数名使用动作和业务对象，保留明确的输入、输出及副作用。外部输入在边界做格式校验，可能变化的权限、版本和状态在实际操作时判断。
- 业务模块、类、公开接口、内部业务方法都要有可读的中文说明。用多行文档字符串写清用途、条件、结果和重要约束，行内注释解释原因、时序、例外或数据口径。避免逐行复述。
- 自有业务路由使用固定路径，默认不加版本前缀。个别接口升级时使用固定的末尾版本段，如 `GET /jobs/detail/v2`，保留原路径供旧调用方使用。
- 普通查询用 GET 和查询参数，需要请求体的复杂查询用 POST。新增、修改、删除、重试、审批等命令用 POST 和明确的请求体。禁止业务路径参数以及 PUT、PATCH、DELETE。
- 使用 Pydantic 和参数化 SQL 的服务，每个持久化实体对应一个 `XxxSchema` 和一个 `XxxCrud`。SQL 直接写在该 Crud 的方法中，避免引入泛型 CRUD 基类、独立 SQL 加载器或把查询散落到路由、业务服务和任务入口。
- Redis 业务缓存共用一个异步工具类，`set(key, value)` 和 `get(key, Schema)` 在内部完成编码和类型还原。普通值直接 `get(key)`，调用方无需独立的 JSON 方法。
- 保持业务规则在负责它的模块内。只为实际复用、清晰的业务概念或隔离复杂逻辑提取函数。优先直接、可读的实现。
- 在前后端分离的工程中，后端依赖、迁移配置、环境文件放在后端目录。敏感连接不写默认值，凭据通过不入库的配置或运行环境提供。
- 用户的明确约定优先。保留项目已证实的业务差异，避免把 Java 专用类、返回包装、某个 Python 项目的依赖或单个业务的规则扩展到所有项目。
