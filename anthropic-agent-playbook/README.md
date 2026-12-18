# Anthropic 智能体工程文章精读集

本目录收录 Anthropic 官方工程博客中关于 **如何构建 AI Agent** 的 20 篇核心文章，按「模式 → 工具 → 运行框架 → 安全 → 规模化」五个主题编排。

每篇文章包含三份文档：

| 文件 | 内容 |
| --- | --- |
| [`en.md`](01-patterns/01-building-effective-agents/en.md) | 英文原文，图片已本地化，正文离线可读；视频保留官方链接 |
| `zh.md` | 逐段中文翻译，保留原文结构、图表与代码 |
| `outline.md` | 学习大纲：一句话总结、核心概念、结构脉络、关键要点、落地清单、自测题 |

> 原文抓取时间：2026-12-18。文章观点与数据以 Anthropic 官方页面为准，页面链接见每篇 frontmatter 的 `source` 字段。

## 从这里开始

- **[学习大纲总览](学习大纲总览.md)** —— 七层知识地图、20 篇速览、跨文章十条原则、学习路线、关键数字与 20 道自测题。
- [翻译与学习大纲编写规范](TRANSLATION_GUIDE.md) —— 术语表、格式约定与质量检查清单。
- [文章来源与归档记录](SOURCES.md) —— 20 个原始短链、最终地址与本地目录对照。

## 目录总览

### 一、PATTERNS（模式）

| # | 中文标题 | 英文标题 | 文档 |
| --- | --- | --- | --- |
| 01 | 构建高效的智能体 | Building effective agents | [原文](01-patterns/01-building-effective-agents/en.md) · [译文](01-patterns/01-building-effective-agents/zh.md) · [大纲](01-patterns/01-building-effective-agents/outline.md) |
| 02 | 我们如何构建多智能体研究系统 | How we built our multi-agent research system | [原文](01-patterns/02-multi-agent-research-system/en.md) · [译文](01-patterns/02-multi-agent-research-system/zh.md) · [大纲](01-patterns/02-multi-agent-research-system/outline.md) |
| 03 | 面向 AI 智能体的有效上下文工程 | Effective context engineering for AI agents | [原文](01-patterns/03-context-engineering/en.md) · [译文](01-patterns/03-context-engineering/zh.md) · [大纲](01-patterns/03-context-engineering/outline.md) |
| 04 | 引入上下文检索（Contextual Retrieval） | Introducing Contextual Retrieval | [原文](01-patterns/04-contextual-retrieval/en.md) · [译文](01-patterns/04-contextual-retrieval/zh.md) · [大纲](01-patterns/04-contextual-retrieval/outline.md) |

### 二、TOOLS（工具）

| # | 中文标题 | 英文标题 | 文档 |
| --- | --- | --- | --- |
| 05 | 为智能体编写高效的工具——借助智能体之力 | Writing effective tools for agents — with agents | [原文](02-tools/05-writing-tools-for-agents/en.md) · [译文](02-tools/05-writing-tools-for-agents/zh.md) · [大纲](02-tools/05-writing-tools-for-agents/outline.md) |
| 06 | Claude 开发者平台推出高级工具使用功能 | Introducing advanced tool use on the Claude Developer Platform | [原文](02-tools/06-advanced-tool-use/en.md) · [译文](02-tools/06-advanced-tool-use/zh.md) · [大纲](02-tools/06-advanced-tool-use/outline.md) |
| 07 | MCP 代码执行：构建更高效的智能体 | Code execution with MCP: Building more efficient agents | [原文](02-tools/07-code-execution-with-mcp/en.md) · [译文](02-tools/07-code-execution-with-mcp/zh.md) · [大纲](02-tools/07-code-execution-with-mcp/outline.md) |
| 08 | 用 Agent Skills 为智能体装备真实世界所需的能力 | Equipping agents for the real world with Agent Skills | [原文](02-tools/08-agent-skills/en.md) · [译文](02-tools/08-agent-skills/zh.md) · [大纲](02-tools/08-agent-skills/outline.md) |

### 三、HARNESSES（运行框架）

| # | 中文标题 | 英文标题 | 文档 |
| --- | --- | --- | --- |
| 09 | 面向长时间运行智能体的高效运行框架 | Effective harnesses for long-running agents | [原文](03-harnesses/09-long-running-agent-harnesses/en.md) · [译文](03-harnesses/09-long-running-agent-harnesses/zh.md) · [大纲](03-harnesses/09-long-running-agent-harnesses/outline.md) |
| 10 | 面向长时间运行应用开发的运行框架设计 | Harness design for long-running application development | [原文](03-harnesses/10-harness-design-for-apps/en.md) · [译文](03-harnesses/10-harness-design-for-apps/zh.md) · [大纲](03-harnesses/10-harness-design-for-apps/outline.md) |
| 11 | 扩展托管智能体：将大脑与双手解耦 | Scaling Managed Agents: Decoupling the brain from the hands | [原文](03-harnesses/11-scaling-managed-agents/en.md) · [译文](03-harnesses/11-scaling-managed-agents/zh.md) · [大纲](03-harnesses/11-scaling-managed-agents/outline.md) |
| 12 | 揭开 AI 智能体评估的面纱 | Demystifying evals for AI agents | [原文](03-harnesses/12-demystifying-agent-evals/en.md) · [译文](03-harnesses/12-demystifying-agent-evals/zh.md) · [大纲](03-harnesses/12-demystifying-agent-evals/outline.md) |

