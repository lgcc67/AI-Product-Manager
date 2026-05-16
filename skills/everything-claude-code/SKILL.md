---
name: "everything-claude-code"
description: "AI Agent性能优化系统，包含skills、instincts、内存优化、持续学习、安全扫描等完整工具链。当用户需要优化AI编码助手的性能、提升开发效率、管理复杂项目或需要跨平台AI工具集成时调用此技能。"
---

# Everything Claude Code (ECC)

> AI Agent性能优化系统 | Anthropic Hackathon Winner | 182K+ Stars | 28K+ Forks

## 🎯 核心定位

ECC不仅仅是一堆配置文件，而是一个**完整的AI Agent性能优化系统**，包含：

- **Skills** - 可复用的技能模块
- **Instincts** - 本能行为模式
- **Memory Optimization** - 内存和Token优化
- **Continuous Learning** - 持续学习机制
- **Security Scanning** - 安全扫描
- **Research-First Development** - 研究优先的开发方式

## 🌟 适用场景

### 何时使用这个Skill

1. **需要提升AI编码效率**
   - AI响应变慢或token消耗过高
   - 需要更好的上下文管理策略
   - 希望AI能够记住和学习项目模式

2. **管理复杂的多文件项目**
   - 项目规模大，上下文窗口不足
   - 需要并行处理多个任务
   - 需要AI理解项目架构和依赖关系

3. **跨平台使用AI工具**
   - 在Claude Code、Codex、Cursor、OpenCode等多个平台间切换
   - 需要统一的配置和体验
   - 希望在不同工具间复用配置

4. **需要安全可靠的AI协作**
   - 对AI生成的代码安全性有顾虑
   - 需要沙箱隔离和输入清理
   - 需要审计和监控AI行为

## 📚 核心功能模块

### 1. Token优化（Token Optimization）

**解决问题：** AI响应过长导致token消耗过快

**关键策略：**
- 模型选择优化 - 根据任务复杂度选择合适的模型
- 系统提示精简 - 只保留必要的指令
- 后台进程管理 - 减少不必要的上下文

**实践建议：**
```markdown
简单任务 → 使用轻量模型（如Claude Haiku）
中等任务 → 使用中等模型（如Claude Sonnet）
复杂任务 → 使用最强模型（如Claude Opus）
```

### 2. 内存持久化（Memory Persistence）

**解决问题：** 每次对话都需要重新解释项目背景

**关键机制：**
- Hooks自动保存/加载上下文
- 跨会话记忆项目特定信息
- 自动提取和复用代码模式

**使用建议：**
```
为每个项目创建专用的记忆文件
定期将成功的交互模式提取为Skills
使用ECC的自动学习功能持续优化
```

### 3. 持续学习（Continuous Learning）

**解决问题：** AI无法从错误中学习，每次都犯同样的错

**实现方式：**
- 自动从会话中提取代码模式
- 将成功的解决方案固化为可复用Skills
- 建立项目特定的最佳实践库

**工作流：**
```
1. 遇到问题 → AI解决
2. 验证成功 → 提取模式
3. 保存为Skill → 未来自动复用
```

### 4. 验证循环（Verification Loops）

**解决问题：** AI实现后需要多次返工

**关键概念：**
- **Checkpoint验证** - 每个关键节点验证
- **Continuous验证** - 持续集成测试
- **Grader类型** - 自动化评估标准
- **Pass@k指标** - k次尝试内成功的概率

**实施步骤：**
```markdown
1. 定义清晰的成功标准
2. 设置验证检查点
3. 编写自动化测试
4. 监控Pass@k指标
5. 持续优化验证流程
```

### 5. 并行化（Parallelization）

**解决问题：** 单个AI实例处理速度慢

**策略：**
- Git Worktrees - 并行处理多个分支
- Cascade Method - 任务级联分解
- 实例扩展 - 根据任务复杂度调整

**使用场景：**
```
小型任务 → 单实例处理
中型任务 → 2-3个并行实例
大型任务 → 完整的并行工作流
```

### 6. 子Agent编排（Subagent Orchestration）

**解决问题：** 大型任务超出单个AI的处理能力

**核心挑战：**
- 上下文管理 - 多Agent间共享信息
- 迭代检索 - 动态获取相关信息
- 结果整合 - 汇总多个Agent的输出

**架构建议：**
```
主Agent → 任务分解
子Agent1 → 处理模块A
子Agent2 → 处理模块B
主Agent → 结果整合和质量把控
```

## 🛡️ 安全特性

### AgentShield

ECC内置的安全防护机制：

1. **攻击向量防护**
   - 提示注入检测
   - 恶意代码识别
   - 敏感信息泄露防护

2. **沙箱隔离**
   - 危险操作限制
   - 系统访问控制
   - 网络访问管理

3. **输入清理**
   - 用户输入验证
   - 特殊字符处理
   - 编码转换

### 安全最佳实践

