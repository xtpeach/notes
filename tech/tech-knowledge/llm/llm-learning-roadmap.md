---
title: 大模型学习路线
notebook: 专业知识
section: 大模型
source: 自建笔记（依据 happy-llm / self-llm 的章节结构整理）
---

# 大模型学习路线

本笔记把两份开源教程串成一条从「会用到懂原理」的路线，材料来源见文末。

## 阶段划分

### 阶段 0：前置基础

- Python 编程（必须）
- 深度学习基本概念：反向传播、优化器、损失函数
- NLP 术语：分词、词向量、序列建模
- 数学：线性代数、概率论、微积分（读公式推导时用得上）

补基础可走 [动手学深度学习导读](../machine-learning/d2l-guide.md) 与 [南瓜书公式详解导读](../machine-learning/pumpkin-book-guide.md)。

### 阶段 1：先把模型用起来（self-llm）

按官方顺序：**环境配置 → 部署使用 → 微调**。

- 环境配置：Linux（Windows 建议 WSL），按目标模型准备 CUDA / 依赖
- 部署使用：命令行调用、在线 Demo、LangChain 集成
- 微调：全量微调、LoRA、ptuning 等

初学者建议从 Qwen1.5、InternLM2、MiniCPM 这类模型入手。详见 [self-llm 开源大模型食用指南](self-llm-guide.md)。

### 阶段 2：搞懂原理（Happy-LLM 第 1–4 章）

- NLP 基础概念与文本表示演进
- Transformer 架构与注意力机制（含代码实现）
- 三类预训练语言模型架构：Encoder-only / Encoder-Decoder / Decoder-only
- LLM 的定义、训练策略与涌现能力

详见 [Happy-LLM 从零构建大模型导读](happy-llm-guide.md)。

### 阶段 3：亲手训一个（Happy-LLM 第 5–6 章）

- 用 PyTorch 搭一个 LLaMA2 结构的模型，训练 Tokenizer，跑通预训练
- 有监督微调（SFT）
- 用 Transformers 框架复现训练流程
- 高效微调：LoRA / QLoRA

### 阶段 4：做应用（Happy-LLM 第 7–8 章）

- 模型评测
- RAG 检索增强生成
- Agent 智能体
- Agentic RL：GRPO、OPD、Search-R1、ReTool

## 常见岔路

- **只想做应用开发**：阶段 1 + 阶段 4 即可，原理按需补。
- **想读论文 / 做研究**：阶段 2、3 必须扎实，公式推导配合南瓜书与 D2L 补数学。
- **算力有限**：优先小模型（0.5B–7B 量级）+ LoRA 微调；Happy-LLM 第 5 章用 215M 级模型走通全流程，对显卡要求较低（具体硬件建议以仓库「学习与环境准备」为准）。

## 材料来源

- datawhalechina/happy-llm（CC BY-NC-SA 4.0，README 声明）
- datawhalechina/self-llm（Apache-2.0）

## 相关笔记

- [Happy-LLM 从零构建大模型导读](happy-llm-guide.md)
- [self-llm 开源大模型食用指南](self-llm-guide.md)
- [动手学深度学习导读](../machine-learning/d2l-guide.md)
- [南瓜书公式详解导读](../machine-learning/pumpkin-book-guide.md)
