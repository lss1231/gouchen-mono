# 钩沉 (Gouchen) NL2SQL MVP 实现计划 - Deep Agents 版

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task.

**Goal:** 使用 Deep Agents 框架构建 NL2SQL 系统，利用内置的 `write_todos` 自动规划、`task` 子代理、以及 HITL 审批工作流。

**Architecture:** 主 Agent 协调多个专用工具（意图解析、Schema RAG、SQL 生成/验证/执行），敏感操作（SQL 执行）配置人工审批。

**Tech Stack:** Python 3.10+, Deep Agents, LangChain, Chroma, FastAPI

---

## 前置准备

### Task 1: 项目初始化

- [ ] 创建目录结构
```bash
mkdir -p gouchen/src/{tools,services,api/routes}
mkdir -p gouchen/{data/schema,scripts,tests}
cd gouchen && git init
```

- [ ] 创建 `pyproject.toml`
```toml
[project]
name = "gouchen"
version = "0.1.0"
requires-python = ">=3.10"
dependencies = [
    "fastapi>=0.104.0",
    "uvicorn[standard]>=0.24.0",
    "pydantic>=2.5.0",
    "pydantic-settings>=2.1.0",
    "sqlalchemy>=2.0.23",
    "pymysql>=1.1.0",
    "langchain>=0.3.0",
    "langchain-openai>=0.2.0",
    "langchain-chroma>=0.1.0",
    "langgraph>=0.2.0",
    "deepagents>=0.1.0",  # Deep Agents 框架
    "pandas>=2.1.0",
    "sqlparse>=0.4.4",
]

[project.optional-dependencies]
dev = ["pytest>=7.4.0", "pytest-asyncio>=0.21.0", "httpx>=0.25.0"]
```

- [ ] 创建 `.env.example`
```bash
# LLM (Kimi)
LLM_API_KEY=your_kimi_key
LLM_BASE_URL=https://api.moonshot.cn/v1
LLM_MODEL=moonshot-v1-8k

# MySQL (你的测试库)
MYSQL_HOST=host.docker.internal
MYSQL_PORT=3306
MYSQL_USER=gouchen
MYSQL_PASSWORD=gouchen_pass
MYSQL_DATABASE=gouchen

# Doris (你的测试库)
DORIS_HOST=host.docker.internal
DORIS_PORT=9030
DORIS_USER=root
DORIS_PASSWORD=
DORIS_DATABASE=gouchen_dw

# Chroma (Docker)
CHROMA_HOST=chroma
CHROMA_PORT=8000

# API
API_PORT=8000
```

- [ ] 安装依赖
```bash
python -m venv venv
source venv/Scripts/activate
pip install -e ".[dev]"
```

---

## 阶段一：基础设施

### Task 2: 配置与核心模型

**Files:**
- Create: `src/config.py`
- Create: `src/models.py`

- [ ] 创建 `src/config.py`
```python
from functools import lru_cache
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", extra="ignore")
    
    llm_api_key: str
    llm_base_url: str = "https://api.moonshot.cn/v1"
    llm_model: str = "moonshot-v1-8k"
    
    mysql_host: str = "localhost"
    mysql_port: int = 3306
    mysql_user: str
    mysql_password: str
    mysql_database: str
    
    doris_host: str = "localhost"
    doris_port: int = 9030
    doris_user: str
    doris_password: str = ""
    doris_database: str
    
    chroma_host: str = "localhost"
    chroma_port: int = 8000
    
    @property
    def mysql_url(self) -> str:
        return f"mysql+pymysql://{self.mysql_user}:{self.mysql_password}@{self.mysql_host}:{self.mysql_port}/{self.mysql_database}"
    
    @property
    def doris_url(self) -> str:
        return f"mysql+pymysql://{self.doris_user}:{self.doris_password}@{self.doris_host}:{self.doris_port}/{self.doris_database}"

@lru_cache
def get_settings():
    return Settings()
```

