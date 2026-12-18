# AI Agent Recovery Bulletin 1.0

**English** · [简体中文](./README.zh-CN.md)

**中文公报**　[第 001 期（创刊号）](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.html) · [第 002 期](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.html) · [第 003 期](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.html)

When a run stops midway, what happens to a tool that has already finished or an action someone has already approved? This bulletin groups developers’ reports and feature requests across projects. Each question links to the original GitHub issues and explains what was observed.

[Read the bulletin in English](https://nickfast2025.github.io/ai-agent-recovery-bulletin/en/)

## Edition 003 · December 18, 2026

**The chat is still there. Is the agent picking up the right task?**

We found 53 distinct issues across 44 repositories and read 45 in full. The 34 eligible reports formed 32 questions. Another 16 carried over from previous editions. Of those 48, we selected **15 new questions** citing **17 issues from 14 repositories**. We also [**updated 4 earlier questions**](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.en.html#updates).

[Edition 001 (inaugural)](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.en.html) · [Edition 002](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.en.html) · [Edition 003](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.en.html) · [All 45 questions](https://nickfast2025.github.io/ai-agent-recovery-bulletin/questions.en.html)

## How an issue becomes a bulletin question

```mermaid
flowchart TD
    A["A · Technical terms<br/>18 candidates"]
    B["B · User-visible symptoms<br/>18 candidates"]
    C["C · Model-generated GitHub searches<br/>18 candidates"]
    A --> D["Deduplicate by issue URL<br/>53 issues from 44 repositories"]
    B --> D
    C --> D
    D --> E["Screen for relevance<br/>33 direct matches + 13 uncertain"]
    E --> F["Read 45 issues in full<br/>34 met Level 2 or 3"]
    F --> G["Group reports of the same problem<br/>32 distinct questions"]
    G --> H["Rank 48 questions together"]
    K["17 from the previous queue<br/>1 withheld, 16 ranked"] --> H
    H --> I["15 published"]
    H --> J["33 carried forward"]
```

All three searches start with the same question. **A** searches technical terms such as resume and checkpoint. **B** searches symptoms such as a lost conversation or a run still waiting after approval. Both sample GitHub issues opened December 14–18. For **C**, a model turned the question into seven searches. General web search was unavailable, so the model selected issues opened December 12–18 from GitHub’s search results. All searches end at collection time and include repositories of any size.

The screening list shows issue links and opening text, with the search route and rank hidden. We excluded 7 out-of-scope issues at this stage. We read direct matches first, then uncertain cases, alternating A, B and C within each group. We deferred 1 issue for a later read. Of the 45 read in full, 5 needed more evidence and 6 fell outside the scope. We withheld one earlier candidate from ranking because its source was unavailable. We reviewed the reports without independently reproducing the behavior.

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
| [Q031](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.en.html#Q031) | Why does my phone say “thinking” when my computer is waiting for approval? | [openbot-hub/openbot #33952](https://github.com/openbot-hub/openbot/issues/33952) |
| [Q032](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.en.html#Q032) | If the session is lost on restart, does the bot remember what I asked? | [kristenjestin/flottille #2004](https://github.com/kristenjestin/flottille/issues/2004) · [KristenJestin/flottille PR #2010](https://github.com/KristenJestin/flottille/pull/2010) |
| [Q033](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.en.html#Q033) | Why does my chat get an idle cleanup less than ten seconds after a reply? | [can1357/oh-my-pi #23263](https://github.com/can1357/oh-my-pi/issues/23263) |
| [Q034](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.en.html#Q034) | Why did Resume pick the same task number in another project? | [jorgelrj/claude-skills #180](https://github.com/jorgelrj/claude-skills/issues/180) · [jorgelrj/claude-skills PR #186](https://github.com/jorgelrj/claude-skills/pull/186) |
| [Q035](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.en.html#Q035) | My document was still unsent. Why did the agent ask for a new task after compaction? | [stablyai/orca #71748](https://github.com/stablyai/orca/issues/71748) |
| [Q036](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.en.html#Q036) | Why can I read the chat after restart but no longer send a message? | [openbot-hub/openbot #33050](https://github.com/openbot-hub/openbot/issues/33050) |
| [Q037](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.en.html#Q037) | Why does the terminal still say it needs me after I approve? | [stablyai/orca #72261](https://github.com/stablyai/orca/issues/72261) |
| [Q038](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.en.html#Q038) | Why did my session get replaced while it was still handling my message? | [niradler/orc #811](https://github.com/niradler/orc/issues/811) · [niradler/orc PR #821](https://github.com/niradler/orc/pull/821) · [niradler/orc PR #851](https://github.com/niradler/orc/pull/851) |
| [Q039](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.en.html#Q039) | Why is a hidden window holding another project’s chat after I switch back? | [kirodotdev/kiro #12853](https://github.com/kirodotdev/kiro/issues/12853) |
| [Q040](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.en.html#Q040) | Why did a refresh leave just an error after about 20 queries? | [getnao/nao #3116](https://github.com/getnao/nao/issues/3116) |
| [Q041](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.en.html#Q041) | Can a crashed run pick up at its first unfinished step? | [lmorchard/decafclaw #2664](https://github.com/lmorchard/decafclaw/issues/2664) · [ragleap/ragleap-core #2082](https://github.com/ragleap/ragleap-core/issues/2082) · [mathieu-le-gouill/agent-platform #9](https://github.com/mathieu-le-gouill/agent-platform/issues/9) |
| [Q042](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.en.html#Q042) | Why did the first request after compaction go out twice in a mock test? | [anthropics/claude-code #117637](https://github.com/anthropics/claude-code/issues/117637) |
| [Q043](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.en.html#Q043) | Why did my terminal try to resume a test conversation after restart? | [jmmaranan/ship-herdr #48](https://github.com/jmmaranan/ship-herdr/issues/48) |
| [Q044](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.en.html#Q044) | Why does a text-only follow-up still hit the image limit after I resume? | [google-antigravity/antigravity-cli #2584](https://github.com/google-antigravity/antigravity-cli/issues/2584) |
| [Q045](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.en.html#Q045) | Why does resuming the workflow prompt me about the same tool again? | [mathieu-le-gouill/agent-platform #19](https://github.com/mathieu-le-gouill/agent-platform/issues/19) |

Links marked PR point to related code changes and are excluded from issue counts.

## Updates to 4 earlier questions

Updates retain the original question numbers and take no slots from new questions. We track these links separately from this edition’s search sample.

**[Q013](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.en.html#Q013) · Why does the same interrupted tool resume directly but yield no final answer inside a workflow?**

New Google ADK tests resume an earlier run after another run used the same node. The author reports that 1 of 14 recovery cases passed on the base revision and all 14 on the patch with SQLite and a scripted model. A cancelled tool returned its saved abort. After an abrupt exit each pending call ran once on replay. The patch is open and was not tested in the reporter’s environment. [google/adk-python PR #8301](https://github.com/google/adk-python/pull/8301) · [google/adk-python · 737a9137](https://github.com/google/adk-python/commit/737a9137f4dbc50c10b0fbda4bd977b462450f36)

**[Q019](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.en.html#Q019) · Why did eight worker processes come back after their parent tasks were cancelled?**

The earlier fix also hid live workers from Paseo’s subagent list. A follow-up merged into pi-integration lets Paseo reconnect to running workers while keeping stopped workers available for history reads only. We haven’t verified a release. [taugoust/paseo #84](https://github.com/taugoust/paseo/issues/84) · [taugoust/paseo PR #85](https://github.com/taugoust/paseo/pull/85)

**[Q022](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.en.html#Q022) · Can the agent stop on time if the model never replies?**

NodeDeck added a default 60-second deadline for an assistant request. On timeout, the assistant stops waiting and signals cancellation to the provider. The commit closed the issue. We haven’t verified when remote computation stops. [mwbreur/NodeDeck · e37e4156](https://github.com/mwbreur/NodeDeck/commit/e37e4156c5824842907a5a2f168715e1caab6e78)

**[Q025](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.en.html#Q025) · The scheduled job succeeded. Where is the child’s report?**

A new test found the child’s report in the parent’s next model request. An empty parent reply failed the job, while [SILENT] counted as success. Neither queued a message. With a substantive reply, the queue held one message containing only the parent’s text. The test used a scripted model and stopped at the queue, before any Telegram send. [NousResearch/hermes-agent #167733 comment](https://github.com/NousResearch/hermes-agent/issues/167733#issuecomment-7711265385)

[Inspect the issue-by-issue screening record](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.en.html#method)
