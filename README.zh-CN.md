# T0 · 技术实验室

<!-- Last updated: Codex · 2026-11-30 23:32 +11:00 -->

[![English](https://img.shields.io/badge/English-9e9e9e?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-1B5E20?style=flat-square)](README.zh-CN.md)

**一组技术研究：用、拆、重建一小块、对比。** 这个仓库是总入口，说明这个系列是什么、现在有哪些项目、每个项目去哪看。

## 这是什么

AI 工具已经进了日常工作，但对多数用它的人来说是黑箱：什么时候能信，怎么管住，出了错怎么办，都不好说。做产品的项目停不下来弄懂这些，因为要交付。

这个系列专门做这件事。每一项只研究一种技术，弄懂到能拿证据说清它能做什么、不能做什么，再把学到的用进真实项目。

编号：**T**（technology，技术）从 T1 到 T6，**T0** 就是这个总入口。**P**（project，项目）是我的产品项目，另外放，总入口是 **P0** [p0-projects](https://github.com/Zeeekrom/p0-projects/blob/main/README.zh-CN.md)，也可以看 [evanh.dev](https://evanh.dev)（P7）。某一项用进了哪个产品，两个编号都写出来。

## 现在有哪些

| 编号 | 项目 | 要回答的问题 | 状态 | 用进了 | 去哪看 |
|---|---|---|---|---|---|
| **T1** | AI 小实验室（AI Mini Lab） | 论文或开源项目里的点子，自己跑起来有多少能用？ | 敬请期待 | 还没有 | 第一个条目跑完后开源 |
| **T2** | AI 编程助手 | 编程智能体什么时候好用，什么时候需要人接手？ | 敬请期待 | 还没有 | 还没公开 |
| **T3** | AI 验证与评估工具 | 怎么核对 AI 做过什么，怎么评估团队是否具备使用条件？ | 工具规划中 | P9（独立测试） | 还没公开 |
| **T4** | AI Video Lab | 编程智能体什么时候能做出一支人愿意签字的片子，哪里还离不开人？ | 在做 | P1、P3、P5、P6、P9 | [ai-video-showcase](https://github.com/Zeeekrom/ai-video-showcase/blob/main/README.zh-CN.md) |
| **T5** | AgentOps & DevOps Engineering Lab | 让一个 AI 智能体跑通一次很容易。要让很多个天天跑，怎么测试、审查、监控，出错怎么撤回？ | 在做 | P9 | [agentops-devops-lab-showcase](https://github.com/Zeeekrom/agentops-devops-lab-showcase/blob/main/README.zh-CN.md) |
| **T6** | 智能体性能工程 | 智能体跑通之后，哪一步让它变慢、变贵或容易失败？ | 敬请期待 | 还没有 | 项目预告见下文 |

## 接下来想研究的问题

如果你也遇到过下面的问题，我想听听当时卡在了哪一步，以及什么证据能帮你做决定。

### T1 · AI 小实验室

收藏了一篇论文、一个 GitHub 项目，自己跑过才知道它能不能用在手上的问题。我计划从美术、界面交互、游戏或数学里挑一个小题，复现一项结果或试跑一个项目，再按自己的需求改一小块。每个实验计划留下一个可运行的例子、环境说明和一份短记录，写清哪里成功、哪里失败。首个实验完成后开源。

### T2 · AI 编程助手

选编程智能体时，真正影响工作的是它能独立做完什么，哪一步需要人接手。我计划先试用现有代理，拆解规划、工具调用和审批，再用 Pi 重建几个功能。计划交付一个小原型，以及原型、Claude Code 和 Codex 做同一组任务的对照记录，写清完成情况、人工介入点和失败表现。

### T3 · AI 验证与评估工具

团队决定能不能信一个 AI 工作流，需要找得到证据，能复核结果，也知道出了例外谁来处理。这里想做的是帮人完成这些判断的工具。

- **技术验证。** 用规格、测试、调用轨迹和最终状态检查代码或智能体操作。例如审批后是不是只改了指定记录。
- **非技术评估。** 用评分准则和支持材料评估业务流程的 AI 使用条件。例如谁负责、谁复核例外、哪些证据还不足以支持上线决定。也可以用同样的方法核对报告的建议有没有材料支持。

计划交付验证工具原型、评估模板和示例报告，让每条结论都能找到证据或指出缺口。此前在 P9 做过的独立测试见下文。 [τ-bench](https://arxiv.org/abs/2406.12045) · [加拿大政府的算法影响评估](https://www.canada.ca/en/government/system/digital-government/digital-government-innovations/responsible-use-ai/automated-decision-making/algorithmic-impact-assessment.html)

### T6 · 智能体性能工程

智能体跑通一次之后，重复跑可能太慢、太贵，或者结果不稳定。我计划追踪一条会调工具的工作流，固定任务，每次只改上下文、模型路由或工具调用中的一处。计划交付一套可重跑的基准、调用轨迹和改造前后报告，对照成功率、延迟和每成功一单的成本。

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
