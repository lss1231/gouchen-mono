# 钩沉 (Gouchen) NL2SQL 项目状态报告

**报告日期**: 2026-04-14
**项目版本**: v0.5.1 (Trace Logging + Vector-only Schema Retrieval)
**当前阶段**: Phase 1 MVP **已完成 (100%)** + 前端联调完成 + 后端可观测性增强

---

## 一、项目概述

钩沉是一个企业级 NL2SQL（Natural Language to SQL）智能数据查询系统，基于 LangGraph 架构实现确定性工作流控制。

### 当前架构 (Mono-directory)

```
┌─────────────────────────────────────────────────────────────┐
│              gouchen-frontend (Vite + React 19 + TS)        │
│         ChatPage / Sidebar / useQuery / Recharts            │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼ http://localhost:8000/api/v1
┌─────────────────────────────────────────────────────────────┐
│                    FastAPI (HTTP API)                       │
│        /query    /approve    /clarify    /status            │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    LangGraph StateGraph (8节点)              │
│                                                             │
│   START → intent → clarification → schema → generate_sql  │
│                      ↓  (多轮)    │                         │
│                      └────────────┘                         │
│                                                             │
│   END ← formatter ← summarizer ← executor ← review(HITL)  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    Qdrant 向量数据库                         │
│              Collection: schema_embeddings                  │
│              Model: BAAI/bge-small-zh (512维)               │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    Apache Doris (数据仓库)                   │
│              ODS → DIM → DWD → DWS → ADS                   │
└─────────────────────────────────────────────────────────────┘
```

### 技术栈

| 层级 | 技术选型 |
|------|----------|
| Web 框架 | FastAPI |
| AI 框架 | LangGraph + LangChain |
| LLM | Kimi (Moonshot API) |
| 数据仓库 | Apache Doris |
| Schema 检索 | Qdrant 向量数据库（纯语义召回） |
| Embedding | BAAI/bge-small-zh (本地模型, 512维) |
| 向量数据库 | Qdrant |
| 前端框架 | Vite 8 + React 19 + TypeScript |
| 前端样式 | Tailwind CSS 3 (自定义暗色主题) |
| 前端路由 | React Router v7 |
| 前端图表 | Recharts |
| 前端测试 | Vitest + React Testing Library |

---

## 二、已完成的功能（Phase 1 MVP + Frontend）

### 2.1 项目基础架构

| 功能 | 状态 | 说明 |
|------|------|------|
| 项目初始化 | ✅ | pyproject.toml, .env.example |
| State 定义 | ✅ | NL2SQLState TypedDict, QueryIntent |
| 目录结构 | ✅ | 脚本目录重组完成 |
| Mono-directory 结构 | ✅ | `gouchen/` + `gouchen-frontend/` 同层级 |

### 2.2 服务层

| 功能 | 状态 | 说明 |
|------|------|------|
| SchemaStore | ✅ | **纯 Qdrant 向量检索**（已移除关键词回退） |
| SchemaEmbeddingService | ✅ | BAAI/bge-small-zh 本地向量化 |
| QdrantClient | ✅ | Qdrant HTTP API 客户端 |
| PermissionService | ✅ | 角色基础权限控制 (RBAC) |
| AuditService | ✅ | JSONL 格式审计日志 |
| **QueryTracer** | ✅ | **节点级执行追踪**，每个查询生成独立 JSON trace 文件 |

### 2.3 Graph 节点（8节点工作流）

| 节点 | 状态 | 核心能力 |
|------|------|----------|
| Intent | ✅ | 意图解析 + 分析类型识别（single/mom/yoy/comparison） |
| **Clarification** | ✅ | **歧义检测** + 多轮澄清对话 |
| Schema | ✅ | **Qdrant 向量检索** + 权限过滤 |
| SQL Generator | ✅ | 结构化输出 + 简化提示词 |
| Review | ✅ | HITL 中断（interrupt）+ 人工审核 |
| Executor | ✅ | Doris SQL 执行 |
| Summarizer | ✅ | **自然语言总结**（KPI/时间序列/分组对比） |
| Formatter | ✅ | 图表推荐（KPI/折线/柱状/饼图/表格） |

### 2.4 API 层

