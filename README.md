# Awesome Heuristic Learning [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> What have we overlooked because training neural networks with backpropagation works so well?

In Jiayi Weng’s formulation of **Heuristic Learning (HL)**, a coding agent learns from feedback by editing software directly, without backpropagation. In the related field of **weight-space programming**, the agent can edit the weights themselves.

[中文导读](README.zh-CN.md) · [Benchmark comparison](benchmarks.csv) · [Suggest a paper](https://github.com/Ryanhu2001/awesome-heuristic-learning/issues/new)

## Contents

[Start Here](#start-here) · [Weight-Space Programming](#weight-space-programming) · [Rules and Policies](#rules-and-policies) · [Benchmarks](#benchmarks) · [Evidence and Controls](#evidence-and-controls) · [Star History](#star-history)

## Start Here

### Can an agent edit Qwen’s weights to break a reasoning loop?

In [Sparks of Weight-Space Programming](https://rikiyat.github.io/blog/weight-space-programming/), MIT CSAIL asked GPT-6 Astra to improve Qwen3.5-0.8B at math. With thinking enabled, Qwen often ran out of tokens repeating itself. Astra traced the loops to layers 15 and 19. Editing **0.016% of the weights** helped Qwen finish more answers, raising MATH-500 accuracy from **7.9% to 48.1%**. [Experiment 8 logs](https://github.com/RikiyaT/lm_understand-logs/tree/main/exp8_math) · [Edited model](https://huggingface.co/RikiyaT/Qwen3.5-0.8B-weight-space-programming)

### Could agents write an entire model from scratch?

In [A Language Model Built by Hand](https://www.vals.ai/research/hand-built-language-model), Vals AI gave 200 GPT-Ada agents a **100M-parameter limit**. In 73 hours they built the Transformer *Loch Ericht* without fitting its weights to data. They compiled programs into weights, wrote numerical tables by hand and revised the model using aggregate scores. Loch Ericht solved **32 of 40** grade-school word problems the author wrote after the run.

### Could an agent tackle ImageNet without a neural network?

In [Learning Beyond Gradients](https://trinkle23897.github.io/learning-beyond-gradients/), Jiayi Weng showed how an agent improved its [Breakout policy](https://github.com/Trinkle23897/learning-beyond-gradients/tree/main/atari/breakout) by revising the code between trials. ImageNet was the task he could hardly imagine solving this way.

Six months later, he tried. In [Beating Neural Nets with Code](https://trinkle23897.github.io/beating-neural-nets/), Weng barred neural nets and gradient descent. Two coding agents independently chose Fisher vectors and ridge regression. Fitted on ImageNet-1K, the better classifier reached **66.0% top-1 accuracy**, ahead of TorchVision’s AlexNet at **56.5%**. [Code and results](https://github.com/Trinkle23897/beating-neural-nets)

On an H200, AlexNet had lower single-image p95 latency (17.38 ms vs. 20.77 ms). [Which methods still win at the same cost or latency?](#benchmarks)

## Weight-Space Programming

How much feedback does the agent get? Compare MIT’s [one-shot MinAtar networks](https://github.com/RikiyaT/lm_understand-logs/tree/main/exp5_write_from_scratch) with its [Go network](https://github.com/RikiyaT/lm_understand-logs/tree/main/exp6_go_from_scratch), where the agent could test and revise its work.

- **[Interpretable Weight-Space Programming](https://arxiv.org/abs/2611.18114)** · arXiv · 2026 · [Code](https://github.com/csinva/weight-space-programming-autoresearch) — For algorithmic and language tasks, an agent revises weight-generating code on visible examples. The authors then test the models on hidden examples.
- **[Weight-Space Programming Doesn’t Need Transformers](https://arxiv.org/abs/2611.22055)** · arXiv · 2026 · [Code](https://github.com/effl-lab/Weight-Space-Programming) — Given a choice of architecture for ARC science questions, three LLMs independently build sparse concept tables. Later generations see a parent model and its validation score.
- **[Let’s Ask Claude Code to Write Down Your Model Weights](https://wangdongdong.wang/beyond/aiwriteweight/)** · Dong Wang · 2026 — Claude Code constructs MNIST convolution kernels from formulas. Training images supply normalization statistics and ridge regression fits the output layer.

## Rules and Policies

- **[CLIPPER](https://arxiv.org/abs/2610.14006)** · arXiv · 2026 — A coding model builds a classifier from labeled examples, adding one executable rule at a time.
- **[PolicySmith](https://daehyeok.kim/assets/papers/policysmith-hotnets25.pdf)** · HotNets · 2025 — Trace replay guides cache policy search. A second case study puts generated congestion controllers into the Linux kernel.
- **[Heuristic Learning for Active Flow Control](https://arxiv.org/abs/2607.11565)** · arXiv · 2026 — Agents use a simulator’s public interface to design, test and revise explicit control laws.
- **[Learning and Transferring Closed-Loop Robot Software](https://arxiv.org/abs/2609.19906)** · arXiv · 2026 — The authors compare transfer to new tasks using initial programs, simulation-refined programs or no reference code.
- **[Digital Red Queen](https://arxiv.org/abs/2601.03335)** · GECCO · 2026 · [Code](https://github.com/SakanaAI/drq) — Varying how many past champions a program faces reveals when it learns to handle unfamiliar opponents.

## Benchmarks

| Benchmark | Scope | What the agent does |
| --- | --- | --- |
| [GenesisBench](https://github.com/benchflow-ai/GenesisBench) | 9 tasks | Revisit Weng’s first essay with starter and reference scores as anchors. |
| [Heuristic Bench](https://alantian.net/pub/tian2026heuristics/paper.pdf) · [Talk](https://alantian.net/pub/tian2026heuristics/prez-talk/) | 45 tasks | Revise policies using trajectories and scores, then evaluate the saved programs on fresh seeds. |
| [EvoPolicyGym](https://arxiv.org/abs/2607.02440) | 16 environments | Allocate a fixed interaction budget across testing, diagnosis and revision. |
| [ControlHarbor](https://arxiv.org/abs/2611.16867) | 44 tasks | Build controllers without neural networks or gradient learning and test them under physical perturbations. |
| [AAArena](https://arxiv.org/abs/2610.12341) | 12 games | Choose opponents and analyze replays to compete against archived human-written programs. |

## Evidence and Controls

- **[When Does Feedback Help?](https://arxiv.org/abs/2612.02313)** · arXiv · 2026 — On the hardest coding problems studied, independent sampling outperformed every iterative feedback method tested at the same inference budget.

## Contributing

Open an [issue](https://github.com/Ryanhu2001/awesome-heuristic-learning/issues/new) or [pull request](CONTRIBUTING.md) with a primary link and one sentence on what changed between attempts and how the result was tested. Replications and negative results are welcome.

## Star History

<a href="https://www.star-history.com/?repos=Ryanhu2001%2Fawesome-heuristic-learning&amp;type=date&amp;legend=top-left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Ryanhu2001%2Fawesome-heuristic-learning&amp;type=date&amp;legend=top-left&amp;theme=dark">
    <img alt="GitHub stars over time for Ryanhu2001/awesome-heuristic-learning" src="https://api.star-history.com/svg?repos=Ryanhu2001%2Fawesome-heuristic-learning&amp;type=date&amp;legend=top-left" width="100%">
  </picture>
</a>
