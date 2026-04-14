# 钩沉 (Gouchen) - NL2SQL 智能数据查询助手 设计文档

**版本**: v1.0  
**日期**: 2025-04-05  
**状态**: 设计阶段

---

## 1. 项目概述

### 1.1 项目定位
钩沉是一个企业级 NL2SQL（Natural Language to SQL）智能数据查询系统，通过自然语言理解将用户的数据查询需求转换为可执行的 SQL，并返回结构化的数据结果与可视化图表。

### 1.2 核心价值
- **降低数据查询门槛**：业务人员无需掌握 SQL 即可获得数据洞察
- **统一数据访问入口**：整合业务库（MySQL）与数据仓库（Doris）
- **安全可靠**：多层安全防护确保敏感数据不外泄
- **多模态结果呈现**：表格 + 可视化图表 + 自然语言总结

### 1.3 技术栈
| 层级 | 技术选型 |
|------|----------|
| 编程语言 | Python 3.10+ |
| Web 框架 | FastAPI |
| AI 框架 | Deep Agents + LangGraph |
| LLM | Kimi K2.5 / MiniMax (OpenAI-compatible API) |
| 向量检索 | Chroma / FAISS |
| 数据可视化 | ECharts / Plotly |
| 数据库 | MySQL 8.0, Apache Doris |
| 部署 | Docker Compose |

---

## 2. 需求分析

### 2.1 功能需求

#### 2.1.1 核心功能
| 功能模块 | 需求描述 | 优先级 |
|----------|----------|--------|
| 自然语言转 SQL | 支持中文自然语言查询，生成可执行的 SQL | P0 |
| 多数据源支持 | 同时支持 MySQL（业务库）和 Doris（数据仓库） | P0 |
| 多轮对话 | 查询存在歧义时，主动向用户澄清 | P1 |
| 可视化图表 | 根据数据特征自动推荐图表，支持用户指定 | P1 |
| 自然语言总结 | 对查询结果进行智能分析和总结 | P1 |
| SQL 审计日志 | 记录所有生成的 SQL 和执行结果 | P0 |

#### 2.1.2 查询能力分级

**第一阶段（MVP）**：
- 单表查询 + WHERE 条件
- 简单聚合（SUM, COUNT, AVG, MAX, MIN）
- 两表 INNER JOIN
- GROUP BY + HAVING

**第二阶段**：
- 多表 JOIN（3+ 表）
- 子查询
- 窗口函数（ROW_NUMBER, RANK, LAG/LEAD）
- CTE（公用表表达式）
- 时间序列分析（同比/环比）

### 2.2 数据域设计

#### 2.2.1 电商零售域（第一阶段）

| 主题 | 表名 | 说明 |
|------|------|------|
| 商品 | `dim_product` | 商品维度表 |
| 商品 | `dim_category` | 类目维度表 |
| 商品 | `dim_brand` | 品牌维度表 |
| 订单 | `fact_order` | 订单事实表 |
| 订单 | `fact_order_item` | 订单明细表 |
| 订单 | `dim_order_status` | 订单状态维度 |
| 用户 | `dim_user` | 用户维度表 |
| 用户 | `dim_user_level` | 用户等级维度 |
| 库存 | `fact_inventory` | 库存事实表 |
| 库存 | `dim_warehouse` | 仓库维度表 |
| 物流 | `fact_logistics` | 物流事实表 |
| 物流 | `dim_logistics_status` | 物流状态维度 |
| 支付 | `fact_payment` | 支付事实表 |
| 支付 | `dim_payment_method` | 支付方式维度 |
| 促销 | `dim_promotion` | 促销活动维度 |
| 地区 | `dim_region` | 地区维度表 |
| 时间 | `dim_date` | 日期维度表 |
| 时间 | `dim_time` | 时间维度表 |

**扩展预留**（第二阶段追加）：
- 供应商域（采购、供应商评估）
- 财务域（应收应付、成本核算）
- 营销域（广告投放、ROI分析）

### 2.3 非功能需求

