---
name: develop-framework
description: 开发或修改多个调用方共用的后端机制，如 FastAPI 装配、认证与会话、插件加载、任务执行、配置和 CLI。适用于改变框架提供的能力或其运行方式。
---

# 基础框架开发

从调用方需要获得的行为确定修改位置。比如修改一个插件的接口，在插件自己的路由中完成。让所有插件都能声明新的挂载方式，才会改变清单解析和宿主装配。

公共能力的设计先明确调用方式、返回的结果和生效时机。业务模块负责解释自己的数据和规则，框架维护调用方共同依赖的技术行为。

## 选择接入时机

应用从 `backend/main.py` 进入。`backend/core/registrar.py` 的 `register_app()` 创建 FastAPI 实例、装配组件并注册生命周期管理器。下图是 API 进程中的实际顺序。

```mermaid
flowchart TD
    A["导入 backend，发现模型"] --> B["main.py 检查必需插件并准备依赖"]
    B --> C["register_app 创建 FastAPI 实例"]
    C --> D["装配日志、认证、Socket.IO、静态文件、中间件和路由"]
    D --> E["注册分页、异常处理、插件 Hooks 及可选遥测"]
    E --> F["启动 core 资源"]
    F --> G["进入 plugin 和 tail 阶段"]
    G --> H["处理请求"]
    H --> I["退出 tail 和 plugin 阶段"]
    I --> J["退出 core，释放基础资源"]
```

- **导入**　`backend/__init__.py` 调用 `get_all_models()`，使 ORM 元数据可用于建表和迁移。`backend/core/conf.py` 在模块加载时创建全局 `settings`。导入 `backend.main` 还会准备插件依赖，装配路由时会更新 Redis 中的插件信息。阅读注册关系可以直接追踪源码。
- **装配**　路由、中间件、依赖覆盖和提供者在 `register_app()` 中接入。`register_router()` 挂载最终路由后检查名称唯一性，并用路由名简化 OpenAPI 操作标识。Socket.IO 由 `register_socket_app()` 挂载到 `/ws`。
- **启动和退出**　持有连接或常驻任务的组件用 `backend/common/lifespan.py` 的 `lifespan_manager.register` 注册异步上下文管理器。阶段按 `core → plugin → tail` 进入，同阶段按注册顺序进入，退出时逆序释放。上下文返回的字典会合并到 `app.state`。
- **请求**　每次请求都要使用的信息放在请求、依赖或请求上下文中。针对单个操作的准入条件由路由依赖表达，需要包围整个请求过程的行为由中间件承接。

`register_init()` 在核心阶段创建默认库缺失表、初始化 Redis、按需取得雪花节点，再启动操作日志消费者。退出时先排空日志队列，再释放节点、Redis 和数据库连接池。安排新资源时按这种依赖关系确定创建和释放位置。

## 让认证组件取得业务用户

HTTP 和 Socket.IO 都使用 `backend/common/security/jwt.py` 的 `jwt_authentication`。认证需要根据用户 ID 取得用户，Admin 掌握用户的读取和缓存规则。两者通过 `JwtUserProvider` 协作。

```mermaid
sequenceDiagram
    participant R as 应用装配
    participant J as JWT 组件
    participant U as Admin 用户服务
    participant C as HTTP 或 Socket.IO
    R->>J: 注册 user_service.get_jwt_user
    C->>J: jwt_authentication(token)
    J->>J: 解码并核对 Redis 会话
    J->>U: 调用已注册方法，传入 user_id
    U-->>J: 返回认证用户
    J-->>C: 返回用户并更新请求上下文
```

**调用约定**　JWT 组件只声明自己需要的属性和调用签名。关键字参数 `user_id` 是接口的一部分。

```python
class JwtUser(Protocol):
    is_superuser: bool


class JwtUserProvider(Protocol):
    async def __call__(self, *, user_id: int) -> JwtUser: ...
```

**实现与注册**　`backend/app/admin/service/user_service.py` 的 `get_jwt_user` 优先读用户缓存，未命中时取得数据库会话并加载用户。装配时在 `registrar.py` 连接这两个模块。

```python
def register_security() -> None:
    from backend.app.admin.service.user_service import user_service
    from backend.common.security.jwt import register_jwt_user_provider

    register_jwt_user_provider(user_service.get_jwt_user)
```

调整用户资料的读取规则时改提供方。认证组件需要额外资料时，按其实际用途扩展协议和提供方。修改令牌会话校验会同时影响 HTTP 和 Socket.IO，要从这两个入口观察新行为。只有提供者需要由装配层选择时，才需要这种注册关系。

## 请求处理与公共接口

**中间件顺序**　`register_middleware()` 后添加的中间件在外层。按代码显式添加的中间件看，普通 HTTP 请求依次经过可选 CORS、上下文、访问日志、国际化、认证、状态解析和操作日志，响应沿相反方向返回。例如要在认证错误中使用当前语言，国际化中间件需要在认证前处理请求。

