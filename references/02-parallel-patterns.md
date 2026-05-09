# 并行执行模式与示例

## 为什么并行？

```
串行执行（3个任务，每个10分钟）：
███████████████████████████████ 30分钟

并行执行（3个任务，每个10分钟）：
████ 10分钟（同时完成）
```

**并行优势**：
- 总耗时大幅减少
- 充分利用Token预算
- 适合独立任务的快速调研

---

## 并行模式类型

### 类型1：完全独立并行

任务之间没有任何数据依赖。

```javascript
// 场景：同时调研三个技术方案
Agent({ description: "调研React生态", prompt: "调研React状态管理方案，输出到 ./research/react-state.md" });
Agent({ description: "调研Vue生态", prompt: "调研Vue3组合式API最佳实践，输出到 ./research/vue3.md" });
Agent({ description: "调研Svelte生态", prompt: "调研Svelte5新特性，输出到 ./research/svelte5.md" });
```

### 类型2：分批并行

任务较多时，分批次并行执行。

```javascript
// 第一批：4个并行
Agent({ description: "模块A" });
Agent({ description: "模块B" });
Agent({ description: "模块C" });
Agent({ description: "模块D" });

// 第一批完成后，第二批：4个并行
Agent({ description: "模块E" });
Agent({ description: "模块F" });
Agent({ description: "模块G" });
Agent({ description: "模块H" });
```

### 类型3：Map-Reduce模式

```
Map阶段（并行）：
  Agent A → 处理用户列表 第1-25条
  Agent B → 处理用户列表 第26-50条  
  Agent C → 处理用户列表 第51-75条
  Agent D → 处理用户列表 第76-100条

Reduce阶段（汇总）：
  主会话 → 合并所有结果
```

---

## 实战示例：多技术栈调研

```javascript
// 完整示例：调研一个全栈项目所需的所有技术选型
const techResearch = async () => {
  const agents = [
    Agent({
      description: "前端框架调研",
      subagent_type: "Explore",
      run_in_background: true,
      prompt: "调研2026年React vs Vue3 vs Svelte的企业级应用选型，输出到 ./research/frontend.md"
    }),
    Agent({
      description: "后端框架调研",
      subagent_type: "Explore", 
      run_in_background: true,
      prompt: "调研Node.js生态：Express vs Fastify vs NestJS的优劣势，输出到 ./research/backend.md"
    }),
    Agent({
      description: "数据库调研",
      subagent_type: "Explore",
      run_in_background: true,
      prompt: "调研关系型数据库选型：PostgreSQL vs MySQL vs SQLite适用场景，输出到 ./research/database.md"
    }),
    Agent({
      description: "部署方案调研",
      subagent_type: "Explore",
      run_in_background: true,
      prompt: "调研现代Web部署方案：Vercel vs Railway vs Docker Swarm，输出到 ./research/deployment.md"
    })
  ];

  // 等待所有Agent完成
  const results = await Promise.all(agents);
  
  // 汇总决策
  const summary = await Agent({
    prompt: `
      基于以下调研报告，做出最终技术选型决策：
      - ./research/frontend.md
      - ./research/backend.md
      - ./research/database.md
      - ./research/deployment.md
      
      输出：
      1. 最终技术栈推荐
      2. 每个选择的理由
      3. 潜在风险和应对方案
    `
  });
};
```

---

## 实战示例：并行模块开发

```javascript
// 场景：开发一个SaaS产品的多个独立模块
// 假设已完成数据库Schema设计，现在并行开发各模块

// 模块1：用户认证
Agent({
  description: "用户认证模块",
  prompt: `
    基于 ./docs/schema.md 中的用户表设计，
    实现以下功能：
    - 用户注册（POST /api/auth/register）
    - 用户登录（POST /api/auth/login）
    - JWT Token刷新（POST /api/auth/refresh）
    - 密码重置（POST /api/auth/reset-password）
    
    输出到 ./src/auth/
  `,
  run_in_background: true
});

// 模块2：文章管理
Agent({
  description: "文章管理模块",
  prompt: `
    基于 ./docs/schema.md 中的文章表设计，
    实现以下功能：
    - 创建文章（POST /api/articles）
    - 获取文章列表（GET /api/articles）
    - 获取文章详情（GET /api/articles/:id）
    - 更新文章（PUT /api/articles/:id）
    - 删除文章（DELETE /api/articles/:id）
    
    输出到 ./src/articles/
  `,
  run_in_background: true
});

// 模块3：评论系统
Agent({
  description: "评论系统模块",
  prompt: `
    基于 ./docs/schema.md 中的评论表设计，
    实现以下功能：
    - 添加评论（POST /api/comments）
    - 获取文章评论（GET /api/articles/:id/comments）
    - 删除评论（DELETE /api/comments/:id）
    
    输出到 ./src/comments/
  `,
  run_in_background: true
});

// 模块4：文件上传
Agent({
  description: "文件上传模块",
  prompt: `
    实现图片上传功能：
    - 上传图片（POST /api/upload/image）
    - 删除图片（DELETE /api/upload/:id）
    - 支持的图片格式：jpg, png, webp
    - 最大文件大小：5MB
    - 使用本地存储，输出到 ./uploads/
    
    输出到 ./src/upload/
  `,
  run_in_background: true
});
```

---

## 并行执行最佳实践

### ✅ 推荐做法

1. **限制并行数量**：建议不超过4个并行Agent
   - 超过4个会导致管理复杂
   - 上下文窗口可能不够

2. **使用一致的输出格式**
   ```javascript
   // 每个Agent输出到不同文件
   输出到 ./parallel/{module-name}/results.md
   ```

3. **设置超时和重试机制**
   ```javascript
   // 长时间任务设置timeout
   Agent({
     timeout: 300000, // 5分钟
     prompt: "..."
   });
   ```

### ❌ 避免做法

1. **不要并行完全无关的任务**
   ```javascript
   // 差：并行两个完全独立的项目
   Agent(项目A);
   Agent(项目B); // 应该分开在不同的会话
   
   // 好：在同一会话内并行相关子任务
   ```

2. **避免并行过长任务**
   - 单个Agent任务建议控制在15分钟内
   - 过长任务应该进一步拆分

---

## 监控并行任务

```javascript
// 使用Task工具跟踪所有并行Agent的状态
TaskCreate({ subject: "前端框架调研" });
TaskCreate({ subject: "后端框架调研" });
TaskCreate({ subject: "数据库调研" });
TaskCreate({ subject: "部署方案调研" });

// 更新状态
TaskUpdate({ taskId: "1", status: "in_progress" });
TaskUpdate({ taskId: "2", status: "in_progress" });
// ...
```

---

## 下一章

- [03-serial-patterns.md](03-serial-patterns.md) - 串行依赖模式
- [04-communication-patterns.md](04-communication-patterns.md) - Agent通信模式