- [ ] 创建 `src/models.py`
```python
from enum import Enum
from typing import Any, Dict, List, Optional
from pydantic import BaseModel, Field

class DatasourceType(str, Enum):
    MYSQL = "mysql"
    DORIS = "doris"

class QueryIntent(BaseModel):
    """解析后的查询意图"""
    metrics: List[str] = Field(default=[], description="指标字段")
    dimensions: List[str] = Field(default=[], description="维度字段")
    filters: List[Dict[str, Any]] = Field(default=[], description="过滤条件")
    time_range: Optional[Dict[str, str]] = Field(default=None, description="时间范围")
    aggregation: str = Field(default="sum", description="聚合方式")
    sort_by: Optional[str] = Field(default=None, description="排序字段")
    sort_order: str = Field(default="desc", description="排序方向")
    limit: int = Field(default=1000, description="返回条数限制")

class TableMetadata(BaseModel):
    """表元数据"""
    table_name: str
    table_cn_name: str
    description: str
    datasource: DatasourceType
    fields: List[Dict[str, Any]]

class GeneratedSQL(BaseModel):
    """生成的 SQL"""
    sql: str
    datasource: DatasourceType
    tables: List[str]
    explanation: str

class QueryResult(BaseModel):
    """查询结果"""
    sql: str
    execution_time_ms: int
    row_count: int
    columns: List[Dict[str, str]]
    rows: List[Dict[str, Any]]
```

---

### Task 3: Schema 元数据与 RAG 索引

**Files:**
- Create: `data/schema/ecommerce_schema.json`
- Create: `src/services/schema_store.py`
- Create: `scripts/index_schema.py`

- [ ] 创建 `data/schema/ecommerce_schema.json`（精简版 6 张核心表）
```json
{
  "tables": [
    {
      "table_name": "dim_date",
      "table_cn_name": "日期维度表",
      "description": "日期、年份、月份、季度等时间维度",
      "datasource": "mysql",
      "fields": [
        {"field_name": "date_key", "field_cn_name": "日期键", "data_type": "INT", "description": "YYYYMMDD格式主键"},
        {"field_name": "date", "field_cn_name": "日期", "data_type": "DATE", "description": "标准日期"},
        {"field_name": "year", "field_cn_name": "年份", "data_type": "INT", "description": "四位年份"},
        {"field_name": "month", "field_cn_name": "月份", "data_type": "INT", "description": "1-12"}
      ]
    },
    {
      "table_name": "dim_region",
      "table_cn_name": "地区维度表",
      "description": "省市区三级行政区划信息",
      "datasource": "mysql",
      "fields": [
        {"field_name": "region_code", "field_cn_name": "地区编码", "data_type": "VARCHAR(20)", "description": "地区唯一编码"},
        {"field_name": "region_name", "field_cn_name": "地区名称", "data_type": "VARCHAR(100)", "description": "地区名称"},
        {"field_name": "province", "field_cn_name": "省份", "data_type": "VARCHAR(50)", "description": "省份名称"}
      ]
    },
    {
      "table_name": "dim_category",
      "table_cn_name": "商品类目表",
      "description": "商品类目层级结构",
      "datasource": "mysql",
      "fields": [
        {"field_name": "category_id", "field_cn_name": "类目ID", "data_type": "VARCHAR(50)", "description": "类目唯一标识"},
        {"field_name": "category_name", "field_cn_name": "类目名称", "data_type": "VARCHAR(100)", "description": "类目名称"},
        {"field_name": "parent_id", "field_cn_name": "父类目ID", "data_type": "VARCHAR(50)", "description": "上级类目ID"}
      ]
    },
    {
      "table_name": "dim_product",
      "table_cn_name": "商品维度表",
      "description": "商品基础信息",
      "datasource": "mysql",
      "fields": [
        {"field_name": "product_id", "field_cn_name": "商品ID", "data_type": "VARCHAR(50)", "description": "商品唯一标识"},
        {"field_name": "product_name", "field_cn_name": "商品名称", "data_type": "VARCHAR(200)", "description": "商品完整名称"},
        {"field_name": "category_id", "field_cn_name": "类目ID", "data_type": "VARCHAR(50)", "description": "关联类目表"},
        {"field_name": "price", "field_cn_name": "售价", "data_type": "DECIMAL(10,2)", "description": "商品售价"}
      ]
    },
    {
      "table_name": "fact_order",
      "table_cn_name": "订单事实表",
      "description": "订单主表，包含订单金额、状态等信息",
      "datasource": "mysql",
      "fields": [
        {"field_name": "order_id", "field_cn_name": "订单ID", "data_type": "VARCHAR(50)", "description": "订单唯一标识"},
        {"field_name": "order_date", "field_cn_name": "订单日期", "data_type": "DATE", "description": "下单日期"},
        {"field_name": "region_code", "field_cn_name": "地区编码", "data_type": "VARCHAR(20)", "description": "收货地区编码"},
        {"field_name": "order_amount", "field_cn_name": "订单金额", "data_type": "DECIMAL(12,2)", "description": "订单总金额"},
        {"field_name": "paid_amount", "field_cn_name": "实付金额", "data_type": "DECIMAL(12,2)", "description": "用户实际支付金额"},
        {"field_name": "order_status", "field_cn_name": "订单状态", "data_type": "VARCHAR(20)", "description": "待支付/已支付/已发货/已完成/已取消"}
      ]
    },
    {
      "table_name": "fact_order_item",
      "table_cn_name": "订单明细表",
      "description": "订单商品明细",
      "datasource": "mysql",
      "fields": [
        {"field_name": "item_id", "field_cn_name": "明细ID", "data_type": "VARCHAR(50)", "description": "明细唯一标识"},
        {"field_name": "order_id", "field_cn_name": "订单ID", "data_type": "VARCHAR(50)", "description": "关联订单表"},
        {"field_name": "product_id", "field_cn_name": "商品ID", "data_type": "VARCHAR(50)", "description": "关联商品表"},
        {"field_name": "quantity", "field_cn_name": "数量", "data_type": "INT", "description": "购买数量"},
        {"field_name": "item_amount", "field_cn_name": "明细金额", "data_type": "DECIMAL(12,2)", "description": "该商品总金额"}
      ]
    }
  ]
}
```