**认证和权限**　`JwtAuthMiddleware.authenticate` 把认证结果交给 Starlette，`DependsJwtAuth` 在受保护的路由上要求登录。`TOKEN_REQUEST_UNDERLYING_SECURITY` 影响令牌错误是在中间件直接返回，还是暂存到 `ctx` 后由依赖抛出。角色菜单模式下，`RequestPermission` 先写入标识，`DependsRBAC` 再执行授权。对象范围由业务查询和写入条件落实。

**响应和异常**　`common/response/response_schema.py` 维护 `ResponseModel`、`ResponseSchemaModel[T]` 和 `response_base`。`MsgSpecJSONResponse` 负责序列化。`common/exception/exception_handler.py` 把异常转换为 HTTP 响应，并使用 `common/redaction.py` 处理敏感输入。HTTP 状态、响应体中的 `code` 和错误详情分别反映不同的契约。

## 配置、数据库和缓存

| 要改变的行为 | 接入位置与生效方式 |
| --- | --- |
| 增加配置 | 在 `backend/core/conf.py` 定义 Settings 字段。进程环境变量、`backend/.env`、`PluginSettingsSource` 按优先级取值。缺少环境文件时从 `backend/.env.example` 复制。由部署提供的值同步到使用该配置的模板 |
| 环境差异 | `check_env()` 在生产环境关闭 OpenAPI 和内置静态文件、指定 RabbitMQ 并启用遥测。插件配置源过滤已有默认值的同名字段 |
| 运行中改变配置 | `backend/utils/dynamic_config.py` 的 `load_config` 按映射更新当前进程的 `settings`。后续调用可读取新值，已经用旧值构造的实例及其他进程有各自的生效时机 |
| 调整连接与会话 | `backend/database/db.py` 建立异步引擎和会话工厂。`DATABASE_SOURCES` 注册额外数据源，`async_db_session.begin(source=source_name)` 使用指定库的独立事务 |
| 调整 Redis 能力 | `backend/database/redis.py` 管理 `RedisCli` 及连接池。`register_middleware()` 通过依赖覆盖让缓存和限流 SDK 复用项目客户端，限流行为见 `backend/common/limiter.py` |

请求读取使用 `CurrentSession`。写入的 `CurrentSessionTransaction` 通过 `Depends(get_db_transaction, scope='function')` 管理事务，函数正常结束后提交，异常退出回滚。直接返回失败响应仍是正常退出。`flush()` 可以让本次事务读到待写入的数据，其他会话的可见性取决于提交。修改会话机制时，区分路由注入和直接使用工厂的调用方式。

## 扩展其他运行机制

### 插件框架

清单由 `backend/plugin/validator.py` 解析校验，`core.py` 发现包、解析配置并维护插件信息。`router.py` 中的 `build_final_router()` 先注入扩展级接口，再导入 `backend.app.router`，最后挂载应用级接口。能力型插件提供内部调用。

运行期间 `PluginStatusChecker` 按请求读取启停状态。应用 Hooks 由 `hooks.py` 在装配时选取已启用的扩展级和应用级插件。Worker 发现任务时单独选择带 `tasks.py` 的启用插件。改变某个入口的可用性时，从实际读取状态的位置接入。

### Worker 与 Beat

`backend/app/task/celery.py` 的 `init_celery()` 选择 Broker、PostgreSQL 结果后端、任务基类和调度器。`find_task_packages()` 发现内置任务包和插件根目录任务。

- Worker 的 `tasks/base.py` 用 `TaskBase` 包装任务和回调，遇到可等待结果时由 `run_await` 执行。协程执行期间维护 Celery 的任务栈与请求栈。调整上下文隔离时，在实际 gevent Worker 中并发执行任务，观察每个任务读到的请求 ID。
- Beat 的 `utils/schedulers.py` 用 `DatabaseScheduler` 同步代码计划和数据库计划。调度问题从计划来源和投递时点定位。任务实际操作的对象与规则由相应业务模块维护。

### CLI 与可观测性

`pyproject.toml` 将 `fba` 指向 `backend.cli:main`。在 `backend/cli.py` 中用 Cappa 命令类声明输入，`__call__` 执行操作，挂入所属的 `cappa.Subcommands`。例如 `Revision` 组织迁移参数，`run_alembic` 负责以项目根目录启动 Alembic。用 `uv run fba <命令> --help` 查看实际提供的参数。

API 在 `register_logger()` 接入日志，`register_metrics()` 挂载指标并初始化 OpenTelemetry 及插件遥测。Celery 有独立的 `init_celery_tracing`。Worker、Beat 和 CLI 使用各自进程的资源，API 的 lifespan 只管理 API 进程。

## 从调用方验证变化

按变更选择能直接表现差异的入口。例如调整错误响应时，用相同请求观察 HTTP 状态和响应字段。调整启动资源时，进入和退出应用生命周期才能观察实际创建和释放。

从根目录运行 `uv run pytest <测试路径>`。`backend/` 下收集用例会装配应用并更新 Redis 插件信息。测试库只覆盖 `get_db`、`get_db_transaction` 注入的会话，启动和直接使用 `async_db_session` 的代码仍可访问默认库。运行前选用可供测试的数据库和 Redis。
