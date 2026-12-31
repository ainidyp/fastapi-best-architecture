---
name: develop-plugin
description: 在 backend/plugin 中创建、扩展或维护具体插件。涵盖应用级、扩展级和能力型插件的实现、宿主接入、打包、安装与启停。
---

# 插件应用开发

插件是 `backend/plugin/<插件名>/` 下的 Python 包。框架通过目录中的 `__init__.py` 发现插件，目录名是插件标识，`plugin.toml` 描述插件如何接入宿主。

维护已有插件时，直接从要改变的操作入手。例如调整公告筛选时，在 `notice/schema/notice.py` 的 `NoticeQueryParam` 增加字段，路由 `get_notices_paginated` 显式传给 `notice_service.get_list`，由 `notice_dao.get_select` 构造 SQL 条件。只改已有字段的匹配方式时可直接修改查询。挂载位置和对外能力不变时可以沿用现有清单。

## 选择接入方式

```mermaid
flowchart LR
    A{功能从哪里调用} -->|插件自己的 HTTP 接口| B[应用级]
    A -->|宿主已有的路由组| C[扩展级]
    A -->|仅在进程内调用| D[能力型]
    B --> E["api/router.py 导出路由"]
    C --> F["按宿主目录放置接口文件"]
    D --> G["提供可导入的函数或服务"]
```

应用级和扩展级插件也可以提供内部方法。路由归属只决定 HTTP 入口，插件自己维护业务数据和规则。需要宿主数据时调用维护方公开的方法。

### 应用级插件的独立时间查询接口

下面的 `clock_demo` 使用项目的时区工具返回当前时间。它只提供一个登录后可访问的接口，文件放在 `backend/plugin/clock_demo/`。

```text
clock_demo/
├── __init__.py
├── plugin.toml
└── api/
    ├── __init__.py
    ├── router.py
    └── v1/
        ├── __init__.py
        └── clock.py
```

`__init__.py` 可以为空。`plugin.toml` 中的 `router` 填写 `api/router.py` 导出的对象名。

```toml
[plugin]
summary = "项目时钟"
version = "1.0.0"
fba_version = ">=2.0.0,<3.0.0"
description = "读取按项目时区格式化的当前时间"
author = "Example"
tags = ["other"]

[app]
router = ["v1"]
```

`api/v1/clock.py` 定义操作。这里直接调用已有工具。

```python
from fastapi import APIRouter

from backend.common.response.response_schema import ResponseSchemaModel, response_base
from backend.common.security.jwt import DependsJwtAuth
from backend.utils.timezone import timezone

router = APIRouter()


@router.get('/now', summary='读取项目时间', dependencies=[DependsJwtAuth])
async def get_clock_demo_time() -> ResponseSchemaModel[str]:
    return response_base.success(data=timezone.to_str(timezone.now()))
```

`api/router.py` 汇总并导出 `v1`，写法可参考 `backend/plugin/email/api/router.py`。

```python
from fastapi import APIRouter

from backend.core.conf import settings
from backend.plugin.clock_demo.api.v1.clock import router as clock_router

v1 = APIRouter(prefix=settings.FASTAPI_API_V1_PATH)
v1.include_router(clock_router, prefix='/clock', tags=['项目时钟'])
```

重新装配 API 后，默认路径是 `GET /api/v1/clock/now`。插件启用时，登录用户可在响应 `data` 中读到格式化时间。宿主从清单加载 `v1`，无需在 `backend/app/router.py` 手动挂载。最终路由名在整个 FastAPI 实例中唯一，可通过函数名或路由的 `name` 指定。

### 扩展级插件如何把公告接入 Admin

`notice/plugin.toml` 保留自己的 `[plugin]` 元数据，路由部分如下。

```toml
[app]
extend = "admin"

[api.notice]
prefix = "/notices"
tags = "系统通知公告"
```

