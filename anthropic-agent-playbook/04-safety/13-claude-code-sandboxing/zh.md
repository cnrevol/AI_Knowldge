---
title: "超越权限提示：让 Claude Code 更安全也更自主"
source: https://www.anthropic.com/research/claude-code-sandboxing
published: 2025-10-20
description: "了解 Claude Code 中的沙箱隔离如何通过文件系统隔离与网络隔离保护开发者、减少权限提示，并提升自主性。"
---
# 超越权限提示：让 Claude Code 更安全也更自主

![超越权限提示：让 Claude Code 更安全也更自主](images/cover.jpg)

在 [Claude Code](https://www.claude.com/product/claude-code) 中，Claude 与你一起编写、测试和调试代码，浏览你的代码库、编辑多个文件、运行命令来验证自己的工作。让 Claude 拥有如此程度的代码库和文件访问权限可能带来风险，在提示词注入（prompt injection）的情况下尤其如此。

为了帮助应对这一问题，我们在 Claude Code 中推出了两个构建在沙箱隔离之上的新特性，它们都旨在为开发者提供一个更安全的工作环境，同时让 Claude 能够更自主地运行、面临更少的权限提示。在内部使用中，我们发现沙箱隔离能安全地将权限提示减少 84%。通过划定 Claude 可以自由工作的固定边界，这些特性同时提升了安全性与自主性。

## 让 Claude Code 的用户保持安全

Claude Code 采用基于权限的模型：默认情况下它是只读的，也就是说在做出任何修改或运行任何命令之前，它都会请求许可。这里有一些例外：我们会自动放行 echo、cat 之类的安全命令，但大多数操作仍需要明确批准。

不断点击"批准"会拖慢开发周期，还可能导致"批准疲劳"（approval fatigue）——用户可能不再仔细查看自己批准的究竟是什么，反而让开发变得更不安全。

为了解决这个问题，我们为 Claude Code 推出了沙箱隔离。

## 沙箱隔离：一种更安全也更自主的方式

沙箱隔离预先划定边界，让 Claude 可以在其中更自由地工作，而不必为每个动作逐一请求许可。启用沙箱隔离后，你面临的权限提示会大幅减少，安全性也会提升。

我们的沙箱隔离方案构建在操作系统级特性之上，实现了两道边界：

1.  **文件系统隔离**，确保 Claude 只能访问或修改特定目录。这在防止被提示词注入的 Claude 修改敏感系统文件方面尤为重要。
2.  **网络隔离**，确保 Claude 只能连接到获准的服务器。这可以防止被提示词注入的 Claude 泄露敏感信息或下载恶意软件。

值得注意的是，有效的沙箱隔离需要*同时具备*文件系统隔离和网络隔离。没有网络隔离，被攻陷的智能体可能把 SSH 密钥之类的敏感文件外传；没有文件系统隔离，被攻陷的智能体可以轻易逃出沙箱并获得网络访问权限。正是通过同时使用这两种技术，我们才能为 Claude Code 用户提供更安全、更快速的智能体体验。

### Claude Code 中的两个沙箱隔离新特性

#### 沙箱化的 bash 工具：无需权限提示的安全 bash 执行

我们正在引入[一个新的沙箱运行时](https://docs.claude.com/en/docs/claude-code/sandboxing)，目前以研究预览版（beta）形式提供。它可以让你精确定义智能体能访问哪些目录和网络主机，而无须承担启动和管理容器的开销。它可用于对任意进程、智能体和 MCP 服务器进行沙箱隔离。它也以[开源研究预览版](https://github.com/anthropic-experimental/sandbox-runtime)的形式提供。

在 Claude Code 中，我们用这个运行时对 bash 工具进行沙箱隔离，让 Claude 可以在你设定的限制范围内运行命令。在安全的沙箱内，Claude 可以更自主地运行、安全地执行命令而无需权限提示。如果 Claude 试图访问沙箱*之外*的东西，你会立即收到通知，并可以选择是否允许。

我们将其构建在操作系统级原语之上，例如 [Linux bubblewrap](https://github.com/containers/bubblewrap) 和 macOS 的 seatbelt，以便在操作系统层面实施这些限制。它们不仅覆盖 Claude Code 的直接交互，还覆盖由命令派生的任何脚本、程序或子进程。如上所述，这个沙箱同时强制执行：

1.  **文件系统隔离**，允许对当前工作目录进行读写，但阻止修改该目录之外的任何文件。
2.  **网络隔离**，只允许通过一个连接到沙箱外部代理服务器的 Unix domain socket 访问互联网。这个代理服务器对进程可以连接的域名实施限制，并在出现新请求的域名时处理用户确认。如果你希望获得更高的安全性，我们还支持自定义这个代理，以便对出站流量实施任意规则。

这两个组件都是可配置的：你可以轻松选择允许或禁止特定的文件路径或域名。

![这张图片展示了 Claude Code 中沙箱隔离的工作方式。](images/fig-01.png)

*Claude Code 的沙箱隔离架构通过文件系统控制和网络控制隔离代码执行，自动放行安全操作、阻止恶意操作，仅在必要时请求权限。*

沙箱隔离确保即使提示词注入成功，它也被完全隔离，无法影响用户的整体安全。这样，即使 Claude Code 被攻陷，它也偷不走你的 SSH 密钥，也无法回连到攻击者的服务器。

要开始使用这个特性，请在 Claude Code 中运行 /sandbox，并查看关于我们安全模型的[更多技术细节](https://docs.claude.com/en/docs/claude-code/sandboxing)。

为了让其他团队更容易构建更安全的智能体，我们已将这个特性[开源](https://github.com/anthropic-experimental/sandbox-runtime)。我们相信其他团队也应该考虑为他们的智能体采用这项技术，以增强智能体的安全态势。

#### Claude Code on the web：在云端安全地运行 Claude Code

今天，我们还发布了 [Claude Code on the web](https://docs.claude.com/en/docs/claude-code/claude-code-on-the-web)，让用户可以在云端的一个隔离沙箱中运行 Claude Code。Claude Code on the web 将每个 Claude Code 会话放在一个隔离的沙箱中执行，使其能够以安全的方式完全访问自己的服务器。我们这样设计沙箱，是为了确保敏感凭证（例如 git 凭证或签名密钥）永远不会和 Claude Code 一起处于沙箱内。这样，即使沙箱中运行的代码被攻陷，用户也不会受到进一步伤害。

Claude Code on the web 使用一个自定义代理服务，透明地处理所有 git 交互。在沙箱内，git 客户端使用一个专门构建的限定范围凭证（scoped credential）向这个服务认证。代理会验证这个凭证以及 git 交互的内容（例如确保它只推送到已配置的分支），然后附加正确的认证令牌，再将请求发送到 GitHub。

![这张示意图展示了 Claude Code on the web 如何使用自定义代理处理所有 git 交互。](images/fig-02.png)

*Claude Code 的 Git 集成将命令路由经过一个安全代理，由其验证认证令牌、分支名称和仓库目的地——既支持安全的版本控制工作流，又防止未经授权的推送。*

## 开始使用

我们的新沙箱化 bash 工具和 Claude Code on the web 为使用 Claude 进行工程工作的开发者在安全性和生产力两方面都带来了显著提升。

要开始使用这些工具：

1.  在 Claude 中运行 \`/sandbox\`，并查看关于如何配置此沙箱的[我们的文档](https://docs.claude.com/en/docs/claude-code/sandboxing)。
2.  前往 [claude.com/code](http://claude.ai/code) 体验 Claude Code on the web。

或者，如果你正在构建自己的智能体，可以查看我们[开源的沙箱隔离代码](https://github.com/anthropic-experimental/sandbox-runtime)，并考虑将其集成到你的工作中。我们期待看到你构建的成果。

要进一步了解 Claude Code on the web，请阅读我们的[发布博客文章](https://www.anthropic.com/news/claude-code-on-the-web)。
