# T0 · Technology Lab

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**A series of technology studies: use it, take it apart, rebuild a small part, compare.** This repository is the front page. It says what the series is, what is in it now, and where to find each study.

## What this is

AI tools are now part of everyday work, but to most people who use them they are black boxes. It is hard to say when to trust one, how to keep it under control, or what to do when it fails. A product project cannot stop to find out; it has to ship.

This series is where that work is done. Each study takes one technology and tries to understand it well enough to say, with evidence, what it can and cannot do. What is learned then goes into real projects.

The numbers: **T** (technology) studies run from T1 to T6, and **T0** is this front page. **P** (project) numbers are my product projects; they are kept separately. Their front page is **P0**, [p0-projects](https://github.com/Zeeekrom/p0-projects); see also [evanh.dev](https://evanh.dev) (P7). Where a study has been used in a product, both numbers are given.

## The studies

| No. | Study | The question | State | Used in | Where to look |
|---|---|---|---|---|---|
| **T1** | AI Mini Lab | Take something good that others built, reproduce it at a small size: why does it work, and what is worth reusing? | Coming soon | None yet | [ai-mini-lab](https://github.com/Zeeekrom/ai-mini-lab) (preview) |
| **T2** | Building a Coding Agent | How are tools like Claude Code, Codex and OpenCode made underneath? | Coming soon | None yet | [coding-agents-showcase](https://github.com/Zeeekrom/coding-agents-showcase) (preview) |
| **T3** | AI Verification & Evaluation Tools | When AI says the work is done and correct, why believe it? Is a team ready to use it? | Independent testing used; tools not built yet | P9 (independent testing) | [ai-verification-evaluation-showcase](https://github.com/Zeeekrom/ai-verification-evaluation-showcase) (preview) |
| **T4** | AI Video Lab | When can a coding agent make a film that a person is willing to sign, and where is a person still needed? | In progress | P1, P3, P5, P6, P9 | [ai-video-showcase](https://github.com/Zeeekrom/ai-video-showcase) |
| **T5** | AgentOps & DevOps Engineering Lab | Getting an AI agent to work once is easy. What does it take to run many of them every day: test them, review them, monitor them and undo what goes wrong? | In progress | P9 | [agentops-devops-lab-showcase](https://github.com/Zeeekrom/agentops-devops-lab-showcase) |
| **T6** | Agent Performance Engineering | Once an agent works, how do you tune it, and how do you prove it got better? | Coming soon | None yet | [agent-performance-showcase](https://github.com/Zeeekrom/agent-performance-showcase) (preview) |

## Together: towards AI engineering

Put together, these studies cover the main parts of an AI engineer's work. Some are in progress and some are only planned; the table above says which.

| What it takes | Where |
|---|---|
| Building agents: tool loop, MCP, memory, multiple agents | **T2** (planned) |
| Retrieval, multimodal input and how models work, tried at a small size | **T1** (planned) |
| Evaluation and guardrails: what counts as correct, and was a limit crossed | **T3** (independent testing used; tools planned) |
| Running in production: CI/CD, containers, monitoring, secrets | **T5** (in progress) |
| Tuning: prompts, context, retrieval, caching, routing, and whether to fine-tune | **T6** (planned) |
| Full-stack and product: front end, back end, databases, sign-in | **P series**, see [P0](https://github.com/Zeeekrom/p0-projects) |

## Four studies coming next

These four are planned and not built yet; this is the idea behind each. If you have run into the same problem, I would like to hear where you got stuck.

### T1 · AI Mini Lab: rebuild good things at a small size

New papers, repositories and techniques appear every week. Saving them is easy; understanding one takes doing it. Each time I pick one, shrink it to a few days' work and reproduce the part that matters:

- one result from an AI paper;
- an open-source application, or a new feature in an official repository;
- a published CI/CD pipeline or agent workflow;
- interfaces, art, interaction, websites and small games made with AI.

**Purpose:** find out cheaply whether something is useful or only looks good, and pass the useful parts to other projects. Each entry leaves a working example and a one-page record, failures included.

### T2 · Building a Coding Agent

I use coding agents every day, and they are still a black box to me. On an open-source base such as Pi, working from public documentation, open-source code and observed behaviour, I plan to rebuild the main features one at a time: the tool loop, context management, plan mode, approvals, sub-agents and editor integration. The goal is a small OpenCode of my own, compared with Claude Code and Codex on the same tasks.

**Purpose:** having built one, know how this kind of AI-native application is designed, when to trust it and how to control it.

### T3 · AI Verification & Evaluation Tools: shovels for the gold rush

Many people are building applications with AI. I want to build the tools that check them: AI used to verify what AI made, and ways to evaluate how people use it.

- **Technical:** use specifications, tests, call records and the final state to check code and agent actions. For example, after approval, was only the intended record changed?
- **Non-technical:** see whether a team is ready. Who is responsible, who reviews exceptions, and what evidence is still missing before going live?

Every finding must point to evidence; where there is none, it says "cannot tell yet". The starting point is the independent testing on P9 below.

### T6 · Agent Performance Engineering: tune it, and prove it got better

After building an agent comes the AI engineer's job: making it good. Changing it is the easy part; showing that the change helped is harder.

- **What to tune:** prompts, context, retrieval, tools, caching, model routing and fallback. Whether to fine-tune is decided last.
- **How to prove it:** fix the tasks, tune on some and keep the rest for the final test; change one thing at a time, run before and after several times and compare on the same task; look at success rate, latency and cost. If success drops, it is not an improvement. Sample size and spread are always reported.

T5 has already cut agents' opening context by 52% and 70%. T6 asks the next question: with that saved, is the work still as good?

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

In active development; last updated 30 November 2026. These are independent personal studies, not affiliated with or endorsed by any vendor. Each study's repository has its own licence and terms.

© 2026 T0 Technology Lab. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
