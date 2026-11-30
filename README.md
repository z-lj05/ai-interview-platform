# AI 模拟面试与岗位匹配平台

![Python](https://img.shields.io/badge/Python-3.11%2B-blue?logo=python)
![FastAPI](https://img.shields.io/badge/FastAPI-SQLAlchemy%202.x-009485?logo=fastapi)
![LangChain](https://img.shields.io/badge/LangChain-Agent%20%2B%20RAG-green)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16%20%2B%20pgvector-336791?logo=postgresql)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker)

> 一个可本地部署的 AI 模拟面试系统，覆盖「简历解析 → 岗位匹配 → RAG 出题 → 流式面试 → 自动评分 → 报告生成」完整链路，含用户端与管理端两套独立 SPA。

**核心工程亮点**

- **LangChain Agent 工具链**：5 个 `@tool` 覆盖简历解析、岗位匹配、RAG 出题、评分与报告生成，端到端 32.2s，5/5 工具调用通过；`/match` 走 4 工具 25.4s。
- **RAG 召回从 0 救到可用**：默认 0.7 阈值下相似度仅 0.44~0.53、召回为 0；按真实分布校准到 0.45，召回 4 题并挡掉 0.4462 的无关题；两轮切分把硬切率 39% → 9% → 0。
- **Celery「次任务必崩」根因修复**：`asyncio.run` 每次新建 loop，asyncpg 连接池跨 loop 复用已关闭连接；改独立 engine + 用后 `dispose()`，修后连续 3 次联调全绿，84 题导入 6s、96/96 带向量。
- **接口性能调优**：自写压测定位连接池默认 15 条 + SQL 日志全开；池调 20+10 后题库列表 QPS 60.7→72.7、P50 793→576ms，面试列表并发 10 下 QPS 147.2→212.6（+44%）。

## 系统架构

```mermaid
flowchart TB
    subgraph FE[前端层]
        U[用户端 SPA<br/>Vue3 + Vite]
        A[管理端 SPA<br/>Vue3 + Vite]
    end

    subgraph API[FastAPI 路由层]
        C[client/v1<br/>简历 · 岗位Agent · 面试 · 候补]
        B[backoffice/v1<br/>题库 · 知识库 · 面试记录 · 用户]
    end

    subgraph SVC[业务逻辑层 services]
        AG[position_agent<br/>LangChain Agent + @tool]
        RAG[ai_service<br/>RAG 检索出题 · 流式评分]
        EMB[common/embedding<br/>DashScope 1024 维]
        TXT[common/question_parser<br/>text_clean]
    end

    subgraph DATA[数据层]
        PG[(PostgreSQL 16<br/>+ pgvector)]
        RD[(Redis 7<br/>缓存 / 队列)]
        CW[Celery Worker<br/>+ Flower 监控]
    end

    EXT[DeepSeek LLM]

    U --> C
    A --> B
    C --> AG
    C --> RAG
    B --> RAG
    AG --> RAG
    RAG --> EMB
    RAG --> TXT
    RAG --> PG
    RAG --> EXT
    C --> RD
    CW --> PG
```

## 功能

**用户端**
- 简历上传与解析（PDF / Word），AI 岗位匹配打分
- RAG 检索出题：按岗位考点从题库与知识库中召回题目
- 模拟面试：逐题出题、流式作答、逐题评分
- 面试报告：整体表现、各题得分与评语

**管理后台**
- 题库管理：单题录入、Markdown / PDF 批量导入、向量化
- 知识库管理：文档上传、切片预览、检索测试、重建索引
- 岗位模板、用户与面试记录管理

## 界面预览

> 以下截图来自本地实际运行（PostgreSQL 本地库 524 道题库已向量化），非设计稿。

| 用户端 · 登录 | 用户端 · 面试记录 |
|---|---|
| ![登录页](./docs/screenshots/01-login.png) | ![面试记录](./docs/screenshots/02-interview-list.png) |

| 用户端 · 面试评估报告 | 管理端 · 数据概览 |
|---|---|
| ![评估报告](./docs/screenshots/03-report.png) | ![数据概览](./docs/screenshots/07-admin-dashboard.png) |

| 管理端 · 题库管理（524 题 / 524 已向量化） | 管理端 · 登录 |
|---|---|
| ![题库管理](./docs/screenshots/08-question-bank.png) | ![管理端登录](./docs/screenshots/06-admin-login.png) |

## 技术栈

| 层 | 选型 |
|---|---|
| Web 框架 | FastAPI + Uvicorn |
| ORM / 迁移 | SQLAlchemy 2.x（async） + Alembic |
| 数据库 | PostgreSQL 16 + pgvector（向量检索） |
| 缓存 / 队列 | Redis 7 |
| 异步任务 | Celery |
| LLM | DeepSeek（对话与评分）、DashScope Embedding（1024 维） |
| Agent / RAG | LangChain（Agent + `@tool`）、结构感知切分、向量 + 全文检索 |
| 前端 | Vue 3 + Vite（用户端与管理端两套独立 SPA） |
| 部署 | Docker Compose |

## 快速开始

### 前置

- Docker Desktop（跑 PostgreSQL / Redis）
- Python 3.11+、Node.js 18+

### 1. 配置环境变量

```bash
cd backend
cp .env.example .env
```

编辑 `backend/.env`，**至少填两个 key，否则 AI 相关功能不可用**：

```
DEEPSEEK_API_KEY=<platform.deepseek.com 申请>
DASHSCOPE_API_KEY=<阿里云百炼申请，用于 Embedding>
```

### 2. 起依赖服务

```bash
cd backend
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d --build
```

会拉起：应用、Celery worker、PostgreSQL（含 pgvector，宿主机映射 `5434`）、Redis（映射 `6382`）、Flower。

> 端口特意选了 5434 / 6382，避开本机常见的 5432 / 6379，两套环境可以共存。

### 3. 迁移与初始化数据

```bash
docker compose exec app alembic upgrade head
docker compose exec app python seed_admin.py      # 管理员账号
docker compose exec app python seed_positions.py  # 岗位模板
```

### 4. 起前端

```bash
cd frontend && npm install && npm run dev   # 用户端，默认 5173
cd admin    && npm install && npm run dev   # 管理端，默认 3001（见 vite.config）
```

### 不走 Docker 的本地开发

依赖自己装好后（本机 PostgreSQL + Redis 在跑），改 `backend/.env` 里的 `DATABASE_URL` /
`REDIS_HOST` 指向 localhost，然后：

```bash
cd backend
alembic upgrade head
uvicorn main:app --reload --port 8000

# 另开一个终端跑 worker（Windows 上必须 --pool=solo，见 celery_worker.py）
python celery_worker.py
```

`scripts/start-all.ps1`（或双击根目录的 `启动全部服务.bat`）会把上面这几件事按依赖顺序全部拉起来，
每个长驻服务各占一个窗口。

## 目录结构

```
backend/
  app/
    api/            # 路由层：client（用户端）/ backoffice（管理端）
    services/       # 业务逻辑：agent、rag、评分、邮件…
    models/         # SQLAlchemy 模型
    schemas/        # Pydantic 出入参
    core/           # 配置、Celery
    prompts/        # 提示词模板
  migrations/       # Alembic 迁移
  docker-compose.yml / .dev.yml / .prod.yml
  seed_*.py         # 初始化脚本
frontend/           # 用户端 SPA
admin/              # 管理后台 SPA
scripts/            # 本地一键启动脚本
```

## 几个关键问题的解决

### 1. RAG 相似度阈值校准

- **现象**：用默认阈值 0.7 时召回为 0，出题链路拿不到任何题目。
- **根因**：实测本题库命中相似度集中在 0.44~0.53，默认阈值高于全部真实命中值。
- **方案**：按真实分布把阈值校准到 0.45，可通过 `QUESTION_BANK_MIN_SCORE` 配置。
- **结果**：成功召回 4 题，并精确挡掉相似度 0.4462 的无关题。

### 2. 知识按「题」边界切分

- **现象**：固定 `chunk_size` 切分后，检索回来的是半道题。
- **根因**：定长切分不尊重题目语义边界，会把完整题目从中间劈开。
- **方案**：整题保留，仅对超长题按句二次切分。
- **结果**：硬切率 39% → 9% → 0，每个切片都是完整题目。

### 3. Agent 工具的 DB Session 管理

- **现象**：`@tool` 里拿不到请求级的 DB Session。
- **根因**：LangChain 的 `@tool` 无法接入 FastAPI 的 `Depends` 依赖注入。
- **方案**：工具内部自管 Session 生命周期，不依赖请求级透传。
- **结果**：5/5 工具连续调用通过，端到端 32.2s。

### 4. Celery「次任务必崩」

- **现象**：第一个任务正常，第二个任务必崩。
- **根因**：worker 长驻，每个任务用 `asyncio.run` 新建事件循环，asyncpg 连接池跨 loop 复用已关闭连接。
- **方案**：任务内用独立 engine，用完即 `dispose()` 清池。
- **结果**：连续 3 次联调全绿，84 题导入 6s、96/96 完成向量化。

## 评测与结果

压测脚本见 [`load_test.py`](./load_test.py)，用 `httpx + asyncio` 自写，压的是**只查库、不调 LLM** 的读接口（调 LLM 的接口测的是 DeepSeek 的 QPS，不是本系统的 QPS），并按 HTTP 状态码分类错误。

| 接口 | 场景 | 优化前 | 优化后 | 提升 |
|---|---|---|---|---|
| 题库列表（分页 + count） | 并发 50 | QPS 60.7 / P50 793ms | QPS 72.7 / P50 576ms | QPS +20% / P50 −27% |
| 面试列表（用户 + 面试聚合） | 并发 10 | QPS 147.2 | QPS 212.6 | +44% |

> 优化手段：定位连接池默认 15 条 + SQL 日志全开两个瓶颈，将连接池调整为 20 + 10 并收敛日志输出。

RAG 与链路评测：

| 评测项 | 结果 |
|---|---|
| Agent 工具调用 | 5/5 工具通过，`/match` 4 工具 25.4s，端到端 32.2s |
| RAG 阈值校准 | 0 召回 → 4 题召回，挡掉 0.4462 无关题 |
| 切分硬切率 | 39% → 9% → 0 |
| 题库导入 | 84 题 6s，96/96 带向量 |

复现压测：

```bash
# 后端已在 8000 端口跑起来且库里有数据
python load_test.py
```

## 说明

个人项目。项目中的示例数据、提示词与知识库语料仅用于演示，不构成任何专业建议。
