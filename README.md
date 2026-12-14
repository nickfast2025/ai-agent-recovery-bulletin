# AI Agent Recovery Bulletin 1.0

**English** · [简体中文](./README.zh-CN.md)

**中文公报**　[第 001 期（创刊号）](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.html) · [第 002 期](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.html)

When a run stops midway, what happens to a tool that has already finished or an action someone has already approved? This bulletin groups developers’ reports and feature requests across projects. Each question links to the original GitHub issues and explains what was observed.

[Read the bulletin in English](https://nickfast2025.github.io/ai-agent-recovery-bulletin/en/)

## Edition 002 · December 14, 2026

**When an agent disconnects or restarts, which tasks should stop and which should continue?**

We found 52 distinct issues across 41 repositories and read 42 in full. The 37 eligible reports formed 29 questions. Three more carried over from the first edition. Of those 32, we selected **15 new questions** citing **19 issues from 18 repositories**.

[Read edition 002](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.en.html) · [Inaugural edition](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.en.html) · [All 30 questions](https://nickfast2025.github.io/ai-agent-recovery-bulletin/questions.en.html)

## How an issue becomes a bulletin question

```mermaid
flowchart TD
    A["A · Technical terms<br/>18 candidates"]
    B["B · Symptoms users describe<br/>18 candidates"]
    C["C · Web search by a model<br/>17 candidates"]
    A --> D["Deduplicate by issue URL<br/>52 issues from 41 repositories"]
    B --> D
    C --> D
    D --> E["Screen for relevance<br/>35 direct matches + 7 uncertain"]
    E --> F["Read 42 issues in full<br/>37 met Level 2 or 3"]
    F --> G["Group reports of the same problem<br/>29 distinct questions"]
    G --> H["Rank 32 questions together"]
    K["3 from the previous queue"] --> H
    H --> I["15 published"]
    H --> J["17 carried forward"]
```

All three searches start with the same user question. **A** searches technical terms such as cancel and subagent. **B** searches symptoms such as “keeps running” after cancellation. Both sample GitHub issues opened since December 1. **C** lets a web-enabled model choose queries and repositories, including older cases. One inaccessible link was excluded before screening.

The screening list hides search routes and ranks. Editors read direct matches first, then uncertain ones, alternating A, B and C within each group. This edition excluded 10 issues at screening. Of the 42 read in full, three needed more evidence and two fell outside the scope. We reviewed the reports without independently reproducing the behavior.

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
| [Q016](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.en.html#Q016) | Why did a new agent reuse an old ID and exit before the review started? | [shinaoka/agent-swarm #143](https://github.com/shinaoka/agent-swarm/issues/143) |
| [Q017](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.en.html#Q017) | After restart I see only a subagent notice. Where did my chat history go? | [openclaw/openclaw #219981](https://github.com/openclaw/openclaw/issues/219981) |
| [Q018](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.en.html#Q018) | I cancelled the parent run. Why did its child keep working? | [cbevard1/aegra #3](https://github.com/cbevard1/aegra/issues/3) · [cbevard1/langhost #3](https://github.com/cbevard1/langhost/issues/3) |
| [Q019](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.en.html#Q019) | Why did eight worker processes come back after their parent tasks were cancelled? | [taugoust/paseo #78](https://github.com/taugoust/paseo/issues/78) |
| [Q020](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.en.html#Q020) | Why can I read a child’s result after restart but no longer follow its live chat? | [microsoft/vscode #353244](https://github.com/microsoft/vscode/issues/353244) |
| [Q021](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.en.html#Q021) | The parent’s reply is in the transcript. Why is it missing from chat? | [microsoft/vscode #353096](https://github.com/microsoft/vscode/issues/353096) |
| [Q022](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.en.html#Q022) | Can the agent stop on time if the model never replies? | [mwbreur/nodedeck #62](https://github.com/mwbreur/nodedeck/issues/62) |
| [Q023](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.en.html#Q023) | Can an idle session stay open while its background work continues? | [theogmiguel/houston #1015](https://github.com/theogmiguel/houston/issues/1015) |
| [Q024](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.en.html#Q024) | My chat is back after reconnecting. Where are the new subagents? | [gentleman-programming/gentle-shell-gpui #1173](https://github.com/gentleman-programming/gentle-shell-gpui/issues/1173) |
| [Q025](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.en.html#Q025) | The scheduled job succeeded. Where is the child’s report? | [nousresearch/hermes-agent #167733](https://github.com/nousresearch/hermes-agent/issues/167733) |
| [Q026](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.en.html#Q026) | The child stopped. Why is the parent still trying to close? | [temporal-community/temporal-agent-kit #362](https://github.com/temporal-community/temporal-agent-kit/issues/362) |
| [Q027](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.en.html#Q027) | Why does the model keep generating after the client disconnects? | [google/adk-java #1618](https://github.com/google/adk-java/issues/1618) · [google/adk-js #1480](https://github.com/google/adk-js/issues/1480) · [hivenetoss/hivenet_router #170](https://github.com/hivenetoss/hivenet_router/issues/170) |
| [Q028](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.en.html#Q028) | Can I see what is still running before I take over a session? | [ahmadhanif12/relay #50](https://github.com/ahmadhanif12/relay/issues/50) |
| [Q029](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.en.html#Q029) | If a subagent ignores cancellation, how long does the main session wait? | [dunecache/crush #22](https://github.com/dunecache/crush/issues/22) |
| [Q030](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.en.html#Q030) | I cancelled the tool call. Did the MCP server get the message? | [agno-agi/agno #12198](https://github.com/agno-agi/agno/issues/12198) · [cline/cline #15960](https://github.com/cline/cline/issues/15960) |

[Inspect the issue-by-issue screening record](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.en.html#method)
