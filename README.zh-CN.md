# Awesome Heuristic Learning 中文导读

[完整条目与原始链接](README.md) · [基准对照表](benchmarks.csv) · [收录说明](CONTRIBUTING.md)

一个智能体读到失败反馈，改了几行代码，下一次得分提高了。怎样区分它从反馈中学到了东西、碰巧多试了几次，还是最后的选择器更好？

这里收集智能体利用反馈修改可复用程序的研究，也列出能帮我们分辨上述原因的相邻工作。最后核对日期为 2026 年 12 月 26 日。

## 先看三份材料

1. [Learning Beyond Gradients](https://trinkle23897.github.io/learning-beyond-gradients/) 解释学习过程。记录是谁读了反馈，改了哪些程序、状态表示、测试或记忆。
2. [Beating Neural Nets with Code](https://trinkle23897.github.io/beating-neural-nets/) 展示具体实验。图像分类程序通过岭回归求权重，因此「程序不使用神经网络」与「程序没有拟合参数」是两个判断。
3. [中文动手课程](https://github.com/felixlark/heuristic-learning) 提供 GridWorld、Breakout 等案例。先读失败模式，再对比改动和测试。

## 五个最直接的评测

| 项目 | 最值得读的一处 | 一项容易误读的细节 |
| --- | --- | --- |
| [GenesisBench](https://github.com/benchflow-ai/GenesisBench/blob/main/docs/learning-beyond-gradients-suite.md) | 把原文实验做成九个任务包 | [Ant](https://github.com/benchflow-ai/GenesisBench/blob/main/tasks/simulation_heuristics_ant_v1/task.md) 允许训练和携带权重，不能把全部提交算作无梯度方案。 |
| [Heuristic Bench](https://alantian.net/pub/tian2026heuristics/paper.pdf) | 第 3 节的访问隔离和第 4.4 节的 RL 对照 | Hopper 上最强代码策略超过 PPO，Humanoid 上与 SAC 仍有差距。作者说明交互预算不同。 |
| [EvoPolicyGym](https://arxiv.org/abs/2607.02440) | 每个环境 128 次开发交互、16 个验证案例、32 个最终案例 | 论文的 Core16 和当前仓库框架需要分版本读。主榜比较模型与编程工具的组合。 |
| [AAArena](https://arxiv.org/abs/2610.12341) | 对手选择、对局回放、程序更新 | 12 个游戏中按冻结的人类选手池排名，读分数时要看对手分布。 |
| [ControlHarbor](https://arxiv.org/abs/2611.16867) | 44 个控制任务、13 种被控系统，禁止神经网络和基于梯度的学习 | 三项运动控制对标任务要求回报至少达到 RL 均值的 90%，另有距离要求。通过不代表严格获胜。 |

## 按研究问题选材料

- **想找非神经方法能做到什么**。看[流体控制](https://arxiv.org/abs/2607.11565)、[世界模型](https://arxiv.org/abs/2605.30880)和[小规模图像分类](https://github.com/xisen-w/hl-imagenet)。分别核对模拟次数、测试轨迹、类别数量。
- **想给强算法找替代方案**。对读 [AIRS-Bench](https://arxiv.org/abs/2602.06855)、[FrontierML](https://www.frontierml.org/blog/) 和 [AutoScientistBench](https://visual-ai.github.io/autoscientistbench/)。关注有没有起始实现、提交的是预测还是可执行物、裁判是否重建和复测。
- **想看改动能不能迁移**。读 [MLS-Bench](https://arxiv.org/abs/2605.08678) 和 [DiscoBench](https://disco-gen.github.io/)。换随机种子、换数据集、换规模是三种不同强度的测试。
- **想判断反馈有没有价值**。读[逐轮改稿对比独立采样](https://arxiv.org/abs/2612.02313)、[进化搜索的预算核算](https://arxiv.org/abs/2610.23977)和[自写验证器的失效研究](https://arxiv.org/abs/2607.24300)。同时看推理、环境和执行成本。

## 怎样看一条「战胜基线」的结果

1. 列明基线算法、实现版本、训练集、调参预算和冻结时间。
2. 分开记录智能体的学习方式、交付程序的训练方式、部署时真正运行的计算。手写神经网络可以不用反向传播，冻结的神经编码器仍然属于神经网络。
3. 让各组用同一验证集择优。确认候选程序已冻结，再用没参与开发和选择的样本复测。
4. 同时报告首稿、无分数时多写几版再择优、逐轮获得分数时的结果。记录所有失败、超时和越界提交。
5. 明确结论适用范围。一个程序胜过一个固定实现，只能支持这组数据和资源条件下的比较。
