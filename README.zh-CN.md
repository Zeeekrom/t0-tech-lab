# T0 · 技术实验室

[![English](https://img.shields.io/badge/English-9e9e9e?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-1B5E20?style=flat-square)](README.zh-CN.md)

**一组技术研究：用、拆、重建一小块、对比。** 这个仓库是总入口，说明这个系列是什么、现在有哪些项目、每个项目去哪看。

## 这是什么

AI 工具已经进了日常工作，但对多数用它的人来说是黑箱：什么时候能信，怎么管住，出了错怎么办，都不好说。做产品的项目停不下来弄懂这些，因为要交付。

这个系列专门做这件事。每一项只研究一种技术，弄懂到能拿证据说清它能做什么、不能做什么，再把学到的用进真实项目。

T 指 technology（技术）。有自己用户的产品另外放，见 [evanh.dev](https://evanh.dev)。

## 现在有哪些

| 项目 | 要回答的问题 | 状态 | 去哪看 |
|---|---|---|---|
| **AgentOps & DevOps Engineering Lab** | 让一个 AI 智能体跑通一次很容易。要让很多个天天跑，怎么测试、审查、监控，出错怎么撤回？ | 在做 | [agentops-devops-lab-showcase](https://github.com/Zeeekrom/agentops-devops-lab-showcase) |
| **AI Video Lab** | 编程智能体什么时候能做出一支人愿意签字的片子，哪里还离不开人？ | 在做 | [ai-video-showcase](https://github.com/Zeeekrom/ai-video-showcase) |
| **AI 小实验室（AI Mini Lab）** | 每周都有新的 AI 工具和项目，亲手跑一遍，哪些真能用？ | 敬请期待 | 第一个条目跑完后开源 |
| **AI 编程助手** | 它们怎么规划、怎么调工具、权限怎么管，什么时候能信？ | 敬请期待 | 还没公开 |
| **AI 独立测试** | AI 写得快，也会错得很自信。换一组 AI 来测，会有什么不同？ | 敬请期待 | 还没公开 |

## 每一项怎么做

1. **用**：放到真实的活里跑，不只跑演示。
2. **拆**：弄清它是怎么做到的。
3. **重建**：把关键的那一块自己做一个小的。
4. **对比**：两个放在一起比，写下结果，失败的也写。

交付的是测量数据、记录和能跑的小部件。不是每一项都走完了四步，做到哪一步写在各自的页面上。实验做得小，问题答完了就可以停。

## 已经用到真实项目里的

- **AI 独立测试 → [Payment Reconciliation Engine](https://github.com/Zeeekrom/payment-reconciliation-engine)（支付对账）。** 独立测试查出人工审核环节的 2 个缺陷：结论没记下是谁批的，而且会被后来到的通知改回去。之后把规则写成规格和会失败的测试，由另一个 AI 会话来修，不许改测试；最后故意埋错，检验测试抓不抓得住。两处修复都已并进项目的主代码。

- **AI Video Lab → 六支项目影片**，比如 [Rivulet LocalOps](https://zeeekrom.github.io/rivulet-localops/film/) 和 [AgriSentry](https://zeeekrom.github.io/agrisentry/film/)。完整清单在[它的仓库](https://github.com/Zeeekrom/ai-video-showcase/blob/main/README.zh-CN.md)里。

这里只列核对过的。

## 联系、状态和条款

有问题，或者想约个通话现场看：[领英私信我](https://www.linkedin.com/in/evan-h-165976301/)，或发邮件到 [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com)。

还在做，最后更新于 2026 年 11 月 29 日。这些是个人的独立研究，和任何厂商没有关系，也没有得到它们的认可。每个项目的仓库各有自己的许可和条款。

© 2026 T0 Technology Lab，保留所有权利，见 [LICENSE](LICENSE)。未经书面许可，本仓库的内容不得复制、转载或改编，不得抓取、批量下载，也不得用来训练或评测 AI 模型。欢迎分享链接。条款由 AI 协助起草，未经律师审阅。
