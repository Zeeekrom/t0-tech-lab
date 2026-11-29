# T0 · Technology Lab

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**A series of technology studies: use it, take it apart, rebuild a small part, compare.** This repository is the front page. It says what the series is, what is in it now, and where to find each study.

## What this is

AI tools are now part of everyday work, but to most people who use them they are black boxes. It is hard to say when to trust one, how to keep it under control, or what to do when it fails. A product project cannot stop to find out; it has to ship.

This series is where that work is done. Each study takes one technology and tries to understand it well enough to say, with evidence, what it can and cannot do. What is learned then goes into real projects.

The numbers: **T** (technology) studies run from T1 to T5, and **T0** is this front page. **P** (project) numbers are my product projects; they are kept separately. Their front page is **P0**, [p0-projects](https://github.com/Zeeekrom/p0-projects); see also [evanh.dev](https://evanh.dev) (P7). Where a study has been used in a product, both numbers are given.

## The studies

| No. | Study | The question | State | Used in | Where to look |
|---|---|---|---|---|---|
| **T1** | AI Mini Lab | New AI tools and projects appear every week. Which ones hold up when you run them yourself? | Coming soon | None yet | Opens as an open-source repository once the first entry is finished |
| **T2** | AI coding assistants | How do they plan, call tools and handle permissions, and when can they be trusted? | Coming soon | None yet | Not public yet |
| **T3** | Independent AI testing | AI writes quickly and can be confidently wrong. What changes when a separate group of agents tests the work? | Coming soon | P9 | Not public yet |
| **T4** | AI Video Lab | When can a coding agent make a film that a person is willing to sign, and where is a person still needed? | In progress | P1, P3, P5, P6, P9 | [ai-video-showcase](https://github.com/Zeeekrom/ai-video-showcase) |
| **T5** | AgentOps & DevOps Engineering Lab | Getting an AI agent to work once is easy. What does it take to run many of them every day: test them, review them, monitor them and undo what goes wrong? | In progress | P9 | [agentops-devops-lab-showcase](https://github.com/Zeeekrom/agentops-devops-lab-showcase) |

## How a study works

1. **Use.** Run it on real work, not on a demo.
2. **Take apart.** Find out how it does what it does.
3. **Rebuild.** Make a small version of the part that matters.
4. **Compare.** Put the two side by side and write down the result, including what failed.

The output is measurements, records and small working parts. Not every study has reached all four steps; each one's own page says how far it has got. Experiments are kept small, and a study may stop once its question is answered.

## Already used in real projects

| Study | Project | What was done |
|---|---|---|
| **T3** | **P9** · [Payment Reconciliation Engine](https://github.com/Zeeekrom/payment-reconciliation-engine) | An independent test round found two defects in the human-review step: a decision did not record who had made it, and a later notification could overwrite it. The rules were then written down as a specification with failing tests, a different agent session made the fix without being allowed to change those tests, and faults were planted on purpose to check that the tests catch them. Both fixes are in P9's main code. |
| **T4** | **P1** · [Rivulet LocalOps](https://github.com/Zeeekrom/rivulet-localops) | [Film, 3:43](https://zeeekrom.github.io/rivulet-localops/film/): a narrated walkthrough of one request |
| **T4** | **P3** · [LifeOps Atlas](https://github.com/Zeeekrom/lifeops-atlas-showcase) | [Film, 1:04](https://zeeekrom.github.io/lifeops-atlas-showcase/video/): a product film on the real interface |
| **T4** | **P5** · [AgriSentry](https://github.com/Zeeekrom/agrisentry) | [Film, 2:37](https://zeeekrom.github.io/agrisentry/film/): a narrated concept film |
| **T4** | **P6** · [Tasmania Student Notes](https://github.com/Zeeekrom/tasmania-student-notes-showcase) | Three issues of a weekly news brief, 1:13 to 2:07 |
| **T4** | **P9** · [Payment Reconciliation Engine](https://github.com/Zeeekrom/payment-reconciliation-engine) | [Film, 3:57](https://zeeekrom.github.io/payment-reconciliation-engine/film/): an engineering investigation on real recordings |
| **T5** | **P9** · [Payment Reconciliation Engine](https://github.com/Zeeekrom/payment-reconciliation-engine) | Agents did three jobs on a separate copy of P9, and each was reviewed. One, a set of 30 offline unit tests, is in P9's main code; the other two are waiting for a person's decision. |

T4 also made films for two finished projects that have no P number, [Little Red: Sequel](https://zeeekrom.github.io/little-red-sequel/film/) and [Cyber Finance City](https://zeeekrom.github.io/cyber-finance-city/film/). Only uses that have been checked are listed here.

## Contact, status and terms

Questions, or a live tour on a call: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

In active development; last updated 29 November 2026. These are independent personal studies, not affiliated with or endorsed by any vendor. Each study's repository has its own licence and terms.

© 2026 T0 Technology Lab. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
