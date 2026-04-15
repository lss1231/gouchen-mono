---
name: gouchen-backend
description: |
  当用户要求修改 gouchen 后端代码时触发。
  关键词包括：修复后端 bug、重构后端、添加/修改 LangGraph 节点、
  SQL 生成、executor、schema_store、tracer、review、clarification、
  API 路由、权限、审计、向量检索、Qdrant、embedding、Doris 查询。
---

# Gouchen Backend Skill

## 目标

在涉及 gouchen FastAPI 后端开发时，帮助 Claude 快速建立对 LangGraph pipeline、状态定义和关键服务层的上下文理解，减少在新会话中漫无目的的文件扫描。

## 触发时机

当用户请求涉及以下任何内容时，**必须**先执行此 skill：
- 修改、添加或删除 `src/graph/nodes/` 中的节点
- 修改 SQL 生成、执行、审核逻辑
- 修改 Schema 检索、Embedding、Qdrant 相关代码
- 修改 API 路由、权限、审计、Trace 记录
- 修复后端 bug 或进行后端重构
- 修改 `src/config.py`、环境变量、启动流程

## 预读文件（必读）

开始任何后端代码修改前，按顺序读取以下文件以建立核心上下文：

1. **`src/graph/builder.py`** — 了解 8 节点 pipeline 的拓扑结构和路由逻辑：
   ```
   START -> intent -> clarification -> schema -> generate_sql -> review -> execute -> summarizer -> formatter -> END
   ```

2. **`src/graph/state.py`** — 了解 `NL2SQLState` 和 `QueryIntent` 的字段定义，这是所有节点之间传递的数据契约。

3. **目标文件本身** — 用户明确要求修改的文件。

## 工作流程

1. **读取预读文件**（使用 `Read` 工具）
2. **理解变更影响**：
   - 修改节点 → 是否需要同步修改 `builder.py` 中的边或条件路由？
   - 修改 state → 是否影响上游/下游节点的字段读写？
   - 修改服务 → 是否需要更新对应测试？
3. **按需扩展阅读**：
   - 若修改节点逻辑，查看相邻节点的输入/输出字段
   - 若修改服务，查看对应测试文件和 API 路由调用方
4. **执行修改**，保持相对导入规则

## 关键约束

- **所有 Python 文件必须使用相对导入**（`from .module import ...`）
- `tests/deprecated/` 有 collection errors，运行测试时跳过
- `DatasourceType.DORIS` 是 `str, Enum`，比较时直接用 `== "doris"`，不要用 `str()`
- SQL 安全校验使用正则词边界 `\b`，避免误杀如 `create_time` 的字段名

## 禁止行为

- 禁止在未读 `builder.py` 和 `state.py` 的情况下直接修改节点代码
- 禁止将绝对导入改为相对导入（或反之）的无意义重构
- 禁止删除未理解的代码（尤其是 `logging_middleware` 包裹和 HITL 中断逻辑）
