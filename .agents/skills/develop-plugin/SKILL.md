---
name: develop-plugin
description: 设计、开发和维护插件应用，包括插件内部功能、数据与接口、宿主接入、配置、任务、打包及安装卸载。
---

# 插件应用开发

新建插件时，明确调用方需要完成的操作、插件负责的业务结果和需要独立安装或启停的功能范围。维护已有插件时，从当前业务入口定位需要调整的规则和数据。接入方式、依赖或配置发生变化时，同步相应的清单声明。

## 插件与宿主的职责

按数据的维护关系确定边界。插件维护自身的业务记录、状态和处理规则。使用宿主或其他插件维护的数据时，通过维护方的公开方法取得所需信息。将内部类型、计算和外部服务适配保留在所属功能内。对外只提供调用方需要的操作和结果。

根据调用方式确定入口。供同一进程使用的功能可以直接提供函数或方法。需要 HTTP 访问时，按路由归属选择由插件自行组织接口，或扩展宿主已有的路由组。路由挂载位置只决定请求从哪里进入，业务规则仍由维护该业务的模块实现。

涉及其他插件时，区分装配必需的依赖和调用某项功能才需要的能力。对于后者，在实际调用处处理能力是否可用，以及缺失时该操作能完成到哪一步。

## 插件内部的业务实现

插件位于 `backend/plugin/<plugin>/`。按插件提供的功能命名目录，通常使用小写字母和下划线。项目发现含 `__init__.py` 的包后，以目录名作为插件标识。`plugin.toml` 中的 `summary` 提供简短说明，其他插件通过 `depends_on` 引用目录名。

插件可以只提供一个独立功能，也可以按各自维护的业务对象组织多个模块。以下示范同一对象在插件内不同位置的命名方式。

| 插件内位置 | 命名与职责 |
| --- | --- |
| `api/` | 接口文件按资源命名，路由函数表达对外操作，如 `get_item` |
| `schema/*.py` | 输入按操作命名，如 `CreateItemParam`，输出按公开内容命名，如 `GetItemDetail` |
| `service/*_service.py` | `ItemService` 维护条目的业务规则，实例名为 `item_service` |
| `crud/crud_*.py` | `CRUDItem` 负责条目的查询和写入，实例名为 `item_dao` |
| `model/*.py` | `Item` 表示插件维护的持久化实体 |

公开方法按调用方要执行的操作命名。`item_service.get(db=db, pk=pk)` 中的实例名表明要读取条目。需要区分多种查询方式时，可用 `get_by_code` 表示按编码查询。内部计算使用的参数和结果由所属功能命名，接口只公开调用方需要的字段。

下例假定调用方可按主键读取条目。访问权取决于身份时，由业务操作确定可见范围，DAO 将范围加入查询。

```python
class ItemService:
    @staticmethod
    async def get(*, db: AsyncSession, pk: int) -> Item:
        item = await item_dao.get(db, pk)
        if item is None:
            raise errors.NotFoundError()
        return item


item_service = ItemService()
```

创建或修改时，若输入 Schema 与操作所需的字段、含义和可写范围一致，可以直接传递。多个入口可以调用同一个 Service。业务异常使用 `backend.common.exception.errors`。涉及外部服务时区分请求已发送和对方已确认的结果。

`item_dao.get` 按主键返回记录或 `None`。上例的详情查询要求记录存在，因此由 Service 在未找到记录时抛出 `NotFoundError`。

```python
class CRUDItem(CRUDPlus[Item]):
    async def get(self, db: AsyncSession, pk: int) -> Item | None:
        return await self.select_model(db, pk)


item_dao = CRUDItem(Item)
```

## 声明与挂载

`backend/plugin/validator.py` 校验清单。示例为应用级插件，自行组织路由。

```toml
[plugin]
summary = "示例插件"
version = "1.0.0"
fba_version = ">=2.0.0,<3.0.0"
description = "演示插件路由的声明与导出"
author = "Example"
tags = ["other"]

[app]
router = ["v1"]
```

`version` 使用三段数字，`fba_version` 按实际兼容范围填写 PEP 440 版本约束。

**应用级**　`[app].router` 列出 `api/router.py` 导出的路由对象名。这里的 `v1` 必须与清单一致。`item_router` 是导入 `api/v1/item.py` 中 `router` 时使用的局部名称。

```python
# api/router.py
from fastapi import APIRouter

from backend.core.conf import settings
from .v1.item import router as item_router

v1 = APIRouter(prefix=settings.FASTAPI_API_V1_PATH)
v1.include_router(item_router, prefix='/items', tags=['条目'])
```

**扩展级**　使用宿主的路由组时保留 `[plugin]` 元数据，将上例的 `[app]` 部分替换为以下声明。

```toml
[app]
extend = "admin"

[api.item]
prefix = "/items"
tags = "条目"
```

宿主为 `backend/app/admin/`，插件的 `api/v1/sys/item.py` 导出 `router`。装配器按相对目录找到宿主的 `api/v1/sys/__init__.py` 中的 `router`，按文件名 `item` 找到 `[api.item]`。宿主提供 `/api/v1/sys`，清单提供 `/items`。若接口相对路径为 `/{pk}`，最终路径为 `/api/v1/sys/items/{pk}`。

