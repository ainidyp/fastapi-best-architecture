---
name: diagnose-issue
description: 根据异常现象定位尚不明确的原因，解释请求、数据、插件或后台任务为什么与预期不符。适用于只查原因，或需要先定位再修复的问题。
---

# 问题诊断与定位

先把现象说到能指向一次具体操作。例如“清空角色菜单后提示失败，重新打开菜单已经为空”。这里有两个可以分别观察的结果，接口如何表达成功，以及后续读取到了什么。

从最能解释差异的位置开始。已有具体请求时，沿实际挂载的路由找处理函数。已知某条记录的状态时，也可以从读取条件或最后一次写入反向追踪。用同一操作的输入、响应、日志或数据判断两边从哪一步开始出现差异。下一步取决于已有证据能排除什么。

## 为什么关联已清空，接口却返回失败

以现有角色收到 `PUT /api/v1/sys/roles/{pk}/menus`、请求体为 `{"menu_ids": []}` 为例。按当前源码，在授权通过、角色存在且写入正常完成的情况下，可以沿下面的路径解释这个现象。

```mermaid
flowchart TD
    A["路由接收空的 menu_ids"] --> B["RoleService 调用 update_menus"]
    B --> C["DAO 删除该角色的原关联"]
    C --> D["空列表无需插入，返回列表长度 0"]
    D --> E["Service 清理关联用户缓存并返回 0"]
    E --> F["路由按 count 大于 0 判断，返回失败响应"]
    F --> G["函数正常返回，事务提交"]
    G --> H["再次查询时关联为空"]
```

相关文件在 `backend/app/admin/` 下。

- `crud/crud_role.py` 的 `update_menus` 返回 `len(obj.menu_ids)`。这个值说明新集合的大小，无法反映先前删除了几条记录。
- `service/role_service.py` 的 `update_role_menu` 把这个值传回 `api/v1/sys/role.py`。路由只在 `count > 0` 时返回成功。
- `backend/common/response/response_schema.py` 的 `response_base.fail()` 构造一个响应模型，默认业务码为 `400`。`backend/database/db.py` 中的 `get_db_transaction` 通过异常退出判断回滚，正常返回这个对象会走提交路径。

由此能解释错误提示来自哪里。若业务允许清空，操作的成功条件是目标关联集合已生效。修正应落在替换集合的结果约定及路由判断。要确定某次请求是否确实已提交，可从独立会话或后续读取确认该角色的关联。

## 按已有线索找入口

| 当前掌握的现象 | 有区分力的证据和项目位置 |
| --- | --- |
| 接口响应与预期不同 | 分开读取 HTTP 状态、响应体 `code` 和 `data`。路由正常返回看 `response_base`，抛出异常看 `backend/common/exception/exception_handler.py` |
| 登录后权限与当前角色不一致 | `backend/common/security/jwt.py` 验证令牌与 Redis 会话，`user_service.get_jwt_user` 加载用户资料，`backend/common/security/rbac.py` 使用请求中的角色和权限标识。对照同一用户的认证资料和实际授权判断 |
| 写入后读到旧值 | 对照写入与读取使用的数据源、事务提交时点和实际读取路径。`flush()` 后同一会话可读到待提交的变化。缓存命中时读取可能完全绕过数据库 |
| 插件接口找不到或提示停用 | 路径由 `backend/plugin/router.py` 的挂载结果决定。已挂载接口由 `backend/plugin/status.py` 按请求读取 Redis 中的启用状态。进程内方法调用不经过这个依赖 |
| 配置已修改但行为未变 | 对照发生问题的进程实际读取的配置源。`backend/core/conf.py` 加载全局设置，`backend/utils/dynamic_config.py` 只更新当前进程，实例构造时取过的值还取决于构造时机 |
| 代理访问和直连结果不同 | Compose 默认从 `8000` 进入 Nginx，`8001` 直连 API。用同一方法和路径比较结果，再对照 `deploy/nginx.conf` 的转发规则 |

## 如何判断后台任务执行到了哪一步

手动执行 `POST /api/v1/schedulers/{pk}/execute` 时，`backend/app/task/service/scheduler_service.py` 的 `execute` 读取计划并调用 `send_task`。当前接口返回通用成功响应，未返回 Celery 任务 ID。手动执行直接投递，定时触发才涉及 Beat 的到期判断。

| 已知信息 | 可以追到的对象 |
| --- | --- |
| 调度 ID | 数据库中的计划、任务注册名和参数 |
| 注册名 | Worker 中对应的任务函数，`GET /api/v1/tasks/registered` 可查看注册情况 |
| Celery 任务 ID | 一次投递对应的 Worker 事件、日志和可用的结果记录 |
| 结果记录主键 | `GET /api/v1/task-results/{pk}` 返回的那条已保存结果 |

例如，`backend/app/task/tasks/db_log/tasks.py` 中的清理任务设置了 `ignore_result=True` 并保留错误记录。一次正常执行只处理一批过期日志。没有成功记录、仍存在过期数据，都不足以单独判定任务未执行。可以结合执行时间、Worker 事件和符合条件的记录变化判断这一次的结果。

## 说明定位结果

将触发条件、已观察到的差异和产生差异的具体实现连起来，交代原因及处理位置。源码能证明某条路径会产生什么结果，运行记录能证明某次操作实际走了哪条路径。证据不足时说明还缺哪项能区分原因的信息。

只请求定位时交付诊断结论。请求同时修复时，按已确定的原因调整对应实现，用原来的触发条件确认结果。
