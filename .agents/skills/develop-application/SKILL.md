---
name: develop-application
description: 在 backend/app 下新建内置应用，开发、修改、修复或重构已有业务功能，包括接口、数据读写、业务规则和后台操作。
---

# 内置应用开发

按业务对象和规则的归属选择应用。修改已有功能时，从对应接口、任务或命令进入，沿用已有的业务方法和数据。新建应用时，在 `backend/app/` 下建立 Python 包，按功能需要组织文件。

## 目录与命名

```text
backend/app/example/
├── __init__.py
├── api/
│   ├── router.py           # 汇总应用路由
│   └── v1/item.py          # 接口及请求依赖
├── model/item.py           # 数据表与关联
├── schema/item.py          # 输入输出契约
├── crud/crud_item.py       # 数据读写
└── service/item_service.py # 业务操作
```

文件、函数和实例使用小写下划线命名，类名用大驼峰。路由函数用 `get_item`、`create_item` 表达动作和对象，业务方法由实例名说明对象，如 `item_service.create`。独立计算、协议和外部集成在所属模块内维护自己的类型与方法。

## 实现业务操作

下面用 `Item` 示范创建和详情读取，代码按文件分列，省略导入。

### 模型与接口参数

`backend.common.model` 提供 `MappedBase`（声明式映射）、`DataClassBase`（数据类构造）和 `Base`（含时间及逻辑删除字段）。`id_key` 按 `DATABASE_PK_MODE` 选择自增或雪花 ID。从 `model/__init__.py` 导出模型和关联表，供项目统一发现。

```python
# model/item.py
class Item(DataClassBase):
    __tablename__ = 'item'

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

`SchemaBase` 来自 `backend.common.schema`。查询、创建和更新参数按用途命名，如 `ItemQueryParam`、`CreateItemParam`、`UpdateItemParam`。输入含义和可写字段一致时可以复用。部分更新用 `obj.model_dump(exclude_unset=True)` 区分未传字段和显式空值。

### 数据访问与业务规则

DAO 继承 `sqlalchemy_crud_plus.CRUDPlus`。常规读写使用已有方法，复杂查询可以直接使用 SQLAlchemy。Service 接收入口传入的会话，处理业务条件和结果。业务异常来自 `backend.common.exception.errors`。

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

多个入口共享同一业务规则时，调用同一个业务方法。已有公开能力可以直接完成的操作，由入口直接调用。跨应用协作通过数据维护方提供的方法进行。

### 接口与路由

示例详情要求登录，创建使用菜单权限。会话由 `backend.database.db` 注入，响应使用 `backend.common.response.response_schema`。

```python
# api/v1/item.py
router = APIRouter()


@router.get('/{pk}', summary='获取条目详情', dependencies=[DependsJwtAuth])
async def get_item(db: CurrentSession, pk: int) -> ResponseSchemaModel[GetItemDetail]:
    item = await item_service.get(db=db, pk=pk)
    return response_base.success(data=item)


@router.post('', summary='创建条目', dependencies=[Depends(RequestPermission('item:add')), DependsRBAC])
async def create_item(db: CurrentSessionTransaction, obj: CreateItemParam) -> ResponseModel:
    await item_service.create(db=db, obj=obj)
    return response_base.success()
```

新增接口挂到所属路由组。新应用在 `api/router.py` 汇总版本路由，并在 `backend/app/router.py` 中挂到已有的 `router`。

```python
# backend/app/example/api/router.py
from fastapi import APIRouter

from backend.app.example.api.v1.item import router as item_router
from backend.core.conf import settings

v1 = APIRouter(prefix=settings.FASTAPI_API_V1_PATH)
v1.include_router(item_router, prefix='/items', tags=['条目'])


# backend/app/router.py
from backend.app.example.api.router import v1 as example_v1

router.include_router(example_v1)
```

默认路径为 `GET /api/v1/items/{pk}` 和 `POST /api/v1/items`。路由名称默认取函数名，按项目约定保持唯一，同名时可显式指定 `name`。

## 按需使用的项目能力

- **权限**　`backend.common.security.jwt` 提供 `DependsJwtAuth`、`CurrentToken` 和 `DependsSuperUser`。菜单授权先用 `RequestPermission` 写入菜单或按钮的权限码，再由 `DependsRBAC` 校验。业务方法根据已验证的身份限定对象范围，也可用 `Depends(DataPermissionFilter(Item))` 注入查询条件。
- **分页**　`backend.common.pagination` 提供页码分页 `DependsPagination`、`paging_data(db, statement)`、`PageData[T]` 和游标分页 `DependsCursorPagination`、`cursor_paging_data(db, statement)`、`CursorPageData[T]`。在查询语句中落实数据范围、筛选和稳定排序。
- **事务**　读取使用 `CurrentSession`。需要共同提交的写入共用 `CurrentSessionTransaction`，路由函数正常结束后提交，异常退出回滚。返回 `response_base.fail()` 仍会正常提交。会话默认关闭自动 flush，需要在事务中取得生成值时调用 `await db.flush()`。
- **存储变更**　使用逻辑删除时按 `deleted=0` 读取有效记录，删除时记录自身 ID 和删除时间。启动时创建缺失表。修改已有表时，在保留原结构的开发库上运行 `uv run fba alembic revision -m "变更说明"` 并审阅迁移。`backend/alembic/versions/` 默认被 Git 忽略，交付时包含对应脚本。
- **缓存与文件**　`backend.database.redis.redis_client` 提供异步 Redis 操作，缓存失效时机由读写该数据的业务决定。上传文件可用 `backend.utils.file_ops` 的 `upload_file_verify(file)` 和 `await upload_file(file)`。
- **后台执行**　短时请求后处理可用 `BackgroundTasks`。Worker 任务在 `backend/app/task/tasks/<包>/tasks.py` 中用 `@shared_task` 声明，支持 `async def`。传递可序列化参数，写入时用 `async with async_db_session.begin() as db`。依赖本次写入的任务在提交后投递。固定计划可在 `get_local_beat_schedule()` 中按注册名声明。

## 功能验证

按本次操作确认结果。列表筛选看返回记录和总数，写入看提交后的读取，异步操作看任务完成后的业务状态。

从仓库根目录运行 `uv run pytest <测试路径>`。收集 `backend/` 下的用例会装配应用并更新 Redis。测试库只覆盖通过 `get_db` 和 `get_db_transaction` 注入的会话，应用启动及直接使用 `async_db_session` 的代码仍可访问默认库。
