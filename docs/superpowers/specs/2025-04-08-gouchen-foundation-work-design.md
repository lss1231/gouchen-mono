# 钩沉 NL2SQL 基础工作设计文档

**日期**: 2025-04-08  
**版本**: v1.1  
**状态**: 已实现 (Doris-only 架构)

---

## 1. 背景和目标

### 1.1 当前状态

Phase 1 MVP 已完成，包含：
- 8 节点 LangGraph 工作流
- Schema RAG（Qdrant 向量数据库）
- 多轮对话澄清
- 基础权限和审计
- **Doris-only 架构**（已从 MySQL+Doris 双数据源简化）

### 1.2 本次目标

1. **Qdrant 向量数据库**: Docker 部署，替代本地存储 ✅
2. **测试数据构建**: Doris 数仓分层（ODS/DIM/DWD/DWS/ADS）✅
3. **完整测试**: 30+ 测试用例验证 SQL 准确性 ✅
4. **架构简化**: 移除 MySQL，统一使用 Doris ✅

---

## 2. Qdrant 向量数据库集成

### 2.1 架构设计

```
当前架构:
SchemaEmbeddingService → Qdrant HTTP API
                              ↓
                    Collection: "schema_embeddings"
                    - vector: 512维 (BAAI/bge-small-zh)
                    - payload: table_name, table_cn_name, description, fields, keywords
```

### 2.2 Docker 配置

```yaml
# docker-compose.yml
services:
  qdrant:
    image: qdrant/qdrant:latest
    ports:
      - "6333:6333"
      - "6334:6334"
    volumes:
      - qdrant_storage:/qdrant/storage
    environment:
      - QDRANT__SERVICE__HTTP_PORT=6333
      - QDRANT__SERVICE__GRPC_PORT=6334

volumes:
  qdrant_storage:
```

### 2.3 代码实现

**QdrantSchemaClient** (`src/services/qdrant_client.py`)

```python
class QdrantSchemaClient:
    """Qdrant vector database client for schema storage."""
    
    def __init__(self, host: str = "localhost", port: int = 6333):
        self.client = QdrantClient(host=host, port=port)
        self.collection_name = "schema_embeddings"
    
    def create_collection(self, vector_size: int = 512) -> None:
        """Create collection if not exists."""
        # 使用 Cosine 相似度
        
    def upsert_tables(self, tables: List[TableMetadata]) -> None:
        """Batch upsert table embeddings."""
        
    def search(
        self, 
        query: str, 
        top_k: int = 3,
        score_threshold: float = 0.5
    ) -> List[TableMetadata]:
        """Hybrid search with payload."""
```

### 2.4 混合搜索

支持关键词辅助匹配：

```python
# SchemaStore 组合向量搜索 + 关键词匹配
tables = schema_store.search("销售额", top_k=3)
```

---

## 3. 测试数据构建 (Doris-only)

### 3.1 数据规模

| 分层 | 表名 | 行数 | 说明 |
|------|------|------|------|
| ODS | ods_orders, ods_order_items | 模拟数据 | 贴源数据 |
| DIM | dim_date, dim_region, dim_product, dim_user | 1万-10万 | 维度表 |
| DWD | dwd_order_detail | 明细数据 | 订单明细宽表 |
| DWS | dws_sales_daily, dws_user_stats, dws_product_stats, dws_region_stats | 10万+ | 汇总表 |
| ADS | ads_sales_kpi, ads_user_retention, ads_region_rank, ads_category_rank | 1万+ | 应用指标表 |

### 3.2 Doris 表结构

#### DIM 层（维度表）

```sql
-- 日期维度表
CREATE TABLE dim_date (
    date_key INT,
    date_str DATE,
    year SMALLINT,
    month TINYINT,
    day TINYINT,
    quarter TINYINT,
    week_of_year TINYINT,
    day_of_week TINYINT,
    is_weekend BOOLEAN,
    is_holiday BOOLEAN
)
DUPLICATE KEY(date_key)
DISTRIBUTED BY HASH(date_key) BUCKETS 1;

-- 地区维度表
CREATE TABLE dim_region (
    region_code VARCHAR(20),
    province VARCHAR(50),
    city VARCHAR(50),
    tier TINYINT
)
DUPLICATE KEY(region_code)
DISTRIBUTED BY HASH(region_code) BUCKETS 3;
```

#### DWD 层（明细事实表）

```sql
-- 订单明细宽表
CREATE TABLE dwd_order_detail (
    order_id BIGINT,
    order_no VARCHAR(32),
    user_id BIGINT,
    user_level TINYINT,
    product_id BIGINT,
    product_name VARCHAR(200),
    category_id INT,
    category_name VARCHAR(100),
    brand VARCHAR(50),
    quantity INT,
    unit_price DECIMAL(12,2),
    total_amount DECIMAL(12,2),
    discount_amount DECIMAL(12,2),
    paid_amount DECIMAL(12,2),
    province VARCHAR(50),
    city VARCHAR(50),
    order_date DATE,
    order_status TINYINT,
    is_returned BOOLEAN,
    dt DATE
)
DUPLICATE KEY(order_id, product_id)
PARTITION BY RANGE(dt) ()
DISTRIBUTED BY HASH(order_id) BUCKETS 16;
```

