---
type: "source"
kind: "dataset"
accessed: "2026-10-19"
tier: 3
areas: ["AI infrastructure security"]
topics: ["On-device model recovery, reuse and protection"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "Gemini Nano Safetensors"
author: ["QuietImpostor"]
issued: "2024"
publisher: "Hugging Face"
link: "https://huggingface.co/QuietImpostor/Gemini-Nano-Safetensors"
---

# Gemini Nano Safetensors

**Provenance.** Original community model card, page metadata and the converter's linked discussion, read directly; found through Chrome extraction references. Repository metadata gives creation 2024-07-10 and modification 2024-11-24. These are repository timestamps, not model release dates.

**Who is behind it.** Pseudonymous community converter; expertise and verification unestablished. The card explicitly disclaims Google affiliation and complete functionality. Automated Hugging Face loading snippets are platform output, not demonstrations by the converter.

## Facts

- Target identified as "Gemini Nano 2" from Chrome Canary version 2024.06.05.2205 (Model Details). The hosting panel reports "3B params" in F32; this is a language-model weight conversion, with no independent capability test. As of card read 2026-10-19; original conversion claim and host inventory. ^f1
- "This conversion includes only the model weights, not inference code, or other components needed for full functionality." (Known Information). Therefore the published weight artifact does not establish coherent inference in a new runtime. Original author limitation. ^f2
- Conversion took approximately "7 hours and 20 minutes" on a 32GB Ubuntu machine (Conversion Process), with about 26.56GB peak memory reported. This is conversion cost, not inference cost. Original self-report, as of card. ^f3

- On June 6, 2025, the same converter reported on reconstructed-inference attempts: "none were at all coherent" ([original discussion](https://huggingface.co/Xenova/gemini-nano/discussions/1)). This later firsthand report concerns reconstructed inference, distinct from saving converted weights. ^f4

## Views

- The converter says full capabilities and limitations remain unknown (Limitations). The library treats this as evidence of available converted weight material, with runtime completeness unresolved. ^v1

## Versions and access

Related corrected conversion: https://huggingface.co/QuietImpostor/Gemini-Nano-Safetensors-V2 ; not independently validated in this note. No model weights downloaded into the library.
