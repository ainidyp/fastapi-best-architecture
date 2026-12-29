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

Compose 在独立的 `fba_network` 中运行后端服务，由 Docker 自动分配子网。PostgreSQL、Redis、RabbitMQ 和监控平台由外部环境提供。Docker Desktop 上通过 `host.docker.internal` 访问宿主机已发布的端口。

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
- 核对 `.env.server` 和 Compose 中 `wait-for-it` 的目标。当前分别使用宿主机的 5432、6379 和 5672 端口。`CE_BROKER_URL` 默认引用同一组 RabbitMQ 连接字段和默认 vhost。凭据含 URL 特殊字符或使用其他 vhost 时，按实际值填写编码后的连接串。
- 确认目标库存在。API 启动会创建缺失表，已有表的结构升级和数据变更需单独处理。`fba init` 会重建表，详见[数据库准备与迁移](development.md)。
- 在独立前端工程中编译，将 `dist/` **里面的文件和目录**放入 `front/`。确认存在 `front/index.html` 和 `front/assets/`。更新前端只需替换构建产物，无需重建后端镜像。目录为空时仍可访问代理路径，首页需等构建产物就位。

## 启动与访问

准备好 `deploy/.env.server` 后，从仓库根目录运行：

```sh
docker compose config --quiet
docker compose up -d --build
docker compose ps
```

Compose 只发布两个端口。Nginx 监听主机 8000，FastAPI 直连使用 8001。端口和日志目录直接在 `docker-compose.yml` 中维护。对外部署时按需限制直连端口的访问，并核对 Flower 认证设置。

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

| 配置项 | 当前目标 |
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
