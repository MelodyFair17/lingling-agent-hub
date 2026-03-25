# Lingling Agent Hub — 灵翎智能体管理平台

<div align="center">

**企业级 AI 智能体全生命周期管理系统**

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.104-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![Redis](https://img.shields.io/badge/Redis-Cache-DC382D?logo=redis&logoColor=white)](https://redis.io)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)](https://docker.com)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

</div>

---

## 项目简介

Lingling Agent Hub 是灵翎科技自主研发的企业级 AI 智能体管理平台，支持多智能体的创建、配置、调度与监控，帮助企业快速构建 AI 驱动的自动化业务流程。平台采用插件化架构，可灵活接入 Claude、GPT、本地大模型等多种 AI 引擎。

## 截图预览

> 📌 截图待补充

## 核心功能

- 🤖 **智能体生命周期管理** — 创建、配置、启停、删除全流程可视化
- 💬 **多轮对话引擎** — 支持上下文记忆的持续对话能力
- 🔌 **插件化扩展** — 模块化工具调用，快速接入外部 API 和本地工具
- 📊 **运行监控** — 实时任务状态追踪、执行日志分析、异常告警
- 🔐 **权限管理** — 多租户隔离、角色权限控制、操作审计
- 🌐 **RESTful API** — 标准化接口，方便与现有系统集成

## 技术栈

| 层级 | 技术 |
|------|------|
| Web 框架 | FastAPI 0.104 · Uvicorn |
| 数据验证 | Pydantic |
| 数据库 | SQLAlchemy 2.0 · SQLite（开发）· PostgreSQL（生产）|
| 缓存 / 队列 | Redis 5.0 · Aioredis |
| HTTP 客户端 | HTTPX · AIOHTTP |
| 部署 | Docker · Docker Compose |

## 快速开始

```bash
# 克隆项目
git clone https://github.com/MelodyFair17/lingling-agent-hub.git
cd lingling-agent-hub

# 创建虚拟环境
python3 -m venv venv && source venv/bin/activate

# 安装依赖
pip install -r requirements.txt

# 配置环境变量
cp .env.example .env

# 启动平台
bash start.sh
```

访问 `http://localhost:8000/docs` 查看 API 文档。

## 项目结构

```
lingling-agent-hub/
├── src/
│   ├── agents/        # 智能体核心逻辑
│   ├── api/           # RESTful API 路由
│   ├── core/          # 平台核心模块
│   └── utils/         # 工具函数
├── config/
│   └── settings.yaml  # 平台配置
├── docs/              # 技术文档
├── tests/             # 单元测试
├── start.sh           # 一键启动
└── stop.sh            # 一键停止
```

## API 文档

启动后访问：

- Swagger UI：`http://localhost:8000/docs`
- ReDoc：`http://localhost:8000/redoc`

## 开发者

灵翎科技（海南）有限公司 © 2025
