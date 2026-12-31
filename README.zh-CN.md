# AI Agent 中断与恢复问题公报 1.0

[English](./README.md) · **简体中文**

**[第 001 期（创刊号）](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/001/index.html) · [第 002 期](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/002/index.html) · [第 003 期](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/003/index.html) · [第 004 期](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/004/index.html) · [第 005 期](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.html)** · [全部 75 道问题](https://nickfast2025.github.io/ai-agent-recovery-bulletin/questions.html)

这份公报整理开发者在 Agent 中断、恢复和重试时遇到的问题。你可以按现象找题，比较不同项目的报告，再回到 GitHub 原帖核对。

## 第 005 期 · 2026-12-28

**重连后，Agent 漏了哪一步，又重复了哪一步？**

本期从 46 个仓库找到 54 条原帖，精读 45 条。其中 40 条达到收录标准，归并为 35 道问题。3 道补充了已刊问题，1 道补充了原有候选，新增 31 道候选。加上往期顺延的 53 道，共 84 道参与排序。本期刊登 **15 道新题**，引用 **15 个仓库的 17 条原帖**。另有 [**16 道往期问题更新**](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.html#updates)。

## 一条原帖怎样成为公报里的一道题？

```mermaid
flowchart TD
    A["A · 搜技术词<br/>18 条候选"]
    B["B · 搜用户看到的现象<br/>18 条候选"]
    C["C · 模型扩写后搜 GitHub<br/>18 条候选"]
    A --> D["按原帖地址去重<br/>46 个仓库，54 条原帖"]
    B --> D
    C --> D
    D --> E["按切题程度初筛<br/>43 条直接相关，8 条待核对"]
    E --> F["精读 45 条原帖<br/>40 条达到二级或三级"]
    F --> G["合为 35 题，3 道已刊，1 道已在队列<br/>新增 31 道候选"]
    G --> H["84 道共同排序"]
    K["往期顺延 53 道参加排序<br/>另有 1 道暂缓"] --> H
    H --> I["本期刊登 15 道"]
    H --> J["69 道顺延"]
```

三路都从同一个用户问题出发。**A 路**搜 retry、resume、reconnect 等技术词。**B 路**搜“消息发了两遍”“重启后记录丢了”等现象。两路取样 12 月 22 日至 28 日新开的 GitHub Issue。**C 路**由模型把原话扩写成 7 组查询。本轮从 GitHub 官方搜索结果中按场景选帖，范围扩至 12 月 21 日至 28 日。三路均截至取样时，不限仓库和星数。A、B 各自轮取 3 组查询的前 7 条结果，去重后各留 18 条。C 按场景选取 18 条。

初筛清单只列原帖地址和开帖摘要，不显示检索路线和名次。本轮初筛排除 3 条范围外的原帖。先读直接相关的，再读待核对的，同一档按 A、B、C 轮流取帖。有 6 条留待精读。精读的 45 条中，1 条材料待补，4 条超出范围。另有 1 道往期候选的原帖暂时无法访问，未参与本期排序。题卡依据原帖整理，本期未独立复现。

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
| [Q061](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.html#Q061) | 上一条消息点了两次“重发”，怎么下一条就发不出去了？ | [sagemathinc/sagebrush #26244](https://github.com/sagemathinc/sagebrush/issues/26244) |
| [Q062](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.html#Q062) | 两条消息都发了，重启后怎么有时多一条，有时少一条？ | [nousresearch/hermes-agent #177881](https://github.com/nousresearch/hermes-agent/issues/177881) |
| [Q063](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.html#Q063) | 子助手压缩了一次对话，主助手的旧消息怎么又存了一遍？ | [volcengine/openviking #9982](https://github.com/volcengine/openviking/issues/9982) · [volcengine/openviking PR #9985](https://github.com/volcengine/openviking/pull/9985) |
| [Q064](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.html#Q064) | 断线重连后，同一段对话为什么出现了两遍？ | [satunix/luna #376](https://github.com/satunix/luna/issues/376) · [masoudghanbarii/spiral #4524](https://github.com/masoudghanbarii/spiral/issues/4524) |
| [Q065](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.html#Q065) | 工具已经跑完，只因结果存不下来，就得从头再跑吗？ | [pydantic/pydantic-ai #20482](https://github.com/pydantic/pydantic-ai/issues/20482) · [pydantic/pydantic-ai PR #20617](https://github.com/pydantic/pydantic-ai/pull/20617) |
| [Q066](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.html#Q066) | 正常退出的 Codex 会话，一种方式能接回，另一种怎么说找不到来源？ | [sympoies/nils-cli #5324](https://github.com/sympoies/nils-cli/issues/5324) · [sympoies/nils-cli PR #5336](https://github.com/sympoies/nils-cli/pull/5336) |
| [Q067](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.html#Q067) | 把上次的工具调用交回模型，参数里的编号怎么少了 1？ | [cloudwego/eino-ext #1105](https://github.com/cloudwego/eino-ext/issues/1105) |
| [Q068](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.html#Q068) | 已经点过“允许一次”，重启后为什么又要我批准？ | [agentloops-dev/agent-loops #10673](https://github.com/agentloops-dev/agent-loops/issues/10673) · [agentloops-dev/agent-loops PR #10755](https://github.com/agentloops-dev/agent-loops/pull/10755) |
| [Q069](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.html#Q069) | 连续失败三次就停，插件让它继续时又能再试三次吗？ | [thefreeintelligencecompany/typo #126](https://github.com/thefreeintelligencecompany/typo/issues/126) · [thefreeintelligencecompany/typo PR #170](https://github.com/thefreeintelligencecompany/typo/pull/170) |
| [Q070](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.html#Q070) | 终端管理器重启后，能把原来的 Zaly 对话一起带回来吗？ | [folke/zaly #151](https://github.com/folke/zaly/issues/151) |
| [Q071](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.html#Q071) | 开着自动重连，工具会话过期后怎么每次调用都报错？ | [strands-agents/harness-sdk #7527](https://github.com/strands-agents/harness-sdk/issues/7527) |
| [Q072](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.html#Q072) | 聊天接回来了，怎么换成默认账号在用了？ | [sympoies/nils-cli #5253](https://github.com/sympoies/nils-cli/issues/5253) |
| [Q073](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.html#Q073) | 网络恢复后，掉线期间已保存的消息能按顺序补回来吗？ | [skizzay/slickflow #187](https://github.com/skizzay/slickflow/issues/187) |
| [Q074](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.html#Q074) | 连接断了，我该等它自动回来，还是需要重新申请访问？ | [masoudghanbarii/spiral #4545](https://github.com/masoudghanbarii/spiral/issues/4545) |
| [Q075](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.html#Q075) | 重启时子助手失联了，主对话能告诉我它没回来吗？ | [yuvanshankar30/mesh-router #24](https://github.com/yuvanshankar30/mesh-router/issues/24) · [intrafind/ihub-apps #4667](https://github.com/intrafind/ihub-apps/issues/4667) · [yuvanshankar30/mesh-router PR #69](https://github.com/yuvanshankar30/mesh-router/pull/69) |

12 月 31 日回查，Q068 更正为已批准但尚未使用的授权丢失。Q066 已在 1.47.18 复测，Q069 部分修复后重开。Q075 仅 Mesh Router 一帖关闭，Q065 的改动仍待合并。PR 不计入原帖数。

## 往期问题更新 · 16

更新沿用原题号，不占新题名额。Q001、Q002、Q014 各新增一条原帖，连同新题共引用 18 个仓库。另 13 道更新来自对往期原帖和相关 PR 的回查。合入代码后，具体版本的表现仍需另行验证。

**[Q001](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.html#Q001) · 工具已经交出结果，中途退出后还能找回来吗？**

OpenChamber 的迁移记录里，主机执行了命令，模型却收到缺少结果的提示，连续约 20 次。日志显示自动升级重启与工具运行重叠，尚不能把每次缺失都归因于升级。截至 12 月 28 日，相关 PR 尚未合并。 [openchamber/openchamber #9666](https://github.com/openchamber/openchamber/issues/9666) · [openchamber/openchamber PR #9702](https://github.com/openchamber/openchamber/pull/9702)

**[Q002](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.html#Q002) · 工具已经读到答案，下一步模型请求出错后能接着答吗？**

一位 OpenCode 用户断网后等到重试结束，想直接重试失败的模型请求，保留已经拿到的工具结果，省去再发一句“继续”。这是功能诉求。 [anomalyco/opencode #75911](https://github.com/anomalyco/opencode/issues/75911)

**[Q014](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.html#Q014) · 外部系统可能已经受理，断线后还应该重发吗？**

Nit 的离线测试只要求追加一条记录。写入后暂不回传结果，此时重连 MCP，文件最后有两条记录。改成只取消这项任务，文件里是一条。测试用的是临时目录和模拟服务。 [asheux/nit #384](https://github.com/asheux/nit/issues/384)

**[Q010](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.html#Q010) · 工具已经完成，恢复或重放事件后为什么界面又在等待？**

OpenCode 合入了客户端修复。重放开始事件时先匹配现有记录，避免把已完成步骤重新打开。改动只涉及这道题里的 OpenCode 案例。 [anomalyco/opencode PR #74465](https://github.com/anomalyco/opencode/pull/74465)

**[Q024](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.html#Q024) · 重连后对话回来了，怎么找不到刚启动的子助手？**

Gentle Shell 已合入修复。远程助手被替换后，界面会重新请求子助手列表。旧连接用过的序号曾让新事件被误当成重复消息。 [Gentleman-Programming/gentle-shell-gpui PR #1216](https://github.com/Gentleman-Programming/gentle-shell-gpui/pull/1216)

**[Q036](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.html#Q036) · 聊天记录还在，重启后怎么一句新话也发不出去？**

OpenBot 合入了对 Codex 空会话文件报错的处理。它会在原聊天里启动新会话，带上已保存的消息。空文件保持原样，中断的动作不会自动重跑。 [openbot-hub/openbot PR #33797](https://github.com/openbot-hub/openbot/pull/33797)

**[Q041](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.html#Q041) · 任务跑到一半退出，能从第一个没做完的步骤接着跑吗？**

DecafClaw 已合入按增量存档续跑的代码。RagLeap 也合入了恢复模块，但该 PR 明说还没有调用方。两项合并都不能证明产品已默认开启自动恢复。 [lmorchard/decafclaw PR #2762](https://github.com/lmorchard/decafclaw/pull/2762) · [ragleap/ragleap-core PR #2203](https://github.com/ragleap/ragleap-core/pull/2203)

**[Q048](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.html#Q048) · 终端已经写着“完成”，上一行的“等待中”还算数吗？**

Agent Deck 修正了 Linux 下的行识别。完成提示和助手名单都可能以圆点开头，原来扫描时会跳过完成提示，继续读到旧的等待行。 [asheshgoplani/agent-deck PR #3736](https://github.com/asheshgoplani/agent-deck/pull/3736)

**[Q049](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.html#Q049) · 追问同一个子助手，明明说“已派发”，它收到新消息了吗？**

Nacho 已合入改动。追问开始时清掉上一轮的交付标记和摘要，完成后重新通知主助手。追问发不出去时也要报告失败。 [OlaHulleberg/nacho PR #306](https://github.com/OlaHulleberg/nacho/pull/306)

**[Q050](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.html#Q050) · 交接记录已经写好了，为什么还要等后台监控退出？**

AgentHive 调整了完成条件。助手写出有效交接并安静下来后，任务就可以结束，即使后台监控还没有退出。 [vadimzharov/agenthive PR #1175](https://github.com/vadimzharov/agenthive/pull/1175)

**[Q053](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.html#Q053) · 子助手交卷了，主对话怎么只说“没有回答”？**

OpenBot 已调整后台等待。没有回复文字时，它会先问 OpenCode 这一轮是否还在运行，避免仅因安静了 15 秒就结束。等待仍有上限。 [openbot-hub/openbot PR #35913](https://github.com/openbot-hub/openbot/pull/35913)

**[Q054](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.html#Q054) · 等回复超时了，助手在五秒内停下来了吗？**

Evener 找到了一种测试误报。80 毫秒的期限可能早于模拟服务开始工作，因而等不到它的停止信号。合入的测试会先等子任务到达服务，再开始计时。原失败不足以证明生成仍在继续。 [prime-radiant-inc/evener PR #9172](https://github.com/prime-radiant-inc/evener/pull/9172)

**[Q056](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.html#Q056) · 我没按停止，怎么说是我取消了子助手？**

oh-my-pi 合入了中止原因的修正。模型服务没有给原因时，缺少调用方取消信号的情况不再一律写成调用方取消。 [can1357/oh-my-pi PR #23703](https://github.com/can1357/oh-my-pi/pull/23703)

**[Q057](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.html#Q057) · 任务卡已经说结束了，怎么还能看见它继续干活？**

两个项目都合入了改动。OpenBot 按会话编号把提前到达的运行状态交给稍后创建的任务卡。Gentle Shell 会保留暂时从列表消失的任务状态，等下一份记录确认。 [openbot-hub/openbot PR #36145](https://github.com/openbot-hub/openbot/pull/36145) · [Gentleman-Programming/gentle-shell-gpui PR #1477](https://github.com/Gentleman-Programming/gentle-shell-gpui/pull/1477)

**[Q059](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.html#Q059) · 刚按 Esc 停下来，没说话，助手怎么又开工了？**

Pax 合入了暂停自动唤醒的改动。按 Esc 且没有排队的用户输入时，定时器和后台回报先等着。用户发消息或在空输入框按回车才继续。后台工作本身可能还在运行。 [pydantic/pydantic-ai PR #18983](https://github.com/pydantic/pydantic-ai/pull/18983)

**[Q060](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.html#Q060) · 检查只跑了 40 秒，助手为什么要睡 240 秒？**

Open Caddie 更新了助手提示，要求等任务本身返回，避免按固定时长休眠。改的是提示文字，节省了多少时间仍需复测。 [MattPereira/open-caddie PR #722](https://github.com/MattPereira/open-caddie/pull/722)

[逐条查看原帖筛选记录](https://nickfast2025.github.io/ai-agent-recovery-bulletin/editions/005/index.html#method)
