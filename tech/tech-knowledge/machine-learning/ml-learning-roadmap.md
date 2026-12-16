---
title: 机器学习与深度学习学习路线
notebook: 专业知识
section: 机器学习
source: 自建笔记（依据 d2l-zh / pumpkin-book 的章节结构整理）
---

# 机器学习与深度学习学习路线

本笔记把两本开源材料串成一条路线：D2L 负责「会用会写」，南瓜书负责「公式推导补细节」。

## 阶段 1：数学与工具打底

- 微积分（梯度、链式法则）、线性代数（矩阵运算）、概率与信息论
- Python 数据工具：ndarray、pandas
- 框架的自动微分与 API 查阅

对应 D2L「预备知识」章，符号约定见其「符号」章。

## 阶段 2：经典机器学习（西瓜书 + 南瓜书）

按西瓜书顺序走：绪论 → 模型评估与选择 → 线性模型 → 决策树 → 神经网络 → 支持向量机 → 贝叶斯分类器 → 集成学习 → 聚类 → 降维与度量学习 → 特征选择与稀疏学习 → 计算学习理论 → 半监督学习 → 概率图模型 → 规则学习 → 强化学习。

- 公式推不出来时查 [南瓜书公式详解导读](pumpkin-book-guide.md) 对应章节
- 南瓜书作者提醒：初学时第 1、2 章公式不必深究，先过一遍

## 阶段 3：深度学习（D2L 主体）

1. 线性神经网络：线性回归、softmax 回归（先「从零实现」，再「简洁实现」）
2. 多层感知机：过拟合、权重衰减、dropout、初始化
3. 深度学习计算：模型构造、参数管理、自定义层、GPU
4. 卷积神经网络 → 现代 CNN（AlexNet / VGG / GoogLeNet / ResNet / DenseNet）
5. 循环神经网络 → 现代 RNN（GRU / LSTM / seq2seq / 束搜索）
6. 注意力机制：评分函数、多头注意力、自注意力与位置编码、Transformer
7. 优化算法：SGD、动量、AdaGrad、RMSProp、Adam、学习率调度
8. 方向选读：计算机视觉、NLP 预训练与应用、计算性能

详见 [动手学深度学习导读](d2l-guide.md)。

## 阶段 4：进入大模型

D2L 的「注意力机制」与「NLP：预训练」两章是直接前置，之后转入 [大模型学习路线](../llm/llm-learning-roadmap.md)。

## 材料来源

- d2l-ai/d2l-zh（Apache-2.0）
- datawhalechina/pumpkin-book（CC BY-NC-SA 4.0，README 声明）
- 配套教材：周志华《机器学习》（2016 第 1 版）

## 相关笔记

- [动手学深度学习导读](d2l-guide.md)
- [南瓜书公式详解导读](pumpkin-book-guide.md)
- [大模型学习路线](../llm/llm-learning-roadmap.md)
