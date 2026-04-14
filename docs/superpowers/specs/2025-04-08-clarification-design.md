# 多轮对话澄清功能设计文档

**日期**: 2025-04-08  
**版本**: v1.0  
**状态**: ✅ 已实现

---

## 1. 背景

在 NL2SQL 系统中，用户查询往往存在歧义：
- "最近的销售情况" → 不知道"最近"是7天还是30天，"销售"是指销售额还是订单数
- "和上个月比怎么样" → 不知道要对比什么指标
- "北京的数据" → 不确定"北京"是地区维度还是发货地

**目标**: 实现多轮对话澄清机制，当检测到歧义时暂停执行，向用户询问 clarifying questions，然后根据用户回答继续执行。

---

## 2. 架构设计

### 2.1 工作流图

```
START → intent → [需要澄清?] → clarification(HITL中断) → schema → generate_sql → review → execute → summarizer → formatter → END
                ↓否
                └→ schema → ...
```

### 2.2 关键设计决策

| 决策 | 说明 |
|------|------|
| **歧义检测时机** | Intent 节点完成后进行，基于解析结果的完整性和置信度 |
| **澄清节点位置** | Intent 之后、Schema 之前，避免检索不相关表结构 |
| **会话状态保持** | 使用 LangGraph checkpoint 机制自动保存状态 |
| **澄清历史记录** | 保存每轮澄清的问题和回答，用于后续意图完善 |
| **最大轮数限制** | 最多 3 轮澄清，避免无限循环 |

---

## 3. 歧义检测规则

### 3.1 检测类型

| 类型 | 触发条件 | 示例 |
|------|----------|------|
| `missing_metric` | 查询无指标关键词 | "最近的情况" |
| `ambiguous_time` | 包含"最近"、"近期"等模糊时间词 | "最近销售额" |
| `missing_dimension` | 包含"按"但未明确维度 | "销售额按" |
| `ambiguous_metric` | 涉及多个指标关键词 | "销售额和订单数对比" |

### 3.2 检测逻辑

```python
def detect_ambiguities(query, intent, history):
    ambiguities = []
    
    # 1. 指标缺失 - 如果未澄清过
    if not _is_field_clarified("metric", history):
        if not has_metrics or is_vague_query:
            ambiguities.append({...})
    
    # 2. 时间歧义 - 如果未澄清过
    if not _is_field_clarified("time", history):
        if has_fuzzy_time_words:
            ambiguities.append({...})
    
    # 3. 维度歧义
    if not _is_field_clarified("dimension", history):
        if "按" in query and not dimensions:
            ambiguities.append({...})
    
    return ambiguities
```

### 3.3 避免重复询问

使用 `_is_field_clarified()` 检查字段是否已在历史澄清中解决：

```python
def _is_field_clarified(field: str, history: List[Dict]) -> bool:
    for round_info in history:
        if round_info.get("field") == field:
            return True
    return False
```

---

## 4. 状态扩展

### 4.1 新增 State 字段

```python
class ClarificationRound(TypedDict):
    question: str          # 系统问题
    answer: str           # 用户回答
    field: str            # 澄清字段类型

class NL2SQLState(TypedDict):
    # ... 原有字段 ...
    
    # 澄清相关
    clarification_needed: bool
    clarification_questions: List[Dict[str, Any]]
    clarification_responses: List[Dict[str, Any]]
    clarification_history: List[ClarificationRound]
    max_clarification_rounds: int
    current_clarification_round: int
```

---

## 5. Clarification 节点实现

### 5.1 核心逻辑

```python
def clarification_node(state: NL2SQLState) -> Dict[str, Any]:
    query = state.get("query", "")
    intent = state.get("intent", {})
    history = state.get("clarification_history", [])
    current_round = state.get("current_clarification_round", 0)
    max_rounds = state.get("max_clarification_rounds", 3)
    
    # 检测歧义
    ambiguities = detect_ambiguities(query, intent, history)
    
    # 无歧义或达到最大轮数，直接返回
    if not ambiguities or current_round >= max_rounds:
        updated_intent = update_intent_with_clarifications(intent, history)
        return {"clarification_needed": False, "intent": updated_intent}
    
    # 构建问题列表（每轮最多2个）
    questions = []
    for amb in ambiguities[:2]:
        questions.append({...})
    
    # 使用 interrupt 暂停执行
    user_response = interrupt({
        "action": "clarification",
        "query": query,
        "questions": questions,
        "round": current_round + 1,
        "max_rounds": max_rounds,
    })
    
    # 更新澄清历史
    updated_history = history + new_rounds
    updated_intent = update_intent_with_clarifications(intent, updated_history)
    
    # 检查是否还需继续澄清
    remaining = detect_ambiguities(query, updated_intent, updated_history)
    still_needs = bool(remaining) and (current_round + 1) < max_rounds
    
    return {
        "clarification_needed": still_needs,
        "clarification_history": updated_history,
        "current_clarification_round": current_round + 1,
        "intent": updated_intent,
    }
```

### 5.2 多轮循环

使用条件路由实现多轮澄清：

```python
def route_after_clarification(state: NL2SQLState) -> Literal["clarification", "schema"]:
    if state.get("clarification_needed") and state.get("current_clarification_round", 0) < 3:
        return "clarification"
    return "schema"

# 在 builder 中
workflow.add_conditional_edges("clarification", route_after_clarification)
```

---

## 6. API 接口

### 6.1 发起查询

```http
POST /api/v1/query
Content-Type: application/json

{
  "query": "最近的情况",
  "thread_id": "test_001",
  "user_role": "admin"
}
```