### 四、SAFETY（安全）

| # | 中文标题 | 英文标题 | 文档 |
| --- | --- | --- | --- |
| 13 | 超越权限提示：让 Claude Code 更安全也更自主 | Beyond permission prompts: making Claude Code more secure and autonomous | [原文](04-safety/13-claude-code-sandboxing/en.md) · [译文](04-safety/13-claude-code-sandboxing/zh.md) · [大纲](04-safety/13-claude-code-sandboxing/outline.md) |
| 14 | 我们如何构建 Claude Code 的 auto 模式：一种更安全的跳过权限方式 | How we built Claude Code auto mode: a safer way to skip permissions | [原文](04-safety/14-claude-code-auto-mode/en.md) · [译文](04-safety/14-claude-code-auto-mode/zh.md) · [大纲](04-safety/14-claude-code-auto-mode/outline.md) |
| 15 | 我们如何在各个产品中约束 Claude | How we contain Claude across products | [原文](04-safety/15-how-we-contain-claude/en.md) · [译文](04-safety/15-how-we-contain-claude/zh.md) · [大纲](04-safety/15-how-we-contain-claude/outline.md) |
| 16 | 基于可信虚拟机的机密推理 | Confidential Inference via Trusted Virtual Machines | [原文](04-safety/16-confidential-inference/en.md) · [译文](04-safety/16-confidential-inference/zh.md) · [大纲](04-safety/16-confidential-inference/outline.md) |

### 五、AT SCALE（大规模）

| # | 中文标题 | 英文标题 | 文档 |
| --- | --- | --- | --- |
| 17 | 量化智能体编码评估中的基础设施噪声 | Quantifying infrastructure noise in agentic coding evals | [原文](05-at-scale/17-infrastructure-noise-in-evals/en.md) · [译文](05-at-scale/17-infrastructure-noise-in-evals/zh.md) · [大纲](05-at-scale/17-infrastructure-noise-in-evals/outline.md) |
| 18 | 用一组并行 Claude 打造 C 编译器 | Building a C compiler with a team of parallel Claudes | [原文](05-at-scale/18-16-claudes-c-compiler/en.md) · [译文](05-at-scale/18-16-claudes-c-compiler/zh.md) · [大纲](05-at-scale/18-16-claudes-c-compiler/outline.md) |
| 19 | 将我们的 Messages API 迁移到 Rust | Migrating our Messages API to Rust | [原文](05-at-scale/19-migrating-messages-api-to-rust/en.md) · [译文](05-at-scale/19-migrating-messages-api-to-rust/zh.md) · [大纲](05-at-scale/19-migrating-messages-api-to-rust/outline.md) |
| 20 | 在 Anthropic 重新设计源码管理 | Redesigning source control at Anthropic | [原文](05-at-scale/20-redesigning-source-control/en.md) · [译文](05-at-scale/20-redesigning-source-control/zh.md) · [大纲](05-at-scale/20-redesigning-source-control/outline.md) |

## 建议阅读顺序

### 路线 A：从零建立 Agent 心智模型（约 1 周）

1. **01 构建高效的智能体** —— 先分清 workflow 与 agent，掌握五种工作流模式。
2. **03 上下文工程** —— 理解上下文窗口是稀缺资源，学会压缩、笔记与子智能体。
3. **05 编写高效工具** —— 工具是 Agent 与世界的接口，先学会设计接口。
4. **12 智能体评估** —— 没有评估就没有迭代，建立评分器与轨迹思维。
5. **09 长时运行 harness** —— 把单次任务扩展成跨会话的工程系统。

### 路线 B：构建生产级 Agent 系统（约 2 周）

1. 01 → 03 → 04（RAG 基础）
2. 05 → 06 → 07 → 08（工具、代码执行、Skills）
3. 09 → 10 → 11（harness 设计与托管）
4. 12 → 17（评估与基础设施噪声）
5. 13 → 14 → 15 → 16（安全与隔离）

### 路线 C：多智能体与规模化（专题）

1. 02 多智能体研究系统
2. 09 / 10 长时运行与规划者-构建者-批评者循环
3. 18 并行 Claude 构建 C 编译器
4. 19 用 Agent 团队迁移 API
5. 20 面向 Agent 的源码管理

## 文档约定

- 英文原文中的 `[^n]` 为脚注标记，脚注定义附在文末。
- 图片保存在各文章目录的 `images/`，Markdown 中使用相对路径引用；视频体积较大，不纳入仓库，正文以官方 MP4 链接给出。
- 译文尽量保留原文的段落、标题、表格、代码与链接；代码本身不翻译。
- 各篇 `outline.md` 末尾的「与其他文章的关系」使用相对链接，便于在目录内跳转。
