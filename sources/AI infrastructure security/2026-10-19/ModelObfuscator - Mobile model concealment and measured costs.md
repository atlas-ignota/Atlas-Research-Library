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
title: "ModelObfuscator: Obfuscating Model Information to Protect Deployed ML-Based Systems"
author: ["Zhou, Mingyi", "Gao, Xiang", "Wu, Jing", "Grundy, John", "Chen, Xiao", "Chen, Chunyang", "Li, Li"]
issued: "2023-07-12"
publisher: "Proceedings of the 32nd ACM SIGSOFT International Symposium on Software Testing and Analysis"
link: "http://dx.doi.org/10.1145/3597926.3598113"
doi: "10.1145/3597926.3598113"
arxiv: "2306.06112"
---

# ModelObfuscator: Obfuscating Model Information to Protect Deployed ML-Based Systems

**Provenance.** ISSTA 2023 paper read from an author's PDF; Tables 4–6 checked visually against row/column labels. Found through the 2026 mobile-security review and DynaMO follow-up. Bibliography verified by DOI helper. Read copy: https://gaoxiang9430.github.io/papers/issta2023.pdf

**Who is behind it.** Academic software-engineering/security researchers evaluate their own TFLite transformation tool. The later DynaMO paper includes overlapping authors and attacks this earlier approach; original protection claims need that qualification.

## Facts

- Protection combines operator renaming, parameter encapsulation, altered structure, shortcuts and extra layers (§3). Parameters are embedded in a customized runtime library; removing the recognizable weight file does not remove the device's weight copy. As of 2023; original design. ^f1
- Ten vision models, including two obtained from Android apps, are evaluated (§4). Table 4 reports mean time 108.8 seconds original versus 110.2 obfuscated per 1,000 inputs, with 20 extra shortcuts/layers; caption specifies "seconds per 1000 inputs" (p.1013). As of 2023; original measured cost, table visually confirmed. ^f2
- Mean peak RAM is 62.2 original versus 74.8 obfuscated, reported as "Mb per model" (Table 5, p.1013). Intermediate tensors are retained for the comparison. Preserve the source's unit notation rather than silently changing bits/bytes. Original measurement, table visually confirmed. ^f3
- Table 6 gives total package/library-plus-model growth 3.2–59.8 Mb across models; original library is 183 Mb and transformed model files shrink to "a few Kb" (p.1013). These use 30 shortcuts/layers, a different configuration from the timing comparison. Original measurement, table visually confirmed. ^f4
- The authors state their method "cannot defend against query-based attacks" (§5.4, p.1015). Their parsing/conversion tests also do not establish prevention of copying and executing the complete compatible runtime and model. As of paper; original scope limitation. ^f5

## Views

- Zhou and colleagues judge approximately 1% latency and 20% RAM overhead acceptable for their tested settings (§4.2). That assessment is relative to these vision models and parsing attacks, rather than a demonstrated confidentiality guarantee. ^v1

## Summary

ModelObfuscator conceals information that ordinary model tooling expects to find. It changes metadata and model structure and moves parameters into customized native-library code, while preserving the computation needed for authorized inference. The evaluation shows failure of selected conversion, parsing and feature-identification tools.

Its storage accounting matters for custody. The model file can become tiny while its runtime grows because the weights remain shipped in another form. Measurements show modest inference-time changes but increased RAM and installed-package footprint. The cited RAM and timing configurations differ from the storage experiment and should not be combined into one universal overhead.

The result is protection against specific forms of inspection, rather than prevention of copying the complete executable inference service. DynaMO subsequently demonstrates runtime recovery against static obfuscation; read [[DynaMO - Runtime-resistant mobile model obfuscation]] before relying on this paper's stronger language.

## Methods and limits

Ten task/vision models, no foundation LLM evaluation. Static parsing and white-box-analysis endpoints; not a deployment-wide study. Tables rendered and visually checked during this session.

## Versions and access

Preprint: https://arxiv.org/abs/2306.06112
The author PDF says "To copy otherwise, or republish, to post on servers or to redistribute to lists, requires prior specific permission and/or a fee." (PDF p.1). No full text made.
