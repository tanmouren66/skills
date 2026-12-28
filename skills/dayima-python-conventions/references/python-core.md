# Python 命名与注释

## 让业务操作一眼可识别

- 模块、函数、变量用 `snake_case`，类用 `PascalCase`，常量用 `UPPER_SNAKE_CASE`。命名能区分查询、校验、计算、生成、状态变更和外部动作，如 `get_account`、`validate_scope`、`claim_job`、`publish_job`。布尔值表达明确条件。
- 公开入参和返回值标注类型，标识符、业务枚举、金额和有时区时间使用项目约定的类型。金额与精确比率使用 `Decimal` 并落实舍入规则。状态值保持既有序列化协议。
- 数据库查询、服务调用和状态变更有独立业务含义时，先赋给能表达含义的变量，再分支或转换。简单字段读取、类型转换可内联。拆开表达式时保留短路、锁和事务顺序。
- 使用 UTF-8、四空格缩进和显式导入。按已有格式化配置分行，长条件按业务含义分组。不要为每条 SQL 或每个分支机械增加一个包装函数。

## 中文注释的粒度

| 位置 | 应说明什么 |
|---|---|
| 业务模块 | 负责哪类数据或动作、重要依赖、谁持有事务或生命周期 |
| 类、模型 | 对象用途、标识与状态语义。请求与响应模型优先用 `Field(description=...)` 同步生成接口说明 |
| 业务函数、私有辅助函数、异步任务 | 中文多行 docstring。说明关键输入的含义、成功结果、拒绝条件、调用方责任及影响，按实际需要取舍 |
| 业务字段 | 解释单位、时间范围、去重范围、空值含义、状态来源、敏感程度等。框架字段已有明确描述时不重复抄写 |
| 关键分支和 SQL | 为什么先加锁、何时允许重试、重复消息如何处理、缺失数据为何不能算零。注释放在相应逻辑前 |
| 测试 | 注释解释样本为何能覆盖目标缺陷。测试名描述行为与期望 |

只在多个连续业务阶段的顺序影响正确性时使用步骤式注释。避免“查询数据”“返回结果”“第一步判断是否为空”等逐句翻译。不要为简单标准库调用写长篇说明。

```python
class RetryJobRequest(BaseModel):
    """申请重试用户查看过的那一轮失败任务。

    前端回传页面加载时的版本，服务端据此识别过期操作。
    """

    run_id: int = Field(gt=0, description="原任务运行标识，重试沿用同一标识")
    generation: int = Field(ge=1, description="任务投递版本，区别于执行次数")


async def retry_job(request: RetryJobRequest, actor: Actor) -> JobReceipt:
    """重新投递授权范围内的失败任务。

    在同一事务内锁定任务、校验版本和登记待投递记录。
    其他人已经处理过时返回冲突，调用方刷新后再决定。
    """
    actor.check("job.retry")
    async with engine().begin() as db:
        job = await JobCrud(db).get_visible(actor, request.run_id, lock=True)
        if job is None:
            raise JobNotFound()
        # 先核对前端看到的版本，避免旧页面重试了后来再次失败的任务。
        if job.generation != request.generation or job.status != JobStatus.FAILED:
            raise JobChanged()
        return await schedule_retry(db, job)
```

示例中的 Crud、业务函数、异常及响应类型应替换为目标工程已有的约定。