#### 2.3.1 安全需求
| 安全层级 | 措施 |
|----------|------|
| Schema 脱敏 | LLM 只能访问表结构元数据，不接触业务数据 |
| 敏感字段屏蔽 | 身份证号、手机号、地址等字段默认不暴露 |
| 查询结果过滤 | SQL 在本地执行，结果经权限过滤后返回 |
| SQL 注入防护 | 使用参数化查询，禁止 DDL 操作 |
| 审计日志 | 记录用户、查询原文、生成 SQL、执行时间 |

#### 2.3.2 权限模型

**表级权限**：控制用户可查询的表范围
- 示例：客服角色只能访问 `dim_user`, `fact_order`, `fact_order_item`

**行级权限**：控制用户可见的数据范围
- 示例：华东区销售只能看到 `region_code = 'EAST'` 的数据

**字段级权限**：控制用户可查询的字段
- 示例：普通员工无法查询 `user_phone`, `user_email` 字段

#### 2.3.3 性能需求
| 指标 | 目标值 |
|------|--------|
| 单次查询响应时间 | < 3s（不含结果渲染） |
| 并发用户数 | 50+ |
| SQL 生成准确率 | > 85%（第一阶段） |
| SQL 生成准确率 | > 92%（第二阶段） |

---

## 3. 技术架构

### 3.1 系统架构图

```
┌─────────────────────────────────────────────────────────────────────┐
│                          API Gateway (FastAPI)                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐   │
│  │ POST /query  │  │POST /clarify │  │   GET /schema            │   │
│  └──────────────┘  └──────────────┘  └──────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    NL2SQL Agent (Deep Agents)                        │
│                                                                      │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                    Deep Agent Orchestrator                    │   │
│  │  - TodoListMiddleware (任务规划)                              │   │
│  │  - HumanInTheLoopMiddleware (歧义澄清)                        │   │
│  │  - FilesystemMiddleware (缓存/日志)                           │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                                                                      │
│  ┌───────────────┐  ┌───────────────┐  ┌───────────────────────┐   │
│  │ Intent Parser │→ │ Schema RAG    │→ │ SQL Generator         │   │
│  │  (意图理解)    │  │ (向量检索)     │  │ (SQL生成与验证)        │   │
│  └───────────────┘  └───────────────┘  └───────────────────────┘   │
│           ↓                  ↓                    ↓                  │
│  ┌───────────────┐  ┌───────────────┐  ┌───────────────────────┐   │
│  │ Query         │  │ Relevant      │  │ SQL Validator         │   │
│  │ Classifier    │  │ Tables/Fields │  │ (语法+权限+安全)       │   │
│  └───────────────┘  └───────────────┘  └───────────────────────┘   │
│                                                                      │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                    Result Processor                           │   │
│  │  - 数据格式化 → 图表推荐 → 可视化渲染 → 智能总结                │   │
│  └──────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
                                    │
        ┌───────────────────────────┼───────────────────────────┐
        ▼                           ▼                           ▼
┌───────────────┐          ┌───────────────┐          ┌───────────────┐
│   MySQL       │          │    Doris      │          │  Permission   │
│  (业务库)      │          │  (数据仓库)    │          │   Service     │
└───────────────┘          └───────────────┘          └───────────────┘
        │                           │                           │
        └───────────────────────────┴───────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    Vector Store (Chroma/FAISS)                       │
│  - 表结构向量索引                                                     │
│  - 字段语义向量索引                                                   │
│  - 查询示例向量索引                                                   │
└─────────────────────────────────────────────────────────────────────┘
```

### 3.2 核心模块设计

#### 3.2.1 Intent Parser（意图解析器）

**职责**：将自然语言查询解析为结构化的查询意图

**输出结构**：
```python
class QueryIntent(BaseModel):
    metrics: List[str]          # 指标：销售额、订单量、用户数
    dimensions: List[str]       # 维度：时间、地区、类目
    filters: List[Filter]       # 过滤条件
    time_range: TimeRange       # 时间范围
    aggregation: Aggregation    # 聚合方式
    sort: Optional[Sort]        # 排序
    limit: Optional[int]        # 限制条数
```

