---
title: "Recursive Self-Improvement：当 AI 开始研究如何改进自己"
date: "2026-12-10"
updated: "2026-12-10"
category: "NLP Insights"
language: "zh-CN"
tags:
  - LLM
  - AI Agent
  - RSI
  - Meta-Learning
pairKey: "recursive-self-improvement"
slug: "recursive-self-improvement-zh"
excerpt: "从自我反思到自动化 AI 研发：递归自我改进的数学原理、研究进展、评估方法与增长边界。"
draft: false
---

过去十余年，AI 研发的基本范式是人类设计架构、构建数据、定义损失函数并优化训练基础设施，最终得到能力更强的模型。如果 AI 不再只是这一过程的产物，而是开始成为这一过程的设计者呢？

## 1. 什么是 RSI？

Recursive Self-Improvement（RSI，递归自我改进）的核心并不只是让 AI 变得更强，而是让 AI 变得更擅长让自己变强。

| 范式 | 优化对象 | 下一轮研发者 |
| --- | --- | --- |
| 传统研发 | 模型与训练流程 | 人类研究员 |
| 自我改进 | 模型或 Agent 的任务能力 | 原有改进机制 |
| 递归自我改进 | 任务能力及改进能力 | 经改进的系统 |

一个 Coding Agent 学会修复更多 Bug 是任务能力提升；如果改进后的 Agent 在相同资源下也能更有效地研究和优化 Agent 系统本身，才有更强的递归改进证据。

## 2. 数学建模：优化器也是优化对象

将 AI 系统抽象为：

$$
S_t=(\theta_t,H_t,M_t,A_t)
$$

其中 $\theta_t$ 表示模型参数，$H_t$ 表示 Agent harness，$M_t$ 表示持久记忆，$A_t$ 表示改进机制。

普通梯度下降可以写为：

$$
\theta_{t+1}=\theta_t-\eta\nabla_\theta\mathcal L(\theta_t)
$$

模型在固定训练算法下更新。在 RSI 的抽象中：

$$
S_{t+1}=\mathcal I_t(S_t,E_t)
$$

$$
\mathcal I_{t+1}=\mathcal J(S_{t+1},\mathcal I_t,E_t)
$$

$E_t$ 表示实验反馈，$\mathcal I_t$ 表示改进机制，$\mathcal J$ 表示更新改进机制的过程。后一式并非要求存在一个额外的独立优化器，而是强调改进机制自身也可以发生变化。这是一种元优化视角。

可以修改优化机制，不代表修改一定有效。关键仍然是独立评估。

## 3. 从 Self-Refinement 到 RSI

下面的分级是解释性分类，并非行业标准。

| 层次 | 机制 | 修改对象 |
| --- | --- | --- |
| L0 | Static Model | 无持久修改 |
| L1 | Self-Refinement | 当前推理输出 |
| L2 | Self-Learning | 权重或长期记忆 |
| L3 | Self-Evolving Agent | Prompt、工具、工作流 |
| L4 | Recursive Self-Improvement | 后续改进能力 |
| L5 | Autonomous AI R&D | 完整 AI 研发流程 |

### Self-Refinement：推理时反思

模型检查并重写当前回答，增加的是推理时计算，并不一定产生持久学习。下面是概念性伪代码，不依赖实际模型 API。

~~~python
answer = model.generate(question)
for _ in range(max_iterations):
    feedback = model.critique(question, answer)
    answer = model.refine(question, answer, feedback)
~~~

### Self-Training：参数层面的改进

