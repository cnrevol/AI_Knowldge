# 学习大纲：扩展托管智能体：将大脑与双手解耦

> 原文：https://www.anthropic.com/research/managed-agents
> 发表时间：2026-04-08

## 一句话总结

运行框架（harness）中编码的假设会随着模型进步而过时（如 Claude Opus 4.5 不再有“上下文焦虑”）。Anthropic 借鉴操作系统把硬件虚拟化为进程、文件等稳定抽象的思路，构建了 Managed Agents：把智能体的会话、harness、沙箱解耦为三组稳定接口（“大脑”与“双手”分离），使各组件可以独立替换、独立失败，并支撑多大脑、多双手的扩展，p50 首个 token 延迟（TTFT）降低约 60%、p95 降低超过 90%。

## 为什么值得读

- 它回答了智能体基础设施的核心工程问题：如何设计一个能容纳“尚未被设想到的程序”（未来 harness）的系统。
- 展示了“宠物 vs 牲畜”这一经典运维类比在智能体架构中的具体应用：容器和 harness 都应做成可替换的牲畜。
- 给出了生产环境的一手教训：单容器耦合设计带来的调试困境、VPC 对接困难、凭据暴露于沙箱的安全风险。
- 用具体数字证明解耦的收益（TTFT p50 -60%、p95 -90%），而非空谈架构。
- 阐明了一个容易被忽视的设计原则：会话（持久事件日志）必须与上下文窗口、上下文管理策略分离，因为未来的上下文工程不可预测。

## 核心概念

| 概念 | 含义 | 在文中的作用 |
| --- | --- | --- |
| Managed Agents | Claude Platform 中的托管服务，代表用户运行长时程智能体 | 文章的主角，展示整套解耦架构 |
| harness（运行框架） | 调用 Claude 并把工具调用路由到基础设施的循环 | 被虚拟化为“大脑”的一部分，可独立替换 |
| session（会话） | 只追加的持久事件日志，记录发生的一切 | 提供上下文窗口之外的可恢复上下文对象 |
| sandbox（沙箱） | Claude 运行代码、编辑文件的执行环境 | “双手”，对 harness 隐藏实现细节 |
| 大脑 / 双手 | Claude + harness（大脑）；沙箱与工具（双手） | 核心解耦边界，全文围绕它展开 |
| 宠物 vs 牲畜 | 宠物是丢不起的命名个体，牲畜可互换 | 解释为什么单容器耦合是反模式 |
| `execute(name, input) → string` | 统一的工具调用接口 | 让每只手都成为工具，实现多双手 |
| TTFT（time-to-first-token） | 从接手工作到产出第一个响应 token 的等待时间 | 衡量解耦带来的性能收益 |
| 上下文焦虑 | 模型感知上下文限制临近而提前收尾 | 说明 harness 假设会随模型进步过时的例证 |
| 元 harness（meta-harness） | 对具体 harness 不持立场、只约束接口的系统 | Managed Agents 的定位 |

## 文章结构脉络

1. **引言（无标题开篇）**：harness 编码的假设会过时，因此 Managed Agents 围绕长寿命接口构建，类比操作系统对硬件的虚拟化。
2. **不要养宠物**：剖析单容器耦合设计的两大问题——容器成了丢不起的宠物（调试困难）、harness 假设资源同容器导致 VPC 对接受限。
3. **把大脑与双手解耦**：给出核心方案——harness 离开容器、harness 自身可恢复、凭据通过资源捆绑与保险库 + 代理模式隔离在沙箱之外。
4. **会话不是 Claude 的上下文窗口**：会话作为窗口外的持久上下文对象，`getEvents()` 支持灵活切片读取；存储（会话）与管理（harness）分离。
5. **多个大脑，多双手**：解耦带来的扩展收益——按需置备容器使 TTFT 大幅下降；每只手成为统一工具，支持任意执行环境与大脑间传递。
6. **结论**：Managed Agents 是元 harness，对接口有立场、对具体实现无立场，以匹配 Claude 不断增长的智能。

## 关键要点

- harness 中编码的“Claude 做不到 X”的假设会随模型进步而过时：Sonnet 4.5 的“上下文焦虑”需要上下文重置，Opus 4.5 上该行为消失，重置成了死代码。
- 操作系统的启示：把硬件虚拟化为进程、文件等通用抽象，抽象比硬件活得久；`read()` 不关心底下是磁盘组还是 SSD。
- Managed Agents 把智能体虚拟化为三个组件：会话（只追加日志）、harness（循环）、沙箱（执行环境），各自可独立替换。
- 单容器耦合的教训：WebSocket 事件流无法区分 harness bug、丢包、容器下线；容器存有用户数据导致无法开 shell 调试；客户 VPC 对接只能靠网络对等互联或把 harness 部署到客户环境。
- 容器变成牲畜：harness 以 `execute(name, input) → string` 调用容器，失败作为工具调用错误传回 Claude，可用 `provision({resources})` 标准配方重建。
- harness 也变成牲畜：会话日志在 harness 之外，崩溃后用 `wake(sessionId)` 重启、`getSession(id)` 取回日志、从最后事件恢复；循环中用 `emitEvent(id, event)` 持久写入。
- 安全结构性修复：凭据绝不可从 Claude 生成代码运行的沙箱中触及。两种模式——认证与资源捆绑（Git 克隆时接线 token 进本地 remote，push/pull 无需经手 token）；自定义工具走 MCP，OAuth token 存保险库，Claude 经专用代理调用，harness 永不知晓凭据。
- 收窄权限范围不是根治：它仍编码了“Claude 用受限 token 做不到什么”的假设，而模型越来越聪明。
- 上下文压缩/裁剪是不可逆决策，难以预知未来轮次需要哪些 token；会话日志提供窗口外的可恢复上下文，`getEvents()` 支持位置切片、回看前因、行动前重读。
- 关注点分离：会话只保证持久与可审问，上下文变换（含提示词缓存优化）留给 harness，因为未来的上下文工程需求不可预测。
- 多大脑的收益：容器按需置备，不再为每个会话预付容器启动成本；推理在编排层拉取待处理事件后即可开始。
- 多双手的代价与收益：模型需要推理多个执行环境（比单 shell 更难的认知任务），但单容器失败不再丢失所有手的状态；接口不区分容器、手机还是 Pokémon 模拟器。
- Claude Code 是优秀 harness，任务专属 harness 在窄域出色，Managed Agents 作为元 harness 可容纳所有这些。