**响应（需要澄清）**:
```json
{
  "status": "needs_clarification",
  "thread_id": "test_001",
  "clarification_info": {
    "round": 1,
    "max_rounds": 3,
    "questions": [
      {
        "type": "missing_metric",
        "field": "metric",
        "question": "您想查询什么指标？",
        "options": ["销售额", "订单数", "用户数", "利润", "客单价"],
        "context": "需要明确主要分析指标"
      },
      {
        "type": "ambiguous_time",
        "field": "time",
        "question": "请明确具体的时间范围",
        "options": ["近7天", "近30天", "本月", "上月", "本季度"],
        "context": "查询包含模糊时间词"
      }
    ],
    "message": "查询存在歧义，需要澄清"
  }
}
```

### 6.2 回复澄清

```http
POST /api/v1/clarify
Content-Type: application/json

{
  "thread_id": "test_001",
  "answers": [
    {"field": "metric", "answer": "销售额"},
    {"field": "time", "answer": "近7天"}
  ]
}
```

**响应（完成或需继续澄清）**:
```json
{
  "status": "completed",
  "thread_id": "test_001",
  "result": {...},
  "clarification_history": [
    {"question": "您想查询什么指标？", "answer": "销售额", "field": "metric"},
    {"question": "请明确具体的时间范围", "answer": "近7天", "field": "time"}
  ]
}
```

### 6.3 查询状态

```http
GET /api/v1/status/test_001
```

**响应**:
```json
{
  "thread_id": "test_001",
  "status": "needs_clarification",
  "current_state": {
    "query": "最近的情况",
    "clarification_history": [...]
  },
  "next_node": "clarification"
}
```

---

## 7. 意图更新

### 7.1 映射规则

根据用户回答更新对应的 intent 字段：

```python
def update_intent_with_clarifications(intent, history):
    updated_intent = dict(intent)
    
    for round_info in history:
        field = round_info.get("field")
        answer = round_info.get("answer", "")
        
        if field == "metric":
            metric_mapping = {
                "销售额": ["order_amount", "paid_amount"],
                "订单数": ["order_count"],
                "用户数": ["user_count"],
                "利润": ["profit"],
            }
            if answer in metric_mapping:
                updated_intent["metrics"] = metric_mapping[answer]
        
        elif field == "time":
            time_mapping = {
                "近7天": {"type": "last_7_days", "days": 7},
                "近30天": {"type": "last_30_days", "days": 30},
                "本月": {"type": "this_month", "days": 30},
                "上月": {"type": "last_month", "days": 30},
            }
            if answer in time_mapping:
                updated_intent["time_range"] = time_mapping[answer]
        
        elif field == "dimension":
            dim_mapping = {
                "时间(日/周/月)": ["date"],
                "地区": ["region", "province"],
                "品类": ["category"],
                "渠道": ["channel"],
                "品牌": ["brand"],
            }
            if answer in dim_mapping:
                updated_intent["dimensions"] = dim_mapping[answer]
    
    return updated_intent
```

---

## 8. 测试覆盖

### 8.1 测试文件

`tests/test_clarification.py` - 10 个测试用例：

| 测试 | 说明 |
|------|------|
| `test_detect_missing_metric` | 检测指标缺失歧义 |
| `test_detect_ambiguous_time` | 检测模糊时间词 |
| `test_detect_missing_dimension` | 检测维度缺失 |
| `test_no_ambiguities_for_clear_query` | 清晰查询无歧义 |
| `test_is_field_clarified` | 字段澄清状态检查 |
| `test_update_intent_with_clarifications` | 意图更新逻辑 |
| `test_clarification_node_no_ambiguities` | 无歧义时直接通过 |
| `test_clarification_node_with_ambiguities` | 有歧义时中断 |
| `test_clarification_node_max_rounds` | 最大轮数限制 |
| `test_full_clarification_flow` | 完整流程集成测试 |

### 8.2 运行测试

```bash
cd gouchen
pytest tests/test_clarification.py -v
```

---

## 9. 实现文件清单

| 文件 | 说明 |
|------|------|
| `src/graph/state.py` | 添加 `ClarificationRound` 和澄清字段 |
| `src/graph/nodes/ambiguity_detector.py` | 新建歧义检测模块 |
| `src/graph/nodes/clarification.py` | 新建澄清节点 |
| `src/graph/nodes/__init__.py` | 导出 `clarification_node` |
| `src/graph/builder.py` | 添加条件路由支持多轮循环 |
| `src/api/routes/query.py` | 添加 `/clarify` 端点 |
| `tests/test_clarification.py` | 新建测试文件 |

---

## 10. 使用示例

### 完整交互流程

```powershell
# 1. 发起模糊查询
curl -X POST "http://localhost:8000/api/v1/query" `
  -H "Content-Type: application/json" `
  -d '{"query": "最近的情况", "thread_id": "test_001"}'

# 返回: status="needs_clarification", questions=[...]

# 2. 回复澄清问题（单轮可多答）
curl -X POST "http://localhost:8000/api/v1/clarify" `
  -H "Content-Type: application/json" `
  -d '{
    "thread_id": "test_001",
    "answers": [
      {"field": "metric", "answer": "销售额"},
      {"field": "time", "answer": "近7天"}
    ]
  }'

# 返回: status="completed" 或继续 "needs_clarification"

# 3. 查看状态
curl "http://localhost:8000/api/v1/status/test_001"
```

---

## 11. 后续优化方向

1. **基于 LLM 的歧义检测** - 当前使用规则匹配，可改用 LLM 判断
2. **动态问题生成** - 根据上下文动态生成更自然的澄清问题
3. **澄清建议** - 基于历史数据推荐最可能的意图
4. **语音/自然语言回复** - 支持用户用自然语言回答而非选项
