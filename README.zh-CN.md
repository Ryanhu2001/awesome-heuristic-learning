# Awesome Heuristic Learning [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> 反向传播如此成功，我们会不会因此忽略了其他的学习方法？

在 Jiayi Weng 提出的**启发式学习**（Heuristic Learning，HL）中，编程智能体根据反馈直接修改软件，这一步无需反向传播。在相关的**权重空间编程**研究中，智能体还能直接修改模型权重。

[English](README.md) · [评测协议对照表](benchmarks.csv) · [推荐论文](https://github.com/Ryanhu2001/awesome-heuristic-learning/issues/new)

## 目录

[从这里读起](#从这里读起) · [权重空间编程](#权重空间编程) · [规则与策略](#规则与策略) · [评测基准](#评测基准) · [对照实验](#对照实验) · [Star History](#star-history)

## 从这里读起

### 能不能直接改权重，帮 Qwen 跳出思维循环？

在 [Sparks of Weight-Space Programming](https://rikiyat.github.io/blog/weight-space-programming/) 中，MIT CSAIL 请 GPT-6 Astra 提高 Qwen3.5-0.8B 的数学成绩。Astra 发现，开启思考模式后，Qwen 经常反复推理，耗尽 token 也写不出答案。Astra 在第 15 和 19 层做了修改，只涉及全部权重的 **0.016%**。Qwen 得以答完更多题，MATH-500 准确率从 **7.9% 升至 48.1%**。[实验 8 日志](https://github.com/RikiyaT/lm_understand-logs/tree/main/exp8_math) · [修改后的模型](https://huggingface.co/RikiyaT/Qwen3.5-0.8B-weight-space-programming)

### 既然能改，能不能从零写出整个模型？

在 [A Language Model Built by Hand](https://www.vals.ai/research/hand-built-language-model) 中，Vals AI 把参数上限定在 **1 亿（100M）**。200 个 GPT-Ada 智能体花了 73 小时，从零构建出一个名叫 *Loch Ericht* 的 Transformer。它们把程序编译成权重，手写数值表，再根据汇总分数反复修改，全程没有用数据拟合权重。实验结束后，作者另出了 40 道小学数学应用题，模型答对了 **32 道**。

### 要是不用神经网络，还能做 ImageNet 分类吗？

Jiayi Weng 在 [Learning Beyond Gradients](https://trinkle23897.github.io/learning-beyond-gradients/) 里记录了智能体如何根据每轮试验的反馈，修改[打砖块的策略代码](https://github.com/Trinkle23897/learning-beyond-gradients/tree/main/atari/breakout)。当时，他很难想象这套办法能用来做 ImageNet 分类。

半年后，他真的试了。在 [Beating Neural Nets with Code](https://trinkle23897.github.io/beating-neural-nets/) 中，Weng 禁用了神经网络和梯度下降。两个智能体各自选中了 Fisher 向量和岭回归。用 ImageNet-1K 训练集拟合后，表现更好的分类器取得了 **66.0% 的 Top-1 准确率**，超过 TorchVision 版 AlexNet 的 **56.5%**。[代码与结果](https://github.com/Trinkle23897/beating-neural-nets)

但在 H200 上，AlexNet 的单图 p95 延迟更低，为 17.38 毫秒，智能体写出的分类器则为 20.77 毫秒。[如果成本或延迟不能增加，哪些方法还能赢？](#评测基准)

## 权重空间编程

MIT 还有一组值得对读的实验。在 [MinAtar](https://github.com/RikiyaT/lm_understand-logs/tree/main/exp5_write_from_scratch) 上，智能体需要一次写出网络权重。在[围棋](https://github.com/RikiyaT/lm_understand-logs/tree/main/exp6_go_from_scratch)任务中，它可以先做前向测试，再修改权重。

- **[Interpretable Weight-Space Programming](https://arxiv.org/abs/2611.18114)** · arXiv · 2026 · [代码](https://github.com/csinva/weight-space-programming-autoresearch) — 在算法和语言任务上，智能体根据可见样本的结果修改生成权重的代码，研究者再用隐藏样本检验模型。
- **[Weight-Space Programming Doesn’t Need Transformers](https://arxiv.org/abs/2611.22055)** · arXiv · 2026 · [代码](https://github.com/effl-lab/Weight-Space-Programming) — 在 ARC 科学选择题上，三个模型自由设计架构时都构造了稀疏概念表。后续迭代能看到上一代的模型和验证分数。
- **[Let’s Ask Claude Code to Write Down Your Model Weights](https://wangdongdong.wang/beyond/aiwriteweight/zh/)** · Dong Wang · 2026 — Claude Code 用公式构造 MNIST 卷积核，归一化统计量来自训练图片，最后一层由岭回归拟合。

## 规则与策略

- **[CLIPPER](https://arxiv.org/abs/2610.14006)** · arXiv · 2026 — 模型根据标注样本逐条添加可执行规则，构建可解释的分类器。
- **[PolicySmith](https://daehyeok.kim/assets/papers/policysmith-hotnets25.pdf)** · HotNets · 2025 — 回放访问记录来搜索缓存策略，另一个案例把生成的拥塞控制器部署到 Linux 内核。
- **[Heuristic Learning for Active Flow Control](https://arxiv.org/abs/2607.11565)** · arXiv · 2026 — 智能体通过模拟器的公开接口设计、测试和修改显式控制律。
- **[Learning and Transferring Closed-Loop Robot Software](https://arxiv.org/abs/2609.19906)** · arXiv · 2026 — 在新任务上比较三种条件下的迁移效果，分别提供初稿、仿真反馈改进后的程序或不提供参考代码。
- **[Digital Red Queen](https://arxiv.org/abs/2601.03335)** · GECCO · 2026 · [代码](https://github.com/SakanaAI/drq) — 通过改变历史冠军池的大小，检验演化出的程序能否应对陌生对手。

## 评测基准

| 基准 | 规模 | 智能体的任务 |
| --- | --- | --- |
| [GenesisBench](https://github.com/benchflow-ai/GenesisBench) | 9 项任务 | 复现 Weng 第一篇文章的实验，以初始程序和文章参考成绩标定分数。 |
| [Heuristic Bench](https://alantian.net/pub/tian2026heuristics/paper.pdf) · [演讲](https://alantian.net/pub/tian2026heuristics/prez-talk/) | 45 项任务 | 根据轨迹和分数修改策略，再换随机种子独立复测。 |
| [EvoPolicyGym](https://arxiv.org/abs/2607.02440) | 16 个环境 | 把有限的交互次数分配给测试、诊断和修改。 |
| [ControlHarbor](https://arxiv.org/abs/2611.16867) | 44 项任务 | 在禁用神经网络和梯度学习的条件下编写控制器，并检验其抗物理扰动能力。 |
| [AAArena](https://arxiv.org/abs/2610.12341) | 12 个游戏 | 自主选择对手、分析回放，再与人类选手历年提交的程序比较。 |

## 对照实验

- **[When Does Feedback Help?](https://arxiv.org/abs/2612.02313)** · arXiv · 2026 — 在该研究最难的一组编程题上，同一推理预算下的独立采样胜过了所有受测的反馈迭代方法。

## 参与维护

欢迎[开 Issue](https://github.com/Ryanhu2001/awesome-heuristic-learning/issues/new) 或[提交 PR](CONTRIBUTING.md)。请附原始链接，用一句话说明每轮修改了什么、如何验证结果。也欢迎复现和有启发性的失败实验。

## Star History

<a href="https://www.star-history.com/?repos=Ryanhu2001%2Fawesome-heuristic-learning&amp;type=date&amp;legend=top-left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Ryanhu2001%2Fawesome-heuristic-learning&amp;type=date&amp;legend=top-left&amp;theme=dark">
    <img alt="GitHub Star 数量变化 · Ryanhu2001/awesome-heuristic-learning" src="https://api.star-history.com/svg?repos=Ryanhu2001%2Fawesome-heuristic-learning&amp;type=date&amp;legend=top-left" width="100%">
  </picture>
</a>