| 接口 | 状态 | 说明 |
|------|------|------|
| POST /query | ✅ | 创建查询，触发 Graph 执行 |
| POST /clarify | ✅ | **回复澄清问题**，继续查询流程 |
| POST /approve | ✅ | 审核 SQL，Command(resume=...) 继续 |
| GET /status/{thread_id} | ✅ | 查询执行状态 |
| GET /traces | ✅ | 查询最近执行追踪列表 |
| GET /traces/{trace_id} | ✅ | 获取单个查询完整执行链路 |
| GET /health | ✅ | 健康检查 |

### 2.5 前端功能

| 功能 | 状态 | 说明 |
|------|------|------|
| 暗色主题 UI | ✅ | 参考 Kimi/DeepSeek 风格，暗色背景、清晰边框 |
| 对话输入框 | ✅ | 圆角、边框、发送按钮，视觉层次分明 |
| 侧边栏会话列表 | ✅ | 与主对话区视觉分离 |
| 历史会话切换 | ✅ | 点击历史会话可正确切回，状态完整恢复 |
| 会话置顶 | ✅ | 点击 ⋮ 菜单选择置顶 |
| 会话重命名 | ✅ |  inline 编辑会话标题 |
| 会话删除 | ✅ | 删除会话并清理 localStorage |
| 用户消息复制 | ✅ | 悬浮在用户消息气泡上显示复制按钮 |
| 用户消息编辑 | ✅ | 悬浮显示编辑按钮，确认后截断后续消息并重新提交 |
| 结果展示 | ✅ | 支持表格、自动图表、SQL 面板、自然语言总结 |
| HITL 状态保持 | ✅ | 切换会话后 pending approval / clarification 状态正确恢复 |
| 前端测试 | ✅ | Vitest 12 项测试全部通过 |

### 2.6 数据层 (Doris)

| 层级 | 状态 | 说明 |
|------|------|------|
| ODS | ✅ | ods_orders, ods_order_items |
| DIM | ✅ | dim_date, dim_region, dim_product, dim_user |
| DWD | ✅ | dwd_order_detail |
| DWS | ✅ | dws_sales_daily, dws_user_stats, dws_product_stats, dws_region_stats |
| ADS | ✅ | ads_sales_kpi, ads_user_retention, ads_region_rank, ads_category_rank |

### 2.7 测试

| 测试类型 | 状态 | 说明 |
|----------|------|------|
| SchemaStore 测试 | ✅ | `tests/test_schema_store.py` |
| Phase 1 测试用例 | ✅ | 30 个测试用例定义 |
| 前端单元测试 | ✅ | 12 项 Vitest 测试通过 |

---

## 三、前端技术细节

### 3.1 状态管理

- **useQuery.ts**: 自定义 Hook，封装后端 API 调用，维护 `messages[]`、`state`、`pendingInfo`、`clarificationInfo`。
- **ChatPage.tsx**: 管理 `sessions`、`activeThreadId`、`input`，整合 Sidebar、ChatMessage、ClarificationForm、ApprovalPanel。
- **状态持久化**: 完整快照（messages + state + pendingInfo + clarificationInfo）按 `thread_id` 存入 `localStorage`，切换历史会话时完整恢复 UI 状态。

### 3.2 组件清单

| 组件 | 功能 |
|------|------|
| Sidebar.tsx | 会话列表，支持置顶/重命名/删除 |
| ChatMessage.tsx | 渲染用户/助手/系统消息，用户消息支持复制和编辑 |
| ApprovalPanel.tsx | SQL 审核面板，显示生成的 SQL 和通过/拒绝按钮 |
| ClarificationForm.tsx | 澄清问题表单，用户填写后提交 |
| AutoChart.tsx | 根据数据自动推断并渲染 Recharts 图表 |
| DataTable.tsx | 数据表格展示 |
| SqlPanel.tsx | SQL 代码高亮展示 |

### 3.3 HITL 中断支持

前端完整支持两个 LangGraph 中断点：

1. **Clarification** (`status: "needs_clarification"`) → 渲染澄清表单 → `POST /clarify`
2. **Approval** (`status: "pending_approval"`) → 渲染审核面板 → `POST /approve`

切换会话后，中断状态从 `localStorage` 恢复，用户可以继续之前的审批或澄清流程。

---

## 四、近期更新记录

### 2026-04-14: 后端可观测性增强（Trace Logging 系统）

**变更内容**:
1. 新增 `QueryTracer` 服务：`data/traces/{日期}/{trace_id}.json`
2. 新增 `wrap_node` 中间件：自动记录 LangGraph 每个节点的 `start`/`success`/`error`/`interrupt`
3. API 层集成：在 `/query`、`/clarify`、`/approve` 生命周期中写入 trace
4. 新增接口：`GET /traces`、`GET /traces/{trace_id}`
5. State snapshot 裁剪：只保留节点级关键字段，避免 trace 文件过大

