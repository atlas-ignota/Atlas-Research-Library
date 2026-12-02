---
type: "source"
kind: "report"
title: "Securing On-device Transformer with Hardware Binding and Reversible Obfuscation"
author: ["Hua, Peichun","Zhang, Hanxiu","Li, Tuo","Zheng, Yue"]
issued: "2025"
publisher: "ACSAC2025 conference-hosted author presentation"
link: "https://www.acsac.org/2025/files/web/acsac2025-128-hua.pdf"
doi: "10.1109/acsac67867.2025.00079"
edition: "ACSAC2025 conference-hosted author presentation; related proceedings paper DOI verified"
accessed: "2026-10-20"
tier: 2
areas: ["AI infrastructure security"]
topics: ["On-device model recovery, reuse and protection"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Securing On-device Transformer with Hardware Binding and Reversible Obfuscation

**Provenance.** Imported from dot escher's Securing On-device Transformer with Hardware Binding and Reversible Obfuscation.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Selected extracted slide text, not diagram visual verification. The helper verifies the associated proceedings paper DOI, with the same title/byline and December 8, 2025 publication date. The item read here is the conference-hosted presentation, so its displayed year and source metadata are retained with bib: page; the related paper was not read. Import qualifications: Use kind report (presentation is outside requested kind enum), identify presentation edition explicitly. Keep one work identity with associated paper DOI10.1109/ACSAC67867.2025.00079; root should bib paper and distinguish its metadata from slides.

**Who is behind it.** CUHK-Shenzhen researchers and a Shandong Yunhai Guochuang industry collaborator present their own model-protection design. No independent assessment; funding not checked.

## Facts

- The threat model expressly excludes access to runtime plaintext weights and physical hardware tampering/key extraction. Exact excerpt: "Access runtime plaintext weights in memory." (Threat Model slide, Attacker Cannot bullet). As of ACSAC2025 presentation; Original authors' assumptions. ^f1
- An appendix slide labels a post-work known weakness:linear transformations preserve relative directions, aiding FFN reverse engineering. Exact excerpt: "linear transformation preserves the relative directions of the weight vectors" (Appendix Details on Encryption, Known problem slide). As of ACSAC2025 presentation; Authors' own qualification, citing Game of Arrows; cited original not read. ^f2

## Views

- Hua et al.: Hardware binding, reversible obfuscation and per-layer decryption can protect device-deployed model IP under a restricted attacker model. Reasoning: UsesPUFroot-of-trust and weight transformations; authors disclose a weakness and possible alternative transformations. Confidence/limits: Author presentation; no independent security audit. ^v1

## Summary

The presentation proposes binding device-deployed transformer weights to physical hardware while using reversible transformations and a per-layer pipeline. Its attacker may inspect encrypted files and know the architecture, but cannot read runtime plaintext weights or extract hardware keys. Appendix slides disclose a structural weakness in the FFN linear transform discovered after the work and list alternatives. LLMs remain a future application. The slides are valuable for their explicit threat boundary and self-qualification, but neither validate a repaired design nor establish frontier-model custody.

## Methods and limits

Cover/byline, threat model, overview, future-work and known-problem appendix text checked. CUHK-Shenzhen plus industry collaborator; own work. No slide images, paper or artifacts inspected.

## Other versions and related editions

- https://doi.org/10.1109/ACSAC67867.2025.00079