`notice/api/v1/sys/notice.py` 导出 `router`。装配器用相对目录 `v1/sys` 找到 `backend/app/admin/api/v1/sys/__init__.py` 的 `router`，用文件名 `notice` 找到 `[api.notice]`。宿主前缀 `/api/v1/sys`、清单前缀 `/notices` 和详情路径 `/{pk}` 组合为 `/api/v1/sys/notices/{pk}`。

扩展扫描会处理 `api/` 内除 `__init__.py` 外的每个 Python 文件，各文件用自己的清单项。`prefix` 以斜线开头，`tags` 填字符串。辅助函数可放在插件的业务模块中。

### 能力型插件的内部方法

只需要进程内能力时，在包中提供公开函数或服务。清单由 `[plugin]` 和可选的 `[settings]` 组成。例如 `backend/plugin/text_tools/` 可通过 `service.py` 暴露文本处理函数。

```toml
[plugin]
summary = "文本工具"
version = "1.0.0"
fba_version = ">=2.0.0,<3.0.0"
description = "向进程内调用方提供文本处理函数"
author = "Example"
tags = ["other"]
```

调用方按普通 Python 模块导入公开方法。若只有某个操作用到可选插件，把可用性判断和导入放在那个操作处。当前能力型插件不进入 HTTP 路由和应用 Hooks 的装配集合。

## 宿主如何加载插件

`backend/plugin/validator.py` 根据 `[api.*]`、`[app]` 和元数据识别形态。`version` 为三段数字，`fba_version` 使用与宿主版本相符的 PEP 440 约束，`tags` 从校验器支持的标签中选择。

```mermaid
flowchart TD
    A["发现插件包，读取 plugin.toml"] --> B["校验清单和 SQL，更新 Redis 插件信息"]
    B --> C["扩展级和应用级按 depends_on 排序"]
    C --> D["扩展路由先注入宿主路由组"]
    D --> E["导入 backend.app.router 汇总内置应用"]
    E --> F["挂载应用级导出的路由"]
    F --> G["请求插件接口时执行 PluginStatusChecker"]
    B --> H["能力型插件由调用方直接导入"]
```

`build_final_router()` 位于 `backend/plugin/router.py`。扩展注入先于内置路由汇总，这样被扩展的路由组在汇总时已包含插件接口。

装配依赖用 `[plugin]` 内的 `depends_on = ["dict"]` 声明，值为插件标识。安装预检判断依赖是否已安装。路由排序要求依赖也在扩展级、应用级集合内。应用 Hooks 单独对其中启用的插件排序，依赖也要在启用集合中。能力型插件的内部调用关系由调用方处理。

## 在插件内实现业务

以 `backend/plugin/notice/` 的详情和创建操作为例。下列片段展示代码放在哪个文件、数据如何传递，省略导入和其他方法。

**存储与契约**　`model/notice.py` 定义表和字段，`model/__init__.py` 导出 `Notice`。`schema/notice.py` 的 `CreateNoticeParam` 和 `GetNoticeDetail` 分别描述可写数据和对外详情。两者共用 `NoticeSchemaBase` 中的标题、类型、状态和内容。

```python
# model/notice.py
class Notice(Base):
    __tablename__ = 'sys_notice'

    id: Mapped[id_key] = mapped_column(init=False)
    title: Mapped[str] = mapped_column(sa.String(64), comment='标题')
    type: Mapped[int] = mapped_column(comment='类型（0：通知、1：公告）')
    status: Mapped[int] = mapped_column(comment='状态（0：隐藏、1：显示）')
    content: Mapped[str] = mapped_column(sa.Text, comment='内容')


# schema/notice.py
class NoticeSchemaBase(SchemaBase):
    title: str = Field(description='标题')
    type: NoticeType = Field(description='类型')
    status: StatusType = Field(description='状态')
    content: str = Field(description='内容')


class CreateNoticeParam(NoticeSchemaBase):
    """创建通知公告"""


class GetNoticeDetail(NoticeSchemaBase):
    model_config = ConfigDict(from_attributes=True)
    id: int
    created_time: datetime
    updated_time: datetime | None
```

**读取与业务判断**　`CRUDPlus` 来自 `sqlalchemy_crud_plus`。DAO 返回匹配记录或 `None`，详情操作由 Service 决定如何表达不存在的情况。

