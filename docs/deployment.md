# 部署与运行

所有命令从仓库根目录执行。使用 Docker Compose 可运行 API、代理、后台任务和采集服务。只需 API 时，也可以运行独立容器。

## 运行结构

```mermaid
flowchart LR
    Client["客户端"] --> Nginx["Nginx"]
    Nginx -->|页面与资源| Front["front 目录"]
    Nginx -->|API、Socket.IO 和上传文件| API["FastAPI"]
    Nginx --> Flower["Flower"]
    API --> PG[("PostgreSQL")]
    API --> Redis[("Redis")]
    API --> MQ["RabbitMQ"]
    Beat["Beat"] --> PG
    Beat --> Redis
    Beat --> MQ
    MQ --> Worker["Worker"]
    Worker --> PG
    Worker --> Redis
    Flower --> MQ
    Exporter["Celery Exporter"] --> MQ
    API -->|OTLP| Alloy["Alloy"]
    Worker -->|OTLP| Alloy
    Alloy -->|抓取指标| API
    Alloy -->|抓取指标| Exporter
    Alloy --> Store["Loki / Prometheus / Tempo"]
```

仓库提供的 Compose 配置在独立的 `fba_network` 中运行后端服务，由 Docker 自动分配子网。服务之间通过容器服务名和容器端口通信。下文的地址及端口以仓库配置为例，外部连接和主机端口按目标环境设置。

## 外部资源