```markdown
✓ 始终启用沙箱模式
✓ 使用AgentShield扫描AI输出
✓ 限制AI的系统访问权限
✓ 定期审计AI行为日志
✗ 不要完全信任AI的代码生成
✗ 不要忽视安全警告
```

## 🔧 跨平台支持

ECC支持多个AI Agent平台：

| 平台 | 支持程度 | 特有功能 |
|------|---------|---------|
| **Claude Code** | 完整支持 | 原生集成 |
| **Codex** | 完整支持 | OpenAI API优化 |
| **Cursor** | 完整支持 | IDE集成 |
| **OpenCode** | 完整支持 | 命令行优化 |
| **Gemini** | 基础支持 | Google API |
| **GitHub Copilot** | 基础支持 | VS Code集成 |

**跨平台优势：**
- 统一的配置格式
- 可移植的Skills
- 相似的用户体验

## 📖 学习路径

### 第一阶段：基础入门（1-2周）

**目标：** 理解ECC核心概念

**学习内容：**
1. 阅读The Shorthand Guide（简明指南）
2. 了解Token优化基础
3. 配置第一个ECC项目
4. 运行基础Skills

**实践任务：**
- 配置ECC在当前项目
- 测试3-5个核心Skills
- 观察Token消耗变化

### 第二阶段：进阶应用（2-4周）

**目标：** 掌握内存优化和持续学习

**学习内容：**
1. 实现内存持久化
2. 建立项目特定记忆
3. 创建自定义Skills
4. 配置验证循环

**实践任务：**
- 为项目建立记忆库
- 提取3-5个常用模式为Skills
- 设置自动化测试验证

### 第三阶段：高级优化（4-8周）

**目标：** 实现并行化和子Agent编排

**学习内容：**
1. Git Worktrees配置
2. 多实例并行工作流
3. 子Agent任务分解
4. 结果整合机制

**实践任务：**
- 成功处理一个复杂多文件重构
- 实现2-3个并行处理流程
- 建立完整的质量保障体系

### 第四阶段：团队协作（持续）

**目标：** 在团队中推广最佳实践

**学习内容：**
1. 团队Skills共享
2. 标准化开发流程
3. 安全和合规管理
4. 性能监控和优化

**实践任务：**
- 建立团队Skills库
- 制定编码规范和验证标准
- 实施持续集成

## 🎓 AI产品经理视角

### 为什么ECC对你很重要？

作为AI产品经理，理解ECC的价值：

1. **提升AI协作效率**
   - 减少与AI沟通的成本
   - 提高需求实现的准确性
   - 加速原型验证

2. **理解技术边界**
   - 了解AI的能力和局限
   - 掌握性能优化的方法
   - 评估技术方案的可行性

3. **推动团队AI化**
   - 建立团队的AI使用规范
   - 推广最佳实践
   - 持续优化团队AI能力

### 建议的学习重点

**优先级高：**
- Token优化 - 控制成本
- 内存持久化 - 保持上下文
- 安全特性 - 保护产品安全

**优先级中：**
- 验证循环 - 确保质量
- 并行化 - 提升效率

**优先级低（了解即可）：**
- 子Agent编排 - 复杂项目专用
- 底层架构 - 不影响使用

## 🚀 快速开始

### 1. 访问官方仓库

```
GitHub: https://github.com/affaan-m/everything-claude-code
Stars: 182K+
Fork: 28K+
```

### 2. 阅读官方文档

**必读文档：**
- `README.zh-CN.md` - 中文入门指南
- `the-shortform-guide.md` - 简明指南
- `the-longform-guide.md` - 详细指南
- `the-security-guide.md` - 安全指南

**选读文档：**
- `AGENTS.md` - Agent配置
- `SKILLS.md` - Skills系统
- `HOOKS.md` - Hooks机制

### 3. 安装基础配置

官方提供多种安装方式：

**Windows PowerShell安装：**
```powershell
irm https://raw.githubusercontent.com/affaan-m/everything-claude-code/main/install.ps1 | iex
```

**Mac/Linux Shell安装：**
```bash
curl -fsSL https://raw.githubusercontent.com/affaan-m/everything-claude-code/main/install.sh | sh
```

### 4. 选择性安装组件

ECC支持按需安装：

```bash
# 安装全部（默认）
ecc install --all

# 仅安装Skills
ecc install --skills

# 仅安装Rules
ecc install --rules

# 仅安装Hooks
ecc install --hooks
```

## 📦 核心组件速查

### Skills系统

ECC提供丰富的预置Skills：

**编码相关：**
- TypeScript/Python/Go代码审查
- 错误修复和调试
- 测试生成
- 代码重构

**开发流程：**
- Git操作自动化
- CI/CD集成
- 部署脚本生成
- 监控配置

**文档生成：**
- README自动生成
- API文档创建
- changelog维护
- 技术规范编写

