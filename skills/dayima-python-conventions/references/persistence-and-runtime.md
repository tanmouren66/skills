# Python 持久化与运行配置

## 工程与配置

- 前后端分离时，把后端工程文件、锁文件、环境配置、迁移入口和测试目录归入后端目录。路径从已知模块位置或显式配置根解析，启动目录改变后仍能读取同一配置。移动时同步 Docker 构建上下文、挂载、CLI、导入路径和部署文档。
- 新工程采用 uv 时，在后端目录固定 Python 版本并维护 `pyproject.toml` 和 `uv.lock`。已有工程保留原版本与工具，虚拟环境和开发机覆盖文件不入库。
- 多环境项目遵循现有命名。采用 `develop`、`test`、`product` 三环境时，明确选择规则和覆盖优先级，拒绝未知环境。数据库、Redis 和外部服务连接在共享样例中留空。缺配置时明确指出缺项，禁止静默改连其他环境。
- 导入模块时避免连接外部资源或执行数据库变更。迁移、初始化和创建账号应有独立的显式命令，写操作受实际授权约束。

## 数据库实体与 Crud

采用 Pydantic 和手写 SQL 的新模块按下表组织。已有工程使用其他持久化方案时保持其约定，除非用户明确要求改造。

| 位置 | 责任 |
|---|---|
| `schema.py` | 用 Pydantic 描述 `XxxSchema` 实体、请求及对外投影，区分内部字段和展示字段 |
| `crud.py` | 每个持久化实体对应一个独立的 `XxxCrud` 类，SQL 直接写在其方法内，同一模块可放多个类 |
| 业务服务 | 校验授权和状态，持有事务，串联多个实体的读写，决定缓存策略 |
| 路由及任务入口 | 处理协议、鉴权上下文和调度，调用业务服务或对应 Crud，避免重复写 SQL |
| 数据库基础设施 | 管理连接池、会话设置和就绪检查，建表、迁移、授权仍由专用入口负责 |

- 新建平台表优先采用数据库自增主键，关联列保持相同类型。确有跨库发号需求时再评估雪花 ID。请求追踪号、幂等键和登录凭证独立于表主键。向 JavaScript 传递 64 位主键时使用十进制字符串，避免数字精度损失。
- dayima-insight 的 PostgreSQL 业务表统一放在 `public`，物理表以 `iam_`、`ai_`、`ops_` 等模块名为前缀。实体和 Crud 按业务含义命名，例如 `public.iam_account` 对应 `AccountSchema` 与 `AccountCrud`。框架和扩展自管对象沿用其命名规则。
- Schema 只描述数据。Crud 接收调用方的数据库连接，不继承泛型 CRUD 基类，不依赖 ORM 实体生成 SQL，不引入独立 SQL 文件和加载器。接口入参、缓存对象和关联投影无需各自创建 Crud。
- 按业务动作命名方法，例如 `AccountCrud.lock_for_change` 和 `JobCrud.get_visible`。跨表查询归到主要业务实体，避免按表拼出多次往返。可在同一类内复用固定权限条件，不能让调用方提供 SQL 片段。
- 使用 `text()` 和命名参数绑定值。布尔判断、版本控制和行锁条件与实际读写语句一起维护。只选择需要的列，单条查询使用 `one_or_none()` 或 `one()` 明确数量约束，常规记录通过 `model_validate` 转成实体。统计与展示查询可以返回专用投影。
- SQLAlchemy 异步项目使用调用方传入的 `AsyncConnection`。只读操作用 `engine().connect()`，同一业务动作的多表写入用 `engine().begin()`。Crud 内不另开连接，不调用提交、回滚或关闭。加锁读取和后续变更使用同一连接。

```python
class AccountSchema(BaseModel):
    """当前账号的授权信息。普通读取不加载凭证。
    """

    id: int
    organisation: str
    policy_version: int


@dataclass(slots=True)
class AccountCrud:
    """账号数据访问，事务由调用方管理。
    """

    db: AsyncConnection

    async def lock_for_change(self, account_id: int) -> AccountSchema | None:
        """锁定目标账号，供业务层比对组织和授权版本。
        """
        result = await self.db.execute(text("""
            SELECT id, organisation, policy_version
            FROM public.iam_account WHERE id = :id FOR UPDATE
        """), {"id": account_id})
        row = result.mappings().one_or_none()
        return AccountSchema.model_validate(row) if row is not None else None
```

## Redis 业务缓存

- 共用 `RedisUtils` 管理连接、前缀、序列化和常用命令。业务层决定缓存对象、有效期、失效条件和降级行为。队列、锁、计数器遵循各自原生协议，不能复用对象缓存键。
- `set(key, value, expire=...)` 接收 JSON 原生值或 Pydantic 实体。字符串也统一编码，保证 `"123"`、`"false"` 和 `"null"` 读回时仍是字符串。时间和主键使用 Pydantic 的 JSON 表达，敏感字段在写入前排除。
- `get(key)` 自动反序列化成 JSON 原生值，`get(key, XxxSchema)` 直接校验并返回该类型的实体。业务侧无需 `json.dumps`、`json.loads`、`get_json` 或 `set_json`。批量读写采用相同的编码和缺失值约定。
- 未命中返回 `None`，命中判定使用 `is not None`，保留零、空字符串、空集合和 `False`。需要区分空值与缺失时优先定义明确的业务对象。连接故障、格式错误、实体校验失败均由上层决定是否回源，不要在公共工具内吞掉所有异常。
- 在读缓存前验证当前资源访问权。缓存键包含环境、用途、用户或组织、授权范围、策略版本及与结果相关的数据版本。不要缓存令牌、密码摘要或未授权明细。缓存可选时，未配置或访问故障不影响持久化结果展示。

```python
# 已校验访问范围，key 已包含本次任务和授权版本。
await client.set(key, summary, expire=300)
cached = await client.get(key, TaskSummary)
if cached is not None:
    return cached
```

## 事务与异步任务

- 业务事实和状态变更由所属服务校验。SQL 绑定业务值，动态表名、排序等标识符从固定映射选择。列表、详情、汇总与后台任务保持相同的数据范围。
- 使用上下文管理连接、事务和锁。区分“操作已登记”和“外部操作已完成”。需要可恢复投递时，将业务状态和待投递记录在同一事务提交，后台按标识领取。先说明可能重复的实际动作，再选择项目已有的去重机制。
- 跨进程传递持久化标识，避免携带数据库连接、用户令牌或用户明细。明确运行时授权、异常分类、有限重试、恢复条件和不可重复的副作用。异步代码避免直接执行阻塞 I/O，连接池与事件循环生命周期一致。
- 仅在确实需要恢复、回滚、转换业务异常或统一出口时捕获异常。日志使用请求 ID、运行 ID、阶段和稳定错误码，不写原始请求体、认证头、凭证或敏感业务明细。
