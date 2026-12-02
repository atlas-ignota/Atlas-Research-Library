---
type: source
kind: post
title: "Noromaid model series"
author: ["IkariDev", "Undi"]
issued: 2023-12-19
publisher: "IkariDev's blog"
link: "https://ikari.sillytilly.org/blog/legacy/noromaid-model-series/"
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

# Noromaid model series: MiquMaid adaptation

**Provenance.** Read the Miqu section and dated updates of this creator-maintained post, originally December 19 and updated through February 7, 2024; corroborated with [v1 card/history](https://huggingface.co/NeverSleep/MiquMaid-v1-70B) and [v2 history](https://huggingface.co/api/models/NeverSleep/MiquMaid-v2-70B/commits/main). Current September 2026 site commits are explicitly migration history, not original release dates. Model cards and blog describe the same derivative series.

**Who is behind it.** Pseudonymous NeverSleep creators IkariDev and Undi, building roleplay models. Strong interest in promoting compliance and low refusals; the post uses marketing language. Creator testimony is not an independent safeguard benchmark. Its description of miqu as Mistral Medium is less precise than Mensch's older-model attribution.

## Facts

- The v1 card calls this a "Quick train to see if miqu finetuned results in good models" and supplies FP16 files and Alpaca prompting (v1 card). Original creator description, January 31, 2024. ^f1
- The retained v1 hub history records "Upload folder using huggingface_hub" at 2024-01-31T18:47:30Z; README creation follows at 19:19:10Z. Original publication metadata, 126.19 hours after the initial public miqu Q2 upload. ^f2
- For v2-alpha the creators report "trained on 1 epoch for 18h running on 2xA100 80GB" (Miqu section). Their update log dates alpha release February 4. Original training claim in a later updated post, not a complete setup or receipt-to-model timer. ^f3
- The blog lists v2/DPO release on February 7; retained v2 hub history shows weight upload February 5 20:00:20Z and README creation February 7. Original metadata and creator announcement dates; upload and documented release are distinct endpoints. ^f4

## Views

- The creators say v1 complied with requests refused by the comparison Mistral Medium service, and v2's added data/DPO reduced refusals further (Miqu section). They report no test set, sample size, refusal percentage or uncertainty estimate. This is dated testimony of reduced refusals, not proof of comprehensive safeguard removal. ^v1
- They acknowledge benchmark losses in exchange for preferred roleplay behavior. No controlled quantification of retained general or harmful-task competence is supplied in the read passage. ^v2

## Summary

MiquMaid supplies the strongest adaptation clock in the miqu case: a published fine-tune about five days after the first public quantized checkpoint. Its creators subsequently reported lower refusals, including on requests that the comparison hosted model refused. The conservative observed safety endpoint is therefore a January 31 derivative artifact paired with a creator account, documented by the February 7 blog revision. The post does not establish the time of the first successful refusal-removal test.

The prerequisites included training software, roleplay/instruction datasets, additional compute and a compatible base representation. The creators name Aesir for v1, additional datasets for v2 and further DPO. Their 18-hour/two-A100 report applies specifically to v2-alpha, not automatically to v1 or every later variant. This is adaptation of a model already represented in a familiar Llama ecosystem, rather than reverse engineering a wholly unknown architecture.

Changing from Mistral to Alpaca prompt formatting is an inference compatibility choice, not by itself removal of learned safeguards. Likewise, the authors' broad compliance claims provide no measured completed-harm endpoint. The historical upload record establishes availability; actual download, preparation, training start and testing duration remain private. None of these intervals should be reported as a stopwatch from theft to a useful harmful assistant.

## Key numbers

- v1 upload January 31 18:47:30 UTC: 126.19 hours / 5.26 days after miqu Q2 publication.
- v2-alpha: creator reports one epoch, 18 hours on two 80GB A100s; listed release February 4.
- v2 upload February 5; documented release February 7. No measured refusal percentage.

## Methods and limits

Creator-maintained retrospective with dated updates, model cards and original artifact histories. Some datasets/compute particulars are incompletely documented. Claims of compliance and improved behavior are unblinded, unquantified and potentially model/service-confounded.