**示例**：
- 输入："上个月华东区手机类目的销售额是多少"
- 输出：
  ```json
  {
    "metrics": ["sales_amount"],
    "dimensions": ["category", "region"],
    "filters": [
      {"field": "category", "op": "=", "value": "手机"},
      {"field": "region", "op": "=", "value": "华东"}
    ],
    "time_range": {"type": "last_month"},
    "aggregation": {"type": "sum"}
  }
  ```

#### 3.2.2 Schema RAG（Schema 检索增强）

**职责**：根据查询意图检索最相关的表和字段，而非加载全量 Schema

**策略**：
1. 将所有表和字段的描述向量化存入 Chroma
2. 使用查询意图作为检索 query
3. Top-K 检索 + 相关性阈值过滤
4. 返回相关表结构给 SQL Generator

**向量化内容**：
- 表名 + 表中文描述
- 字段名 + 字段中文描述 + 数据类型 + 示例值

#### 3.2.3 SQL Generator（SQL 生成器）

**职责**：根据意图和 Schema 生成符合 MySQL/Doris 语法的 SQL

**输入**：
- QueryIntent
- 相关表结构（已脱敏）
- 数据源类型（mysql/doris）

**输出**：
```python
class GeneratedSQL(BaseModel):
    sql: str                    # 生成的 SQL
    datasource: str             # 数据源标识
    tables_involved: List[str]  # 涉及的表
    confidence: float           # 置信度
    explanation: str            # SQL 解释（用于用户确认）
```

**方言适配**：
| 特性 | MySQL | Doris |
|------|-------|-------|
| 日期函数 | `DATE_FORMAT()` | `DATE_FORMAT()` |
| 窗口函数 | 8.0+ 支持 | 完全支持 |
| 位图计算 | 不支持 | `BITMAP_UNION()` |
| Approximate Query | 不支持 | `APPROX_COUNT_DISTINCT()` |

#### 3.2.4 SQL Validator（SQL 验证器）

**多层验证**：
1. **语法验证**：使用 `sqlparse` 解析，确保语法正确
2. **权限验证**：检查用户是否有权访问涉及的表和字段
3. **安全验证**：
   - 禁止 DDL（CREATE/ALTER/DROP）
   - 禁止 DML（INSERT/UPDATE/DELETE）
   - 检测敏感字段访问
4. **性能验证**：预估扫描数据量，预警大表全表扫描

#### 3.2.5 Result Processor（结果处理器）

**流程**：
```
原始数据 → 数据清洗 → 图表推荐 → 可视化渲染 → 智能总结
```

**图表推荐规则**：
| 数据特征 | 推荐图表 |
|----------|----------|
| 单指标 + 时间序列 | 折线图 |
| 单指标 + 离散维度 | 柱状图 |
| 占比分析 | 饼图/环形图 |
| 多指标对比 | 分组柱状图 |
| 地理数据 | 地图热力图 |
| 相关性分析 | 散点图 |

**用户指定图表**：
- 若用户指定与数据不兼容的图表类型，返回友好提示并提供替代方案

### 3.3 数据流

```
[用户] → 自然语言查询
  ↓
[API Gateway] → 身份认证 + 参数校验
  ↓
[Intent Parser] → QueryIntent
  ↓
[Schema RAG] → 相关表结构
  ↓
[SQL Generator] → 候选 SQL
  ↓
[SQL Validator] → 验证通过？
  ↓ 否
[HumanInTheLoop] → 澄清/修正
  ↓ 是
[Query Executor] → 在目标数据源执行
  ↓
[Permission Filter] → 行级/字段级过滤
  ↓
[Result Processor] → 格式化 + 图表 + 总结
  ↓
[用户] ← JSON 响应
```

---

## 4. 数据模型

### 4.1 权限模型

