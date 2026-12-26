# Awesome Heuristic Learning [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated guide to coding agents that learn from feedback by editing reusable programs.

[中文导读](README.zh-CN.md) · [Benchmark data](benchmarks.csv) · [Contributing](CONTRIBUTING.md)

A strong final program can come from prior knowledge, more attempts, better selection or useful feedback. This list tracks what changed, which evidence the author saw and how the final program was tested.

## Contents

- [Start here](#start-here)
- [Policy benchmarks](#policy-benchmarks)
- [Experiments and replications](#experiments-and-replications)
- [What makes a convincing experiment](#what-makes-a-convincing-experiment)
- [Adjacent benchmarks](#adjacent-benchmarks)
- [Search methods](#search-methods)
- [Related lists](#related-lists)

## Start here

- [Learning Beyond Gradients](https://trinkle23897.github.io/learning-beyond-gradients/) · [Source](https://github.com/Trinkle23897/learning-beyond-gradients) — Jiayi Weng's May 2026 essay defines the loop. A coding agent reads feedback and directly edits policy code, state representations, tests or memory.
- [Beating Neural Nets with Code](https://trinkle23897.github.io/beating-neural-nets/) · [Source](https://github.com/Trinkle23897/beating-neural-nets) — Weng's December 2026 experiments include ImageNet and Go. The ImageNet program fits weights with ridge regression. An agent can edit a program that itself learns from data.
- [Heuristic Learning course](https://github.com/felixlark/heuristic-learning) — Chinese-language exercises on failure analysis, heuristic patches and feedback, including GridWorld.

**Reading rule.** Identify the author, the artifact it can change and the computation that runs after submission. Restrictions on backpropagation, neural networks, fitted parameters and model calls address different questions. The author model's own pretraining is a separate cost.

## Policy benchmarks

| Project | What the agent can do | What the result measures |
| --- | --- | --- |
| [GenesisBench](https://github.com/benchflow-ai/GenesisBench) · [Suite](https://github.com/benchflow-ai/GenesisBench/blob/main/docs/learning-beyond-gradients-suite.md) | Improve nine task packages mapped to Weng's first essay. [Ant](https://github.com/benchflow-ai/GenesisBench/blob/main/tasks/simulation_heuristics_ant_v1/task.md) allows training and bundled weights. | Hidden performance with two anchors. The starter scores 0 and the article reference scores 100. |
| [Heuristic Bench](https://alantian.net/pub/tian2026heuristics/paper.pdf) · [Talk](https://alantian.net/pub/tian2026heuristics/prez-talk/) | Author and refine policies with trajectory and metric feedback across 45 tasks. | Remeasure attempts on separate seeds and rank authors. Section 4.4 also compares two control tasks with trained RL policies. Working paper. |
| [EvoPolicyGym](https://arxiv.org/abs/2607.02440) · [Code](https://github.com/Linzwcs/EvoPolicyGym) | Allocate a fixed interaction budget over executable policy revisions. | Core16 uses 128 development episodes per environment, 16 validation and 32 assessment cases. Pin the paper version when replicating. |
| [AAArena](https://arxiv.org/abs/2610.12341) · [Code](https://github.com/THU-CST-SAST/AAArena) | Choose opponents, inspect replays and edit game programs for 12 games. | Elo and rank against frozen pools drawn from 1,920 archived human programs. |
| [ControlHarbor](https://arxiv.org/abs/2611.16867) | Write controllers without neural networks or gradient-based learning for 44 tasks on 13 plants. | Separate return, distance and robustness checks. The three locomotion parity tasks require a distance target and at least 90% of reference RL return. |

See [benchmarks.csv](benchmarks.csv) for a filterable comparison of submissions, feedback, selection and baselines. Rows describe specific protocols. Read the linked rules before transferring a claim to another version.

## Experiments and replications

- [Active flow control](https://arxiv.org/abs/2607.11565) · [Prompts](https://github.com/DonsetPG/fluid-heuristic-learning) — Coding agents edit control laws across 13 fluid simulations. Compare simulation budgets separately from author inference costs.
- [HL-ImageNet](https://github.com/xisen-w/hl-imagenet) — A small vision replication. The second phase uses ten Tiny ImageNet classes with separate splits. Read its account of development-set reuse in the first phase.
- [PatchWorld](https://arxiv.org/abs/2605.30880) · [Code](https://github.com/HKBU-KnowComp/PatchWorld) — Repair executable world models using counterexamples from offline trajectories. The learned object predicts transitions.
- [TrajEvo](https://arxiv.org/abs/2505.04480) · [Code](https://github.com/ai4co/trajevo) — Evolve interpretable trajectory prediction heuristics. A useful bridge to earlier work on algorithm design.
- [AHL Studio](https://arxiv.org/abs/2609.16065) — Inspect how sensor activity recognition rules are repaired and exported for use without a language model.
- [ENPIRE](https://arxiv.org/abs/2606.19980) — Physical robot experiments make the cost of resets, verification and failed trials explicit. An adjacent policy-improvement setting.
- [HL-Quant](https://github.com/toddwyl/hl-quant) — An editable strategy module and a fixed backtester illustrate the evaluator boundary. Repeated optimization on a period cannot establish performance on future data.

## What makes a convincing experiment

| Claim | Control to look for |
| --- | --- |
| Feedback improved the program | Give an otherwise identical author its past code with development scores hidden. Apply the same validation selector to both pools. Compare independent sampling too. |
| The agent used information specific to this environment | Swap development feedback between two environments and reselect both pools on the same target validation set. Wrong feedback can actively harm search. |
| The program beats a named baseline | Rebuild the reference and challenger under the same data rules. Freeze the choice before final replay. Report uncertainty, resource use and unsuccessful runs. |
| The alternative avoids a mechanism | Check training, feature extraction and deployment. A frozen neural encoder still uses a neural network. |
| The solution generalizes | Replay on fresh cases, opponents or distributions. Keep the evaluator beyond the author's write access. |

- [When Does Feedback Help?](https://arxiv.org/abs/2612.02313) — On difficult coding problems, the authors found equal-budget parallel sampling competitive enough to beat every feedback mode they tested. The result motivates a control for policy learning.
- [LLM Evolutionary Search Strategies Should Be Compared by Tokens](https://arxiv.org/abs/2610.23977) — Equal proposal counts can hide large inference-cost differences. Check the paired budget before attributing a gain to search.
- [Self-Authored Verification Is Unreliable in Heuristic Self-Improving Agents](https://arxiv.org/abs/2607.24300) — Compare the author's tests against an external evaluator that can detect regressions.

## Adjacent benchmarks

These projects help isolate a design choice. Their goals and terminology vary.

### Machine learning research

- [MLE-bench](https://arxiv.org/abs/2410.07095) · [Code](https://github.com/openai/mle-bench) — Grade predictions on 75 offline Kaggle competitions against historical leaderboard thresholds. [MLE-Bench Revised](https://deploymentsafety.openai.com/gpt-6-3-astra/agentreplay) has a different 72-problem protocol.
- [AIRS-Bench](https://arxiv.org/abs/2602.06855) — Follow a full research cycle on 20 tasks without starter baselines and compare with published results.
- [FrontierML](https://www.frontierml.org/blog/) — Observe competing solution families on the same task and isolated evaluation of submitted inference services under varying spending budgets.
- [AutoScientistBench](https://visual-ai.github.io/autoscientistbench/) — Start from working research repositories and replay patches independently on hidden test data. The project page defines a margin above baseline variation.
- [MLS-Bench](https://arxiv.org/abs/2605.08678) · [Protocol](https://mls-bench.com/blog) — Change one component in 140 problems and test transfer across settings or scales.
- [AI4AI-Bench](https://arxiv.org/abs/2608.20318) · [Code](https://github.com/Einsia/AI4AI-Bench) — Rebuild training recipes from source patches in a fresh environment.
- [DeltaML-Bench](https://arxiv.org/abs/2608.19653) — Improve 48 existing research repositories under a compute allocation and measure gains over published baselines.
- [ResearchGym](https://arxiv.org/abs/2602.15112) — Retain the data, harness and baseline implementations from five papers while withholding the authors' proposed methods.
- [DiscoGen and DiscoBench](https://arxiv.org/abs/2603.17863) · [Project](https://disco-gen.github.io/) — Generate algorithm discovery tasks and evaluate a discovered component on held-out datasets.

### Algorithm engineering

- [ALE-Bench](https://arxiv.org/abs/2506.09050) — Optimize contest solvers over long horizons with execution feedback.
- [HeuriGym](https://arxiv.org/abs/2506.07972) — Evaluate the quality and reliability of generated combinatorial optimization heuristics.
- [CodeClash](https://proceedings.mlr.press/v306/yang26aq.html) — Study iterative changes to software that competes against changing opponents.
- [AlphaResearch](https://arxiv.org/abs/2511.08522) — Combine executable evaluation and simulated peer review on eight open algorithmic problems.
- [Autonomous Optimization Arena](https://github.com/namespace-ERI/AutonomousOptimizationArena-TrackA) — A common evaluation interface covers policies, algorithm implementations and optimization tasks. Consult the individual task contracts.

## Search methods

- [AutoML-Zero](https://proceedings.mlr.press/v119/real20a) — Evolve learning algorithms from elementary operations. Keep the search procedure distinct from the update rule it finds.
- [FunSearch](https://deepmind.google/blog/funsearch-making-new-discoveries-in-mathematical-sciences-using-large-language-models/) — Combine program generation with selection by an external evaluator.
- [Evolution of Heuristics](https://arxiv.org/abs/2401.02051) — Evolve an idea in natural language alongside its implementation.
- [Discovering Multiagent Learning Algorithms with Large Language Models](https://arxiv.org/abs/2602.16928) — Search over learning rules and study how discovered algorithms behave in different games.

## Related lists

- [Awesome Agentic Algorithm Discovery](https://github.com/selimfirat/awesome-agentic-algorithm-discovery) covers algorithm discovery engines, papers and implementations.
- [Awesome LLM4AAD](https://github.com/CIAM-Group/awesome-llm4aad) indexes automated algorithm design by year.
- [Awesome AI for Research](https://github.com/pengqianhan/awesome-AI-for-research#heuristic-learning-using-claude-code-or-codex-as-optimizer) places heuristic learning within the wider research workflow.

Last reviewed 26 December 2026. Numerical results are attributed to the linked sources. Inclusion does not certify replication. [Suggest a change](CONTRIBUTING.md).
