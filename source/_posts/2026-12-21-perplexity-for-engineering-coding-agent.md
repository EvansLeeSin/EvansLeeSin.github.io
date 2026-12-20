---
title: Perplexity 推出 Perplexity for Engineering：同一任务中途可切换模型，编码 Agent 跨机器运行
date: 2026-12-21 08:00:00
tags:
  - AI动态
  - Perplexity
  - 编码Agent
categories:
  - AI动态
description: Perplexity 于 12 月 17 日发布编码 Agent Perplexity for Engineering，可在同一任务中途切换不同厂商的前沿模型，任务可运行在本地、远程机器与云端；其 CLI 在 Artificial Analysis Coding Agent Index v2.1 中以 60.2 分居首，现面向 Pro 与 Max 套餐在 Mac 应用和 CLI（macOS 与 Linux）提供。
---

2026 年 12 月 17 日，Perplexity 发布 Perplexity for Engineering，一款可在本地开发环境、远程机器和云端运行的编码 Agent。Perplexity 表示，该产品历经数月开发，源于其内部工程师对 Agent 工作方式的需求；工程师可以在 Mac 应用或 Perplexity CLI 的同一工作区中编排多个前沿模型，为每个任务选择合适的模型。

<!-- more -->

## 与模型无关的上下文

Perplexity for Engineering 的所有任务都运行在同一套名为 Code Mode 的 harness 上，即为模型提供工具、文件和指令的软件层。Perplexity 表示，编码 Agent 所需的上下文——与 Agent 的往来对话、对代码库的了解以及主要产品决策——保存在 harness 中，而不是绑定在某个模型上。

因此，工程师可以在同一任务的两条消息之间切换到另一家厂商的模型，任务历史保持不变；也可以让两个模型配对工作，一个写代码、另一个审阅。新模型发布后，工程师可以在同一任务中直接换用新模型，并保留已积累的上下文。

## 按任务选择运行机器

Connected Devices 功能将笔记本、工作站以及远程 Linux 或 GPU 服务器连接到 Mac 应用和 Perplexity CLI，已有的 SSH 配置可以直接导入。Perplexity 表示，每个任务可以选择运行的机器：只依赖代码检出的单元测试可以在笔记本上运行，需要访问无公网地址的预发布数据库的集成测试可以运行在能连通该数据库的机器上，GPU 负载测试可以运行在 NVIDIA DGX 上。

在 Mac 应用或 CLI 中启动的任务，可以通过网页、Slack、iOS 或 Android 跟踪进度并审阅 diff。Perplexity 称，工程师合上笔记本后，仍可在手机上查看 Agent 的运行状态。

## 持久化的 Teammates

Teammates 是 Perplexity 的持久化 Agent，可以接受长期指派并自行跟进。Teammate 位于侧边栏中，与工程师的项目和历史并列，在笔记本合上后继续处理长时任务。工程师可以在 Perplexity 或 Slack 中向 Teammate 交办工作；Teammate 会汇报进展，未经批准不执行重大操作，并保留其做过什么、何时做的记录。网页和 Slack 上的共享 Projects 则将团队成员与多个 Teammate 放在同一工作区中，呈现仓库的实时状态。

## 基准与成本

Perplexity 引用 Artificial Analysis Coding Agent Index v2.1（2026 年 12 月 17 日）称，Perplexity CLI 以 60.2 分位居该榜单首位。该指数平均三项基准、共 322 个任务，涵盖对开源仓库的软件工程改动、终端操作以及关于代码库变更的问题，并将每个 Agent 按“模型加 harness”整体评分。Perplexity 的得分来自多模型配置：Gemini 4 Carbon 负责写代码，Claude Opus 5.5 负责审阅；Perplexity 称，这两个模型在各自厂商工具中的得分分别为 55 分和 58 分。

成本方面，Perplexity 公布了其自行运行的 Terminal-Bench 4.1 测试（66 个命令行任务）：来自 Anthropic、OpenAI 和 Google 的前沿模型在 Perplexity Computer 中的通过率，与在各自厂商 harness（Claude Code、Codex 或 Antigravity）中的通过率相差在两个百分点以内；API 成本与 Antigravity 持平，比 Codex 低 21%，比 Claude Code 低 28%。

## 内部使用与可用范围

Perplexity 表示，其仓库中绝大多数 Pull Request 目前由 Perplexity Computer 端到端撰写、审阅和合并。公司首席执行官 Aravind Srinivas 称，产品推迟发布是为了等内部工程师自发迁移过来；12 月第一周，公司 80% 的 Pull Request 经由该工具创建。在 CobbleDB（Perplexity 搜索时检索网页的存储系统）的开发中，两名工程师与数百个编码 Agent 用两个月建成了核心基础设施，迁移后页面批量读取的中位时间从 31.4 毫秒降至 5.6 毫秒。

Perplexity for Engineering 现已在 Mac 应用和 Perplexity CLI（macOS 与 Linux）中面向全部 Pro 与 Max 套餐提供。已在使用 Claude Code 或 Codex 的工程师可以将其对话、skills 和远程 MCP 服务器迁移到 Computer。Srinivas 表示，Windows 和浏览器版本即将推出。企业方面，Perplexity 称其 Enterprise 产品包含 IT 与安全团队所需的身份、治理、共享和资源管理控制，工程、分析和运营团队可以在统一的、与模型无关的预算下共享组织级 skills。

## 来源

- Perplexity：[Introducing Perplexity for Engineering](https://www.perplexity.ai/hub/blog/introducing-perplexity-for-engineering)（2026-12-17）
- SiliconANGLE：[Perplexity moves into vibe coding with its rival to Claude Code and Cursor](https://siliconangle.com/2026/12/17/perplexity-moves-into-vibe-coding-with-its-rival-to-claude-code-and-cursor/)（2026-12-17）
- 9to5Mac：[Perplexity for Engineering brings AI coding to the Mac app](https://9to5mac.com/2026/12/17/perplexity-for-engineering-mac-ai-coding-agent/)（2026-12-17）
