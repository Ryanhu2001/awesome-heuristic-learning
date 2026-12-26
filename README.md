# Awesome Heuristic Learning [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> When can rules, policies, or model weights written by an agent match or beat a strong baseline at the same or lower cost?

In [Jiayi Weng’s formulation of Heuristic Learning](https://trinkle23897.github.io/learning-beyond-gradients/), a coding agent learns from feedback by directly editing a system’s rules, policies, or memory. These edits require no backpropagation.

This list also explores related approaches, including writing model weights directly and combining explicit rules with models fitted to data.

[中文导读](README.zh-CN.md) · [Benchmark comparison](benchmarks.csv) · [Suggest a paper](https://github.com/Ryanhu2001/awesome-heuristic-learning/issues/new)

## Contents

- [Start Here](#start-here)
- [Weight-Space Programming](#weight-space-programming)
- [Rules and Policies](#rules-and-policies)
- [Benchmarks](#benchmarks)
- [Evidence and Controls](#evidence-and-controls)
- [Star History](#star-history)

## Start Here

- **[Learning Beyond Gradients](https://trinkle23897.github.io/learning-beyond-gradients/)** · Jiayi Weng · 2026 · [Code](https://github.com/Trinkle23897/learning-beyond-gradients) — The Breakout agent improves its landing predictor and builds replay tools and regression tests along the way.
- **[Beating Neural Nets with Code](https://trinkle23897.github.io/beating-neural-nets/)** · Jiayi Weng · 2026 · [Code](https://github.com/Trinkle23897/beating-neural-nets) — Two independent sessions converge on Fisher vectors and ridge regression for ImageNet. The agent designs the procedure and the procedure fits the classifier.

## Weight-Space Programming

A strategy can live in source code or in a network’s weights. Look for the feedback that led to the next edit. A one-shot construction gives a useful baseline.

- **[Sparks of Weight-Space Programming](https://rikiyat.github.io/blog/weight-space-programming/)** · MIT CSAIL · 2026 — Experiments 5 and 6 contrast one-shot weight writing in MinAtar with a Go agent that can test and revise its weights.
- **[Interpretable Weight-Space Programming](https://arxiv.org/abs/2611.18114)** · arXiv · 2026 · [Code](https://github.com/csinva/weight-space-programming-autoresearch) — For algorithmic and language tasks, an agent revises weight-generating code on visible examples. The authors then test the models on hidden examples.
- **[Weight-Space Programming Doesn’t Need Transformers](https://arxiv.org/abs/2611.22055)** · arXiv · 2026 · [Code](https://github.com/effl-lab/Weight-Space-Programming) — Given a choice of architecture for ARC science questions, three LLMs independently build sparse concept tables. Later generations see a parent model and its validation score.
- **[Let’s Ask Claude Code to Write Down Your Model Weights](https://wangdongdong.wang/beyond/aiwriteweight/)** · Dong Wang · 2026 — Claude Code constructs MNIST convolution kernels from formulas. Training images supply normalization statistics and ridge regression fits the output layer.
- **[A Language Model Built by Hand](https://www.vals.ai/research/hand-built-language-model)** · Vals AI · 2026 — Agents compile algorithms into Transformer weights and repeatedly receive aggregate scores on the same test sets.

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
