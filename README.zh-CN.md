# FastAPI Best Architecture

[English](README.md) · 简体中文

一个基于 FastAPI 的模块化单体后端，适用于需要账号管理、权限控制和后台任务的业务系统。内置应用与插件共用一个 API 服务，耗时工作和定时任务由独立的 Celery 进程执行。

## 主要功能

- **系统管理**　管理用户、部门、角色和菜单，通过操作权限和数据规则控制访问范围。
- **任务管理**　维护调度计划，手动触发任务，查看 Worker 注册信息和执行结果。
- **插件扩展**　向已有路由组添加功能，或由插件自行组织接口。仓库包含参数配置、数据字典、通知公告、邮件验证码和 OAuth2 登录插件。
- **运行监控**　查看登录和操作日志、在线会话及服务器状态。容器部署支持通过 Alloy 向监控平台发送日志、指标和链路。

## 技术栈

| 用途 | 技术 |
| --- | --- |
| API 与实时通信 | Python 3.12+、FastAPI、Pydantic、Granian、Socket.IO |
| 数据与迁移 | PostgreSQL、SQLAlchemy、Alembic |
| 缓存与任务 | Redis、Celery、RabbitMQ、Flower |
| 环境与部署 | uv、Docker Compose、Nginx、OpenTelemetry、Grafana Alloy |

## 项目结构

```text
backend/
├── app/         内置的 Admin 和 Task 应用
├── plugin/      插件机制与插件实现
├── core/        配置和应用装配
├── common/      公共组件
├── database/    数据库与 Redis 连接
└── middleware/  请求中间件
front/           Nginx 提供的前端构建产物
deploy/          容器、代理与采集配置
docs/            项目文档
```

## 快速开始

使用 Docker Compose 请参阅[部署与运行](docs/deployment.md)。将前端构建产物放入 `front/`，Nginx 通过 8000 端口提供页面并将 `/api/` 请求转发到 FastAPI。以下步骤直接运行 API，不经过 Nginx。

准备 Python 3.12 或更高版本、uv、一个可建表的 PostgreSQL 开发库和开发专用 Redis。在仓库根目录安装依赖。

```sh
uv sync --locked
```

首次使用时，将 [backend/.env.example](backend/.env.example) 复制为 `backend/.env`。保留已有配置，设置 `ENVIRONMENT=dev`、数据库与 Redis 连接参数，并为 `TOKEN_SECRET_KEY` 生成独立密钥。默认数据库名为 `fba`，可通过 `DATABASE_SCHEMA` 修改。

```sh
uv run fba run
```

打开 [Swagger UI](http://127.0.0.1:8000/docs) 或 [OpenAPI JSON](http://127.0.0.1:8000/openapi)。开发 API 默认监听 `127.0.0.1:8000`。

启动会更新 Redis 中的插件状态，并在已有数据库中创建缺失表。需要初始账号和菜单时，请先阅读[本地开发](docs/development.md)。`fba init` 会重建表。后台任务需要单独启动 Worker，定时任务还需要 Beat。

## 项目文档

[文档导航](docs/README.md) · [整体架构](docs/architecture.md) · [本地开发](docs/development.md) · [基础框架](docs/framework.md) · [内置应用](docs/applications.md) · [插件体系](docs/plugins.md) · [部署与运行](docs/deployment.md)