- [ ] 创建 `src/services/schema_store.py` - RAG 向量存储
```python
"""Schema RAG using Chroma for table retrieval."""
import json
from pathlib import Path
from typing import List

from langchain_chroma import Chroma
from langchain_core.documents import Document
from langchain_openai import OpenAIEmbeddings

from src.config import get_settings
from src.models import TableMetadata


class SchemaStore:
    """Vector store for schema metadata retrieval."""
    
    def __init__(self):
        settings = get_settings()
        self.embeddings = OpenAIEmbeddings(
            api_key=settings.llm_api_key,
            base_url=settings.llm_base_url,
            model="text-embedding-ada-002",
        )
        # Connect to Chroma server
        self.vectorstore = Chroma(
            collection_name="gouchen_schema",
            embedding_function=self.embeddings,
            persist_directory=None,  # Use Chroma server
            client_settings={"chroma_server_host": settings.chroma_host, 
                           "chroma_server_http_port": settings.chroma_port},
        )
    
    def _table_to_document(self, table: TableMetadata) -> Document:
        """Convert table metadata to Document for indexing."""
        # Build rich text representation
        content_parts = [
            f"表名: {table.table_name}",
            f"中文名: {table.table_cn_name}",
            f"描述: {table.description}",
            f"数据源: {table.datasource}",
            "字段列表:",
        ]
        
        for field in table.fields:
            content_parts.append(
                f"  - {field['field_name']} ({field['field_cn_name']}): "
                f"{field['data_type']} - {field['description']}"
            )
        
        content = "\n".join(content_parts)
        
        return Document(
            page_content=content,
            metadata={
                "table_name": table.table_name,
                "table_cn_name": table.table_cn_name,
                "datasource": table.datasource,
            }
        )
    
    def index_tables(self, tables: List[TableMetadata]) -> None:
        """Index tables to vector store."""
        documents = [self._table_to_document(t) for t in tables]
        
        # Clear existing and add new
        self.vectorstore.delete_collection()
        self.vectorstore = Chroma(
            collection_name="gouchen_schema",
            embedding_function=self.embeddings,
            client_settings={"chroma_server_host": get_settings().chroma_host,
                           "chroma_server_http_port": get_settings().chroma_port},
        )
        self.vectorstore.add_documents(documents)
    
    def retrieve(self, query: str, top_k: int = 3) -> List[TableMetadata]:
        """Retrieve relevant tables for query."""
        results = self.vectorstore.similarity_search(query, k=top_k)
        
        tables = []
        for doc in results:
            # Parse document back to TableMetadata
            # Note: In production, load full metadata from JSON
            tables.append(TableMetadata(
                table_name=doc.metadata["table_name"],
                table_cn_name=doc.metadata["table_cn_name"],
                description="",
                datasource=doc.metadata["datasource"],
                fields=[]
            ))
        return tables


# Global instance
_schema_store = None

def get_schema_store() -> SchemaStore:
    """Get or create schema store."""
    global _schema_store
    if _schema_store is None:
        _schema_store = SchemaStore()
    return _schema_store


def load_tables_from_json(path: Path) -> List[TableMetadata]:
    """Load table metadata from JSON file."""
    with open(path, "r", encoding="utf-8") as f:
        data = json.load(f)
    
    tables = []
    for table_data in data.get("tables", []):
        tables.append(TableMetadata(**table_data))
    return tables
```

