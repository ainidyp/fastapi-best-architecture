# 基础框架

## 从启动到退出

`uv run fba run` 由 Granian 加载 `backend.main:app`。应用装配与进程启动分别完成以下工作。

| 时机 | 主要行为 |
| --- | --- |
| 导入 `backend` | 发现内置应用和插件导出的 ORM 模型及关联表 |
| 导入 `backend.main` | 检查必需插件，按插件的 `requirements.txt` 准备依赖，调用 `register_app()` |
| 装配 FastAPI | 注册认证、Socket.IO、静态文件、中间件、路由、分页、异常处理和插件钩子。解析插件时访问 Redis 并更新插件信息 |
| 进入应用生命周期 | 创建默认库缺失的表，初始化共享 Redis 客户端、所需的雪花 ID 节点和操作日志消费者 |
| 退出应用生命周期 | 排空并停止操作日志消费者，释放雪花节点、Redis 连接和数据库连接池 |

`backend/common/lifespan.py` 按 `core → plugin → tail` 进入各阶段，退出时按相反顺序释放资源。独立运行的 Worker、Beat 和 CLI 命令有各自的进程入口。

## 配置来源

`backend/core/conf.py` 中的 Settings 使用区分大小写的配置键。加载时优先读取进程环境变量，其次是 `backend/.env`，再读取插件配置源提供的值。本地文件缺失时，`get_settings()` 会复制 `backend/.env.example`。

插件的 `[settings]` 可以为尚无默认值的字段提供值。若 Settings 已为字段声明默认值，插件配置源会过滤同名项。`ENVIRONMENT=prod` 还会强制选择 RabbitMQ、启用遥测并关闭 OpenAPI。

运行时参数由实际调用方按需加载。例如登录和密码安全配置通过 `backend/utils/dynamic_config.py` 读取参数配置插件中的数据。加载器更新当前进程的 `settings`。本次未赋值的字段保留已有值。启动时创建的连接、路由及其他进程不会因此自动重新初始化。

## 请求、身份与权限

`backend/core/registrar.py` 中的 `register_middleware()` 组合请求上下文、访问日志、国际化、认证、状态和操作日志等中间件。启用跨域配置时还会注册 CORS。请求进入时外层中间件先执行，响应返回时次序相反。

- **身份**　认证中间件处理 JWT。令牌验证涉及 Redis 中的会话状态，用户信息由注册的用户提供方读取。`DependsJwtAuth` 要求登录，`CurrentToken` 同时提供令牌值。
- **操作权限**　`DependsSuperUser` 限定超级管理员。默认菜单权限模式下，`RequestPermission` 先写入当前操作的权限码，再由 `DependsRBAC` 根据用户身份、角色和菜单做出判断。
- **数据范围**　使用数据规则的接口可以通过 `DataPermissionFilter` 获得查询条件。以部门树为例，查询先限定可见记录，再将结果组织成树。具体范围取决于该接口采用的依赖和业务查询。
- **限流**　需要限制调用频率的路由通过 `rate_limit` 声明规则，使用项目注入的 Redis 后端。

## 数据库会话与 Redis

`backend/database/db.py` 使用 SQLAlchemy 异步引擎连接 PostgreSQL。`DATABASE_SCHEMA` 在连接 URL 中用作数据库名。`DATABASE_SOURCES` 可注册其他数据源，各会话独立管理事务。

| 入口 | 用途 |
| --- | --- |
| `CurrentSession` | 请求内使用默认库会话，常用于查询 |
| `CurrentSessionTransaction` | 请求内共享事务，路由函数正常结束后提交，异常退出时回滚 |
| `async_db_session()` | 在任务、命令等入口创建会话 |
| `async_db_session.begin(source=...)` | 在指定数据源中开启事务，省略参数时使用默认库 |

事务依赖使用 `scope='function'`。直接返回带失败码的响应仍然属于正常返回。会话工厂关闭自动 flush，需要在当前事务中读取尚未写入的变更时可显式 flush。其他进程需要在提交后读取。

Redis 还用于令牌与用户缓存、插件状态、限流和调度锁。作为开发环境的 Celery 消息代理时，使用 `CELERY_BROKER_REDIS_DATABASE` 指定的逻辑库。

## 数据契约与响应

路由挂载后，框架检查路由名称唯一性并整理 OpenAPI 的 operationId。常规 JSON 接口使用 `ResponseModel` 或 `ResponseSchemaModel[T]`，响应字段为 `code`、`msg` 和 `data`。排查请求结果时分别查看 HTTP 状态码和响应体中的 `code`。统一异常处理器负责转换输入校验错误、业务异常和系统错误。

`SchemaBase` 处理项目时间格式。雪花 ID 模式下，启用 `from_attributes` 的模型会将 `id` 输出为字符串。关联字段及 ID 数组的实际类型取决于各自的声明和序列化逻辑。

页码分页使用 `page` 和 `size`，默认每页 20 条，返回 `items`、`total` 等信息。游标分页通过 `next_cursor` 和 `has_more` 指示后续读取方式。

## 日志、语言和实时消息

- 国际化中间件读取 `Accept-Language`，默认语言为 `zh-CN`，语言资源位于 `backend/locale/`。
- 访问日志记录请求处理情况，操作日志通过队列交给后台消费者处理，登录日志由认证流程产生。后台日志保留和清理由[内置应用](applications.md)负责。
- Socket.IO 应用挂载于 `/ws`。任务开始、成功和失败等通知可用于实时展示，最终状态还可结合任务结果和业务记录核对。
- 启用遥测后，API 挂载指标端点并初始化 OpenTelemetry，Worker 独立初始化追踪。容器内的采集与转发见[部署与运行](deployment.md)。
