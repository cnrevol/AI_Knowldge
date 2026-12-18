---
title: "面向长时间运行智能体的高效运行框架"
source: https://www.anthropic.com/research/effective-harnesses-for-long-running-agents
published: 2025-11-26
description: "初始化智能体与增量式编码智能体如何帮助 Claude Agent SDK 在多个上下文窗口之间稳步推进工作。"
---
# 面向长时间运行智能体的高效运行框架

随着 AI 智能体的能力越来越强，开发者越来越多地让它们承担需要数小时甚至数天才能完成的复杂任务。然而，如何让智能体在多个上下文窗口之间保持一致的推进节奏，仍然是一个悬而未决的问题。

长时间运行智能体的核心挑战在于：它们必须在离散的会话中工作，而每个新会话开始时对之前发生的事情毫无记忆。想象一个软件项目由轮班的工程师团队负责，每位新到岗的工程师对上一班发生了什么毫无记忆。由于上下文窗口是有限的，而大多数复杂项目无法在单个窗口内完成，智能体需要一种方法来弥合编码会话之间的断层。

我们开发了一套双管齐下的解决方案，使 [Claude Agent SDK](https://platform.claude.com/docs/en/agent-sdk/overview) 能够在多个上下文窗口之间高效工作：一个**初始化智能体（initializer agent）**负责在首次运行时搭建环境，一个**编码智能体（coding agent）**负责在每个会话中推进增量进展，同时为下一个会话留下清晰的产物。你可以在配套的 [quickstart](https://github.com/anthropics/claude-quickstarts/tree/main/autonomous-coding) 中找到代码示例。

## 长时间运行智能体的问题

Claude Agent SDK 是一个强大且通用的智能体运行框架（harness），擅长编码以及其他需要模型使用工具来收集上下文、规划和执行的任务。它具备上下文管理能力，例如压缩（compaction），使智能体能够在不耗尽上下文窗口的情况下持续处理任务。理论上，在这种配置下，智能体应当可以在任意长的时间内持续做有意义的工作。

然而，压缩并不足够。开箱即用时，即使是 Opus 4.5 这样的前沿编码模型，在 Claude Agent SDK 中跨多个上下文窗口循环运行，如果只给一个高层级的提示词（比如“做一个 [claude.ai](http://claude.ai) 的克隆”），也无法构建出生产级质量的 Web 应用。

Claude 的失败表现为两种模式。第一，智能体倾向于一次做太多事情——本质上是在试图一次性（one-shot）完成整个应用。这常常导致模型在实现过程中耗尽上下文，下一个会话只能面对一个实现了一半且没有任何文档记录的特性。智能体随后只能猜测之前发生了什么，并花费大量时间让基础应用重新跑起来。即使有压缩，这种情况也会发生，因为压缩并不总能把清晰无误的指令传递给下一个智能体。

第二种失败模式往往出现在项目后期。在部分特性已经构建完成之后，后续的智能体实例会环顾四周，看到已经取得的进展，然后宣布任务完成。

这将问题分解为两个部分。第一，我们需要搭建一个初始环境，为给定提示词所要求的*所有*特性奠定基础，让智能体得以一步一步、一个特性一个特性地推进。第二，我们应提示每个智能体朝目标做出增量进展，同时在会话结束时让环境保持“干净状态”。所谓“干净状态”，是指那种适合合并到主分支的代码：没有重大 bug，代码整洁且文档完善，总体而言，开发者可以轻松开始一个新特性的开发，而无需先清理不相干的烂摊子。

在内部实验中，我们用一套两部分的方案解决了这些问题：

1.  初始化智能体：第一个智能体会话使用一个专门的提示词，要求模型搭建初始环境：一个 `init.sh` 脚本、一个记录智能体工作日志的 claude-progress.txt 文件，以及一个展示新增文件的初始 git 提交。
2.  编码智能体：后续每个会话都要求模型做出增量进展，然后留下结构化的更新。[^1]

这里的关键洞察是找到一种方法，让智能体在以全新上下文窗口启动时能够快速理解工作状态，这通过 claude-progress.txt 文件加上 git 历史来实现。这些做法的灵感来自高效软件工程师日常工作中的做法。

## 环境管理

在更新后的 [Claude 4 提示词指南](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/claude-4-best-practices#multi-context-window-workflows)中，我们分享了多上下文窗口工作流的一些最佳实践，包括一种“为第一个上下文窗口使用不同提示词”的运行框架结构。这个“不同的提示词”要求初始化智能体搭建环境，纳入未来编码智能体高效工作所需的全部上下文。在这里，我们深入探讨这种环境的几个关键组成部分。

### 特性列表

为了解决智能体试图一次性完成整个应用、或过早认为项目已完成的问题，我们提示初始化智能体编写一份全面的特性需求文件，对用户的初始提示词进行展开。在 [claude.ai](http://claude.ai) 克隆的例子中，这意味着超过 200 个特性，例如“用户可以打开一个新聊天、输入查询、按下回车并看到 AI 回复”。这些特性最初都被标记为“未通过（failing）”，这样后续的编码智能体就有一个清晰的纲要，知道完整功能是什么样子。

```
{
    "category": "functional",
    "description": "New chat button creates a fresh conversation",
    "steps": [
      "Navigate to main interface",
      "Click the 'New Chat' button",
      "Verify a new conversation is created",
      "Check that chat area shows welcome state",
      "Verify conversation appears in sidebar"
    ],
    "passes": false
  }
```

我们提示编码智能体只能通过修改 passes 字段的状态来编辑这个文件，并使用措辞强硬的指令，例如“删除或修改测试是不可接受的，因为这可能导致功能缺失或存在缺陷”。经过一些实验，我们最终选择用 JSON 来实现，因为与 Markdown 文件相比，模型更不容易不当修改或覆盖 JSON 文件。

### 增量进展

有了这个初始环境脚手架，编码智能体的下一次迭代就被要求每次只处理一个特性。事实证明，这种增量方式对于解决智能体一次做太多事情的倾向至关重要。

一旦采用增量方式工作，模型在修改代码之后让环境保持干净状态仍然至关重要。在实验中，我们发现引导这种行为的最佳方式是：要求模型将进度提交到 git 并附上描述性的提交信息，同时把进度摘要写入一个进度文件。这使模型能够利用 git 回滚糟糕的代码改动，恢复代码库的可用状态。

这些做法也提升了效率，因为智能体不再需要猜测之前发生了什么、也不必把时间花在让基础应用重新跑起来上。

### 测试

我们观察到的最后一个主要失败模式，是 Claude 倾向于在没有充分测试的情况下就把某个特性标记为完成。在没有明确提示的情况下，Claude 往往会修改代码，甚至用单元测试或针对开发服务器的 `curl` 命令做测试，但无法识别该特性在端到端层面并不工作。

在构建 Web 应用的场景中，一旦明确提示 Claude 使用浏览器自动化工具、像真实人类用户那样进行全部测试，它在端到端验证特性方面表现得相当出色。

![Claude 通过 Puppeteer MCP 服务器测试 claude.ai 克隆时截取的屏幕截图。](images/fig-01.gif)

*Claude 通过 Puppeteer MCP 服务器测试 claude.ai 克隆时截取的屏幕截图。*

为 Claude 提供这类测试工具显著提升了性能，因为智能体能够发现并修复仅从代码本身不易察觉的 bug。

一些问题依然存在，例如 Claude 的视觉能力以及浏览器自动化工具的局限，使其难以识别每一类 bug。例如，Claude 无法通过 Puppeteer MCP 看到浏览器原生的弹窗（alert modal），依赖这类弹窗的特性因此往往存在更多 bug。

## 快速进入状态

有了以上全部要素，每个编码智能体都会被提示执行一系列步骤来熟悉情况，其中一些相当基础但仍然有帮助：

1.  *运行 `pwd` 查看你正在工作的目录。你只能编辑该目录下的文件。*
2.  *阅读 git 日志和进度文件，了解最近在做的工作。*
3.  *阅读特性列表文件，选择尚未完成的最高优先级特性来处理。*

这种方式在每个会话中为 Claude 节省了一些 token，因为它不必自己摸索如何测试代码。让初始化智能体编写一个能够运行开发服务器的 init.sh 脚本也很有帮助，之后在实现新特性之前先跑一遍基本的端到端测试。

在 claude.ai 克隆的例子中，这意味着智能体总是会启动本地开发服务器，并使用 Puppeteer MCP 新建一个聊天、发送一条消息、接收一条回复。这确保 Claude 能够快速识别应用是否被遗留在了损坏状态，并立即修复已有的 bug。如果智能体直接开始实现新特性，问题很可能会变得更糟。

基于以上这些，一个典型的会话以如下助手消息开始：

```
[Assistant] I'll start by getting my bearings and understanding the current state of the project.
[Tool Use] <bash - pwd>
[Tool Use] <read - claude-progress.txt>
[Tool Use] <read - feature_list.json>
[Assistant] Let me check the git log to see recent work.
[Tool Use] <bash - git log --oneline -20>
[Assistant] Now let me check if there's an init.sh script to restart the servers.
<Starts the development server>
[Assistant] Excellent! Now let me navigate to the application and verify that some fundamental features are still working.
<Tests basic functionality>
[Assistant] Based on my verification testing, I can see that the fundamental functionality is working well. The core chat features, theme switching, conversation loading, and error handling are all functioning correctly. Now let me review the tests.json file more comprehensively to understand what needs to be implemented next.
<Starts work on a new feature>
```

## 智能体失败模式与解决方案

| **问题** | **初始化智能体的行为** | **编码智能体的行为** |
| --- | --- | --- |
| Claude 过早宣布整个项目大功告成。 | 搭建特性列表文件：基于输入规格，建立一份包含端到端特性描述列表的结构化 JSON 文件。 | 在会话开始时阅读特性列表文件。选择单个特性开始处理。 |
| Claude 把环境留在存在 bug 或进度未记录的状态。 | 写入初始 git 仓库和进度笔记文件。 | 会话开始时阅读进度笔记文件和 git 提交日志，并在开发服务器上运行基础测试以捕捉未记录的 bug。会话结束时写一个 git 提交和进度更新。 |
| Claude 过早将特性标记为完成。 | 搭建特性列表文件。 | 自行验证所有特性。只有在仔细测试之后才将特性标记为“通过”。 |
| Claude 不得不花时间弄清如何运行应用。 | 编写一个可以运行开发服务器的 `init.sh` 脚本。 | 会话开始时阅读 `init.sh`。 |

总结长时间运行 AI 智能体的四种常见失败模式及解决方案。

## 未来工作

本研究展示了长时间运行智能体运行框架中的一组可行解法，使模型能够在多个上下文窗口之间推进增量进展。不过，仍然存在悬而未决的问题。

最值得注意的是，我们仍不清楚单一通用编码智能体是否在各种场景下表现最佳，还是通过多智能体架构可以获得更好的性能。合理的推测是，专门的智能体（例如测试智能体、质量保证智能体或代码清理智能体）或许能在软件开发周期的各项子任务上做得更好。

此外，本演示是针对全栈 Web 应用开发优化的。未来的方向是将这些发现推广到其他领域。这些经验中的部分或全部，很可能同样适用于诸如科学研究或金融建模等场景所需的长时间运行智能体任务。

[^1]: 我们在此语境中将它们称为不同的智能体，仅仅是因为它们的初始用户提示词不同。系统提示词、工具集合以及整体智能体运行框架在其他方面完全一致。