- [ ] 创建 `scripts/index_schema.py` - 初始化向量索引
```python
#!/usr/bin/env python
"""Index schema metadata to Chroma vector store."""
import sys
from pathlib import Path

sys.path.insert(0, str(Path(__file__).parent.parent / "src"))

from src.services.schema_store import SchemaStore, load_tables_from_json

def main():
    print("Loading schema metadata...")
    schema_path = Path("data/schema/ecommerce_schema.json")
    tables = load_tables_from_json(schema_path)
    print(f"Loaded {len(tables)} tables")
    
    print("Indexing to Chroma...")
    store = SchemaStore()
    store.index_tables(tables)
    
    print("Testing retrieval...")
    test_queries = [
        "上个月销售额",
        "各品类订单量",
        "华东地区销售情况",
    ]
    
    for query in test_queries:
        results = store.retrieve(query, top_k=2)
        print(f"\nQuery: '{query}'")
        for r in results:
            print(f"  -> {r.table_cn_name} ({r.table_name})")
    
    print("\nIndexing complete!")

if __name__ == "__main__":
    main()
```

---

## 阶段二：Deep Agents 工具链

### Task 4: NL2SQL 工具集

**Files:**
- Create: `src/tools/intent_parser.py`
- Create: `src/tools/schema_retriever.py`
- Create: `src/tools/sql_generator.py`
- Create: `src/tools/sql_executor.py`
- Create: `src/tools/__init__.py`

- [ ] 创建 `src/tools/intent_parser.py`
```python
"""Intent parsing tool using LLM."""
import json
from langchain.tools import tool
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage, SystemMessage

from src.config import get_settings
from src.models import QueryIntent


@tool
def parse_intent(query: str) -> str:
    """
    Parse natural language query into structured intent.
    
    Args:
        query: The natural language query from user
        
    Returns:
        JSON string containing parsed intent with metrics, dimensions, filters, time_range, etc.
    """
    settings = get_settings()
    llm = ChatOpenAI(
        api_key=settings.llm_api_key,
        base_url=settings.llm_base_url,
        model=settings.llm_model,
        temperature=0.1,
    )
    
    system_prompt = """你是一个数据查询意图解析专家。
将用户的自然语言查询解析为结构化意图，返回 JSON 格式。

支持的指标：销售额(order_amount/paid_amount)、订单量、用户数、客单价
支持的维度：时间、地区、品类、商品
支持的时间范围：今天、昨天、本周、上周、近7天、近30天、本月、上个月

返回格式：
{
    "metrics": ["指标字段"],
    "dimensions": ["维度字段"],
    "filters": [{"field": "字段", "operator": "=", "value": "值"}],
    "time_range": {"type": "last_month"},
    "aggregation": "sum",
    "sort_by": null,
    "sort_order": "desc",
    "limit": 1000
}"""

    messages = [
        SystemMessage(content=system_prompt),
        HumanMessage(content=f"解析查询: {query}")
    ]
    
    response = llm.invoke(messages)
    
    # Extract JSON from response
    try:
        content = response.content
        # Find JSON in response
        if "```json" in content:
            content = content.split("```json")[1].split("```")[0]
        elif "```" in content:
            content = content.split("```")[1].split("```")[0]
        
        intent_data = json.loads(content.strip())
        intent = QueryIntent(**intent_data)
        return intent.model_dump_json()
    except Exception as e:
        # Fallback to simple intent
        intent = QueryIntent(metrics=["销售额"], dimensions=["时间"])
        return intent.model_dump_json()
