---
type: source
kind: paper
title: "Hermes Attack: Steal DNN Models with Lossless Inference Accuracy"
author: ["Zhu, Yuankun","Cheng, Yueqiang","Zhou, Husheng","Lu, Yantao"]
issued: 2020-06-23
publisher: "arXiv"
link: "https://arxiv.org/abs/2006.12784"
arxiv: "2006.12784"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Hardware attacks on model custody and confidential computing"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Hermes Attack: Steal DNN Models with Lossless Inference Accuracy

**Provenance.** Bibliography verified with bib; read the later [USENIX Security 2021 paper](https://www.usenix.org/system/files/sec21-zhu.pdf), §§1,3.1,4.4–5.3. Metadata above identifies the same work's preprint.

**Who is behind it.** UT Dallas, Baidu Security, VMware and Syracuse authors; work mainly undertaken during a Baidu internship. Author-run experiments.

## Facts

- The adversary needs "physical access to the host machine" to install PCIe monitoring (§3.1, p.1976). Original experimental threat model, 2021 conference edition. ^f1
- Reconstructed models match test accuracy on "10,000 test images" (§4.4, p.1984). Original experiment, same edition; tested MNIST, VGG and ResNet on three older NVIDIA GPU platforms. ^f2
- Their capture buffer could not intercept a roughly 500 MB ImageNet VGG16: "buffer size limitation" (§5.1, p.1984). Original implementation limit, same edition. ^f3

## Views

- Authors suggest larger buffers or repeated partial captures; neither extension is evaluated here. ^v1

## Summary

Unencrypted host–GPU traffic exposed complete tested models after offline reverse engineering. This is physical bus capture, rather than remote API extraction. Its scale limit matters for frontier extrapolation.

## Key numbers

- Reconstruction: 5–17 minutes (Table 5, p.1985); excludes offline preparation.
- Capture buffer: 8 GB, split by direction (§5.1).

## Methods and limits

Older single-GPU vision stacks; no modern confidential-computing or frontier-LLM evaluation.
