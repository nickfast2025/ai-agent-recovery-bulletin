# AI Agent 中断与恢复问题公报 1.0

[English](./README.md) · **简体中文**

这份公报整理开发者在 Agent 中断、恢复和重试时遇到的问题。你可以按现象找题，比较不同项目的报告，再回到 GitHub 原帖核对。

## 创刊号 · 2026-12-11

**Agent 断线后重试，工具会重复执行吗？结果还能找回来吗？**

从 38 个仓库的 53 条候选原帖中，本期选出了 15 道独立问题，引用 16 个仓库的 23 条原帖。[阅读中文创刊号](https://nickfast2025.github.io/ai-agent-recovery-bulletin/)

## 一条原帖怎样成为公报里的一道题？

```mermaid
flowchart TD
    A["A · 搜技术词<br/>18 次命中"]
    B["B · 搜用户看到的现象<br/>18 次命中"]
    C["C · 把原话交给联网模型<br/>18 次命中"]
    A --> D["按原帖地址去重<br/>38 个仓库，53 条原帖"]
    B --> D
    C --> D
    D --> E["按切题程度初筛<br/>27 条直接相关，8 条待核对"]
    E --> F["精读 35 条原帖<br/>26 条达到二级或三级"]
    F --> G["跨项目合并同一问题<br/>18 道独立问题可刊"]
    G --> H["本期刊登 15 道"]
    G --> I["3 道顺延"]
```

三路都从同一个用户问题出发。**A 路**在 GitHub 搜 `retry`、`tool_call_id` 这样的技术词。**B 路**搜用户可能写下的后果，例如“跑了两次”（ran twice）、“明明已经完成”（already completed）。**C 路**把原始问题交给联网模型，由它自己选择搜索措辞和仓库。

编辑先隐藏检索路线和名次，只看开帖描述。直接相关的先读，待核对的随后读，同一档按 A、B、C 轮流取帖。本期初筛排除 18 条。精读的 35 条中，5 条材料待补，4 条读完发现偏题。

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
| [Q001](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.html#Q001) | 工具已经交出结果，中途退出后还能找回来吗？ | [earendil-works/pi #7053](https://github.com/earendil-works/pi/issues/7053) · [brave/bravebot #5089](https://github.com/brave/bravebot/issues/5089) · [nousresearch/hermes-agent #51089](https://github.com/nousresearch/hermes-agent/issues/51089) |
| [Q002](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.html#Q002) | 工具已经读到答案，下一步模型请求出错后能接着答吗？ | [nousresearch/hermes-agent #166952](https://github.com/nousresearch/hermes-agent/issues/166952) · [nousresearch/hermes-agent #166971](https://github.com/nousresearch/hermes-agent/issues/166971) |
| [Q003](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.html#Q003) | 进程重启后，为什么同一个动作又要求批准？ | [amaldevice/sasmita #219](https://github.com/amaldevice/sasmita/issues/219) |
| [Q004](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.html#Q004) | 命令只改了注释，为什么相同失败还会跑 35 次？ | [nousresearch/hermes-agent #166463](https://github.com/nousresearch/hermes-agent/issues/166463) |
| [Q005](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.html#Q005) | 延迟搜索已经返回，为什么监控记录仍显示空结果？ | [virgildotcodes/langfuse-laravel #9](https://github.com/virgildotcodes/langfuse-laravel/issues/9) |
| [Q006](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.html#Q006) | 工具结果找不到对应调用后，能否只恢复一次，并在重启后记住这次尝试？ | [nightly-labs/openbot #21270](https://github.com/nightly-labs/openbot/issues/21270) |
| [Q007](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.html#Q007) | 工具执行前后遇到中断，为什么原对话接着发消息也没有用？ | [agentscope-ai/agentscope-java #4448](https://github.com/agentscope-ai/agentscope-java/issues/4448) · [agentscope-ai/agentscope-java #2409](https://github.com/agentscope-ai/agentscope-java/issues/2409) |
| [Q008](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.html#Q008) | 一批工具逐项审批时，已经处理和仍待处理的动作去了哪里？ | [langchain-ai/langgraph #9676](https://github.com/langchain-ai/langgraph/issues/9676) · [microsoft/agent-framework #6910](https://github.com/microsoft/agent-framework/issues/6910) |
| [Q009](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.html#Q009) | 重试或接续时，模型还能把工具反馈对上原调用吗？ | [pydantic/pydantic-ai #12845](https://github.com/pydantic/pydantic-ai/issues/12845) · [cherryhq/cherry-studio #22467](https://github.com/cherryhq/cherry-studio/issues/22467) |
| [Q010](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.html#Q010) | 工具已经完成，恢复或重放事件后为什么界面又在等待？ | [agentscope-ai/agentscope-java #3096](https://github.com/agentscope-ai/agentscope-java/issues/3096) · [anomalyco/opencode #61401](https://github.com/anomalyco/opencode/issues/61401) |
| [Q011](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.html#Q011) | 批准后的工具检查都跑过了，为什么最终记录没有它们的结果？ | [openai/openai-agents-python #5470](https://github.com/openai/openai-agents-python/issues/5470) |
| [Q012](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.html#Q012) | 刷新回来时，为什么刚看到的工具进度消失了？ | [sandialabs/atlas-ui-3 #1122](https://github.com/sandialabs/atlas-ui-3/issues/1122) |
| [Q013](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.html#Q013) | 直接运行能接回同一工具，放进工作流后为什么没有最终回答？ | [google/adk-python #7719](https://github.com/google/adk-python/issues/7719) |
| [Q014](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.html#Q014) | 外部系统可能已经受理，断线后还应该重发吗？ | [microsoft/agent-framework #9204](https://github.com/microsoft/agent-framework/issues/9204) · [vercel/eve #5099](https://github.com/vercel/eve/issues/5099) |
| [Q015](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.html#Q015) | 订单工具已经要求结束，批准通知后为什么又提交一次？ | [openai/openai-agents-python #5239](https://github.com/openai/openai-agents-python/issues/5239) |
