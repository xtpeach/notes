---
title: Happy-LLM 从零构建大模型导读
notebook: 专业知识
section: 大模型
source: 摘录整理自 datawhalechina/happy-llm（2026-12 快照）
---

# Happy-LLM 从零构建大模型导读

Datawhale 开源的《Happy-LLM》是一本系统性的大模型原理与实践教程，主线是「从 NLP 基本研究方法出发，逐层深入到 LLM 的架构基础与训练过程」，并结合主流代码框架带读者亲手搭建、训练一个 LLM。

- 仓库：https://github.com/datawhalechina/happy-llm
- 在线阅读：https://datawhalechina.github.io/happy-llm/
- 许可证：README 声明为 CC BY-NC-SA 4.0（GitHub 接口识别为 NOASSERTION，以仓库声明为准）
- 定位：与 [self-llm 食用指南](self-llm-guide.md) 互补——self-llm 讲「怎么用开源模型」，Happy-LLM 讲「模型为什么是这样、怎么从零训出来」

## 章节结构

| 章节 | 关键内容 |
|---|---|
| 学习与环境准备 | 分章依赖、硬件建议、实践入口 |
| 前言 | 项目缘起、背景、读者建议 |
| 第一章 NLP 基础概念 | 什么是 NLP、发展历程、任务分类、文本表示演进 |
| 第二章 Transformer 架构 | 注意力机制、Encoder-Decoder、手把手搭建 Transformer |
| 第三章 预训练语言模型 | Encoder-only、Encoder-Decoder、Decoder-Only 三类架构对比 |
| 第四章 大语言模型 | LLM 定义、训练策略、涌现能力分析 |
| 第五章 动手搭建大模型 | 实现 LLaMA2、训练 Tokenizer、预训练小型 LLM |
| 第六章 大模型训练实践 | 预训练、有监督微调、LoRA / QLoRA 高效微调 |
| 第七章 大模型应用 | 模型评测、RAG 检索增强、Agent 智能体 |
| 第八章 Agentic-RL | GRPO、OPD、Search-R1、ReTool（Coding Agent-RL） |

## 两条阅读路线

1. **基础知识（第 1–4 章）**：第 1 章补 NLP 背景；第 2 章 Transformer 是全书的理论地基，含代码实现；第 3 章串起经典预训练语言模型与主流 LLM 架构；第 4 章正式进入 LLM 的特点、能力与整体训练过程。
2. **实战应用（第 5–8 章）**：第 5 章用 PyTorch 亲手搭一个 LLM 并跑通预训练与有监督微调；第 6 章换用业界主流的 Transformers 框架高效复现训练流程；第 7 章讲评测、RAG、Agent；第 8 章进入强化学习方向的 Agentic RL。

作者建议按个人兴趣与需求选择性阅读，并强调「理论结合实践」——多复现代码、多参与项目与比赛。

## 配套资源

- 章节依赖是**按章拆分**的，复现代码前先读「学习与环境准备」，不同章节建议用独立的 Python 环境以减少版本冲突（具体依赖版本以仓库当前说明为准）。
- 预训练与微调好的 215M 小模型（Base / SFT 两个版本）托管在 ModelScope。
- 教程提供 PDF 版本与配套教学 PPT，均在仓库 Releases 或 README 给出的链接处获取。
- 第八章的更多 Agentic RL 算法与训练代码，作者另维护仓库 agentic-rl-lab（更新频率更高）。
- Extra Chapter 收录社区投稿的专题 Blog（Transformer 模块设计解读、文本数据处理、生成 Token 的方式等），持续更新。

## 读者前置要求

作者建议具备一定 Python 编程经验，最好有深度学习基础，并了解 NLP 领域的常见概念与术语。

## 相关笔记

- [大模型学习路线](llm-learning-roadmap.md)
- [self-llm 开源大模型食用指南](self-llm-guide.md)
- [动手学深度学习导读](../machine-learning/d2l-guide.md)
