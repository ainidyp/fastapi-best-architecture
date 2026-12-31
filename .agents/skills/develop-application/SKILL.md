---
name: develop-application
description: 在 backend/app 中创建或维护内置业务应用，开发接口、业务规则、数据读写和后台操作。适用于需求明确的功能开发、修复与重构。
---

# 内置应用开发

已有功能从本次要改变的操作入手。例如，角色列表增加筛选条件，沿 `get_roles_paginated` 找到查询参数、Service 传参和 DAO 的查询表达式。只调整筛选时，模型和路由挂载可以沿用。

新功能按业务对象和规则的归属选择位置。Admin 维护用户、角色等系统数据，Task 维护调度计划和任务结果。需要独立维护一组新业务时，在 `backend/app/` 下建立应用包。

## 组织业务代码

以 `backend/app/admin/` 的角色管理为例，按功能需要选用以下位置。

| 位置 | 代码如何组织 |
| --- | --- |
| `api/v1/sys/role.py` | `get_roles_paginated`、`create_role` 等路由函数接收 HTTP 输入、声明权限和会话依赖、返回结果 |
| `schema/role.py` | `RoleQueryParam`、`CreateRoleParam`、`GetRoleDetail` 分别描述查询、创建和详情契约 |
| `service/role_service.py` | `RoleService` 维护业务规则，调用方使用模块实例 `role_service` |
| `crud/crud_role.py` | `CRUDRole` 封装数据库操作，调用方使用 `role_dao` |
| `model/role.py` | `Role` 定义表、字段和约束，模型包导出实体和关联表 |

按业务动作命名公开方法。`role_service.update_role_menu` 表达要完成的操作，`role_dao.get_by_name` 表达查询依据。少量参数可直接传值。输入契约与操作的字段、含义和可写范围一致时可直接传入 Schema。内部计算和集成所用的类型放在使用它们的模块。

路由、命令和任务各自管理执行上下文。多个入口执行同一业务操作时，调用维护该规则的 Service。已有公开方法能完成的操作可直接调用。例如部门 Service 决定可见数据，`get_tree_data(records)` 只组织父子关系。

## 接入新应用的 HTTP 路由

以应用包 `catalog` 中的 `api/v1/item.py` 导出 `router` 为例。文件和包使用小写下划线命名。应用在 `api/router.py` 汇总接口。

```python
from fastapi import APIRouter

from backend.app.catalog.api.v1.item import router as item_router
from backend.core.conf import settings

v1 = APIRouter(prefix=settings.FASTAPI_API_V1_PATH)
v1.include_router(item_router, prefix='/items', tags=['条目'])
```

在 `backend/app/router.py` 导入并挂到现有的 `router`。

```python
from backend.app.catalog.api.router import v1 as catalog_v1

router.include_router(catalog_v1)
```

这样 `@router.get('/{pk}')` 的默认访问路径是 `GET /api/v1/items/{pk}`。有多个相关资源时，可像 Admin 一样在 `api/v1/sys/__init__.py` 组织路由组。最终路由名称默认取函数名，在同一应用实例中保持唯一。

## 按状态分页查询角色

`GET /api/v1/sys/roles?status=0` 获取停用角色。下面是同一次请求在 Admin 各文件中的关键片段，省略导入和其他方法。

```mermaid
sequenceDiagram
    participant C as 调用方
    participant A as 角色接口
    participant S as RoleService
    participant D as CRUDRole
    participant P as 分页器
    participant DB as PostgreSQL
    C->>A: GET /api/v1/sys/roles?status=0
    A->>S: get_list(db, name, status)
    S->>D: get_select(name, status)
    D-->>S: 带筛选和排序的查询表达式
    S->>P: paging_data(db, role_select)
    P->>DB: 查询匹配总数和当前页
    DB-->>P: 查询结果
    P-->>S: 分页数据
    S-->>A: 角色列表和分页信息
    A-->>C: code、msg、data
```

**输入和接口**　查询模型继承 `SchemaBase`。`DependsPagination` 提供分页参数，`CurrentSession` 注入读取会话。

