# 项目文档

FastAPI Best Architecture 将后台管理、任务管理和插件接口组织在同一套后端中。首次运行可从[本地开发](development.md)开始，了解各模块的关系可先阅读[整体架构](architecture.md)。

| 文档 | 主要内容 |
| --- | --- |
| [整体架构](architecture.md) | 源码布局、进程关系、请求处理和定时任务流程 |
| [本地开发](development.md) | 安装依赖、准备数据库、启动服务、迁移和测试 |
| [基础框架](framework.md) | 启动与退出、配置、认证授权、会话、响应和日志 |
| [内置应用](applications.md) | Admin 的权限与数据关系、Task 的调度与执行结果 |
| [插件体系](plugins.md) | 仓库内的插件、清单、路由挂载、安装和启停 |
| [部署与运行](deployment.md) | 独立容器、Compose、外部服务、监控和故障排查 |

直接运行开发 API 时，使用 [Swagger UI](http://127.0.0.1:8000/docs) 查询接口，或下载 [OpenAPI JSON](http://127.0.0.1:8000/openapi)。使用 Compose 时，8000 端口是[前端入口](http://127.0.0.1:8000/)，开发模式下的 [Swagger UI](http://127.0.0.1:8001/docs) 通过 8001 端口直连。

[中文项目介绍](../README.zh-CN.md) · [English README](../README.md)
