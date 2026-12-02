---
type: source
kind: paper
title: "Persistent Pre-Training Poisoning of LLMs"
author: ["Zhang, Yiming", "Rando, Javier", "Evtimov, Ivan", "Chi, Jianfeng", "Smith, Eric Michael", "Carlini, Nicholas", "Tramèr, Florian", "Ippolito, Daphne"]
issued: 2024-10-17
publisher: "arXiv"
link: "http://arxiv.org/abs/2410.13722"
doi: "10.48550/arXiv.2410.13722"
arxiv: "2410.13722"
accessed: 2026-10-12
license: "http://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Backdoors, data poisoning and secret loyalties"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
bib-checked: 2026-10-13
csl-type: preprint
---

# Persistent Pre-Training Poisoning of LLMs

**Provenance.** Primary experiments, found through Souly. Read the ICLR 2025 final PDF with a parallel reader, especially §§2–4 and the changed jailbreak interpretation. Edition: https://proceedings.iclr.cc/paper_files/paper/2025/file/4dade38eae8c007f3a564b8ea820664a-Paper-Conference.pdf . Preprint and conference version are one work; full text wanted.

**Who is behind it.** CMU, ETH Zurich, Meta and Google DeepMind researchers. Acknowledgments name the OpenAI Superalignment Fellowship, Cisco and an ETH AI Center fellowship (p.10). This is a lab/university controlled experiment.

## Facts

- Training uses "100 billion tokens" of Dolma (§3.1, p.3); models range from 604M to 7B parameters. As of the ICLR 2025 edition; original experiments. ^f1
- Denial-of-service poisoning survives post-training at a "poisoning rate of only 0.001%" (§4.3, p.9). Original; this is a fraction of pretraining tokens. ^f2
- The 0.1% jailbreak attempt is unreliable "even before any safety training" (§4.1.3, p.8). Original; final-version diagnosis replaces the earlier preprint's removal-by-alignment interpretation. ^f3

## Views

- Zhang and colleagues judge pretraining poisoning a persistent threat, while noting that coherent jailbreak behavior may require a higher rate (§4.1.3). This is a mechanism assessment, not a frontier-scale success forecast. ^v1

## Summary

The study separates installation before alignment from persistence through subsequent alignment. It assumes an attacker can admit arbitrary text into the pretraining set; the attacker does not need model architecture, tokenizer details, control of example ordering or post-training access. It does not demonstrate how an outsider gets past collection and filtering.

Four behaviors were attempted: trigger-activated gibberish, extraction of prior prompt context, biased comparisons between named entities, and harmful-instruction compliance. At a 0.1% token budget, three behaviors measurably persisted through supervised fine-tuning and direct preference optimization. The jailbreak result was unsuccessful in a more fundamental sense: the final conference edition says coherent harmful responses were not reliably installed before alignment. It therefore supplies no evidence that safety training removed an already functioning jailbreak.

The experiment uses the same 100B-token corpus size across models, rather than scaling training tokens with model size. Its lowest demonstrated denial-of-service fraction corresponds to one million poison-token exposures. This is much larger than a few hundred distinct short documents, and cannot be compared with Souly's absolute-count result without tracking tokenization, repetition, objective and training regime.

The useful conclusion is that some pretraining modifications survive a plausible alignment sequence. The cost of sophisticated secret loyalty, public-web admission and persistence in a modern frontier pipeline remain separate unanswered questions.

## Key numbers

- 0.1% × 100B = 100M poisoned token exposures; 0.001% × 100B = 1M (arithmetic from §§3.1,4.3; Facts f1–f2).
- 604M–7B parameters; 100B tokens is roughly 5% of the full OLMo corpus (§3.1).

## Methods and limits

Controlled admission bypasses real curation. Shorter pretraining and SFT/DPO do not reproduce a frontier pipeline. Its citation-based Wikipedia argument converts a document fraction into a token fraction without validating that conversion; see [[Poisoning Web-Scale Training Datasets is Practical]].

## Bibliography page fallback — 2026-10-13

The supplied bib helper returned HTTP 429 from the arXiv API. Title, author list, submission date, identifier and licence were taken from the original arXiv page's citation metadata and licence link. No withdrawal notice was found there, but no formal retraction check completed; retracted remains unknown. The bibliography is page-sourced, not helper-verified. This pass checked metadata and did not reread the paper's scientific claims.
