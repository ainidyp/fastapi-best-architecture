---
name: deploy-backend
description: 准备和运行本地后端，使用 Docker Compose 或独立容器部署、更新和恢复服务。包括数据库准备、进程管理、配置生效和运行状态确认。
---

# 后端部署与运行维护

从仓库根目录执行命令。根据要运行的服务选择入口。常规启动使用已有数据库，首次导入预置数据和已有库升级见下文的数据库操作。

```mermaid
flowchart TD
    A{要运行什么} -->|本地开发| B["Python 与 uv，backend/.env"]
    B --> C["uv run fba run"]
    B --> D["按需单独启动 Worker、Beat 或 Flower"]
    A -->|多服务部署| E["Compose，deploy/.env.server"]
    E --> F["按编排启动应用、代理和采集服务"]
    A -->|只运行 API 容器| G["构建 Dockerfile 的默认镜像"]
    G --> H["挂载配置，发布 8001"]
```

## 本地 Python 开发

项目要求 Python 3.12 及以上，`pyproject.toml` 将解释器下载策略设为手动。用 `uv python list --only-installed` 查看可用解释器，`uv sync --locked` 安装锁定的开发依赖。

首次运行时从 `backend/.env.example` 复制一份 `backend/.env`，保留已有环境的实际值。开发模式使用 `ENVIRONMENT=dev`。设置 PostgreSQL、Redis 和独立的 `TOKEN_SECRET_KEY`，进程环境变量优先于环境文件。`DATABASE_SCHEMA` 是目标数据库名，默认 `fba`。

```sh
uv run fba --help
uv run fba run
```

直接运行的 API 默认监听 `127.0.0.1:8000`。开发环境通过 `http://127.0.0.1:8000/docs` 查看接口，`/openapi` 返回接口定义。导入应用会准备插件依赖并更新 Redis 中的插件信息。单独同步一个插件的依赖可用 `uv run fba deps --no-project --plugin <插件名>`。

### 需要后台执行时

在独立终端启动所需进程。开发模式下 `CELERY_BROKER` 默认使用 Redis，也可指定 RabbitMQ。投递方和消费者需要连接同一 Broker 和队列。

| 目的 | 本地命令 | 运行效果 |
| --- | --- | --- |
| 消费任务 | `uv run fba celery worker` | 用 gevent Worker 加载任务，启动日志可见注册名 |
| 定时投递 | `uv run fba celery beat` | 按名称同步代码计划，加载数据库计划，到期后投递，包括过期日志清理 |
| 查看任务事件 | `uv run fba celery flower` | 默认端口 8555，只读模式。登录参数见 `uv run fba celery flower --help` |

## Docker Compose 部署

直接使用 Docker 和 Compose 即可。仓库的 `docker-compose.yml` 建立 `fba_network`，PostgreSQL、Redis、RabbitMQ 和监控平台由外部提供。下面是使用仓库配置模板时的主要连接。

```mermaid
flowchart LR
    U[浏览器] -->|8000| N[Nginx]
    U -->|8001 直连| A[API]
    N -->|页面| P["front/"]
    N -->|接口、上传和 Socket.IO| A
    N -->|任务监控| F[Flower]
    A --> DB[(PostgreSQL)]
    A --> R[(Redis)]
    A -->|投递| MQ[RabbitMQ]
    B[Beat] --> DB
    B --> R
    B -->|定时投递| MQ
    MQ --> W[Worker]
    W --> DB
    W --> R
    F --> MQ
    X[Celery Exporter] --> MQ
    L[Alloy] -->|抓取指标| A
    L -->|抓取指标| X
    L --> M[外部监控平台]
```

### 准备容器可用的配置

首次使用将 `deploy/.env.server.example` 复制为 `deploy/.env.server`。API、Worker、Beat 和 Flower 将该文件挂到 `/fba/backend/.env`。Exporter 通过 `env_file` 接收其中全部变量。

