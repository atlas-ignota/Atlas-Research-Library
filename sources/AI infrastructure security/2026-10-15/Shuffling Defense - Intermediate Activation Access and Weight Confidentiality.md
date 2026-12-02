---
type: "source"
kind: "paper"
title: "On the (In-)Security of the Shuffling Defense in the Transformer Secure Inference"
author: ["Li, Zhengyi","Wang, Yakai","Yang, Kang","Yu, Yu","Gui, Jiaping","Feng, Yu","Liu, Ning","Guo, Minyi","Leng, Jingwen"]
issued: 2026
publisher: "Proceedings of the 64th Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)"
link: "http://dx.doi.org/10.18653/v1/2026.acl-long.1341"
doi: "10.18653/v1/2026.acl-long.1341"
accessed: "2026-10-15"
license: "unknown"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
container-title: "Proceedings of the 64th Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)"
page: "29084–29098"
edition: "Final proceedings; related preprint arXiv:2605.04901v1"
csl-type: "proceedings-article"
oa-url: "https://aclanthology.org/2026.acl-long.1341.pdf"
oa-version: "publishedVersion"
reviewed-url: "https://aclanthology.org/2026.acl-long.1341.pdf"
---

# On the (In-)Security of the Shuffling Defense in the Transformer Secure Inference

## Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Final proceedings and Appendices A–E read; code uninspected. Author order follows the PDF, differing from the landing-page registry.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. The PDF byline order is retained where the registry orders Leng differently; this is the same work. Source routes: [original](<https://aclanthology.org/2026.acl-long.1341.pdf>). Bibliographic helper date: 2026; the supplied draft used 2026-07. Reviewed edition: Final proceedings; related preprint arXiv:2605.04901v1.

## Who is behind it
Academic and cryptology researchers with Chinese public-research funding; authors evaluate their own method.

## Facts
- The client receives a "shuffled activation vector" from every linear layer, with known architecture and protocol-compliant access, unlike ordinary output-only APIs (§§2–3, pp.29085–29087). As of 2026-10-15 reading; original source account. ^c2i1209-48-f1
- Two models were evaluated at 14/16/18-bit precision. Table 2's "Perplexity on the Wikitext dataset" is 31.81 → 44.46 → 32.43 for Pythia-70m and 21.11 → 47.92 → 21.15 for GPT-2: original → recovered → finetuned (§§5.1, 5.5, pp.29090–29092). As of 2026-10-15 reading; original source account. ^c2i1209-48-f2
- With privately computed attention multiplications, only combined value/output weights were experimentally recovered; query/key recovery "remains a challenge" (Appendix D, p.29097). As of 2026-10-15 reading; original source account. ^c2i1209-48-f3

## Methods and limits
Recovered weights are approximate and permuted. Small models, unspecified repeat counts and incomplete finetuning details limit generalization; proposed defenses were not evaluated.

## Views
Authors regard finetuned copies as substitutes. Similar single-corpus perplexity does not establish general behavioral equivalence. ^c2i1209-48-v1

## Summary

The attack targets a secure-inference design that exposes shuffled intermediate activations to the client. Aligning nearby activations lets the authors approximately recover weights despite unknown permutations. Small-model results show degraded stolen-model perplexity and substantial recovery after finetuning, while a stronger private-attention variant leaves query/key recovery unresolved. The findings challenge this specific intermediate-information confidentiality boundary; they do not establish extraction from ordinary output-only APIs or broad behavioral equivalence of the recovered models.

## Key numbers

- Pythia-70m perplexity 31.81 → 44.46 → 32.43; GPT-2 21.11 → 47.92 → 21.15 (Table 2: original → recovered → finetuned).

## Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at §3, Threat Model, p. 29087 and Table 2, §5.5, p. 29092. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.

