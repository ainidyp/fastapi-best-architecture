---
name: deploy-backend
description: 准备本地开发环境，运行、部署、更新或排查后端 API、容器、Worker、Beat 和采集服务。覆盖运行配置、数据库准备、服务验证与恢复。
---

# 后端部署与维护

从仓库根目录操作。先确认目标环境、受影响的进程和预期结果。配置核查可以只解析配置，运行、替换服务和写入数据按实际授权范围进行。诊断信息中隐藏凭据和完整连接串。

## 直接运行 Python 服务

使用 Docker Compose 时直接准备 `deploy/.env.server`，无需本机 Python 环境。本节命令用于直接运行后端。

`pyproject.toml` 要求 Python 3.12 及以上，解释器下载策略为手动。用 `uv python list --only-installed` 查看本机解释器，`uv sync --locked` 按锁文件准备开发依赖。

缺少配置时根据 `backend/.env.example` 准备 `backend/.env`。已有配置保留原值，检查进程环境变量的覆盖项。设置 `ENVIRONMENT=dev`，核对 PostgreSQL、Redis、令牌密钥及目标功能使用的连接。导入应用会准备插件依赖并更新 Redis 中的插件状态。

| 目标 | 在对应终端运行 | 验证 |
| --- | --- | --- |
| 检查命令入口 | `uv run fba --help` | 命令和配置正常加载。单独同步插件依赖用 `uv run fba deps --no-project --plugin <插件名>` |
| 启动 API | `uv run fba run` | 默认监听 `127.0.0.1:8000`，开发环境可访问 `/docs` 或 `/openapi`，再用目标功能检查实际读写 |
| 消费后台任务 | `uv run fba celery worker` | 核对 Broker、队列、注册名和消费结果。开发可用 Redis 或 RabbitMQ |
| 运行调度 | `uv run fba celery beat` | 启动前核对计划和目标库，Beat 会同步计划并投递已有任务，包括过期日志清理 |
| 查看任务 | `uv run fba celery flower` | 核对 Worker 和任务事件，默认只读 |

## 准备数据库

API 启动时在已存在的默认库创建缺失表。已有表的列、约束或预置数据变化按版本交付。明确连接的目标库、Redis、主键模式和数据保留要求后选择操作。

**已有库升级**　用 `uv run fba alembic current` 和 `uv run fba alembic heads` 比较数据库登记版本和本地版本。已有表但没有版本记录时先核对结构及已执行的数据变更。`backend/alembic/versions/` 默认被 Git 忽略，检查目标环境是否具备完整版本链。核实备份、读写兼容性和升级顺序，在获准升级的库上用 `uv run fba alembic upgrade --revision <目标版本>` 执行，随后核对版本、旧数据和相关接口。

**允许重建的环境**　`uv run fba init` 经确认会清理相关 Redis 键、删除并重建表、执行初始 SQL。`uv run fba init --auto` 会先根据模板及交互输入覆盖 `backend/.env` 并生成新的令牌密钥，再询问是否重建数据库。确认后会终止已有连接并删除整个目标库。即使跳过重建数据库，配置仍已写入，后面还有单独的表初始化确认。

## 使用 Docker Compose 部署

项目使用独立的 `fba_network`。PostgreSQL、Redis、RabbitMQ 和监控平台从外部地址访问。在 Docker Desktop 中使用 `host.docker.internal` 连接宿主机已发布的端口。

