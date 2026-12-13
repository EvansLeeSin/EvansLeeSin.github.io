---
title: Cloudflare 开源 Rust 推理引擎 Infire：预填充比 SGLang 快约 44%，定位为参考实现
date: 2026-12-14 08:00:00
tags:
  - AI动态
  - Cloudflare
  - 推理引擎
categories:
  - AI动态
description: Cloudflare 于 12 月 11 日将自研 Rust 推理引擎 Infire 以 Apache 2.0 许可开源；其内部基准显示，在 Kimi K2.7 Code、8 张 H200 的测试中，Infire 预填充最高比 SGLang 0.5.18 快约 44%、解码快约 14%，同时 Cloudflare 明确其为研究性质的参考实现，不计划用于新的模型部署。
---

2026 年 12 月 11 日，Cloudflare 宣布开源 Infire，这是其为 Workers AI 构建的高性能推理引擎，用 Rust 编写，代码发布于 GitHub 的 cloudflareresearch/infire 仓库，采用 Apache License 2.0。Cloudflare 同时说明，Infire 是研究项目，应视为参考实现，而不是可直接用于生产的软件。

<!-- more -->

## 背景

Cloudflare 表示，Infire 起源于 GPU 容量压力：AI 需求增长的同时 GPU 成本居高不下，提高单张 GPU 的吞吐量可以在不牺牲延迟的情况下用更少的 GPU 服务相同负载。与 Infire 同属这一效率方向的项目还包括处理调度与模型共置的 Omni，以及处理权重内存占用的 Unweight。用 Rust 编写引擎使团队可以直接控制批处理、内存使用和 CUDA 内核。

Infire 此前曾在 Workers AI 上部署 Llama 3.1 8B，之后陆续增加了对 Llama 4 Scout、Kimi K2.5 和 Kimi K2.7 Code 的支持。Cloudflare 称，Infire 目前在新模型与服务功能的支持上比主流推理引擎落后一代。

## 性能

Cloudflare 使用 Workers AI 的标准内部基准，在与生产环境相近的隔离环境中，以每台 8 张 H200 GPU 的机器测试 Kimi K2.7 Code。在较高并发水平下，Infire 的预填充最高比 SGLang 0.5.18 快约 44%，解码最高快约 14%，首 token 时间也随之更低。Cloudflare 称，团队通过引导 AI Agent 调优 GPU 内核，并交错处理请求以提高流水线并行阶段的利用率，得到上述结果。

## 预填充与解码分离

Infire 支持预填充（prefill）与解码（decode）分离的架构：预填充通常受计算限制，解码通常受内存带宽限制，将两者拆到独立服务器后可分别调优、独立扩缩，也可运行在不同硬件上。Cloudflare 表示，Workers AI 将生产流量切换到分离式服务后，每 token 时间的 p90 下降了约 3 倍。

Infire 的分离式部署由三个独立服务组成：接受 OpenAI 兼容 HTTP 请求的路由器、预填充服务器和解码服务器。预填充与解码服务器各运行在 8 张 H200 的专用机器上，拓扑分别为 TP4/PP2 和 TP8/PP1。KV 缓存通过 Mooncake Transfer Engine 经 RDMA 在 GPU 内存之间直接传输，不经 CPU 内存中转，分离模式下仅支持 FP8。Cloudflare 提醒，该分离式部署没有应用层认证，预填充与解码服务器应保持在私有网络内。

## 开源与后续定位

编译 Infire 需要 Rust 工具链、NVIDIA 驱动和 13.0 或更高版本的 CUDA 工具包。Infire 除提供 OpenAI 兼容的 HTTP 服务外，还提供 Python API，包括同步生成与轮询两种调用方式。

Cloudflare 表示，尽管 Infire 在部分内部基准中吞吐更高，公司目前不计划将其用于新的模型部署。理由包括新模型与服务技术变化频繁、持续跟进占用了探索新想法的时间，以及 SGLang、vLLM 等项目拥有庞大的贡献者社区。Cloudflare 称，开源 Infire 是为了分享其在类型安全、内存安全的高性能推理方面的经验，供他人探索和实验性能改进。

## 来源

- Cloudflare：[Open-sourcing Infire: Lessons from building an inference engine in Rust](https://blog.cloudflare.com/open-sourcing-infire/)（2026-12-11）
- GitHub 仓库：[cloudflareresearch/infire](https://github.com/cloudflareresearch/infire)
- DEV Community：[Cloudflare Open-Sources Infire: 44% Faster Prefill, but Not for Production](https://dev.to/paullovelace/cloudflare-open-sources-infire-44-faster-prefill-but-not-for-production-1ng1)（2026-12-13）
