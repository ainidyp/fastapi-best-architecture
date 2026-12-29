---
name: develop-application
description: 开发、扩展、修复或重构内置应用和业务模块。适用于从新应用设计到已有功能的接口、数据读写、规则、任务及测试调整。
---

# 内置应用开发

内置应用位于 `backend/app/<application>/`，负责一组相关的业务操作以及这些操作维护的数据。

## 应用职责与内部组织

新建应用时，从使用者需要完成的业务流程识别核心对象、相互关系和状态变化。明确哪些信息由本应用维护，哪些由其他应用提供。将共同维护一个对象及其规则的操作组织在相应模块中。其他模块需要读取数据或发起变更时，通过维护方的公开方法调用。

同一业务可以有不同入口。路由、命令和任务各自接收输入、管理执行上下文，并调用所属 Service 执行业务规则。已有公开能力能直接完成的操作，可以由入口直接调用。

调整已有功能时，从受影响的入口确认要改变的行为及其调用方。例如增加列表筛选条件时，沿查询参数找到实际查询语句，核对筛选后的记录和总数。若涉及字段、索引或约束变化，同步处理相应的数据库结构。

## 代码组织与命名

目录和文件按业务对象或功能命名。下表中 `*` 代表业务名称，文件和实例通常用小写字母与下划线，类名用大驼峰。按实际职责选用相应位置。

| 常用位置 | 命名与职责 |
| --- | --- |
| `api/router.py` | 汇总应用路由 |
| `api/v1/*.py`、`api/v1/<group>/*.py` | 路由函数说明动作和对象，如 `get_item`、`create_item`。声明请求依赖并返回结果 |
| `schema/*.py` | 类型名体现操作和用途，如 `CreateItemParam`、`GetItemDetail` |
| `service/*_service.py` | `ItemService` 维护条目的业务规则，调用方使用 `item_service` |
| `crud/crud_*.py` | `CRUDItem` 封装条目读写，调用方使用 `item_dao` |
| `model/*.py` | ORM 类按实体命名，如 `Item`，定义表、字段、关联和约束 |

结合调用处判断名称是否清楚。`item_service.create` 已经说明创建的对象，按名称查询时用 `item_dao.get_by_name` 表明查询条件。参数和变量名称区分数据的作用，例如 `item_id` 标识单个条目，`item_ids` 表示一组标识。

独立功能按职责命名文件或包，公开方法表达调用方要完成的动作。例如查询树形数据时，业务操作确定可见范围，`get_tree_data(records)` 负责组织父子关系。简单处理可以直接写在调用处。

内部参数、中间值和结果类型由使用它们的功能维护，名称表达数据含义。按校验和使用方式选择 Pydantic、dataclass 或普通 Python 类型。内部结果与公开字段有差异时，在组装响应的位置转换。

## 业务操作的输入与结果

只需少量条件时直接传值。输入字段、含义和可写范围与操作一致时，可沿用同一个 Schema。服务端已知的身份、归属和生成值由业务操作补充。

以下方法示范按主键读取和复用创建参数。这里假定调用方对全部条目具有对应权限。

```python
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

业务操作负责依赖身份、已有记录或当前状态的判断。例如，若名称必须唯一，`ItemService.create` 可以先查询同名记录，再决定是否写入。

```python
@staticmethod
async def create(*, db: AsyncSession, obj: CreateItemParam) -> None:
    if await item_dao.get_by_name(db, obj.name) is not None:
        raise errors.ConflictError(msg='名称已存在')
    await item_dao.create(db, obj)
```

示例中的 `get_by_name` 可在 DAO 内通过 `return await self.select_model_by_column(db, name=name)` 返回匹配记录或 `None`。查询用于向调用方说明冲突，数据库按相同的唯一性范围设置约束，保证并发写入时名称仍然唯一。项目中的业务异常使用 `backend.common.exception.errors`，提示信息沿用相应翻译键。

操作结果按业务目标判断。例如允许清空关联时，提交后的集合为空就符合要求，新增关联的行数也会是零。

## 提供 HTTP 接口

按调用方需要选择方法、路径、参数和返回值。集合读取通常用 GET，创建用 POST。更新时明确哪些字段可写，部分更新可用 `model_dump(exclude_unset=True)` 区分省略和显式空值。

结构化输入通常继承 `SchemaBase`。查询常用 `*QueryParam`，创建用 `Create*Param` 或 `Add*Param`，更新用 `Update*Param`，详情用 `Get*Detail`。专用操作按实际动作命名。输出仅包含公开字段，从 ORM 属性取值时可用 `ConfigDict(from_attributes=True)`。

```python
class CreateItemParam(SchemaBase):
    name: str = Field(min_length=1, description='名称')


class GetItemDetail(SchemaBase):
    model_config = ConfigDict(from_attributes=True)

    id: int
    name: str
```

以下示例中，详情要求登录，创建使用菜单权限。权限码随实际菜单或按钮配置维护。

```python
router = APIRouter()