## 可落地的方法 / 检查清单

- [ ] 审视你的 harness：列出其中隐含的“模型做不到 X”的假设，在新模型发布时逐一重新验证。
- [ ] 把智能体拆为三个独立可替换的组件：会话日志、harness、沙箱；定义它们之间假设最少的接口。
- [ ] 让执行环境（容器）成为牲畜：以工具调用方式访问，失败传回模型，可用标准配方重建，不做人工抢救。
- [ ] 让 harness 无状态：事件持久写入外部会话日志，崩溃后可从最后事件恢复。
- [ ] 隔离凭据：沙箱内运行的生成代码绝不能触及 token；用资源捆绑（如 Git remote 接线）或保险库 + 代理（如 MCP）模式。
- [ ] 把上下文存储（会话日志）与上下文管理（harness 内的变换）分离，不要把压缩等不可逆决策做成唯一副本。
- [ ] 用 TTFT 等指标衡量架构改动，验证按需置备是否真正降低了用户可感的延迟。

## 重要数据与结论

- 采用大脑/双手解耦架构后：p50 TTFT 下降约 60%，p95 TTFT 下降超过 90%。
- 案例对比：Claude Sonnet 4.5 存在“上下文焦虑”，Claude Opus 4.5 上该行为消失（harness 假设过时的实证）。
- 三组核心接口：`execute(name, input) → string`、`provision({resources})`、`wake(sessionId)` / `getSession(id)` / `emitEvent(id, event)` / `getEvents()`。

## 常见误区

- 把“容器里跑一切”当作简单可靠的方案：短期省事，但容器成了宠物，失败即丢失会话，且调试需进入存有用户数据的容器。
- 以为收窄 token 权限就能根治提示词注入：这只是编码了另一个会过时的能力假设；结构性修复是凭据从沙箱中不可达。
- 把会话等同于模型的上下文窗口：会话应是持久的、只追加的事件日志，窗口只是它的一个可变视图。
- 在 harness 里固化具体的上下文工程（如某种压缩策略）：未来的模型可能需要不同的策略，应只保证会话持久、把管理逻辑留在可替换的 harness 中。
- 认为多执行环境对模型太难而固守单容器：随着智能提升，单容器反而成为瓶颈（单点失败丢失所有状态）。

## 与其他文章的关系

- [构建长时间运行智能体的高效运行框架](../09-long-running-agent-harnesses/outline.md)：本文的直接前作，提出了“上下文焦虑”与上下文重置等 harness 技术，本文解释了为何这些假设会过时。
- [面向应用的长时程 harness 设计](../10-harness-design-for-apps/outline.md)：同一系列关于长时程工作与 harness 设计的工程实践。
- [构建高效的智能体](../../01-patterns/01-building-effective-agents/outline.md)：harness/工作流设计的基础概念与文章开头引用的系列起点。
- [面向 AI 智能体的有效上下文工程](../../01-patterns/03-context-engineering/outline.md)：文中引用的压缩、记忆工具、上下文裁剪等技术的详细来源。

## 自测问题

1. 为什么说 harness 中编码的假设会“过时”？用“上下文焦虑”的例子说明。
2. “宠物 vs 牲畜”类比中，单容器设计为什么让容器成了宠物？带来了哪两个具体问题？
3. `execute(name, input) → string` 这一个接口如何同时解决了容器可替换性、多双手支持和大脑间传递？
4. harness 崩溃后如何恢复？涉及哪三个接口调用，为什么 harness 可以完全无状态？
5. Managed Agents 用哪两种模式保证凭据不可从沙箱触及？Git 和 MCP 各自如何实现？
6. 为什么会话必须独立于上下文窗口？`getEvents()` 的“位置切片”设计比一次性加载好在哪里？
7. 解耦后 TTFT 为什么能大幅下降？p50 和 p95 分别改善了百分之多少？
8. “元 harness”对什么有立场、对什么没有？这个取舍背后的理由是什么？

## 延伸阅读

- 原文：https://www.anthropic.com/research/managed-agents
- Managed Agents 文档：https://platform.claude.com/docs/en/managed-agents/overview
- The Bitter Lesson（Rich Sutton）：http://www.incompleteideas.net/IncIdeas/BitterLesson.html
- The Art of Unix Programming 第 3 章（"programs as yet unthought of" 出处）：http://www.catb.org/esr/writings/taoup/html/ch03s01.html
- 上下文即对象（arXiv 论文）：https://arxiv.org/pdf/2512.24601
