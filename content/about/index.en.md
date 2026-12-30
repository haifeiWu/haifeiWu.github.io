---
title: "About"
description: "Backend & AI Infra engineer in Beijing working on distributed systems, middleware internals, multi-agent workflows, and LLM inference tuning."
showDate: false
showReadingTime: false
showWordCount: false
showPagination: false
---

## Hi, I'm haifeiWu

> **from coder to master……**

I'm a backend and AI infrastructure engineer based in Beijing.

Earlier in my career, I spent most of my time with Java, Netty, Kafka, Redis, and MySQL, reading middleware internals and building my own config center, RPC framework, and unified push platform from scratch. Over the past two years my primary language has shifted to **Go**, alongside **Rust**, **Python**, and **TypeScript**. My day-to-day work has expanded from high-concurrency backend services into multi-agent engineering workflows, unified model routing gateways, and heterogeneous LLM inference optimization.

## What I Built & Explored in 2026

In 2026 I moved my daily engineering workflow into multi-agent collaboration and published a desensitized year-end retrospective generated directly from local session logs and gateway telemetry: [2026 Personal AI Coding Annual Report ↗](https://ai-annual-2026-ks6m9c.web.app/) (in Chinese).

Across the measured window from `2026-06-18` to `2026-12-30` (UTC+8, 196 calendar days), the raw logs recorded:

| Dimension | Measured Figure | Scope & Caliber |
| --- | --- | --- |
| Active Span | **149 days** (**45-day** longest streak) | Deduplicated across clients and gateway; late-night (00:00–05:59) activity was just **1.7%** |
| Full-Log Sessions | **1,000** main sessions / **8,375** prompts | Raw JSONL logs across `pi`, `dsh`, `agy`, `Qoder`, and `WorkBuddy` |
| Tool Executions | **208,018** main (**260,341** total) | Total includes **865** spawned subagents / Swarm workers, plus **326** unattended scheduled runs |
| Compute & Cache | **37.68B** total tokens / **97.22%** cache hit | Deduplicated total; the unified model routing gateway metered **10.44B** tokens across 68,654 requests |

During the first half of the year, I used Claude Code to codify 223 fine-grained permission rules, 15 lifecycle Hook types, and 10 core engineering rules (test-first bugfixes, Git branch guards, `build -> test -> lint` verification gates). That ruleset became the shared baseline across every coding client I ran in the second half.

From July onward, seven coding assistants settled into distinct roles. `pi` handled fast terminal debugging and script verification (493 sessions), `dsh` took on heavy full-stack backend work (320 sessions, averaging 341.7 tool calls per session), `Qoder` and `Codex` acted as independent cross-model read-only code reviewers, `WorkBuddy` drove full-stack Mini Program sprints in July, and `agy` orchestrated parallel multi-agent Swarms through December.

In Q4 my work moved deeper into the AI infrastructure layer, tuning LLM inference throughput and latency on heterogeneous accelerator clusters. In December I ran a 12-day inference tuning marathon that turned upper-bound estimation, noise calibration, and `A-B-A` rollback checks into a Recursive Self-Improvement (RSI) loop alongside per-token unit cost modeling. I closed out the year with a 4-day, 15-node Swarm validation of zero-downtime 1M-context live inference and load balancing.

## Engineering Habits & Stack

Whether writing code by hand or coordinating agents, I keep a few hard boundaries: reproduce production bugs with a failing test before touching business code, state file boundaries and verification commands before multi-file refactors, back up state before destructive Git operations, and attach explicit time windows and calibers to every reported number. Most of my coding happens between 10:00 and 17:00; packaging code review, API regression, read-only SQL checks, and release gates into reusable Skills kept output steady without late-night crunches.

Core stack I work with regularly:

- Languages: Go · Java · Rust · Python · TypeScript
- Backend & Storage: Netty · Kafka · Redis · MySQL · RocksDB · gRPC / RPC · Docker
- AI Infra & Tooling: Unified Model Routing Gateway · MCP (Model Context Protocol) · Multi-Agent / Swarm Orchestration · LLM Harness · Heterogeneous Inference Tuning · 1M Long-Context Benchmarking

## Writing, Open Source & Side Tools

Whenever I finish a project or debug a tricky issue, I leave behind notes I can verify later. The [Blog](/posts/) currently holds nearly 90 original Chinese technical posts, including **62** deduplicated articles migrated from [Juejin](https://juejin.cn/user/1574156379896103/posts), alongside earlier blog notes and 2026 write-ups on ad retrieval internals, an in-memory filter engine, DeepSeek Harness engineering, and WeChat Mini Program builds.

Open-source work and side tools live on the [Projects](/en/projects/) page. On GitHub I maintain 7 public repositories, including [ai-gateway](/en/projects/ai-gateway/), [mcp-gitlab-server](/en/projects/mcp-gitlab-server/), [lightconf](/en/projects/lightconf/) (a distributed config center), [child-rpc](/en/projects/child-rpc/), and [unified-push-platform](/en/projects/unified-push-platform/). I also built two login-free WeChat Mini Programs (*EV Owner Assistant* and *My Baby - Baby Life Log*) for my own EV charging logs and daily parenting notes.

## Get in Touch

- Annual Report: [2026 Personal AI Coding Annual Report](https://ai-annual-2026-ks6m9c.web.app/)
- GitHub: [github.com/haifeiWu](https://github.com/haifeiWu)
- Juejin: [juejin.cn/user/1574156379896103](https://juejin.cn/user/1574156379896103/posts)
- Email: [whfstudio@163.com](mailto:whfstudio@163.com)
