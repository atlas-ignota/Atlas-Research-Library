---
type: source
kind: post
title: "Coral summer updates: Post-training quant support, TF Lite delegate, and new models!"
author: ["Tank, Vikram"]
issued: 2019-08-06
publisher: "Google Developers Blog"
link: "https://developers.googleblog.com/en/coral-summer-updates-post-training-quant-support-tf-lite-delegate-and-new-models/"
accessed: 2026-10-15
tier: 3
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Coral summer updates: Post-training quant support, TF Lite delegate, and new models!

**Provenance.** Read the official dated announcement's transfer-learning passage, found through Edge TPU training searches. Also inspected the linked legacy backpropagation tutorial for the interface boundary; that undated tutorial is supporting documentation, not the announcement's publication date.

**Who is behind it.** Vikram Tank, Coral product manager, writing for Google about Google's own product. Primary API announcement, with promotional language; not a controlled benchmark.

## Facts

- The released transfer-learning arrangement removes the final layer before compilation and runs it on the CPU: "implemented on-device to run on the CPU" (transfer-learning paragraph). As of August 6, 2019; original vendor account. ^f1

## Views

- Google presents the arrangement as allowing rapid local personalization of image classifiers. The announcement supplies no controlled training-throughput comparison or security assurance. ^v1

**Library inference.** Inference-only accelerator arithmetic has long been compatible with host-side training. The required graph split and feature output are essential: a complete hardwired model returning only tokens does not automatically expose them. Quantitative newer evidence is in [[Hailo-8L - Frozen-backbone on-device model adaptation]].
