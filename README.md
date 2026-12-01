# MewHelp 电商售后智能客服

MewHelp 是一个面向电商售后的智能客服系统，支持订单与物流查询、商品和售后政策问答、退款咨询及工单确认。系统用 **LangGraph** 编排业务流程，结合 Agent 工具调用、**Milvus** 混合检索和生成前证据校验。**FastAPI** 通过 SSE 向前端推送回答、引用和工具执行事件。

本地运行时可使用内置演示订单验证物流查询、政策问答和工单确认流程。

## 核心实现

| 模块 | 实现方式 |
| --- | --- |
| 对话编排 | LangGraph 将九类意图映射到五条业务分支。退款分支先取订单并检索政策，商品咨询分支先检索并评估证据，再按条件进入 Agent。 |
| 知识检索 | 使用 BGE-M3 向量和 Milvus BM25 双路召回，通过 RRF 融合排名，再用 BGE-Reranker 精排。结果保留文档来源，供回答引用。 |
| 生成前校验 | 综合最高精排分、有效证据数、前两名分差和关键条款命中情况。证据不足时返回兜底回复，并提供转人工入口。 |
| 工具与人工确认 | 统一注册内置工具及 MCP 物流、售后工具，处理参数校验、超时与审计。订单选择和工单确认通过 LangGraph 的 `interrupt` 和 `Command(resume=...)` 暂停及续跑。 |
| 会话与追踪 | 使用滑动窗口、异步摘要和工具结果裁剪控制上下文。FastAPI 通过 SSE 推送增量文本、引用和操作卡片，可接入 Langfuse 查看调用链与 Token 用量。 |
| 知识回流与主题归类 | 将检索低置信度、证据自检未通过及用户负反馈汇入问题池，标准化及查重后进入人工审核，审核通过后写回知识库。旁路使用 RoBERTa 多标签分类器统计问题主题，支持导出 ONNX。 |

```mermaid
flowchart TD
    Input[用户消息] --> Resolve[指代消解与意图识别]
    Resolve -->|商品咨询| Retrieval[混合检索与精排]
    Retrieval --> Evidence{证据是否充足}
    Evidence -->|充足| Agent[ReAct Agent]
    Evidence -->|不足| Fallback[兜底回复与转人工入口]
    Resolve -->|退款退货或售后| Refund[查订单与检索售后政策]
    Refund --> Agent
    Resolve -->|订单、物流或人工| Agent
    Resolve -->|投诉| Complaint[投诉处理话术]
    Resolve -->|闲聊或其他| Script[预设回复]
    Agent -->|调用工具| Tools[内置工具或 MCP 工具]
    Tools -->|结果回传| Agent
    Agent --> Response[返回结果并记录会话]
    Fallback --> Response
    Complaint --> Response
    Script --> Response
```

## 技术栈

| 层级 | 技术 |
| --- | --- |
| API 与前端 | Python 3.12+、FastAPI、Pydantic、SSE、原生 HTML / CSS / JavaScript |
| 对话与工具 | LangChain、LangGraph、MCP、SQLite Checkpointer |
| 存储与检索 | SQLAlchemy Async、MySQL、Milvus、BGE-M3、BM25、RRF、BGE-Reranker |
| 运行与评测 | uv、Docker Compose、pytest、Langfuse |
| 主题分类 | RoBERTa、Transformers、PyTorch、ONNX Runtime |

## 本地启动

准备好 `uv`、Docker Compose 和 `make`，并开通聊天、嵌入及重排接口。分类器训练和 Langfuse 可按需启用。

### 1. 安装依赖和配置模型

在项目根目录执行以下命令。若已有 `.env`，保留现有文件并对照模板补齐配置。

```bash
uv sync
cp -n .env.example .env
```

编辑 `.env`，填写以下变量。接口地址和模型写成供应商实际支持的值，密钥只保存在本地 `.env`。

| 配置 | 变量 |
| --- | --- |
| 对话模型 | `CHAT_BASE_URL`、`CHAT_MODEL`、`CHAT_API_KEY` |
| 嵌入模型 | `EMBED_API_KEY`，可通过 `EMBED_BASE_URL` 和 `EMBED_MODEL` 覆盖默认配置 |
| 重排模型 | `RERANK_API_KEY`，可通过 `RERANK_BASE_URL` 和 `RERANK_MODEL` 覆盖默认配置 |

### 2. 启动依赖和构建知识库

```bash
docker compose up -d
docker compose ps
```