```python
# 用户-角色-权限体系
class User(BaseModel):
    user_id: str
    username: str
    roles: List[str]
    data_scope: DataScope  # 数据范围约束

class Role(BaseModel):
    role_id: str
    role_name: str
    permissions: List[Permission]

class Permission(BaseModel):
    resource_type: Literal["table", "field", "row"]
    resource_id: str
    actions: List[Literal["read", "query"]]
    conditions: Optional[Dict]  # 行级权限条件

# 示例：华东区销售角色
{
    "role_id": "sales_east",
    "permissions": [
        {
            "resource_type": "table",
            "resource_id": "fact_order",
            "actions": ["read"]
        },
        {
            "resource_type": "row",
            "resource_id": "fact_order",
            "conditions": {"region_code": "EAST"}
        },
        {
            "resource_type": "field",
            "resource_id": "dim_user.user_phone",
            "actions": []  # 空表示禁止访问
        }
    ]
}
```

### 4.2 审计日志模型

```python
class QueryAuditLog(BaseModel):
    log_id: str
    timestamp: datetime
    user_id: str
    natural_language: str       # 原始查询
    intent_json: Dict           # 解析后的意图
    generated_sql: str          # 生成的 SQL
    datasource: str             # 数据源
    execution_time_ms: int      # 执行耗时
    row_count: int              # 返回行数
    status: Literal["success", "failed", "rejected"]
    error_message: Optional[str]
    client_ip: str
```

### 4.3 Schema 元数据模型

```python
class TableMetadata(BaseModel):
    table_id: str
    table_name: str
    table_cn_name: str
    description: str
    datasource: str             # mysql/doris
    database: str
    is_sensitive: bool
    owner: str
    tags: List[str]
    fields: List[FieldMetadata]

class FieldMetadata(BaseModel):
    field_id: str
    field_name: str
    field_cn_name: str
    data_type: str
    description: str
    is_sensitive: bool
    is_pk: bool
    is_fk: bool
    fk_reference: Optional[str]  # 外键引用
    example_values: List[str]
```

---

## 5. 接口设计

### 5.1 核心接口

#### 5.1.1 执行查询
```http
POST /api/v1/query
Content-Type: application/json
Authorization: Bearer {token}

{
    "query": "上个月华东区各品类销售额排名",
    "datasource": "doris",           // 可选，默认自动选择
    "chart_type": "auto",            // auto | bar | line | pie | table
    "max_rows": 1000
}
```

**成功响应**：
```json
{
    "success": true,
    "data": {
        "sql": "SELECT ...",
        "execution_time_ms": 245,
        "row_count": 15,
        "columns": [
            {"name": "category_name", "type": "string", "cn_name": "品类"},
            {"name": "sales_amount", "type": "decimal", "cn_name": "销售额"}
        ],
        "rows": [...],
        "visualization": {
            "chart_type": "bar",
            "config": {...},
            "option": {...}  // ECharts option
        },
        "summary": "上个月华东区销售额排名前三的品类分别是：手机（¥1,234,567）、电脑（¥987,654）、家电（¥876,543）..."
    }
}
```

**需澄清响应**：
```json
{
    "success": false,
    "clarification_needed": true,
    "clarification_id": "clf_xxx",
    "message": "查询中存在以下歧义，请确认：",
    "questions": [
        {
            "field": "sales_amount",
            "question": "您提到的"销售额"是指订单金额（order_amount）还是实际收款金额（paid_amount）？",
            "options": ["order_amount", "paid_amount"]
        }
    ]
}
```

#### 5.1.2 提交澄清答案
```http
POST /api/v1/query/clarify
Content-Type: application/json

{
    "clarification_id": "clf_xxx",
    "answers": {
        "sales_amount": "paid_amount"
    }
}
```

#### 5.1.3 获取 Schema 信息
```http
GET /api/v1/schema?datasource=mysql&keyword=订单
Authorization: Bearer {token}
```

**响应**：
```json
{
    "tables": [
        {
            "table_name": "fact_order",
            "table_cn_name": "订单事实表",
            "fields": [...]
        }
    ]
}
```

#### 5.1.4 健康检查
```http
GET /api/v1/health
```

---

## 6. 项目结构

