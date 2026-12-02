---
type: "source"
accessed: "2026-10-17"
tier: 3
areas: ["AI infrastructure security"]
topics: ["AI inference cost and energy"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "Agentopia on a Consumer GPU: A Reduced-Scale Long-Horizon Port with an 8B Model"
author: ["Huan, Luo"]
issued: "2026-08-25"
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.24215"
doi: "10.48550/arXiv.2608.24215"
arxiv: "2608.24215"
license: "arXiv.org perpetual non-exclusive license"
---

# Agentopia on a Consumer GPU: A Reduced-Scale Long-Horizon Port with an 8B Model

**Provenance.** Primary single-author preprint found in consumer-GPU agent searches. Read v1, §§3–6. After an initial HTTP 429, a sequential bib retry verified the record, rendering the byline Luo Huan as Huan, Luo; name-order ambiguity is retained in this provenance. The paper identifies a public fork, https://github.com/luo675/Agentopia/tree/paper ; that code was not audited here. It excludes raw runs/personas because redistribution provenance is unresolved; this note contains no raw personal data.

**Who is behind it.** Byline is Luo Huan, affiliation Shenzhen University. The author evaluates their own reduced port with one model and unseeded runs; no independent replication or controlled performance scaling is established. Hardware is reported as RTX 5070 Ti with 12 GB VRAM; laptop/desktop variant is not resolved in the text read, so the stated capacity is preserved without inferring a standard desktop configuration.

## Facts

- The model is "Qwen3-8B-AWQ", described as "4-bit quantized", on a reported RTX 5070 Ti with 12 GB VRAM (§3.1). As of August 2026; original setup. Server context is 24,576 tokens, with role output capped at 3,584 and God-model output at 3,840. ^f1
- Inference is "concurrency limited to one request" and uses "max_num_seqs=1" (§3.1). Same as-of; original configuration. Five simulated agents share a serialized endpoint; this is not five concurrently decoding model copies. ^f2
- Three runs completed "52, 52, and 50 weeks" (§4), and a 52-week simulation took "roughly 33–40 hours" (Limitations). Same as-of; original wall-clock account and simulated duration. The third run ended at a context boundary. No tokens/s figure is supplied. ^f3

## Views

- Luo describes feasibility at a five-agent apartment-world scale, while explicitly saying results "do not establish causal behavioral effects" (§5). The simulation's generated memory, health and social variables have no demonstrated correspondence to useful autonomous work. ^v1