扩展扫描会处理 `api/` 下除 `__init__.py` 外的 Python 文件，每个文件对应一个清单项。`prefix` 以 `/` 开头，`tags` 是字符串。

**能力型**　仅提供内部能力时，清单由 `[plugin]` 和可选 `[settings]` 组成。当前 HTTP 路由与应用 Hooks 只装配扩展级和应用级插件。

### 插件依赖与加载顺序

装配必需的插件名写入 `[plugin]` 的 `depends_on` 数组。不同阶段核对的范围如下。

- 安装预检检查依赖插件是否已安装。
- `build_final_router()` 对扩展级和应用级插件进行依赖排序，先注入扩展路由，再汇总内置应用，最后挂载应用级导出。
- 应用 Hooks 只对已启用的扩展级和应用级插件进行依赖排序。依赖项必须出现在该阶段的排序集合内。仅确认插件目录存在，无法证明钩子可正常加载。

## 提供接口

```python
# api/v1/item.py
router = APIRouter()


@router.get('/{pk}', summary='获取条目详情', dependencies=[DependsJwtAuth])
async def get_item(db: CurrentSession, pk: int) -> ResponseSchemaModel[GetItemDetail]:
    item = await item_service.get(db=db, pk=pk)
    return response_base.success(data=item)
```

采用前面的应用级声明时，默认路径为 `GET /api/v1/items/{pk}`。路由名称默认取函数名，最终装配时需保持唯一。同名操作可以在函数名或路由的 `name` 中加入插件名以作区分。

请求时 `PluginStatusChecker` 检查插件是否启用，路由依赖负责身份和操作权限。`GetItemDetail` 只声明公开字段，从 ORM 读取时可设置 `ConfigDict(from_attributes=True)`。写入通常由路由注入 `CurrentSessionTransaction`，相关 Service 和 DAO 使用同一会话。无数据的成功响应可用 `ResponseModel` 和 `response_base.success()`。

采用菜单权限时，依次声明 `Depends(RequestPermission('权限码'))` 和 `DependsRBAC`，同步核对权限数据、菜单层级和角色关联。业务数据范围应用到详情、列表和写入条件。页码分页用 `DependsPagination`、`paging_data` 和 `PageData[T]`，数据与总数使用相同范围。

## 数据、配置与运行

- **表和数据**　按字段需要选择 `MappedBase`、`DataClassBase` 或包含时间及逻辑删除字段的 `Base`，常规主键用 `id_key`。从插件 `model/__init__.py` 导出模型和关联表。已安装环境的结构变化需交付相应迁移，检查原有数据和新写入。
- **安装脚本**　发现 ORM 表或存在 `sql/` 目录时，`sql/postgresql/` 下需提供 `init.sql`、`destroy.sql`、`init_snowflake.sql`、`destroy_snowflake.sql`。按两种主键模式核对初始化与清理范围。卸载数据处理依据插件的数据归属及保留要求。
- **依赖与配置**　专用 Python 包写入插件 `requirements.txt`。`[settings]` 使用大写键，部署凭据由环境提供。进程环境变量和 `backend/.env` 优先。Settings 字段已有默认值时，同名插件默认值会被过滤。
- **进程资源**　按需在 `hooks.py` 中提供 `setup(app)`、异步上下文管理器 `lifespan(app)` 或 `otel(app)`，分别负责装配、资源启停和遥测接入。Worker 独立管理其资源。
- **后台任务**　已启用插件在插件根目录 `tasks.py` 声明任务，变更后重启对应 Worker。显式注册名可用 `<插件名>.<动作>_<对象>`，如 `catalog.sync_item`。注册名在同一 Celery 应用内保持唯一，调度计划的 `task` 与之对应。任务传递可序列化参数，调用所属业务操作，写入用 `async_db_session.begin()`。任务依赖本次写入时，等提交成功后再投递。按任务 ID 和实际业务状态验证执行。

## 交付与验证

**功能修改**　核对目标操作、响应字段、权限及提交后的读取。接入变更检查实际挂载路径、配置和启停后的调用。运行 `uv run pytest <测试路径>` 前确认默认库、测试库和 Redis，收集 `backend/` 下的用例会装配插件并更新缓存。

**打包与预检**　后端 ZIP 使用一个顶层目录，含 `README.md`、`__init__.py`、`plugin.toml` 和实现。核对压缩包文件名解析出的插件名，安装器要求 ZIP 成员数大于 3。用 `uv run fba add --path "<ZIP 完整路径>" --dry-run` 预检。预检按是否存在 `model/` 或 `sql/` 目录判断脚本要求，含空模型目录。

**安装**　CLI 安装和卸载限 `ENVIRONMENT=dev`。核对来源、依赖、配置追加和数据库影响后，按授权使用 `uv run fba add --path "<ZIP 完整路径>"` 或 `uv run fba add --repo-url <仓库地址>`。`--no-sql` 仅跳过脚本，安装仍可能建表。单独同步插件依赖用 `uv run fba deps --no-project --plugin <插件名>`。

**启停与卸载**　默认路径 `PUT /api/v1/sys/plugins/{plugin}/status` 由超级管理员切换当前状态，核对操作前后的值。重新装配后检查钩子。卸载前确认依赖方、数据保留和恢复方式。`uv run fba remove` 默认尝试执行销毁 SQL，再卸载依赖、备份目录并移除文件。ZIP 仅备份插件文件，必需插件受卸载保护。
