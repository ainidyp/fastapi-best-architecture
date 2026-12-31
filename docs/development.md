# 本地开发

本页介绍从仓库根目录直接运行 Python 服务的方式。使用 Docker Compose 时，按[部署与运行](deployment.md)准备 `deploy/.env.server` 即可，无需创建本地 `backend/.env`。两种方式默认都会使用主机端口 8000。

直接运行开发 API 需要 Python 3.12 或更高版本、uv、可用的 PostgreSQL 数据库和 Redis。后台消费需要另开 Worker，按计划投递还需要 Beat。

## 1. 安装依赖

```sh
uv python list --only-installed
uv sync --locked
```

项目配置为手动下载 Python。若缺少合适的解释器，可先用 `uv python install 3.12` 安装。`uv sync --locked` 按锁文件同步项目依赖，默认包含开发和检查工具。

## 2. 准备本地配置

已有 `backend/.env` 时直接核对现有值。首次使用可按终端选择一条命令复制[配置模板](../backend/.env.example)。

**PowerShell**

```powershell
if (-not (Test-Path -LiteralPath backend/.env)) {
    Copy-Item -LiteralPath backend/.env.example -Destination backend/.env
}
```

**Bash**

```bash
test -f backend/.env || cp backend/.env.example backend/.env
```

编辑 `backend/.env`。同名进程环境变量优先，配置项区分大小写。

| 配置 | 本地设置 |
| --- | --- |
| `ENVIRONMENT` | 使用 `dev` |
| `DATABASE_HOST`、`DATABASE_PORT`、`DATABASE_USER`、`DATABASE_PASSWORD` | 指向开发 PostgreSQL。用有权在目标库建表的账号 |
| `DATABASE_SCHEMA` | 数据库名，默认 `fba`。使用其他数据库时在本地文件中添加该项 |
| `REDIS_HOST`、`REDIS_PORT`、`REDIS_PASSWORD`、`REDIS_DATABASE` | 使用开发专用的 Redis 资源，应用装配会更新插件缓存 |
| `TOKEN_SECRET_KEY` | 使用本地独立生成的随机密钥，可用下方命令生成 |
| `CELERY_BROKER`、`CELERY_BROKER_REDIS_DATABASE` | 开发默认使用 `redis`，指定任务队列使用的 Redis 逻辑库。选择 `rabbitmq` 时设置 `CELERY_RABBITMQ_*` |

```sh
uv run python -c "import secrets; print(secrets.token_urlsafe(32))"
```

将输出保存到本地 `TOKEN_SECRET_KEY`，保留模板中的其他必填项。邮件及 OAuth2 功能使用各自的服务凭据和回调配置，见[插件体系](plugins.md)。本地配置和密钥不要提交到仓库。

## 3. 根据数据库状态选择操作

**已有开发库**　确认连接目标和主键模式。已有表需要升级时，先核对数据库登记版本与本地迁移文件。已有表但版本为空时，还要核实实际结构。`backend/alembic/versions/` 默认被 Git 忽略，跨环境升级前确认迁移链完整。

```sh
uv run fba alembic current
uv run fba alembic heads
```

**新建空库**　先在 PostgreSQL 中创建配置指定的数据库。API 启动时会创建缺失的表，可直接进入下一步查看接口文档。需要初始账号、菜单等预置数据时，使用下方初始化流程。

> **重建会删除数据。** 仅在确认允许重建的开发环境执行 `uv run fba init`。该命令会在确认后清理相关 Redis 缓存、删除并重建表，再执行初始化 SQL。已有数据需要保留时请使用迁移。

`uv run fba init --auto` 还会在询问是否重建数据库之前覆盖 `backend/.env` 并重新生成令牌密钥。确认重建会终止已有连接并删除整个目标数据库。跳过这一步仍会进入表初始化确认。

初始数据脚本位于 `backend/sql/postgresql/`，按 `DATABASE_PK_MODE` 选择自增或雪花 ID 版本，随后按插件依赖顺序加载插件 SQL。

## 4. 启动并验证 API

```sh
uv run fba --help
uv run fba run
```

默认地址为 `http://127.0.0.1:8000`。访问 [Swagger UI](http://127.0.0.1:8000/docs)、[ReDoc](http://127.0.0.1:8000/redoc) 或 [OpenAPI JSON](http://127.0.0.1:8000/openapi)。接口文档可打开后，再用开发账号验证目标功能的认证与数据读取。

启动失败时，按报错阶段检查配置字段、插件依赖、Redis 连接和数据库建表权限。单独安装插件依赖可用 `uv run fba deps --no-project --plugin <插件名>`。

## 后台进程

按需要在独立终端运行。使用与 API 一致的数据库和消息代理配置。

| 命令 | 用途 |
| --- | --- |
| `uv run fba celery worker` | 启动 gevent Worker，检查任务是否注册和消费 |
| `uv run fba celery beat` | 启动定时调度。会同步计划并投递已有任务，包括清理过期日志 |
| `uv run fba celery flower` | 在默认端口 8555 查看任务与 Worker，默认只读 |

## 数据库变更

在保留变更前结构的验证库上比较模型与实际表结构，运行 `uv run fba alembic revision -m "变更说明"` 生成迁移。没有差异时会跳过文件生成。检查前序版本、字段重命名、数据回填和删除范围。经确认后用 `uv run fba alembic upgrade --revision <目标版本>` 升级，核对旧数据及新读写。

## 测试与代码检查

收集 `backend/` 下的测试会加载 `backend/conftest.py`，装配应用并更新 Redis 中的插件状态。只有通过 `get_db` 和 `get_db_transaction` 注入的会话会切换到 `<DATABASE_SCHEMA>_test`，例如 `fba_test`。`TestClient` 启动时仍会访问默认库。JWT 用户缓存未命中时会从默认库读取用户，登录日志和操作日志也可能通过独立的 `async_db_session` 写入默认库。运行前确认默认库、测试库与 Redis 均可用于测试，并为测试库准备表、数据和测试账号。

```sh
uv run pytest backend/app/admin/tests/api_v1/test_auth.py
uv run --group lint prek run --files backend/main.py
```

将示例路径换成目标文件。全量检查使用 `uv run --group lint prek run --all-files`。钩子可能修改文件，运行后检查工作区差异。
