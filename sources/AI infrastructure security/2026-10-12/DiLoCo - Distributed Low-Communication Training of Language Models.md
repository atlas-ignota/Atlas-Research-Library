---
type: source
kind: paper
title: "DiLoCo: Distributed Low-Communication Training of Language Models"
author: ["Douillard, Arthur", "Feng, Qixuan", "Rusu, Andrei A.", "Chhaparia, Rachita", "Donchev, Yani", "Kuncoro, Adhiguna", "Ranzato, Marc'Aurelio", "Szlam, Arthur", "Shen, Jiajun"]
issued: 2023-11-14
publisher: "arXiv"
link: "http://arxiv.org/abs/2311.08105"
doi: "10.48550/arXiv.2311.08105"
arxiv: "2311.08105"
license: "arXiv non-exclusive distribution license"
tier: 1
bib: verified
accessed: 2026-10-12
areas: ["AI infrastructure security"]
topics: ["Compute thresholds and hardware verification"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: unreviewed
standing: noncanonical
---

# DiLoCo: Distributed Low-Communication Training of Language Models

**Provenance.** Read [v3 HTML](https://arxiv.org/html/2311.08105v3), abstract, main comparison and limitations. v1 is November 2023; v3 September 2024. The [DeepMind publication page](https://deepmind.google/research/publications/57039/) describes the same work. Full text of v3 (16 pages), made by the claude-1 fulltext pass on 2026-10-12, which rechecked every quote below and added the Summary, Key numbers and Methods and limits: DiLoCo - Distributed Low-Communication Training of Language Models - Full text. The PDF prints "© 2024 Google DeepMind. All rights reserved" (p. 1), and its Figure 1 graphic carries a "Confidential — Google DeepMind" slide-template label; the full text's converter notes record both and explain why the publicly posted paper was still reproduced (flagged for the auditor).

**Who is behind it.** Google DeepMind researchers testing their own optimization method; no funding disclosure was established, and the paper reports no independent replication.

## Facts

- Eight workers matched synchronous optimization while "communicating 500 times less" (abstract). September 2024 version; original experiments. ^f1
- Experiments cover "60 to 400 million parameters" (§5). September 2024; original scope. ^f2

## Views

- Douillard and colleagues qualify the efficiency claim: "reduces the FLOP and data efficiency" (§5), despite faster wall-clock convergence. ^v1

## Summary

DiLoCo trains a language model across several groups of accelerators ("islands") that are poorly connected to one another. Each worker holds a full copy of the model, trains on its own data shard for H inner steps with AdamW, and then sends only the change in its parameters. A central outer optimizer (Nesterov momentum) averages those changes and updates the shared copy, which goes back to the workers. Because workers talk once every H steps (500 by default) rather than every step, communication falls by roughly that factor, and islands can use different hardware in different places.

The experiments are small: decoder-only transformers of 60M, 150M and 400M parameters on the C4 dataset, usually starting from a checkpoint pretrained for 24,000 steps. In the headline comparison, eight workers reach a validation perplexity of 15.02. That beats a data-parallel baseline with an eight-times larger batch (15.30) in the same number of steps and compute, while communicating 500 times less. Spending the same extra compute on eight times more sequential updates does better (14.72) but takes eight times longer. Ablations show the method tolerates different data on each worker, starting from scratch, changing the number of workers during training and dropping up to half of the parameter exchanges. Gains flatten beyond eight workers.

The authors list the limits themselves: one task and one architecture, models far smaller than frontier systems, workers assumed equally fast, and lower FLOP and data efficiency than simply taking more synchronous steps. The paper shows that at small scale the traffic between training sites can be cut by orders of magnitude with little or no loss in quality. It does not show that total compute, cost or detectability fall by the same factor, and it does not address monitoring. [[INTELLECT-1 Technical Report]] and [[Decoupled DiLoCo for Resilient Distributed Pre-training]] test larger and asynchronous versions.

## Key numbers

- Main setup: 8 workers, H = 500 inner steps per exchange, T = 128 outer steps (64,000 steps) after 24,000 pretraining steps, 88,000 steps in total (§3, pp. 4–5).
- 150M model, validation perplexity (Table 2, p. 4): baseline 16.23; 8× batch with data parallelism 15.30; 8× batch with microbatching 15.30; 8× updates 14.72; DiLoCo 15.02. DiLoCo communicates 8 × N/H against the data-parallel baseline's 8 × N, with 8× the compute and data of the single-worker baseline.
- Model sizes 60M, 150M and 400M (Table 1); improvement over a single worker 4.33%, 7.45% and 7.49% (Table 4, p. 7).
- With H = 1000, "the perplexity increases by only 2.9% relative to H = 50, despite communicating 20× less" (§3.1, p. 6).
- Replicas, non-i.i.d. perplexity: 4 → 15.18, 8 → 15.02, 16 → 14.91, 64 → 14.96 (Table 3, p. 7); diminishing returns beyond 8.
- With a 50% chance of dropping each exchange, "the degradation of perplexity relative to perfect communication is only 2.1%" (§3.1, p. 8).
- Hardware: "machines hosting 16 A100 GPUs" that "were not necessarily co-located in the same geographic region" (§6.1, p. 15).

## Methods and limits

- A variant of federated averaging (FedAvg/FedOpt): AdamW inner optimizer, Nesterov outer optimizer (Algorithm 1, §§2–3).
- C4 data; non-i.i.d. shards by default, built by k-means clustering of a pretrained model's features. Hyperparameters tuned only on the 150M model.
- Validation perplexity only, no downstream benchmarks. Training steps stand in for wall-clock time "since communication across workers is rather infrequent" (§3, p. 4); no real low-bandwidth network timings are reported.
- The authors' stated limits (§5): one task and architecture, sizes far below the state of the art, synchronous equally fast workers, diminishing returns beyond 8 workers, and lower FLOP and data efficiency.
- "500 times less" is a communication-volume ratio against one data-parallel baseline at equal steps and compute, not a saving in compute, cost or energy.
