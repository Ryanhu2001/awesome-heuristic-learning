# Awesome Heuristic Learning [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A short reading list on how coding agents turn experience into reusable programs.

[中文导读](README.zh-CN.md) · [Benchmark comparison](benchmarks.csv) · [Contributing](CONTRIBUTING.md)

A Breakout agent misses the ball. On its next attempt it might improve the landing predictor, add a detector for a stuck loop, or write a regression test. **What did the agent change, and does the change help on a new instance?** Those two questions guide this list.

## Start here

1. **[Learning Beyond Gradients](https://trinkle23897.github.io/learning-beyond-gradients/)** · Jiayi Weng · [Code](https://github.com/Trinkle23897/learning-beyond-gradients)  
   Start with the Breakout case study. The policy, the tools for inspecting failures and the tests all evolve together.
2. **[Beating Neural Nets with Code](https://trinkle23897.github.io/beating-neural-nets/)** · Jiayi Weng · [Code](https://github.com/Trinkle23897/beating-neural-nets)  
   Follow the ImageNet experiments. The agent edits code while the resulting classifier fits weights by ridge regression. These are two distinct ways to learn.

## What can an agent learn to write?

These papers share a mechanism, even when their authors use different names for it.

| Program | Paper | What to look for |
| --- | --- | --- |
| Classification rules | [CLIPPER](https://arxiv.org/abs/2610.14006) | How a coding model adds one interpretable rule at a time from labeled examples. |
| Cache and congestion policies | [PolicySmith](https://daehyeok.kim/assets/papers/policysmith-hotnets25.pdf) | How trace replay guides a search for a better cache policy, and what it takes to run a congestion controller in the kernel. |
| Flow controllers | [Heuristic Learning for Active Flow Control](https://arxiv.org/abs/2607.11565) | How an agent revises an explicit control law using only the simulator's public interface. |
| Robot software | [Learning and Transferring Closed-Loop Robot Software](https://arxiv.org/abs/2609.19906) | Whether a new task benefits more from a first draft or from code refined in simulation. |
| Game strategies | [Digital Red Queen](https://arxiv.org/abs/2601.03335) | Why finding a specialist for every opponent can be easier than finding one program that handles them all. |

## How do we measure progress?

| Benchmark | What the evaluation isolates |
| --- | --- |
| [GenesisBench](https://github.com/benchflow-ai/GenesisBench) | Nine tasks derived from Weng's first essay, with starter and reference scores as anchors. |
| [Heuristic Bench](https://alantian.net/pub/tian2026heuristics/paper.pdf) · [Talk](https://alantian.net/pub/tian2026heuristics/prez-talk/) | Agents revise policies using trajectories and scores across 45 tasks. A separate process evaluates the saved programs on fresh seeds. |
| [EvoPolicyGym](https://arxiv.org/abs/2607.02440) | How agents spend a fixed interaction budget on testing, diagnosis and revision. |
| [ControlHarbor](https://arxiv.org/abs/2611.16867) | Whether controllers written without neural networks or gradient learning satisfy task requirements under physical perturbations. |
| [AAArena](https://arxiv.org/abs/2610.12341) | How agents use replays and opponent selection to climb a leaderboard of archived human-written programs. |

**One control worth running.** Give the same model the same budget to write several independent candidates. Use the same validation procedure to select a program from each group, then compare on fresh cases. [When Does Feedback Help?](https://arxiv.org/abs/2612.02313) shows why this comparison matters on hard coding problems.

## Suggest a paper

Open an issue or pull request with a primary link and a sentence explaining what feedback changed the program and how the authors tested it. Negative results are welcome.