```
gouchen/
├── README.md
├── requirements.txt
├── pyproject.toml
├── docker-compose.yml
├── .env.example
│
├── src/
│   ├── __init__.py
│   ├── main.py                 # FastAPI 入口
│   ├── config.py               # 配置管理
│   │
│   ├── api/
│   │   ├── __init__.py
│   │   ├── routes/
│   │   │   ├── __init__.py
│   │   │   ├── query.py        # 查询接口
│   │   │   ├── schema.py       # Schema 接口
│   │   │   └── health.py       # 健康检查
│   │   ├── middleware/
│   │   │   ├── __init__.py
│   │   │   ├── auth.py         # 认证中间件
│   │   │   └── audit.py        # 审计中间件
│   │   └── models/
│   │       ├── __init__.py
│   │       ├── request.py      # 请求模型
│   │       └── response.py     # 响应模型
│   │
│   ├── core/
│   │   ├── __init__.py
│   │   ├── agent/
│   │   │   ├── __init__.py
│   │   │   ├── nl2sql_agent.py # Deep Agent 主入口
│   │   │   ├── tools/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── intent_parser.py
│   │   │   │   ├── schema_retriever.py
│   │   │   │   ├── sql_generator.py
│   │   │   │   ├── sql_validator.py
│   │   │   │   ├── query_executor.py
│   │   │   │   └── result_processor.py
│   │   │   └── prompts/
│   │   │       ├── intent_parse.txt
│   │   │       ├── sql_generate.txt
│   │   │       └── result_summarize.txt
│   │   │
│   │   ├── security/
│   │   │   ├── __init__.py
│   │   │   ├── permission.py     # 权限检查
│   │   │   ├── sensitive_filter.py
│   │   │   └── sql_sanitizer.py
│   │   │
│   │   ├── visualization/
│   │   │   ├── __init__.py
│   │   │   ├── chart_recommender.py
│   │   │   ├── chart_generator.py
│   │   │   └── templates/        # ECharts 模板
│   │   │
│   │   └── database/
│   │       ├── __init__.py
│   │       ├── connection.py
│   │       ├── models.py
│   │       └── migrations/
│   │
│   ├── services/
│   │   ├── __init__.py
│   │   ├── auth_service.py
│   │   ├── audit_service.py
│   │   └── schema_service.py
│   │
│   └── utils/
│       ├── __init__.py
│       ├── logger.py
│       └── helpers.py
│
├── data/
│   ├── mock/                   # 模拟数据生成脚本
│   │   ├── generate_ecommerce.py
│   │   └── seed_data/
│   └── schema/                 # Schema 定义
│       └── ecommerce/
│
├── scripts/
│   ├── init_db.py              # 初始化数据库
│   ├── init_vector_store.py    # 初始化向量索引
│   └── init_permissions.py     # 初始化权限数据
│
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   ├── unit/
│   └── integration/
│
└── docs/
    ├── api.md
    └── deployment.md
```

---

## 7. 阶段规划

### Phase 1: MVP（4-6 周）

**目标**：验证核心链路，完成基础 NL2SQL 能力

**功能范围**：
- [ ] 项目基础架构搭建
- [ ] 模拟电商数据库搭建（MySQL + Doris）
- [ ] 基础 Intent Parser（规则 + LLM 混合）
- [ ] Schema RAG（Chroma 向量检索）
- [ ] SQL Generator（单表 + 简单 JOIN）
- [ ] SQL Validator（语法 + 基础安全）
- [ ] Query Executor（支持 MySQL/Doris）
- [ ] 基础权限控制（表级）
- [ ] 审计日志
- [ ] 表格结果展示
- [ ] 自动图表推荐（柱状图、折线图）

**成功标准**：
- 15 张核心表的 Schema 向量化
- 单表查询准确率 > 85%
- 简单 JOIN 查询准确率 > 75%
- P95 响应时间 < 3s

### Phase 2: 增强版（4-6 周）

**目标**：提升查询复杂度，完善安全和权限

**功能范围**：
- [ ] 多轮对话澄清歧义
- [ ] 复杂查询支持（子查询、窗口函数、CTE）
- [ ] 行级 + 字段级权限
- [ ] 敏感字段自动脱敏
- [ ] 用户指定图表类型
- [ ] 自然语言总结
- [ ] SQL 性能预警
- [ ] 查询历史与收藏
- [ ] 扩展数据域（供应商、财务）

