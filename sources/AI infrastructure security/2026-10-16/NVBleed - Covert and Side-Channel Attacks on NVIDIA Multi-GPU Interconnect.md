---
type: "source"
kind: "paper"
title: "NVBleed: Covert and Side-Channel Attacks on NVIDIA Multi-GPU Interconnect"
author: ["Zhang, Yicheng","Nazaraliyev, Ravan","Dutta, Sankha Baran","Marquez, Andres","Barker, Kevin","Abu-Ghazaleh, Nael"]
issued: 2025-03-22
publisher: "arXiv"
link: "http://arxiv.org/abs/2503.17847"
arxiv: "2503.17847"
accessed: 2026-10-16
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Attacks on AI infrastructure and model weights"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: unreviewed
standing: noncanonical
---

# NVBleed: Covert and Side-Channel Attacks on NVIDIA Multi-GPU Interconnect

## Provenance

Original source reached through the Escher scout draft dated 2026-10-16. This importer checked the selected quoted claims against the source; reading scope: Original v1 HTML byline/abstract, §3.1, §5.2, application/Blender data collection, §7 setup, §8 mitigations.

[Read edition](https://arxiv.org/html/2503.17847v1). Other versions/routes of this work: [arXiv](https://arxiv.org/abs/2503.17847v1); [arXiv](https://arxiv.org/html/2503.17847v1); [arXiv](https://arxiv.org/abs/2503.17847).

## Who is behind it

UC Riverside, Brookhaven and Pacific Northwest National Laboratory researchers evaluate their own attacks. Funding was not established in this pass.

## Facts

- The intra-VM attacker can create NVLink contention and observe timing without superuser privileges; §3.1 gives cross-VM attacks a counter-based route. Exact wording: "Without superuser privileges" (§3.1). As of 2025; original source. ^f1
- The contention-channel experiment transmits 10,000-bit balanced messages five times; the GCP result is 70.59 Kb/s with 4.78% edit-distance error. Exact wording: "five times" (§5.2). As of 2025; original source. ^f2
- The application classifier uses 50 traces for each of 18 classes and an 80/20 train/test split. Exact wording: "50 traces" (§6.1 data collection). As of 2025; original source. ^f3

## Views

- Zhang et al.: Counter sampling restrictions reduce but do not eliminate classification leakage (authors report >40% F1 at 1 Hz); complete counter blocking still leaves intra-VM timing leakage. Propose clock restrictions and anomaly detection with practical limitations; confidence not quantified. (§8 Potential Mitigations). ^v1

## Summary

NVBleed studies leakage through NVIDIA GPU interconnect contention and counters. It evaluates covert communication and classification of workloads from collected traces. The intra-VM timing attack needs no superuser privileges. The cross-VM experiment instead relies on usable counters and author-created KVM guests inside one acquired GCP allocation. Experiments cover NVLink V1/V2. The paper discusses counter sampling, clock restrictions and detection as mitigations with practical limitations.

## Key numbers

70.59 Kb/s and 4.78% error (§5.2; ^f2); 18 classes, 50 traces per class (§6.1; ^f3).

## Methods and limits

Controlled NVLink V1/V2 experiments; cross-VM guests were created inside one GCP allocation. §3.1 excludes cross-VM timing while §7 mentions it; this ambiguity is retained. No artifact execution.
