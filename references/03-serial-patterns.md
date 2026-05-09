# 串行依赖模式与示例

## 何时使用串行？

```
任务A ──→ 任务B ──→ 任务C
  │         │
  │         └── 依赖A的输出
  └── 无依赖前置条件
```

**必须串行的场景**：
1. 下一个任务需要上一个任务的输出
2. 需要先理解整体架构才能进行局部开发
3. 有严格的数据依赖链
4. 涉及状态机或工作流

---

## 基础串行模式

### 模式1：输入→处理→输出

```javascript
// Step 1: 收集信息
const result1 = await Agent({
  prompt: "调研当前项目的技术债务，输出到 ./analysis/tech-debt.md"
});

// Step 2: 基于信息制定计划
const result2 = await Agent({
  prompt: "基于 ./analysis/tech-debt.md，制定技术债务清理优先级和计划"
});

// Step 3: 执行计划
Agent({
  prompt: "按照上一步的计划，开始清理最高优先级的技术债务..."
});
```

### 模式2：流水线模式

适合有多个处理阶段的任务：

```
原始数据 ──→ 数据清洗 ──→ 数据转换 ──→ 数据验证 ──→ 数据入库
              Agent A        Agent B        Agent C         Agent D
```

```javascript
// 完整的数据处理流水线示例
async function dataPipeline() {
  // Stage 1: 数据清洗
  const cleaned = await Agent({
    prompt: `
      读取 ./data/raw/users.csv
      清洗数据：
      - 删除重复记录
      - 处理缺失值
      - 标准化日期格式
      输出到 ./data/staging/cleaned.csv
    `
  });

  // Stage 2: 数据转换
  const transformed = await Agent({
    prompt: `
      读取 ./data/staging/cleaned.csv
      转换数据：
      - 添加派生字段（年龄、生日等）
      - 统一分类字段编码
      - 生成UUID
      输出到 ./data/staging/transformed.csv
    `
  });

  // Stage 3: 数据验证
  await Agent({
    prompt: `
      读取 ./data/staging/transformed.csv
      验证数据：
      - 检查必填字段
      - 验证数据范围
      - 检查外键完整性
      输出验证报告到 ./data/validation/report.md
      如有错误，更正数据后输出到 ./data/staging/verified.csv
    `
  });

  // Stage 4: 入库
  await Agent({
    prompt: `
      读取 ./data/staging/verified.csv
      生成SQL导入脚本到 ./scripts/import_users.sql
      包含CREATE TABLE和INSERT语句
    `
  });
}
```

---

## 实战示例：功能开发流程

```javascript
// 场景：开发一个新的"文件分享"功能

// Step 1: 分析与设计
const step1 = await Agent({
  prompt: `
    为文件分享功能设计详细方案：
    1. 分析需要的数据表结构
    2. 设计API接口（创建分享、访问分享、下载文件）
    3. 生成临时链接的策略
    4. 安全考虑（过期时间、访问密码、下载次数限制）
    
    输出到 ./design/file-share-design.md
  `
});

// Step 2: 数据库Schema
const step2 = await Agent({
  prompt: `
    基于 ./design/file-share-design.md：
    1. 创建数据库迁移脚本到 ./migrations/002_create_file_shares.sql
    2. 定义表结构：file_shares, share_access_logs
    3. 添加必要的索引
    4. 编写回滚脚本
  `
});

// Step 3: 后端API实现
const step3 = await Agent({
  prompt: `
    基于 ./design/file-share-design.md 和 ./migrations/002_create_file_shares.sql：
    实现文件分享的API端点：
    - POST /api/shares（创建分享）
    - GET /api/shares/:token（访问分享信息）
    - GET /api/shares/:token/download（下载文件）
    - DELETE /api/shares/:id（取消分享）
    
    输出到 ./src/features/file-share/
  `
});

// Step 4: 前端组件
const step4 = await Agent({
  prompt: `
    基于上述API设计，实现前端组件：
    - ShareButton（分享按钮组件）
    - ShareModal（分享弹窗，包含链接复制、设置过期时间等）
    - ShareLinkPage（分享落地页）
    
    输出到 ./src/components/share/
  `
});

// Step 5: 集成测试
const step5 = await Agent({
  prompt: `
    为文件分享功能编写集成测试：
    1. 创建分享 → 获取分享信息 → 下载文件 → 验证流程
    2. 测试过期链接的处理
    3. 测试访问密码功能
    
    输出到 ./tests/integration/file-share.test.ts
  `
});
```

