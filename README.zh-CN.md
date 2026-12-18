# AI Agent 中断与恢复问题公报 1.0

[English](./README.md) · **简体中文**

**[第 001 期（创刊号）](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.html) · [第 002 期](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.html) · [第 003 期](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.html)** · [全部 45 道问题](https://nickfast2025.github.io/ai-agent-recovery-bulletin/questions.html)

这份公报整理开发者在 Agent 中断、恢复和重试时遇到的问题。你可以按现象找题，比较不同项目的报告，再回到 GitHub 原帖核对。

## 第 003 期 · 2026-12-18

**对话还在，Agent 接着做的还是刚才那件事吗？**

本期从 44 个仓库找到 53 条原帖，精读 45 条。其中 34 条达到收录标准，归并成 32 道独立问题。加上往期顺延的 16 道，共 48 道参与排序。本期刊登 **15 道新题**，引用 **14 个仓库的 17 条原帖**。另有 [**4 道往期问题更新**](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.html#updates)。

## 一条原帖怎样成为公报里的一道题？

```mermaid
flowchart TD
    A["A · 搜技术词<br/>18 条候选"]
    B["B · 搜用户看到的现象<br/>18 条候选"]
    C["C · 模型扩写后搜 GitHub<br/>18 条候选"]
    A --> D["按原帖地址去重<br/>44 个仓库，53 条原帖"]
    B --> D
    C --> D
    D --> E["按切题程度初筛<br/>33 条直接相关，13 条待核对"]
    E --> F["精读 45 条原帖<br/>34 条达到二级或三级"]
    F --> G["跨项目合并同一问题<br/>32 道独立问题"]
    G --> H["48 道共同排序"]
    K["往期顺延 17 道<br/>1 道暂缓，16 道参加排序"] --> H
    H --> I["本期刊登 15 道"]
    H --> J["33 道顺延"]
```

三路都从同一个用户问题出发。**A 路**搜 resume、checkpoint 等技术词。**B 路**搜“对话丢了”“已经批准，还在等”等现象。两路取样 12 月 14 日至 18 日新开的 GitHub Issue。**C 路**由模型把原话扩写成 7 组查询。通用网页搜索未连通，本轮从 GitHub 官方搜索结果中按场景选帖，范围扩至 12 月 12 日至 18 日。三路均截至取样时，不限仓库和星数。

初筛清单只列原帖地址和开帖内容，不显示检索路线和名次。本轮初筛排除 7 条范围外的原帖。先读直接相关的，再读待核对的，同一档按 A、B、C 轮流取帖。有 1 条留待精读。精读的 45 条中，5 条材料待补，6 条超出范围。另有 1 道往期候选的原帖暂时无法访问，未参与本期排序。题卡依据原帖整理，本期未独立复现。

| 完整度 | 读者能从原帖核对什么 | 怎么处理 |
| --- | --- | --- |
| 一级 | 还缺关键事实，例如用户要完成哪一步，或实际发生了什么。 | 暂存，等证据补齐再审。 |
| 二级 | 出处可查，能说清用户的场景、目标，以及实际表现或具体诉求。 | 可参与当期排选。 |
| 三级 | 在二级基础上，还有日志、次数、可核对的对照或独立印证，并注明这些证据适用于什么场景。 | 可参与排选，按晚三天的日期参与排名。 |

**怎样合题和排序？** 用户目标、受影响的动作或结果、实际表现或诉求都相同，就可以把不同项目的原帖并为一道题。可刊题按所引原帖中最新的创建日（UTC）排序，三级在这个日期上加三天。排序日相同，先看谁的原始证据更新。两项日期都相同，再按首次入队先后、稳定问题标识排序。每期最多刊登 15 道新题。

## 本期 15 道新题

点题号看完整题卡，点仓库和编号看 GitHub 原帖。

| 题号 | 使用者遇到的问题 | GitHub 原帖 |
| --- | --- | --- |
| [Q031](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.html#Q031) | 电脑上等我批准，手机怎么只显示“思考中”？ | [openbot-hub/openbot #33952](https://github.com/openbot-hub/openbot/issues/33952) |
| [Q032](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.html#Q032) | 重启后找不到原会话，助手还记得我交代的事吗？ | [kristenjestin/flottille #2004](https://github.com/kristenjestin/flottille/issues/2004) · [KristenJestin/flottille PR #2010](https://github.com/KristenJestin/flottille/pull/2010) |
| [Q033](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.html#Q033) | 刚答完还不到十秒，怎么就算闲置太久，开始压缩对话了？ | [can1357/oh-my-pi #23263](https://github.com/can1357/oh-my-pi/issues/23263) |
| [Q034](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.html#Q034) | 明明选了这个项目，怎么接着跑了另一个项目的同号任务？ | [jorgelrj/claude-skills #180](https://github.com/jorgelrj/claude-skills/issues/180) · [jorgelrj/claude-skills PR #186](https://github.com/jorgelrj/claude-skills/pull/186) |
| [Q035](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.html#Q035) | 文档还没发出去，压缩对话后怎么又问我要做什么？ | [stablyai/orca #71748](https://github.com/stablyai/orca/issues/71748) |
| [Q036](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.html#Q036) | 聊天记录还在，重启后怎么一句新话也发不出去？ | [openbot-hub/openbot #33050](https://github.com/openbot-hub/openbot/issues/33050) |
| [Q037](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.html#Q037) | 我已经点了允许，终端怎么还显示在等我？ | [stablyai/orca #72261](https://github.com/stablyai/orca/issues/72261) |
| [Q038](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.html#Q038) | 原会话还在处理我的消息，怎么就被换掉了？ | [niradler/orc #811](https://github.com/niradler/orc/issues/811) · [niradler/orc PR #821](https://github.com/niradler/orc/pull/821) · [niradler/orc PR #851](https://github.com/niradler/orc/pull/851) |
| [Q039](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.html#Q039) | 切回原项目后，哪个窗口还占着另一个项目的对话？ | [kirodotdev/kiro #12853](https://github.com/kirodotdev/kiro/issues/12853) |
| [Q040](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.html#Q040) | 助手已查了约 20 次数据库，怎么一刷新就只剩报错？ | [getnao/nao #3116](https://github.com/getnao/nao/issues/3116) |
| [Q041](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.html#Q041) | 任务跑到一半退出，能从第一个没做完的步骤接着跑吗？ | [lmorchard/decafclaw #2664](https://github.com/lmorchard/decafclaw/issues/2664) · [ragleap/ragleap-core #2082](https://github.com/ragleap/ragleap-core/issues/2082) · [mathieu-le-gouill/agent-platform #9](https://github.com/mathieu-le-gouill/agent-platform/issues/9) |
| [Q042](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.html#Q042) | 模拟测试里，压缩对话后的第一条请求为什么发了两次？ | [anthropics/claude-code #117637](https://github.com/anthropics/claude-code/issues/117637) |
| [Q043](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.html#Q043) | 重启后，终端怎么拿着测试用的编号去找我的对话？ | [jmmaranan/ship-herdr #48](https://github.com/jmmaranan/ship-herdr/issues/48) |
| [Q044](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.html#Q044) | 恢复后我只发了文字，怎么还在报图片超限？ | [google-antigravity/antigravity-cli #2584](https://github.com/google-antigravity/antigravity-cli/issues/2584) |
| [Q045](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.html#Q045) | 工作流一恢复，同一个工具怎么又问我要批准？ | [mathieu-le-gouill/agent-platform #19](https://github.com/mathieu-le-gouill/agent-platform/issues/19) |

题目旁标注 PR 的链接供核对修复记录，不计入原帖数。

## 往期问题更新 · 4

更新沿用原题号，不占新题名额。进展链接单列，不计入本期检索样本。

**[Q013](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.html#Q013) · 直接运行能接回同一工具，放进工作流后为什么没有最终回答？**

Google ADK 的一组新测试让同一节点先后处理两个任务，再回头恢复前一个。提案作者报告，用 SQLite 和脚本模型做的 14 个恢复用例，原版通过 1 个，改动后全通过。取消过的工具交回原来的中止记录，进程突然退出时，没完成的调用各重试一次。改动尚未合并，也未在原用户环境复测。 [google/adk-python PR #8301](https://github.com/google/adk-python/pull/8301) · [google/adk-python · 737a9137](https://github.com/google/adk-python/commit/737a9137f4dbc50c10b0fbda4bd977b462450f36)

**[Q019](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.html#Q019) · 上级任务已经取消，重启后怎么又启动了八个子进程？**

上次拦住了重启后不该复活的助手，仍在运行的助手却也从列表里消失了。Paseo 在 pi-integration 分支合入了第二次修正。还在运行的助手可以重新接入，已停止的助手只能查看历史。尚未核实发布版本。 [taugoust/paseo #84](https://github.com/taugoust/paseo/issues/84) · [taugoust/paseo PR #85](https://github.com/taugoust/paseo/pull/85)

**[Q022](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.html#Q022) · 模型一直不回话，Agent 能在约定时间内停下来吗？**

NodeDeck 已给助手请求加上默认 60 秒的时限。到时，助手会停止等待，并向模型请求发出取消信号。原帖随提交关闭。远端模型是否也随即停止计算，尚未验证。 [mwbreur/NodeDeck · e37e4156](https://github.com/mwbreur/NodeDeck/commit/e37e4156c5824842907a5a2f168715e1caab6e78)

**[Q025](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.html#Q025) · 定时任务显示成功，子助手的报告怎么没发来？**

一组新对照确认，子助手的报告已进入主助手的下一次模型请求。主助手留空时任务报错，返回 [SILENT] 时任务显示成功，两次投递队列都为空。主助手写了正文时，队列里才出现一条消息，内容只有主助手的回复。实验使用模拟模型，查到入队为止，未实发 Telegram。 [NousResearch/hermes-agent #167733 留言](https://github.com/NousResearch/hermes-agent/issues/167733#issuecomment-7711265385)

[逐条查看原帖筛选记录](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.html#method)
