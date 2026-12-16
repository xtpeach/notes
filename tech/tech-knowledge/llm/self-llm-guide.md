---
title: self-llm 开源大模型食用指南
notebook: 专业知识
section: 大模型
source: 摘录整理自 datawhalechina/self-llm（2026-12 快照）
---

# self-llm 开源大模型食用指南

Datawhale 开源的《开源大模型食用指南》，面向国内初学者、基于 Linux 平台，覆盖开源大模型的环境配置、本地部署、高效微调全流程，目的是降低开源大模型的使用门槛。

- 仓库：https://github.com/datawhalechina/self-llm
- 许可证：Apache-2.0
- 定位：讲「怎么把开源模型跑起来、用起来、微调起来」；原理部分交给 [Happy-LLM](happy-llm-guide.md)

## 四块主要内容

1. **环境配置**：基于 Linux 的开源 LLM 环境配置指南，按不同模型的要求给出详细步骤。
2. **部署使用**：国内外主流开源 LLM 的部署教程（LLaMA、ChatGLM、InternLM 等）。
3. **部署应用**：命令行调用、在线 Demo 部署、LangChain 框架集成等。
4. **微调**：全量微调与高效微调方法，包括分布式全量微调、LoRA、ptuning 等。

## 官方建议的学习顺序

> 先学环境配置 → 再学模型的部署使用 → 最后学微调。

环境配置是基础，部署使用是基础，微调是进阶。初学者推荐从 Qwen1.5、InternLM2、MiniCPM 这类模型入手。

## 模型与平台覆盖

- 已支持 50+ 主流大语言模型，每个模型提供完整的部署、微调与使用教程，完整列表见仓库的 `support_model.md`。
- 平台专区：除通用 Linux + GPU 外，还有 **AMD GPU（ROCm）**、**昇腾 Ascend NPU**、**摩尔线程 MUSA**、**Apple M 系列（MLX）** 等专区，各自给出环境配置与部署（LM Studio / vLLM / Ollama / llama.cpp / vLLM-ascend / sglang-ascend 等）教程。
- Example 系列是完整的小项目教程，例如：基于《甄嬛传》台词做 LoRA 微调的「Chat-嬛嬛」、人情世故社交场景的「Tianji-天机」、高等数学解题的「AMChat」、复刻个人表达风格的「数字生命」。

## 配套的 Datawhale 项目

| 项目 | 用途 |
|---|---|
| happy-llm | 深入大模型原理、从零训练（进阶首选） |
| tiny-universe | 手写 RAG、Agent、Eval，不调 API |
| so-large-lm | 大模型理论基础课程 |
| llm-universe | 面向小白的大模型应用开发教程（个人知识库助手项目） |

## 注意

- 各模型教程与依赖版本更新较快，命令、版本号与硬件要求**以仓库当前文档为准**，本笔记只记录结构与学习顺序。
- 教程以 Linux 为基准环境，Windows 下建议用 WSL 或容器。

## 相关笔记

- [大模型学习路线](llm-learning-roadmap.md)
- [Happy-LLM 从零构建大模型导读](happy-llm-guide.md)
- [南瓜书公式详解导读](../machine-learning/pumpkin-book-guide.md)
