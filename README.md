# AI Agent Recovery Bulletin 1.0

**English** · [简体中文](./README.zh-CN.md)

When a run stops midway, what happens to a tool that has already finished or an action someone has already approved? This bulletin groups developers’ reports and feature requests across projects. Each question links to the original GitHub issues and explains what was observed.

[Read the bulletin in English](https://nickfast2025.github.io/ai-agent-recovery-bulletin/en/)

## Inaugural edition · December 11, 2026

**When an agent retries after a disconnect, do tool calls run twice or lose their results?**

We found 53 distinct GitHub issues across 38 repositories and read 35 in full. Of those, 26 met the inclusion criteria and described 18 distinct questions. This edition features **15 questions**, drawing on **23 original issues from 16 repositories**.

## How an issue becomes a bulletin question

```mermaid
flowchart TD
    A["A · Technical terms<br/>18 hits"]
    B["B · Symptoms users describe<br/>18 hits"]
    C["C · Web search by a model<br/>18 hits"]
    A --> D["Deduplicate by issue URL<br/>53 issues from 38 repositories"]
    B --> D
    C --> D
    D --> E["Screen for relevance<br/>27 direct matches + 8 uncertain"]
    E --> F["Read 35 issues in full<br/>26 met Level 2 or 3"]
    F --> G["Group reports of the same problem<br/>18 distinct eligible questions"]
    G --> H["15 published"]
    G --> I["3 carried forward"]
```

All three searches start with the same user question. **A** searches GitHub for terms such as `retry` and `tool_call_id`. **B** searches for what a user might write, such as “ran twice” or “already completed.” **C** gives the original question to a web-enabled model that can choose its own wording and repositories.

Editors screen the opening account with the search route and rank hidden. They read direct matches first, then uncertain ones, alternating A, B and C within each group. This edition excluded 18 issues at screening. Of the 35 read in full, 5 needed more evidence and 4 turned out to be outside scope.

| Completeness | What readers can verify in the source | Editorial decision |
| --- | --- | --- |
| Level 1 | An essential detail is missing, such as the user’s goal or what actually happened. | Hold for more evidence. |
| Level 2 | A traceable issue describes the user’s situation, their goal and an observed outcome or a specific request. | Eligible for publication. |
| Level 3 | Level 2 plus logs, counts, a checkable comparison or independent corroboration. The summary states where that evidence applies. | Eligible, with a three-day ranking advantage. |

**Grouping and ranking.** Reports from different projects can share a question when the user’s goal, the affected action or result, and the observed behavior or request match. Eligible questions are ranked by the newest cited issue’s creation date (UTC), with three days added for Level 3. Ties favor newer original evidence, then the earlier queue entry, then a stable question key. Each edition publishes up to 15 new questions.

## The 15 questions

Open a question number for the editorial summary or a repository link for the original report.

| ID | Question | GitHub sources |
| --- | --- | --- |
| [Q001](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.en.html#Q001) | Can a finished tool result survive a mid-turn exit? | [earendil-works/pi #7053](https://github.com/earendil-works/pi/issues/7053) · [brave/bravebot #5089](https://github.com/brave/bravebot/issues/5089) · [nousresearch/hermes-agent #51089](https://github.com/nousresearch/hermes-agent/issues/51089) |
| [Q002](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.en.html#Q002) | Can the agent finish from a saved tool result after its next model request fails? | [nousresearch/hermes-agent #166952](https://github.com/nousresearch/hermes-agent/issues/166952) · [nousresearch/hermes-agent #166971](https://github.com/nousresearch/hermes-agent/issues/166971) |
| [Q003](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.en.html#Q003) | Why does the same action ask for approval again after restart? | [amaldevice/sasmita #219](https://github.com/amaldevice/sasmita/issues/219) |
| [Q004](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.en.html#Q004) | Why can one failing command run 35 times with only its comment changed? | [nousresearch/hermes-agent #166463](https://github.com/nousresearch/hermes-agent/issues/166463) |
| [Q005](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.en.html#Q005) | Why does the trace stay empty after a deferred search returns? | [virgildotcodes/langfuse-laravel #9](https://github.com/virgildotcodes/langfuse-laravel/issues/9) |
| [Q006](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.en.html#Q006) | Can a task recover once from an unmatched tool result and remember the attempt after restart? | [nightly-labs/openbot #21270](https://github.com/nightly-labs/openbot/issues/21270) |
| [Q007](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.en.html#Q007) | Why can an interrupted tool leave the same conversation unable to continue? | [agentscope-ai/agentscope-java #4448](https://github.com/agentscope-ai/agentscope-java/issues/4448) · [agentscope-ai/agentscope-java #2409](https://github.com/agentscope-ai/agentscope-java/issues/2409) |
| [Q008](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.en.html#Q008) | What happens to reviewed and pending tools when a parallel batch resumes? | [langchain-ai/langgraph #9676](https://github.com/langchain-ai/langgraph/issues/9676) · [microsoft/agent-framework #6910](https://github.com/microsoft/agent-framework/issues/6910) |
| [Q009](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.en.html#Q009) | Will the model still be able to match tool feedback to its call after a retry or resume? | [pydantic/pydantic-ai #12845](https://github.com/pydantic/pydantic-ai/issues/12845) · [cherryhq/cherry-studio #22467](https://github.com/cherryhq/cherry-studio/issues/22467) |
| [Q010](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.en.html#Q010) | Why does the interface show a finished tool as pending after resume or event replay? | [agentscope-ai/agentscope-java #3096](https://github.com/agentscope-ai/agentscope-java/issues/3096) · [anomalyco/opencode #61401](https://github.com/anomalyco/opencode/issues/61401) |
| [Q011](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.en.html#Q011) | Why do checks on an approved tool disappear from the final run record? | [openai/openai-agents-python #5470](https://github.com/openai/openai-agents-python/issues/5470) |
| [Q012](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.en.html#Q012) | Why can tool progress disappear when I reopen a running conversation? | [sandialabs/atlas-ui-3 #1122](https://github.com/sandialabs/atlas-ui-3/issues/1122) |
| [Q013](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.en.html#Q013) | Why does the same interrupted tool resume directly but yield no final answer inside a workflow? | [google/adk-python #7719](https://github.com/google/adk-python/issues/7719) |
| [Q014](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.en.html#Q014) | Should recovery resend an action the external service may already have accepted? | [microsoft/agent-framework #9204](https://github.com/microsoft/agent-framework/issues/9204) · [vercel/eve #5099](https://github.com/vercel/eve/issues/5099) |
| [Q015](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.en.html#Q015) | Why does approving a notification trigger another simulated order? | [openai/openai-agents-python #5239](https://github.com/openai/openai-agents-python/issues/5239) |

[Inspect the issue-by-issue screening record](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.en.html#method)
