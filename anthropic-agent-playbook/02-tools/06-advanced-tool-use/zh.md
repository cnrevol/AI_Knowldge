---
title: "Claude 开发者平台推出高级工具使用功能"
source: https://www.anthropic.com/research/advanced-tool-use
published: 2025-11-24
description: "Claude 现在可以动态地发现、学习和执行工具，让智能体得以在现实世界中采取行动。以下是具体做法。"
---
# Claude 开发者平台推出高级工具使用功能

![Claude 开发者平台推出高级工具使用功能](images/cover.jpg)

AI 智能体的未来，是模型在成百上千个工具之间无缝协作。一个集成 git 操作、文件处理、包管理器、测试框架和部署流水线的 IDE 助手。一个同时连接 Slack、GitHub、Google Drive、Jira、公司数据库以及数十个 MCP 服务器的运营协调器。

要[构建高效的智能体](https://www.anthropic.com/research/building-effective-agents)，就需要让它们能够使用不受限制的工具库，而不必预先把每个工具定义都塞进上下文。我们关于[MCP 代码执行](https://www.anthropic.com/engineering/code-execution-with-mcp)的博客文章讨论过，工具结果和定义有时会在智能体读取请求之前就消耗掉 50,000+ 个 token。智能体应当按需发现和加载工具，只保留与当前任务相关的内容。

智能体还需要能够从代码中调用工具。使用自然语言工具调用时，每次调用都需要一次完整的推理过程，而中间结果无论有用与否都会在上下文中不断堆积。代码天生适合表达编排逻辑，例如循环、条件判断和数据转换。智能体需要能够根据手头任务在代码执行与推理之间灵活选择。

智能体还需要从示例中学习正确的工具用法，而不只是依赖 schema 定义。JSON schema 定义了结构上什么是合法的，却无法表达使用模式：何时应包含可选参数、哪些参数组合是合理的、你的 API 期望什么样的约定。

今天，我们发布三项让这一切成为可能的功能：

-   **工具搜索工具（Tool Search Tool）**，允许 Claude 通过搜索工具来访问数千个工具，而不消耗其上下文窗口
-   **程序化工具调用（Programmatic Tool Calling）**，允许 Claude 在代码执行环境中调用工具，从而降低对模型上下文窗口的影响
-   **工具使用示例（Tool Use Examples）**，为演示如何高效使用某个工具提供了通用标准

在内部测试中，我们发现这些功能帮助我们构建了用传统工具使用模式无法实现的东西。例如，**[Claude for Excel](https://www.claude.com/claude-for-excel)** 使用程序化工具调用读取和修改包含数千行的电子表格，而不会让模型的上下文窗口过载。

基于我们的经验，我们相信这些功能将为你在 Claude 之上构建的东西打开新的可能。

[▶ 在 YouTube 上观看视频](https://www.youtube.com/watch?v=2MJDdzSXL74)

## 工具搜索工具（Tool Search Tool）

### 挑战

MCP 工具定义提供了重要的上下文，但随着接入的服务器越来越多，这些 token 会不断累积。考虑一个五服务器的配置：

-   GitHub：35 个工具（约 26K token）
-   Slack：11 个工具（约 21K token）
-   Sentry：5 个工具（约 3K token）
-   Grafana：5 个工具（约 3K token）
-   Splunk：2 个工具（约 2K token）

也就是说，对话还没开始，58 个工具就已经消耗了大约 55K token。再加上 Jira 之类的服务器（仅它一个就要用约 17K token），你很快就会逼近 100K+ token 的开销。在 Anthropic，我们见过工具定义在优化前消耗掉 134K token 的情况。

但 token 成本并不是唯一的问题。最常见的失败是选错工具和参数错误，尤其是当工具名称相近的时候，比如 `notification-send-user` 与 `notification-send-channel`。

### 我们的解决方案

工具搜索工具不再预先加载全部工具定义，而是按需发现工具。Claude 只会看到当前任务真正需要的工具。

![工具搜索工具示意图](images/fig-02.png)

*与 Claude 传统方法保留 122,800 token 相比，工具搜索工具保留了 191,300 token 的上下文。*

传统方法：

-   所有工具定义预先加载（50+ 个 MCP 工具约 72K token）
-   对话历史和系统提示词争夺剩余空间
-   任何工作开始之前的总上下文消耗：约 77K token

使用工具搜索工具：

-   只有工具搜索工具本身预先加载（约 500 token）
-   工具按需发现（3-5 个相关工具，约 3K token）
-   总上下文消耗：约 8.7K token，保留了 95% 的上下文窗口

这在保持访问完整工具库的同时，将 token 用量降低了 85%。内部测试显示，在处理大型工具库时，MCP 评估的准确率有显著提升。启用工具搜索工具后，Opus 4 从 49% 提升到 74%，Opus 4.5 从 79.5% 提升到 88.1%。

### 工具搜索工具的工作原理

工具搜索工具让 Claude 能够动态发现工具，而不是预先加载所有定义。你把全部工具定义提供给 API，但用 `defer_loading: true` 标记工具，使其可被按需发现。被延迟加载的工具最初不会进入 Claude 的上下文。Claude 只会看到工具搜索工具本身，以及任何 `defer_loading: false` 的工具（你最关键、最常用的工具）。

当 Claude 需要特定能力时，它会搜索相关工具。工具搜索工具返回匹配工具的引用，这些引用随后在 Claude 的上下文中展开为完整定义。

例如，如果 Claude 需要与 GitHub 交互，它会搜索 "github"，于是只有 `github.createPullRequest` 和 `github.listIssues` 被加载——而不是来自 Slack、Jira 和 Google Drive 的其他 50+ 个工具。

这样一来，Claude 可以访问你的完整工具库，却只需为实际用到的工具支付 token 成本。

**提示词缓存说明：** 工具搜索工具不会破坏提示词缓存（prompt caching），因为被延迟加载的工具完全不会出现在初始提示词中。它们只在 Claude 搜索之后才被加入上下文，因此你的系统提示词和核心工具定义仍然可被缓存。

**实现：**

```
{
  "tools": [
    // Include a tool search tool (regex, BM25, or custom)
    {"type": "tool_search_tool_regex_20251119", "name": "tool_search_tool_regex"},

    // Mark tools for on-demand discovery
    {
      "name": "github.createPullRequest",
      "description": "Create a pull request",
      "input_schema": {...},
      "defer_loading": true
    }
    // ... hundreds more deferred tools with defer_loading: true
  ]
}
```

对于 MCP 服务器，你可以延迟加载整个服务器，同时让少数高频工具保持加载状态：

```
{
  "type": "mcp_toolset",
  "mcp_server_name": "google-drive",
  "default_config": {"defer_loading": true}, # defer loading the entire server
  "configs": {
    "search_files": {
"defer_loading": false
    }  // Keep most used tool loaded
  }
}
```

Claude 开发者平台开箱即用地提供了基于正则和基于 BM25 的搜索工具，但你也可以使用嵌入或其他策略实现自定义搜索工具。

### 何时使用工具搜索工具

和任何架构决策一样，启用工具搜索工具需要权衡取舍。该功能会在工具调用之前增加一个搜索步骤，因此当上下文节省和准确率提升超过额外延迟时，它的投资回报率最高。

**适合使用的情形：**

-   工具定义消耗超过 10K token
-   遇到工具选择准确率问题
-   构建带有多个服务器的 MCP 驱动系统
-   可用工具达到 10 个以上

**收益较小的情形：**

-   工具库很小（少于 10 个工具）
-   每次会话都会频繁用到所有工具
-   工具定义很紧凑

## 程序化工具调用（Programmatic Tool Calling）

### 挑战

随着工作流变得越来越复杂，传统的工具调用会带来两个根本性问题：

-   **中间结果污染上下文**：当 Claude 分析一个 10MB 的日志文件以查找错误模式时，整个文件都会进入它的上下文窗口，尽管 Claude 只需要一份错误频率的摘要。当跨多张表获取客户数据时，每条记录都会不管相不相关地在上下文中累积。这些中间结果会消耗大量 token 预算，并可能把重要信息完全挤出上下文窗口。
-   **推理开销与人工综合**：每次工具调用都需要一次完整的模型推理。收到结果后，Claude 必须"肉眼审查"数据以提取相关信息、推理各部分如何拼合、决定下一步做什么——全部通过自然语言处理完成。一个五工具的工作流意味着五次推理过程，外加 Claude 解析每个结果、比较数值、综合结论。这既缓慢又容易出错。

### 我们的解决方案

程序化工具调用让 Claude 能够通过代码而非一次次的 API 往返来编排工具。不再是 Claude 每次请求一个工具、每个结果都返回到它的上下文，而是由 Claude 编写代码来调用多个工具、处理它们的输出，并控制哪些信息真正进入它的上下文窗口。

Claude 擅长编写代码。让它用 Python 而不是自然语言工具调用来表达编排逻辑，你可以获得更可靠、更精确的控制流。循环、条件判断、数据转换和错误处理都在代码中显式存在，而不是隐含在 Claude 的推理里。

#### 示例：预算合规检查

考虑一个常见的业务任务："哪些团队成员超出了他们的 Q3 差旅预算？"

你有三个可用工具：

-   `get_team_members(department)` - 返回团队成员列表，含 ID 和级别
-   `get_expenses(user_id, quarter)` - 返回某个用户的费用明细条目
-   `get_budget_by_level(level)` - 返回某个员工级别的预算上限

**传统方法**：

-   获取团队成员 → 20 人
-   为每个人获取其 Q3 费用 → 20 次工具调用，每次返回 50-100 条明细（机票、酒店、餐饮、收据）
-   按员工级别获取预算上限
-   这些全部进入 Claude 的上下文：2,000+ 条费用明细（50 KB+）
-   Claude 手工汇总每个人的费用、查找其预算、比较费用与预算上限
-   更多与模型的往返，显著的上下文消耗

**使用程序化工具调用**：

不再是每个工具结果都返回给 Claude，而是由 Claude 编写一个 Python 脚本来编排整个工作流。脚本在代码执行工具（一个沙箱环境）中运行，当需要你的工具返回结果时会暂停。当你通过 API 返回工具结果时，它们由脚本处理，而不是被模型消费。脚本继续执行，Claude 只看到最终输出。

![程序化工具调用流程](images/fig-03.png)

*程序化工具调用让 Claude 能够通过代码而非一次次的 API 往返来编排工具，并支持并行工具执行。*

以下是 Claude 为预算合规任务编写的编排代码：

```
team = await get_team_members("engineering")

# Fetch budgets for each unique level
levels = list(set(m["level"] for m in team))
budget_results = await asyncio.gather(*[
    get_budget_by_level(level) for level in levels
])

# Create a lookup dictionary: {"junior": budget1, "senior": budget2, ...}
budgets = {level: budget for level, budget in zip(levels, budget_results)}

# Fetch all expenses in parallel
expenses = await asyncio.gather(*[
    get_expenses(m["id"], "Q3") for m in team
])

# Find employees who exceeded their travel budget
exceeded = []
for member, exp in zip(team, expenses):
    budget = budgets[member["level"]]
    total = sum(e["amount"] for e in exp)
    if total > budget["travel_limit"]:
        exceeded.append({
            "name": member["name"],
            "spent": total,
            "limit": budget["travel_limit"]
        })

print(json.dumps(exceeded))
```

Claude 的上下文只接收最终结果：超出预算的那两三个人。2,000+ 条明细、中间汇总和预算查询都不会影响 Claude 的上下文，将消耗从 200KB 的原始费用数据降低到仅 1KB 的结果。

效率提升是可观的：

-   **Token 节省**：通过让中间结果不进入 Claude 的上下文，程序化工具调用大幅降低了 token 消耗。在复杂研究任务上，平均用量从 43,588 降至 27,297 个 token，减少 37%。
-   **延迟降低**：每次 API 往返都需要模型推理（数百毫秒到数秒）。当 Claude 在单个代码块中编排 20+ 次工具调用时，你就省去了 19+ 次推理过程。API 会处理工具执行，不必每次都返回模型。
-   **准确率提升**：通过编写显式的编排逻辑，Claude 比用自然语言同时应对多个工具结果时犯的错误更少。内部知识检索从 25.6% 提升到 28.5%；[GIA 基准](https://arxiv.org/abs/2311.12983)从 46.5% 提升到 51.2%。

生产环境中的工作流涉及杂乱的数据、条件逻辑和需要规模化运行的操作。程序化工具调用让 Claude 以程序化的方式处理这种复杂性，同时把注意力放在可行动的结果上，而非原始数据处理上。

### 程序化工具调用的工作原理

#### 1\. 把工具标记为可从代码调用

将 code\_execution 加入 tools，并设置 allowed\_callers，让工具选择加入程序化执行：

```
{
  "tools": [
    {
      "type": "code_execution_20250825",
      "name": "code_execution"
    },
    {
      "name": "get_team_members",
      "description": "Get all members of a department...",
      "input_schema": {...},
      "allowed_callers": ["code_execution_20250825"] # opt-in to programmatic tool calling
    },
    {
      "name": "get_expenses",
 	...
    },
    {
      "name": "get_budget_by_level",
	...
    }
  ]
}
```

API 会把这些工具定义转换为 Claude 可以调用的 Python 函数。

#### 2\. Claude 编写编排代码

Claude 不再每次请求一个工具，而是生成 Python 代码：

```
{
  "type": "server_tool_use",
  "id": "srvtoolu_abc",
  "name": "code_execution",
  "input": {
    "code": "team = get_team_members('engineering')\n..." # the code example above
  }
}
```

#### 3\. 工具执行不经过 Claude 的上下文

当代码调用 get\_expenses() 时，你会收到一个带 caller 字段的工具请求：

```
{
  "type": "tool_use",
  "id": "toolu_xyz",
  "name": "get_expenses",
  "input": {"user_id": "emp_123", "quarter": "Q3"},
  "caller": {
    "type": "code_execution_20250825",
    "tool_id": "srvtoolu_abc"
  }
}
```

你提供结果，结果在代码执行环境中处理，而不是进入 Claude 的上下文。这个请求—响应循环会对代码中的每次工具调用重复进行。

#### 4\. 只有最终输出进入上下文

代码运行结束后，只有代码的结果返回给 Claude：

```
{
  "type": "code_execution_tool_result",
  "tool_use_id": "srvtoolu_abc",
  "content": {
    "stdout": "[{\"name\": \"Alice\", \"spent\": 12500, \"limit\": 10000}...]"
  }
}
```

这就是 Claude 看到的全部——而不是沿途处理过的 2000+ 条费用明细。

### 何时使用程序化工具调用

程序化工具调用会在工作流中增加一个代码执行步骤。当 token 节省、延迟改善和准确率提升足够显著时，这份额外开销才划算。

**收益最大的情形：**

-   处理大型数据集，且只需要聚合结果或摘要
-   运行包含三个及以上相互依赖的工具调用的多步工作流
-   在 Claude 看到工具结果之前先进行过滤、排序或转换
-   处理中间数据不应影响 Claude 推理的任务
-   对大量条目并行执行操作（例如检查 50 个端点）

**收益较小的情形：**

-   进行简单的单工具调用
-   处理 Claude 应当看到并推理所有中间结果的任务
-   运行响应很小的快速查询

## 工具使用示例（Tool Use Examples）

### 挑战

JSON Schema 擅长定义结构——类型、必填字段、允许的枚举值——但它无法表达使用模式：何时应包含可选参数、哪些参数组合是合理的、你的 API 期望什么样的约定。

考虑一个工单（support ticket）API：

```
{
  "name": "create_ticket",
  "input_schema": {
    "properties": {
      "title": {"type": "string"},
      "priority": {"enum": ["low", "medium", "high", "critical"]},
      "labels": {"type": "array", "items": {"type": "string"}},
      "reporter": {
        "type": "object",
        "properties": {
          "id": {"type": "string"},
          "name": {"type": "string"},
          "contact": {
            "type": "object",
            "properties": {
              "email": {"type": "string"},
              "phone": {"type": "string"}
            }
          }
        }
      },
      "due_date": {"type": "string"},
      "escalation": {
        "type": "object",
        "properties": {
          "level": {"type": "integer"},
          "notify_manager": {"type": "boolean"},
          "sla_hours": {"type": "integer"}
        }
      }
    },
    "required": ["title"]
  }
}
```

schema 定义了什么是合法的，却留下了关键问题没有回答：

-   **格式歧义**：`due_date` 应该用 "2024-11-06"、"Nov 6, 2024"，还是 "2024-11-06T00:00:00Z"？
-   **ID 约定**：`reporter.id` 是 UUID、"USR-12345"，还是就是 "12345"？
-   **嵌套结构用法**：Claude 什么时候应该填写 `reporter.contact`？
-   **参数关联**：`escalation.level` 和 `escalation.sla_hours` 与优先级是什么关系？

这些歧义可能导致格式错误的工具调用和不一致的参数使用。

### 我们的解决方案

工具使用示例让你可以直接在工具定义中提供示例工具调用。不再只依赖 schema，而是向 Claude 展示具体的使用模式：

```
{
    "name": "create_ticket",
    "input_schema": { /* same schema as above */ },
    "input_examples": [
      {
        "title": "Login page returns 500 error",
        "priority": "critical",
        "labels": ["bug", "authentication", "production"],
        "reporter": {
          "id": "USR-12345",
          "name": "Jane Smith",
          "contact": {
            "email": "jane@acme.com",
            "phone": "+1-555-0123"
          }
        },
        "due_date": "2024-11-06",
        "escalation": {
          "level": 2,
          "notify_manager": true,
          "sla_hours": 4
        }
      },
      {
        "title": "Add dark mode support",
        "labels": ["feature-request", "ui"],
        "reporter": {
          "id": "USR-67890",
          "name": "Alex Chen"
        }
      },
      {
        "title": "Update API documentation"
      }
    ]
  }
```

从这三个示例中，Claude 学到了：

-   **格式约定**：日期使用 YYYY-MM-DD，用户 ID 遵循 USR-XXXXX，标签使用 kebab-case
-   **嵌套结构模式**：如何构造带嵌套 contact 对象的 reporter 对象
-   **可选参数的关联**：紧急 bug 附带完整联系信息 + 紧 SLA 的升级信息；功能请求有 reporter 但没有 contact/escalation；内部任务只有 title

在我们自己的内部测试中，工具使用示例将复杂参数处理的准确率从 72% 提升到 90%。

### 何时使用工具使用示例

工具使用示例会给工具定义增加 token，因此当准确率提升超过额外成本时，它的价值最大。

**收益最大的情形：**

-   复杂嵌套结构，合法的 JSON 并不意味着用法正确
-   带许多可选参数、且包含与否的模式很重要的工具
-   带有 schema 未覆盖的领域特定约定的 API
-   相近的工具，用示例可以澄清该用哪一个（例如 `create_ticket` 与 `create_incident`）

**收益较小的情形：**

-   用法一目了然的简单单参数工具
-   Claude 已经理解的标准格式，如 URL 或电子邮箱
-   更适合用 JSON Schema 约束处理的验证问题

## 最佳实践

构建在现实世界中采取行动的智能体，意味着要同时应对规模、复杂性和精确性。这三项功能协同工作，解决工具使用工作流中不同的瓶颈。下面介绍如何有效地组合它们。

### 策略性地分层使用各项功能

并非每个智能体在执行某个任务时都需要用到全部三项功能。从最大的瓶颈入手：

-   工具定义导致上下文膨胀 → 工具搜索工具
-   大型中间结果污染上下文 → 程序化工具调用
-   参数错误和格式错误的调用 → 工具使用示例

这种聚焦的做法让你能解决限制智能体性能的具体约束，而不是一上来就叠加复杂性。

然后按需叠加更多功能。它们是互补的：工具搜索工具确保找到正确的工具，程序化工具调用确保高效执行，工具使用示例确保正确调用。

### 配置工具搜索工具以获得更好的发现效果

工具搜索是针对名称和描述进行匹配的，因此清晰、有描述性的定义能提高发现准确率。

```
// Good
{
    "name": "search_customer_orders",
    "description": "Search for customer orders by date range, status, or total amount. Returns order details including items, shipping, and payment info."
}

// Bad
{
    "name": "query_db_orders",
    "description": "Execute order query"
}
```

添加系统提示词指引，让 Claude 知道有哪些可用能力：

```
You have access to tools for Slack messaging, Google Drive file management,
Jira ticket tracking, and GitHub repository operations. Use the tool search
to find specific capabilities.
```

保持三到五个最常用工具始终加载，其余全部延迟加载。这在常用操作的即时访问与其余工具的按需发现之间取得了平衡。

### 配置程序化工具调用以确保正确执行

由于 Claude 要编写代码来解析工具输出，请清晰地记录返回格式。这有助于 Claude 编写正确的解析逻辑：

```
{
    "name": "get_orders",
    "description": "Retrieve orders for a customer.
Returns:
    List of order objects, each containing:
    - id (str): Order identifier
    - total (float): Order total in USD
    - status (str): One of 'pending', 'shipped', 'delivered'
    - items (list): Array of {sku, quantity, price}
    - created_at (str): ISO 8601 timestamp"
}
```

以下类型的工具适合选择加入程序化编排：

-   可以并行运行的工具（相互独立的操作）
-   可以安全重试的操作（幂等）

### 配置工具使用示例以确保参数准确

精心设计示例以实现行为上的清晰：

-   使用真实的数据（真实的城市名、合理的价格，而不是 "string" 或 "value"）
-   展示多样性：极简、部分、完整三种规格模式都要有
-   保持简洁：每个工具 1-5 个示例
-   聚焦歧义之处（只在 schema 无法体现正确用法的地方添加示例）

## 入门

这些功能以 beta 形式提供。要启用它们，请添加 beta header 并包含所需的工具：

```
client.beta.messages.create(
    betas=["advanced-tool-use-2025-11-20"],
    model="claude-sonnet-4-5-20250929",
    max_tokens=4096,
    tools=[
        {"type": "tool_search_tool_regex_20251119", "name": "tool_search_tool_regex"},
        {"type": "code_execution_20250825", "name": "code_execution"},
        # Your tools with defer_loading, allowed_callers, and input_examples
    ]
)
```

详细的 API 文档和 SDK 示例请参阅：

-   工具搜索工具的[文档](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool)和 [cookbook](https://github.com/anthropics/claude-cookbooks/blob/main/tool_use/tool_search_with_embeddings.ipynb)
-   程序化工具调用的[文档](https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling)和 [cookbook](https://github.com/anthropics/claude-cookbooks/blob/main/tool_use/programmatic_tool_calling_ptc.ipynb)
-   工具使用示例的[文档](https://platform.claude.com/docs/en/agents-and-tools/tool-use/implement-tool-use#providing-tool-use-examples)

这些功能让工具使用从简单的函数调用迈向智能编排。随着智能体开始处理横跨数十个工具和大型数据集的更复杂工作流，动态发现、高效执行和可靠调用将成为基础设施。

我们期待看到你构建的作品。
