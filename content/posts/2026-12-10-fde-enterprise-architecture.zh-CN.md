---
title: "1.2.1 企业级 AI 系统：从入口到模型与工具"
date: "2026-12-10"
updated: "2026-12-10"
category: "FDE Interview"
language: "zh-CN"
tags:
  - FDE
  - Applied AI
  - System Design
pairKey: "fde-enterprise-architecture"
slug: "fde-enterprise-architecture-zh"
series: "fde-interview"
seriesOrder: 3
excerpt: "1.2.1 企业级 AI 系统：从入口到模型与工具"
draft: false
---

[返回专题目录](/blog/fde-interview-playbook-zh)

![客户端 / IAM → 编排服务 → 模型与检索 → 策略与工具](/blog/fde/fde-enterprise-architecture-zh.svg)

图为概念性主流程，不代表特定厂商实现。 [下载可编辑 Excalidraw 源文件](/blog/fde/fde-enterprise-architecture-zh.excalidraw)

## 为什么不是一个 LLM API？
企业客服需要回答政策问题、查订单并发起退款。LLM 能生成或选择动作，但不能成为身份认证、授权或账务系统的事实来源。一个可上线系统要明确每一层的责任。

| 层 | 职责 |
| --- | --- |
| 接入层 | 身份认证、租户、限流、请求 ID |
| 编排层 | 会话状态、路由、超时、工具调用 |
| 知识层 | 数据接入、检索、文档 ACL、版本与引用 |
| 模型层 | 结构化生成、推理、模型路由 |
| 执行层 | 服务端权限检查、审批、幂等与审计 |
| 横切层 | 日志脱敏、评估、追踪、告警 |

## 一次请求如何流转
用户问“我的订单能退吗？”网关验证用户身份，编排服务提取意图，订单工具读取当前用户有权访问的订单，检索器获取适用政策。模型依据证据组织回答；若用户请求退款，服务端重新验证资格、金额与审批，不凭模型输出授权。工具结果进入审计记录。

## 容量与延迟
假设每秒 20 个请求，平均占用 2 秒，稳态平均并发约 40（Little's Law）。这不是峰值容量；需要压测尾延迟、重试与流量突刺。串行检索 150 ms、模型 1,400 ms、工具 300 ms，共 1,850 ms，未含排队与网络。

## 面试
**Q: Design an enterprise support assistant.**

**A:** I would separate identity and policy enforcement from probabilistic model decisions, build retrieval and tool interfaces around authoritative systems, and instrument each stage for quality, cost and reliability. Write operations require explicit authorization and idempotency.

追问：哪个层负责防止用户读取另一位客户的订单？答：订单服务自身必须强制校验对象级权限，不能依赖 prompt。

## 延伸阅读

- [官方参考](https://docs.cloud.google.com/architecture/rag-reference-architectures)

[下一篇: 1.2.2 Workflow 还是 Agent：控制流与信任边界](/blog/fde-workflow-boundaries-zh)