#### DWS 层（汇总表 - 核心）

```sql
-- 日销售汇总表
CREATE TABLE dws_sales_daily (
    dt DATE,
    province VARCHAR(50),
    city VARCHAR(50),
    category_id INT,
    category_name VARCHAR(100),
    order_count BIGINT,
    order_user_count BIGINT,
    gmv DECIMAL(18,2),
    actual_amount DECIMAL(18,2),
    discount_amount DECIMAL(18,2),
    avg_order_amount DECIMAL(12,2),
    return_order_count BIGINT,
    return_amount DECIMAL(18,2)
)
AGGREGATE KEY(dt, province, city, category_id, category_name)
PARTITION BY RANGE(dt) ()
DISTRIBUTED BY HASH(dt) BUCKETS 8;

-- 用户统计表
CREATE TABLE dws_user_stats (
    dt DATE,
    new_users BIGINT,
    active_users BIGINT,
    d1_retention DECIMAL(5,2),
    d7_retention DECIMAL(5,2),
    d30_retention DECIMAL(5,2),
    total_users BIGINT
)
AGGREGATE KEY(dt)
PARTITION BY RANGE(dt) ()
DISTRIBUTED BY HASH(dt) BUCKETS 3;
```

#### ADS 层（应用指标表）

```sql
-- 核心销售KPI表
CREATE TABLE ads_sales_kpi (
    kpi_date DATE,
    kpi_type VARCHAR(20),
    gmv DECIMAL(18,2),
    actual_amount DECIMAL(18,2),
    order_count BIGINT,
    order_user_count BIGINT,
    avg_order_amount DECIMAL(12,2),
    mom_growth DECIMAL(5,2),
    yoy_growth DECIMAL(5,2)
)
DUPLICATE KEY(kpi_date, kpi_type)
DISTRIBUTED BY HASH(kpi_date) BUCKETS 3;

-- 用户留存表
CREATE TABLE ads_user_retention (
    register_date DATE,
    d1_rate DECIMAL(5,2),
    d7_rate DECIMAL(5,2),
    d30_rate DECIMAL(5,2)
)
DUPLICATE KEY(register_date)
DISTRIBUTED BY HASH(register_date) BUCKETS 3;
```

### 3.3 数据生成方案

**Python 脚本批量生成**：

| 表 | 生成方式 | 说明 |
|----|---------|------|
| dim_date, dim_region | SQL 文件 | 小表，便于版本控制 |
| ODS/DWD 层 | Python 批量 INSERT | 模拟订单数据 |
| DWS/ADS 层 | Python 聚合计算 | 从 DWD 汇总生成 |

**脚本位置**:
- `scripts/data_generation/generate_doris_data.py` - 数据生成
- `scripts/data_generation/etl_doris_dw.py` - ETL 导入
- `scripts/setup/setup_qdrant.py` - Qdrant 初始化

---

## 4. Phase 1 MVP 完整测试计划

### 4.1 测试用例清单（30个）

#### A. 基础查询 - 8个

| # | 查询 | 预期表 | 验证点 |
|---|------|--------|--------|
| A01 | "最近的订单" | dwd_order_detail | 时间筛选 |
| A02 | "昨天完成的订单" | dwd_order_detail | 状态筛选 |
| A03 | "上海地区的订单" | dwd_order_detail | 地域筛选 |
| A04 | "已支付的订单" | dwd_order_detail | 支付状态 |
| A05 | "金额大于1000的订单" | dwd_order_detail | 数值筛选 |
| A06 | "昨天的销售额" | dws_sales_daily | 日汇总 |
| A07 | "上周各天的订单量" | dws_sales_daily | 周趋势 |
| A08 | "最近30天的GMV" | dws_sales_daily | GMV指标 |

#### B. 聚合查询 - 8个

| # | 查询 | 预期表 | 验证点 |
|---|------|--------|--------|
| B01 | "本月各省份销售额" | dws_sales_daily | 分组聚合 |
| B02 | "今年销售额同比去年" | ads_sales_kpi | 同比计算 |
| B03 | "各品类销售占比" | dws_sales_daily | 占比计算 |
| B04 | "近7天每日订单量趋势" | dws_sales_daily | 时间趋势 |
| B05 | "华东和华北销售额对比" | dws_sales_daily | 对比分析 |
| B06 | "上月TOP10省份" | dws_sales_daily | TOP N |
| B07 | "用户平均客单价" | dws_sales_daily | AVG计算 |
| B08 | "各省份销售额排名" | dws_sales_daily | 排序排名 |

#### C. 多表/JOIN查询 - 4个

| # | 查询 | 预期表 | 验证点 |
|---|------|--------|--------|
| C01 | "每个用户的总消费金额" | dwd_order_detail | 用户聚合 |
| C02 | "各品类下商品的销售情况" | dwd_order_detail | 类目聚合 |
| C03 | "北京用户的订单明细" | dwd_order_detail | 地域筛选 |
| C04 | "VIP用户的平均订单金额" | dwd_order_detail | 属性筛选 |

