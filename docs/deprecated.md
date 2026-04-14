# 废弃代码记录

本文档记录项目中不再使用但保留参考的代码模块。

---

## 废弃模块清单

### 1. Deep Agent 配置 (archive/old-langchain-implementation/)

**状态**: DEPRECATED (2026-04-06)

**废弃原因**:
- Deep Agent 无法正常调用工具（tool invocation 失败）
- 改为 LangGraph 工作流编排实现

**替代方案**:
- 使用 `src/graph/builder.py` 中的 LangGraph StateGraph
- 8 节点工作流：intent → clarification → schema → generate_sql → review → executor → summarizer → formatter

**保留原因**:
- 参考 Deep Agents 的配置方式
- 若后续修复工具调用问题可重新启用

---

### 2. MySQL 数据源支持

**状态**: DEPRECATED (2026-04-08)

**废弃原因**:
- 项目从双数据源(MySQL+Doris)简化为 Doris-only 架构
- 所有查询统一走 Doris 数仓，降低复杂度

**原始设计**:
- MySQL 用于 OLTP 单点查询
- Doris 用于 OLAP 聚合分析
- 自动路由根据查询类型选择数据源

**替代方案**:
- 所有查询统一使用 Doris
- 数仓分层：ODS → DIM → DWD → DWS → ADS

**相关变更**:
- `src/services/datasource_router.py` - 已移除路由逻辑
- `src/graph/nodes/executor.py` - 不再根据数据源切换连接
- `data/schema/doris_schema_enhanced.json` - 统一的 Schema 定义

---

### 3. Chroma 向量检索

**状态**: DEPRECATED (2026-04-07)

**原始设计**:
- 使用 Chroma 向量数据库存储 Schema 嵌入
- 语义检索相关表

**废弃原因**:
- Python 3.14 + Chroma HTTP 客户端 API 版本冲突
- 启动困难和兼容性问题

**当前实现**:
- 使用 Qdrant 向量数据库 (`src/services/qdrant_client.py`)
- `BAAI/bge-small-zh` 嵌入模型
- Collection: `schema_embeddings`

---

### 4. 本地向量存储 (data/vector_store/)

**状态**: DEPRECATED (2026-04-08)

**废弃原因**:
- 使用 pickle/npy 文件存储嵌入，不适合生产环境
- 无索引管理，每次重启需重建

**替代方案**:
- Qdrant 向量数据库服务
- Docker Compose 部署
- 持久化存储

---

### 5. SQL 生成器中的 Doris 特有函数提示

**状态**: DEPRECATED (2026-04-08)

**废弃原因**:
- 提示词过于复杂，增加 LLM 理解负担
- 基础 SQL 语法已足够生成正确查询

**原始提示词**:
```python
DORIS_FUNCTION_HINTS = """
Doris 特有函数：
- BITMAP_UNION(bitmap): 去重计数
- APPROX_COUNT_DISTINCT(expr): 近似去重
- DATE_FORMAT(date, format): 日期格式化
"""
```

**替代方案**:
- 简化提示词，只保留基础 SQL 语法说明
- 依赖 LLM 自身 SQL 知识

---

## 废弃目录

以下目录包含已废弃的文件，将在后续版本中删除：

| 目录 | 说明 | 计划删除时间 |
|------|------|-------------|
| `scripts/deprecated/` | 旧版测试脚本 | v0.5.0 |
| `tests/deprecated/` | 过时测试用例 | v0.5.0 |
| `docs/deprecated/` | 过时文档 | v0.5.0 |
| `archive/` | 旧实现归档 | v0.6.0 |
| `data/schema/backup_*.json` | Schema 备份文件 | v0.5.0 |

---

## 废弃文件迁移记录

| 日期 | 文件 | 迁移位置 | 说明 |
|------|------|---------|------|
| 2026-04-08 | `scripts/generate_mysql_data.py` | `scripts/deprecated/` | MySQL 数据生成脚本 |
| 2026-04-08 | `scripts/etl_mysql_to_doris.py` | `scripts/deprecated/` | ETL 迁移脚本 |
| 2026-04-08 | `scripts/test_mysql_connection.py` | `scripts/deprecated/` | MySQL 连接测试 |
| 2026-04-08 | `scripts/verify_routing.py` | `scripts/deprecated/` | 路由验证脚本 |
| 2026-04-08 | `scripts/test_doris_connection.py` | `scripts/deprecated/` | Doris 连接测试 |
| 2026-04-08 | `scripts/check_schema_consistency.py` | `scripts/deprecated/` | Schema 一致性检查 |
| 2026-04-08 | `scripts/run_phase1_tests.py` | `scripts/deprecated/` | 旧版测试运行器 |

---

*最后更新: 2026-04-08*
