# Awesome Heuristic Learning 中文导读

[English](README.md) · [评测协议对照表](benchmarks.csv) · [收录说明](CONTRIBUTING.md)

打砖块时，球又没接住。一个编程智能体可能会改落点预测，写个检测器识别反复卡住的局面，或者把这次失误做成回归测试。这份清单关心两个问题。**反馈让智能体改了什么？改完的程序换个场景还管用吗？**

## 从两篇文章开始

1. [Learning Beyond Gradients](https://trinkle23897.github.io/learning-beyond-gradients/) · Jiayi Weng · [代码](https://github.com/Trinkle23897/learning-beyond-gradients)  
   先读 Breakout 的案例。除了游戏策略，智能体还逐步搭建了回放、诊断和测试工具。它从每次失败中积累了哪些能留给下一次的东西？
2. [Beating Neural Nets with Code](https://trinkle23897.github.io/beating-neural-nets/) · Jiayi Weng · [代码](https://github.com/Trinkle23897/beating-neural-nets)  
   再看 ImageNet 实验。智能体通过修改代码学习，代码里的分类器又通过岭回归拟合权重。读这类实验时，值得把这两个过程拆开看。

## 智能体能学会写什么？

这些工作使用的术语各有不同，共同点是智能体能用反馈改进一份可重复运行的程序。

| 程序 | 工作 | 推荐读法 |
| --- | --- | --- |
| 分类规则 | [CLIPPER](https://arxiv.org/abs/2610.14006) | 看模型怎样根据标注样本，一次添一条可解释的规则。 |
| 缓存与拥塞控制策略 | [PolicySmith](https://daehyeok.kim/assets/papers/policysmith-hotnets25.pdf) | 回放访问记录可以检验缓存策略。换成要在内核中运行的拥塞控制器，还得解决哪些问题？ |
| 流体控制器 | [Heuristic Learning for Active Flow Control](https://arxiv.org/abs/2607.11565) | 只通过模拟器的公开接口，智能体如何逐步改出可执行的控制律？ |
| 机器人软件 | [Learning and Transferring Closed-Loop Robot Software](https://arxiv.org/abs/2609.19906) | 换一个新任务，参考初稿与参考经过仿真反馈修改的代码，效果差多少？ |
| 游戏策略 | [Digital Red Queen](https://arxiv.org/abs/2601.03335) | 给每个对手分别写一个克星，和写一个能应付许多对手的程序，难度差在哪？ |

## 怎样衡量进步？

| 评测 | 重点 |
| --- | --- |
| [GenesisBench](https://github.com/benchflow-ai/GenesisBench) | 从 Weng 的第一篇文章整理出九个任务，用初始程序和文章中的参考成绩标定分数。 |
| [Heuristic Bench](https://alantian.net/pub/tian2026heuristics/paper.pdf) · [演讲](https://alantian.net/pub/tian2026heuristics/prez-talk/) | 智能体根据轨迹和分数反复改写策略，评测方用新种子独立复测，覆盖 45 个任务。 |
| [EvoPolicyGym](https://arxiv.org/abs/2607.02440) | 交互次数有限时，智能体怎样把机会分给测试、诊断和修改？ |
| [ControlHarbor](https://arxiv.org/abs/2611.16867) | 不用神经网络和梯度学习，控制器在物理条件发生变化时还能满足要求吗？ |
| [AAArena](https://arxiv.org/abs/2610.12341) | 智能体怎样选择对手、分析回放和修改代码，在历史人类选手提交的程序中提高排名？ |

**值得加的一组对照实验**

给同一个模型相同的预算，让它独立写出多个候选程序。用同一套验证流程，分别从独立采样组和反馈迭代组中选出一个程序，再到新样本上比较。[When Does Feedback Help?](https://arxiv.org/abs/2612.02313) 展示了为什么解难题时尤其需要这个对照。

## 推荐下一篇

欢迎开 Issue 或提交 PR。请附上原始链接，用一句话说明什么反馈改变了程序，以及作者怎样检验改动。我们也收录有启发性的失败实验。