**影响文件**:
- `src/services/tracer.py`
- `src/graph/logging_middleware.py`
- `src/graph/builder.py`
- `src/api/routes/query.py`

### 2026-04-14: SchemaStore 改为纯向量召回

**变更内容**:
1. 移除 `_keyword_search`、`_score_table`、`_extract_keywords` 等关键词匹配 fallback
2. `search()` 仅通过 `SchemaEmbeddingService` 走向量搜索
3. 向量索引构建失败或搜索失败时直接抛异常，不再静默降级

**影响文件**:
- `src/services/schema_store.py`
- `tests/test_schema_store.py`

### 2026-04-14: 启动时 Hugging Face 后台线程联网报错

| 问题 | 影响 | 修复方案 |
|------|------|----------|
| `transformers` 启动后台线程 `Thread-auto_conversion` 尝试连接 Hugging Face Hub，因网络不通抛出 `httpx.ConnectTimeout` | 中 | 在 `SchemaEmbeddingService._get_model()` 中，导入 `sentence_transformers` 之前 monkey-patch `transformers.safetensors_conversion.auto_conversion` 为空函数，彻底禁用该后台线程。同时设置 `HF_HUB_OFFLINE=1` 和 `local_files_only=True` 作为双重保险 |

**备注**：这是一个 workaround。模型 `BAAI/bge-small-zh` 已完全缓存到本地，无需联网即可加载和推理。后续若升级 `transformers` 导致内部 API 变化，或改用其他 embedding 方案（如 onnxruntime / 远程 embedding API），需要重新评估并移除该 patch。

### 2026-04-12 ~ 2026-04-13: 前端联调与 bug 修复

| 问题 | 影响 | 修复方案 |
|------|------|----------|
| SchemaStore 未索引 Doris 表 | 高 | `str(t.datasource)` 返回 `"DatasourceType.DORIS"`，改为 `t.datasource == "doris"` |
| SQL 安全校验误杀 `create_time` | 中 | 将子串匹配 `"create" in sql_lower` 改为正则词边界 `\bcreate\b` |
| 切换历史会话丢失 pending 状态 | 高 | `localStorage` 从只存 `messages` 改为存完整快照（含 state/pendingInfo/clarificationInfo） |
| 总结文字重复渲染 | 中 | `useQuery.ts` 的 `handleResponse` 中移除了重复的 `summary` 赋值 |
| 历史会话无法切回 | 高 | 修复 `ChatPage.tsx` 中会话切换逻辑，确保加载对应 `thread_id` 的持久化状态 |

### 2026-04-08: Doris-only 架构重构

**变更内容**:
1. 移除 MySQL 数据源支持
2. 所有查询统一走 Doris
3. 简化提示词（移除 Doris 特有函数说明）
4. 脚本目录重组

**影响文件**:
- `src/graph/nodes/executor.py` - 移除数据源路由逻辑
- `src/graph/nodes/intent.py` - 更新提示词，移除 MySQL 引用
- `src/graph/nodes/sql_generator.py` - 简化提示词
- `src/graph/nodes/ambiguity_detector.py` - 更新指标映射
- `scripts/` - 目录重组

### 2026-04-07: Qdrant 向量数据库集成

**变更内容**:
1. 集成 Qdrant 向量数据库
2. 替换本地 pickle 存储
3. Schema 嵌入使用 BAAI/bge-small-zh

**新增文件**:
- `src/services/qdrant_client.py`
- `docker-compose.yml` (包含 Qdrant 服务)

---

## 五、项目目录结构

```
langchain-learning/
├── gouchen/                      # FastAPI 后端
│   ├── src/
│   │   ├── api/
│   │   │   └── routes/           # API 路由 (health, query)
│   │   ├── graph/
│   │   │   ├── nodes/            # 图节点
│   │   │   ├── builder.py        # 图构建器
│   │   │   └── state.py          # 状态定义
│   │   ├── services/             # 业务服务层
│   │   ├── config.py             # 配置管理
│   │   ├── models.py             # Pydantic 模型
│   │   └── main.py               # 应用入口
│   ├── scripts/                  # 工具脚本
│   ├── tests/                    # 测试代码
│   ├── data/                     # 数据文件
│   ├── docker-compose.yml        # Docker Compose 配置
│   └── pyproject.toml            # Python 项目配置
│
├── gouchen-frontend/             # Vite + React 前端
│   ├── src/
│   │   ├── components/           # React 组件
│   │   ├── pages/                # 页面组件
│   │   ├── hooks/                # 自定义 Hooks
│   │   ├── api.ts                # API 封装
│   │   ├── App.tsx               # 应用根组件
│   │   └── main.tsx              # 入口
│   ├── package.json
│   └── vitest.config.ts
│
├── docs/                         # 文档
│   ├── project/
│   │   └── project-status.md     # 本文件
│   └── superpowers/
│       ├── plans/                # 实施计划
│       └── specs/                # 设计文档
│
└── .claude/
    └── CLAUDE.md                 # 项目开发指南
```

