# 多Agent快速上手指南

> 5分钟掌握Claude Code多Agent协作核心用法

---

## 最简单的多Agent示例

### 场景：同时调研两个技术方案

```javascript
// 方式1：并行调研（推荐）
Agent({
  description: "调研React状态管理",
  prompt: "调研React状态管理方案，对比Zustand、Jotai、Redux Toolkit，输出到 ./refs/react-state.md"
});

Agent({
  description: "调研Vue状态管理",  
  prompt: "调研Vue状态管理方案，对比Pinia、Vuex、Redux，输出到 ./refs/vue-state.md"
});
```

### 场景：串行执行（后一步依赖前一步）

```javascript
// 第一步：让Agent A做调研
const resultA = await Agent({
  prompt: "调研前端框架选型，输出到 ./research/framework.md"
});

// 第二步：Agent B读取结果继续工作
Agent({
  prompt: `根据 ./research/framework.md 的调研结果，选择最优方案并实现基础项目结构。`
});
```

---

## 核心API速查

### Agent工具参数

| 参数 | 必填 | 说明 |
|------|------|------|
| `description` | 是 | 简短描述，用于标识这个Agent任务 |
| `prompt` | 是 | 完整的任务指令 |
| `subagent_type` | 否 | Agent类型：Explore/Plan/general-purpose |
| `model` | 否 | sonnet/opus/haiku |
| `run_in_background` | 否 | true=后台并行执行 |
| `isolation` | 否 | "worktree"=隔离工作目录 |

### SendMessage（继续已存在的Agent）

```javascript
// 继续之前的Agent工作
SendMessage({
  to: "agent-id-from-result",
  prompt: "继续完成剩余的单元测试..."
});
```

---

## 三步创建完整工作流

### Step 1: 任务拆分

```
原始任务：开发一个博客系统

拆分为：
1. [并行] 调研技术栈
2. [串行] 设计数据库Schema  
3. [并行] 实现后端API + 前端组件
4. [串行] 集成测试
5. [并行] 部署配置 + 文档
```

### Step 2: 创建任务追踪

```
TaskCreate({
  subject: "博客系统技术栈调研",
  description: "对比Node.js/Python/Go后端框架，React/Vue前端框架，PostgreSQL/MongoDB数据库"
});

TaskCreate({
  subject: "设计数据库Schema",
  description: "设计用户、文章、评论表结构，定义索引和外键关系"
});
```

### Step 3: 执行与汇总

```
Agent A ──→ 输出到 schema.md
Agent B ──→ 输出到 api-design.md  
      ↓
主会话读取两个文件，汇总决策后继续
```

---

## run_in_background 使用场景

### 适用场景 ✅
- 多个独立任务可以同时进行
- 任务耗时长，不需要立即结果
- 并行构建多个模块

### 不适用场景 ❌
- 任务之间有依赖关系
- 需要立即看到中间结果
- 上下文窗口有限的任务

---

## 常见命令模板

### 并行调研模式
```
Agent(description="调研A", prompt="任务A...")
Agent(description="调研B", prompt="任务B...") 
Agent(description="调研C", prompt="任务C...")
```

### 调研→决策→执行模式
```
1. 并行Agent做调研（背景模式）
2. 主会话汇总调研结果
3. 新Agent基于决策执行
```

### 串行流水线模式
```
Agent(任务1) → Agent(任务2) → Agent(任务3)
  每次把上一步的输出文件路径传给下一步
```

---

## 下一步

- [01-agent-types-deep-dive.md](01-agent-types-deep-dive.md) - 深入理解Agent类型
- [02-parallel-patterns.md](02-parallel-patterns.md) - 并行执行完整示例
- [05-real-world-examples.md](05-real-world-examples.md) - 真实项目案例