- **PostgreSQL**　确认目标数据库已存在。应用账号需要相应的读写权限，创建缺失表或执行迁移时还需具备相应的结构变更权限。`DATABASE_SCHEMA` 在本项目中指定数据库名。
- **Redis**　准备可用的连接地址、认证信息及逻辑库。应用装配时就会连接 Redis 并更新插件缓存。
- **RabbitMQ**　准备目标 Virtual Host（vhost），为使用它的账号授予所需的配置、写入和读取权限。Celery 和 Celery Exporter 应连接同一消息代理及 vhost。
- **监控平台**　按日志、指标和链路分别配置 Alloy 可访问的接收地址，见[监控连接](#监控连接)。

在 Docker Desktop 上，容器可以通过 `host.docker.internal` 访问宿主机已发布的端口。连接其他主机时使用容器能够访问的域名或 IP 地址。

## 准备部署文件

| 位置 | 用途 |
| --- | --- |
| `front/` | 前端编译产物，只读挂载到 Nginx 的 `/usr/share/nginx/html` |
| `deploy/.env.server` | API、Worker、Beat、Flower 的运行配置，挂载到 `/fba/backend/.env`。Celery Exporter 通过 `env_file` 加载全部配置，使用 `CE_BROKER_URL` 连接 RabbitMQ |
| `deploy/nginx.conf` | 前端静态资源、单页应用路由和反向代理 |
| `deploy/config.alloy` | 遥测接收、指标抓取与转发 |
| `deploy/supervisor/` | 各后端镜像中的进程启动命令和日志设置 |
| `docker-compose.yml` | 服务、端口、卷、外部连接等待地址及 Alloy 输出目标 |

首次部署时将 `deploy/.env.server.example` 复制为 `deploy/.env.server`，填写实际数据库、Redis、RabbitMQ 凭据和独立的 `TOKEN_SECRET_KEY`。已有配置直接沿用。实际配置不随 Git 或后端镜像分发。

- 开发环境使用 `ENVIRONMENT=dev`。要连接当前 Compose 配套的消息代理和采集器，设置 `CELERY_BROKER=rabbitmq`、`GRAFANA_METRICS_ENABLE=true` 和 `GRAFANA_OTLP_GRPC_ENDPOINT=fba_alloy:4317`。生产模式强制启用 RabbitMQ 和遥测，并关闭 OpenAPI。
- 将 Compose 中 `wait-for-it` 的等待地址与 `.env.server` 中的实际连接目标对齐。仓库示例使用宿主机的 5432、6379 和 5672 端口，分别连接 PostgreSQL、Redis 和 RabbitMQ。
- 模板中的 `CE_BROKER_URL` 引用 RabbitMQ 用户名、密码、主机、端口和 `CELERY_RABBITMQ_VHOST`。填写目标环境的连接字段后，核对 Exporter 使用的 URL。若用户名、密码或 vhost 含 URL 保留字符，在连接串中对相应部分进行 URL 编码。
- 在独立前端工程中编译，将 `dist/` 的内容放入 `front/`。确认存在 `front/index.html` 和 `front/assets/`。更新前端只需替换构建产物，无需重建后端镜像。目录为空时仍可访问代理路径。

## 容器内的数据库操作

API 启动时会在已有数据库中创建缺失的表。需要首次导入预置数据或升级已有库时，在启动服务前按下列情况选择操作。常规启动可直接进入[启动与访问](#启动与访问)。

Compose 将 `deploy/.env.server` 挂载到 API 容器内的 `/fba/backend/.env`。以下命令通过一次性容器调用项目 CLI，使用这份部署配置。宿主机的 `uv run fba` 默认读取本机的 `backend/.env`，两者可能连接不同的数据库。

从仓库根目录构建目标版本的 API 镜像。若需迁移，构建前确认 `backend/alembic/versions/` 中的脚本齐全，该目录默认被 Git 忽略。一次性命令会跳过服务启动时的连接等待，请先确认外部资源可用。

```sh
docker compose build fba_server
```

### 首次导入预置数据

> `init` 会清理相关 Redis 缓存、删除并重建表，再执行初始化 SQL。只在需要预置数据且允许重建的环境执行。确认提示中的数据库、主键模式和 Redis 目标后再继续。

```sh
docker compose run --rm --no-deps -w /fba fba_server python -c "from backend.cli import main; main()" init
```

初始化后核对表结构和所需的账号、菜单及插件数据。初始化不登记 Alembic 版本。

### 已有库升级

先比较数据库登记的版本和镜像中的迁移版本：

```sh
docker compose run --rm --no-deps -w /fba fba_server python -c "from backend.cli import main; main()" alembic current
docker compose run --rm --no-deps -w /fba fba_server python -c "from backend.cli import main; main()" alembic heads
```

若已有表但没有版本记录，先核实实际结构和已执行的数据变更，再确定升级起点。

确认备份、迁移顺序和应用兼容性后，将下方的 `<目标版本>` 替换为已核实的版本号，在获准升级的目标库执行：

```sh
docker compose run --rm --no-deps -w /fba fba_server python -c "from backend.cli import main; main()" alembic upgrade --revision "<目标版本>"
```

升级后再次执行 `alembic current`，核对存量数据及受影响的读写操作。

## 启动与访问

准备好 `deploy/.env.server` 后，从仓库根目录运行：

```sh
docker compose config --quiet
docker compose up -d --build
docker compose ps
```

仓库的 Compose 配置默认发布两个主机端口，8000 映射到 Nginx 的 80，8001 映射到 FastAPI 的 8001。端口和日志目录在 `docker-compose.yml` 中维护。对外部署时按需限制直连端口的访问，并核对 Flower 认证设置。

| 请求地址 | 处理方式 |
| --- | --- |
| `http://localhost:8000/` | Nginx 从 `front/` 提供页面，前端路由刷新时回退到 `index.html` |
| `/assets/` | 前端构建资源，文件不存在时返回 404 |
| `/api/` | 保留完整路径转发到 `fba_server:8001`，前端可用相对地址 `/api/v1` |
| `/ws/` | 转发 Socket.IO 请求及 WebSocket 升级，默认路径 `/ws/socket.io` |
| `/static/upload/` | 由 FastAPI 提供上传文件，使用持久化卷 `fba_static_upload` |
| `/flower/` | 转发到 `fba_celery_flower:8555`，保留路径前缀 |
| `http://localhost:8001/docs` | 开发模式下的 Swagger UI，另有 `/redoc` 和 `/openapi` |

## 监控连接

API 和 Worker 在内部网络通过 `fba_alloy:4317` 发送遥测。Alloy 还抓取 API 的 `fba_server:8001/metrics/`、Granian 的 `fba_server:8002` 和 `fba_celery_exporter:9808`。

监控平台迁移时，调整 Compose 的 `fba_alloy.environment`：

| 配置项 | 仓库示例地址 |
| --- | --- |
| `LOKI_ENDPOINT` | `http://host.docker.internal:3100/otlp` |
| `PROMETHEUS_ENDPOINT` | `http://host.docker.internal:9090/api/v1/write` |
| `TEMPO_ENDPOINT` | `host.docker.internal:4317` |

Prometheus 需启用 Remote Write 接收。Alloy 自身的 OTLP 接收端口与管理端口仅供内部网络使用。

## 更新与恢复

应用镜像使用 `latest` 标签。升级前保留可恢复的镜像引用、配置和相应数据库备份。按实际变化选择操作。

| 变更 | 命令示例 |
| --- | --- |
| 应用代码、依赖或 Supervisor 配置 | `docker compose up -d --build fba_server`，其他使用改动代码的镜像也需构建 |
| `deploy/.env.server` | `docker compose up -d --force-recreate fba_server fba_celery_worker fba_celery_beat fba_celery_flower fba_celery_exporter` |
| Nginx 配置 | `docker compose exec fba_nginx nginx -t`，检查通过后用 `docker compose exec fba_nginx nginx -s reload` 重载 |
| Alloy 输出地址或采集配置 | `docker compose up -d --force-recreate fba_alloy` |

如需恢复，先核对旧镜像与当前数据结构的兼容性，再恢复对应镜像与配置并验证业务。镜像回退不会撤销数据库变更。

## 独立 API 容器

只运行 API 时，以下 Bash 命令使用同一份应用配置。若开启遥测，设置 `ALLOY_ENDPOINT` 为独立容器可达的外部 Alloy gRPC 地址。Compose 内部的 `fba_alloy` 不向宿主机发布端口。

```bash
docker build -f Dockerfile -t fba_backend_independent .
docker run -d -p 8001:8001 \
  -e GRAFANA_OTLP_GRPC_ENDPOINT="$ALLOY_ENDPOINT" \
  -v "$PWD/deploy/.env.server:/fba/backend/.env" \
  --name fba_server_independent fba_backend_independent
```

此容器不包含前端代理和后台进程。若要跨容器重建保留上传文件，另挂载 `/fba/backend/static/upload`。

## 验证与排查

- 服务启动失败时查看 `docker compose logs --tail 100 fba_server`，核对外部连接和 `./logs/fba` 下的 Supervisor 进程日志。
- 页面访问异常时核对 `front/index.html` 和浏览器请求的资源。接口异常时用同一 `/api/v1/` 下的实际路径比较 8001 直连和 8000 代理结果。
- 任务未完成时，核对 Worker 注册名、消息代理和实际消费记录。定时任务还需检查 Beat 的计划、时区和启用状态。
- 监控数据缺失时，查看 `docker compose logs --tail 100 fba_alloy`，按服务和时间范围核对 Loki 日志、Prometheus 样本及 Tempo 链路。
