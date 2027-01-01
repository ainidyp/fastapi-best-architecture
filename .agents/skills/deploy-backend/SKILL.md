---
name: deploy-backend
description: 在本机、Docker Compose 或独立容器中运行后端，准备数据库、部署新版本、更新配置或恢复服务。
---

# 后端部署与运行维护

从仓库根目录执行命令。API 使用已有的 PostgreSQL 数据库和 Redis，启动时创建缺失表并更新 Redis 中的插件信息。首次导入预置数据和升级已有库是独立的[数据库操作](#数据库操作)。

## 本地启动

使用 Python 3.12 及以上版本和 uv。本地配置使用 `backend/.env`，缺少配置文件时可从 `backend/.env.example` 创建。开发环境设置 `ENVIRONMENT=dev`、PostgreSQL、Redis 和 `TOKEN_SECRET_KEY`。`DATABASE_SCHEMA` 指定数据库名，默认 `fba`。进程环境变量优先于文件中的同名配置。

```sh
uv sync --locked
uv run fba run
```

默认 API 地址为 `http://127.0.0.1:8000`。开发环境可访问 `/docs` 和 `/openapi`。用 `uv run fba --help` 查看命令，单独同步插件依赖可用 `uv run fba deps --no-project --plugin <插件名>`。

### 后台进程

按需在独立终端启动。开发环境的 `CELERY_BROKER` 默认使用 Redis，也可设为 `rabbitmq`。任务投递方与 Worker 使用同一 Broker 和队列。

| 目的 | 命令 | 运行方式 |
| --- | --- | --- |
| 消费任务 | `uv run fba celery worker` | gevent Worker，启动日志列出注册任务 |
| 定时投递 | `uv run fba celery beat` | 启动时按名称同步代码计划，执行已启用计划的调度，包括过期日志清理 |
| 查看任务事件 | `uv run fba celery flower` | 默认只读，端口 8555，登录参数见 `uv run fba celery flower --help` |

## Docker Compose 部署

`docker-compose.yml` 在 `fba_network` 中编排应用服务。默认模板使用外部 PostgreSQL、Redis、RabbitMQ 和监控平台。

```mermaid
flowchart LR
    U[浏览器] -->|8000| N[Nginx]
    U -->|8001| A[API]
    N -->|页面| P["front/"]
    N -->|接口、上传、Socket.IO| A
    N -->|任务监控| F[Flower]
    A -->|手动投递| Q[RabbitMQ]
    B[Beat] -->|定时投递| Q
    Q --> W[Worker]
    F --> Q
    A --> D[(PostgreSQL 与 Redis)]
    B --> D
    W --> D
    X[Celery Exporter] --> Q
    L[Alloy] -->|抓取指标| A
    L -->|抓取指标| X
    L --> M[外部监控平台]
```

### 配置与启动

Compose 使用 `deploy/.env.server`，缺少配置文件时可从 `deploy/.env.server.example` 创建。配置容器可访问的连接地址、凭据和独立令牌密钥。API、Worker、Beat 和 Flower 把它挂载到 `/fba/backend/.env`，Exporter 通过 `env_file` 读取全部变量。

- **外部服务**　为 RabbitMQ 账号授权相应 vhost。Exporter 的 `CE_BROKER_URL` 与 Celery 使用相同的连接和 `CELERY_RABBITMQ_VHOST`。Compose 的 `wait-for-it` 等待地址单独写在 `command` 中，默认等待 `host.docker.internal` 的 5432、6379 和 5672 端口，按实际连接目标调整。
- **生产模式**　`ENVIRONMENT=prod` 关闭 OpenAPI 和内置静态文件服务，使用 RabbitMQ 并开启遥测。Flower 的登录参数在 `deploy/supervisor/fba_celery_flower.conf` 中设置。
- **页面与上传**　将前端构建产物放入 `front/`，入口为 `front/index.html`。Nginx 只读挂载该目录，上传文件使用 `fba_static_upload` 卷。

按需先完成数据库初始化或迁移。`config --quiet` 只校验配置，避免输出完整凭据。

```sh
docker compose config --quiet
docker compose up -d --build
docker compose ps
```

| 入口 | 访问内容 |
| --- | --- |
| `http://localhost:8000/` | 前端页面，`/api/`、`/ws/` 和 `/static/upload/` 保留路径转发到 API |
| `http://localhost:8000/flower/` | Flower 任务监控 |
| `http://localhost:8001` | API 直连，开发模式下可打开 `/docs` |

## 独立 API 容器

`Dockerfile` 默认构建 API 镜像。按 `deploy/.env.server.example` 准备 `deploy/.env.server`，配置外部数据库、Redis 和令牌密钥。启用遥测时将 `GRAFANA_OTLP_GRPC_ENDPOINT` 改为独立容器可达的 Alloy gRPC 地址。

以下 POSIX Shell 命令只启动 API，通过 `http://localhost:8001` 访问。

```sh
docker build -t fba_backend_independent .
docker run -d -p 8001:8001 \
  -v "$PWD/deploy/.env.server:/fba/backend/.env" \
  --name fba_server_independent fba_backend_independent
```

## 数据库操作

本地 `uv run fba` 使用 `backend/.env`。Compose 使用 `deploy/.env.server`，先用 `docker compose build fba_server` 构建目标版本镜像。下面的一次性容器命令会跳过 `wait-for-it`，执行时外部服务需已可用。

### 首次导入预置数据

**仅在已获准重建表的环境执行。** `init` 显示数据库、Redis 和主键模式。确认后会清理 Redis 用户和令牌缓存，删除并重建 ORM 表，再执行项目及插件的初始 SQL。

本地运行 `uv run fba init`。Compose 使用以下命令。

```sh
docker compose run --rm --no-deps -w /fba fba_server python -c "from backend.cli import main; main()" init
```

本地交互式配置命令 `uv run fba init --auto` 会先覆盖 `backend/.env` 并生成新令牌密钥，再询问是否重建整个数据库。确认重建会终止已有连接并删除目标库。跳过重建仍会进入表初始化确认。

### 升级已有库

`backend/alembic/versions/` 默认被 Git 忽略，交付时带上完整版本链。用 `current` 查看数据库登记版本，`heads` 查看当前脚本的版本头。已有表但没有版本记录时，依据现有结构和已执行的数据变更确定迁移起点。

本地使用 `uv run fba alembic current` 和 `uv run fba alembic heads`。Compose 使用以下命令。

```sh
docker compose run --rm --no-deps -w /fba fba_server python -c "from backend.cli import main; main()" alembic current
docker compose run --rm --no-deps -w /fba fba_server python -c "from backend.cli import main; main()" alembic heads
```

根据备份和版本兼容性安排升级。在获准升级的库上将 `<目标版本>` 替换为实际版本号。本地使用 `uv run fba alembic upgrade --revision "<目标版本>"`。Compose 使用以下命令。

```sh
docker compose run --rm --no-deps -w /fba fba_server python -c "from backend.cli import main; main()" alembic upgrade --revision "<目标版本>"
```

使用 `current` 查看升级后的数据库版本，根据本次迁移内容确认实际结果。

## 更新与维护

| 操作 | Compose 命令或位置 |
| --- | --- |
| 查看服务与启动日志 | `docker compose ps`、`docker compose logs --tail 100 <服务名>` |
| 查看进程日志 | Supervisor 的 `/var/log/fba` 对应宿主机 `logs/fba/` |
| 重启服务 | `docker compose restart <服务名>` |
| 更新应用、依赖或 Supervisor 配置 | `docker compose up -d --build <服务名>` |
| 应用新的 `deploy/.env.server` | `docker compose up -d --force-recreate <服务名>`，指定读取该配置的服务 |
| 重载 Nginx | 修改 `deploy/nginx.conf` 后执行 `docker compose exec fba_nginx nginx -t`，通过后执行 `docker compose exec fba_nginx nginx -s reload` |
| 更新前端 | 替换 `front/` 中的构建产物 |

独立容器用 `docker logs fba_server_independent` 查看启动输出，进程日志在容器内 `/var/log/fba/`。

**任务与监控**　`GET /api/v1/tasks/registered` 查看注册名。Worker 日志和 Flower 事件反映执行过程，业务数据反映实际结果。Compose 默认将 OTLP 发往 `fba_alloy:4317`。`deploy/config.alloy` 定义 API、Granian 和 Celery Exporter 的采集目标，`fba_alloy` 的 `LOKI_ENDPOINT`、`PROMETHEUS_ENDPOINT`、`TEMPO_ENDPOINT` 指定转发地址。

**恢复服务**　换版前保留在用镜像标识和配置。恢复时使用与现有数据结构兼容的镜像和配置重建相关容器，再访问目标功能。恢复数据需另行依据备份和授权处理。
