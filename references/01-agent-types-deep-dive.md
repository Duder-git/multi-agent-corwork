# Agent类型深度解析

## 四种Agent类型对比

| 类型 | 使用场景 | 可用工具 | 模型推荐 |
|------|----------|----------|----------|
| `Explore` | 理解代码库、探索架构 | Glob/Grep/Read/WebFetch/WebSearch | sonnet |
| `Plan` | 设计架构、制定实现计划 | 除Agent/Edit/Write外的所有 | opus |
| `code-reviewer` | 代码审查、安全审计 | 只读工具 | sonnet |
| `general-purpose` | 通用任务（默认） | 所有工具 | 按需选择 |

---

## Explore Agent

### 适用场景

```javascript
// 代码库结构探索
Agent({
  subagent_type: "Explore",
  prompt: `
    探索这个代码库的结构：
    1. 识别主要的目录和模块
    2. 找出核心业务逻辑所在
    3. 确定使用的框架和技术栈
    4. 输出架构摘要到 ./analysis/structure.md
  `
});

// 技术调研
Agent({
  subagent_type: "Explore",
  prompt: "调研gRPC在微服务通信中的最佳实践，输出到 ./research/grpc.md"
});
```

### 特点
- ✅ 只读操作，安全，不会意外修改代码
- ✅ 专注于理解和分析
- ✅ 消耗较少Token
- ❌ 不能执行代码或修改文件

---

## Plan Agent

### 适用场景

```javascript
// 架构设计
Agent({
  subagent_type: "Plan",
  prompt: `
    为一个电商系统设计微服务架构：
    - 需要支持：高并发、订单处理、支付集成、库存管理
    - 团队规模：5人
    - 技术偏好：TypeScript + Node.js
    请输出：
    1. 服务拆分方案
    2. 服务间通信方式
    3. 数据一致性策略
    4. 部署架构图（文字版）
  `
});

// 实现计划
Agent({
  subagent_type: "Plan",
  prompt: "基于现有代码库，为新增评论功能制定实现计划，包含影响分析和风险点"
});
```

### 特点
- ✅ 擅长系统性思考和架构设计
- ✅ 输出结构化的计划和决策
- ❌ 不能直接修改代码

---

## Code Reviewer Agent

### 适用场景

```javascript
// 安全审查
Agent({
  subagent_type: "code-reviewer",
  prompt: `
    审查 ./src/auth/login.ts 的安全性：
    - 密码处理是否安全
    - 是否有SQL注入风险
    - 认证机制是否完善
  `
});

// 性能审查
Agent({
  subagent_type: "code-reviewer",
  prompt: "审查数据库查询性能，找出N+1问题和缺失索引"
});
```

---

## General Purpose Agent

### 适用场景

```javascript
// 功能实现（最常用）
Agent({
  prompt: "实现用户头像上传功能，支持JPG/PNG，最大5MB，输出到 ./src/upload/avatar.ts"
});

// Bug修复
Agent({
  prompt: "修复登录页面的token过期处理逻辑，当token过期时应跳转到登录页而非刷新页面"
});

// 复杂任务
Agent({
  model: "opus",
  prompt: "重构整个订单模块，采用领域驱动设计，重构后需保证功能等价"
});
```

---

## 模型选择策略

```
                    ┌──────────────┐
                    │   任务复杂度   │
                    └──────┬───────┘
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
         简单/重复      中等/标准      复杂/关键
              │            │            │
              ▼            ▼            ▼
          Haiku (快)   Sonnet (平衡)  Opus (最强)

使用场景示例：
├── 批量格式化代码     → Haiku
├── 写单元测试         → Sonnet  
├── 架构设计           → Opus
├── 重构核心业务逻辑    → Opus
└── 快速调研          → Haiku/Sonnet
```

---

## 组合使用示例

```javascript
// Phase 1: 探索理解
const exploreAgent = Agent({
  subagent_type: "Explore",
  prompt: "理解当前代码库的认证模块实现，输出到 ./analysis/auth-current.md"
});

// Phase 2: 制定计划
const planAgent = Agent({
  subagent_type: "Plan",
  prompt: `基于 ./analysis/auth-current.md，设计OAuth2.0升级方案`
});

// Phase 3: 执行实现
const implAgent = Agent({
  model: "sonnet",
  prompt: "按计划实现OAuth2.0认证升级..."
});

// Phase 4: 代码审查
const reviewAgent = Agent({
  subagent_type: "code-reviewer",
  prompt: "审查新实现的OAuth2.0代码，重点关注安全漏洞"
});
```