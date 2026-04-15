---
name: gouchen-frontend
description: |
  当用户要求修改 gouchen-frontend 前端代码时触发。
  关键词包括：前端 bug、React 组件、修改 UI、添加页面、
  useQuery、ChatPage、Sidebar、图表、ClarificationForm、ApprovalPanel、
  样式、Tailwind、localStorage、会话管理、消息编辑、流式输出、Vitest 测试。
---

# Gouchen Frontend Skill

## 目标

在涉及 gouchen-frontend 前端开发时，帮助 Claude 快速建立对状态管理、页面结构和组件职责的上下文理解，减少在新会话中重复探索代码的时间。

## 触发时机

当用户请求涉及以下任何内容时，**必须**先执行此 skill：
- 修改 React 组件或页面
- 修改聊天状态、消息交互、会话管理逻辑
- 修改 HITL 中断的 UI（澄清表单、审批面板）
- 修改图表展示、数据表格、SQL 面板
- 修改样式、主题、响应式布局
- 添加前端测试或修复前端 bug
- 添加流式输出、Markdown 渲染、代码高亮等体验优化

## 预读文件（必读）

开始任何前端代码修改前，按顺序读取以下文件：

1. **`src/hooks/useQuery.ts`** — 核心状态管理 Hook，维护 `messages`、`state`、`pendingInfo`、`clarificationInfo`，以及 `submit/clarify/approve/editAndResubmit/restore` 等关键方法。

2. **`src/pages/ChatPage.tsx`** — 主页面，整合 Sidebar、消息列表、输入框、HITL 状态渲染，以及 `localStorage` 持久化逻辑。

3. **目标文件本身** — 用户明确要求修改的文件。

## 组件清单速查

| 组件 | 路径 | 职责 |
|------|------|------|
| Sidebar | `src/components/Sidebar.tsx` | 会话列表，支持置顶/重命名/删除 |
| ChatMessage | `src/components/ChatMessage.tsx` | 消息渲染，用户消息支持复制/编辑 |
| ClarificationForm | `src/components/ClarificationForm.tsx` | 歧义澄清表单 |
| ApprovalPanel | `src/components/ApprovalPanel.tsx` | SQL 审核面板 |
| AutoChart | `src/components/AutoChart.tsx` | 自动推断并渲染 Recharts 图表 |
| DataTable | `src/components/DataTable.tsx` | 数据表格展示 |
| SqlPanel | `src/components/SqlPanel.tsx` | SQL 代码展示 |

## 关键状态流转

```
idle -> submitting -> completed
              -> clarifying -> submitting -> ...
              -> pending_approval -> submitting -> ...
              -> error
```

## 工作流程

1. **读取预读文件**（`useQuery.ts`、`ChatPage.tsx`）
2. **理解变更影响**：
   - 修改 `useQuery.ts` → 是否影响 `ChatPage.tsx` 的调用方式？
   - 添加新状态 → 是否需要同步 `localStorage` 持久化？
   - 修改组件 → 是否影响 `ChatPage.tsx` 中的渲染条件？
3. **按需扩展阅读**：查看相关组件和类型定义
4. **执行修改**

## 技术约束

- 使用 **Tailwind CSS 3**，暗色主题（背景 `#1a1a1a`，卡片 `#2a2a2a`，边框 `#3a3a3a`）
- API Base URL: `http://localhost:8000/api/v1/*`
- 状态持久化键名：`gouchen_sessions`（会话列表）、`gouchen_msgs_{threadId}`（单会话完整快照）
- 测试框架：**Vitest + React Testing Library + jsdom**

## 禁止行为

- 禁止引入未经用户同意的重型 UI 库（如 shadcn/ui 全套、MUI）
- 禁止在未理解 `useQuery` 状态流转的情况下修改 HITL 相关逻辑
