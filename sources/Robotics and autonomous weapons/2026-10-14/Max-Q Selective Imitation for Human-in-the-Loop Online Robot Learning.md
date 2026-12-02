---
type: "source"
kind: "paper"
title: "Max-Q Selective Imitation for Human-in-the-Loop Online Robot Learning"
author: ["Wang, Zihang","Wang, Yishan"]
issued: "2026-08-15"
publisher: "arXiv"
link: "https://arxiv.org/abs/2608.15088v1"
arxiv: "2608.15088"
accessed: 2026-10-14
tier: 3
areas: ["Robotics and autonomous weapons"]
topics: ["Robot evaluation inputs, supervision and resource accounting"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Max-Q Selective Imitation for Human-in-the-Loop Online Robot Learning

**Import provenance.** October 14 dot draft; two quoted facts checked against the linked primary source during this session. Reading scope: Max-Qv1§4evaluationclocks,USBprotocoland§4.4plannedablations.

## Provenance
Max-Q v1 developer preprint, read for evaluation clocks and ablation status.

## Who is behind it
Zihang and Yishan Wang propose and evaluate the method. Affiliations/funding were not established in the inspected passages; code and videos were not read.

## Facts
- Curves stop at the "best checkpoint"; most methods' clocks start at the first checkpoint, whereas HIL-SERL retains recorded optimization-window time (§4; August 2026; original protocol). ^f1
- The authors "plan to report" component ablations (§4.4; original prospective statement), so those comparisons do not yet support mechanism attribution. ^f2

## Views
- The authors attribute faster learning to Monte Carlo critics and selective imitation. Library inference: selected peaks, unequal clocks and pending ablations limit a training-speed interpretation. ^v1
