# 真实项目案例分析

## 案例1：电商平台重构

### 项目背景
- 现状：单体Rails应用，代码量50万行
- 目标：拆分为微服务架构
- 团队：8人，3个月时间

### Agent工作流设计

```
┌─────────────────────────────────────────────────────────────┐
│                    Phase 1: 分析与规划（并行）                  │
├──────────────────┬──────────────────┬───────────────────────┤
│ Agent: 架构分析师  │ Agent: 依赖分析师  │ Agent: 风险分析师     │
│ 调研微服务架构    │ 分析模块依赖关系   │ 识别重构风险          │
└────────┬─────────┴────────┬─────────┴───────────┬───────────┘
         │                  │                     │
         └──────────────────┼─────────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                    Phase 2: 制定拆分计划                      │
│                    Agent: 技术负责人                         │
│                    制定服务拆分方案和迁移计划                  │
└────────┬───────────────────────────────────────────────────┘
         │
         ├──────────────────┬──────────────────┐
         ▼                  ▼                  ▼
┌────────────────┐ ┌────────────────┐ ┌────────────────┐
│ Agent: 用户服务 │ │ Agent: 订单服务 │ │ Agent: 商品服务 │
│ 开发           │ │ 开发           │ │ 开发           │
└────────┬───────┘ └────────┬───────┘ └────────┬───────┘
         │                  │                  │
         └──────────────────┼──────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                    Phase 3: 集成与测试                        │
│                    Agent: 集成工程师                          │
│                    端到端测试、灰度发布                        │
└─────────────────────────────────────────────────────────────┘
```

### 实际代码

```javascript
// Phase 1: 并行分析
const analysisAgents = await Promise.all([
  Agent({
    description: "架构分析",
    subagent_type: "Explore",
    prompt: `
      分析当前Rails应用，识别：
      1. 核心领域模型（用户、订单、商品、支付）
      2. 高频使用的业务逻辑
      3. 共享的数据库表
      
      输出到 ./analysis/architecture.md
    `
  }),
  Agent({
    description: "依赖分析",
    subagent_type: "Explore",
    prompt: `
      分析模块间依赖关系：
      1. 绘制依赖图
      2. 识别循环依赖
      3. 找出最独立的模块（适合首先拆分）
      
      输出到 ./analysis/dependencies.md
    `
  }),
  Agent({
    description: "风险评估",
    subagent_type: "Plan",
    prompt: `
      评估微服务拆分风险：
      1. 数据一致性挑战
      2. 网络延迟影响
      3. 运维复杂度增加
      4. 团队技能要求
      
      输出到 ./analysis/risks.md
    `
  })
]);

// Phase 2: 制定计划
const plan = await Agent({
  subagent_type: "Plan",
  prompt: `
    基于以下分析报告，制定微服务拆分计划：
    - ./analysis/architecture.md
    - ./analysis/dependencies.md
    - ./analysis/risks.md
    
    计划应包含：
    1. 服务拆分方案（建议拆分3-5个服务）
    2. 实施顺序（从最独立的服务开始）
    3. 数据迁移策略
    4. 回滚方案
    5. 时间线（3个月）
  `
});

// Phase 3: 并行开发
await Promise.all([
  Agent({ description: "用户服务", prompt: "基于计划实现用户服务...", run_in_background: true }),
  Agent({ description: "订单服务", prompt: "基于计划实现订单服务...", run_in_background: true }),
  Agent({ description: "商品服务", prompt: "基于计划实现商品服务...", run_in_background: true })
]);

// Phase 4: 集成
await Agent({
  prompt: "执行端到端测试，验证服务间通信..."
});
```

---

## 案例2：代码库安全审计

### 场景
对现有代码库进行全面的安全审计，需要多维度并行检查。

### Agent工作流

