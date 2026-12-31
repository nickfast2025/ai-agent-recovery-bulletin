# AI Agent Recovery Bulletin 1.0

**English** · [简体中文](./README.zh-CN.md)

**中文公报**　[第 001 期（创刊号）](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.html) · [第 002 期](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.html) · [第 003 期](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.html) · [第 004 期](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/004/index.html) · [第 005 期](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.html)

When a run stops midway, what happens to a tool that has already finished or an action someone has already approved? This bulletin groups developers’ reports and feature requests across projects. Each question links to the original GitHub issues and explains what was observed.

[Read the bulletin in English](https://nickfast2025.github.io/ai-agent-recovery-bulletin/en/)

## Edition 005 · December 28, 2026

**After reconnecting, what did the agent miss or repeat?**

We found 54 distinct issues across 46 repositories and reviewed 45 in detail. The 40 eligible reports formed 35 questions. Three added evidence to earlier questions and one to a queued candidate. The other 31 joined 53 earlier candidates. Of those 84, we selected **15 new questions** citing **17 issues from 15 repositories**. We also [**updated 16 earlier questions**](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.en.html#updates).

[Edition 001 (inaugural)](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.en.html) · [Edition 002](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.en.html) · [Edition 003](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.en.html) · [Edition 004](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/004/index.en.html) · [Edition 005](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.en.html) · [All 75 questions](https://nickfast2025.github.io/ai-agent-recovery-bulletin/questions.en.html)

## How an issue becomes a bulletin question

```mermaid
flowchart TD
    A["A · Technical terms<br/>18 candidates"]
    B["B · User-visible symptoms<br/>18 candidates"]
    C["C · Model-generated GitHub searches<br/>18 candidates"]
    A --> D["Deduplicate by issue URL<br/>54 issues from 46 repositories"]
    B --> D
    C --> D
    D --> E["Screen for relevance<br/>43 direct matches + 8 uncertain"]
    E --> F["Review 45 issues<br/>40 met Level 2 or 3"]
    F --> G["35 questions, 3 published and 1 queued<br/>31 new candidates"]
    G --> H["Rank 84 questions together"]
    K["53 earlier candidates ranked<br/>1 more withheld"] --> H
    H --> I["15 published"]
    H --> J["69 carried forward"]
```

All three searches start with the same question. **A** searches technical terms such as retry, resume and reconnect. **B** searches symptoms such as a message appearing twice or a record lost on restart. Both sample GitHub issues opened December 22–28. For **C**, a model turned the question into seven searches. The model selected issues opened December 21–28 from GitHub’s search results. All searches end at collection time and include repositories of any size. A and B each rotated through the top seven results of three queries, keeping 18 distinct issues per route. C selected 18 by scenario.

The screening list shows links and summaries of the opening reports, with the search route and rank hidden. We excluded 3 out-of-scope issues at this stage. We read direct matches first, then uncertain cases, alternating A, B and C within each group. We deferred 6 issues for a later read. Of the 45 reviewed, 1 needed more evidence and 4 fell outside the scope. We withheld one earlier candidate from ranking because its source was unavailable. We reviewed the reports without independently reproducing the behavior.

| Completeness | What readers can verify in the source | Editorial decision |
| --- | --- | --- |
| Level 1 | An essential detail is missing, such as the user’s goal or what actually happened. | Hold for more evidence. |
| Level 2 | A traceable issue describes the user’s situation, their goal and an observed outcome or a specific request. | Eligible for publication. |
| Level 3 | Level 2 plus logs, counts, a checkable comparison or independent corroboration. The summary states where that evidence applies. | Eligible, with a three-day ranking advantage. |

**Grouping and ranking.** Reports from different projects can share a question when the user’s goal, the affected action or result, and the observed behavior or request match. Eligible questions are ranked by the newest cited issue’s creation date (UTC), with three days added for Level 3. Ties favor newer original evidence, then the earlier queue entry, then a stable question key. Each edition publishes up to 15 new questions.

## The 15 new questions

Open a question number for the editorial summary or a repository link for the original report.

| ID | Question | GitHub sources |
| --- | --- | --- |
| [Q061](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.en.html#Q061) | Why did a double click on Resend leave the next message stuck? | [sagemathinc/sagebrush #26244](https://github.com/sagemathinc/sagebrush/issues/26244) |
| [Q062](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.en.html#Q062) | I sent two messages. Why can a restart repeat one or lose it? | [nousresearch/hermes-agent #177881](https://github.com/nousresearch/hermes-agent/issues/177881) |
| [Q063](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.en.html#Q063) | Why did a child’s compaction save the parent’s messages again? | [volcengine/openviking #9982](https://github.com/volcengine/openviking/issues/9982) · [volcengine/openviking PR #9985](https://github.com/volcengine/openviking/pull/9985) |
| [Q064](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.en.html#Q064) | Why did the same conversation appear twice after reconnecting? | [satunix/luna #376](https://github.com/satunix/luna/issues/376) · [masoudghanbarii/spiral #4524](https://github.com/masoudghanbarii/spiral/issues/4524) |
| [Q065](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.en.html#Q065) | Why did a finished tool run again when saving its result failed? | [pydantic/pydantic-ai #20482](https://github.com/pydantic/pydantic-ai/issues/20482) · [pydantic/pydantic-ai PR #20617](https://github.com/pydantic/pydantic-ai/pull/20617) |
| [Q066](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.en.html#Q066) | Why can one command resume a cleanly stopped Codex session while another rejects it? | [sympoies/nils-cli #5324](https://github.com/sympoies/nils-cli/issues/5324) · [sympoies/nils-cli PR #5336](https://github.com/sympoies/nils-cli/pull/5336) |
| [Q067](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.en.html#Q067) | Why did the last digit of a tool argument change on replay? | [cloudwego/eino-ext #1105](https://github.com/cloudwego/eino-ext/issues/1105) |
| [Q068](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.en.html#Q068) | Why am I asked again after restart when I already chose Allow once? | [agentloops-dev/agent-loops #10673](https://github.com/agentloops-dev/agent-loops/issues/10673) · [agentloops-dev/agent-loops PR #10755](https://github.com/agentloops-dev/agent-loops/pull/10755) |
| [Q069](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.en.html#Q069) | Does an automatic continuation reset the three-try limit? | [thefreeintelligencecompany/typo #126](https://github.com/thefreeintelligencecompany/typo/issues/126) · [thefreeintelligencecompany/typo PR #170](https://github.com/thefreeintelligencecompany/typo/pull/170) |
| [Q070](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.en.html#Q070) | Can a pane restore my Zaly chat after the terminal manager restarts? | [folke/zaly #151](https://github.com/folke/zaly/issues/151) |
| [Q071](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.en.html#Q071) | Why does every tool call fail after expiry with auto-reconnect on? | [strands-agents/harness-sdk #7527](https://github.com/strands-agents/harness-sdk/issues/7527) |
| [Q072](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.en.html#Q072) | Why did the resumed chat switch to the default account? | [sympoies/nils-cli #5253](https://github.com/sympoies/nils-cli/issues/5253) |
| [Q073](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.en.html#Q073) | Can reconnecting restore committed messages in order? | [skizzay/slickflow #187](https://github.com/skizzay/slickflow/issues/187) |
| [Q074](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.en.html#Q074) | Should I wait for reconnection or request access again? | [masoudghanbarii/spiral #4545](https://github.com/masoudghanbarii/spiral/issues/4545) |
| [Q075](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.en.html#Q075) | Can the chat tell me a helper was lost on restart? | [yuvanshankar30/mesh-router #24](https://github.com/yuvanshankar30/mesh-router/issues/24) · [intrafind/ihub-apps #4667](https://github.com/intrafind/ihub-apps/issues/4667) · [yuvanshankar30/mesh-router PR #69](https://github.com/yuvanshankar30/mesh-router/pull/69) |

Dec 31 correction to Q068: an approved but unused grant was lost. Q066 was verified on 1.47.18. Q069 reopened after a partial fix. Only the Mesh Router report closed for Q075. Q065 has a pending fix. PRs are excluded from issue counts.

## Updates to 16 earlier questions

Updates keep their original numbers and take no slots from new questions. Q001, Q002 and Q014 each gained a new report. Together with new questions, these cover 18 repositories. The other 13 updates follow earlier issues and related pull requests. A merged change alone does not establish how a released version behaves.

**[Q001](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.en.html#Q001) · Can a finished tool result survive a mid-turn exit?**

An OpenChamber user reported about 20 missing results during a migration. Commands ran on the host. Logs show a restart during tool activity, without establishing the cause of every missing result. The related PR was open on December 28. [openchamber/openchamber #9666](https://github.com/openchamber/openchamber/issues/9666) · [openchamber/openchamber PR #9702](https://github.com/openchamber/openchamber/pull/9702)

**[Q002](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.en.html#Q002) · Can the agent finish from a saved tool result after its next model request fails?**

An OpenCode user asks to retry a failed model request after connectivity returns and automatic retries have ended, keeping earlier tool output without sending another message. [anomalyco/opencode #75911](https://github.com/anomalyco/opencode/issues/75911)

**[Q014](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.en.html#Q014) · Should recovery resend an action the external service may already have accepted?**

An offline Nit test requested one append and withheld the response after the write. Reconnecting MCP left two records. Cancelling just that task left one. The test used a temporary directory and a stand-in service. [asheux/nit #384](https://github.com/asheux/nit/issues/384)

**[Q010](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.en.html#Q010) · Why does the interface show a finished tool as pending after resume or event replay?**

OpenCode now matches replayed starts to existing entries so completed steps stay closed. This covers the OpenCode case only. [anomalyco/opencode PR #74465](https://github.com/anomalyco/opencode/pull/74465)

**[Q024](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.en.html#Q024) · My chat is back after reconnecting. Where are the new subagents?**

Gentle Shell requests the child list again after a remote agent is replaced. Sequence numbers from the previous connection had made new events look like duplicates. [Gentleman-Programming/gentle-shell-gpui PR #1216](https://github.com/Gentleman-Programming/gentle-shell-gpui/pull/1216)

**[Q036](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.en.html#Q036) · Why can I read the chat after restart but no longer send a message?**

OpenBot merged a change that recognizes the empty Codex file error. It starts a fresh session in the same chat with saved messages. The empty file remains untouched and interrupted actions are not replayed. [openbot-hub/openbot PR #33797](https://github.com/openbot-hub/openbot/pull/33797)

**[Q041](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.en.html#Q041) · Can a crashed run pick up at its first unfinished step?**

DecafClaw merged support for resuming from incremental checkpoints. RagLeap merged a module whose PR says no caller uses it yet. These changes do not establish default recovery in either product. [lmorchard/decafclaw PR #2762](https://github.com/lmorchard/decafclaw/pull/2762) · [ragleap/ragleap-core PR #2203](https://github.com/ragleap/ragleap-core/pull/2203)

**[Q048](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.en.html#Q048) · Why does an old waiting line still count after the terminal shows completion?**

Agent Deck changed how it reads Linux terminal rows. Both a roster entry and a completion line may start with a dot. The scanner used to skip the completion and reach the old wait. [asheshgoplani/agent-deck PR #3736](https://github.com/asheshgoplani/agent-deck/pull/3736)

**[Q049](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.en.html#Q049) · A follow-up was dispatched. Did the subagent receive it?**

Nacho clears the previous delivery flag and summary when a follow-up starts. It wakes the parent again when the follow-up settles and reports failed dispatches. [OlaHulleberg/nacho PR #306](https://github.com/OlaHulleberg/nacho/pull/306)

**[Q050](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.en.html#Q050) · Why does a finished handoff wait for a background monitor to exit?**

AgentHive changed its completion rule. A valid handoff followed by a quiet agent can now end the task while a background monitor is still running. [vadimzharov/agenthive PR #1175](https://github.com/vadimzharov/agenthive/pull/1175)

**[Q053](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.en.html#Q053) · Why does the chat say there was no answer after a subagent finished?**

OpenBot now asks OpenCode whether the background turn is still active before ending a silent turn with no reply. The wait still has a limit. [openbot-hub/openbot PR #35913](https://github.com/openbot-hub/openbot/pull/35913)

**[Q054](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.en.html#Q054) · Did the agent stop within five seconds of a reply timeout?**

Evener identified a test race. An 80 ms deadline could expire before the simulated provider started, leaving no stop signal to observe. The merged test waits for the provider first. The old failure did not establish continued generation. [prime-radiant-inc/evener PR #9172](https://github.com/prime-radiant-inc/evener/pull/9172)

**[Q056](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.en.html#Q056) · Why does the log blame me for stopping a subagent I never cancelled?**

oh-my-pi merged a correction to abort attribution. A missing provider explanation no longer automatically assigns cancellation to a caller that sent no abort signal. [can1357/oh-my-pi PR #23703](https://github.com/can1357/oh-my-pi/pull/23703)

**[Q057](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.en.html#Q057) · Why is the worker still active after its card says it’s done?**

Both projects merged changes. OpenBot matches early activity to later cards by session ID. Gentle Shell retains the last known state of a task missing from a widget update until it receives a new observation. [openbot-hub/openbot PR #36145](https://github.com/openbot-hub/openbot/pull/36145) · [Gentleman-Programming/gentle-shell-gpui PR #1477](https://github.com/Gentleman-Programming/gentle-shell-gpui/pull/1477)

**[Q059](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.en.html#Q059) · I pressed Esc and said nothing. Why did the agent start again?**

Pax holds automated wake-ups after Esc when no user input is queued. Timers and task reports wait for a prompt or Enter on an empty draft. Background jobs may still be running. [pydantic/pydantic-ai PR #18983](https://github.com/pydantic/pydantic-ai/pull/18983)

**[Q060](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.en.html#Q060) · Why did the agent sleep for 240 seconds for a 40-second check?**

Open Caddie changed its agent prompt to wait on the work directly instead of sleeping for a fixed time. The time saved has not been measured here. [MattPereira/open-caddie PR #722](https://github.com/MattPereira/open-caddie/pull/722)

[Inspect the issue-by-issue screening record](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.en.html#method)