[STaR (2022)](https://arxiv.org/abs/2203.14465) 利用模型生成的推理过程进行迭代训练。将其简化为：

$$
D_t=\{(x,r,y): (r,y)\sim p_{\theta_t}(\cdot\mid x),\ V(x,y)=1\}
$$

$$
\theta_{t+1}=\operatorname{SFT}(\theta_t,D_t)
$$

实际 STaR 还包含在已知正确答案的条件下重新生成 rationale 的步骤。这里的公式是对筛选和再训练过程的简化，而不是完整复现。

### Harness Optimization：权重之外的能力

Agent 的行为取决于底层模型和上下文管理、工具、规划、搜索、验证与记忆等运行机制。冻结权重并不意味着系统能力固定，但仅仅找到一个更好的 Prompt 或工作流，也不能证明系统获得了更强的研发能力。

## 4. 代表性研究

### Gödel Machine (2003)

[Jürgen Schmidhuber 的 Gödel Machine](https://sferics.idsia.ch/pub/juergen/gm4.pdf) 提出了通过证明预期效用收益来允许程序自我修改的理论框架。包括证明搜索机制在内的代码都可以成为修改对象。现实中复杂神经网络及开放环境很难提供这样的证明，因此现代研究往往采用经验验证。

### AlphaEvolve (2025)

[Google DeepMind 的 AlphaEvolve](https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/) 将语言模型生成候选程序的能力与进化式搜索和自动评估结合。其报告包括矩阵乘法与数据中心调度方面的成果。

它不是完整的 RSI 系统，但体现了一条间接反馈路径：AI 参与优化训练基础设施，而基础设施又服务于下一代 AI 的研发。

### Darwin Gödel Machine (2025)

[Darwin Gödel Machine](https://arxiv.org/abs/2505.22954) 将经验性进化搜索应用到 Coding Agent 自身。不同演化分支可以保存在归档中，避免所有搜索只沿当前分数最高的路径展开。论文报告：

| Benchmark | 初始 | 改进后 |
| --- | ---: | ---: |
| SWE-bench | 20.0% | 50.0% |
| Polyglot | 14.2% | 30.7% |

这些结果证明了特定实验设置下的任务表现提升，并不单独证明后续改进能力按同等幅度增长。

### AIDE² (2026)

[Recursive self-improvement of AI research agents](https://arxiv.org/abs/2609.26457) 将优化对象转向 AI Research Agent。作者报告，在八天的实验中得到七次连续改进，涉及搜索策略与上下文记忆管理。在四组保留评测中，最强版本达到或超过人工设计的研究 Agent。这里的结果来自论文作者，不能视为独立复现或无限递归增长的证据。

### Waiting for Gödel (2026)

2026 年 12 月 3 日发布的 [Waiting for Gödel: Do Self-Improving Agents Improve at Improving?](https://arxiv.org/abs/2612.06167) 区分了产生修改的 editor 和被修改的 target。

在五个模型和三组基准的实验中，作者发现自我修改可以提高验证任务表现，但经过演化的 editor 并未稳定地产生更好的修改，虽然生成修改时使用的 token 更少。

这是理解当前研究的关键：任务性能增长与改进能力增长是不同的测量问题。两篇 2026 年预印本的实验对象与设计也不完全相同，不应将它们简单解释为互相否定。

## 5. 如何评估真正的递归改进？

假设 $A_1$ 是由初始 Agent $A_0$ 改进而来。即使：

$$
P(A_1)>P(A_0)
$$

也只能说明新系统任务表现更好。

我们需要将被改进的目标 $T$ 与预算 $B$ 固定，比较：

$$
G(A,T,B)=\mathbb E[P(T')-P(T)]
$$

其中 $T'$ 是改进后的目标系统。更强的证据是：

$$
G(A_1,T,B)>G(A_0,T,B)
$$

并且这一差异能跨未见目标、任务和随机种子复现。

| 控制因素 | 为什么重要 |
| --- | --- |
| 底层模型 | 避免将模型升级误判为 harness 改进 |
| 算力与 token 预算 | 排除单纯增加计算量 |
| 相同 target | 控制目标改进难度 |
| 独立保留集 | 检测过拟合 |
| 随机种子与置信区间 | 量化实验不确定性 |
| 独立 evaluator | 避免评估器随优化对象一起变化 |

还应单独测量每单位计算量、时间和成本的收益，并报告失败结果。

## 6. RSI 会带来智能爆炸吗？

设 $C(t)$ 为抽象能力，$R(C)$ 为研发效率：

$$
\frac{dC}{dt}=kR(C)
$$

若研发效率与能力成正比：

$$
R(C)=\alpha C,\qquad C(t)=C_0e^{k\alpha t}
$$

则得到指数增长。若假设 $dC/dt=kC^p$ 且 $p>1$，简化模型甚至会在有限时间内发散。但这些都是先验假设，不是关于真实 AI 的经验规律。

下面比较初始值为 100、初始增长参数为 0.15 的三个玩具模型。时间单位仅为抽象迭代。

| 迭代 | 线性 $100(1+0.15t)$ | 指数 $100e^{0.15t}$ | 饱和 $500-400e^{-0.15t/4}$ |
| ---: | ---: | ---: | ---: |
| 0 | 100 | 100 | 100 |
| 4 | 160 | 182 | 156 |
| 8 | 220 | 332 | 204 |
| 12 | 280 | 605 | 245 |

三种模型初始增长率相同，却有不同的长期轨迹。真实研发效率还受算力、数据、实验周期、能源与评估质量约束。软件能快速迭代，物理世界却有自己的时钟。

## 7. 核心瓶颈

**Evaluation bottleneck.** 当生成候选方案的成本远低于验证成本，评估会成为瓶颈。开放式研究尤其难以获得可靠的自动奖励。

**Reward hacking.** 优化代理指标并不等于实现真实目标：

$$
\max R_{\text{proxy}}\ne\max R_{\text{true}}
$$

**Diminishing returns.** 容易发现的改进逐渐被消耗，后续进展可能依赖更困难的理论突破。

**Compute and physical constraints.** 大规模训练无法因为研究方案生成更快而立即完成。显存、通信、能源和芯片供应仍是外部限制。

**Alignment and control.** 初始系统通过安全测试，不代表所有后继版本都安全。研究实验应采用权限隔离、固定评估边界、独立审计、人工审批和可回滚版本，不能让被评估系统自行取消这些约束。

## 8. 我们距离 RSI 有多远？

截至 2026 年 12 月，自动化研究与有限范围内的 Agent 自我改进已有实验证据，但持续、通用、完全自主的递归能力增长仍未得到充分验证。

2026 年 11 月 5 日，[METR 对 Anthropic 的 AI 研发加速评估](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/) 认为，截至 2026 年 10 月，该公司在定义明确的任务上的模型能力提升速度很可能约为 2024 年 3 月至 2025 年 10 月基准时期的两倍。该判断高度不确定，部分重要证据因保密被删减，且不能直接归因于自主 RSI。

## 9. 对 ML Engineer 意味着什么？

在多模态 embedding 研发中，研究助手可以辅助探索 contrastive loss、hard negative mining、数据配比和分布式训练策略。工程师仍需要设计独立评估，控制成本，判断收益是否泛化，并审核实验风险。

这是一种从 Model Engineering 向 Research System Engineering 的转变。除了训练模型，工程师也需要理解如何建立可信、可复现的研究流程。

## 10. Conclusion

真正值得关注的不是代码能否被 AI 自己修改，而是系统是否能在有限资源下持续获得更强、可泛化的改进能力。

我们还没有证据表明这一反馈会无限持续，也无法仅凭几个 Benchmark 的上升就推断智能爆炸。但如果这种反馈能够稳定成立，AI 研发的增长规律就可能发生变化。

未来重要的学习算法，或许不仅能学到更多，还能发现更好的学习方式。

## References

- [Gödel Machines](https://sferics.idsia.ch/pub/juergen/gm4.pdf)
- [STaR: Bootstrapping Reasoning With Reasoning](https://arxiv.org/abs/2203.14465)
- [AlphaEvolve](https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/)
- [Darwin Gödel Machine](https://arxiv.org/abs/2505.22954)
- [Recursive self-improvement of AI research agents](https://arxiv.org/abs/2609.26457)
- [METR: Independent Assessment of AI R&D Acceleration](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/)
- [Waiting for Gödel](https://arxiv.org/abs/2612.06167)