```javascript
// 四个并行Agent，分别负责不同安全维度
const securityAgents = [
  Agent({
    description: "SQL注入检查",
    subagent_type: "code-reviewer",
    prompt: `
      扫描 ./src 目录，寻找SQL注入风险：
      - 原始SQL拼接
      - 未参数化的查询
      - ORM的误用
      
      输出到 ./security/sql-injection.md
    `
  }),
  Agent({
    description: "XSS漏洞检查",
    subagent_type: "code-reviewer",
    prompt: `
      扫描 ./src 目录，寻找XSS漏洞：
      - 未转义的用户输入
      - innerHTML滥用
      - 危险的DOM操作
      
      输出到 ./security/xss-vulnerabilities.md
    `
  }),
  Agent({
    description: "认证漏洞检查",
    subagent_type: "code-reviewer",
    prompt: `
      扫描 ./src 目录，寻找认证/授权问题：
      - 硬编码凭证
      - 弱密码策略
      - 令牌处理不当
      - 未授权访问
      
      输出到 ./security/auth-vulnerabilities.md
    `
  }),
  Agent({
    description: "敏感信息检查",
    subagent_type: "code-reviewer",
    prompt: `
      扫描 ./src 和配置文件，寻找：
      - API密钥/Token泄露
      - 个人信息泄露
      - 配置中的敏感数据
      
      输出到 ./security/secrets-exposure.md
    `
  })
];

// 等待所有审计完成
await Promise.all(securityAgents);

// 汇总报告
await Agent({
  prompt: `
    汇总所有安全审计结果：
    - ./security/sql-injection.md
    - ./security/xss-vulnerabilities.md
    - ./security/auth-vulnerabilities.md
    - ./security/secrets-exposure.md
    
    生成：
    1. 漏洞优先级列表（Critical/High/Medium/Low）
    2. 每个漏洞的修复建议
    3. 安全加固建议
    
    输出到 ./security/final-report.md
  `
});
```

---

## 案例3：多语言文档生成

### 场景
项目需要支持中英日三语文档，需要并行生成。

### Agent工作流

```javascript
// 三个并行Agent，各自负责一种语言
const translationAgents = await Promise.all([
  Agent({
    description: "英文文档",
    prompt: `
      将 ./docs/api-reference-zh.md 翻译成英文，
      保持技术术语准确性，
      注意中英技术文档的表达差异。
      
      输出到 ./docs/api-reference-en.md
    `
  }),
  Agent({
    description: "日文文档",
    prompt: `
      将 ./docs/api-reference-zh.md 翻译成日文，
      保持技术术语准确性，
      注意日文技术文档的表达习惯。
      
      输出到 ./docs/api-reference-ja.md
    `
  })
]);

// 一致性检查
await Agent({
  prompt: `
    验证三份文档的一致性：
    - ./docs/api-reference-zh.md
    - ./docs/api-reference-en.md
    - ./docs/api-reference-ja.md
    
    检查：
    1. 同一API的描述是否一致
    2. 代码示例是否正确对应
    3. 格式是否统一
    
    输出到 ./docs/translation-consistency.md
  `
});
```

---

## 案例4：自动化测试覆盖

### 场景
为遗留代码添加单元测试覆盖，使用多个Agent并行测试不同模块。

```javascript
// 定义测试模块
const modules = [
  { name: "用户认证", path: "./src/auth", priority: "high" },
  { name: "支付处理", path: "./src/payment", priority: "critical" },
  { name: "数据导出", path: "./src/export", priority: "medium" },
  { name: "通知服务", path: "./src/notification", priority: "low" }
];

// 按优先级分批并行
// 第一批：高优先级（并行3个）
await Promise.all(
  modules
    .filter(m => m.priority === "high" || m.priority === "critical")
    .map(m => Agent({
      description: `测试-${m.name}`,
      prompt: `
        为 ${m.path} 目录下的代码编写单元测试：
        - 使用Jest测试框架
        - 覆盖率达到80%以上
        - 测试边界情况
        
        输出到 ${m.path}/__tests__/
      `,
      run_in_background: true
    }))
);

// 第二批：中低优先级（并行3个）
// ...
```

---

## 案例对比总结

| 案例 | 并行数 | 串行阶段 | 通信方式 | 复杂度 |
|------|--------|----------|----------|--------|
| 电商重构 | 3-5 | 3 | 文件传递 | 高 |
| 安全审计 | 4 | 1 | 文件传递 | 中 |
| 多语言文档 | 2 | 1 | 文件传递 | 低 |
| 测试覆盖 | 3 | 2 | 文件传递 | 中 |

---

## 关键经验

1. **先分析后行动**：复杂项目先用Explore Agent理解现状
2. **文件传递最可靠**：避免大段上下文传递
3. **合理分批**：控制并行数量，分批次进行
4. **保持汇总**：定期汇总结果，防止偏离目标
5. **质量检查**：最后用code-reviewer Agent验证

---

## 下一步

- [06-troubleshooting.md](06-troubleshooting.md) - 常见问题与解决方案