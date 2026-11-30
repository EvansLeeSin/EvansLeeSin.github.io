---
title: Sber 发布 GigaChat 4：708B 开放权重模型采用 MIT 许可
date: 2026-11-30 08:00:00
tags:
  - AI动态
  - Sber
  - 模型发布
  - 开源权重
categories:
  - AI动态
description: Sber 于 11 月 26 日发布 GigaChat 4，旗舰模型 708B 总参数、每 token 激活 41B，上下文窗口 100 万 token，权重以 MIT 许可在 Hugging Face 开放下载；另有一款 37B 模型采用非商业许可。
---

2026 年 11 月 26 日，Sber 在莫斯科 AI Journey 大会上发布 GigaChat 4，旗舰模型为 708B 参数的混合专家（MoE）模型，权重以 MIT 许可开放下载。这是 GigaChat 系列的第四代旗舰模型。

GigaChat 4 包含两个尺寸：旗舰 GigaChat4-708B-A41B，总参数 708B，每 token 激活约 41B；以及 GigaChat4-37B-A4B，总参数 37B，每 token 激活约 3.8B。两个模型的上下文窗口均为 1,048,576 token。

<!-- more -->

## 架构

708B 模型采用混合架构：MoE 网络结合 DeepSeek Sparse Attention（DSA）与 Gated DeltaNet（GDN）两种注意力机制。模型共 64 层解码器，包含 256 个路由专家，每 token 选取其中 8 个，另设 1 个共享专家。GDN 线性注意力层与 DSA 层按 3:1 的比例交替排布，即 48 层 GDN 与 16 层 DSA。

与 GigaChat 3.5 将即时（Instant）与推理（Reasoning）分为两个独立检查点的做法不同，GigaChat 4 将两种模式合并到同一个检查点中，调用时按请求选择模式。技术报告称，预训练数据规模约为 20 万亿 token。

## 许可与获取

708B 模型的权重在 Hugging Face 的 ai-sage 组织下发布，提供 FP8、BF16、GGUF 三种格式的指令微调版本，以及基础模型与中间训练检查点。仓库未设下载门槛，许可为 MIT，允许商业使用。

37B 模型采用另一份许可——Noncommercial License for Individuals 1.0，仅允许个人出于研究、实验、学习与兴趣目的使用，不包括商业用途。

Sber 同时在 GitHub 发布了 708B 模型的技术报告，并在 Hugging Face 上线了 SGLang 部署指南。vLLM 的集成已合并，SGLang 在发布当日即提供支持。

## 评测成绩

以下成绩均来自 Sber 在模型卡中公布的自测结果，尚未经第三方独立复现。其中 Agent 类基准在 7 小时超时的条件下运行。

推理模式下，708B 模型在 SWE-bench Verified 上为 80.89，Terminal-Bench 2.0 为 71.26，Terminal-Bench 2.1 为 69.66，BFCL v4 为 79.55，Humanity's Last Exam（纯文本、无工具）为 23.91。即时模式下，SWE-bench Verified 为 80.82，Terminal-Bench 2.1 为 66.29。

在同一张对照表中，Sber 列出的对比模型包括 GLM-5.3、DeepSeek V4 Flash、DeepSeek 4.1、Qwen 3.5 397B 与 Mistral 4 Large。其中 SWE-bench Verified 一项，GLM-5.3 为 86.67，DeepSeek V4 Flash 为 81.80；Terminal-Bench 2.0 一项，GLM-5.3 为 71.67，与 GigaChat 4 基本持平。

在长程软件工程基准 DeepSWE 上，708B 模型为 35.40，同一表中 DeepSeek V4.1 Flash 为 74.34。

## 部署要求

模型卡给出的 FP8 部署方案为两台节点、每台 8 块 80GB H100 GPU，张量并行度 16；BF16 版本需要四台同类节点，张量并行度 32。

Sber 列出了已验证可用的 Agent 工具：Pi 1.6.0、Codex CLI 0.171.0 与 DeepSeek Harness 0.2.2-rc.5，通过常规的 OpenAI 兼容接口连接。目前 Hugging Face 上暂无托管推理服务提供该模型。

## 背景

Sber 是俄罗斯最大的银行，由俄罗斯国家控股。美国与欧盟的制裁名单包含该银行，相关合规问题需使用者自行确认。

## 来源

- Hugging Face：[ai-sage/GigaChat4-708B-A41B](https://huggingface.co/ai-sage/GigaChat4-708B-A41B)
- TechTimes：[Sber Releases GigaChat 4 With 1M-Token Window but Lists 35% on Coding Test Where DeepSeek Gets 74%](https://www.techtimes.com/articles/331654/20261127/sber-releases-gigachat-4-1m-token-window-lists-35-coding-test-where-deepseek-gets-74.htm)（2026-11-27）
- MLQ.ai：[Sber open-sources GigaChat 4, a 708B model with a 1M-token context](https://mlq.ai/news/sber-open-sources-gigachat-4-a-708b-model-with-a-1m-token-context/)
- DeAI：[Sber releases GigaChat 4: a 708B open MoE under MIT](https://www.deai.org/news/sber-gigachat-4-open-weights)
