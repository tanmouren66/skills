# Python Web 接口

## 路径与参数

业务接口默认不带版本号。单个接口需要升级时，在原路径末尾追加固定版本段。例如，`GET /jobs/detail` 的下一版本可使用 `GET /jobs/detail/v2`，其他接口路径保持不变。

自有业务 API 使用固定路径，业务 ID、编码等不得嵌入路径段。普通只读查询不携带请求体。复杂条件需要嵌套结构、大量筛选项或请求体时使用 POST 查询。带请求体的业务操作统一用具名请求模型。

| 业务操作 | 请求 | 传参方式 |
|---|---|---|
| 查看详情 | `GET /jobs/detail` | `run_id` 放入查询参数 |
| 列表筛选 | `GET /jobs` | `status`、`page` 等查询参数 |
| 订阅进度 | `GET /jobs/events` | `run_id`、`after` 查询参数，断线重连可用 `Last-Event-ID` |
| 复杂条件查询 | `POST /jobs/search` | JSON 请求体承载多组条件，保持只读语义 |
| 创建任务 | `POST /jobs` | JSON 请求体 |
| 修改账号 | `POST /accounts/update` | `account_id` 与版本、修改项同在 JSON 请求体 |
| 删除、重试、审批 | `POST /jobs/retry` 等固定动作路径 | 标识和命令参数同在 JSON 请求体 |

```python
@router.get("/detail")
async def get_job(run_id: UUID, actor: Current):
    """读取授权范围内的任务详情。

    运行标识来自查询参数，组织和业务域由登录态确定。
    """
    return await jobs.get_visible_job(actor, run_id)


@router.post("/retry", status_code=202)
async def retry_job(request: RetryJobRequest, actor: Current):
    """受理任务重试并返回原运行标识。

    受理成功表示已登记，最终结果通过任务详情或进度流读取。
    """
    return await jobs.retry_job(request, actor)
```

## 契约与错误

- 新增 FastAPI 业务入口只用 `@router.get`、`@router.post`。GET 通过类型与 `Query` 描述查询参数。POST 使用请求模型承载业务参数，避免把裸标量误绑定成查询参数。鉴权信息、幂等键和追踪 ID 按协议使用 Cookie 或请求头。
- 路由名与业务动作一致，沿用项目的响应类型和异常映射。异步受理返回可追踪的标识。区分不可见、状态冲突、参数不合法和上游不可用。响应不得回显敏感输入。
- 接口变更需要同步客户端、路由守卫、订阅地址、任务回调、契约用例和设计文档。区分自有 API 和第三方要求的请求方法或固定协议，不擅自修改外部协议。
- 前端通过参数对象或 `URLSearchParams` 编码。隐藏入口只能改善交互，最终在服务端按当前身份和目标资源重新授权。
