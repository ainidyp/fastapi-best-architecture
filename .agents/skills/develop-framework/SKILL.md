---
name: develop-framework
description: 开发或修改共享技术能力，包括应用装配、请求处理、配置、数据库、插件加载、任务执行机制和项目 CLI。
---

# 基础框架开发

根据需要提供或调整的技术能力，结合现有框架结构确定实现位置。多个模块共同依赖的技术行为由框架维护，业务数据和规则由所属应用维护。修改共享接口时，沿实际调用关系判断参数和返回值变化的影响。

## 选择实现位置

以下路径相对于 `backend/`。

| 工作 | 实现入口 |
| --- | --- |
| 公共函数、类型和依赖 | `common/` 下对应功能模块。普通函数可直接导入，依赖请求上下文的能力可用 FastAPI 依赖注入 |
| 注册 API 组件 | `core/registrar.py` 中的 `register_app()` 及各 `register_*` 函数 |
| 请求处理 | `middleware/` 实现中间件，`common/context.py` 提供请求上下文 `ctx` |
| 认证和权限 | `common/security/` 提供认证与授权依赖，`register_security()` 连接应用提供的用户读取方法 |
| 响应与异常 | `common/response/` 定义响应类型和序列化，`common/exception/` 定义异常与处理器 |
| 配置 | `core/conf.py` 的 `Settings` 声明配置，`check_env()` 处理环境差异 |
| 数据库及缓存 | `database/db.py` 管理引擎和会话工厂，`database/redis.py` 提供 Redis 客户端 |
| 日志与遥测 | `register_logger()` 配置日志，`register_metrics()` 挂载指标并接入 `common/observability/` |

## 应用装配与资源管理

`main.py` 准备插件依赖并调用 `register_app()`。需要在应用创建时接入的组件放在装配阶段，进程运行期间持有的资源由生命周期管理。

```mermaid
flowchart TD
    A["main.py"] --> B["register_app() 装配 FastAPI 组件"]
    B --> C["进入生命周期：core → plugin → tail"]
    C --> D["处理请求"]
    D --> E["退出生命周期：tail → plugin → core"]
```

**注册中间件**　在 `register_middleware(app)` 中调用 `app.add_middleware(ExampleMiddleware)`。后添加的中间件位于外层，请求从外向内进入，响应反向返回。仅部分接口需要的处理可挂在路由或路由组的 `dependencies` 上。

**注册路由**　`register_router()` 通过 `build_final_router()` 取得汇总路由。按项目约定使用唯一的路由名。当前 `utils/openapi.py` 只处理 `app.routes` 中直接可见的 `APIRoute`，嵌套路由可能不在重名检查和 `operation_id` 改写范围内。需要稳定的客户端操作标识时，在路由上显式指定 `operation_id`。

**注册生命周期**　用 `lifespan_manager.register` 注册异步上下文管理器。下面以提供 `aclose()` 的异步客户端为例。

```python
from contextlib import asynccontextmanager

from fastapi import FastAPI

from backend.common.lifespan import lifespan_manager


@lifespan_manager.register
@asynccontextmanager
async def example_lifespan(app: FastAPI):
    client = ExampleClient()
    try:
        yield {'example_client': client}
    finally:
        await client.aclose()
```

在应用装配时导入注册模块。默认阶段是 `core`，也可以用 `@lifespan_manager.register(stage=LifespanStage.tail)` 指定阶段。同阶段按注册顺序进入、逆序退出。返回的字典合并到 `app.state`，请求中通过 `request.app.state.example_client` 取用。Worker、Beat 和 CLI 在各自进程管理资源。

## 配置与数据访问

新增配置在 `Settings` 中声明字段，如 `EXAMPLE_TIMEOUT: int = 10`，通过 `settings.EXAMPLE_TIMEOUT` 读取。由部署提供的参数同步到相关环境模板。

- 已声明字段优先读取进程环境变量，再读 `backend/.env`。字段没有默认值时，`PluginSettingsSource` 还可以提供清单值。只在清单中声明的键可由 `backend/.env` 覆盖，进程环境变量不会自动覆盖它。
- `utils/dynamic_config.py` 的 `load_config` 更新当前进程的 `settings`。变更何时生效取决于组件何时重新读取配置。
- `CurrentSession` 注入读取会话。`CurrentSessionTransaction` 使用函数作用域的事务依赖，正常返回后提交，异常退出回滚。独立事务可用 `async_db_session.begin()`，指定数据源时传入 `source`，各会话独立提交。
- 缓存和限流 SDK 通过 `register_middleware()` 中的依赖覆盖复用 `redis_client`。调整连接管理时，从使用客户端的进程确定初始化与释放位置。

## 扩展其他运行入口

**插件机制**　`plugin/validator.py` 定义清单规则，`plugin/core.py` 负责发现和依赖排序。`plugin/router.py` 先注入扩展级路由，再汇总内置路由，最后挂载应用级路由。应用钩子在 `plugin/hooks.py` 装配，请求时的启停判断由 `PluginStatusChecker` 处理。

**任务机制**　`app/task/celery.py` 的 `init_celery()` 配置 Broker、结果后端和调度器，`find_task_packages()` 决定任务发现范围。Worker 的协程执行和上下文管理由 `app/task/tasks/base.py` 的 `TaskBase` 负责。Beat 调度由 `app/task/utils/schedulers.py` 的 `DatabaseScheduler` 负责。

**CLI**　在 `cli.py` 用 Cappa 命令类声明参数，用 `__call__` 执行操作，将命令类加入所属的 `cappa.Subcommands`。从仓库根目录用 `uv run fba <命令> --help` 查看参数。

## 验证变更

按所改能力的实际生效方式验证结果。请求处理通过相应接口验证，进程资源的创建与释放在生命周期的进入和退出阶段观察。

从仓库根目录运行 `uv run pytest <测试路径>`。收集 `backend/` 用例会装配应用并更新 Redis。测试库只覆盖 `get_db` 和 `get_db_transaction` 注入的会话，启动及直接使用 `async_db_session` 的路径仍可访问默认库。
