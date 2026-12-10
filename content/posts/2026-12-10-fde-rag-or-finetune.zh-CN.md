---
title: "1.3.2 Prompt、RAG、Fine-tuning：到底该选哪个？"
date: "2026-12-10"
updated: "2026-12-10"
category: "FDE Interview"
language: "zh-CN"
tags:
  - FDE
  - Applied AI
  - System Design
pairKey: "fde-rag-or-finetune"
slug: "fde-rag-or-finetune-zh"
series: "fde-interview"
seriesOrder: 6
excerpt: "1.3.2 Prompt、RAG、Fine-tuning：到底该选哪个？"
draft: false
---

[返回专题目录](/blog/fde-interview-playbook-zh)

![失败分析 → 知识缺失？ → 行为偏差？ → 评估改进](/blog/fde/fde-rag-or-finetune-zh.svg)

图为概念性主流程，不代表特定厂商实现。 [下载可编辑 Excalidraw 源文件](/blog/fde/fde-rag-or-finetune-zh.excalidraw)

## 从失败根因开始
模型把退款期限回答错了。可能是输入没有最新政策、模型没有遵循明确规则、检索器找错了文档，也可能是订单 API 返回错误。不同故障需要不同修复。

| 手段 | 适用场景 | 限制 |
| --- | --- | --- |
| Prompt / structured output | 指令、格式、少量示例 | 不能可靠保证事实或授权 |
| RAG | 私有、更新频繁、可引用知识 | 检索与证据质量制约结果 |
| Fine-tuning | 稳定任务行为、格式与领域分布 | 需要数据；不是实时知识库 |
| Tool | 实时状态、计算与外部动作 | 需要接口、权限与容错 |

## 最小实验
固定 200 个虚构政策问答，先比较基础 prompt 与提供正确证据的 oracle。若 oracle 大幅改善而普通 RAG 不改善，先排查召回、ACL 与上下文构造。若 oracle 仍失败，考虑指令、模型能力或有代表性的监督数据。保留独立测试集；不要用测试集反复调参。

## 工程取舍
政策每天更新，应优先考虑有版本和权限的检索；订单状态必须从权威工具查询。只有在证明稳定行为差距后，再评估微调的收益、维护开销和回归风险。这些方法可组合，而不是互相排斥。

## 面试
**Q: A customer wants to fine-tune a model on internal documents. What do you recommend?**

**A:** I would first identify whether the problem is missing knowledge or inconsistent behavior. For changing facts and citations, I would start with access-controlled retrieval. If a stable behavioral gap remains after controlled experiments, I would consider fine-tuning and measure regressions on held-out data.

追问：RAG 的引用能否保证答案忠实？不能，仍需证据一致性评测与无证据时的拒答机制。

## 延伸阅读

- [官方参考](https://docs.cloud.google.com/architecture/rag-reference-architectures)