@router.get('/{pk}', summary='获取条目详情', dependencies=[DependsJwtAuth])
async def get_item(db: CurrentSession, pk: int) -> ResponseSchemaModel[GetItemDetail]:
    return response_base.success(data=await item_service.get(db=db, pk=pk))


@router.post(
    '',
    summary='创建条目',
    dependencies=[Depends(RequestPermission('item:add')), DependsRBAC],
)
async def create_item(db: CurrentSessionTransaction, obj: CreateItemParam) -> ResponseModel:
    await item_service.create(db=db, obj=obj)
    return response_base.success()
```

- 路由组通过 `include_router` 注册前缀。新应用由 `api/router.py` 汇总，再挂到 `backend/app/router.py`。核对 `FASTAPI_API_V1_PATH`、继承的依赖和最终路由名称的唯一性。
- 需要令牌值时注入 `CurrentToken`，仅限超级管理员时用 `DependsSuperUser`。菜单权限依赖按示例顺序声明。涉及数据范围时，传入已验证的身份或 `DataPermissionFilter` 生成的条件，在查询、更新和删除时限定实际对象。
- 页码分页配套使用 `DependsPagination`、`paging_data(db, statement)` 和 `PageData[T]`。游标分页使用 `DependsCursorPagination`、`cursor_paging_data` 和 `CursorPageData[T]`。先落实访问范围、筛选和稳定排序，再取页和统计。

## 持久化与事务

根据数据用途选择 `backend/common/model.py` 中的基类。`MappedBase` 提供声明式映射，`DataClassBase` 增加数据类行为，`Base` 还包含时间和逻辑删除字段。常规主键 `id_key` 由 `DATABASE_PK_MODE` 决定自增或雪花 ID。

```python
class Item(DataClassBase):
    __tablename__ = 'item'

    id: Mapped[id_key] = mapped_column(init=False)
    name: Mapped[str] = mapped_column(Text, comment='名称')


class CRUDItem(CRUDPlus[Item]):
    async def get(self, db: AsyncSession, pk: int) -> Item | None:
        return await self.select_model(db, pk)

    async def create(self, db: AsyncSession, obj: CreateItemParam) -> None:
        await self.create_model(db, obj)


item_dao = CRUDItem(Item)
```

模型和 DAO 通常分别放在 `model/item.py` 和 `crud/crud_item.py`。从 `model/__init__.py` 导出模型或关联表，供统一发现。各实体可以独立维护同名方法。更新和删除按业务范围选择主键或条件操作，采用逻辑删除时，可见查询限定 `deleted=0`，删除时记录自身 ID 和删除时间。

需要共同提交的写入使用同一会话，事务由入口管理。会话工厂关闭自动 flush，需要生成值或在本事务中查询待写入数据时调用 `await db.flush()`。并发条件影响写入结果时，用相应的写入条件或数据库约束保证一致性。

应用启动时会创建缺失的表。已有表发生变化时，先核对旧数据和数据库版本。在保留原有结构的验证库上使用 `uv run fba alembic revision -m "变更说明"` 生成并审查差异，经授权后验证升级和读写。迁移目录默认被 Git 忽略，交付时核对版本文件。初始数据按主键模式维护，已有库需要的数据变化另行交付。

## 后台任务

需要后台执行时，由任务接收可序列化的参数并调用所属业务操作。内置任务放在 `backend/app/task/tasks/` 下相应包的 `tasks.py` 中。项目 Worker 支持 `async def`，写入使用任务自己的事务。

以下片段假定业务模块已提供 `item_service.sync`。任务函数 `sync_item` 说明同步对象，注册名 `example.sync_item` 以所属应用区分同名任务，在同一 Celery 应用内保持唯一。

```python
from celery import shared_task

from backend.database.db import async_db_session


@shared_task(name='example.sync_item')
async def sync_item(item_id: int) -> None:
    async with async_db_session.begin() as db:
        await item_service.sync(db=db, item_id=item_id)
```

调用方用 `sync_item.delay(item_id)` 投递任务。若任务要读取本次写入，需在事务提交成功后投递。`CurrentSessionTransaction` 在路由函数正常结束后提交，函数内调用 `flush()` 仍处于事务中。由命令管理事务时，可在 `async with async_db_session.begin()` 正常退出后投递。

按时间触发的任务可在 `get_local_beat_schedule()` 中声明计划，`task` 填写注册名。需要运行时调整的计划可通过调度接口维护。

## 验证业务结果

写入后从新会话读取，访问范围变化时用不同身份核对，涉及缓存时检查后续请求。后台操作分别确认任务投递和最终业务结果。HTTP 契约变化时检查实际挂载的 OpenAPI、HTTP 状态、响应体 `code` 和字段类型，尤其是雪花 ID 和关联 ID。

从根目录运行 `uv run pytest <测试路径>`。收集 `backend/` 下的测试会装配应用并更新 Redis。测试夹具将请求会话切换到 `<DATABASE_SCHEMA>_test` 库，应用启动仍会访问默认库。运行前核对这些资源和测试数据。