**成功标准**：
- 复杂查询准确率 > 85%
- 权限控制覆盖率 100%
- 敏感数据 0 泄露

### Phase 3: 企业级（6-8 周）

**目标**：生产就绪，支持规模化部署

**功能范围**：
- [ ] 多租户支持
- [ ] 企业 SSO 集成（LDAP/OAuth2）
- [ ] 查询结果缓存
- [ ] 模型 Fine-tuning
- [ ] A/B 测试框架
- [ ] 监控告警（Prometheus + Grafana）
- [ ] Admin 管理后台
- [ ] 数据血缘追踪
- [ ] API 网关集成

---

## 8. 安全设计详解

### 8.1 数据安全分层

```
Layer 1: Schema 层脱敏
├─ LLM 只能看到：表名、字段名、字段类型、描述
├─ 隐藏：实际数据、敏感字段含义
└─ 实现：Schema RAG 时过滤敏感字段

Layer 2: SQL 生成层控制
├─ 禁止 DDL/DML 语句
├─ 禁止 UNION 外部查询
├─ 强制 LIMIT 限制
└─ 实现：SQL Validator + 语法白名单

Layer 3: 执行层过滤
├─ 行级：WHERE 条件自动注入
├─ 字段级：SELECT 列表过滤
└─ 实现：Query Executor 拦截重写

Layer 4: 结果层脱敏
├─ 敏感字段值掩码（手机号：138****8888）
├─ 结果集大小限制
└─ 实现：Result Processor 后处理
```

### 8.2 SQL 注入防护

- **参数化查询**：所有生成的 SQL 使用参数绑定
- **白名单校验**：只允许 SELECT 语句
- **关键字黑名单**：禁止 `--`, `/*`, `*/`, `;`, `xp_` 等
- **权限最小化**：数据库连接使用只读账号

### 8.3 敏感数据识别

```python
SENSITIVE_PATTERNS = {
    "phone": r"phone|mobile|tel|电话|手机",
    "email": r"email|mail|邮箱|邮件",
    "id_card": r"id_card|identity|身份证|身份证号",
    "address": r"address|addr|地址|住址",
    "name": r"real_name|full_name|姓名|真实姓名",
    "bank_card": r"bank_card|card_no|银行卡|卡号",
}
```

---

## 9. 部署架构

### 9.1 开发环境（Docker Compose - 方案A）

**适用场景**：MVP 开发阶段，使用外部 MySQL/Doris，只启动 API 和 Chroma

```yaml
# docker-compose.yml
version: '3.8'
services:
  gouchen-api:
    build: .
    ports:
      - "8000:8000"
    environment:
      # 连接宿主机的 MySQL 和 Doris（Windows/Mac 使用 host.docker.internal）
      - MYSQL_HOST=host.docker.internal
      - MYSQL_PORT=3306
      - MYSQL_USER=${MYSQL_USER}
      - MYSQL_PASSWORD=${MYSQL_PASSWORD}
      - MYSQL_DATABASE=gouchen
      - DORIS_HOST=host.docker.internal
      - DORIS_PORT=9030
      - DORIS_USER=${DORIS_USER}
      - DORIS_PASSWORD=${DORIS_PASSWORD}
      - DORIS_DATABASE=gouchen_dw
      # 连接 compose 内的 Chroma
      - CHROMA_HOST=chroma
      - CHROMA_PORT=8000
      - LLM_API_KEY=${LLM_API_KEY}
      - LLM_BASE_URL=${LLM_BASE_URL}
    depends_on:
      - chroma
    extra_hosts:
      - "host.docker.internal:host-gateway"

  chroma:
    image: chromadb/chroma:latest
    ports:
      - "8001:8000"  # 映射到宿主机 8001，避免与 API 的 8000 冲突
    volumes:
      - chroma_data:/chroma/chroma

volumes:
  chroma_data:
```

