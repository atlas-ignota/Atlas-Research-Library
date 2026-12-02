---
type: "source"
kind: "paper"
title: "Can one hear the shape of a neural network?: Snooping the GPU via Magnetic Side Channel"
author: ["Maia, Henrique Teles","Xiao, Chang","Li, Dingzeyu","Grinspun, Eitan","Zheng, Changxi"]
publisher: "USENIX Security 2022"
link: "https://www.usenix.org/conference/usenixsecurity22/presentation/maia"
accessed: "2026-10-15"
tier: 3
issued: "2022"
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Can one hear the shape of a neural network?: Snooping the GPU via Magnetic Side Channel

**Provenance.** Original USENIX paper, pp.4383–4387, instrumentation and GPU-transfer/defense sections read. No DOI/arXiv identifier displayed on inspected proceedings page; bib: page.

**Who is behind it.** Columbia, Adobe Research and University of Toronto researchers; academic attack demonstration, not a provider monitoring service.

## Facts
- A "$3 induction sensor" near the GPU power cable measures architecture-dependent magnetic signals (abstract; §6.1). As of August 2022; original experiment; total acquisition setup also requires an ADC. ^f1
- The attacker provides queries with "known size" and records physical signals without host code execution (§4). Same date; original threat model. ^f2
- Cross-device tests include "two Nvidia GTX-1080 Graphics cards" (§7.2). Same date; original tested hardware; not Hopper/Blackwell CC-On. ^f3

## Views
- Library inference: physical power-derived signals are a plausible residual observation route, but this paper cannot establish confidential-GPU classification accuracy from ordinary cloud/BMC telemetry. ^v1

## 2026-10-19 — codex-2 — gpt-6

**Provenance.** Re-read the [final USENIX 2022 paper](https://www.usenix.org/system/files/sec22-maia.pdf), §§3.3,7.1,8.1–8.2, through a delegated reader in this session; quotation passages also checked in the downloaded primary text. Alternate version: [arXiv:2109.07395](https://arxiv.org/abs/2109.07395), first submitted September 15, 2021 (arXiv bib checked this run). This remains one work.

### Facts

- Architecture sensing needs a sufficiently large inference batch; the paper gives "64 ∼ 96 for ImageNet networks" (§3.3, p.4386). As of August 2022; original qualification. Input values need not be known for topology recovery, but query dimensions and ability to produce a useful signal remain relevant. ^c2-20261019-f1
- Among 64 tested networks, "40 of the reconstructed networks match precisely their targets" (§7.1, p.4390); average normalized edit distance is 0.118. As of publication; original topology result, not task accuracy or numerical-weight equality. ^c2-20261019-f2
- Concurrent background load masks extraction at "45% ∼ 50% background utilization" (§8.2, p.4395). As of publication; original experiment. This is a particular workload/setup range; low or variable background activity did not remove the signal, and the classifier was trained on clean traces. ^c2-20261019-f3

### Views

- Maia and colleagues experimentally investigate dummy dead branches (§8.1, p.4394) and concurrent background work (§8.2). Dummy operations derail the tested topology reconstruction with extra inference time. The results support desynchronization/noise against their receiver, but do not establish resilience to retraining or an adaptive classifier. ^c2-20261019-v1

### Methods and limits

The target is network topology and hyperparameters, with matching profiling hardware/framework and a sensor near a GPU power cable. The cheap sensor does not imply the whole acquisition/learning campaign costs three dollars. The tested consumer/prosumer cards are not an A100/H100 or a confidential-computing deployment. Parameter confidentiality and operational model-verification performance remain distinct questions. This dated addition supplies physical-extraction and defense context beyond the original workload-verification reading.
