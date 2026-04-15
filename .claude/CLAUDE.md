# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

> **项目上下文速览**: 开始任何开发工作前，建议先：
> 1. 阅读 `docs/project/project-status.md` 了解当前项目状态、近期变更、已知问题和下一步计划（也可使用 `/project-status` 命令）
> 2. 运行 `git log --oneline -10` 查看最近提交记录，快速掌握代码仓库的动态和当前工作重心

## Repository Structure

This is a **mono-directory** setup with two independent projects at the same level:

- `gouchen/` — FastAPI backend (LangGraph-based NL2SQL system)
- `gouchen-frontend/` — Vite + React + TypeScript SPA

## Development Commands

### Backend (`gouchen/`)

```bash
cd gouchen
# Run server
python -m src.main
# or
uvicorn src.main:app --reload --host 0.0.0.0 --port 8000

# Tests
pytest tests/test_state.py tests/test_schema_store.py tests/test_qdrant_client.py
# Note: tests/deprecated/ has collection errors; skip it.

# Type check / lint
# There is no formal lint script; code uses pydantic v2 and relative imports.
```

### Frontend (`gouchen-frontend/`)

```bash
cd gouchen-frontend
npm run dev      # Vite dev server on http://localhost:5173
npm run build    # tsc + vite build
npm run test     # vitest --run
npm run lint     # eslint
```

## Import Rules (Backend)

All Python files **must** use **relative imports**.

- `from .module import something`
- `from ..module import something`
- `from ...module import something`

**Never** use absolute imports like `from src.xxx import ...`. The only exceptions are third-party libraries, standard library, and scripts in `scripts/` that explicitly manipulate `sys.path`.

Pre-commit sanity check:
```bash
grep -r "from src\." --include="*.py" gouchen/src
```

## Backend Architecture

### LangGraph NL2SQL Pipeline

The core is a `StateGraph` (see `src/graph/builder.py`) with `MemorySaver` as the checkpointer. Pipeline flow:

```
START -> intent -> clarification -> schema -> generate_sql -> review -> execute -> summarizer -> formatter -> END
```

**Key nodes** (`src/graph/nodes/`):
- `intent_node` — Extracts `QueryIntent` from natural language
- `clarification_node` — Detects ambiguity and triggers HITL clarifications (max 3 rounds)
- `schema_node` — Retrieves relevant Doris table schemas from `SchemaStore`
- `sql_generator_node` — Generates Doris SQL via LLM with structured output
- `review_node` — Interrupts for human approval before execution
- `executor_node` — Executes SQL against Doris via SQLAlchemy
- `summarizer_node` / `formatter_node` — Formats results and natural language summary

### HITL Interrupts

Two pause points use LangGraph interrupts + `Command(resume=...)`:

1. **Clarification** (`/api/v1/query` returns `status: "needs_clarification"`)  
   Resume via `POST /api/v1/clarify` with answers.

2. **Approval** (`/api/v1/query` returns `status: "pending_approval"`)  
   Resume via `POST /api/v1/approve` with `decision: "approve" | "reject"` and optional `edited_sql`.

The graph singleton (`get_graph()`) is re-entrant across API calls via `thread_id` in `configurable`.

### Schema Retrieval

`SchemaStore` (`src/services/schema_store.py`) loads Doris table metadata from `data/schema/doris_schema_enhanced.json` at startup. It supports:

- Keyword-based fallback search
- Vector search via `SchemaEmbeddingService` + Qdrant (currently often disabled/offline due to network timeouts)

### Configuration

Environment variables are loaded from `gouchen/.env` by `src/config.py`. Required fields:
- `LLM_API_KEY`
- `DORIS_USER`, `DORIS_DATABASE`

Defaults:
- `LLM_BASE_URL=https://api.moonshot.cn/v1`
- `LLM_MODEL=kimi-k2-turbo-preview`

## Frontend Architecture

### Tech Stack

- Vite 8 + React 19 + TypeScript
- Tailwind CSS 3 (no UI component library like shadcn currently in use)
- React Router v7 for SPA routing
- Recharts for automatic chart inference
- Vitest + React Testing Library + jsdom for tests

### State Management

Chat state is managed by `src/hooks/useQuery.ts`, which wraps the backend API and maintains:
- `messages[]` — chat history (`user` / `assistant` / `system`)
- `state` — `"idle" | "submitting" | "clarifying" | "pending_approval" | "completed" | "error"`
- `pendingInfo` / `clarificationInfo` — HITL interrupt payloads

`ChatPage.tsx` persists the full snapshot (messages + state + pending/clarification info) to `localStorage` per `thread_id`, so switching between historical conversations restores the exact UI state, including pending approvals.

### Sidebar Session Management

`Sidebar.tsx` shows the conversation list. Each session supports:
- **置顶** — Moves item to top
- **重命名** — Inline editing of session title
- **删除** — Removes session + localStorage messages

### User Message Interactions

Hovering over a user message reveals **复制** and **编辑**. Edit mode truncates the conversation from that message onward and re-submits the edited text to get a new AI reply.

### API Base URL

The frontend calls `http://localhost:8000/api/v1/*`. CORS is configured in `gouchen/src/main.py` for origin `http://localhost:5173`.

## Notable Backend Fixes (Context for Debugging)

- `DatasourceType.DORIS` is a `str, Enum`. In the schema store filter, direct string comparison `== "doris"` works correctly, but `str(t.datasource) == "doris"` does not because `str()` returns `"DatasourceType.DORIS"`.
- SQL safety validation in both `sql_generator.py` and `executor.py` uses regex word boundaries (`\b`) to avoid false positives on field names like `create_time`.