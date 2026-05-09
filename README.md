# Claude Code 多Agent协作开发指南

> 深入探索 Claude Code 中的多Agent并行与协作模式，提升复杂任务的处理效率

---

## 目录

- [核心概念](#核心概念)
- [Agent类型与选用策略](#agent类型与选用策略)
- [并行 vs 串行策略](#并行-vs-串行策略)
- [通信机制与结果汇总](#通信机制与结果汇总)
- [实战技巧](#实战技巧)
- [参考资源](#参考资源)
- [最佳实践清单](#最佳实践清单)
- [常见陷阱与规避](#常见陷阱与规避)

---

## 核心概念

### 什么是多Agent协作？

多Agent协作指通过多个专门的子Agent并行或串行工作，共同完成一个复杂任务。每个Agent专注于特定领域，利用专业分工的优势。

```
┌─────────────────────────────────────────────────┐
│                  主会话 (Main)                    │
│  拆分任务 → 派发给多个子Agent → 收集结果 → 汇总输出  │
└─────────────────────────────────────────────────┘
         │              │              │
    ┌────▼────┐     ┌────▼────┐     ┌────▼────┐
    │ Agent A │     │ Agent B │     │ Agent C │
    │ 前端专家 │     │ 后端专家 │     │ 测试专家 │
    └─────────┘     └─────────┘     └─────────┘
```

### 适用场景

| 场景 | 说明 |
|------|------|
| **多模块开发** | 前端、后端、数据库需同时构建 |
| **并行研究** | 需要从多个角度同时调研同一问题 |
| **大型重构** | 分解为多个独立的子任务并行处理 |
| **代码审查** | 不同维度（安全、性能、可维护性）并行审查 |

---

## Agent类型与选用策略

Claude Code 提供以下专用Agent类型：

### Agent 类型一览

| Agent | 用途 | 工具权限 |
|-------|------|----------|
| `Explore` | 代码库探索、理解架构 | 只读（Glob/Grep/Read/WebFetch/WebSearch） |
| `Plan` | 软件架构设计与实现规划 | 除Agent/Edit/Write外的所有工具 |
| `general-purpose` | 通用任务（默认） | 所有工具 |
| `code-reviewer` | 代码审查 | 只读工具 |

### 选用原则

```python
# 决策树：如何选择Agent类型

if 任务类型 == "理解代码库/探索":
    → 选择 Explore agent
elif 任务类型 == "设计架构/制定计划":
    → 选择 Plan agent
elif 任务类型 == "代码审查/安全审计":
    → 选择 code-reviewer agent
elif 任务类型 == "实现功能/修复Bug/复杂多步骤任务":
    → 选择 general-purpose agent
else:
    → 使用 general-purpose
```

### 模型选择

- `sonnet`: 快速、适合简单到中等复杂度任务
- `opus`: 最强能力，适合复杂推理和长上下文任务
- `haiku`: 最快，适合简单重复性任务

---

## 并行 vs 串行策略

### 并行执行（推荐用于独立任务）

```json
// 使用场景：多个任务彼此独立，可同时进行
// 例如：同时调研三个不同的技术方案

{
  "任务A": "调研React状态管理方案",
  "任务B": "调研Node.js框架选型",
  "任务C": "调研数据库选型（PostgreSQL vs MongoDB）"
}
```

**优势**：
- 总耗时 = 最慢任务的耗时（而非累加）
- 充分利用并发能力
- 适合独立调研、并行开发

### 串行执行（依赖关系存在时必须使用）

```
任务A (产出中间结果) ──→ 任务B (依赖A的输出) ──→ 任务C (依赖B的输出)
```

**必须串行的场景**：
- 下一个任务需要上一个任务的输出作为输入
- 需要先理解整体架构才能进行局部开发
- 有严格的依赖链：数据库Schema → 后端API → 前端组件

### 混合策略（最常用）

```
第一轮并行：独立调研阶段
  ┌──────────┐  ┌──────────┐  ┌──────────┐
  │ Agent A  │  │ Agent B  │  │ Agent C  │
  │ 调研方案  │  │ 调研方案  │  │ 调研方案  │
  └────┬─────┘  └────┬─────┘  └────┬─────┘
       │              │              │
       └──────────────┼──────────────┘
                     ▼
              汇总决策阶段
                     │
                     ▼
第二轮并行：按决策执行
  ┌──────────┐  ┌──────────┐
  │ 实现模块A │  │ 实现模块B │
  └──────────┘  └──────────┘
```

---

## 通信机制与结果汇总

### 方法1：通过文件传递结果（推荐）

```javascript
// 主Agent的prompts中包含结果文件路径
const agentPrompts = [
  `调研React方案，结果输出到 ./research/react.md`,
  `调研Vue方案，结果输出到 ./research/vue.md`,
  `调研Angular方案，结果输出到 ./research/angular.md`
];

// 汇总Agent读取所有结果
const summaryPrompt = `
请阅读 ./research/ 目录下的所有调研报告，
对比三个框架的优缺点，给出最终推荐。
`;
```

### 方法2：工具调用结果直接传递

```
当子Agent完成后，其工具调用的结果会返回给主会话
→ 在主会话中用文字传递给下一个Agent
→ 或用Agent工具的run_in_background=true + 后续SendMessage
```

### 方法3：状态共享（通过memory系统）

利用Claude Code的记忆系统持久化关键信息：

```markdown
---
name: multi-agent-architecture-decision
description: 多Agent架构决策记录
type: project
---

**决策点**：前端框架选型
**选项**：React vs Vue
**结论**：采用 React + TypeScript
**为什么**：生态系统成熟，团队熟悉度更高
**日期**：2026-05-09
```

---

## 实战技巧

### 技巧1：精准的任务拆分

**好任务拆分**：
```
❌ 模糊："帮我开发一个网站"
✓ 清晰："创建用户认证API（POST /auth/register, POST /auth/login）"
✓ 清晰："设计用户表结构，包含字段：id, email, password_hash, created_at"
```

**拆分粒度原则**：
- 每个子任务应该在 5-15 分钟内完成
- 任务有明确的可交付成果
- 避免跨领域混合（如：不要把"前端+后端+部署"放在一个任务）

### 技巧2：充分利用run_in_background

```javascript
// 同时启动多个独立Agent（并行）
const agent1 = Agent({
  description: "开发用户认证模块",
  prompt: "实现用户注册、登录、登出功能...",
  run_in_background: true
});

const agent2 = Agent({
  description: "开发文章管理模块",
  prompt: "实现文章的CRUD API...",
  run_in_background: true
});

// 主会话继续其他工作
// 两个Agent会在后台并发运行
```

### 技巧3：巧用模型降级节省成本

```javascript
// 调研阶段用Haiku（快且便宜）
const researchAgent = Agent({
  model: "haiku",
  prompt: "调研三种缓存方案并列出优缺点..."
});

// 实施阶段用Sonnet或Opus（能力强）
const implAgent = Agent({
  model: "sonnet",
  prompt: "根据调研结果，实现Redis缓存方案..."
});
```

### 技巧4：使用Task工具跟踪复杂工作流

```
┌─────────────────────────────────────────┐
│           TaskList 任务追踪              │
├─────────────────────────────────────────┤
│ ID  │ 任务                    │ 状态    │
│ 1   │ 设计数据库Schema        │ ✅完成  │
│ 2   │ 实现用户认证API         │ 🔄进行中 │
│ 3   │ 编写单元测试            │ ⏳待开始 │
│ 4   │ 部署到Staging环境       │ 🔒阻塞   │
└─────────────────────────────────────────┘

# 使用 TaskCreate 创建任务
# 使用 TaskUpdate 更新状态
# 使用 TaskGet 查看详情
```

### 技巧5：结果验证与交叉检查

```javascript
// Agent A 实现了功能
// Agent B（独立的测试Agent）验证

const testAgent = Agent({
  prompt: `
  审查 Agent A 实现的用户认证功能：
  1. 安全性：密码是否正确哈希？是否有SQL注入风险？
  2. 边界情况：空密码、空邮箱、重复注册如何处理？
  3. 错误处理：网络错误、超时是否有合理提示？
  `
});
```

### 技巧6：控制上下文长度

当多Agent协作产生大量上下文时：

```javascript
// 定期"压缩"上下文
// 让新Agent只读取关键文件，而非全部历史

const focusedAgent = Agent({
  prompt: `
  基于以下架构决策，继续开发：
  - 技术栈：React + FastAPI + PostgreSQL
  - API规范：REST，JWT认证
  - 代码位置：./src/

  请阅读 ./src/auth/routes.py 后继续实现。
  `
});
```

---

## 对话示例：用户如何调用多Agent

> 真实场景展示：用户通过对话触发多Agent协作的完整示例

| 示例 | 用户请求类型 | Agent协作模式 | 适用场景 |
|------|-------------|--------------|---------|
| [示例1](./references/07-dialogue-examples.md#示例1并行调研) | 调研型 | 并行调研 → 汇总 | 技术选型、多方案对比 |
| [示例2](./references/07-dialogue-examples.md#示例2串行流水线) | 实现型 | 串行流水线 | 有严格依赖链的开发任务 |
| [示例3](./references/07-dialogue-examples.md#示例3混合模式) | 规划型 | 混合模式（调研→决策→执行） | 复杂项目从0到1 |
| [示例4](./references/07-dialogue-examples.md#示例4安全审计) | 审查型 | 并行多维度 → 汇总 | 安全审计、代码审查 |
| [示例5](./references/07-dialogue-examples.md#示例5用户调用agent工具) | 指令型 | 用户指定并行 | 开发者精准控制执行 |

**详细对话内容见**：[references/07-dialogue-examples.md](./references/07-dialogue-examples.md)

---

## 参考资源

> 详细文档和示例请查看 `/references` 目录

| 文件 | 说明 |
|------|------|
| [00-quickstart.md](./references/00-quickstart.md) | 5分钟快速上手多Agent |
| [01-agent-types-deep-dive.md](./references/01-agent-types-deep-dive.md) | Agent类型深度解析 |
| [02-parallel-patterns.md](./references/02-parallel-patterns.md) | 并行执行模式与示例 |
| [03-serial-patterns.md](./references/03-serial-patterns.md) | 串行依赖模式与示例 |
| [04-communication-patterns.md](./references/04-communication-patterns.md) | Agent间通信模式 |
| [05-real-world-examples.md](./references/05-real-world-examples.md) | 真实项目案例分析 |
| [06-troubleshooting.md](./references/06-troubleshooting.md) | 常见问题与解决方案 |
| [07-dialogue-examples.md](./references/07-dialogue-examples.md) | 用户与Agent对话示例 |

---

## 最佳实践清单

### 启动前
- [ ] 明确任务是否可并行
- [ ] 定义清晰的中间产物（文件路径）
- [ ] 选择合适的Agent类型和模型

### 执行中
- [ ] 使用Task工具跟踪进度
- [ ] 定期汇总防止上下文膨胀
- [ ] 保留关键决策到memory

### 完成后
- [ ] 验证各模块集成是否正常
- [ ] 清理临时文件和中间产物
- [ ] 更新项目文档记录架构决策

---

## 常见陷阱与规避

| 陷阱 | 规避方法 |
|------|----------|
| 过度并行（超过3-4个） | 限制并行数量，分批次进行 |
| 任务边界模糊 | 每个任务有明确的输入输出 |
| 上下文污染 | 使用文件传递而非纯文本传递 |
| 忽略依赖关系 | 先画依赖图，确定串行/并行 |
| 子Agent"幻觉" | 要求每个结论有文件引用 |

---

## 进阶主题

- **Agent池管理**：动态分配Agent处理不同优先级任务
- **状态机工作流**：用状态机编排复杂的多Agent流程
- **反馈循环**：实现Agent间的相互审查与修正
- **资源预算**：控制Token使用，优化成本

---

*本文档由 Claude Code 多Agent协作生成，最后更新于 2026-05-09*