```

- [ ] 创建 `src/tools/schema_retriever.py`
```python
"""Schema retrieval tool using RAG."""
import json
from langchain.tools import tool

from src.services.schema_store import get_schema_store, load_tables_from_json
from src.models import TableMetadata
from pathlib import Path


@tool
def retrieve_schema(query: str, top_k: int = 3) -> str:
    """
    Retrieve relevant database schema (tables and fields) for a query.
    
    Args:
        query: The natural language query or intent description
        top_k: Number of relevant tables to retrieve (default: 3)
        
    Returns:
        JSON string containing relevant tables with their fields and descriptions.
    """
    # Get from vector store
    store = get_schema_store()
    retrieved = store.retrieve(query, top_k=top_k)
    
    # Load full metadata
    schema_path = Path("data/schema/ecommerce_schema.json")
    all_tables = {t.table_name: t for t in load_tables_from_json(schema_path)}
    
    # Build full metadata for retrieved tables
    result_tables = []
    for r in retrieved:
        if r.table_name in all_tables:
            result_tables.append(all_tables[r.table_name])
    
    return json.dumps([t.model_dump() for t in result_tables], ensure_ascii=False)
```

- [ ] 创建 `src/tools/sql_generator.py`
```python
"""SQL generation tool using LLM."""
import json
from langchain.tools import tool
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage, SystemMessage

from src.config import get_settings


@tool
def generate_sql(intent_json: str, schema_json: str) -> str:
    """
    Generate SQL query from intent and schema.
    
    Args:
        intent_json: JSON string containing query intent (from parse_intent)
        schema_json: JSON string containing relevant tables (from retrieve_schema)
        
    Returns:
        JSON string with generated SQL, datasource, and explanation.
    """
    settings = get_settings()
    llm = ChatOpenAI(
        api_key=settings.llm_api_key,
        base_url=settings.llm_base_url,
        model=settings.llm_model,
        temperature=0.1,
    )
    
    system_prompt = """你是一个 SQL 生成专家。
根据查询意图和表结构生成可执行的 SQL 查询。

规则：
1. 只生成 SELECT 查询，禁止生成 INSERT/UPDATE/DELETE/DROP
2. 字段名使用表结构中的实际字段名
3. 必须添加 LIMIT 限制（默认 1000）
4. MySQL 语法，注意日期函数使用标准 SQL
5. 关联查询时使用正确的 JOIN 条件

返回 JSON 格式：
{
    "sql": "生成的 SQL 语句",
    "datasource": "mysql 或 doris",
    "tables": ["涉及的表名"],
    "explanation": "SQL 说明"
}"""

    messages = [
        SystemMessage(content=system_prompt),
        HumanMessage(content=f"意图: {intent_json}\n\n表结构: {schema_json}")
    ]
    
    response = llm.invoke(messages)
    
    # Extract JSON
    content = response.content
    if "```json" in content:
        content = content.split("```json")[1].split("```")[0]
    elif "```" in content:
        content = content.split("```")[1].split("```")[0]
    
    return content.strip()
```

- [ ] 创建 `src/tools/sql_executor.py`
```python
"""SQL execution tool with safety checks."""
import json
import time
from langchain.tools import tool
import sqlparse
from sqlalchemy import create_engine, text

from src.config import get_settings
from src.models import DatasourceType


FORBIDDEN_KEYWORDS = ['drop', 'delete', 'truncate', 'update', 'insert', 'create', 'alter']


