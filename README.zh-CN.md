# T0 · 技术实验室

[![English](https://img.shields.io/badge/English-9e9e9e?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-1B5E20?style=flat-square)](README.zh-CN.md)

**一组技术研究：用、拆、重建一小块、对比。** 这个仓库是总入口，说明这个系列是什么、现在有哪些项目、每个项目去哪看。

## 这是什么

AI 工具已经进了日常工作，但对多数用它的人来说是黑箱：什么时候能信，怎么管住，出了错怎么办，都不好说。做产品的项目停不下来弄懂这些，因为要交付。

这个系列专门做这件事。每一项只研究一种技术，弄懂到能拿证据说清它能做什么、不能做什么，再把学到的用进真实项目。

编号：**T**（technology，技术）从 **T1 到 T7**（其中 T1 下设 **T1.1–T1.4** 四个专项），**T0** 就是这个总入口。**P**（project，项目）是我的产品项目，总入口是 **P0** [p0-projects](https://github.com/Zeeekrom/p0-projects/blob/main/README.zh-CN.md)。**C**（思维与雷达）在 **C0** [c0-beyond-code](https://github.com/Zeeekrom/c0-beyond-code/blob/main/README.zh-CN.md)，也可以看 [evanh.dev](https://evanh.dev/zh/)。某一项用进了哪个产品，两个编号都写出来。

## 现在有哪些

| 编号 | 项目 | 要回答的问题 | 状态 | 用进了 | 去哪看 |
|---|---|---|---|---|---|
| **T1** | AI 小实验室（AI Mini Lab） | 别人做出来的好东西，缩小了自己复现一遍，它为什么好，哪些能拿来用？ | 孵化中（已分出 4 个专项） | 孵化 T1.1–T1.4 | [ai-mini-lab](https://github.com/Zeeekrom/ai-mini-lab/blob/main/README.zh-CN.md)（预告） |
| **T1.1** | AI 代码安全指纹与脆弱性 Lab | AI 生成的代码常带哪些安全漏洞、假包名依赖和额度失控风险？ | 已立项（沙盒筹备中） | 计划回流 P1/P7/P9 与 T3 | [ai-code-security-showcase](https://github.com/Zeeekrom/ai-code-security-showcase/blob/main/README.zh-CN.md)（草稿） |
| **T1.2** | P-Teardown（系统反拆） | 如何把复杂多智能体系统拆成统一的模块功能卡与异常退路图？ | 早期实测（已跑通 P1/P9 本地索引） | 计划回流 P1/P9 与 C1 | [p-teardown-showcase](https://github.com/Zeeekrom/p-teardown-showcase/blob/main/README.zh-CN.md)（草稿） |
| **T1.3** | AR 眼镜 AI 逆向 | 只读分析个人 AR 眼镜低功耗蓝牙协议，能否安全支撑最小自定义文本显示？ | BLE 层协议已核验，待验证显示 | — | [ar-glasses-ai-reverse-showcase](https://github.com/Zeeekrom/ar-glasses-ai-reverse-showcase/blob/main/README.zh-CN.md)（草稿） |
| **T1.4** | 本地模型部署 | 在 8 GB 显存 + 32 GB 内存的笔记本预算内，哪些稠密与 MoE 本地模型够稳？ | 硬件摸底与候选基线完成 | 服务 T1.1、T1.2 | [local-model-deployment-showcase](https://github.com/Zeeekrom/local-model-deployment-showcase/blob/main/README.zh-CN.md)（草稿） |
| **T2** | 自己搭一个编程智能体 | Claude Code、Codex、OpenCode 这类工具，底下是怎么做出来的？ | 已立项 | 还没有 | [coding-agents-showcase](https://github.com/Zeeekrom/coding-agents-showcase/blob/main/README.zh-CN.md)（预告） |
| **T3** | AI 验证与评估工具 | AI 说做完了、做对了，凭什么信？一个团队准备好用它了吗？ | P9 基线已验证，工具待建 | P9（变异得分 `104/107 → 107/107`） | [ai-verification-evaluation-showcase](https://github.com/Zeeekrom/ai-verification-evaluation-showcase/blob/main/README.zh-CN.md) |
| **T4** | AI Video Lab | 编程智能体什么时候能做出一支人愿意签字的片子，哪里还离不开人？ | 在做（新增视频转资料探索） | P1、P3、P5、P6、P9 | [ai-video-showcase](https://github.com/Zeeekrom/ai-video-showcase/blob/main/README.zh-CN.md) |
| **T5** | AgentOps & DevOps Engineering Lab | 让一个 AI 智能体跑通一次很容易。要让很多个天天跑，怎么测试、审查、监控，出错怎么撤回？ | 在做（108 条单测通过） | P9（已接 P1/P5 副本同步） | [agentops-devops-lab-showcase](https://github.com/Zeeekrom/agentops-devops-lab-showcase/blob/main/README.zh-CN.md) |
| **T6** | 智能体性能工程 | 智能体跑通以后怎么调优，又怎么证明它真的变好了？ | 已立项 | 承接 T5 上下文压缩实测 | [agent-performance-showcase](https://github.com/Zeeekrom/agent-performance-showcase/blob/main/README.zh-CN.md)（预告） |
| **T7** | 个人记忆与情报闭环 | 如何用跨会话记忆与只读定时分诊串联项目动态，同时绝不越权自动修改？ | 本地原型验证通过（暂缓自研） | P 系列 / C2 雷达 | [personal-memory-radar-showcase](https://github.com/Zeeekrom/personal-memory-radar-showcase/blob/main/README.zh-CN.md)（草稿） |

## 合起来看：往 AI Engineer 走

这些研究合起来，对应 AI Engineer 要会的几块。有的在做且已有可核对数据，有的处于立项或早期验证阶段，做到哪以上表为准。

| 要会的 | 在哪一项 |
|---|---|
| 搭智能体：工具循环、MCP、记忆、多智能体 | **T2**（立项）· **T7**（记忆与 MCP 原型） |
| 检索、本地推理、硬件逆向与小规模复现 | **T1** · **T1.2** · **T1.3** · **T1.4** |
| 安全、评测和护栏：漏洞对照、规格验收、团队就绪度 | **T1.1**（立项）· **T3**（P9 已验证，工具立项） |
| 上线运维：CI/CD、容器、监控、副本同步、回滚 | **T5**（在做） |
| 调优：提示词、上下文、检索、缓存、路由、要不要微调 | **T6**（立项） |
| 产品视频表达与人工签收把关 | **T4**（在做） |
| 全栈和产品：前后端、数据库、认证 | **P 系列**，见 [P0](https://github.com/Zeeekrom/p0-projects/blob/main/README.zh-CN.md) |

## 立项预告与早期验证项目

以下项目处于立项预告或早期原型验证阶段；公开页面只写问题边界与阶段结果，不公开内部选型清单、提示词与实现配方。

### T1 · AI 小实验室（及 T1.1–T1.4 四个专项）
每周都有新论文、新仓库、新玩法，收藏很容易，弄懂要自己做。**T1** 每次挑一个缩到几天内复现；目前已从中孵化出四个独立推进的专项：
- **T1.1 · AI 代码安全指纹与脆弱性 Lab**：在隔离沙盒里对照“AI 第 1 轮直出”与“安全提示纠偏后”的代码，覆盖常见安全漏洞、幻觉依赖包与额度失控防线。
- **T1.2 · P-Teardown**：通过结构化仓库压缩与离线索引，拆解复杂系统的模块角色、所有异常退路和人工验收边界（已在 P1、P9 本地跑通索引与问答）。
- **T1.3 · AR 眼镜 AI 逆向**：在严守不刷固件、不拆机、不分发私有协议的前提下，做个人 AR 眼镜低功耗蓝牙的只读协议测绘（广播与 GATT 层已核验，下一步验证最小文本显示）。
- **T1.4 · 本地模型部署**：在 8 GB 显存 + 32 GB 内存消费级笔记本预算下，建立稠密模型与 MoE 混合推理的稳定基线。

### T2 · 自己搭一个编程智能体
在开源底座上逐一重建编程智能体的核心部件（工具循环、上下文管理、计划模式、执行审批、子智能体与编辑器接入），并在同一组固定任务上与商业工具对照。

### T3 · AI 验证与评估工具：给淘金的人做铲子
- **技术侧**：用规格、测试、调用记录和最终状态，核对代码与智能体操作边界。
- **非技术侧**：评估团队是否准备好上线——责任归属、例外复核机制与缺失证据。

### T6 · 智能体性能工程：调优，并证明真的变好了
固定任务集，每轮只改一个变量（模型路由、上下文预算、缓存、只读工具并行），同时报告成功率、延迟和成本；成功率下降即判为无效改动。

### T7 · 个人记忆与情报闭环
实现跨会话记忆沉淀、全文历史检索和定时只读情报分诊，但所有项目回写必须经过人工明确批准。

## 每一项怎么做

1. **用**：放到真实的活里跑，不只跑演示。
2. **拆**：弄清它是怎么做到的。
3. **重建**：把关键的那一块自己做一个小的。
4. **对比**：两个放在一起比，写下结果，失败的也写。

## 已经用到真实项目里的

| 技术 | 项目 | 做了什么 |
|---|---|---|
| **T3** | **P9** · [Payment Reconciliation Engine](https://github.com/Zeeekrom/payment-reconciliation-engine/blob/main/README.zh-CN.md)（支付对账） | 独立测试查出人工审核环节的 2 个缺陷（结论未记录批核人、会被后续通知覆盖）。随后把规则写成规格 v1.2 和失败测试，由隔离会话在不准改测试的前提下修复，并通过变异测试验证（`104/107 → 107/107`）。两处修复都已并进主代码。 |
| **T4** | **P1** · [Rivulet LocalOps](https://github.com/Zeeekrom/rivulet-localops/blob/main/README.zh-CN.md)（议会服务请求） | [影片 3:43](https://zeeekrom.github.io/rivulet-localops/film/)，有旁白，跟着一条请求从头走到尾 |
| **T4** | **P3** · [LifeOps Atlas](https://github.com/Zeeekrom/lifeops-atlas-showcase/blob/main/README.zh-CN.md)（个人运营系统） | [影片 1:04](https://zeeekrom.github.io/lifeops-atlas-showcase/video/)，用真实界面做的产品片 |
| **T4** | **P5** · [AgriSentry](https://github.com/Zeeekrom/agrisentry/blob/main/README.zh-CN.md)（农场监测） | [影片 2:37](https://zeeekrom.github.io/agrisentry/film/)，有旁白的概念片 |
| **T4** | **P6** · [Tasmania Student Notes](https://github.com/Zeeekrom/tasmania-student-notes-showcase/blob/main/README.zh-CN.md)（塔州学生笔记） | 三期每周简报，1:13 到 2:07 |
| **T4** | **P9** · [Payment Reconciliation Engine](https://github.com/Zeeekrom/payment-reconciliation-engine/blob/main/README.zh-CN.md)（支付对账） | [影片 3:57](https://zeeekrom.github.io/payment-reconciliation-engine/film/)，用真实录屏讲的工程调查 |
| **T5** | **P9** · [Payment Reconciliation Engine](https://github.com/Zeeekrom/payment-reconciliation-engine/blob/main/README.zh-CN.md)（支付对账） | AI 智能体在 P9 单独副本里做了三件活，都审过；30 条离线单元测试已并进主代码，另两件等人定。已为 P1、P5、P9 接通副本快进同步与依赖漂移核对（108 条单测通过）。 |

T4 还给两个没有 P 编号的已完成作品做过影片：[Little Red: Sequel](https://zeeekrom.github.io/little-red-sequel/film/) 和 [Cyber Finance City](https://zeeekrom.github.io/cyber-finance-city/film/)。这里只列核对过的。

## 联系、状态和条款

有问题，或者想约个通话现场看：[领英私信我](https://www.linkedin.com/in/evan-h-165976301/)，或发邮件到 [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com)。

还在做，最后更新于 2026 年 12 月 6 日。这些是个人的独立研究，和任何厂商没有关系，也没有得到它们的认可。每个项目的仓库各有自己的许可和条款。

© 2026 T0 Technology Lab，保留所有权利，见 [LICENSE](LICENSE)。未经书面许可，本仓库的内容不得复制、转载或改编，不得抓取、批量下载，也不得用来训练或评测 AI 模型。欢迎分享链接。条款由 AI 协助起草，未经律师审阅。
