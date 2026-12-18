# 翻译与学习大纲编写规范

本目录收录 Anthropic 官方关于构建 AI Agent 的 20 篇工程文章。每篇文章目录下包含：

- `en.md`：从官方页面提取的英文原文（图片已本地化，视频保留官方链接）
- `zh.md`：逐段对照的中文翻译
- `outline.md`：面向学习者的中文学习大纲与要点
- `images/`：文中图片资源（视频不落盘，正文保留官方链接）

## 一、zh.md 翻译规范

### 必须遵守

1. **逐段对应，不增删内容。** 原文有几个段落、几个小节，译文就应有几个；不要合并、拆分或省略。不要写“以下省略”“详见原文”。
2. **完整保留 Markdown 结构。**
   - 标题层级（`#`、`##`、`###`）与原文一一对应，只翻译标题文字。
   - 列表、引用、表格、分隔线、加粗、斜体全部保留。
   - 表格的列数、行数、单元格对应关系不变。
   - 代码围栏数量与位置不变。
3. **不翻译以下内容：**
   - 代码块内的代码（注释如无把握也保持英文，避免破坏可运行性）。
   - URL、链接地址、图片路径（`images/...`）与外部视频链接。
   - HTML 标签与属性（如 `<sup>`、`<br>`、`<table>`）。
   - frontmatter 的键名、`source`、`published`。
   - 脚注标记 `[^1]` 及其编号。
4. **需要翻译的内容：** 正文、标题、图片 alt 文本、图片说明（figcaption）、表格单元格、脚注正文、frontmatter 的 `title` 与 `description`。
5. **frontmatter 格式：**

   ```yaml
   ---
   title: "中文标题"
   source: https://www.anthropic.com/research/...
   published: 2025-01-01
   description: "中文一句话摘要"
   ---
   ```

   保留原有四个键，不新增键。

6. **术语一致。** 首次出现可用“中文（English）”，后文用中文或约定译名。专有名词（Claude、Claude Code、MCP、RAG、BM25、Rust、Scion 等）保持原文。
7. **文风。** 准确、简洁、专业，避免机翻腔。英文长句可拆成中文短句，但不要改变论证关系（因果、转折、让步）。
8. **数字、单位、百分比、模型名、版本号**必须与原文一致。
9. **标题翻译**要像技术文章标题，不要逐字硬译。例如：
   - Building effective agents → 构建高效的智能体
   - Effective context engineering for AI agents → 面向 AI 智能体的有效上下文工程
   - Demystifying evals for AI agents → 揭开 AI 智能体评估的面纱

### 常见术语对照

| 英文 | 建议译法 |
| --- | --- |
| agent | 智能体 |
| agentic systems | 智能体系统 |
| workflow | 工作流 |
| harness | 运行框架（harness），首次出现后可直接用 harness |
| orchestrator | 编排器 |
| evaluator | 评估器 |
| prompt | 提示词 |
| prompt chaining | 提示链 |
| routing | 路由 |
| parallelization | 并行化 |
| context engineering | 上下文工程 |
| context window | 上下文窗口 |
| token | token |
| tool use | 工具使用 |
| tool schema | 工具 schema |
| RAG | RAG（检索增强生成） |
| chunk | 分块 |
| embedding | 嵌入 |
| retrieval | 检索 |
| sub-agent | 子智能体 |
| multi-agent | 多智能体 |
| eval / evaluation | 评估（eval） |
| grader | 评分器 |
| rubric | 评分细则 |
| trajectory | 轨迹 |
| sandbox | 沙箱 |
| sandboxing | 沙箱隔离 |
| blast radius | 爆炸半径 |
| permission prompt | 权限提示 |
| classifier | 分类器 |
| trusted virtual machine | 可信虚拟机 |
| confidential inference | 机密推理 |
| managed agents | 托管智能体 |
| source control | 源码管理 / 版本控制 |
| changeset | 变更集 |
| monorepo | 单体仓库 |
| code execution | 代码执行 |
| progressive disclosure | 渐进式披露 |
| initialization agent | 初始化智能体 |
| coding agent | 编码智能体 |
| planner / generator / evaluator | 规划器 / 生成器 / 评估器 |

### 完成前自检

- [ ] 英文原文的每个 `##` / `###` 标题在译文中都有对应标题。
- [ ] 代码围栏数量与原文一致（`grep -c '^```'` 对比）。
- [ ] 所有 `images/` 引用与外部视频链接原样保留。
- [ ] 没有整段残留英文（专有名词、代码、引用除外）。
- [ ] 表格行列数与原文一致。
- [ ] 脚注标记与脚注定义完整。

## 二、outline.md 学习大纲规范

每篇 `outline.md` 使用以下结构（约 1200–2500 字，按文章长度调整）：

```markdown
# 学习大纲：<中文标题>

> 原文：<source URL>
> 发表时间：<date>

## 一句话总结
用 2–3 句话说明这篇文章解决什么问题、给出什么方法、结论是什么。

## 为什么值得读
3–5 条，说明文章在 Agent 工程版图中的位置，以及它回答的关键问题。

## 核心概念
| 概念 | 含义 | 在文中的作用 |
| --- | --- | --- |
| ... | ... | ... |

## 文章结构脉络
1. **<小节标题>**：一句话概括该节论证。
2. ...

## 关键要点
按主题列出 8–15 条，每条 1–3 句。要具体，保留关键数字、对比、失败模式。

## 可落地的方法 / 检查清单
把文中的方法论转成可执行步骤或 checklist。

## 重要数据与结论
列出文中有说服力的数字、实验结果、成本/延迟对比；没有则写“本文无数值型结论”。

## 常见误区
3–5 条，指出读者容易误解或踩坑的地方。

## 与其他文章的关系
用相对链接指向本目录中的相关文章，例如：
- [构建高效的智能体](../01-building-effective-agents/outline.md)：...
只链接确实相关的 1–4 篇。

## 自测问题
5–8 个问题，覆盖概念、机制、取舍、应用。

## 延伸阅读
- 原文：<source URL>
- 文中提到的关键文档 / 论文 / 工具链接（挑 2–5 个）
```

要求：

- 大纲必须基于原文，不得加入原文没有的事实。
- 要点优先保留“机制、取舍、数字、反例”，少写空泛评价。
- 中文表达清晰，术语与 `zh.md` 保持一致。
- 不要复制大段原文；用自己的话概括。
