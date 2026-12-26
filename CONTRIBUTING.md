# Contributing

Add a primary source and one sentence explaining a decision a reader can make after reading it. Keep the main list in English. Chinese reading notes may cover a smaller selection.

## Scope

Core entries show how a coding agent learns from feedback by directly editing software without backpropagation. Related work on agent-written weights, hybrid methods, or evaluation belongs when it offers a concrete comparison or exposes a failure mode. Label a repository demo, essay, project page or preprint accurately. A short description of a failed attempt is useful when the protocol is clear.

## Checklist

- Link the paper or author-maintained project and the implementation when available. Pin a version when the current code and the paper differ.
- Identify the edited artifact, feedback available during search, selection rule and final test. Mark missing information explicitly.
- State material restrictions on gradients, networks, weights, tool use or training. Separate the author model from the submitted program.
- For a result, name its baseline and budget. Distinguish matching a threshold from beating the reference. Avoid copying an abstract or reporting a leaderboard score without context.
- For a benchmark, update the relevant row of [benchmarks.csv](benchmarks.csv) or explain why it is omitted. Use one row per materially different protocol.
- Check links and keep each work in a single primary section. Corrections and negative results are welcome.
