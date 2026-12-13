# T0 · Technology Lab

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**A series of technology studies: use it, take it apart, rebuild a small part, compare.** This repository is the front page. It says what the series is, what is in it now, and where to find each study.

## What this is

AI tools are now part of everyday work, but to most people who use them they are black boxes. It is hard to say when to trust one, how to keep it under control, or what to do when it fails. A product project cannot stop to find out; it has to ship.

This series is where that work is done. Each study takes one technology and tries to understand it well enough to say, with evidence, what it can and cannot do. What is learned then goes into real projects.

The numbers: **T** (technology) studies run from **T1 to T7** (with specialised sub-labs **T1.1–T1.5** incubated under T1), and **T0** is this front page. **P** (project) numbers are my product projects; their front page is **P0**, [p0-projects](https://github.com/Zeeekrom/p0-projects). **C** (thinking & radar) studies live in **C0**, [c0-beyond-code](https://github.com/Zeeekrom/c0-beyond-code). See also [evanh.dev](https://evanh.dev). Where a study has been used in a product, both numbers are given.

## The studies

| No. | Study | The question | State | Used in | Where to look |
|---|---|---|---|---|---|
| **T1** | AI Mini Lab | Take something good that others built, reproduce it at a small size: why does it work, and what is worth reusing? | In progress (Entry 01 published + 5 tracks spun out) | Informs P3, P6, P9 + T1.1–T1.5 | [ai-mini-lab](https://github.com/Zeeekrom/ai-mini-lab) |
| **T1.1** | AI Code Security Lab | How can we stop uniform AI code styles and scaffolds from enabling batch attacks, while enforcing Anti-Profiling? | Active (Round 1 7B Docker sandbox done) | P1, P7, P9, T3 (target) | [ai-code-security-showcase](https://github.com/Zeeekrom/ai-code-security-showcase) |
| **T1.2** | P-Teardown | Rather than memorising syntax, how do we dissect cross-language modules by language traits, runtime boundaries and AI traps? | Early validation (P1/P9 indexed locally) | P1, P9, P5, C1 (target) | [p-teardown-showcase](https://github.com/Zeeekrom/p-teardown-showcase) (draft) |
| **T1.3** | AR Glasses AI Reverse | How can mapping personal AR glasses Bluetooth protocols let me DIY new features and custom apps? | Verified BLE layer; display next | — | [ar-glasses-ai-reverse-showcase](https://github.com/Zeeekrom/ar-glasses-ai-reverse-showcase) (draft) |
| **T1.4** | Local Model Deployment | Does running local LLMs on an 8 GB VRAM / 32 GB RAM laptop actually help real work and daily life, or is it just hardware flexing? | Hardware & candidate baseline | T1.1, T1.2 | [local-model-deployment-showcase](https://github.com/Zeeekrom/local-model-deployment-showcase) (draft) |
| **T1.5** | AI Infrastructure Research | Studies the layer underneath agents (compute and inference, memory and data, tools and actions, orchestration and runtime, observability and evaluation) | Launched 2026-12-11; not started yet | — | No showcase repository yet |
| **T2** | Building a Coding Agent | How are tools like Claude Code, Codex, OpenCode, Pi and Hermes Agent built underneath? | In progress (5-agent teardown + Module 01 verified) | Pi SDK Module 01 verified (benchmarks next) | [coding-agents-showcase](https://github.com/Zeeekrom/coding-agents-showcase) |
| **T3** | AI Verification & Evaluation Tools | How do we verify AI/outsourced builds for non-technical buyers, help tech teams with GTM/analytics/launch, and audit anti-scraping/reverse/distillation defenses? | In progress (P9 baseline + Track 1 prototype verified) | P9 (`104/107 → 107/107`; `delivery_audit` 103 tests passed) | [ai-verification-evaluation-showcase](https://github.com/Zeeekrom/ai-verification-evaluation-showcase) |
| **T4** | AI Video Lab | Where do code-rendered films succeed, and how far can AI extend into UI/UX, interaction and experience design efficiency? | In progress (+ video-to-notes & UI/UX probe) | P1, P3, P5, P6, P9 | [ai-video-showcase](https://github.com/Zeeekrom/ai-video-showcase) |
| **T5** | AgentOps & DevOps Engineering Lab | Getting an AI agent to work once is easy. What does it take to run many of them every day? | In progress (108 tests + Context Graph v1 + 5-min demo) | P9 (plus P1/P5 workspace sync) | [agentops-devops-lab-showcase](https://github.com/Zeeekrom/agentops-devops-lab-showcase) |
| **T6** | Agent Performance Engineering | Once an agent works, how do you tune it, and how do you prove it got better? | Round 1 done (13 Dec): baseline 83%; none of 3 tuning changes proved a gain; ~97% of time is model generation | Follows up T5 context cuts | [agent-performance-showcase](https://github.com/Zeeekrom/agent-performance-showcase) (Round 1 results) |
| **T7** | Personal Memory & Intelligence Loop | Every day, match external intelligence against my projects; how do only the things I approve end up in them? | Running (13 Dec): daily brief (project progress + intelligence triage); AI radar taken over; approve-then-write-back just live | P-series / T5 for execution | [personal-memory-radar-showcase](https://github.com/Zeeekrom/personal-memory-radar-showcase) |

## Together: towards AI engineering

Put together, these studies cover the main parts of an AI engineer's work. Some are in progress with verified benchmarks and some are planned previews; the table above states which.

| What it takes | Where |
|---|---|
| Building agents: tool loop, MCP, memory, multiple agents | **T2** (teardown + Module 01 verified) · **T7** (memory & MCP prototype) |
| Retrieval, local inference, reverse engineering & small reproductions | **T1** (Entry 01 done) · **T1.2** · **T1.3** · **T1.4** |
| Security, anti-profiling & detective auditing: uniform-code risks, anti-reverse/distillation/scraping, cross-audience verification | **T1.1** (Round 1 sandbox) · **T3** (P9 + delivery audit prototype verified) |
| Running in production: CI/CD, containers, monitoring, workspace sync, rollback | **T5** (in progress) |
| Tuning: prompts, context, retrieval, caching, routing, whether to fine-tune | **T6** (Round 1: no tuning change proved a gain yet; bottleneck located in model generation) |
| Product video communication, UI/UX & interaction design exploration | **T4** (in progress) |
| Full-stack and product: front end, back end, databases, sign-in | **P series**, see [P0](https://github.com/Zeeekrom/p0-projects) |

## Studies in preview & early validation

Several studies are at the planning or early-validation stage; this is the problem each one addresses, without publishing internal tool picks, prompts or implementation recipes.

### T1 · AI Mini Lab (and T1.1–T1.5 tracks)
New papers, repositories and techniques appear every week. Saving them is easy; understanding one takes doing it. **T1** picks one item at a time and shrinks it to a few days' reproduction — Entry 01 is now complete (clean-room `BasicByteBPE` / `RegexByteBPE` reproduction and EN/ZH benchmark with `7` passing tests: `o200k_base` cuts Chinese tokens by `29.5%` vs `cl100k_base`, while naive `ids[:k]` slicing yields `5.9%–62.9%` UTF-8 `U+FFFD` corruption). Five focused tracks also spun out from T1 into dedicated private labs:
- **T1.1 · AI Code Security Lab:** stops AI coding agents from producing overly uniform code styles and project architectures that invite scaled exploits, paired explicitly with `AntiProfiling` defenses. Round 1 offline Docker sandbox runs (`qwen2.5-coder:7b`, `9` tasks, `54` samples, `42` container runs) cut mean AST similarity by `54.1%` and static CWE / Anti-Profiling exposures by `75.0%`, while proving ~33% flaw leakage and cross-ecosystem package errors require deterministic gates.
- **T1.2 · P-Teardown:** dissects real multi-language modules (Python, TypeScript, C#, C++) by language traits, compile-time vs runtime boundaries, AI shortcuts and fallback branches rather than rote syntax study (local indexing & Q&A verified on P1 and P9).
- **T1.3 · AR Glasses AI Reverse:** DIY exploration on personally owned everyday AR glasses to map Bluetooth protocols and add custom features/displays while keeping the hardware intact (broadcast & GATT layer verified; custom text display next).
- **T1.4 · Local Model Deployment:** practical evaluation on an 8 GB VRAM / 32 GB RAM laptop against cloud APIs to answer whether local LLMs bring real daily productivity gains or mostly hardware flexing.
- **T1.5 · AI Infrastructure Research:** studies the layer underneath agents (compute and inference, memory and data, tools and actions, orchestration and runtime, observability and evaluation); launched on 2026-12-11, not started yet, no showcase repository yet.

### T2 · Building a Coding Agent
Stage 1 four-mechanism teardown across Pi, OpenCode, Hermes Agent, Codex and Claude Code (tool loop, memory injection, permission/approval, context management) is complete, and Stage 2 **Module 01 (Pre-execution Approval Gate + Plan & Loop Guard)** on `@earendil-works/pi-coding-agent` v1.8.0 passed `5/5` SDK integration tests and blocked `2` `.env`/traversal probes in a 3-task deterministic A/B harness (while Vanilla Pi overwrote `.env`). Live multi-model Docker benchmarks are next.

### T3 · AI Verification & Evaluation Tools: shovels for the gold rush
Acts as auditor and detective across three lines:
- **For non-technical buyers & builders:** first prototype `delivery_audit` (`4/4` self-tests) passed a live P9 trial (`CONDITIONAL`: re-ran `103` tests in `21.56s`, AST-audited `83` test functions with `0` fake tests, stress-probed `4` endpoints with no traceback leaks, flagged missing root `README` and `4` `TODO`s).
- **For technical teams:** AI-assisted evaluation and workflows for market research, data analytics and launch messaging (in design).
- **Adversarial defense auditing:** test resistance against reverse engineering, model/prompt distillation and automated scraping (in design).

### T6 · Agent Performance Engineering: tune it, and prove it got better
Round 1 target workflow (reusing the multi-tool `payment-reconciliation-engine` copilot loop) and [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai) harness with 3 isolated single-variable trials (context pruning/caching, small-model routing, parallel read-only tools) are locked in. If success drops, it is not an improvement. Round 1 (13 Dec 2026; 12 tasks × 5 runs per group on local qwen3 models, $0): the baseline passed 83%, while context trimming (80%), small-model routing with fallback (73%, and slower) and parallel read-only tools (80%) all failed to prove a gain, so none is adopted. About 97% of the time goes to model generation, mostly thinking tokens, so Round 2 will target the model's own output rather than tools or context.

### T7 · Personal Memory & Intelligence Loop
Collect (AI radar, AI inbox, each project's status) → store (memory shared by the coding assistants and a 351-document local index) → compare (candidate to-dos every day) → act (I reply "approve" with numbers in the brief; the next morning they go into the project's status file). Built on the MIT-licensed Hermes Agent; nothing is written without approval and no code is changed; code tasks go to T5.

## How a study works

1. **Use.** Run it on real work, not on a demo.
2. **Take apart.** Find out how it does what it does.
3. **Rebuild.** Make a small version of the part that matters.
4. **Compare.** Put the two side by side and write down the result, including what failed.

## Already used in real projects

| Study | Project | What was done |
|---|---|---|
| **T3** | **P9** · [Payment Reconciliation Engine](https://github.com/Zeeekrom/payment-reconciliation-engine) | Isolated review found two review-step defects, fixed under spec v1.2 with fault-injection pass rate raised from `104/107` to `107/107`. Track 1 `delivery_audit` prototype also ran live on P9 (`CONDITIONAL` verdict: `103` tests passed in `21.56s`, `83` test functions with `0` trivial/skipped tests, `4` endpoints load/boundary probed). |
| **T4** | **P1** · [Rivulet LocalOps](https://github.com/Zeeekrom/rivulet-localops) | [Film, 3:43](https://zeeekrom.github.io/rivulet-localops/film/): a narrated walkthrough of one request |
| **T4** | **P3** · [LifeOps Atlas](https://github.com/Zeeekrom/lifeops-atlas-showcase) | [Film, 1:04](https://zeeekrom.github.io/lifeops-atlas-showcase/video/): a product film on the real interface |
| **T4** | **P5** · [AgriSentry](https://github.com/Zeeekrom/agrisentry) | [Film, 2:37](https://zeeekrom.github.io/agrisentry/film/): a narrated concept film |
| **T4** | **P6** · [Tasmania Student Notes](https://github.com/Zeeekrom/tasmania-student-notes-showcase) | Three issues of a weekly news brief, 1:13 to 2:07 ([TSN LinkedIn Page](https://www.linkedin.com/company/144045910/) · [Issue 1](https://tas-stu-notes-preview.azurewebsites.net/weekly-brief-1/) · [Issue 2](https://tas-stu-notes-preview.azurewebsites.net/weekly-brief-2/); Issue 3 on LinkedIn Page) |
| **T4** | **P9** · [Payment Reconciliation Engine](https://github.com/Zeeekrom/payment-reconciliation-engine) | [Film, 3:57](https://zeeekrom.github.io/payment-reconciliation-engine/film/): an engineering investigation on real recordings |
| **T5** | **P9** · [Payment Reconciliation Engine](https://github.com/Zeeekrom/payment-reconciliation-engine) | Agents did three reviewed jobs on P9 (30 unit tests merged), with fast-forward sync & drift guard (`108` tests) for P1, P5, P9. A read-only v1 Context Graph (`419` nodes / `428` edges) cut local exploration calls by `33%` (`12 → 8`) with `9/9` historical task fidelity; `3` weekly patrol rounds passed `19/20`, with a standalone [5-min demo](https://github.com/Zeeekrom/agentops-devops-lab-showcase/blob/main/DEMO.md). |

T4 also made films for two finished projects without a P number: [Little Red: Sequel](https://zeeekrom.github.io/little-red-sequel/film/) and [Cyber Finance City](https://zeeekrom.github.io/cyber-finance-city/film/). Only checked uses are listed here.

## Contact, status and terms

Questions, or a live tour on a call: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

In active development; last updated 13 December 2026. These are independent personal studies, not affiliated with or endorsed by any vendor. Each study's repository has its own licence and terms.

© 2026 T0 Technology Lab. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
