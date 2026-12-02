---
type: "source"
kind: "paper"
accessed: "2026-10-19"
tier: 2
areas: ["AI infrastructure security"]
topics: ["On-device model recovery, reuse and protection"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "DynaMO: Protecting Mobile DL Models through Coupling Obfuscated DL Operators"
author: ["Zhou, Mingyi", "Gao, Xiang", "Chen, Xiao", "Chen, Chunyang", "Grundy, John", "Li, Li"]
issued: "2024-10-19"
publisher: "arXiv"
link: "http://arxiv.org/abs/2410.15033"
arxiv: "2410.15033"
doi: "10.1145/3691620.3694998"
---

# DynaMO: Protecting Mobile DL Models through Coupling Obfuscated DL Operators

**Provenance.** ASE 2024 manuscript read from arXiv PDF. Tables 1, 3, 5 and 6 were rendered and visually checked. Found as the direct runtime-attack successor to ModelObfuscator. Bibliography verified by arXiv helper.

**Who is behind it.** Academic authors include several creators of ModelObfuscator. They both expose earlier weaknesses and propose/test DynaMO. No independent adaptive attack on the new design was evaluated in this library session.

## Facts

- DLModelExplorer dynamically instruments the deployed inference library and recovers model information. Against earlier obfuscation, it reports mean weight extraction rate 98.76% and operator classification 99.89% (Table 1/§3.3, PDF p.6); attacks took "5-20 minutes" per model (§3.3.3). These are original reconstruction metrics, as of 2024. ^f1
- DynaMO's operator coupling reduces the same tool's reported extraction to "52.52% of model weights" (§4.6.2, PDF p.9; Table 3, PDF p.10). WER is defined using recovered weight objects within an elementwise-error threshold, not clearly every scalar parameter. No complete recovered model's inference equivalence is established by this percentage. Original result. ^f2
- With 20 added layers, mean time per 1,000 inputs is x86: 100.9 original, 103.7 ModelObfuscator, 104.9 DynaMO; ARM64: 73.9, 74.3, 74.8 seconds (Table 5, PDF p.11; "seconds per 1000 inputs"). These are separate platforms/means, not single-inference latencies. Original, visually confirmed measurements. ^f3
- Peak RAM means are 58.4 original, 72.8 ModelObfuscator, 74.8 DynaMO, in "Mb per model" (Table 6, PDF p.11). This is approximately 28.1% above the original mean, calculated here; units preserved as printed. Original, visually confirmed measurements. ^f4

## Views

- Zhou and colleagues argue that coupling transformed operators avoids exposing each original operator's complete intermediate computation to straightforward instrumentation. They acknowledge that similar resource-consumption patterns may still permit side-channel analysis (§6). ^v1

## Summary

DynaMO first shows why static concealment of model formats is insufficient. Its DLModelExplorer tool instruments runtime functions, obtains weight data and reconstructs operations and graphs. High reported recovery against earlier protection is a direct challenge to the idea that hiding metadata prevents inspection.

The proposed defence couples linear transformations across operators so that an attacker examining individual operations sees altered information. The same attack tool recovers substantially less information from these models. The measured extraction rate remains partial recovery, and is not a count of complete model thefts or scalar weights. Nor does a lower reconstruction score establish that useful inference cannot be copied using the entire compatible program.

The costs are modest in runtime but larger in RAM in the tested ten vision-model settings. ARM and x86 timings differ and each should retain its own baseline. The work advances resistance to one dynamic program-analysis attack; it does not establish resistance to all adaptive instrumentation, query extraction or side channels.

## Methods and limits

TFLite prototype and ten vision models, no generative foundation-model benchmark or app-developer adoption study. Comparisons use the authors' own reconstruction tool. Tables visually checked.

## Versions and access

Published DOI: https://doi.org/10.1145/3691620.3694998
PDF notice: "To copy otherwise, or republish, to post on servers or to redistribute to lists, requires prior specific permission and/or a fee." (PDF p.1). No full text made.
