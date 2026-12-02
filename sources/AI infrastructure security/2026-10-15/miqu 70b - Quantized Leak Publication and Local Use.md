---
type: source
kind: webpage
title: "miqu 70b — original model card, publication history and local-use reports"
author: ["miqudev"]
issued: 2024-01-26
publisher: "Hugging Face"
link: "https://huggingface.co/miqudev/miqu-1-70b"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Deployment and adaptation after model-weight leaks"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# miqu 70b: already quantized at public exposure

**Provenance.** Read original publisher's [commit API](https://huggingface.co/api/models/miqudev/miqu-1-70b/commits/main), January 27 README at `fba85a694b8e09920a638a062280d5ab143d3ad4`, and dated community reports. Attribution was checked against Arthur Mensch's January 31 [post](https://x.com/arthurmensch/status/1752737462663684344), read via X's own syndication JSON because the direct page failed, and his [attribution PR](https://huggingface.co/miqudev/miqu-1-70b/discussions/10). The syndication endpoint truncates the long post; unseen continuation is not used.

**Who is behind it.** Pseudonymous publisher with initially undisclosed provenance. Mensch is Mistral's cofounder and has direct institutional knowledge but also a reputational interest. User reports are unverified firsthand testimony. The record supports a leaked older Mistral model, not a verified identity match to the production Mistral Medium service.

## Facts

- First weight-file upload is "Upload miqu-1-70b.q2_K.gguf" at 2024-01-26T12:36:06Z; Q4 follows January 28 14:49:35Z and Q5 January 28 22:37:51Z (original repository commit API). The initial empty repository commit at 10:50:51Z is **not** weight availability. ^f1
- The January 27 README supplies "Prompt format: Mistral" and warns "DO NOT CHANGE ROPE SETTINGS" (Prompt format/Settings). It names llama.cpp's default beginning-of-sequence handling. Original publisher guidance before wider publicity: supported format, prompt template and positional settings came with the artifact. ^f2
- Mensch says a customer employee "leaked a quantised (and watermarked) version of an old model" (January 31 post, timestamp 16:55:50Z). Original developer attribution, not an independent forensic report. The available text also says the model was retrained from Llama 2. ^f3
- In [discussion #15](https://huggingface.co/miqudev/miqu-1-70b/discussions/15), victorx98 reports use "on my 3090 machine" at 2024-02-01T18:56:19Z, identifying llama.cpp in a February 2 follow-up. Original user account; it does not specify RAM, CPU offload, quantization variant or tokens/second. ^f4
- HDiffusion says the model outperforms Mistral 7B "from my testing" ([discussion #5](https://huggingface.co/miqudev/miqu-1-70b/discussions/5), API timestamp 2024-01-29T20:50:50Z). Original user testimony about 80.25 hours after Q2 publication, without a test set, outputs, hardware or speed. This is earlier but weaker execution evidence than the January 30 converter's printed output. ^f5

## Views

- The original card's settings recommendations are publisher guidance for successful use. They are not a formal capability, safety or throughput evaluation. ^v1

## Summary

This case supplies no observed outsider quantization delay because the first public file was already a low-bit GGUF. Later Q4 and Q5 uploads establish additional published variants roughly 50 and 58 hours after Q2, but the publisher's private preparation and acquisition times are unknown. Counting from the first press coverage or January 31 confirmation would erase several days of prior public availability.

The ecosystem was unusually prepared. The model inherited Llama 2 architecture; compatible llama.cpp inference existed; and a README provided prompting and positional-encoding guidance. Users needed a sufficient copy of the GGUF, a compatible runtime, enough storage and working memory, and correct inference settings. A 3090-machine report by February 1 shows a consumer-hardware route, while leaving the offload and performance details unresolved. It does not show a 70B checkpoint fitting entirely into the GPU's memory.

[[miqu PyTorch Conversion - 152334H January 2024]] contains stronger independently generated-text evidence on January 30 and identifies a real tensor-layout correction. [[Noromaid Model Series - MiquMaid Adaptation and Refusal Claims]] establishes a subsequent fine-tuning publication clock. None of these records is a measured end-to-end theft-to-operation experiment, and no completed-harm endpoint was found.

## Key numbers

- Q2 January 26 12:36:06 UTC; Q4 January 28 14:49:35; Q5 January 28 22:37:51: 50.22 and 58.03 hours after Q2.
- 3090-machine report February 1 18:56:19: 150.34 hours after Q2 publication, not elapsed installation time.

## Methods and limits

Original hub timestamps, historical README and affected-developer attribution. Hub upload is not proof someone ran the model at that instant. The artifact is an older customer-access model, already quantized and based on a public architecture; extrapolation to an unknown closed frontier model is especially weak. No numerical safety or throughput measurement.
