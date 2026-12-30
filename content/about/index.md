---
title: "关于"
description: "常驻北京的后端与 AI Infra 工程师：分布式系统、中间件源码、多 Agent 工程协作与大模型推理调优。"
showDate: false
showReadingTime: false
showWordCount: false
showPagination: false
---

## 你好，我是 haifeiWu

> **from coder to master……**

常驻北京，日常写后端系统和 AI 基础设施。

早些年主要跟 Java、Netty、Kafka、Redis、MySQL 这些分布式组件打交道，习惯把底层机制拆开看明白，自己动手写过配置中心、RPC 框架和统一消息推送平台。这两年主力语言转到了 **Go**，业余也写 **Rust**、**Python** 和 **TypeScript**，工作重心从高并发后端服务一路延伸到了多 Agent 协作工具链、统一模型路由网关和异构算力推理调优。

## 2026 在折腾什么

2026 年我把日常研发全面迁进了多 Agent 协作流，年底基于本地原始会话日志和网关账单整理了一份公开脱敏复盘：[2026 个人 AI 编程年度报告 ↗](https://ai-annual-2026-ks6m9c.web.app/)。

按 `2026-06-18` 至 `2026-12-30`（UTC+8，共 196 个自然日）的实测口径，全年留下的核心记录如下：

| 维度 | 实测数据 | 口径说明 |
| --- | --- | --- |
| 活跃跨度 | **149 天**（最长连续 **45 天**） | 跨端精确去重；00:00–05:59 深夜占比仅 **1.7%** |
| 完整日志会话 | **1,000 场**主会话 / **8,375 轮**指令 | `pi`、`dsh`、`agy`、`Qoder`、`WorkBuddy` 五端原始日志 |
| 工具执行 | **208,018 次**（全执行 **260,341 次**） | 全执行含派生的 **865 个**子代理 / Swarm Worker，另跑过 **326 次**定时自动化 |
| 算力与缓存 | **376.84 亿**总 Token / **97.22%** 缓存命中 | 跨端去重总盘；统一模型路由网关独立计量 **104.43 亿** Token（68,654 次请求） |

上半年主要在 Claude Code 里立规矩，沉淀出 223 条细粒度权限、15 类生命周期 Hook 和 10 条核心工程纪律（TDD 修缺陷、Git 分支保护、`build -> test -> lint` 门禁），后来这套规则成了下半年所有客户端共用的母本。

到了下半年，7 个编程助手逐渐跑出了各自的分工。`pi` 负责高频终端排障与脚本验证（493 场），`dsh` 扛复杂后端全栈攻坚（320 场，场均 341.7 次工具调用），`Qoder` 和 `Codex` 专职跨模型独立只读代码评审，7 月先用 `WorkBuddy` 把小程序全栈跑通，11 月底再切进 `agy` 做多 Agent Swarm 并行编排。

四季度开始往底层 AI Infra 深挖，在异构加速卡集群上调大模型推理的吞吐与时延。12 月连续跑了 12 天推理调优实验，把上界估算、噪声标定和 `A-B-A` 回切验证固化成递归式自我改进（RSI）闭环，顺带算清不同硬件档位的单 Token 成本；12 月底连续四天用 15 节点 Swarm 跑完了 1M 超长上下文在线零停服压测与负载均衡验证。

## 工程习惯与技术栈

不管是自己敲代码还是调度 Agent，我习惯守几条硬边界：修生产 Bug 先写能稳定复现的失败单测；跨文件重构先确认改动边界与验证命令；高危操作前先留备份；写技术方案和数据复盘，每个数字都要交代时间窗和测量口径，没验证过的直接写「未验证」。全年编码高峰基本都在白天 10:00 到 17:00，把评审、接口回归、只读 SQL 取证和发布门禁做成可复用的 Skill 之后，不用靠熬夜也能维持连续输出。

日常高频使用的技术栈：

- 语言：Go · Java · Rust · Python · TypeScript
- 后端与存储：Netty · Kafka · Redis · MySQL · RocksDB · gRPC / RPC · Docker
- AI Infra 与工程：统一模型路由网关 · MCP (Model Context Protocol) · 多 Agent / Swarm 编排 · LLM Harness · 异构算力推理调优 · 1M 长上下文压测

## 写作、开源与小工具

平时做完项目或踩完坑，习惯顺手留一份可复查的记录。站里的[技术博客](/posts/)目前攒了近 90 篇原创中文文章，其中 **62 篇**早年首发于[掘金](https://juejin.cn/user/1574156379896103/posts)并经去重迁回本站，其余来自早期独立博客和 2026 年在本站直发的实战复盘（广告检索系统源码、自研内存检索引擎、DeepSeek Harness 实践与微信小程序开发记录等）。

代码和边角料工具都收在[项目页](/projects/)。GitHub 上维护着 7 个开源仓库，包括统一大模型网关 [ai-gateway](/projects/ai-gateway/)、[mcp-gitlab-server](/projects/mcp-gitlab-server/)、分布式配置中心 [lightconf](/projects/lightconf/)、轻量 RPC 框架 [child-rpc](/projects/child-rpc/) 和统一推送平台 [unified-push-platform](/projects/unified-push-platform/)；另外还写了两个免登录微信小程序（「电车车主小助手」与「我的宝贝-宝贝生活记录」），用来解决自己开电车记账和日常带娃记录的实际需求。

## 联系与延伸阅读

- 年度复盘：[2026 个人 AI 编程年度报告](https://ai-annual-2026-ks6m9c.web.app/)
- GitHub：[github.com/haifeiWu](https://github.com/haifeiWu)
- 掘金：[juejin.cn/user/1574156379896103](https://juejin.cn/user/1574156379896103/posts)
- 邮箱：[whfstudio@163.com](mailto:whfstudio@163.com)