---

## 六、当前已知问题

| 问题 | 影响 | 状态 | 解决方案 |
|------|------|------|----------|
| SQL 结构准确性 | 中高 | 部分解决 | 简单查询 OK，复杂环比/同比依赖 LLM 生成，准确率不稳定 |
| **Trace 文件覆盖写** | 中 | **待办** | 同一个 `thread_id` 下新查询会覆盖旧 trace JSON，导致历史 trace 丢失。需要改为按查询实例唯一命名（如 `trace_id` + 时间戳/UUID） |
| 测试报告编码 | 低 | 已知 | Windows 控制台中文显示乱码，不影响功能 |

---

## 七、下一步建议

### 方案 A：进入 Phase 2（增强版）⭐ 推荐

**目标**: 提升查询复杂度和系统稳定性

1. **复杂查询支持**
   - 子查询（Subquery）
   - 窗口函数（ROW_NUMBER, RANK, LAG/LEAD）
   - CTE（公用表表达式）

2. **细粒度权限**
   - 行级权限（自动注入 WHERE 条件）
   - 字段级权限（SELECT 列表过滤）

3. **模板引擎**
   - 环比/同比/留存率等复杂分析改用硬编码模板
   - 简单查询继续用 LLM 生成
   - 混合架构提升准确率

**工作量**: 约 2-3 周
**价值**: 高（支持生产环境复杂需求）

---

### 方案 B：前端增强

**目标**: 提升用户体验和交互能力

1. **Markdown / 代码块渲染**
   - SQL 语法高亮优化
   - 支持 Markdown 列表、表格

2. **流式输出 (Streaming)**
   - SQL 生成和自然语言总结流式展示

3. **多会话管理增强**
   - 会话分组（按日期/项目）
   - 会话搜索

**工作量**: 约 1 周
**价值**: 中（提升用户体验）

---

### 方案 C：生产化准备

**目标**: 系统稳定性、可维护性

1. **Schema 自动同步**
   - 从 Doris 反射表结构
   - 定期同步机制

2. **监控告警**
   - SQL 生成成功率监控
   - 查询响应时间监控
   - 错误日志聚合

3. **缓存层**
   - 热点查询结果缓存
   - Schema 向量索引缓存

**工作量**: 约 1-2 周
**价值**: 中（运维友好）

---

## 八、决策建议

| 方案 | 适用场景 | 建议 |
|------|---------|------|
| **方案 A** | 需要支持复杂分析查询 | ⭐ **推荐**，提升 SQL 准确率 |
| **方案 B** | 注重用户体验优化 | 可作为并行小迭代 |
| **方案 C** | 已上线需运维 | 当前阶段优先级较低 |

**当前状态**: ✅ **Phase 1 + 前端联调已完成**，建议进入 Phase 2 增强版，重点提升复杂查询准确率和模板引擎支持。

---

## 九、参考文档

| 文档 | 路径 | 说明 |
|------|------|------|
| 开发指南 | `.claude/CLAUDE.md` | 项目命令、架构、调试须知 |
| 废弃记录 | `docs/deprecated.md` | 废弃代码清单 |
| 设计文档 | `docs/superpowers/specs/2025-04-05-gouchen-nl2sql-design.md` | 原始设计规格 |
| 澄清功能设计 | `docs/superpowers/specs/2025-04-08-clarification-design.md` | 多轮对话澄清设计 |
| 基础工作设计 | `docs/superpowers/specs/2025-04-08-gouchen-foundation-work-design.md` | Qdrant + Doris 架构 |

---

## 十、Git 仓库

**GitHub**: https://github.com/lss1231/gouchen.git

---

**下次更新**: 待 Phase 2 启动或重大功能迭代后更新

**联系人**: Claude Code 开发助手
