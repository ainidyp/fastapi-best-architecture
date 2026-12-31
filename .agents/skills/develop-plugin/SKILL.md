---
name: develop-plugin
description: 在 backend/plugin 下开发或维护具体插件，选择接入方式，编写插件功能与清单，按交付需要打包、安装或更新插件。
---

# 插件开发

插件以包名作为标识，维护自己的业务规则和数据。修改已有功能时，从插件对应的接口或公开方法进入。接入方式、依赖或配置发生变化时，再调整 `plugin.toml`。

## 创建插件

在 `backend/plugin/` 下创建 Python 包。以 `example` 为例，框架通过 `__init__.py` 发现包，从 `plugin.toml` 读取声明。其余文件按功能建立。

```text
backend/plugin/example/
├── __init__.py
├── plugin.toml
├── api/          # HTTP 接口
├── schema/       # 接口契约
├── service/      # 业务操作
├── crud/         # 数据访问
└── model/        # ORM 模型
```

三种接入方式共用以下清单头。`version` 使用三段数字，`fba_version` 按实际兼容范围填写 PEP 440 版本约束。可用标签见 `backend/plugin/validator.py`。

```toml
[plugin]
summary = "示例插件"
version = "1.0.0"
fba_version = ">=2.0.0,<3.0.0"
description = "提供条目管理功能"
author = "Example"
tags = ["other"]
```

## 选择接入方式

```mermaid
flowchart LR
    A{如何提供功能} -->|独立 HTTP 接口| B["应用级：导出路由"]
    A -->|加入宿主路由组| C["扩展级：声明宿主和接口"]
    A -->|仅供内部调用| D["能力型：提供公开方法"]
```

### 应用级

在清单中追加 `[app]`。`router` 列出 `api/router.py` 导出的路由对象名。

```toml
[app]
router = ["v1"]
```

```python
# api/router.py
from fastapi import APIRouter

from backend.core.conf import settings
from backend.plugin.example.api.v1.item import router as item_router

v1 = APIRouter(prefix=settings.FASTAPI_API_V1_PATH)
v1.include_router(item_router, prefix='/items', tags=['条目'])
```

在 `api/v1/item.py` 定义 `router`。宿主自动挂载 `v1`，相对路径 `/{pk}` 对应默认地址 `/api/v1/items/{pk}`。

### 扩展级

要把同一个接口接到 Admin 的系统管理路由组，在清单头后追加以下内容。

```toml
[app]
extend = "admin"

[api.item]
prefix = "/items"
tags = "条目"
```

接口放在 `api/v1/sys/item.py`，导出 `router`。宿主按相对目录找到 `backend/app/admin/api/v1/sys/__init__.py` 的路由组，按文件名找到 `[api.item]`。详情的默认路径为 `/api/v1/sys/items/{pk}`。

扩展级插件的 `api/` 下除 `__init__.py` 外，每个 Python 文件都按接口模块扫描。由清单设置前缀和标签，无需额外的 `api/router.py`。

### 能力型

仅供进程内调用时，保留 `[plugin]` 和按需添加的 `[settings]` 即可。调用方直接导入插件的公开方法，例如 `from backend.plugin.example.service.item_service import item_service`。能力型插件不参与 HTTP 路由和应用 Hooks 装配。

## 实现插件功能

下面以需要持久化的 `Item` 为例，按文件给出关键写法，省略导入。插件内部的服务也可以直接调用宿主或其他插件提供的公开方法。

### 模型与接口契约

`backend.common.model` 提供声明式基类 `MappedBase`、数据类基类 `DataClassBase` 和带时间及逻辑删除字段的 `Base`。`id_key` 采用项目的主键模式。从 `model/__init__.py` 导出实体和关联表。包含数据表的插件还需要下文的安装 SQL。

输入和输出继承 `backend.common.schema.SchemaBase`，按操作声明可写字段和公开字段。

```python
# model/item.py
class Item(DataClassBase):
    __tablename__ = 'example_item'

    id: Mapped[id_key] = mapped_column(init=False)
    name: Mapped[str] = mapped_column(Text, comment='名称')


# schema/item.py
class CreateItemParam(SchemaBase):
    name: str = Field(description='名称')


class GetItemDetail(SchemaBase):
    model_config = ConfigDict(from_attributes=True)

    id: int
    name: str
```

### 数据访问与业务操作

DAO 使用 `sqlalchemy_crud_plus.CRUDPlus` 封装读写。Service 负责业务条件、对象范围和结果，异常使用 `backend.common.exception.errors`。

```python
# crud/crud_item.py
class CRUDItem(CRUDPlus[Item]):
    async def get(self, db: AsyncSession, pk: int) -> Item | None:
        return await self.select_model(db, pk)

    async def create(self, db: AsyncSession, obj: CreateItemParam) -> None:
        await self.create_model(db, obj)


item_dao = CRUDItem(Item)


# service/item_service.py
class ItemService:
    @staticmethod
    async def get(*, db: AsyncSession, pk: int) -> Item:
        item = await item_dao.get(db, pk)
        if item is None:
            raise errors.NotFoundError()
        return item

    @staticmethod
    async def create(*, db: AsyncSession, obj: CreateItemParam) -> None:
        await item_dao.create(db, obj)


item_service = ItemService()
```

### HTTP 接口

