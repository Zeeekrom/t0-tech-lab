# T0 · 技术实验室

[![English](https://img.shields.io/badge/English-9e9e9e?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-1B5E20?style=flat-square)](README.zh-CN.md)

**一组技术研究：用、拆、重建一小块、对比。** 这个仓库是总入口，说明这个系列是什么、现在有哪些项目、每个项目去哪看。

## 这是什么

AI 工具已经进了日常工作，但对多数用它的人来说是黑箱：什么时候能信，怎么管住，出了错怎么办，都不好说。做产品的项目停不下来弄懂这些，因为要交付。

这个系列专门做这件事。每一项只研究一种技术，弄懂到能拿证据说清它能做什么、不能做什么，再把学到的用进真实项目。

编号：**T**（technology，技术）从 T1 到 T6，**T0** 就是这个总入口。**P**（project，项目）是我的产品项目，另外放，总入口是 **P0** [p0-projects](https://github.com/Zeeekrom/p0-projects/blob/main/README.zh-CN.md)，也可以看 [evanh.dev](https://evanh.dev)（P7）。某一项用进了哪个产品，两个编号都写出来。

## 现在有哪些

| 编号 | 项目 | 要回答的问题 | 状态 | 用进了 | 去哪看 |
|---|---|---|---|---|---|
| **T1** | AI 小实验室（AI Mini Lab） | 别人做出来的好东西，缩小了自己复现一遍，它为什么好，哪些能拿来用？ | 敬请期待 | 还没有 | [ai-mini-lab](https://github.com/Zeeekrom/ai-mini-lab/blob/main/README.zh-CN.md)（预告） |
| **T2** | 自己搭一个编程智能体 | Claude Code、Codex、OpenCode 这类工具，底下是怎么做出来的？ | 敬请期待 | 还没有 | [coding-agents-showcase](https://github.com/Zeeekrom/coding-agents-showcase/blob/main/README.zh-CN.md)（预告） |
| **T3** | AI 验证与评估工具 | AI 说做完了、做对了，凭什么信？一个团队准备好用它了吗？ | 独立测试用过，工具还没做 | P9（独立测试） | [ai-verification-evaluation-showcase](https://github.com/Zeeekrom/ai-verification-evaluation-showcase/blob/main/README.zh-CN.md)（预告） |
| **T4** | AI Video Lab | 编程智能体什么时候能做出一支人愿意签字的片子，哪里还离不开人？ | 在做 | P1、P3、P5、P6、P9 | [ai-video-showcase](https://github.com/Zeeekrom/ai-video-showcase/blob/main/README.zh-CN.md) |
| **T5** | AgentOps & DevOps Engineering Lab | 让一个 AI 智能体跑通一次很容易。要让很多个天天跑，怎么测试、审查、监控，出错怎么撤回？ | 在做 | P9 | [agentops-devops-lab-showcase](https://github.com/Zeeekrom/agentops-devops-lab-showcase/blob/main/README.zh-CN.md) |
| **T6** | 智能体性能工程 | 智能体跑通以后怎么调优，又怎么证明它真的变好了？ | 敬请期待 | 还没有 | [agent-performance-showcase](https://github.com/Zeeekrom/agent-performance-showcase/blob/main/README.zh-CN.md)（预告） |

## 合起来看：往 AI Engineer 走

这些研究合起来，对应 AI Engineer 要会的几块。有的在做，有的还是计划，做到哪以上表为准。

| 要会的 | 在哪一项 |
|---|---|
| 搭智能体：工具循环、MCP、记忆、多智能体 | **T2**（计划） |
| 检索、多模态、模型原理：小规模试 | **T1**（计划） |
| 评测和护栏：怎样算对，有没有越界 | **T3**（独立测试用过，工具是计划） |
| 上线运维：CI/CD、容器、监控、密钥 | **T5**（在做） |
| 调优：提示词、上下文、检索、缓存、路由、要不要微调 | **T6**（计划） |
| 全栈和产品：前后端、数据库、认证 | **P 系列**，见 [P0](https://github.com/Zeeekrom/p0-projects/blob/main/README.zh-CN.md) |

## 接下来要做的四项

这四项已经立项，还没做出来，先把想法写在这里。你要是碰到过同样的问题，我很想听听你当时卡在哪。

### T1 · AI 小实验室：把好东西缩小了做一遍

每周都有新论文、新仓库、新玩法，收藏很容易，弄懂要自己做。每次挑一个，缩到几天能做完的大小，复现最关键的那一块：

- AI 论文里的一个结果；
- 一个开源应用，或者官方仓库里的一项新功能；
- 官方公开的 CI/CD 流程、智能体流程；
- 用 AI 做的界面、美术、交互、网站和小游戏。

**目的**：花小代价判断一样东西是真有用还是只是好看，把真有用的零件交给其他项目。每次留一个能跑的例子和一页记录，失败的也写。

### T2 · 自己搭一个编程智能体

天天用编程智能体，它对我还是个黑箱。在 Pi 这样的开源底座上，照着公开文档、开源代码和实际表现，一块一块重做主流工具的功能：工具循环、上下文管理、计划模式、执行审批、子智能体、编辑器接入。目标是做出一个小号的 OpenCode，再和 Claude Code、Codex 做同一组任务对比。

**目的**：自己搭过一遍，才知道这类 AI 原生应用怎么设计，什么时候能信，怎么管住。

### T3 · AI 验证与评估工具：给淘金的人做铲子

很多人在用 AI 做应用，我想做的是检查这些应用的工具：用 AI 验证 AI 做的东西，也评估人怎么用 AI。

- **技术这一边**：拿规格、测试、调用记录和最后的状态，核对代码和智能体的操作。比如批准之后，是不是只改了该改的那一条。
- **非技术这一边**：看一个团队准备好没有。谁负责，谁复核例外，哪些证据还不够支持上线。

每个结论都要指得到证据，没有证据就写“还不能确定”。起点是下面 P9 那次独立测试。

### T6 · 智能体性能工程：调优，并证明真的变好了

会搭智能体之后，下一步是 AI Engineer 的活：把它调好。难的不是改，是说清楚改完真的更好。

- **调什么**：提示词、上下文、检索、工具、缓存、模型路由和失败回退；要不要微调，放到最后判断。
- **怎么证明**：任务固定，一部分用来调，一部分留着最后才测；一次只改一处，前后各跑几遍，同一道题对着比；看成功率、延迟和花费，成功率掉了就不算变好。样本多小、波动多大都写出来。

T5 已经把智能体的开场上下文减了 52% 和 70%。T6 接着问：省下来以后，活做得一样好吗？

## 每一项怎么做

1. **用**：放到真实的活里跑，不只跑演示。
2. **拆**：弄清它是怎么做到的。
3. **重建**：把关键的那一块自己做一个小的。
4. **对比**：两个放在一起比，写下结果，失败的也写。

交付的是测量数据、记录和能跑的小部件。不是每一项都走完了四步，做到哪一步写在各自的页面上。实验做得小，问题答完了就可以停。

## 已经用到真实项目里的

| 技术 | 项目 | 做了什么 |
|---|---|---|
| **T3** | **P9** · [Payment Reconciliation Engine](https://github.com/Zeeekrom/payment-reconciliation-engine)（支付对账） | 独立测试查出人工审核环节的 2 个缺陷：结论没记下是谁批的，而且会被后来到的通知改回去。之后把规则写成规格和会失败的测试，由另一个 AI 会话来修，不许改测试；最后故意埋错，检验测试抓不抓得住。两处修复都已并进 P9 的主代码。 |
| **T4** | **P1** · [Rivulet LocalOps](https://github.com/Zeeekrom/rivulet-localops)（议会服务请求） | [影片 3:43](https://zeeekrom.github.io/rivulet-localops/film/)，有旁白，跟着一条请求从头走到尾 |
| **T4** | **P3** · [LifeOps Atlas](https://github.com/Zeeekrom/lifeops-atlas-showcase)（个人运营系统） | [影片 1:04](https://zeeekrom.github.io/lifeops-atlas-showcase/video/)，用真实界面做的产品片 |
| **T4** | **P5** · [AgriSentry](https://github.com/Zeeekrom/agrisentry)（农场监测） | [影片 2:37](https://zeeekrom.github.io/agrisentry/film/)，有旁白的概念片 |
| **T4** | **P6** · [Tasmania Student Notes](https://github.com/Zeeekrom/tasmania-student-notes-showcase)（塔州学生笔记） | 三期每周简报，1:13 到 2:07 |
| **T4** | **P9** · [Payment Reconciliation Engine](https://github.com/Zeeekrom/payment-reconciliation-engine)（支付对账） | [影片 3:57](https://zeeekrom.github.io/payment-reconciliation-engine/film/)，用真实录屏讲的工程调查 |
| **T5** | **P9** · [Payment Reconciliation Engine](https://github.com/Zeeekrom/payment-reconciliation-engine)（支付对账） | AI 智能体在 P9 的单独副本里做了三件活，都审过。一件（30 条离线单元测试）已并进 P9 的主代码，另外两件等人决定。 |

T4 还给两个没有 P 编号的已完成作品做过影片：[Little Red: Sequel](https://zeeekrom.github.io/little-red-sequel/film/) 和 [Cyber Finance City](https://zeeekrom.github.io/cyber-finance-city/film/)。这里只列核对过的。

## 联系、状态和条款

有问题，或者想约个通话现场看：[领英私信我](https://www.linkedin.com/in/evan-h-165976301/)，或发邮件到 [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com)。

还在做，最后更新于 2026 年 11 月 30 日。这些是个人的独立研究，和任何厂商没有关系，也没有得到它们的认可。每个项目的仓库各有自己的许可和条款。

© 2026 T0 Technology Lab，保留所有权利，见 [LICENSE](LICENSE)。未经书面许可，本仓库的内容不得复制、转载或改编，不得抓取、批量下载，也不得用来训练或评测 AI 模型。欢迎分享链接。条款由 AI 协助起草，未经律师审阅。