def validate_sql(sql: str) -> tuple[bool, str]:
    """Validate SQL for safety."""
    sql_lower = sql.lower().strip()
    
    # Must be SELECT
    if not sql_lower.startswith('select'):
        return False, "只允许 SELECT 查询"
    
    # Check forbidden keywords
    for keyword in FORBIDDEN_KEYWORDS:
        if keyword in sql_lower:
            return False, f"包含禁止的操作: {keyword}"
    
    # Add LIMIT if not present
    if 'limit' not in sql_lower:
        sql = sql.rstrip(';') + ' LIMIT 1000'
    
    return True, sql


@tool
def execute_sql(sql_json: str) -> str:
    """
    Execute SQL query against database (REQUIRES APPROVAL - sensitive operation).
    
    Args:
        sql_json: JSON string containing sql and datasource fields
        
    Returns:
        JSON string with query results including rows, columns, and execution time.
    """
    settings = get_settings()
    
    # Parse input
    sql_data = json.loads(sql_json)
    sql = sql_data.get("sql", "")
    datasource = sql_data.get("datasource", "mysql")
    
    # Validate
    is_valid, result = validate_sql(sql)
    if not is_valid:
        return json.dumps({"error": result})
    
    sql = result
    
    # Connect to appropriate database
    if datasource == "doris":
        engine = create_engine(settings.doris_url)
    else:
        engine = create_engine(settings.mysql_url)
    
    # Execute
    start_time = time.time()
    with engine.connect() as conn:
        result_proxy = conn.execute(text(sql))
        columns = list(result_proxy.keys())
        rows = [dict(zip(columns, row)) for row in result_proxy.fetchall()]
    
    elapsed_ms = int((time.time() - start_time) * 1000)
    
    return json.dumps({
        "sql": sql,
        "execution_time_ms": elapsed_ms,
        "row_count": len(rows),
        "columns": [{"name": c, "type": "string"} for c in columns],
        "rows": rows,
    }, ensure_ascii=False, default=str)
```

- [ ] 创建 `src/tools/__init__.py`
```python
"""NL2SQL Tools for Deep Agents."""
from src.tools.intent_parser import parse_intent
from src.tools.schema_retriever import retrieve_schema
from src.tools.sql_generator import generate_sql
from src.tools.sql_executor import execute_sql

__all__ = ["parse_intent", "retrieve_schema", "generate_sql", "execute_sql"]
```

---

## 阶段三：Deep Agent 配置与 API

### Task 5: Deep Agent 创建

**Files:**
- Create: `src/agent.py`

- [ ] 创建 `src/agent.py`
```python
"""Deep Agent configuration for NL2SQL."""
from deepagents import create_deep_agent
from langgraph.checkpoint.memory import MemorySaver

from src.config import get_settings
from src.tools import parse_intent, retrieve_schema, generate_sql, execute_sql


def create_nl2sql_agent():
    """
    Create Deep Agent for NL2SQL with:
    - Custom tools for intent parsing, schema retrieval, SQL generation/execution
    - HITL approval for SQL execution (sensitive operation)
    - TodoList middleware for automatic task planning
    """
    settings = get_settings()
    
    agent = create_deep_agent(
        name="gouchen-nl2sql",
        model=settings.llm_model,  # Deep Agents handles the API configuration
        tools=[parse_intent, retrieve_schema, generate_sql, execute_sql],
        system_prompt="""你是钩沉 (Gouchen) 智能数据查询助手。

你的任务是将用户的自然语言查询转换为 SQL 并执行。

工作流程：
1. 使用 parse_intent 解析用户查询意图
2. 使用 retrieve_schema 检索相关数据表
3. 使用 generate_sql 生成 SQL 查询
4. 使用 execute_sql 执行查询（此操作需要人工审批）

安全规则：
- 只查询用户有权限的数据
- execute_sql 是敏感操作，系统会要求人工确认
- 如果查询涉及敏感字段，提醒用户

返回格式：
- SQL 语句
- 查询结果摘要
- 数据解释""",
        # HITL: Require approval for SQL execution
        interrupt_on={"execute_sql": True},
        # Persistence for conversation state
        checkpointer=MemorySaver(),
    )
    
    return agent


# Global agent instance
_nl2sql_agent = None

def get_nl2sql_agent():
    """Get or create NL2SQL agent."""
    global _nl2sql_agent
    if _nl2sql_agent is None:
        _nl2sql_agent = create_nl2sql_agent()
    return _nl2sql_agent