```python
# schema/role.py
class RoleQueryParam(SchemaBase):
    name: str | None = Field(None, description='角色名称')
    status: int | None = Field(None, description='状态')


# api/v1/sys/role.py
@router.get('', summary='分页获取所有角色', dependencies=[DependsJwtAuth, DependsPagination])
async def get_roles_paginated(
    db: CurrentSession,
    query: Annotated[RoleQueryParam, Query()],
) -> ResponseSchemaModel[PageData[GetRoleDetail]]:
    page_data = await role_service.get_list(db=db, name=query.name, status=query.status)
    return response_base.success(data=page_data)
```

**业务读取和查询**　`role_dao.get_select` 只构造语句。`paging_data` 用同一筛选范围取得总数和当前页。`status=0` 是有效条件，使用 `is not None` 区分未传值。

```python
# service/role_service.py
class RoleService:
    @staticmethod
    async def get_list(*, db: AsyncSession, name: str | None, status: int | None) -> dict[str, Any]:
        role_select = await role_dao.get_select(name=name, status=status)
        return await paging_data(db, role_select)


role_service = RoleService()


# crud/crud_role.py
class CRUDRole(CRUDPlus[Role]):
    async def get_select(self, name: str | None, status: int | None) -> Select:
        filters = {'deleted': 0}
        if name is not None:
            filters['name__like'] = f'%{name}%'
        if status is not None:
            filters['status'] = status
        return await self.select_order('id', **filters)


role_dao = CRUDRole(Role)
```

`CRUDPlus` 来自 `sqlalchemy_crud_plus`。复杂关联可以直接使用 SQLAlchemy 的 `select`、`join` 和 `where`，如 `CRUDRole.get_menus`。游标分页使用 `backend/common/pagination.py` 中的 `DependsCursorPagination`、`cursor_paging_data` 和 `CursorPageData[T]`，查询按稳定且可区分记录的字段排序。

## 创建角色与提交事务

以创建角色为例。`RequestPermission` 在角色菜单模式下写入权限标识，随后 `DependsRBAC` 执行授权。`CurrentSessionTransaction` 将同一事务会话传给业务操作。

```python
@router.post(
    '',
    summary='创建角色',
    dependencies=[Depends(RequestPermission('sys:role:add')), DependsRBAC],
)
async def create_role(db: CurrentSessionTransaction, obj: CreateRoleParam) -> ResponseModel:
    await role_service.create(db=db, obj=obj)
    return response_base.success()
```

角色业务要求有效角色名称唯一。`RoleService.create` 通过 `role_dao.get_by_name` 查询有效记录，重名时抛出 `errors.ConflictError(msg=t('error.role.exists'))`，否则调用 `role_dao.create(db, obj)`。DAO 使用 `await self.create_model(db, obj)` 写入。`Role` 上的 `(name, deleted)` 唯一约束保证并发写入遵循同一规则。

- **输入和输出**　身份、归属等服务端已知信息由业务操作补充。部分更新可用 `obj.model_dump(exclude_unset=True)` 区分省略字段与显式空值。响应模型只声明公开字段，从 ORM 属性读取可使用 `ConfigDict(from_attributes=True)`。雪花模式下该设置也会影响 `SchemaBase` 对 `id` 的序列化。
- **事务**　`backend/database/db.py` 的事务依赖在路由函数正常结束后提交，异常退出时回滚。自动 flush 已关闭，事务内需要生成的 ID 或查询待写入的记录时使用 `await db.flush()`。`response_base.fail()` 返回响应对象，事务仍会正常退出。要中止写入时抛出相应的业务异常。
- **操作结果**　按调用方要达到的状态判断成功。例如替换关联集合时，空集合可以表示清空，插入行数只反映新增了多少条关联。

## 模型与表结构

在 `model/` 下按实体定义类，从 `model/__init__.py` 导出模型和关联表，供 `backend/utils/dynamic_import.py` 统一发现。`backend/common/model.py` 提供三种常用基类。