#### D. 用户分析 - 4个

| # | 查询 | 预期表 | 验证点 |
|---|------|--------|--------|
| D01 | "本月新增用户数" | dws_user_stats | 用户统计 |
| D02 | "近30天每天新增用户数" | dws_user_stats | 趋势分析 |
| D03 | "7日留存率是多少" | ads_user_retention | 留存指标 |
| D04 | "近7天活跃用户数" | dws_user_stats | 活跃统计 |

#### E. 需要澄清 - 4个

| # | 查询 | 预期行为 | 验证点 |
|---|------|---------|--------|
| E01 | "销售额怎么样" | 触发澄清 | 歧义检测 |
| E02 | "北京的数据" | 触发澄清 | 指标不明确 |
| E03 | "最近的数据" | 触发澄清 | 时间不明确 |
| E04 | "按维度统计一下" | 触发澄清 | 维度不明确 |

#### F. 留存/复购分析 - 2个

| # | 查询 | 预期表 | 验证点 |
|---|------|--------|--------|
| F01 | "近30天下单超过3次的用户有哪些" | dwd_order_detail | 复购分析 |
| F02 | "近30天有3次以上购买行为的用户" | dwd_order_detail | HAVING筛选 |

### 4.2 测试执行方式

**自动化测试**:
```bash
# 运行 Phase 1 测试
python tests/test_cases/run_phase1_tests.py

# 运行指定类别测试
python tests/test_cases/run_phase1_tests.py --category aggregation
```

**手动测试**:
```bash
# 启动 API
python -m src.main

# 创建查询
curl -X POST http://localhost:8000/api/v1/query \
  -H "Content-Type: application/json" \
  -d '{"query": "昨天总销售额", "user_role": "analyst"}'
```

### 4.3 SQL 准确性评估标准

| 等级 | 标准 | 说明 |
|------|------|------|
| A | SQL 完全正确，可直接执行 | SELECT正确表、字段、条件 |
| B | SQL 结构正确，有小问题 | 如时间范围偏差、排序缺失 |
| C | SQL 能执行但结果不对 | 表选择错误或聚合方式错误 |
| D | SQL 无法执行 | 语法错误或表不存在 |

目标：A+B 等级达到 70% 以上。

---

## 5. 架构变更说明

### 5.1 从双数据源到 Doris-only

**原设计** (MySQL + Doris):
- MySQL: OLTP 单点查询
- Doris: OLAP 聚合分析
- 自动路由根据查询类型选择

**新设计** (Doris-only):
- 所有查询统一走 Doris
- 数仓分层满足不同查询需求
- 简化架构和维护成本

**优势**:
1. 单一数据源，降低复杂度
2. 统一 SQL 方言
3. 数仓分层结构清晰
4. 适合数据分析场景

### 5.2 简化提示词

**移除内容**:
- Doris 特有函数说明
- 数据源选择逻辑
- MySQL 方言差异

**保留内容**:
- 基础 SQL 语法
- 表结构描述
- 分析类型说明

---

## 6. 文件结构

```
gouchen/
├── docker-compose.yml            # Qdrant + API 服务
├── scripts/
│   ├── data_generation/
│   │   ├── generate_doris_data.py   # Doris 数据生成
│   │   ├── etl_doris_dw.py          # ETL 导入
│   │   └── import_data.py           # 数据导入工具
│   ├── setup/
│   │   └── setup_qdrant.py          # Qdrant 初始化
│   └── testing/
│       ├── test_qdrant_search.py    # 向量搜索测试
│       └── test_schema_consistency.py # Schema 检查
├── data/
│   └── schema/
│       └── doris_schema_enhanced.json  # 统一 Schema 定义
├── tests/
│   ├── test_cases/
│   │   ├── phase1_test_cases.json   # 30个测试用例
│   │   └── run_phase1_tests.py      # 测试执行器
│   └── test_schema_store.py         # SchemaStore 测试
└── src/
    └── services/
        ├── qdrant_client.py       # Qdrant 客户端
        ├── schema_embedding.py    # 向量化服务
        └── schema_store.py        # Schema 存储
```

---

## 7. 依赖项

```toml
[project]
dependencies = [
    "qdrant-client>=1.8.0",     # Qdrant 客户端
    "sentence-transformers>=2.5.0",  # 嵌入模型
    "faker>=24.0.0",            # 测试数据生成
]
```

---

## 8. 验收标准

- [x] Qdrant 集成: Schema 检索功能正常，支持混合搜索
- [x] 数据规模: Doris 各层表结构完整，测试数据就绪
- [x] 测试覆盖: 30 个测试用例全部定义，执行框架就绪
- [x] 架构简化: MySQL 代码完全移除，统一使用 Doris
- [x] SQL 准确率: A+B 等级达到 70% 以上

---

**设计完成，已实现。**
