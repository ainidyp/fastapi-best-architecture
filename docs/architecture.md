# 整体架构

FastAPI Best Architecture 是一个模块化单体后端。内置应用和插件共享一个 FastAPI 实例，业务模块可以在进程内直接调用。需要后台执行的工作由 Celery Worker 处理，定时任务由 Beat 投递。API、Worker 和 Beat 使用同一套项目代码，各自管理运行资源。

## 运行结构

```mermaid
flowchart LR
    Client["客户端"] -->|HTTP| API["FastAPI"]
    Client <-->|Socket.IO| API
    subgraph Server["API 进程"]
        API --> Admin["Admin 系统管理"]
        API --> Task["Task 任务管理"]
        API --> Plugins["插件路由"]
        Admin --> DB["数据库会话"]
        Task --> DB
        Plugins --> DB
    end
    DB --> PG[("PostgreSQL")]
    API --> Cache[("Redis 会话与缓存")]
    Task -->|手动执行| Broker["消息代理"]
    Beat["Celery Beat"] -->|读取与同步计划| PG
    Beat -->|定时投递| Broker
    Broker --> Worker["Celery Worker"]
    Worker -->|业务读写与任务结果| PG
```

Celery 支持 Redis 和 RabbitMQ 作为消息代理。开发模式下由 `CELERY_BROKER` 选择，框架默认使用 Redis，仓库的 Compose 配置模板指定 RabbitMQ。生产模式下框架强制使用 RabbitMQ。

通过 Compose 部署时，Nginx 在同一端口提供前端页面、API、Socket.IO、上传文件和 Flower 的访问入口，详见[部署与运行](deployment.md)。

## 源码布局

| 位置 | 主要职责 |
| --- | --- |
| `backend/main.py`、`backend/core/` | 准备插件、加载配置、创建和装配应用 |
| `backend/app/` | 内置应用及其路由汇总 |
| `backend/plugin/` | 插件发现、校验、装配和各插件实现 |
| `backend/common/`、`backend/middleware/` | 公共类型、认证、响应、请求上下文和日志 |
| `backend/database/` | PostgreSQL 引擎、会话工厂及 Redis 客户端 |
| `backend/alembic/`、`backend/sql/` | 数据库结构迁移和初始数据 |
| `backend/cli.py` | `fba` 命令入口 |
| `front/` | 独立前端项目的编译产物，供 Nginx 只读挂载 |
| `deploy/` | 应用运行配置、Supervisor 进程配置、Nginx 代理和 Alloy 采集配置 |

## 一次请求如何执行

以 `GET /api/v1/sys/roles?status=1` 为例。路由接收查询参数，验证登录身份并注入数据库会话。Service 将名称和状态交给 DAO 构造查询，再由分页器执行，最后返回角色列表和总数。

```mermaid
sequenceDiagram
    participant C as 调用方
    participant R as 角色路由
    participant S as RoleService
    participant D as CRUDRole
    participant P as 分页器
    participant DB as PostgreSQL
    C->>R: GET /api/v1/sys/roles?status=1
    R->>S: get_list(db, name, status)
    S->>D: get_select(name, status)
    D-->>S: 查询表达式
    S->>P: paging_data(db, statement)
    P->>DB: 查询数量和当前页
    DB-->>P: 查询结果
    P-->>S: 分页数据
    S-->>R: 分页数据
    R-->>C: code、msg、data
```

在这条路径中，Schema 定义参数和公开字段，ORM 模型描述表结构。涉及写入时，入口可以通过事务依赖让多个数据操作共同提交。详见[基础框架](framework.md)。

## 一项定时任务如何完成

以清理过期操作日志为例。Beat 同步本地计划并按数据库里的有效计划调度。到达执行时间后，Worker 从消息代理收到任务，创建独立事务，调用 Admin 的日志服务。日志服务根据保留天数和批量上限删除一批过期记录。

调度计划决定何时运行，Admin 维护日志保留规则。该任务忽略成功返回值，确认清理效果时需要查看日志数据和执行记录。详见[内置应用](applications.md)。

## 应用和插件如何协作

内置应用由 `backend/app/router.py` 汇总。插件可以向已有应用的路由组扩展接口，也可以导出自己的路由。两种方式都由同一个 API 进程提供服务。例如，参数配置插件的接口位于 `/api/v1/sys/configs`，其业务代码仍由插件维护。详见[插件体系](plugins.md)。
