---
title: "1.3.1 模型选型：质量、成本和延迟的三角关系"
date: "2026-12-10"
updated: "2026-12-10"
category: "FDE Interview"
language: "zh-CN"
tags:
  - FDE
  - Applied AI
  - System Design
pairKey: "fde-model-selection"
slug: "fde-model-selection-zh"
series: "fde-interview"
seriesOrder: 5
excerpt: "1.3.1 模型选型：质量、成本和延迟的三角关系"
draft: false
---

[返回专题目录](/blog/fde-interview-playbook-zh)

![任务评测集 → 候选模型 → 质量 / 成本 / 延迟 → 路由或淘汰](/blog/fde/fde-model-selection-zh.svg)

图为概念性主流程，不代表特定厂商实现。 [下载可编辑 Excalidraw 源文件](/blog/fde/fde-model-selection-zh.excalidraw)

## 先定义任务，再选模型
意图分类、复杂政策推理、多模态文档和结构化工具参数需要不同能力。先建立代表性评测集，按语言、任务难度、上下文长度与风险分层。不要只比较通用 leaderboard。

## 一个可计算的例子
以下是虚构费率与评测数据，不是任何供应商报价。

| 模型 | 成功率 | 每请求成本 | P95 |
| --- | --- | --- | --- |
| Small | 84% | $0.002 | 0.8 s |
| Large | 94% | $0.015 | 2.8 s |

若路由器将 25% 的请求交给 Large，其余交给 Small，则平均模型成本为 0.75 × 0.002 + 0.25 × 0.015 = $0.00525。不能直接按 75/25 加权整体成功率：路由改变了各模型处理的任务分布。P95 也不能线性加权。

## 路由策略
先用规则或分类器识别简单任务，再给复杂任务分配更强模型。若回退策略先运行 Small 再运行 Large，应将两次调用的费用与延迟计入，并评估路由器误判和回退触发率。

## 面试
**Q: How would you choose between a small and a large model?**

**A:** I would benchmark both on representative slices, set non-negotiable safety and quality gates, then optimize cost and latency among eligible options. I would validate routing and fallback end to end, not extrapolate from aggregate benchmark scores.

练习：如果 Large 专门处理复杂请求，你需要怎样构造评测集来估算真实上线后的成本和质量？

## 延伸阅读

- [官方参考](https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/)

[下一篇: 1.3.2 Prompt、RAG、Fine-tuning：到底该选哪个？](/blog/fde-rag-or-finetune-zh)