**运营支持：**
- 日志分析
- 性能监控
- 安全扫描
- 数据报告

### Rules系统

项目级别的编码规范：

**语言特定Rules：**
- TypeScript/JavaScript
- Python
- Go
- Rust
- Java
- C++

**框架特定Rules：**
- React/Vue/Angular
- Node.js/Django
- Spring Boot

**工具特定Rules：**
- ESLint/Prettier
- Git钩子
- Docker配置

### Hooks系统

会话生命周期的自动化：

**SessionStart Hooks：**
- 加载项目记忆
- 初始化上下文
- 检查环境状态

**SessionEnd Hooks：**
- 保存会话总结
- 提取学习模式
- 更新记忆库

**Pre/Post Task Hooks：**
- 任务前置检查
- 任务后置验证
- 自动文档更新

## 💡 实用技巧

### 技巧1：快速诊断AI问题

使用ECC的诊断命令：

```bash
# 检查安装健康度
ecc install --health

# 审计当前配置
ecc audit --config

# 测量Token消耗
ecc cost --session
```

### 技巧2：优化AI响应速度

1. **精简提示词**
   - 只提供必要信息
   - 使用缩写和代号
   - 避免重复说明

2. **选择合适模型**
   - 简单任务用轻量模型
   - 复杂任务才用最强模型
   - 根据错误率调整

3. **启用缓存**
   - 开启ECC的记忆功能
   - 复用成功的代码片段
   - 建立模式库

### 技巧3：安全使用AI

1. **启用AgentShield**
   ```bash
   ecc security --enable
   ```

2. **配置沙箱隔离**
   - 限制网络访问
   - 限制文件系统访问
   - 限制命令执行

3. **审计AI行为**
   - 记录所有AI输出
   - 定期审查日志
   - 设置告警机制

## 🔍 常见问题

### Q1: ECC和直接使用Claude Code有什么区别？

**回答：**
```
直接使用 → 需要手动管理配置
ECC使用 → 自动化管理，配置更优
```

**ECC的优势：**
- 开箱即用的最佳实践
- 自动化内存管理
- 持续学习和优化
- 丰富的Skills库
- 完整的安全防护

### Q2: ECC会显著增加成本吗？

**回答：**
```
初始成本：配置和学习（约1-2天）
长期收益：大幅降低Token消耗
```

**成本优化效果：**
- Token消耗减少30-50%
- AI交互次数减少40-60%
- 重复工作减少70-80%

### Q3: 如何在团队中推广ECC？

**建议步骤：**
1. **个人验证**（1-2周）
   - 在个人项目中试用
   - 记录效率和质量问题

2. **小团队试点**（2-4周）
   - 选择2-3人的团队
   - 收集反馈和建议

3. **全团队推广**（4-8周）
   - 制定推广计划
   - 培训团队成员
   - 建立支持机制

4. **持续优化**（持续）
   - 收集使用数据
   - 优化团队Skills
   - 分享成功案例

## 📚 推荐阅读顺序

### 必读资源（按优先级）

1. **优先级1 - 快速入门**
   - [ECC官方README](https://github.com/affaan-m/everything-claude-code)
   - [中文快速指南](README.zh-CN.md)

2. **优先级2 - 核心概念**
   - [简明指南](the-shortform-guide.md) - 30分钟阅读
   - [详细指南](the-longform-guide.md) - 2-3小时阅读

3. **优先级3 - 高级特性**
   - [安全指南](the-security-guide.md)
   - [跨平台架构](docs/architecture/cross-harness.md)

### 选读资源

**深度学习：**
- [Agent编排](docs/agents/orchestration.md)
- [性能优化](docs/performance/optimization.md)
- [测试策略](docs/testing/strategy.md)

**工具使用：**
- [命令行参考](COMMANDS-QUICK-REF.md)
- [安装指南](docs/installation/)
- [故障排除](TROUBLESHOOTING.md)

## 🎯 总结

### ECC核心价值

**对AI产品经理：**
1. ✅ 提升与AI的协作效率
2. ✅ 理解AI的技术边界
3. ✅ 推动团队的AI转型
4. ✅ 优化产品开发流程

**学习路径：**
```
第1周 → 配置和使用基础功能
第2-4周 → 掌握内存和Token优化
第1-3月 → 建立团队AI工作流
持续 → 优化和扩展
```

### 立即行动

1. **访问仓库**：`github.com/affaan-m/everything-claude-code`
2. **阅读README**：了解完整功能
3. **尝试安装**：体验基础配置
4. **选择Skills**：根据需求选择组件
5. **持续学习**：加入社区讨论

---

**记住：** ECC是一个持续演进的系统，每周都有更新。保持关注最新版本和社区动态！

**官方资源：**
- GitHub: github.com/affaan-m/everything-claude-code
- 讨论区: github.com/affaan-m/everything-claude-code/discussions
- 文档: github.com/affaan-m/everything-claude-code/tree/main/docs
