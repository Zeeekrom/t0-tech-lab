# T0 · Technology Lab

<!-- Last updated: Codex · 2026-11-30 23:32 +11:00 -->

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**A series of technology studies: use it, take it apart, rebuild a small part, compare.** This repository is the front page. It says what the series is, what is in it now, and where to find each study.

## What this is

AI tools are now part of everyday work, but to most people who use them they are black boxes. It is hard to say when to trust one, how to keep it under control, or what to do when it fails. A product project cannot stop to find out; it has to ship.

This series is where that work is done. Each study takes one technology and tries to understand it well enough to say, with evidence, what it can and cannot do. What is learned then goes into real projects.

The numbers: **T** (technology) studies run from T1 to T6, and **T0** is this front page. **P** (project) numbers are my product projects; they are kept separately. Their front page is **P0**, [p0-projects](https://github.com/Zeeekrom/p0-projects); see also [evanh.dev](https://evanh.dev) (P7). Where a study has been used in a product, both numbers are given.

## The studies

| No. | Study | The question | State | Used in | Where to look |
|---|---|---|---|---|---|
| **T1** | AI Mini Lab | Which ideas from AI papers and open-source projects hold up when I try them? | Coming soon | None yet | Opens as an open-source repository once the first entry is finished |
| **T2** | AI Coding Assistants | When can a coding agent work on its own, and when should someone step in? | Coming soon | None yet | No public repository yet |
| **T3** | AI Verification & Evaluation | How can we verify what AI did and assess whether a team is ready to use it? | Tools planned | P9 (independent testing) | No public repository yet |
| **T4** | AI Video Lab | When can a coding agent make a film that a person is willing to sign, and where is a person still needed? | In progress | P1, P3, P5, P6, P9 | [ai-video-showcase](https://github.com/Zeeekrom/ai-video-showcase) |
| **T5** | AgentOps & DevOps Engineering Lab | Getting an AI agent to work once is easy. What does it take to run many of them every day: test them, review them, monitor them and undo what goes wrong? | In progress | P9 | [agentops-devops-lab-showcase](https://github.com/Zeeekrom/agentops-devops-lab-showcase) |
| **T6** | Agent Performance Engineering | Which step makes a working agent slow, expensive or unreliable? | Coming soon | None yet | Project preview below |

## What I plan to investigate

If you've run into one of these problems, I'd like to hear what happened and what evidence would have helped you make a decision.

### T1 · AI Mini Lab

AI papers and repositories are easy to bookmark. It takes a run of your own to find out which ideas transfer to your problem. I plan to pick a small question in art, interface design, games or maths, reproduce one result or try an open-source project, and adapt one part. Each experiment is intended to leave a runnable example, setup notes and a short account of where it held up. I'll publish the first completed example as open source.

### T2 · AI Coding Assistants

People choosing a coding agent need to know what it can handle on its own and when they'll need to step in. I plan to try existing agents, inspect planning, tool use and approvals, and rebuild a few of those features on Pi. The intended output is a small prototype and a side-by-side comparison with Claude Code and Codex on the same tasks, including completion, manual interventions and failures.

### T3 · AI Verification & Evaluation

A team deciding whether to trust an AI workflow needs evidence that it behaves as intended and that someone can review what happened.

- **Technical verification.** I plan to test code or agent actions against a specification, then check traces and final state. For example, did the right record change after the required approval?
- **Non-technical evaluation.** I plan to test whether a workflow is ready for a team to use. A rubric and supporting material can show who owns it, who reviews exceptions, and what evidence is missing before a rollout decision. A second use case is checking whether a report has evidence for its recommendations.

Planned outputs are prototype checks, review templates, and worked reports that show the evidence behind each finding. The previous independent testing work on P9 is listed below. [τ-bench](https://arxiv.org/abs/2406.12045) · [Canada’s Algorithmic Impact Assessment](https://www.canada.ca/en/government/system/digital-government/digital-government-innovations/responsible-use-ai/automated-decision-making/algorithmic-impact-assessment.html)

### T6 · Agent Performance Engineering

A tool-using agent can work once and still be too slow, expensive or unreliable to run repeatedly. I plan to trace one workflow, keep the test cases fixed and compare changes to context, model routing or tool calls one at a time. The planned deliverables are a runnable benchmark, traces and a before-and-after report covering task success, latency and cost per successful task.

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