```

---

### Task 6: FastAPI 接口

**Files:**
- Create: `src/api/routes/query.py`
- Create: `src/api/routes/health.py`
- Create: `src/main.py`

- [ ] 创建 `src/api/routes/query.py`
```python
"""Query API endpoints."""
from fastapi import APIRouter, HTTPException
from pydantic import BaseModel
from typing import Optional

from src.agent import get_nl2sql_agent

router = APIRouter()


class QueryRequest(BaseModel):
    query: str
    thread_id: Optional[str] = "default"


class QueryResponse(BaseModel):
    success: bool
    result: Optional[dict] = None
    error: Optional[str] = None
    pending_approval: bool = False


@router.post("/query", response_model=QueryResponse)
async def query(request: QueryRequest):
    """
    Execute natural language query.
    
    If SQL execution requires approval, returns pending_approval=True.
    Use /approve endpoint to approve/reject pending operations.
    """
    try:
        agent = get_nl2sql_agent()
        
        config = {"configurable": {"thread_id": request.thread_id}}
        
        result = agent.invoke({
            "messages": [{"role": "user", "content": request.query}]
        }, config=config)
        
        # Check if there's an interrupt pending (HITL)
        state = agent.get_state(config)
        if state.next and "__interrupt__" in str(state.next):
            return QueryResponse(
                success=True,
                pending_approval=True,
                result={"message": "SQL execution pending approval", "state": state}
            )
        
        # Extract final response
        messages = result.get("messages", [])
        if messages:
            final_message = messages[-1].content
        else:
            final_message = "No response"
        
        return QueryResponse(
            success=True,
            result={"response": final_message}
        )
        
    except Exception as e:
        return QueryResponse(success=False, error=str(e))


@router.post("/approve")
async def approve_action(thread_id: str, decision: str = "approve", feedback: str = ""):
    """
    Approve or reject pending SQL execution.
    
    Args:
        thread_id: The conversation thread ID
        decision: "approve", "reject", or "edit"
        feedback: Optional feedback message
    """
    from langgraph.types import Command
    
    agent = get_nl2sql_agent()
    config = {"configurable": {"thread_id": thread_id}}
    
    if decision == "approve":
        cmd = Command(resume={"decisions": [{"type": "approve"}]})
    elif decision == "reject":
        cmd = Command(resume={"decisions": [{"type": "reject", "message": feedback}]})
    else:
        return {"error": "Invalid decision"}
    
    result = agent.invoke(cmd, config=config)
    
    return {
        "success": True,
        "result": result.get("messages", [])[-1].content if result.get("messages") else ""
    }
```

- [ ] 创建 `src/api/routes/health.py`
```python
"""Health check endpoint."""
from fastapi import APIRouter

router = APIRouter()


@router.get("/health")
async def health_check():
    return {"status": "healthy", "service": "gouchen-nl2sql", "version": "0.1.0"}
```

- [ ] 创建 `src/main.py`
```python
"""FastAPI application entry point."""
from fastapi import FastAPI
from contextlib import asynccontextmanager

from src.api.routes import query, health
from src.services.schema_store import get_schema_store, load_tables_from_json
from pathlib import Path


@asynccontextmanager
async def lifespan(app: FastAPI):
    """Startup and shutdown events."""
    # Startup: Initialize schema store
    print("Initializing schema store...")
    schema_path = Path("data/schema/ecommerce_schema.json")
    if schema_path.exists():
        tables = load_tables_from_json(schema_path)
        store = get_schema_store()
        store.index_tables(tables)
        print(f"Indexed {len(tables)} tables")
    yield
    # Shutdown
    print("Shutting down...")


app = FastAPI(
    title="钩沉 NL2SQL",
    description="自然语言数据查询助手 - Deep Agents 版",
    version="0.1.0",
    lifespan=lifespan,
)

app.include_router(query.router, prefix="/api/v1")
app.include_router(health.router, prefix="/api/v1")


if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

---

## 阶段四：Docker 部署

### Task 7: Docker 配置

