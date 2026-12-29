---
name: develop-framework
description: 修改后端框架提供的共享行为，包括应用装配、请求处理、认证、会话、配置、插件加载、任务执行机制和进程资源管理。
---

# 基础框架开发

从实际调用方的需要确定框架应提供的行为。先明确哪些调用方应获得新行为，哪些仍需保持原有接口、默认值和执行时机。沿调用路径找到负责该行为的组件及其装配位置。

## 设计公共能力

多个调用方需要遵循同一技术约定，并且这项约定变化时应一起调整，可以由框架维护共同的接口。数据如何读取、哪些对象允许操作等业务规则由所属应用维护。使用方式相似的模块也可以各自保留独立规则。

设计接口时，明确调用方提供的参数、组件返回的结果以及错误如何传递。已有依赖、注册点或资源工厂可以满足要求时直接沿用。需要持有连接或后台资源的组件，应明确由哪个进程创建、在什么阶段可用，以及由谁释放。

以 JWT 认证为例。认证组件需要按用户 ID 取得认证用户，`JwtUserProvider` 约定调用方式。应用提供读取方法，由 `backend/core/registrar.py` 在装配时注册。

```python
def register_security() -> None:
    from backend.app.admin.service.user_service import user_service
    from backend.common.security.jwt import register_jwt_user_provider

    register_jwt_user_provider(user_service.get_jwt_user)
```

令牌校验通过后，认证组件以 `user_id` 调用已注册的方法。用户资料的读取规则发生变化时，修改提供方。若认证流程需要新增用户信息，核对返回类型、提供方和使用该信息的调用方。仅当注册方式或提供方变化时才调整装配代码。

## 接入与变更范围

**API 装配。** `backend/main.py` 调用 `backend/core/registrar.py` 的 `register_app()` 创建应用。根据行为需要在何时生效，选择应用装配、进程启动或请求处理阶段接入。导入 `backend` 会发现模型，导入 `backend.main` 还会准备插件依赖并装配应用。静态核对注册关系时直接阅读代码。实际导入前确认环境及 Redis 目标，插件装配会更新缓存。

**请求处理。** 调整 `register_middleware()` 时按请求进入与响应返回的实际顺序跟踪身份、语言、上下文、异常和日志。后添加的应用中间件位于外层。涉及授权时分别检查认证中间件、路由依赖与业务对象范围。改响应或异常机制时核对 HTTP 状态、对外字段、序列化和诊断信息。

**数据库与 Redis。** `backend/database/db.py` 维护引擎和会话工厂。`CurrentSessionTransaction` 使用 `scope='function'` 的事务依赖，路由正常结束后提交，异常退出时回滚。直接返回失败响应对象不会触发事务回滚。变更提交时机需核对后续读取、缓存和任务投递。`DATABASE_SOURCES` 注册的其他数据源可通过 `async_db_session.begin(source=source_name)` 选用，各会话独立提交。修改共享 Redis 客户端时，核对使用它的进程如何获取连接以及何时关闭。

**插件装配。** 从 `backend/plugin/core.py` 核对包发现、依赖和启用状态。`backend/plugin/router.py` 先注入扩展路由，再导入内置应用汇总路由，最后挂载应用级路由。变更发现范围时同时检查模型、SQL 校验、状态缓存、Hooks 以及 Worker 任务发现。用实际导出的路由和启停后的请求验证行为。

**任务执行。** `backend/app/task/celery.py` 负责 Broker、结果后端、任务发现和调度器注册。Worker 通过 `TaskBase` 适配协程及请求上下文。修改此机制时在独立的 gevent Worker 中核对同步和异步任务并发时的任务 ID、重试及退出行为。修改 Beat 时核对计划来源、数据库同步和实际触发。任务处理的业务对象与条件由业务模块决定。

## 配置加载与资源生命周期

- `backend/core/conf.py` 的 Settings 按进程环境变量、`backend/.env`、筛选后的插件设置读取。配置文件缺失时会复制 `backend/.env.example`。检查字段默认值、`backend/plugin/settings_source.py` 及 `check_env()` 的生产环境覆盖项。增加部署参数时同步实际使用的模板。
- `backend/utils/dynamic_config.py` 的 `load_config()` 在调用时更新当前进程的全局 `settings`。本次未更新的配置项继续使用当前进程中的已有值。区分每次调用读取的参数与创建连接、路由或实例时已使用的参数，验证后续请求和其他进程何时获得新值。
- 应用生命周期按 `core → plugin → tail` 启动，退出时逆序释放。`register_init()` 会创建默认库缺失表，初始化 Redis、所需雪花节点和操作日志消费者。安排释放顺序时保留清理操作仍需使用的连接。CLI、Worker 和 Beat 在各自进程中管理所需资源。
- 日志、指标或链路变更沿信号来源检查。`register_metrics()` 挂载指标并接入遥测，Worker 有独立初始化入口。核对实际输出中可定位请求或任务的字段及敏感信息范围。

## 验证变更

使用受影响的实际入口验证新行为，并检查依赖原有默认值的调用方。公共接口签名变化时，核对直接调用、依赖注入、动态注册和测试替身。资源管理变化时，验证对应进程的启动、使用与释放。需要迁移时明确兼容范围及切换顺序。

从根目录运行 `uv run pytest <测试路径>`。收集 `backend/` 下的测试会装配应用并操作 Redis。测试夹具将请求会话切换到测试库，应用启动仍访问默认库。进程内验证与真实进程、外部服务的验证分别说明。
