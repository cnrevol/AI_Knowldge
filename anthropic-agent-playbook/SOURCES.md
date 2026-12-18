# 文章来源与归档记录

本目录的 20 篇文章来自 X（Twitter）上的一组 Anthropic 工程文章短链接。抓取时 `t.co` 域名在当前网络环境不可直接访问，因此通过 Anthropic 工程博客索引逐篇核对了最终地址，再下载正文与媒体。

- 抓取日期：2026-12-18
- 原始页面：`https://www.anthropic.com/research/<slug>`
- 媒体存放：图片在每篇目录下的 `images/`；视频保留官方 MP4 链接，不纳入仓库

| # | 主题 | 原始短链 | 最终地址 | 本地目录 |
| --- | --- | --- | --- | --- |
| 01 | Patterns | https://t.co/ngssHFOwvc | https://www.anthropic.com/research/building-effective-agents | `01-patterns/01-building-effective-agents/` |
| 02 | Patterns | https://t.co/tKDmdDoBNq | https://www.anthropic.com/research/multi-agent-research-system | `01-patterns/02-multi-agent-research-system/` |
| 03 | Patterns | https://t.co/yNMy3zg2IT | https://www.anthropic.com/research/effective-context-engineering-for-ai-agents | `01-patterns/03-context-engineering/` |
| 04 | Patterns | https://t.co/Xl564BK3WL | https://www.anthropic.com/research/contextual-retrieval | `01-patterns/04-contextual-retrieval/` |
| 05 | Tools | https://t.co/d3mocr461w | https://www.anthropic.com/research/writing-tools-for-agents | `02-tools/05-writing-tools-for-agents/` |
| 06 | Tools | https://t.co/ItHMM3YL0g | https://www.anthropic.com/research/advanced-tool-use | `02-tools/06-advanced-tool-use/` |
| 07 | Tools | https://t.co/qIcD5FqSY2 | https://www.anthropic.com/research/code-execution-with-mcp | `02-tools/07-code-execution-with-mcp/` |
| 08 | Tools | https://t.co/NRUPcVadIW | https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills | `02-tools/08-agent-skills/` |
| 09 | Harnesses | https://t.co/Txb4GlWKzQ | https://www.anthropic.com/research/effective-harnesses-for-long-running-agents | `03-harnesses/09-long-running-agent-harnesses/` |
| 10 | Harnesses | https://t.co/NwPBR9lXfW | https://www.anthropic.com/research/harness-design-long-running-apps | `03-harnesses/10-harness-design-for-apps/` |
| 11 | Harnesses | https://t.co/miqKcR5gUz | https://www.anthropic.com/research/managed-agents | `03-harnesses/11-scaling-managed-agents/` |
| 12 | Harnesses | https://t.co/aayZskzkGg | https://www.anthropic.com/research/demystifying-evals-for-ai-agents | `03-harnesses/12-demystifying-agent-evals/` |
| 13 | Safety | https://t.co/BWQkDjjsEa | https://www.anthropic.com/research/claude-code-sandboxing | `04-safety/13-claude-code-sandboxing/` |
| 14 | Safety | https://t.co/zMFx9kSmel | https://www.anthropic.com/research/claude-code-auto-mode | `04-safety/14-claude-code-auto-mode/` |
| 15 | Safety | https://t.co/ddHJJyrcj0 | https://www.anthropic.com/research/how-we-contain-claude | `04-safety/15-how-we-contain-claude/` |
| 16 | Safety | https://t.co/OtkWr3ncdB | https://www.anthropic.com/research/confidential-inference-trusted-vms | `04-safety/16-confidential-inference/` |
| 17 | At Scale | https://t.co/yZuudqNeCD | https://www.anthropic.com/research/infrastructure-noise | `05-at-scale/17-infrastructure-noise-in-evals/` |
| 18 | At Scale | https://t.co/JVndUFTocd | https://www.anthropic.com/research/building-c-compiler | `05-at-scale/18-16-claudes-c-compiler/` |
| 19 | At Scale | https://t.co/xt3cQho7JJ | https://www.anthropic.com/research/migrating-api-to-rust | `05-at-scale/19-migrating-messages-api-to-rust/` |
| 20 | At Scale | https://t.co/tSSGaWUzxB | https://www.anthropic.com/research/redesigning-source-control | `05-at-scale/20-redesigning-source-control/` |

## 归档说明

- 英文正文按页面语义结构提取为 Markdown，保留标题层级、列表、表格、脚注、代码块与链接。
- 正文中的图片按最高可用分辨率下载到本地 `images/`，Markdown 改用相对路径；封面图单独保存为 `cover.*`。
- 原文中的 YouTube 嵌入因网络限制无法下载缩略图，已替换为指向原视频的链接。
- 文中的 MP4 视频体积较大，未纳入仓库；正文改为指向 `assets.claude.com` 的官方链接（仅第 10 篇有两段）。
- 页面的导航、推荐阅读、分享按钮等非正文元素未收入。