- [ ] 创建 `Dockerfile`
```dockerfile
FROM python:3.11-slim

WORKDIR /app

# Install dependencies
RUN apt-get update && apt-get install -y gcc && rm -rf /var/lib/apt/lists/*

COPY pyproject.toml .
RUN pip install --no-cache-dir -e "."

# Copy source
COPY src/ ./src/
COPY data/ ./data/

EXPOSE 8000

CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

- [ ] 创建 `docker-compose.yml` (方案A - 使用外部 MySQL/Doris)
```yaml
version: '3.8'

services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      - LLM_API_KEY=${LLM_API_KEY}
      - LLM_BASE_URL=${LLM_BASE_URL}
      - LLM_MODEL=${LLM_MODEL}
      - MYSQL_HOST=${MYSQL_HOST}
      - MYSQL_PORT=${MYSQL_PORT}
      - MYSQL_USER=${MYSQL_USER}
      - MYSQL_PASSWORD=${MYSQL_PASSWORD}
      - MYSQL_DATABASE=${MYSQL_DATABASE}
      - DORIS_HOST=${DORIS_HOST}
      - DORIS_PORT=${DORIS_PORT}
      - DORIS_USER=${DORIS_USER}
      - DORIS_PASSWORD=${DORIS_PASSWORD}
      - DORIS_DATABASE=${DORIS_DATABASE}
      - CHROMA_HOST=chroma
      - CHROMA_PORT=8000
    depends_on:
      - chroma
    extra_hosts:
      - "host.docker.internal:host-gateway"

  chroma:
    image: chromadb/chroma:latest
    ports:
      - "8001:8000"
    volumes:
      - chroma_data:/chroma/chroma

volumes:
  chroma_data:
```

---

## 阶段五：测试验证

### Task 8: 基础测试

**Files:**
- Create: `tests/test_tools.py`

- [ ] 创建 `tests/test_tools.py`
```python
"""Basic tests for NL2SQL tools."""
import pytest
import json
from src.tools.intent_parser import parse_intent
from src.tools.sql_validator import validate_sql


def test_validate_sql_safe():
    """Test SQL validation with safe query."""
    sql = "SELECT * FROM orders LIMIT 10"
    is_valid, result = validate_sql(sql)
    assert is_valid is True
    assert "LIMIT" in result


def test_validate_sql_forbidden():
    """Test SQL validation blocks forbidden operations."""
    sql = "DELETE FROM orders"
    is_valid, result = validate_sql(sql)
    assert is_valid is False
    assert "禁止" in result


def test_parse_intent_basic():
    """Test intent parsing."""
    result = parse_intent.invoke({"query": "上个月销售额"})
    intent = json.loads(result)
    assert "metrics" in intent
```

---

## 执行顺序

```
阶段一: 基础设施
├── Task 1: 项目初始化
├── Task 2: 配置与模型
└── Task 3: Schema 与 RAG 索引

阶段二: 核心工具
└── Task 4: Deep Agents 工具链

阶段三: Agent 与 API
├── Task 5: Deep Agent 配置
└── Task 6: FastAPI 接口

阶段四: 部署
└── Task 7: Docker 配置

阶段五: 测试
└── Task 8: 基础测试
```

---

## 验证清单

- [ ] `python scripts/index_schema.py` 成功索引 6 张表
- [ ] `uvicorn src.main:app --reload` 启动无错误
- [ ] `curl http://localhost:8000/api/v1/health` 返回 healthy
- [ ] 查询接口触发 HITL 中断（SQL 执行前暂停）
- [ ] `/approve` 接口可恢复执行
- [ ] `docker-compose up --build` 成功启动

---

## 关键改进点（vs 原 LangChain Agent 方案）

| 特性 | Deep Agents 方案 | 原 LangChain 方案 |
|------|------------------|-------------------|
| 自动规划 | ✅ `write_todos` 内置 | ❌ 手动编排 |
| HITL 审批 | ✅ `interrupt_on` 配置 | ❌ 手动实现 |
| 子代理 | ✅ `task` 工具可用 | ❌ 需额外开发 |
| 状态持久化 | ✅ `MemorySaver` + thread_id | ❌ 手动管理 |
| 文件操作 | ✅ `read/write_file` 内置 | ❌ 需额外实现 |