```python
# crud/crud_notice.py
class CRUDNotice(CRUDPlus[Notice]):
    async def get(self, db: AsyncSession, pk: int) -> Notice | None:
        return await self.select_model(db, pk, deleted=0)

    async def create(self, db: AsyncSession, obj: CreateNoticeParam) -> None:
        await self.create_model(db, obj)


notice_dao = CRUDNotice(Notice)


# service/notice_service.py
class NoticeService:
    @staticmethod
    async def get(*, db: AsyncSession, pk: int) -> Notice:
        notice = await notice_dao.get(db, pk)
        if not notice:
            raise errors.NotFoundError(msg='通知公告不存在')
        return notice

    @staticmethod
    async def create(*, db: AsyncSession, obj: CreateNoticeParam) -> None:
        await notice_dao.create(db, obj)


notice_service = NoticeService()
```

**接口、权限和事务**　以下为 `api/v1/sys/notice.py` 的简化写法。

```python
router = APIRouter()


@router.get('/{pk}', summary='获取通知公告详情', dependencies=[DependsJwtAuth])
async def get_notice(db: CurrentSession, pk: int) -> ResponseSchemaModel[GetNoticeDetail]:
    notice = await notice_service.get(db=db, pk=pk)
    return response_base.success(data=notice)


@router.post(
    '',
    summary='创建通知公告',
    dependencies=[Depends(RequestPermission('sys:notice:add')), DependsRBAC],
)
async def create_notice(db: CurrentSessionTransaction, obj: CreateNoticeParam) -> ResponseModel:
    await notice_service.create(db=db, obj=obj)
    return response_base.success()
```

`CurrentSession` 和 `CurrentSessionTransaction` 来自 `backend.database.db`。事务依赖在函数正常返回后提交，异常退出时回滚。业务方法共用传入的 `db`，需要中止写入时抛出 `backend.common.exception.errors` 中的相应异常。

菜单模式下先由 `RequestPermission` 设置操作标识，再由 `DependsRBAC` 验证。标识对应宿主菜单或按钮权限。对象归属由业务方法处理，查询和写入条件落实相应的数据范围。分页列表使用 `DependsPagination`、`paging_data(db, statement)` 和 `PageData[T]`，筛选条件放在语句中，使总数和当前页使用同一范围。

## 按功能接入项目能力

### 数据表和安装数据

`backend/common/model.py` 提供声明式基类 `MappedBase`、带数据类行为的 `DataClassBase` 和含时间、逻辑删除字段的 `Base`。常规主键用 `id_key`。从插件 `model/__init__.py` 导出实体和关联表。

发现 ORM 表或存在 `sql/` 目录时，`validate_plugin_files` 要求 `sql/postgresql/` 提供以下文件。安装预检按 `model/` 或 `sql/` 目录是否存在判断，空的 `model/` 目录也会触发该要求。

| 主键模式 | 初始化 | 卸载清理 |
| --- | --- | --- |
| 自增 | `init.sql` | `destroy.sql` |
| 雪花 ID | `init_snowflake.sql` | `destroy_snowflake.sql` |

初始化脚本维护随插件交付的预置数据，如菜单和权限。销毁脚本根据数据归属和保留要求处理插件维护的数据。已有表的结构变化通过迁移交付。

### 配置、依赖和进程资源

- 专用 Python 包写入插件根目录的 `requirements.txt`。在 `plugin.toml` 的 `[settings]` 中用大写键声明默认配置，代码通过 `backend.core.conf.settings` 读取。可参考 `email` 的邮件主机和端口。
- 配置源按进程环境变量、`backend/.env`、插件配置的优先级加载。Settings 已有默认值的字段会过滤同名插件默认值。部署凭据由环境提供。插件的 `.env.example` 在安装时会追加到宿主 `backend/.env`。
- 应用级和扩展级插件可在根目录 `hooks.py` 提供 `setup(app)` 接入应用、用异步上下文管理器 `lifespan(app)` 管理进程资源、用 `otel(app)` 接入遥测。Worker 独立管理其使用的资源。

