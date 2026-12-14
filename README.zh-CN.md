# T0 · 技术实验室

[![English](https://img.shields.io/badge/English-9e9e9e?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-1B5E20?style=flat-square)](README.zh-CN.md)

**一组技术研究：用、拆、重建一小块、对比。** 这个仓库是总入口，说明这个系列是什么、现在有哪些项目、每个项目去哪看。

## 这是什么

AI 工具已经进了日常工作，但对多数用它的人来说是黑箱：什么时候能信，怎么管住，出了错怎么办，都不好说。做产品的项目停不下来弄懂这些，因为要交付。

这个系列专门做这件事。每一项只研究一种技术，弄懂到能拿证据说清它能做什么、不能做什么，再把学到的用进真实项目。

编号：**T**（technology，技术）从 **T1 到 T8**（其中 T1 下设 **T1.1–T1.5** 五个专项），**T0** 就是这个总入口。**P**（project，项目）是我的产品项目，总入口是 **P0** [p0-projects](https://github.com/Zeeekrom/p0-projects/blob/main/README.zh-CN.md)。**C**（思维与雷达）在 **C0** [c0-beyond-code](https://github.com/Zeeekrom/c0-beyond-code/blob/main/README.zh-CN.md)，也可以看 [evanh.dev](https://evanh.dev/zh/)。某一项用进了哪个产品，两个编号都写出来。

## 现在有哪些

| 编号 | 项目 | 要回答的问题 | 状态 | 用进了 | 去哪看 |
|---|---|---|---|---|---|
| **T1** | AI 小实验室（AI Mini Lab） | 别人做出来的好东西，缩小了自己复现一遍，它为什么好，哪些能拿来用？ | 在做（已发第 1 条，并分出 5 个专项） | P3、P6、P9（第 1 条实测参考）+ 孵化 T1.1–T1.5 | [ai-mini-lab](https://github.com/Zeeekrom/ai-mini-lab/blob/main/README.zh-CN.md) |
| **T1.1** | AI 代码安全指纹与脆弱性 Lab | 如何防止 AI 生成代码风格与架构趋同被大规模利用，以及怎么防人物画像拼图（`AntiProfiling`）？ | 进行中（完成首轮沙盒对照） | 计划回流 P1/P7/P9 与 T3 | [ai-code-security-showcase](https://github.com/Zeeekrom/ai-code-security-showcase/blob/main/README.zh-CN.md)（首轮实测） |
| **T1.2** | P-Teardown（跨语言系统反拆） | 不靠死背语法，如何基于语言特性、运行时边界与 AI 惯性坑拆解多语言工程积木？ | 早期实测（已跑通 P1/P9 本地索引） | 计划回流 P1/P9/P5 与 C1 | [p-teardown-showcase](https://github.com/Zeeekrom/p-teardown-showcase/blob/main/README.zh-CN.md)（草稿） |
| **T1.3** | AR 眼镜 AI 逆向 | 如何摸清日常 AR 眼镜的蓝牙协议，自己 DIY 新功能与自定义扩展？ | BLE 层协议已核验，待验证显示 | — | [ar-glasses-ai-reverse-showcase](https://github.com/Zeeekrom/ar-glasses-ai-reverse-showcase/blob/main/README.zh-CN.md)（草稿） |
| **T1.4** | 本地模型部署 | 在 8 GB 显存 + 32 GB 内存消费级笔记本上部署本地模型，对实际生产生活到底有没有真帮助，还是只是折腾？ | 硬件摸底与候选基线完成 | 服务 T1.1、T1.2 | [local-model-deployment-showcase](https://github.com/Zeeekrom/local-model-deployment-showcase/blob/main/README.zh-CN.md)（草稿） |
| **T1.5** | AI 基础设施研究（AI Infrastructure Research） | 研究智能体底下那一层基础设施 | 2026-12-11 立项，还没开工 | — | [ai-infrastructure-research-showcase](https://github.com/Zeeekrom/ai-infrastructure-research-showcase/blob/main/README.zh-CN.md) |
| **T2** | 自己搭一个编程智能体 | Claude Code、Codex、OpenCode、Pi、Hermes Agent 这类工具，底下是怎么做出来的？ | 在做（完成 5 代理机制拆解与模块 01 验证） | 模块 01 已通过 5/5 单测与 A/B 探针（待实测） | [coding-agents-showcase](https://github.com/Zeeekrom/coding-agents-showcase/blob/main/README.zh-CN.md) |
| **T2.1** | 智能体功能演化日志（Agent Feature Evolution） | 编程智能体的一个能力，在各家工具里怎么一版一版变完善？每一步附官方出处 | 2026-12-11 立项；方案写好，还没开始收集 | T2 | [agent-feature-evolution-showcase](https://github.com/Zeeekrom/agent-feature-evolution-showcase/blob/main/README.zh-CN.md) |
| **T3** | AI 验证与评估工具 | 怎么帮非技术人验货 AI/外包产品？ | 在做（P9 基线 + 主线 ① 验货原型已跑通） | P9（`104/107 → 107/107`；`delivery_audit` 103 项全过） | [ai-verification-evaluation-showcase](https://github.com/Zeeekrom/ai-verification-evaluation-showcase/blob/main/README.zh-CN.md) |
| **T4** | AI Video Lab | 编程智能体做视频能做到哪一步，延伸到 UI/UX 与交互设计时效率与可能性如何？ | 在做（新增视频转资料 + UI/UX 探索） | P1、P3、P5、P6、P9 | [ai-video-showcase](https://github.com/Zeeekrom/ai-video-showcase/blob/main/README.zh-CN.md) |
| **T5** | AgentOps & DevOps Engineering Lab | 让一个 AI 智能体跑通一次很容易。要让很多个天天跑，怎么测试、审查、监控，出错怎么撤回？ | 在做（108 条单测 + 图谱 v1） | P9（已接 P1/P5 副本同步） | [agentops-devops-lab-showcase](https://github.com/Zeeekrom/agentops-devops-lab-showcase/blob/main/README.zh-CN.md) |
| **T6** | 智能体性能工程 | 智能体跑通以后怎么调优，又怎么证明它真的变好了？ | 首轮已跑完（12-13）：基线通过率 83%，三项优化都没证明有效；约 97% 的时间花在模型生成上 | 承接 T5 上下文压缩实测 | [agent-performance-showcase](https://github.com/Zeeekrom/agent-performance-showcase/blob/main/README.zh-CN.md)（首轮结果） |
| **T7** | 个人记忆与情报闭环 | 每天把外部情报和手上的项目对一遍，怎么让我点了头的才落进项目里？ | 在跑（12-13）：每日简报（项目进度 + 情报分诊）；接手 AI 雷达；批准后写回项目刚上线 | P 系列 / T5 执行 | [personal-memory-radar-showcase](https://github.com/Zeeekrom/personal-memory-radar-showcase/blob/main/README.zh-CN.md) |
| **T8** | 游戏灵感与研发库（Game Research Lab） | 一个人怎么做游戏？拆别人的游戏、试 AI 工具，学到的先用在 T8.1 视觉小说《小红帽：后传》上 | 2026-12-13 立项；研究阶段，还没有可玩原型 | T8.1 | [game-research-lab-showcase](https://github.com/Zeeekrom/game-research-lab-showcase/blob/main/README.zh-CN.md) |

## 合起来看：往 AI Engineer 走

这些研究合起来，对应 AI Engineer 要会的几块。有的在做且已有可核对数据，有的处于立项或早期验证阶段，做到哪以上表为准。

| 要会的 | 在哪一项 |
|---|---|
| 搭智能体：工具循环、MCP、记忆、多智能体 | **T2**（拆解 + 模块 01 已验证）· **T7**（共享记忆、MCP 与每日分诊） |
| 检索、本地推理、硬件逆向与小规模复现 | **T1**（第 1 条已完成）· **T1.2** · **T1.3** · **T1.4** |
| 安全、反画像与评测 | **T1.1**（首轮沙盒对照）· **T3**（P9 + 验货原型已跑通） |
| 上线运维：CI/CD、容器、监控、副本同步、回滚 | **T5**（在做） |
| 调优：提示词、上下文、检索、缓存、路由、要不要微调 | **T6**（首轮：暂无被证明有效的优化，瓶颈定位在模型生成） |
| 产品视频表达、UI/UX 与交互设计探索 | **T4**（在做） |
| 全栈和产品：前后端、数据库、认证 | **P 系列**，见 [P0](https://github.com/Zeeekrom/p0-projects/blob/main/README.zh-CN.md) |

## 立项预告与早期验证项目

以下项目处于立项预告或早期原型验证阶段；公开页面只写问题边界与阶段结果，不公开内部选型清单、提示词与实现配方。

### T1 · AI 小实验室（及 T1.1–T1.5 五个专项）
每周都有新论文、新仓库、新玩法，收藏很容易，弄懂要自己做。**T1** 每次挑一个缩到几天内复现——已发布条目 01（干净室复现 `BasicByteBPE` / `RegexByteBPE` 并完成中英 Token 开销实测，`7` 项单测全过：实证 `o200k_base` 比 `cl100k_base` 省 `29.5%` 中文 token、暴力 `ids[:k]` 切片带来 `5.9%–62.9%` UTF-8 乱码率）；同时从中孵化出五个独立推进的专项：
- **T1.1 · AI 代码安全指纹与脆弱性 Lab**：研究如何防止 AI 编程智能体生成趋同的代码风格与项目架构被批量利用，并显式并入 `AntiProfiling`（反人物画像）。已完成首轮沙盒对照：AST 相似度降 `54.1%`、静态 CWE 与反画像暴露均降 `75.0%`，但也验证仅靠提示词仍漏约 `33%` 漏洞及跨生态依赖混入。
- **T1.2 · P-Teardown**：不靠死背语法，基于多门编程语言特性、运行时边界与 AI 惯性坑，把真实多语言系统拆解成可独立验收的积木卡片（已在 P1、P9 本地跑通索引与问答）。
- **T1.3 · AR 眼镜 AI 逆向**：以给个人日常 AR 眼镜 DIY 加新功能为目标，在保住设备不变砖、不拆机的底线下做蓝牙协议映射与自定义客户端开发（BLE 层已核验，下一步验证文本显示）。
- **T1.4 · 本地模型部署**：在 8 GB 显存 + 32 GB 内存消费级笔记本上，用日常真实任务对比云端 API，检验本地模型对实际生产生活到底有没有真帮助，还是只是硬件折腾。
- **T1.5 · AI 基础设施研究（AI Infrastructure Research）**：研究智能体底下那一层基础设施；2026-12-11 立项，还没开工；展示仓库：[ai-infrastructure-research-showcase](https://github.com/Zeeekrom/ai-infrastructure-research-showcase/blob/main/README.zh-CN.md)。

### T2 · 自己搭一个编程智能体
已完成第一步对 Pi、OpenCode、Hermes Agent、Codex 与 Claude Code 的四维机制拆解，并在 Pi SDK 上建成第二步 **模块 01（执行前审批门禁 + Plan / 循环护栏）**（`5/5` 集成测试通过，3 任务确定性 A/B 探针中成功拦截 `2` 次 `.env` 越权写入，原生 Pi 则直接覆盖）。下一步是真实大模型横向对照。

### T3 · AI 验证与评估工具：给淘金的人做铲子
- **给没有技术背景的人验货**：首个独立原型 `delivery_audit` 已完成 P9 实测试跑（结论 `CONDITIONAL`：复现跑通 `103` 条测试，没有发现假测试，抓出 `5` 项待完善提醒）。
- **另外两条线还在规划中**：面向技术团队的市场支持，以及对抗防护检验。

### T6 · 智能体性能工程：调优，并证明真的变好了
首轮靶场（复用 `payment-reconciliation-engine` 多工具运维 Copilot 循环）与 [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai) 评测底座及三项单变量对照方案已定稿：每轮只改一个变量（上下文裁剪与缓存、小模型路由与回退、只读工具并行），成功率下降即判为无效改动。首轮（2026-12-13，本地 qwen3 模型，每组 12 题 × 5 遍，$0）：基线通过率 83%，上下文裁剪（80%）、小模型路由与回退（73%，还更慢）、只读工具并行（80%）都没证明有效，一项都不采纳。约 97% 的时间花在模型生成上，大部分是思考 token，所以第二轮改从模型自身的输出下手，不再抠工具和上下文。

### T7 · 个人记忆与情报闭环
收集（AI 雷达、AI 收件箱、各项目状态）→ 储存（几个编程助手共用的记忆和 351 份本地资料索引）→ 对照（每天出候选待办）→ 执行（我在简报里回复「批」加编号，第二天写进项目状态文件）。底座用 MIT 开源的 Hermes Agent；不批不写，不改代码；要改代码的交给 T5。

## 每一项怎么做

1. **用**：放到真实的活里跑，不只跑演示。
2. **拆**：弄清它是怎么做到的。
3. **重建**：把关键的那一块自己做一个小的。
4. **对比**：两个放在一起比，写下结果，失败的也写。

## 已经用到真实项目里的

| 技术 | 项目 | 做了什么 |
|---|---|---|
| **T3** | **P9** · [Payment Reconciliation Engine](https://github.com/Zeeekrom/payment-reconciliation-engine/blob/main/README.zh-CN.md)（支付对账） | 独立测试查出人工审核环节的 2 个缺陷（结论未记录批核人、会被后续通知覆盖），隔离会话修复并过变异测试（`104/107 → 107/107`）。`delivery_audit` 原型亦在 P9 实测出 `CONDITIONAL` 验货单（`103` 条测试全过、没有发现假测试）。 |
| **T4** | **P1** · [Rivulet LocalOps](https://github.com/Zeeekrom/rivulet-localops/blob/main/README.zh-CN.md)（议会服务请求） | [影片 3:43](https://zeeekrom.github.io/rivulet-localops/film/)，有旁白，跟着一条请求从头走到尾 |
| **T4** | **P3** · [LifeOps Atlas](https://github.com/Zeeekrom/lifeops-atlas-showcase/blob/main/README.zh-CN.md)（个人运营系统） | [影片 1:04](https://zeeekrom.github.io/lifeops-atlas-showcase/video/)，用真实界面做的产品片 |
| **T4** | **P5** · [AgriSentry](https://github.com/Zeeekrom/agrisentry/blob/main/README.zh-CN.md)（农场监测） | [影片 2:37](https://zeeekrom.github.io/agrisentry/film/)，有旁白的概念片 |
| **T4** | **P6** · [Tasmania Student Notes](https://github.com/Zeeekrom/tasmania-student-notes-showcase/blob/main/README.zh-CN.md)（塔州学生笔记） | 三期每周简报，1:13 到 2:07（[TSN 领英主页](https://www.linkedin.com/company/144045910/) · [第 1 期](https://tas-stu-notes-preview.azurewebsites.net/weekly-brief-1/) · [第 2 期](https://tas-stu-notes-preview.azurewebsites.net/weekly-brief-2/)，第 3 期见领英主页） |
| **T4** | **P9** · [Payment Reconciliation Engine](https://github.com/Zeeekrom/payment-reconciliation-engine/blob/main/README.zh-CN.md)（支付对账） | [影片 3:57](https://zeeekrom.github.io/payment-reconciliation-engine/film/)，用真实录屏讲的工程调查 |
| **T5** | **P9** · [Payment Reconciliation Engine](https://github.com/Zeeekrom/payment-reconciliation-engine/blob/main/README.zh-CN.md)（支付对账） | AI 智能体在 P9 单独副本里做了三件活，都审过。已为 P1、P5、P9 接通副本快进同步与漂移核对（`108` 条单测）；v1 上下文图谱 A/B 实测本地探索降 `33%`、`9` 条历史任务 `100%` 还原；连续三轮每周巡检 `19/20` 通过。 |

T4 还给两个没有 P 编号的已完成作品做过影片：[Little Red: Sequel](https://zeeekrom.github.io/little-red-sequel/film/) 和 [Cyber Finance City](https://zeeekrom.github.io/cyber-finance-city/film/)。这里只列核对过的。

## 联系、状态和条款

有问题，或者想约个通话现场看：[领英私信我](https://www.linkedin.com/in/evan-h-165976301/)，或发邮件到 [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com)。

还在做，最后更新于 2026 年 12 月 13 日。这些是个人的独立研究，和任何厂商没有关系，也没有得到它们的认可。每个项目的仓库各有自己的许可和条款。

© 2026 T0 Technology Lab，保留所有权利，见 [LICENSE](LICENSE)。未经书面许可，本仓库的内容不得复制、转载或改编，不得抓取、批量下载，也不得用来训练或评测 AI 模型。欢迎分享链接。条款由 AI 协助起草，未经律师审阅。