| 基类 | 适用方式 |
| --- | --- |
| `MappedBase` | 声明式映射，常规主键可写作 `id: Mapped[id_key]` |
| `DataClassBase` | 需要数据类构造行为时使用，生成的主键用 `mapped_column(init=False)` |
| `Base` | 在数据类基础上提供时间和逻辑删除字段 |

`DATABASE_PK_MODE` 决定 `id_key` 使用自增或雪花 ID。以角色模型的主键、名称和约束为例，以下省略其余字段。

```python
class Role(Base):
    __tablename__ = 'sys_role'
    __table_args__ = (sa.UniqueConstraint('name', 'deleted', name='uk_sys_role_name_deleted'),)

    id: Mapped[id_key] = mapped_column(init=False)
    name: Mapped[str] = mapped_column(sa.String(32), comment='角色名称')
```

角色查询用 `deleted=0` 选取有效数据，逻辑删除把自身 ID 写入 `deleted` 并记录删除时间。同一名称因此可以再次使用。

API 启动会在默认库创建缺失表。修改已有表时，在保留原结构的开发库上用 `uv run fba alembic revision -m "变更说明"` 生成迁移，结合存量数据审阅脚本。`backend/alembic/versions/` 默认被 Git 忽略，交付时包含所需版本文件。初始数据位于 `backend/sql/`，已有库的数据变化随升级处理。

## 业务需要的其他能力

**身份和数据范围**　要求已登录的接口使用 `DependsJwtAuth`，取令牌值用 `CurrentToken`，超级管理员专用操作用 `DependsSuperUser`。接口的菜单权限码与菜单或按钮数据对应。对象可见范围由业务确定，例如 `api/v1/sys/dept.py` 的部门树用 `DataPermissionFilter(Dept)` 生成条件，Service 传给 DAO 参与筛选。按对象修改数据时将适用范围落实到实际写入。

**文件上传**　Admin 的 `api/v1/sys/file.py` 直接使用 `backend/utils/file_ops.py`。路由取得 `UploadFile` 后调用 `upload_file_verify(file)` 校验文件，再用 `await upload_file(file)` 保存，返回 `/static/upload/{filename}`。这种操作可以直接组合已有能力。

**缓存和提示**　角色菜单变更会影响关联用户的认证资料。`backend/app/admin/utils/cache.py` 的 `user_cache_manager.clear_by_role_id` 按角色找到对应用户并清理缓存。涉及缓存时，按后续请求实际使用的数据安排失效时机。业务异常位于 `backend.common.exception.errors`，翻译使用 `backend.common.i18n.t` 和 `backend/locale/` 下的语言文件。

**后台业务**　请求结束后的短操作可参考登录日志使用的 `BackgroundTasks`。交给 Worker 的内置任务放在 `backend/app/task/tasks/` 对应包的 `tasks.py`。参数传递可序列化的业务数据，任务自己取得会话。以下取自 `db_log/tasks.py`，日志保留规则由 Admin 维护。

```python
@shared_task(ignore_result=True, store_errors_even_if_ignored=True)
async def delete_db_login_log() -> str:
    async with async_db_session.begin() as db:
        await login_log_service.delete_expired(db=db)
    return 'Success'
```

调用方可用任务的 `.delay(...)` 投递。任务需要读取刚写入的数据时，投递点放在事务提交之后。固定计划可在 `get_local_beat_schedule()` 中按任务注册名声明，运行期间维护的计划可使用调度接口。

## 从调用方确认结果

对上面的筛选，使用包含两种状态的角色数据，比较省略 `status` 和传入 `status=0` 时的 `data.items` 与 `data.total`。对创建操作，提交后通过查询接口读取新角色。后台清理则看执行后符合条件的日志变化。

从仓库根目录运行 `uv run pytest <测试路径>`。收集 `backend/` 下的测试会装配应用并更新 Redis 插件状态。`backend/conftest.py` 只将 `get_db` 和 `get_db_transaction` 注入的会话切换到 `<DATABASE_SCHEMA>_test`。启动、认证和日志等直接使用 `async_db_session` 的路径仍可访问默认库，运行前确认两库及 Redis 均可用于测试。
