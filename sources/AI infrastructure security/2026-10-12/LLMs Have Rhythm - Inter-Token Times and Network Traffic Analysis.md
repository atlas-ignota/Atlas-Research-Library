---
type: source
kind: paper
title: "LLMs Have Rhythm: Fingerprinting Large Language Models Using Inter-Token Times and Network Traffic Analysis"
author: ["Alhazbi, Saeif", "Hussain, Ahmed", "Oligeri, Gabriele", "Papadimitratos, Panos"]
issued: 2025
publisher: "IEEE Open Journal of the Communications Society"
link: "http://dx.doi.org/10.1109/OJCOMS.2025.3577016"
doi: "10.1109/ojcoms.2025.3577016"
arxiv: "2502.20589"
accessed: 2026-10-12
license: "https://creativecommons.org/licenses/by/4.0/legalcode"
tier: 1
areas: ["AI infrastructure security"]
topics: ["LLM fingerprinting, watermarking and lineage attribution"]
found-by: "codex-1"
written-by: "Codex (GPT-6; exact serving identifier not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: journal-article
oa-url: "https://doi.org/10.1109/ojcoms.2025.3577016"
oa-version: "publishedVersion"
bib-checked: 2026-10-13
---

# LLMs Have Rhythm: Fingerprinting Large Language Models Using Inter-Token Times and Network Traffic Analysis

**Provenance.** Journal work, volume 6, pp. 5050–5071; bibliographic fields from the [author institution's record](https://elmi.hbku.edu.qa/en/publications/llms-have-rhythm-fingerprinting-large-language-models-using-inter/). Read [arXiv v1](https://arxiv.org/html/2502.20589v1), first 2025-02-27; the preprint lists Ahmed Mohamed Hussain. Found in a targeted encrypted-network fingerprinting search.

**Who is behind it.** Hamad Bin Khalifa University and KTH Networked Systems Security Group researchers. The framing is detecting deceptive model services and privacy/security analysis. Original author-run measurements; an independently operated rogue-model detector was not demonstrated.

## Facts

- Original experiments cover 16 local small models and ten proprietary models; cross-condition weighted F1 is 85% on another day, 74% on another network and 71% over VPN (§VII; Figure 16). Quote: "weighted F1 score" (§VII). As of the 2025 work; original results, not lineage recall. ^f1
- The adversary model explicitly assumes a deceptive relay cannot obscure its fingerprint, for example "by randomizing response timing", because service quality and the deception would suffer (§IV). As of v1; original threat-model assumption, not an evasion-cost measurement. ^f2

## Views

- Alhazbi et al. argue autoregressive emission timings provide passive, real-time model identification even with encrypted payloads. They interpret cross-network/day experiments as evidence of tolerance to ordinary network noise; they do not quantify resistance to deliberate traffic shaping (§§IV, VI–VII). ^v1

## Summary

The paper trains a classifier on temporal patterns from autoregressive language-model generation. Local experiments inspect inter-token times on CPU and GPU; remote experiments extract timing and traffic features from encrypted streams. Proprietary-model data come from vendor web interfaces, so the measured signature can include the surrounding serving system.

The study supplies a real positive result for the network-detector idea. Encryption does not remove all information, and a known deployment can remain recognizable after ordinary network and temporal changes. Its measured cross-condition performance is nonetheless lower than ideal laboratory classification, particularly with VPN traffic.

The deceptive relay blocks direct model-identity questions, but is assumed unable to alter streaming timing without unacceptable service damage. The study therefore does not establish the cost of random delays, buffering, padding, batching or serving through a different inference stack. A rogue deployment may tolerate latency or have no paying user demanding token-by-token responsiveness.

Likewise, the result is not a fine-tuning or distillation experiment. A classifier recognizing different known models does not show whether the same model remains identifiable after substantial tuning, whether independently distilled students retain a parent signature, or whether altered hardware changes the inferred identity. Architecture, hardware and serving conditions all contribute to timing. Those are important inputs to a follow-up benchmark, not noise that can be assumed away.

## Key numbers

- 16 small models and ten proprietary models (§V/abstract; f1).
- Weighted F1 85% across days, 74% across networks, 71% over VPN (§VII; f1).

## Methods and limits

- Reference-trained classification of known services, not open-world lineage inference.
- Randomized timing is excluded by assumption rather than experimentally defeated.
- Different host hardware, inference engine, concurrency, quantization and buffering require joint evaluation.
- No survival test under fine-tuning, distillation or adversarial traffic shaping was found.
- The preprint and journal abstract agree on the transfer numbers; every detail of the final journal edition was not separately compared.
