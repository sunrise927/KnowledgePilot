<div align="center">

# KnowledgePilot

**融合 RAG 与知识图谱的智能体开发平台**

让企业知识可被智能体检索、推理与交付

[![License](https://img.shields.io/github/license/sunrise927/KnowledgePilot?logo=github)](./LICENSE)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=ffffff)](./docker-compose.yml)
[![Issues](https://img.shields.io/github/issues/sunrise927/KnowledgePilot?color=F48D73)](https://github.com/sunrise927/KnowledgePilot/issues)

</div>

## 简介

KnowledgePilot 是一个基于大模型的智能知识库与知识图谱智能体开发平台。它把 **RAG 检索**、**Milvus 知识库内知识图谱** 与 **LangGraph 多智能体编排** 整合进统一的多租户工作台：管理员配置知识库、模型与权限，用户在类 ChatGPT 的界面中与可挂载 Skills、MCP、子智能体和沙盒工具的智能体对话，并获得带引用来源、知识图谱推理与可交付产物的回答。

## 技术栈

| 层 | 技术 |
| --- | --- |
| 前端 | Vue 3 · Vite · Pinia |
| 后端 | FastAPI · LangGraph · ARQ（异步 worker） |
| 存储 | PostgreSQL · Redis · MinIO · Milvus · Neo4j |
| 文档解析 | MinerU · PaddleX · RapidOCR |
| 部署 | Docker Compose |

## 核心能力

- **多租户工作台**：用户 / 部门级隔离，知识库支持全局、部门、指定人三档共享
- **Agentic RAG**：智能体自主决定检索时机与查询，多轮向量检索 + Rerank，回答带可溯源引用
- **知识图谱**：抽取实体与关系构建知识图谱，子图检索参与增强，并支持可视化探索
- **Harness 能力中枢**：沙盒文件系统、Skills 技能、MCP 集成、子智能体编排、中间件可组合
- **异步 Worker**：基于 ARQ 的后台任务，支持长耗时任务异步执行、取消与流式输出
- **多格式文档解析**：统一解析 PDF、Office、图片为结构化 Markdown
- **API Key 集成**：签发独立密钥，供外部系统以 API 方式安全调用平台能力
- **LITE 轻量启动**：`make up-lite` 跳过重依赖快速冷启动

## 快速开始

**前置要求**：[Docker](https://docs.docker.com/get-docker/) 与 Docker Compose，以及至少一个兼容 OpenAI 接口的大模型 API。

```bash
# 1. 克隆代码并初始化
git clone https://github.com/sunrise927/KnowledgePilot.git
cd KnowledgePilot

# Linux/macOS
./scripts/init.sh

# Windows PowerShell
.\scripts\init.ps1

# 2. 使用 Docker 启动
docker compose up --build

# 3. 浏览器访问
# http://localhost:5173
```

> 💡 不需要知识库 / 知识图谱等重依赖时，可使用 `make up-lite` 以 LITE 轻量模式启动，加快冷启动速度。

## 项目结构

```
KnowledgePilot/
├── backend/                # 后端服务（FastAPI + LangGraph）
│   ├── server/             # Web 应用入口与 HTTP 路由层
│   ├── package/            # 可复用业务包（智能体、知识库、模型等）
│   └── test/               # 单元 / 集成 / 端到端测试
├── web/                    # 前端应用（Vue 3 + Vite）
├── docker/                 # Docker 构建文件与服务配置
├── packages/               # 独立子包（CLI 工具）
└── docker-compose.yml      # 容器编排
```

详细的架构说明见 [ARCHITECTURE.md](./ARCHITECTURE.md)。

## 致谢

本项目参考并引用了以下优秀开源项目：

- [LightRAG](https://github.com/HKUDS/LightRAG) — 早期版本曾参考其图谱构建与检索思路
- [DeepAgents](https://github.com/langchain-ai/deepagents) — 直接引入作为深度智能体框架
- [DeerFlow](https://github.com/bytedance/deer-flow) — 参考其 Sandbox 智能体架构实现
- [RAGflow](https://github.com/infiniflow/ragflow) — 参考其文档分块策略
- [LangGraph](https://github.com/langchain-ai/langgraph) — 多智能体编排框架，本项目核心架构基础
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw) — 参考模型配置与个人文件区域设计

