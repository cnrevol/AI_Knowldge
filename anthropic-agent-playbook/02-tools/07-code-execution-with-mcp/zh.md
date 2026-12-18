---
title: "MCP 代码执行：构建更高效的智能体"
source: https://www.anthropic.com/research/code-execution-with-mcp
published: 2025-11-04
description: "了解如何通过模型上下文协议（MCP）进行代码执行，让智能体在处理更多工具的同时使用更少的 token，上下文开销最多可降低 98.7%。"
---
# MCP 代码执行：构建更高效的智能体

![MCP 代码执行：构建更高效的智能体](images/cover.jpg)

[模型上下文协议（MCP）](https://modelcontextprotocol.io/)是一个将 AI 智能体连接到外部系统的开放标准。传统上，把智能体连接到工具和数据需要为每一对组合做一次定制集成，由此产生的碎片化和重复劳动使真正互联互通的系统难以规模化。MCP 提供了一个通用协议——开发者只需在自己的智能体中实现一次 MCP，就能解锁整个集成生态系统。

自 2024 年 11 月发布 MCP 以来，它的普及速度非常快：社区已经构建了数千个 [MCP 服务器](https://github.com/modelcontextprotocol/servers)，所有主流编程语言都有可用的 [SDK](https://modelcontextprotocol.io/docs/sdk)，业界也已将 MCP 采纳为连接智能体与工具和数据的事实标准。

如今，开发者构建的智能体通常会访问数十个 MCP 服务器上的成百上千个工具。然而，随着连接的工具数量增长，预先加载所有工具定义、并通过上下文窗口传递中间结果，会拖慢智能体并推高成本。

在这篇博文中，我们将探讨代码执行如何让智能体更高效地与 MCP 服务器交互——在处理更多工具的同时使用更少的 token。

## 工具造成的过度 token 消耗让智能体效率下降

随着 MCP 使用规模的扩大，有两种常见模式会增加智能体的成本和延迟：

1.  工具定义使上下文窗口过载；
2.  中间工具结果消耗额外的 token。

### 1\. 工具定义使上下文窗口过载

大多数 MCP 客户端会把所有工具定义预先直接加载到上下文中，用直接工具调用语法将它们暴露给模型。这些工具定义可能长这样：

```
gdrive.getDocument
     Description: Retrieves a document from Google Drive
     Parameters:
                documentId (required, string): The ID of the document to retrieve
                fields (optional, string): Specific fields to return
     Returns: Document object with title, body content, metadata, permissions, etc.
```

```
salesforce.updateRecord
    Description: Updates a record in Salesforce
    Parameters:
               objectType (required, string): Type of Salesforce object (Lead, Contact,      Account, etc.)
               recordId (required, string): The ID of the record to update
               data (required, object): Fields to update with their new values
     Returns: Updated record object with confirmation
```

工具描述占用了更多上下文窗口空间，增加了响应时间和成本。当智能体连接了数千个工具时，它们在读取一条请求之前就需要先处理数十万个 token。

### 2\. 中间工具结果消耗额外的 token

大多数 MCP 客户端允许模型直接调用 MCP 工具。例如，你可能会对智能体说：“从 Google Drive 下载我的会议记录，并把它附加到 Salesforce 的潜在客户上。”

模型会发起这样的调用：

```
TOOL CALL: gdrive.getDocument(documentId: "abc123")
        → returns "Discussed Q4 goals...\n[full transcript text]"
           (loaded into model context)

TOOL CALL: salesforce.updateRecord(
			objectType: "SalesMeeting",
			recordId: "00Q5f000001abcXYZ",
  			data: { "Notes": "Discussed Q4 goals...\n[full transcript text written out]" }
		)
		(model needs to write entire transcript into context again)
```

每一个中间结果都必须经过模型。在这个例子中，完整的通话记录会流经模型两次。对于一场 2 小时的销售会议，这可能意味着额外处理 50,000 个 token。更大的文档可能会超出上下文窗口的限制，从而使工作流中断。

面对大型文档或复杂的数据结构，模型在工具调用之间复制数据时也更容易出错。

![MCP 客户端如何与 MCP 服务器和 LLM 协作的示意图。](images/fig-01.png)

*MCP 客户端将工具定义加载到模型的上下文窗口中，并编排一个消息循环，其中每次工具调用及其结果都会在各步操作之间经过模型。*

## 通过 MCP 进行代码执行提升上下文效率

随着代码执行环境在智能体中越来越常见，一种解决方案是把 MCP 服务器呈现为代码 API，而不是直接的工具调用。这样，智能体就可以编写代码来与 MCP 服务器交互。这种方法同时解决了上述两个挑战：智能体可以只加载自己需要的工具，并在执行环境中处理数据，之后再把结果传回模型。

实现方式有多种。其中一种做法是根据已连接的 MCP 服务器生成一个包含所有可用工具的文件树。下面是一个用 TypeScript 实现的例子：

```
servers
├── google-drive
│   ├── getDocument.ts
│   ├── ... (other tools)
│   └── index.ts
├── salesforce
│   ├── updateRecord.ts
│   ├── ... (other tools)
│   └── index.ts
└── ... (other servers)
```

然后每个工具对应一个文件，类似于：

```
// ./servers/google-drive/getDocument.ts
import { callMCPTool } from "../../../client.js";

interface GetDocumentInput {
  documentId: string;
}

interface GetDocumentResponse {
  content: string;
}

/* Read a document from Google Drive */
export async function getDocument(input: GetDocumentInput): Promise<GetDocumentResponse> {
  return callMCPTool<GetDocumentResponse>('google_drive__get_document', input);
}
```

上文的 Google Drive 到 Salesforce 示例就变成了这段代码：

```
// Read transcript from Google Docs and add to Salesforce prospect
import * as gdrive from './servers/google-drive';
import * as salesforce from './servers/salesforce';

const transcript = (await gdrive.getDocument({ documentId: 'abc123' })).content;
await salesforce.updateRecord({
  objectType: 'SalesMeeting',
  recordId: '00Q5f000001abcXYZ',
  data: { Notes: transcript }
});
```

智能体通过探索文件系统来发现工具：先列出 `./servers/` 目录以找到可用的服务器（比如 `google-drive` 和 `salesforce`），再读取它需要的具体工具文件（比如 `getDocument.ts` 和 `updateRecord.ts`）来了解每个工具的接口。这让智能体只加载当前任务所需的定义。如此一来，token 用量从 150,000 个降到 2,000 个——时间和成本节省了 98.7%**。**

Cloudflare [发表了类似的发现](https://blog.cloudflare.com/code-mode/)，并把这种通过 MCP 的代码执行称为“Code Mode”。其核心洞见是一样的：LLM 擅长编写代码，开发者应当利用这一优势来构建能更高效地与 MCP 服务器交互的智能体。

## 通过 MCP 进行代码执行的益处

通过 MCP 的代码执行让智能体更高效地使用上下文：按需加载工具、在数据到达模型之前先做过滤、并在单步中执行复杂逻辑。使用这种方法还有安全性和状态管理方面的收益。

### 渐进式披露

模型非常擅长浏览文件系统。把工具以代码形式放在文件系统上，模型就能按需读取工具定义，而不必预先全部读入。

另一种做法是在服务器上添加一个 `search_tools` 工具来查找相关定义。例如，在使用上面假设的 Salesforce 服务器时，智能体搜索 "salesforce"，只加载当前任务所需的那些工具。在 `search_tools` 工具中加入一个详细程度参数，让智能体选择所需的细节级别（例如仅名称、名称加描述，或包含 schema 的完整定义），同样有助于智能体节省上下文并高效找到工具。

### 上下文高效的工具结果

在处理大型数据集时，智能体可以在返回结果之前先用代码做过滤和转换。设想获取一个 10,000 行的电子表格：

```
// Without code execution - all rows flow through context
TOOL CALL: gdrive.getSheet(sheetId: 'abc123')
        → returns 10,000 rows in context to filter manually

// With code execution - filter in the execution environment
const allRows = await gdrive.getSheet({ sheetId: 'abc123' });
const pendingOrders = allRows.filter(row =>
  row["Status"] === 'pending'
);
console.log(`Found ${pendingOrders.length} pending orders`);
console.log(pendingOrders.slice(0, 5)); // Only log first 5 for review
```

智能体看到的是 5 行，而不是 10,000 行。类似的模式也适用于聚合、跨多个数据源的连接，或提取特定字段——所有这些都不会让上下文窗口膨胀。

#### 更强大且上下文高效的控制流

循环、条件判断和错误处理都可以用熟悉的代码模式完成，而不必将一个个工具调用串联起来。例如，如果你需要一条 Slack 里的部署通知，智能体可以这样写：

```
let found = false;
while (!found) {
  const messages = await slack.getChannelHistory({ channel: 'C123456' });
  found = messages.some(m => m.text.includes('deployment complete'));
  if (!found) await new Promise(r => setTimeout(r, 5000));
}
console.log('Deployment notification received');
```

这种方法比在智能体循环中交替执行 MCP 工具调用和 sleep 命令更高效。

此外，能写出一棵会被直接执行的条件树，还能节省“首 token 时间”（time to first token）延迟：智能体不必等待模型去评估一个 if 语句，而是可以让代码执行环境来完成这件事。

### 隐私保护的操作

当智能体通过 MCP 使用代码执行时，中间结果默认留在执行环境中。这样一来，智能体只能看到你明确打印出来或返回的内容，这意味着你不希望与模型共享的数据可以在工作流中流动，却永远不会进入模型的上下文。

对于更加敏感的工作负载，智能体 harness 可以自动对敏感数据做令牌化（tokenize）。例如，假设你需要把电子表格里的客户联系方式导入 Salesforce。智能体编写：

```
const sheet = await gdrive.getSheet({ sheetId: 'abc123' });
for (const row of sheet.rows) {
  await salesforce.updateRecord({
    objectType: 'Lead',
    recordId: row.salesforceId,
    data: {
      Email: row.email,
      Phone: row.phone,
      Name: row.name
    }
  });
}
console.log(`Updated ${sheet.rows.length} leads`);
```

MCP 客户端会拦截这些数据，并在 PII 到达模型之前对其做令牌化：

```
// What the agent would see, if it logged the sheet.rows:
[
  { salesforceId: '00Q...', email: '[EMAIL_1]', phone: '[PHONE_1]', name: '[NAME_1]' },
  { salesforceId: '00Q...', email: '[EMAIL_2]', phone: '[PHONE_2]', name: '[NAME_2]' },
  ...
]
```

之后，当这些数据在另一次 MCP 工具调用中被共享时，MCP 客户端会通过查表将其还原（untokenize）。真实的电子邮件地址、电话号码和姓名从 Google Sheets 流向 Salesforce，却从不经过模型。这防止了智能体意外记录或处理敏感数据。你还可以借此定义确定性的安全规则，指定数据可以流向哪里、从哪里流入。

### 状态持久化与技能

具备文件系统访问能力的代码执行让智能体可以跨操作维护状态。智能体能把中间结果写入文件，从而恢复之前的工作并跟踪进度：

```
const leads = await salesforce.query({
  query: 'SELECT Id, Email FROM Lead LIMIT 1000'
});
const csvData = leads.map(l => `${l.Id},${l.Email}`).join('\n');
await fs.writeFile('./workspace/leads.csv', csvData);

// Later execution picks up where it left off
const saved = await fs.readFile('./workspace/leads.csv', 'utf-8');
```

智能体还可以把自己的代码持久化为可复用的函数。一旦智能体为某个任务开发出了可用的代码，它就可以把这份实现保存下来以备将来使用：

```
// In ./skills/save-sheet-as-csv.ts
import * as gdrive from './servers/google-drive';
export async function saveSheetAsCsv(sheetId: string) {
  const data = await gdrive.getSheet({ sheetId });
  const csv = data.map(row => row.join(',')).join('\n');
  await fs.writeFile(`./workspace/sheet-${sheetId}.csv`, csv);
  return `./workspace/sheet-${sheetId}.csv`;
}

// Later, in any agent execution:
import { saveSheetAsCsv } from './skills/save-sheet-as-csv';
const csvPath = await saveSheetAsCsv('abc123');
```

这与 [Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) 的概念紧密相关——Skills 是由可复用的指令、脚本和资源组成的文件夹，供模型用来提升在专门任务上的表现。在这些保存下来的函数中添加一个 SKILL.md 文件，就构成了一个结构化的技能，模型可以引用并使用它。随着时间推移，这能让你的智能体积累出一个由更高层能力组成的工具箱，逐步演化出它最高效工作所需的脚手架。

需要注意的是，代码执行本身也会引入复杂性。运行智能体生成的代码需要一个安全的执行环境，配备适当的[沙箱隔离](https://www.anthropic.com/engineering/claude-code-sandboxing)、资源限制和监控。这些基础设施需求带来了直接工具调用可以避免的运维开销和安全考量。代码执行的收益——更低的 token 成本、更低的延迟、更好的工具组合能力——应当与这些实现成本放在一起权衡。

## 总结

MCP 为智能体连接众多工具和系统提供了基础协议。然而，一旦连接的服务器过多，工具定义和结果就会消耗过量的 token，降低智能体的效率。

尽管这里的许多问题看起来很新——上下文管理、工具组合、状态持久化——但它们在软件工程中都有已知的解法。代码执行把这些既定模式应用到智能体上，让它们用熟悉的编程结构与 MCP 服务器更高效地交互。如果你实现了这种方法，我们鼓励你与 [MCP 社区](https://modelcontextprotocol.io/community/communication)分享你的发现。
