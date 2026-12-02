---
type: "source"
kind: "paper"
title: "Clairvoyance: Exploiting Far-field EM Emanations of GPU to \"See\" Your DNN Models through Obstacles at a Distance"
author: ["Liang, Sisheng","Zhan, Zihao","Yao, Fan","Cheng, Long","Zhang, Zhenkai"]
issued: "2022-05"
publisher: "2022 IEEE Security and Privacy Workshops (SPW)"
link: "https://doi.org/10.1109/SPW54247.2022.9833894"
doi: "10.1109/spw54247.2022.9833894"
accessed: "2026-10-19"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Physical side channels against neural-network accelerators"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Clairvoyance: Exploiting Far-field EM Emanations of GPU to "See" Your DNN Models through Obstacles at a Distance

**Provenance.** Primary experiment discovered through the physical-extraction bibliography and GPU citation trail. DOI metadata verified. Read §§III and VI–X of the [author-hosted paper](https://zhenkai-zhang.github.io/papers/clairvoyance.pdf) through a delegated researcher in this session. No existing work found in library or shared-source searches.

**Who is behind it.** Academic researchers affiliated with Clemson, University of Florida and University of Central Florida, with NSF support stated. They report their own RF observations and inference method. This is an experimental feasibility paper, not an account of theft in a deployed data centre.

## Facts

- The profiling assumption is access to an "identical or similar GPU" (§III). As of May 2022; original threat model. The method characterizes layer-dependent memory-clock emissions before observing the victim. ^f1
- An RTX 2080 is observed from "2 meters away", including across a "16 cm wall (made of drywall)" (§VII-A). As of publication; original experimental arrangement. Reception uses a USRP B210 and RFSPACE TSA900 antenna. These paired range/obstacle conditions concern architecture leakage, not numerical weights. ^f2
- The paper explicitly says "This approach cannot steal the parameters" (§X). As of publication; original scope limit. It infers architecture and candidate layer configurations; it does not extract trained weight or bias arrays. ^f3

## Views

- Liang and colleagues propose smaller inference inputs, concurrent workloads and inserted short layers as potential defenses (§VIII), reasoning that they weaken leakage or make layer identification ambiguous. No systematic countermeasure efficacy/overhead evaluation establishes durable protection. ^v1

## Summary

Clairvoyance extends physical model-architecture inference from a sensor next to a chip or power cable to far-field RF reception. It observes emissions associated with GPU memory activity and relates their timing and patterns to DNN layers. The RTX 2080 demonstration includes a two-metre separation and a sixteen-centimetre drywall obstacle, making it an important source on the meaning of physical proximity.

The recovered information is structural. The paper explicitly excludes numerical parameter theft. Its configuration search uses plausible restricted choices of input sizes, kernel sizes, strides and kernel counts. Ambiguous timing distributions may require repeated inference observations; some VGG16/ResNet18 layer interpretation is manual, and short operations are difficult to distinguish. Profiling on an identical or similar GPU is assumed, so a claim of arbitrary previously unseen hardware support would exceed this study.

The authors discuss mitigations that reduce signal strength or interrupt recognizable layer patterns, including smaller inputs and concurrent activity. These discussions do not amount to an evaluated security guarantee against a retrained or adaptive receiver. The tested card is a consumer RTX device, not a data-centre A/H-series accelerator. This study therefore contributes an RF range/obstacle demonstration for architecture inference while leaving data-centre weight extraction unresolved.

## Key numbers

- Two metres and sixteen-centimetre drywall belong to the same §VII-A demonstration; neither is a reported weight-extraction range.

## Methods and limits

Far-field software-defined-radio measurements of RTX 2080 memory emissions, profiling hardware, restricted configuration search and partially manual interpretation. No weights, large-model dump or data-centre SKU demonstration. IEEE's policy URI returned by bib is not treated as an open reuse licence.
