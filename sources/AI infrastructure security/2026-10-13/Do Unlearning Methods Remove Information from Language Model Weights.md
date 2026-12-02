---
type: source
kind: paper
title: "Do Unlearning Methods Remove Information from Language Model Weights?"
author: ["Deeb, Aghyad", "Roger, Fabien"]
issued: 2024-10-11
publisher: "arXiv"
link: "http://arxiv.org/abs/2410.08827"
arxiv: "2410.08827"
accessed: 2026-10-13
license: "http://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Open-weight safeguards and misuse capability","Unlearning robustness and capability recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
bibliography-page-checked: 2026-10-13
bib-helper-attempted: 2026-10-14
csl-type: preprint
---

# Do Unlearning Methods Remove Information from Language Model Weights?

**Provenance.** Original adversarial unlearning evaluation. Read v3, dated 2025-02-07, setup/results, limitations and Appendix A, directly and with a reading subagent. Helper returned HTTP 429; page bibliography pending verification. Full text wanted.

**Who is behind it.** Deeb: MATS/Harvard; Roger: Anthropic, work done at Redwood Research. MATS support acknowledged. Independent evaluation of existing methods, with a proposed evaluation method of their own.

## Facts

- Across tested pretrained-information removal methods, "recovery rates for pretrained information were greater than 88%" (section 5.1). This is attacked-unlearned accuracy divided by attacked-original accuracy, not an absolute accuracy or human-uplift percentage. Original, February 2025 version. ^f1
- Main model is Llama-3-8B; attack uses 80% of independent facts and tests the remaining 20%, with six epochs and two splits (section 4.3, Appendix A). WMDP-Deduped has 785 questions (Appendix I, "785"). Original, same version. ^f2

## Views

- Deeb and Roger argue that ordinary output tests can confuse hidden knowledge with deleted knowledge, and that fine-tuning-added facts can overstate robustness compared with pretrained facts (sections 5, 7). They do not regard attack failure as proof of deletion. ^v1

## Summary

The evaluation attempts to recover facts that are not supplied during the recovery run. This helps distinguish access to latent knowledge from simply teaching the answer again. It finds substantial recovery after several unlearning approaches, including representation misdirection, on pretrained information.

This is a stronger diagnostic than testing whether the model still answers the exact removed question. A low score before attack establishes suppressed behavior. Recovery on withheld, sufficiently independent facts supplies evidence that suppression left useful information accessible through adaptation. The distinction matters when considering a stolen copy: the attacker can perform additional learning rather than accept the model's initial behavior.

This test should still be interpreted as a diagnostic, not a complete safety criterion. Imperfect independence can allow genuine inference or transfer, while a failed search can miss another route to recovery. Domain expertise, tool use and external data further widen the practical attack surface. The study's data budget is also materially larger than the few-example attacks in other papers; a recovery percentage should always travel with its corresponding budget. For EQ-2, it supports retaining an adversarial recovery test alongside output evaluation and utility checks. It does not establish the cost of recovering a full hazardous domain, a universal failure of future unlearning methods, or a demonstrated barrier at frontier scale.

## Key numbers

- Greater than 88% relative recovery (section 5.1).
- 80/20 fact split, six epochs, two splits (Appendix A).

## Methods and limits

Independent-fact construction is approximate and filters many benchmark questions. Mainly 8B, plus a supplied Zephyr-7B RMU checkpoint. Pretrained and fine-tuning-added knowledge differ; neither benchmark recovery nor deletion is equivalent to realized harm.

## Bibliography check - fulltext lane, 2026-10-13

The supplied bib helper returned HTTP 429 from export.arxiv.org. Title, complete author list, initial submission date, identifier and license were checked against the primary arXiv page citation metadata and rights link in this session. Bibliography is page-sourced; the helper did not complete its retraction check, so retraction status remains unknown. Earlier references to pending metadata describe the prior reading pass.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2410.08827) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## Bibliography verification — 2026-10-14

The supplied bibliography helper returned verified title, author list, initial submission date and identifier for arXiv:2410.08827, with `retracted: false`. This supersedes the earlier helper-failure status. The helper returned no journal DOI for this lookup; its false value does not establish a separate journal-retraction search. Scientific claims were not reread in this metadata pass.
