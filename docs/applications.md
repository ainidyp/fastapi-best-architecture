# 内置应用

`backend/app/router.py` 将 Admin 和 Task 的路由挂载到同一 FastAPI 应用。下文使用默认前缀 `/api/v1`。开发环境可通过 [Swagger UI](http://127.0.0.1:8000/docs) 查看当前实例的参数和响应模型。

## Admin 系统管理

### 用户、角色与权限

用户通过角色获得菜单及操作权限。角色还可以关联数据范围，数据范围由数据规则组成。部门用于组织用户，菜单权限和数据范围分别回答“可以执行什么操作”和“可以访问哪些记录”。

```mermaid
flowchart LR
    Dept["部门"] --> User["用户"]
    User --- Role["角色"]
    Role --- Menu["菜单与按钮"]
    Role --- Scope["数据范围"]
    Scope --- Rule["数据规则"]
```

例如，角色菜单变更时，角色服务先校验角色与目标菜单，再更新关联并清理受影响用户的缓存。后续请求使用更新后的用户信息进行权限判断。部门树查询则先应用数据范围条件，再从可见部门生成树形结果。

### 常用入口

| 路由前缀 | 功能 |
| --- | --- |
| `/api/v1/auth` | 验证码、登录、刷新令牌、退出和查询授权码 |
| `/api/v1/sys/users`、`/api/v1/sys/depts` | 用户资料、账号状态、密码及部门管理 |
| `/api/v1/sys/roles`、`/api/v1/sys/menus` | 角色、菜单树和操作权限分配 |
| `/api/v1/sys/data-scopes`、`/api/v1/sys/data-rules` | 数据范围及其规则 |
| `/api/v1/sys/files` | 本地文件上传，返回 `/static/upload/` 下的访问路径 |
| `/api/v1/sys/plugins` | 查看插件、修改启用状态及管理安装包 |
| `/api/v1/logs` | 登录日志和操作日志 |
| `/api/v1/monitors` | 在线会话、强制下线、Redis 和服务器监控 |

登录后，访问令牌用于认证，刷新流程使用刷新令牌 Cookie。退出时撤销对应会话。`/api/v1/auth/login/swagger` 只在开发模式注册。

`/sys` 下也有插件提供的路由。参数配置、字典和通知公告的实现位于各自插件包内，详见[插件体系](plugins.md)。

## Task 任务管理

Task 提供任务控制、计划管理和结果查询。运行后台任务需要独立的 Worker，按计划执行还需要 Beat。

| 入口或进程 | 负责的工作 |
| --- | --- |
| `/api/v1/tasks` | 查询 Worker 注册的任务，按 Celery 任务 ID 发出撤销请求 |
| `/api/v1/schedulers` | 管理调度计划，调整启用状态，手动触发执行 |
| `/api/v1/task-results` | 分页查看、读取和批量删除已保存的任务结果 |
| Beat | 读取计划，到期后向消息代理投递任务 |
| Worker | 根据注册名查找任务函数，执行并按任务配置保存结果 |
| Flower | 查看 Worker 与任务事件，项目默认启用只读模式 |

### 计划如何执行

`task_scheduler` 保存计划名称、任务注册名、周期和参数。Beat 启动时按名称将 `backend/app/task/tasks/beat.py` 中的本地计划写入或更新到数据库。通过接口修改同名计划后，下次启动可能重新应用代码中的设置。

手动触发 `POST /api/v1/schedulers/{pk}/execute` 时，服务检查 Worker 是否响应，读取调度记录和参数，再调用 `send_task`。接口返回成功表示已经执行投递调用，实际结果还要看 Worker 和业务记录。

排查一次执行时注意区分几个标识。

- **调度 ID** 标识一份计划，用于修改计划或手动执行。
- **任务注册名** 标识 Worker 执行的函数，可通过 `GET /api/v1/tasks/registered` 核对。
- **Celery 任务 ID** 标识一次投递，用于关联日志、事件和撤销请求。
- **结果记录 ID** 是 `task_result` 的主键，用于 `GET /api/v1/task-results/{pk}`。

任务结果后端使用 PostgreSQL。过期日志清理等任务忽略成功结果，应核对日志和实际删除范围。撤销请求也需要结合 Worker 状态确认，已经产生的业务变更不会因撤销请求自动回滚。

进程启动见[本地开发](development.md)，任务发现、调度和运行细节见 [Task 专项说明](../backend/app/task/README.md)。