---

## 串行模式的陷阱

### 陷阱1：过度拆分

```javascript
// ❌ 过度拆分，每个任务太简单
Agent({ prompt: "创建文件" });
Agent({ prompt: "写一个函数" });
Agent({ prompt: "添加一行注释" });

// ✅ 合理拆分，每个任务有完整产出
Agent({ prompt: "实现用户模块：注册、登录、个人资料、头像上传" });
```

### 陷阱2：上下文传递丢失

```javascript
// ❌ 在不同Agent间传递大量上下文
const hugeContext = readLargeFile();
Agent({ prompt: `基于以下上下文继续工作：\n${hugeContext}` });

// ✅ 使用文件传递
Agent({ prompt: "读取 ./context/previous-work.md，基于其中的决策继续" });
```

---

## 混合串行与并行

最常见的模式：**串行阶段 + 并行子任务**

```
                    ┌─────────────────┐
                    │  理解需求与设计   │  ← 串行
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
         ┌────────┐     ┌────────┐     ┌────────┐
         │ 模块A  │     │ 模块B  │     │ 模块C  │  ← 并行
         │ 实现   │     │ 实现   │     │ 实现   │
         └────┬───┘     └────┬───┘     └────┬───┘
              │              │              │
              └──────────────┼──────────────┘
                             ▼
                    ┌─────────────────┐
                    │  集成与测试      │  ← 串行
                    └─────────────────┘
```

```javascript
// 完整的混合模式示例
async function developFeature() {
  // 串行阶段1：架构设计
  const design = await Agent({
    prompt: "为聊天功能设计架构，输出到 ./design/chat-architecture.md"
  });

  // 并行阶段：各模块实现
  const modules = await Promise.all([
    Agent({ prompt: "实现消息收发模块，基于 ./design/chat-architecture.md", run_in_background: true }),
    Agent({ prompt: "实现用户在线状态，基于 ./design/chat-architecture.md", run_in_background: true }),
    Agent({ prompt: "实现消息通知，基于 ./design/chat-architecture.md", run_in_background: true })
  ]);

  // 串行阶段2：集成
  await Agent({
    prompt: "集成聊天模块到主应用，运行集成测试"
  });

  // 并行阶段2：收尾工作
  await Promise.all([
    Agent({ prompt: "编写文档到 ./docs/chat-api.md", run_in_background: true }),
    Agent({ prompt: "性能测试，输出到 ./tests/performance/chat.md", run_in_background: true })
  ]);
}
```

---

## 依赖管理工具

### 使用Task工具建立依赖关系

```javascript
// 创建任务并建立依赖
const task1 = TaskCreate({ subject: "设计数据库Schema" });
const task2 = TaskCreate({ subject: "实现后端API" });
const task3 = TaskCreate({ subject: "实现前端组件" });
const task4 = TaskCreate({ subject: "集成测试" });

// 设置依赖
TaskUpdate({ taskId: "2", addBlockedBy: ["1"] }); // task2依赖task1
TaskUpdate({ taskId: "3", addBlockedBy: ["1"] }); // task3依赖task1
TaskUpdate({ taskId: "4", addBlockedBy: ["2", "3"] }); // task4依赖task2和task3

// 按顺序执行
// 系统会自动提示：task2和task3需要等待task1完成
```

---

## 下一章

- [04-communication-patterns.md](04-communication-patterns.md) - Agent间通信模式
- [05-real-world-examples.md](05-real-world-examples.md) - 真实项目案例