- **应用配置**　首次使用时将 `deploy/.env.server.example` 复制为 `deploy/.env.server`，填写实际连接凭据和独立令牌密钥。API、Worker、Beat 和 Flower 将它挂载到 `/fba/backend/.env`。检查 `wait-for-it` 目标与数据库、Redis 和 Broker 一致。Exporter 通过 `env_file` 加载该文件中的全部变量，使用 `CE_BROKER_URL` 连接 RabbitMQ。核对 RabbitMQ 账号、vhost 及 URL 编码。
- **前端**　把独立前端项目的构建产物放到 `front/`，入口为 `front/index.html`。Nginx 只读挂载该目录。更新前端文件无需重建后端镜像。
- **反向代理**　Compose 先启动 API 和 Flower，再启动 Nginx。Nginx 在 8000 端口提供页面。`/api/`、`/ws/` 和 `/static/upload/` 保留完整路径转发到 API，`/flower/` 转发到 Flower。API 可通过 8001 直连，开发模式下使用 `http://localhost:8001/docs`。生产模式关闭 OpenAPI，强制启用 RabbitMQ 和遥测。
- **服务编排**　主机端口和日志目录直接在 `docker-compose.yml` 中配置。只有 Nginx 和 API 发布端口。`fba_alloy` 的 `LOKI_ENDPOINT`、`PROMETHEUS_ENDPOINT`、`TEMPO_ENDPOINT` 指定监控平台地址，`deploy/config.alloy` 负责接收、抓取和转发。

```sh
docker compose config --quiet
docker compose up -d --build
docker compose ps
```

仅核对配置时使用 `config --quiet` 或 `config --services`，避免将展开的凭据打印到日志。换版前记录在用镜像 ID 和可恢复的配置。修改应用代码、依赖或 `deploy/supervisor/` 配置时重建相应镜像。修改 `.env.server` 后用 `docker compose up -d --force-recreate` 指定读取该配置的服务。修改 Nginx 配置后先运行 `docker compose exec fba_nginx nginx -t`，通过后重载。

## 独立 API 容器

Dockerfile 默认构建 API。以下 Shell 示例只运行 API，使用主机端口 8001。启用遥测时先设置 `ALLOY_ENDPOINT` 为该容器可达的 Alloy gRPC 地址。

```sh
docker build -f Dockerfile -t fba_backend_independent .
docker run -d -p 8001:8001 \
  -e GRAFANA_OTLP_GRPC_ENDPOINT="$ALLOY_ENDPOINT" \
  -v "$PWD/deploy/.env.server:/fba/backend/.env" \
  --name fba_server_independent fba_backend_independent
```

## 运行验证与故障定位

运行 `docker compose ps` 和 `docker compose logs --tail 100 <服务名>`。根据实际现象定位故障，修正后通过受影响的入口复核结果。

**服务未启动**　查看启动命令和日志。若仍在 `wait-for-it` 阶段，检查容器到目标地址的连通性。若 Supervisor 已启动，查看 `/var/log/fba` 对应的宿主机日志目录，确认具体进程的启动参数、配置加载和退出原因。

**页面与接口**　首页或前端路由异常时检查 `front/index.html` 和 `front/assets/`。接口异常时用同一 `/api/v1/` 下的实际路径分别检查 API 直连和 Nginx 代理。直连失败时检查进程监听地址、容器端口和主机映射。直连成功而代理失败时检查 Nginx 路径匹配、上游地址和配置加载情况。

**任务未完成**　核对投递方使用的任务名是否已在目标 Worker 注册，双方连接的 Broker 和队列是否一致。根据任务 ID 检查投递、接收和执行日志。Worker 已执行时，再核对结果后端或实际业务数据。

**定时任务未触发**　先确认计划由代码还是数据库维护。Beat 启动时会按名称同步代码中的计划。核对实际生效的周期、时区和启用状态，检查 Beat 进程及调度日志。已投递的任务继续按 Worker 消费情况定位。

**监控平台缺少数据**　按信号来源检查应用输出或采集目标。Compose 内 OTLP 默认目标为 `fba_alloy:4317`，仅供容器内部访问。Alloy 抓取 API 的 `fba_server:8001/metrics/`、Granian 的 `fba_server:8002` 和 `fba_celery_exporter:9808`。检查 Alloy 转发目标和错误，在相应环境与时间范围核查 Loki 日志、Prometheus 样本或 Tempo 链路。

## 恢复服务

恢复前确认旧镜像能使用当前数据结构和配置。兼容时恢复对应镜像和配置，重建受影响的容器并复核业务。数据恢复需要独立的恢复依据和授权。报告实际运行版本、变更范围、已验证的结果及未确认项。
