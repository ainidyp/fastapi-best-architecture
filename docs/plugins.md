# 插件体系

插件位于 `backend/plugin/<插件名>/`，可以向已有应用增加路由，也可以自行组织接口或提供内部功能。HTTP 插件与内置应用运行在同一个 API 进程中，共用项目的认证、数据库会话和异常处理机制。

## 仓库内的插件

下表列出仓库提供的插件及默认路由前缀。实际启用状态由运行环境决定。

| 插件 | 功能 | 接入方式 | 默认路径 |
| --- | --- | --- | --- |
| [config](../backend/plugin/config/README.md) | 系统参数及动态配置 | 扩展级 | `/api/v1/sys/configs` |
| [dict](../backend/plugin/dict/README.md) | 字典类型和字典数据 | 扩展级 | `/api/v1/sys/dict-types`、`/api/v1/sys/dict-datas` |
| [notice](../backend/plugin/notice/README.md) | 通知公告管理 | 扩展级 | `/api/v1/sys/notices` |
| [email](../backend/plugin/email/README.md) | 发送邮件验证码 | 应用级 | `/api/v1/emails` |
| [oauth2](../backend/plugin/oauth2/README.md) | GitHub、Google 授权及账号关联 | 应用级 | `/api/v1/oauth2` |

默认必需插件为 `dict`。关闭 `RBAC_ROLE_MENU_MODE` 时还需要 `casbin_rbac`，该插件未随当前仓库提供。邮件和第三方授权需要配置对应服务的凭据。

## 插件清单和装配

项目根据目录中的 `__init__.py` 发现插件包，使用目录名作为标识。`plugin.toml` 中的 `[plugin]` 描述插件版本、适用的框架版本和依赖。`depends_on` 引用其他插件的目录名。

- **扩展级**　以 `config` 为例，`[app]` 的 `extend = "admin"` 指定宿主，`api/v1/sys/config.py` 的相对目录对应宿主的系统路由组。清单的 `[api.config]` 指定 `/configs` 前缀及标签。
- **应用级**　例如 `email` 在 `[app]` 中声明 `router = ["v1"]`，由 `api/router.py` 导出名为 `v1` 的路由对象，插件自行设置前缀。
- **能力型**　清单包含 `[plugin]` 及可选的 `[settings]`，不声明 HTTP 路由。当前应用的路由和 Hooks 装配只遍历扩展级及应用级插件。

安装预检会校验清单、文件结构、版本兼容性和资源冲突。对于 `depends_on` 声明的依赖，预检检查对应插件是否已安装。

`build_final_router()` 对扩展级和应用级插件按依赖排序，先注入扩展路由，再汇总内置路由，最后挂载应用级路由。加载 Hooks 时，只有这两类插件中已启用的插件参与排序。依赖插件即使已安装，也需要满足相应阶段的加载条件。

## 配置、数据和运行状态

| 位置 | 用途 |
| --- | --- |
| `requirements.txt` | 插件专用 Python 依赖。API 启动时按需安装 |
| `plugin.toml` 的 `[settings]` | 大写配置键及默认值，加载规则见[基础框架](framework.md) |
| `model/__init__.py` | 导出插件模型和关联表，参与统一模型发现 |
| `sql/postgresql/` | 自增主键使用 `init.sql`、`destroy.sql`，雪花主键使用 `init_snowflake.sql`、`destroy_snowflake.sql` |
| `hooks.py` | `setup` 参与应用装配，`lifespan` 管理进程资源，`otel` 接入遥测 |
| `tasks.py` | 已启用插件的后台任务入口，Worker 启动时发现 |

运行时发现 ORM 表或存在 `sql/` 目录时，校验器要求四份 SQL 文件齐全。安装预检依据 `model/` 或 `sql/` 目录是否存在判断，即使空的模型目录也会触发检查。

插件装配时会更新 Redis 中的插件信息。切换启用状态后，各入口读取状态的时机不同。

| 入口 | 生效方式 |
| --- | --- |
| HTTP 路由 | 每次请求由 `PluginStatusChecker` 检查启用状态。停用后路由仍可能出现在 OpenAPI 中 |
| 应用 Hooks | 应用装配时加载，重启 API 后按新状态装配 |
| 后台任务 | Worker 启动时发现，重启相应 Worker 后更新注册的任务 |
| 进程内直接调用 | 由具体调用逻辑决定。直接调用插件方法不会自动经过 HTTP 路由的状态检查 |

## 安装、启停和移除

在仓库根目录使用 CLI。安装与卸载限开发环境。后端 ZIP 使用一个顶层目录，包含 `README.md`、`__init__.py`、`plugin.toml` 及实现文件。先核对来源、依赖、配置和数据影响，再运行预检。

```sh
uv run fba add --path "/path/to/plugin.zip" --dry-run
```

按需要选择操作：

| 目标 | 入口与效果 |
| --- | --- |
| 从 ZIP 安装 | `uv run fba add --path "/path/to/plugin.zip"`。可能追加插件的环境配置、安装依赖、创建表和执行初始化 SQL。`--no-sql` 只跳过 SQL 脚本 |
| 单独同步插件依赖 | `uv run fba deps --no-project --plugin <插件名>` |
| 切换启用状态 | 超级管理员调用 `PUT /api/v1/sys/plugins/{plugin}/status`。该接口切换当前值，重复调用会再次切换 |
| 从 CLI 移除 | `uv run fba remove` 选择插件。必需插件受保护。默认会尝试执行销毁 SQL，随后卸载依赖、备份并移除插件文件 |

卸载后，配置加载器不再读取该插件 `plugin.toml` 中的 `[settings]`。如果全局 Settings 的必填字段依赖这些默认值，且环境中没有其他来源，API 或 CLI 下次启动时会因缺少配置而失败。卸载前应核对这些字段及仍在使用它们的组件。

移除前确认数据保留和恢复方式，插件 ZIP 只备份文件。管理接口与 CLI 对 SQL 的处理不同，管理接口的安装和卸载方法未调用 CLI 的初始化或销毁 SQL 流程。

安装、更新或移除插件后，重启 API 并核对配置和目标接口。涉及后台任务时，重启相应 Worker 并核对注册名。
