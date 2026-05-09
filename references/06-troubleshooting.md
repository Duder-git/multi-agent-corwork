# 常见问题与解决方案

## 问题分类索引

| 问题类型 | 症状 | 解决方案 |
|----------|------|----------|
| [上下文爆炸](#上下文爆炸) | Agent返回内容过长 | 文件传递、分批处理 |
| [任务依赖混乱](#任务依赖混乱) | 任务执行顺序错误 | 使用Task工具建立依赖 |
| [Agent结果丢失](#agent结果丢失) | 忘记保存结果 | 强制输出到文件 |
| [上下文窗口耗尽](#上下文窗口耗尽) | 消息被截断 | 定期压缩上下文 |
| [并行任务失控](#并行任务失控) | 多个Agent产生冲突修改 | 预先定义文件边界 |
| [模型能力不匹配](#模型能力不匹配) | 简单任务用错模型 | 参考Agent类型选择指南 |

---

## 上下文爆炸

### 症状
- Agent返回的内容超长
- 后续Agent收到的是截断的信息
- Token消耗异常高

### 原因
- 在prompt中直接传递大段代码/文档
- 没有限制Agent的输出长度

### 解决方案

```javascript
// ❌ 问题代码：将整个文件内容塞进prompt
Agent({
  prompt: `
    基于以下代码继续开发：
    ${readLargeFile()}  // 可能几MB！
  `
});

// ✅ 正确做法：传递文件路径
Agent({
  prompt: `
    基于 ./src/auth/login.ts 继续开发：
    1. 先阅读该文件理解当前实现
    2. 添加"记住我"功能
    3. 结果输出到 ./src/auth/login.ts
  `
});

// ✅ 另一种做法：传递摘要
Agent({
  prompt: `
    当前模块摘要：
    - 文件位置：./src/user
    - 主要功能：用户CRUD
    - 使用的ORM：Prisma
    - 认证方式：JWT
    
    添加头像上传功能...
  `
});
```

---

## 任务依赖混乱

### 症状
- Agent B开始执行时依赖Agent A的结果，但A还没完成
- 多个Agent修改了同一个文件，产生冲突
- 任务执行顺序不符合预期

### 解决方案

```javascript
// ❌ 问题：不建立依赖就开始并行
Agent({ prompt: "设计Schema" });  // 任务B依赖这个结果
Agent({ prompt: "实现API" });     // 但这个立即开始执行了

// ✅ 正确做法：串行等待后再并行
const schemaResult = await Agent({
  prompt: "设计数据库Schema，输出到 ./design/schema.md"
});

await Promise.all([
  Agent({ prompt: "基于 ./design/schema.md 实现用户API" }),
  Agent({ prompt: "基于 ./design/schema.md 实现订单API" }),
  Agent({ prompt: "基于 ./design/schema.md 实现商品API" })
]);

// ✅ 使用Task工具建立依赖
const designTask = TaskCreate({ subject: "设计Schema" });
const implUser = TaskCreate({ subject: "实现用户API" });
const implOrder = TaskCreate({ subject: "实现订单API" });

TaskUpdate({ taskId: implUser, addBlockedBy: [designTask] });
TaskUpdate({ taskId: implOrder, addBlockedBy: [designTask] });
```

---

## Agent结果丢失

### 症状
- Agent执行完了但结果没保存
- 下一步Agent无法找到需要的信息
- 多次重复相同的调研工作

### 解决方案

```javascript
// ❌ 问题：没有指定输出文件
Agent({
  prompt: "调研前端框架选型"  // 结果在哪？
});

// ✅ 正确做法：明确指定输出文件
Agent({
  prompt: `
    调研前端框架选型：
    1. 分析React、Vue、Svelte的优劣势
    2. 给出推荐
    3. 输出完整报告到 ./research/frontend-framework.md
  `
});

// ✅ 强制格式：要求每个结论有文件引用
Agent({
  prompt: `
    调研结果必须包含文件引用，例如：
    > 结论1：[见 ./analysis/performance.md]
    > 结论2：[见 ./analysis/ecosystem.md]
  `
});
```

---

## 上下文窗口耗尽

### 症状
- 收到"context window"相关错误
- 早期对话内容被遗忘
- 新的Agent无法理解之前的决策

### 原因
- 会话持续时间过长
- 中间产物没有持久化

### 解决方案

```javascript
// 方案1：使用Memory系统保存关键决策
Write({
  content: `---
name: architecture-decision
---

# 架构决策记录

## 2026-05-09
**决策**：采用微服务架构
**理由**：...
**影响**：...
`,
  file_path: "C:/Users/2024/.claude/projects/memory/architecture.md"
});

// 方案2：定期"快照"当前状态
Agent({
  prompt: `
    汇总当前进度到 ./progress/snapshot-2026-05-09.md：
    1. 已完成的工作
    2. 进行中的工作
    3. 下一步计划
    4. 关键决策记录
    
    这个快照将在下一个会话中作为参考。
  `
});

// 方案3：新Agent只读取关键文件
Agent({
  prompt: `
    读取以下关键文件理解上下文：
    - ./progress/snapshot-2026-05-09.md
    - ./design/architecture.md
    - ./decision/tech-stack.md
    
    然后继续开发...
  `
});
```

---

## 并行任务失控

### 症状
- 多个Agent同时修改同一个文件
- 代码风格不一致
- 功能实现重复或冲突

### 解决方案

```javascript
// 方案1：预先划分文件边界
// 在启动并行Agent前，明确每个Agent负责的文件范围

const agentAssignments = [
  { agent: "A", files: ["./src/user/*"], description: "用户模块" },
  { agent: "B", files: ["./src/order/*"], description: "订单模块" },
  { agent: "C", files: ["./src/product/*"], description: "商品模块" }
];

// 在每个Agent的prompt中强调文件边界
Agent({
  prompt: `
    你是用户模块的开发Agent。
    **只能修改** ./src/user/ 目录下的文件。
    **禁止修改** 其他任何文件。
    
    你的任务：实现用户注册、登录、个人资料功能。
  `
});

// 方案2：使用worktree隔离
Agent({
  isolation: "worktree",
  prompt: "在隔离环境中实现功能..."
});
```

---

## 模型能力不匹配

### 症状
- 简单任务用了最强的模型，成本高
- 复杂任务用了弱模型，结果不理想
- 模型选择全凭直觉

### 解决方案

```javascript
// 参考指南

// 调研、信息收集 → Haiku/Sonnet
Agent({
  model: "haiku",
  prompt: "调研三种缓存方案并列出优缺点"
});

// 标准实现、代码修改 → Sonnet
Agent({
  model: "sonnet",
  prompt: "实现用户认证API（注册、登录、Token刷新）"
});

// 复杂架构决策、重构 → Opus
Agent({
  model: "opus",
  prompt: "重构整个订单模块，采用DDD架构"
});

// 代码审查 → Sonnet
Agent({
  model: "sonnet",
  prompt: "审查登录模块的安全性"
});

// 文档编写 → Haiku
Agent({
  model: "haiku",
  prompt: "为API端点生成YAML文档"
});
```

---

## 其他常见问题

### Q: Agent之间如何共享配置？
```javascript
// 创建共享配置文件
Write({
  content: `
# 共享配置
技术栈：React + Node.js + PostgreSQL
代码风格：Airbnb
API规范：REST + JWT
路径规范：./src/{module}/
  `,
  file_path: "./config/shared.md"
});

// 每个Agent读取这个文件
Agent({
  prompt: "读取 ./config/shared.md，遵循其中的规范开发..."
});
```

### Q: 如何处理Agent执行失败？
```javascript
async function safeAgentCall(prompt, retries = 2) {
  for (let i = 0; i <= retries; i++) {
    try {
      return await Agent({ prompt });
    } catch (error) {
      if (i === retries) throw error;
      console.log(`重试 ${i + 1}/${retries}...`);
    }
  }
}
```

### Q: 什么时候应该新建会话而不是用Agent？
```javascript
// 建议新建会话的场景：
// 1. 项目性质完全不同（如：从Web应用转移动端）
// 2. 需要完全不同的上下文
// 3. 当前会话Token已消耗超过70%
// 4. 需要切换团队或角色

// 建议使用Agent的场景：
// 1. 同一项目的子任务
// 2. 需要共享上下文
// 3. 需要统一管理和汇总
```

---

## 调试清单

当多Agent任务出现问题时，检查以下清单：

- [ ] 每个Agent是否有明确的任务边界？
- [ ] 是否有文件路径明确指定输出位置？
- [ ] 串行任务是否等待了前置任务完成？
- [ ] 并行任务是否修改了不同的文件？
- [ ] 关键决策是否保存到了Memory或文件？
- [ ] 是否定期汇总了中间结果？
- [ ] 模型选择是否与任务复杂度匹配？

---

## 更多资源

- [00-quickstart.md](00-quickstart.md) - 快速上手
- [01-agent-types-deep-dive.md](01-agent-types-deep-dive.md) - Agent类型详解
- [02-parallel-patterns.md](02-parallel-patterns.md) - 并行模式
- [03-serial-patterns.md](03-serial-patterns.md) - 串行模式