Compose 会启动 MySQL、Milvus、etcd 和 MinIO。MySQL 使用新数据卷首次启动时会执行 `sql/` 下的初始化脚本。待 MySQL 和 Milvus 就绪后，执行下面的命令。`kb-vectorize` 会调用配置的嵌入接口。

```bash
make kb-build
make kb-vectorize
make dev
```

`make dev` 会启动物流和售后 MCP 服务，并在前台运行 FastAPI。打开 [聊天页面](http://localhost:8000)，输入「订单 1001 的物流到哪了」验证订单与物流工具，或输入「退货运费由谁承担」查看知识检索回答及引用。更多部署细节见 [DEPLOY.md](DEPLOY.md)。

### 3. 通过 API 验证

```bash
curl -fsS http://localhost:8000/api/agent \
  -H 'Content-Type: application/json' \
  -d '{"user_id":"u1","message":"订单 1001 的物流到哪了"}'
```

正常返回包含 `answer` 和 `tool_calls`。使用 `POST /api/chat` 可查看 SSE，`POST /api/actions/resume` 用于订单点选或工单确认后的续跑。接口文档见本地 [Swagger UI](http://localhost:8000/docs)。

| 本地入口 | 用途 |
| --- | --- |
| `/` | 客服聊天、引用及操作卡片 |
| `/kb`、`/review` | 知识文档录入、候选问答审核 |
| `/rag-eval`、`/observability` | 检索评测、置信度和调用成本 |
| `/topics`、`/acceptance` | 主题分布、分类器验收 |

## 测试与评测

| 命令 | 用途及依赖 |
| --- | --- |
| `make test` | 运行 pytest。数据库用例需要 MySQL，并会重建 `TEST_DATABASE_URL` 所指测试库中的项目表。请使用独立测试库。 |
| `make eval-check` | 检查 RAG 评测集中的参考证据，需已完成知识库入库。 |
| `make eval-rag SKIP_GEN=1` | 对比向量、BM25、混合检索和混合精排四种策略，跳过回答生成阶段。检索仍会调用嵌入及重排接口。 |
| `make eval-rag` | 运行完整 RAG 评测，包括答案覆盖、证据忠实度与拒答。 |
| `make calibrate-confidence` | 扫描证据置信度阈值，比较可答问题通过率与无证据问题误放率。 |
| `make smoke-interrupt` | 验证 LangGraph 中断与续跑的事件行为。 |

以下结果来自仓库已有的评测报告，适用范围是对应测试集及当时的配置。

| 评测项 | 记录结果 | 报告 |
| --- | --- | --- |
| 混合检索与重排 | 300 题评估集中的 240 道可答题，Recall@5 **98.3%**、MRR **89.4%** | [RAG 评测](data/ch04/reports/rag_eval.json) |
| 证据阈值校准 | 60 道可答题和 20 道无答案题。阈值 `0.26` 时，可答通过率 **85%**、无答案误放率 **0%**。 | [阈值校准](data/ch09/reports/confidence_calibration.txt) |
| 主题分类 | 17 类多标签分类，161 条留出测试样本，micro-F1 **96.4%** | [分类器评测](data/ch10/reports/eval_report.md) |

## 可选组件

- `make langfuse-up` 启动本地 Langfuse，在 `.env` 配置 `LANGFUSE_PUBLIC_KEY`、`LANGFUSE_SECRET_KEY` 和 `LANGFUSE_BASE_URL` 后重启应用。
- `make flywheel` 批量将问题池中的候选问题标准化并查重，再到 `/review` 审核是否纳入知识库。
- 主题分类的可运行模型需要由训练和导出步骤生成。按 `make ch10-corpus` → `make ch10-dataset` → `make ch10-train` → `make ch10-eval` → `make ch10-export` 的顺序生成数据和模型，然后用 `make classifier-up` 启动 ONNX 推理服务。

## 目录结构

| 路径 | 内容 |
| --- | --- |
| `app/api/`、`app/static/` | API 和客服管理页面 |
| `app/graph/` | 对话状态、意图路由、节点和流式运行时 |
| `app/core/`、`app/kb/` | 模型接入、检索、置信度、摘要及知识库入库 |
| `app/tools/`、`mcp_servers/` | 工具注册与执行引擎、物流和售后 MCP 服务 |
| `app/db/`、`sql/` | 数据访问、MySQL 表结构和演示数据 |
| `scripts/`、`tests/`、`data/` | 建库与评测脚本、测试用例、知识文档和评测报告 |