### 内部调用与缓存

`backend/utils/dynamic_config.py` 在需要配置时调用 `config_service.get_all(db=db, type=config_type)` 读取配置插件维护的数据。调用方只需要类型和返回的配置项，数据的查询方式由插件维护。

需要临时状态时可直接使用 `backend.database.redis.redis_client`。例如 `email/api/v1/email.py` 的验证码接口用 `redis_client.set(..., ex=settings.EMAIL_CAPTCHA_EXPIRE_SECONDS)` 保存验证码，发送邮件则调用插件自己的 `utils/send.py`。

### 后台任务

Worker 从已启用插件根目录的 `tasks.py` 发现任务。`@shared_task` 支持异步函数，显式注册名在同一 Celery 应用内唯一。以一个已有 `item_service.sync` 的 `catalog` 插件为例。

```python
from celery import shared_task

from backend.database.db import async_db_session
from backend.plugin.catalog.service.item_service import item_service


@shared_task(name='catalog.sync_item')
async def sync_item(item_id: int) -> None:
    async with async_db_session.begin() as db:
        await item_service.sync(db=db, item_id=item_id)
```

用 `sync_item.delay(item_id)` 传递可序列化参数，调度计划使用注册名 `catalog.sync_item`。任务依赖刚写入的数据时，在事务提交后投递。任务 ID 用于追踪执行，业务结果从相应记录读取。

## 维护与交付

**修改功能**　通过调用方实际使用的入口确认效果。公告查询可比较筛选后的标题和总数，时钟插件可直接请求 `/api/v1/clock/now`。运行 `uv run pytest <测试路径>` 时，收集 `backend/` 用例会装配插件并更新 Redis。只有 `get_db` 和 `get_db_transaction` 的注入会话使用测试库，启动及直接创建的 `async_db_session` 仍可能读写默认库。选择可用于测试的数据库和 Redis。

**打包和安装**　后端 ZIP 用一个顶层目录，包含 `README.md`、`__init__.py`、`plugin.toml` 和实现文件。安装器要求 ZIP 成员数大于 3。用目录名命名文件，如 `clock_demo.zip`，安装器从文件名解析插件标识。预检和安装都会检查同名插件是否已存在，开发目录已包含源码时，在未安装该插件的宿主预检交付包。以下命令从仓库根目录执行。

| 目的 | 命令 |
| --- | --- |
| 预检 ZIP | `uv run fba add --path "<ZIP 完整路径>" --dry-run` |
| 从 ZIP 安装 | `uv run fba add --path "<ZIP 完整路径>"` |
| 从仓库安装 | `uv run fba add --repo-url <仓库地址>` |
| 单独同步插件依赖 | `uv run fba deps --no-project --plugin <插件名>` |

CLI 实际安装和卸载限 `ENVIRONMENT=dev`。安装会写入文件、追加插件环境配置、安装依赖，存在模型时还会同步表。`--no-sql` 跳过初始化脚本，仍可能建表。

**更新**　安装器拒绝同名已安装目录。维护已有插件时更新对应包的代码、清单和发生变化的依赖，为已有数据应用相应迁移。让使用新实现的 API 或 Worker 重新加载代码。

**启停**　超级管理员通过 `PUT /api/v1/sys/plugins/{plugin}/status` 切换 Redis 中的当前状态。HTTP 路由在下一次请求时由 `PluginStatusChecker` 读取状态。应用 Hooks 在装配时加载，Worker 在启动时发现任务，涉及这些入口时重启相应进程。直接调用 Python 方法不经过路由依赖，内部操作需要响应停用时由其调用入口处理。

**卸载**　`uv run fba remove` 提供交互选择，必需插件受保护。默认尝试执行销毁 SQL，再卸载依赖、备份插件目录并移除文件。备份 ZIP 只含文件，卸载前按数据保留要求安排恢复方式。清单提供的默认值随插件移除，宿主或其他插件仍需的配置要有替代来源。