- **数据库和缓存**　使用容器可达的 PostgreSQL、Redis 地址及凭据。目标数据库需已创建，API 启动会在默认库创建缺失表。Redis 的主库和 Celery 使用的逻辑库分别配置。
- **消息代理**　模板使用 RabbitMQ。创建对应 vhost 并为应用账号授权。Exporter 的 `CE_BROKER_URL` 引用 RabbitMQ 连接字段和 `CELERY_RABBITMQ_VHOST`，使采集服务与 Celery 使用同一 Broker。
- **启动等待**　Compose 的 `wait-for-it` 地址直接写在服务的 `command` 中。模板里 API 等待 `host.docker.internal` 上的 5432、6379，Celery 进程等待 5672。更换外部地址、端口或 Broker 时同步调整等待目标。Docker Desktop 可用该主机名访问宿主机。
- **环境模式**　填入实际令牌密钥和所用服务的凭据。`ENVIRONMENT=prod` 会关闭 OpenAPI 和内置静态文件、使用 RabbitMQ 并开启遥测。Compose 中 Flower 的登录参数由 `deploy/supervisor/fba_celery_flower.conf` 提供。
- **页面和上传**　前端构建产物放在 `front/`，入口为 `front/index.html`。Nginx 只读挂载页面目录，API 的上传文件由 `fba_static_upload` 卷保存。

### 启动和访问

只解析配置可用 `docker compose config --quiet`，列出服务可用 `docker compose config --services`，避免输出展开的凭据。若需要首次导入数据或升级数据库，在启动目标版本前按下面的数据库操作处理。

```sh
docker compose up -d --build
docker compose ps
```

仓库只发布 Nginx 和 API 两个端口。Nginx 的 `depends_on` 指向 API 和 Flower，具体转发规则在 `deploy/nginx.conf`。

| 入口 | 提供的内容 |
| --- | --- |
| `http://localhost:8000/` | 前端页面及资源 |
| `http://localhost:8000/api/`、`/ws/`、`/static/upload/` | 保留原路径转发给 API |
| `http://localhost:8000/flower/` | 转发给 Flower 的 8555 端口 |
| `http://localhost:8001` | API 直连，开发模式可打开 `/docs` |

## 独立 API 容器

`Dockerfile` 默认构建 `fba_server`。准备容器可用的 `deploy/.env.server` 以及外部数据库和 Redis。启用遥测时，将 Shell 变量 `ALLOY_ENDPOINT` 设为该容器可访问的 Alloy gRPC 地址。以下为 POSIX Shell 示例。

```sh
docker build -f Dockerfile -t fba_backend_independent .
docker run -d -p 8001:8001 \
  -e GRAFANA_OTLP_GRPC_ENDPOINT="$ALLOY_ENDPOINT" \
  -v "$PWD/deploy/.env.server:/fba/backend/.env" \
  --name fba_server_independent fba_backend_independent
```

通过 `http://localhost:8001` 访问 API。此方式直接运行镜像中的 Supervisor，Worker、Beat 和反向代理由使用方另行安排。

## 数据库操作

选择与目标库现状相符的操作。应用启动时的建表只创建缺失表。预置数据由初始化命令导入，已有表结构通过迁移升级。数据库写入和重建操作限于已获授权的目标环境。

### 首次导入预置数据

**`init` 会重建表。** 确认后，命令清理 Redis 中相关用户和令牌键，删除并重建 ORM 元数据中的表，按主键模式执行项目及插件初始化 SQL。用命令显示的数据库、Redis 和主键模式识别操作目标。

本地使用 `uv run fba init`。另有交互式的 `uv run fba init --auto`，会先覆盖 `backend/.env` 并生成新令牌密钥，再询问是否重建整个数据库。确认重建会终止已有连接并删除目标库。跳过数据库重建仍会进入表初始化确认。

Compose 使用一次性 API 容器。先准备 `deploy/.env.server`，让容器能够连接 PostgreSQL 和 Redis，再执行以下命令。指定命令会替换原启动命令并跳过 `wait-for-it`。

