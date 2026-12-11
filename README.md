# AI Agent Recovery Bulletin 1.0

[中文公报](https://nickfast2025.github.io/ai-agent-recovery-bulletin/) · [Read in English](https://nickfast2025.github.io/ai-agent-recovery-bulletin/en/)

AI Agent 中断与恢复问题公报从公开 GitHub Issue 中整理开发者遇到的具体问题。同一现象可以跨项目归为一道题。每题都附原帖，说明使用者想完成什么、实际发生了什么，以及哪些细节可以从原帖核对。

This bilingual bulletin groups reports and feature requests about interrupted agent runs. Each question links to the original GitHub issues and explains what the sources document.

## 创刊号 · 2026-12-11

**Agent 断线后重试，工具会重复执行吗？结果还能找回来吗？**

三路检索在 38 个仓库找到 53 条不同的原帖。编辑精读了 35 条，26 条达到收录标准，归并为 18 道独立问题。本期刊登其中 15 道，引用 16 个仓库的 23 条原帖。点题号可读完整题卡，点仓库与编号可读原帖。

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

[查看本期检索和收录标准](https://nickfast2025.github.io/ai-agent-recovery-bulletin/#method) · [How we select questions](https://nickfast2025.github.io/ai-agent-recovery-bulletin/en/#method)
