# AI Agent 中断与恢复问题公报 1.0

[English](./README.md) · **简体中文**

**[第 001 期（创刊号）](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.html) · [第 002 期](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.html)** · [全部 30 道问题](https://nickfast2025.github.io/ai-agent-recovery-bulletin/questions.html)

这份公报整理开发者在 Agent 中断、恢复和重试时遇到的问题。你可以按现象找题，比较不同项目的报告，再回到 GitHub 原帖核对。

## 第 002 期 · 2026-12-14

**Agent 断线或重启后，哪些任务该停，哪些该继续？**

从 41 个仓库的 52 条原帖中精读 42 条，37 条达到收录标准，归并成 29 道独立问题。加上创刊号顺延的 3 道，共 32 道参与排序。本期刊登 **15 道新题**，引用 **18 个仓库的 19 条原帖**。

## 一条原帖怎样成为公报里的一道题？

```mermaid
flowchart TD
    A["A · 搜技术词<br/>18 条候选"]
    B["B · 搜用户看到的现象<br/>18 条候选"]
    C["C · 把原话交给联网模型<br/>17 条候选"]
    A --> D["按原帖地址去重<br/>41 个仓库，52 条原帖"]
    B --> D
    C --> D
    D --> E["按切题程度初筛<br/>35 条直接相关，7 条待核对"]
    E --> F["精读 42 条原帖<br/>37 条达到二级或三级"]
    F --> G["跨项目合并同一问题<br/>29 道独立问题"]
    G --> H["32 道共同排序"]
    K["创刊号顺延 3 道"] --> H
    H --> I["本期刊登 15 道"]
    H --> J["17 道顺延"]
```

三路都从同一个用户问题出发。**A 路**搜 cancel、subagent 等技术词。**B 路**搜用户能看到的现象，例如“已经叫停，后台还在跑”。两路都检索 12 月 1 日起新开的 GitHub Issue。**C 路**由联网模型选择搜索措辞和仓库，也回看较早的案例。本期有 1 条链接无法核对，入池前已剔除。

初筛清单隐藏检索路线和名次。直接相关的先读，待核对的随后读，同一档按 A、B、C 轮流取帖。本期初筛排除 10 条。精读的 42 条中，3 条材料待补，2 条超出范围。题卡按原帖整理，本期未独立复现。

| 完整度 | 读者能从原帖核对什么 | 怎么处理 |
| --- | --- | --- |
| 一级 | 还缺关键事实，例如用户要完成哪一步，或实际发生了什么。 | 暂存，等证据补齐再审。 |
| 二级 | 出处可查，能说清用户的场景、目标，以及实际表现或具体诉求。 | 可参与当期排选。 |
| 三级 | 在二级基础上，还有日志、次数、可核对的对照或独立印证，并注明这些证据适用于什么场景。 | 可参与排选，按晚三天的日期参与排名。 |

**怎样合题和排序？** 用户目标、受影响的动作或结果、实际表现或诉求都相同，就可以把不同项目的原帖并为一道题。可刊题按所引原帖中最新的创建日（UTC）排序，三级在这个日期上加三天。排序日相同，先看谁的原始证据更新。两项日期都相同，再按首次入队先后、稳定问题标识排序。每期最多刊登 15 道新题。

## 本期 15 道问题

点题号看完整题卡，点仓库和编号看 GitHub 原帖。

| 题号 | 使用者遇到的问题 | GitHub 原帖 |
| --- | --- | --- |
| [Q016](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.html#Q016) | 重启后，新助手怎么拿到了旧编号，连评审都没开始就退出了？ | [shinaoka/agent-swarm #143](https://github.com/shinaoka/agent-swarm/issues/143) |
| [Q017](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.html#Q017) | 重启后只剩一条子助手通知，原来的聊天记录去哪了？ | [openclaw/openclaw #219981](https://github.com/openclaw/openclaw/issues/219981) |
| [Q018](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.html#Q018) | 取消了主任务，它派出去的子助手为什么还在干活？ | [cbevard1/aegra #3](https://github.com/cbevard1/aegra/issues/3) · [cbevard1/langhost #3](https://github.com/cbevard1/langhost/issues/3) |
| [Q019](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.html#Q019) | 上级任务已经取消，重启后怎么又启动了八个子进程？ | [taugoust/paseo #78](https://github.com/taugoust/paseo/issues/78) |
| [Q020](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.html#Q020) | 重启后还能读到子助手的结果，为什么看不到实时对话？ | [microsoft/vscode #353244](https://github.com/microsoft/vscode/issues/353244) |
| [Q021](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.html#Q021) | 主助手的回复已经写进记录，为什么聊天框里看不到？ | [microsoft/vscode #353096](https://github.com/microsoft/vscode/issues/353096) |
| [Q022](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.html#Q022) | 模型一直不回话，Agent 能在约定时间内停下来吗？ | [mwbreur/nodedeck #62](https://github.com/mwbreur/nodedeck/issues/62) |
| [Q023](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.html#Q023) | 会话闲着，后台还在干活，能先别关掉它吗？ | [theogmiguel/houston #1015](https://github.com/theogmiguel/houston/issues/1015) |
| [Q024](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.html#Q024) | 重连后对话回来了，怎么找不到刚启动的子助手？ | [gentleman-programming/gentle-shell-gpui #1173](https://github.com/gentleman-programming/gentle-shell-gpui/issues/1173) |
| [Q025](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.html#Q025) | 定时任务显示成功，子助手的报告怎么没发来？ | [nousresearch/hermes-agent #167733](https://github.com/nousresearch/hermes-agent/issues/167733) |
| [Q026](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.html#Q026) | 子助手已经停了，为什么主任务还关不掉？ | [temporal-community/temporal-agent-kit #362](https://github.com/temporal-community/temporal-agent-kit/issues/362) |
| [Q027](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.html#Q027) | 对话窗口已经断开，后台为什么还在生成回答？ | [google/adk-java #1618](https://github.com/google/adk-java/issues/1618) · [google/adk-js #1480](https://github.com/google/adk-js/issues/1480) · [hivenetoss/hivenet_router #170](https://github.com/hivenetoss/hivenet_router/issues/170) |
| [Q028](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.html#Q028) | 换到另一台设备接管会话，能先提醒我还有任务没跑完吗？ | [ahmadhanif12/relay #50](https://github.com/ahmadhanif12/relay/issues/50) |
| [Q029](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.html#Q029) | 子助手不响应取消，主会话要一直等它吗？ | [dunecache/crush #22](https://github.com/dunecache/crush/issues/22) |
| [Q030](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.html#Q030) | 我已经取消了工具调用，MCP 服务器收到通知了吗？ | [agno-agi/agno #12198](https://github.com/agno-agi/agno/issues/12198) · [cline/cline #15960](https://github.com/cline/cline/issues/15960) |

[逐条查看原帖筛选记录](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.html#method)