接口模块的位置由接入方式决定。以插件名区分同名路由，按项目约定保持路由名唯一。示例详情要求登录，创建使用菜单权限。

```python
router = APIRouter()


@router.get('/{pk}', summary='获取条目详情', dependencies=[DependsJwtAuth])
async def get_example_item(db: CurrentSession, pk: int) -> ResponseSchemaModel[GetItemDetail]:
    item = await item_service.get(db=db, pk=pk)
    return response_base.success(data=item)


@router.post('', summary='创建条目', dependencies=[Depends(RequestPermission('example:item:add')), DependsRBAC])
async def create_example_item(db: CurrentSessionTransaction, obj: CreateItemParam) -> ResponseModel:
    await item_service.create(db=db, obj=obj)
    return response_base.success()
```

- `backend.database.db` 提供 `CurrentSession` 和 `CurrentSessionTransaction`。同一次写入共用传入的 `db`。事务依赖在路由正常返回后提交，异常退出时回滚。
- 菜单授权先用 `RequestPermission` 设置权限码，再由 `DependsRBAC` 校验。权限码对应菜单或按钮配置。涉及对象范围时，将条件用于对应查询和写入。
- 响应使用 `backend.common.response.response_schema`。页码分页配套使用 `DependsPagination`、`paging_data(db, statement)` 和 `PageData[T]`。

## 按需接入的能力

**安装 SQL**　插件导出 ORM 表或包含 `sql/` 目录时，在 `sql/postgresql/` 提供下列脚本。安装预检按目录判断，空的 `model/` 目录也会触发脚本要求。

| 主键模式 | 初始化 | 卸载清理 |
| --- | --- | --- |
| 自增 | `init.sql` | `destroy.sql` |
| 雪花 ID | `init_snowflake.sql` | `destroy_snowflake.sql` |

初始化脚本可写入预置数据、菜单和权限。销毁脚本按插件的数据归属与保留要求编写。

**配置**　在 `plugin.toml` 中用大写键声明默认值，通过 `backend.core.conf` 的 `settings.EXAMPLE_TIMEOUT` 读取。

```toml
[settings]
EXAMPLE_TIMEOUT = 10
```

只在清单中声明的键可由 `backend/.env` 覆盖，进程环境变量不会自动覆盖它。需要进程环境变量或类型转换时，在 `backend/core/conf.py` 的 `Settings` 中声明字段。此时进程环境变量优先于 `backend/.env`。字段已有 Python 默认值时，插件配置源会过滤同名清单值。

**依赖**　专用 Python 包写入插件根目录的 `requirements.txt`。装配依赖用 `[plugin]` 下的 `depends_on` 声明插件名数组。路由排序只包含应用级和扩展级插件，Hooks 排序还要求依赖处于启用状态。按需调用的内部能力可在使用处导入。

**生命周期**　应用级和扩展级插件可在根目录 `hooks.py` 提供 `setup(app)` 接入应用、异步上下文管理器 `lifespan(app)` 管理资源、`otel(app)` 接入遥测。

**后台任务**　在插件根目录 `tasks.py` 用 `@shared_task` 声明任务，支持 `async def`。注册名可用 `example.sync_item`，以插件名区分。传递可序列化参数，写入时用 `async with async_db_session.begin() as db`。任务需要读取新数据时，在提交后投递。

## 维护与交付

**本地开发**　将插件包放在 `backend/plugin/` 后重新启动 API 即可加载。按接入方式调用实际接口或公开方法。运行 `uv run pytest <测试路径>` 时，收集 `backend/` 用例会更新 Redis。只有 `get_db` 和 `get_db_transaction` 注入的会话切换到测试库，启动和独立会话仍可访问默认库。

**打包与安装**　ZIP 以插件名命名，如 `example.zip`。使用一个顶层目录，包含 `README.md`、`__init__.py`、`plugin.toml` 和实现文件，成员数大于 3。在未安装同名插件的宿主预检或安装。

| 目的 | 仓库根目录命令 |
| --- | --- |
| 预检 ZIP | `uv run fba add --path "<ZIP 完整路径>" --dry-run` |
| 从 ZIP 安装 | `uv run fba add --path "<ZIP 完整路径>"` |
| 从仓库安装 | `uv run fba add --repo-url <仓库地址>` |
| 同步插件依赖 | `uv run fba deps --no-project --plugin example` |
| 交互选择卸载 | `uv run fba remove` |

CLI 安装和卸载限 `ENVIRONMENT=dev`。安装会追加插件提供的 `.env.example`、安装依赖并按模型建表。`--no-sql` 跳过初始化 SQL，仍可能建表。

**更新与启停**　已有插件直接更新代码和清单，依赖变化时同步依赖，已有表结构变化时交付迁移。超级管理员通过 `PUT /api/v1/sys/plugins/{plugin}/status` 切换启停状态。HTTP 路由在请求时检查状态，直接调用 Python 方法不经过该检查。Hooks 和任务分别在应用装配和 Worker 启动时加载，变更涉及这些入口时重启相应进程。

**卸载**　默认先尝试执行销毁 SQL，再卸载依赖、备份插件目录并移除文件。ZIP 只备份文件。必需插件受卸载保护。宿主必填配置依赖该插件清单时，卸载前为这些值提供其他来源。