**说明**：
- `host.docker.internal` 让容器访问宿主机的服务（你的 MySQL/Doris）
- 需要先在 `.env` 文件中配置好数据库连接信息和 LLM API Key
- Chroma 映射到宿主机 8001 端口，避免与 API 的 8000 冲突

### 9.2 完整环境（Docker Compose - 方案B）

**适用场景**：MVP 完成后，给其他开发者一键部署完整环境

```yaml
# docker-compose.full.yml
version: '3.8'
services:
  gouchen-api:
    build: .
    ports:
      - "8000:8000"
    environment:
      - MYSQL_HOST=mysql
      - MYSQL_PORT=3306
      - MYSQL_USER=gouchen
      - MYSQL_PASSWORD=gouchen_pass
      - MYSQL_DATABASE=gouchen
      - DORIS_HOST=doris-fe
      - DORIS_PORT=9030
      - DORIS_USER=root
      - DORIS_PASSWORD=
      - DORIS_DATABASE=gouchen_dw
      - CHROMA_HOST=chroma
      - CHROMA_PORT=8000
      - LLM_API_KEY=${LLM_API_KEY}
      - LLM_BASE_URL=${LLM_BASE_URL}
    depends_on:
      mysql:
        condition: service_healthy
      doris-fe:
        condition: service_started
      chroma:
        condition: service_started

  mysql:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: gouchen
      MYSQL_USER: gouchen
      MYSQL_PASSWORD: gouchen_pass
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql
      - ./data/seed:/docker-entrypoint-initdb.d
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      timeout: 20s
      retries: 10

  doris-fe:
    image: apache/doris:2.0.3-fe
    environment:
      - FE_SERVERS=fe1:127.0.0.1:9010
      - FE_ID=1
    ports:
      - "8030:8030"
      - "9030:9030"
    volumes:
      - doris_fe_data:/opt/doris/fe/doris-meta

  doris-be:
    image: apache/doris:2.0.3-be
    environment:
      - FE_SERVERS=fe1:127.0.0.1:9010
      - BE_ADDR=127.0.0.1:9050
    depends_on:
      - doris-fe
    volumes:
      - doris_be_data:/opt/doris/be/storage

  chroma:
    image: chromadb/chroma:latest
    volumes:
      - chroma_data:/chroma/chroma

volumes:
  mysql_data:
  doris_fe_data:
  doris_be_data:
  chroma_data:
```

### 9.2 生产环境建议

- **API 服务**：部署 3+ 实例，负载均衡
- **数据库**：使用云托管 RDS（阿里云 RDS、AWS RDS）
- **Doris**：独立集群部署，与 API 服务分离
- **向量检索**：Chroma 可替换为 Pinecone/Milvus
- **缓存**：Redis 用于查询结果缓存
- **监控**：Prometheus + Grafana + Sentry

---

## 10. 风险评估与应对

| 风险 | 影响 | 应对策略 |
|------|------|----------|
| SQL 生成准确率不足 | 高 | 多轮对话澄清 + 人工审核机制 |
| LLM API 不稳定 | 高 | 配置备选模型（Kimi / MiniMax 切换） |
| 复杂查询超时 | 中 | SQL 性能预警 + 异步查询 + 结果缓存 |
| 敏感数据泄露 | 高 | 四层防护 + 审计日志 + 定期安全扫描 |
| Schema 变化 | 中 | Schema 版本管理 + 自动化同步 |

---

## 11. 附录

### 11.1 术语表

| 术语 | 说明 |
|------|------|
| NL2SQL | Natural Language to SQL，自然语言转 SQL |
| Deep Agents | LangChain 生态的高级 Agent 框架 |
| RAG | Retrieval Augmented Generation，检索增强生成 |
| Doris | 国产开源 MPP 分析型数据库 |
| CTE | Common Table Expression，公用表表达式 |

### 11.2 参考资料

- Deep Agents 官方文档
- LangGraph 官方文档
- Kimi API 文档
- Apache Doris 文档

---

**文档维护记录**

| 日期 | 版本 | 修改内容 | 作者 |
|------|------|----------|------|
| 2025-04-05 | v1.0 | 初始版本 | - |
