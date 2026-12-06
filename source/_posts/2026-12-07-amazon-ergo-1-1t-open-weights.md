---
title: 亚马逊发布 Ergo：首款开放权重模型，1.1 万亿参数面向编程与 Agent 工作流
date: 2026-12-07 08:00:00
tags:
  - AI动态
  - 亚马逊
  - 模型发布
categories:
  - AI动态
description: 亚马逊于 12 月 1 日在 AWS re:Invent 上发布 Ergo，这是亚马逊首款开放权重模型：1.1 万亿参数的混合专家模型，面向软件工程与长流程 Agent 任务，权重可在 Hugging Face 下载，Bedrock 上每百万输入 token 1 美元、输出 3 美元。
---

2026 年 12 月 1 日，亚马逊在 AWS re:Invent 大会上发布 Ergo（Ergo-1.0），这是亚马逊首款开放权重模型，由亚马逊前沿模型研究（Frontier Model Research，FMR）团队开发，面向软件工程与长流程 Agent 任务。

Ergo 是一个混合专家（MoE）Transformer 模型，总参数 1.1 万亿，每 token 激活 55B 参数。亚马逊表示，模型定位于编写代码、调试应用、调用工具和执行多步骤工作流等场景，也可用于从设计文档生成可用功能、为研究人员或教育者生成交互式演示，以及按政策核对文档等专业工作。

<!-- more -->

## 模型规格

Ergo 每层包含 256 个路由专家加 1 个共享专家，每 token 路由激活其中 8 个专家。上下文窗口为 100 万 token，最大输出 12.8 万 token，知识截止时间为 2026 年 6 月。本次发布为纯文本模型，不处理图像输入。

模型权重以三种精度发布于 Hugging Face：MXFP4（626GB）、MXFP8（1.17TB）和 BF16（2.22TB），支持通过 vLLM 和 SGLang 自行部署，也支持 Docker Model Runner。亚马逊同时提供通过 SageMaker AI 进行微调的支持。

## 性能

亚马逊公布的模型卡数据显示，Ergo 在 DeepSWE 上得分 74.2%，在 Terminal-Bench 4.0 上得分 46.2%，在亚马逊内部的真实工程任务基准 FMR-Bench AI SWE 上得分 65.4%。亚马逊称，在其报告的 7 项编程基准中，Ergo 在美国开放权重模型中排名第一。

在 Amazon Bedrock 上，Ergo 的生成速度超过每秒 400 个输出 token。亚马逊还推出了更快的部署版本 Ergo Turbo，运行于 Trainium3SR 系统，输出速度可达每秒 2200 个 token，目前处于有限预览阶段，定价尚未公布。

## 定价与许可

在 Amazon Bedrock 上，Ergo 的定价为每百万输入 token 1 美元、每百万缓存输入 token 0.03 美元、每百万输出 token 3 美元。模型同时可通过 Bedrock 的全球跨区域推理使用。

模型权重采用 Amazon Ergo Open-Weights License 发布，免费提供，允许运行、微调、修改和再分发，包括商业用途，须遵守其可接受使用政策。该许可包含一项限制：以模型即服务（Model-as-a-Service）形式提供 Ergo、且 12 个月内合计总收入超过 2000 万美元的企业，需要与亚马逊另行签订书面协议。

## 背景

Ergo 是亚马逊首款以自有品牌发布的开放权重前沿模型。此前亚马逊主要通过 Bedrock 提供其他公司的模型。亚马逊表示，训练基础设施从零搭建，耗时 11 个月。发布当天，Ergo 同步上线于亚马逊的 AI 编程助手 Kiro。

## 来源

- Amazon：[Introducing Amazon Ergo: A fast, cost-effective frontier open-weights model for software engineering and agentic workflows](https://www.aboutamazon.com/amazon-ergo)（2026-12-01）
- AWS 文档：[Amazon Ergo-1.0 - Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html)
- Hugging Face 模型卡：[Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo)
- PYMNTS：[Amazon Releases Open-Weight Ergo Model for Autonomous Business Tasks](https://www.pymnts.com/news/artificial-intelligence/2026/amazon-releases-open-weight-ergo-model-for-autonomous-business-tasks/)（2026-12-01）