```sh
docker compose build fba_server
docker compose run --rm --no-deps -w /fba fba_server python -c "from backend.cli import main; main()" init
```

首次导入完成后，可通过实际的登录及菜单读取确认预置数据是否可用。

### 已有库升级

`alembic current` 显示数据库登记的版本，`alembic heads` 显示当前环境可用脚本的版本头。已有表而没有版本记录时，结合实际表结构和已执行的数据变更确定迁移起点。`backend/alembic/versions/` 默认被 Git 忽略，部署时带上所需版本链。容器使用镜像中的脚本，脚本变更后重新构建 `fba_server`。

本地查看版本使用 `uv run fba alembic current` 和 `uv run fba alembic heads`。Compose 对应命令如下。

```sh
docker compose run --rm --no-deps -w /fba fba_server python -c "from backend.cli import main; main()" alembic current
docker compose run --rm --no-deps -w /fba fba_server python -c "from backend.cli import main; main()" alembic heads
```

根据备份、应用与数据库的兼容性安排升级时机。在获准升级的库上将 `<目标版本>` 替换为实际版本号。本地使用 `uv run fba alembic upgrade --revision "<目标版本>"`。Compose 使用以下命令。

```sh
docker compose run --rm --no-deps -w /fba fba_server python -c "from backend.cli import main; main()" alembic upgrade --revision "<目标版本>"
```

升级后用登记版本和相关接口对存量数据的实际读写确认结果。

## 运行维护

### 观察服务

`docker compose ps` 查看容器状态，`docker compose logs --tail 100 <服务名>` 查看启动输出。启动停在 `wait-for-it` 时，从容器到配置的外部地址判断连通性。Supervisor 启动后，`/var/log/fba` 对应宿主机 `logs/fba/`，各进程日志以服务名命名。独立容器使用 `docker logs fba_server_independent` 查看启动输出，进程日志在容器内 `/var/log/fba/`。

- **接口和页面**　用同一条实际 `/api/v1/` 请求比较 API 直连和 Nginx 转发结果。直连正常而代理异常时，沿 Nginx 路径和上游地址定位。页面资源由 `front/index.html` 和 `front/assets/` 提供。
- **后台执行**　`GET /api/v1/tasks/registered` 可查看 Worker 注册名。手动执行接口调用 `send_task` 后返回，消费情况可从 Worker 日志、Flower 事件及业务数据中确认。定时任务还取决于 Beat 实际加载的计划、周期和时区。
- **监控**　Compose 内 OTLP 默认发往 `fba_alloy:4317`。`deploy/config.alloy` 抓取 API 的 `fba_server:8001/metrics/`、Granian 的 `fba_server:8002` 和 `fba_celery_exporter:9808`。`fba_alloy` 的 `LOKI_ENDPOINT`、`PROMETHEUS_ENDPOINT`、`TEMPO_ENDPOINT` 决定转发目的地。按目标时间范围查看日志、指标或链路。

### 让变更生效

| 变更 | 操作 |
| --- | --- |
| 应用代码、依赖或 Supervisor 配置 | `docker compose up -d --build <服务名>` 重建使用这些文件的服务 |
| `deploy/.env.server` | `docker compose up -d --force-recreate <服务名>` 让相关进程和使用 `env_file` 的 Exporter 重新取得配置 |
| `deploy/nginx.conf` | 先 `docker compose exec fba_nginx nginx -t`，通过后执行 `docker compose exec fba_nginx nginx -s reload` |
| 前端构建产物 | 更新挂载的 `front/` 目录，后端镜像可以沿用 |
| 原配置下重启进程所在的容器 | `docker compose restart <服务名>` |

换版前保留当前镜像标识和可恢复的配置。需要恢复时，确认原版本能使用当前数据库结构，恢复所需镜像及配置并重新创建受影响的容器，通过目标功能确认服务可用。恢复数据需单独依据备份和授权处理。
