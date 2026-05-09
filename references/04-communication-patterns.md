# Agent间通信模式

## 通信基础

在多Agent系统中，Agent之间的信息传递是关键。Claude Code提供多种通信机制：

```
┌─────────────────────────────────────────────────────────────┐
│                     通信机制                                 │
├─────────────┬─────────────┬─────────────┬───────────────────┤
│  文件传递   │  直接返回   │  Memory共享  │    状态共享       │
│  (推荐)     │             │             │                   │
└─────────────┴─────────────┴─────────────┴───────────────────┘
```

---

## 模式1：文件传递（推荐）

通过文件系统传递中间结果，最稳定可靠。

```javascript
// Agent A：生成报告
const resultA = await Agent({
  prompt: `
    调研微服务架构的API网关选型：
    - Kong vs NGINX Plus vs Traefik
    - 重点关注：性能、功能、运维成本
    
    完整输出到 ./research/api-gateway.md
  `
});

// Agent B：读取文件继续工作
Agent({
  prompt: `
    读取 ./research/api-gateway.md 的调研结果，
    基于团队实际情况（5人、Node.js技术栈、Kubernetes部署）
    给出最终推荐和实施计划。
    
    输出到 ./decision/api-gateway-decision.md
  `
});
```

### 约定文件命名规范

```
./research/          - 调研阶段的输出
  ├── {topic}-research.md
  ├── pros-cons.md
  └── comparison.md

./design/            - 设计阶段的输出
  ├── architecture.md
  ├── api-design.md
  └── database-schema.md

./decision/          - 决策记录
  ├── {feature}-decision.md
  └── tech-stack-decision.md

./output/            - 最终产出
  └── {module}/
```

---

## 模式2：直接结果传递

适合短小的中间结果，直接在Agent间传递。

```javascript
// 获取子Agent的返回结果
const researchResult = await Agent({
  prompt: "用一句话总结React和Vue的核心区别"
});

// 直接传递给下一个Agent
Agent({
  prompt: `
    基于以下总结，为团队选择前端框架：
    
    总结：${researchResult}
    
    团队情况：
    - 3名前端开发者
    - 有React经验，无Vue经验
    - 需要快速上线MVP
    
    请给出明确建议和理由。
  `
});
```

---

## 模式3：Memory系统共享

适合需要跨会话持久化的关键决策。

```javascript
// 保存决策到Memory
Write({
  content: `---
name: frontend-framework-decision
description: 前端框架选型决策
type: project
---

## 决策：前端框架选型

**日期**：2026-05-09
**团队**：产品团队
**选项**：React vs Vue

## 最终决策
**选择**：React + TypeScript

## 理由
1. 团队已有React经验
2. 生态系统更成熟
3. TypeScript支持更好

## 下一步
- 迁移现有Vue组件到React
- 培训计划于5月底完成
`,
  file_path: "C:/Users/2024/.claude/projects/memory/frontend-decision.md"
});

// 在新会话中读取
Read({ file_path: "C:/Users/2024/.claude/projects/memory/frontend-decision.md" });
```

---

## 模式4：状态机工作流

适合复杂的多步骤流程，使用Task工具管理状态。

```javascript
// 创建工作流任务
const tasks = {
  design: TaskCreate({
    subject: "设计阶段",
    description: "完成技术方案设计"
  }),
  implement: TaskCreate({
    subject: "实现阶段",
    description: "按设计实现功能"
  }),
  test: TaskCreate({
    subject: "测试阶段",
    description: "编写和运行测试"
  }),
  deploy: TaskCreate({
    subject: "部署阶段",
    description: "部署到生产环境"
  })
};

// 建立依赖链
TaskUpdate({ taskId: tasks.implement, addBlockedBy: [tasks.design] });
TaskUpdate({ taskId: tasks.test, addBlockedBy: [tasks.implement] });
TaskUpdate({ taskId: tasks.deploy, addBlockedBy: [tasks.test] });

// 执行工作流
// 每个阶段完成后更新状态
```

---

## 模式5：消息队列风格

适合需要异步处理的场景。

```
Agent A ──→ 写入队列文件 ──→ Agent B ──→ 写入队列文件 ──→ Agent C
                 │                                  │
                 ▼                                  ▼
           ./queue/pending.txt                ./queue/pending.txt
           ./queue/completed.txt             ./queue/completed.txt
```

```javascript
// 生产者Agent
Agent({
  prompt: `
    扫描 ./src 目录下的所有API端点，
    将发现的端点列表写入 ./queue/endpoints-to-review.txt
    
    格式：每行一个，格式为 METHOD /path
  `
});

// 消费者Agent
Agent({
  prompt: `
    读取 ./queue/endpoints-to-review.txt
    对每个端点进行安全性审查：
    - 检查认证
    - 检查授权
    - 检查输入验证
    
    完成后：
    - 将审查结果写入 ./reports/api-security.md
    - 清空 ./queue/endpoints-to-review.txt
  `
});
```

---

## 上下文传递最佳实践

### ✅ 正确做法

```javascript
// 1. 传递文件路径而非内容
Agent({
  prompt: "读取 ./previous-phase/output.md，基于其中的结论继续工作"
});

// 2. 传递结构化摘要
Agent({
  prompt: `
    阶段1产出摘要：
    {
      "决策": "选择PostgreSQL",
      "理由": ["性能好", "JSON支持", "团队熟悉"],
      "风险": ["迁移成本高"]
    }
    
    基于以上决策，实现数据库配置...
  `
});

// 3. 使用Memory持久化关键信息
// 关键架构决策保存到Memory系统
```

### ❌ 错误做法

```javascript
// 1. 不要传递大段原始文本
Agent({
  prompt: `基于以下整个文件继续工作：\n${readEntireLargeFile()}`
});

// 2. 不要传递模糊的上下文
Agent({
  prompt: "继续上次的工作" // ❌ 无效！
});
```

---

## 通信失败处理

### 重试机制

```javascript
async function agentWithRetry(prompt, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      const result = await Agent({ prompt });
      return result;
    } catch (error) {
      if (i === maxRetries - 1) throw error;
      await new Promise(r => setTimeout(r, 1000 * (i + 1))); // 指数退避
    }
  }
}
```

### 超时处理

```javascript
Agent({
  timeout: 120000, // 2分钟超时
  prompt: "执行数据库迁移..."
});
```

---

## 下一章

- [05-real-world-examples.md](05-real-world-examples.md) - 真实项目案例
- [06-troubleshooting.md](06-troubleshooting.md) - 常见问题解决