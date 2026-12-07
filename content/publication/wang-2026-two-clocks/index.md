---
title: 'The Two Clocks and the Innovation Window: When and How Generative Models Learn Rules'
authors:
- Binxu Wang
- Emma Lucia Byrnes Finn
- Bingbin Liu

author_notes:
- "§ Corresponding author"
- ""
- ""
date: '2026-12-01'
publishDate: '2026-05-11T00:00:00Z'
publication_types:
- paper-conference
publication: '*Conference on Neural Information Processing Systems (NeurIPS) 2026*'

url_pdf: 'https://arxiv.org/abs/2605.10019'

tags:
- Diffusion
- Generative Model
- Learning Dynamics
- Science of AI

abstract: 'Generative models trained on finite data face a fundamental tension: their score-matching or next-token objective converges to the empirical training distribution rather than the population distribution we seek to learn. Using rule-valid synthetic tasks, we trace this tension across two training timescales: τ_rule, the step at which generations first become rule-valid, and τ_mem, the step at which models begin reproducing training samples. Focusing on parity and extending to other binary rules and combinatorial puzzles, we characterize how these two clocks depend on key aspects of the learning setup. We show that τ_rule increases with rule complexity and decreases with model capacity, while τ_mem is approximately invariant to the rule and scales nearly linearly with dataset size N. We define the innovation window as the interval [τ_rule, τ_mem]. This window widens with increasing N and narrows with rule complexity, and may vanish entirely when τ_rule ≥ τ_mem. The same two-clock structure arises in both diffusion (DiT) and autoregressive (GPT) models, with architecture-dependent offsets. Dissecting the learned score of DiT models reveals a corresponding evolution of the optimization landscapes, where rule-valid samples'' basins expand substantially around τ_rule, while training samples'' basins begin to dominate around τ_mem. Together, these results yield a unified and predictive account of when and how generative models exhibit genuine innovation.'
---

An earlier version was presented as an oral at the NeurIPS 2025 SPIGM workshop ([When Rule Learning Breaks](../wang-2025-parity/)).
