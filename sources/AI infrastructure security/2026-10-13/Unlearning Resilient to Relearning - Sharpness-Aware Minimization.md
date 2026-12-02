---
type: source
kind: paper
title: "Towards LLM Unlearning Resilient to Relearning Attacks: A Sharpness-Aware Minimization Perspective and Beyond"
author: ["Fan, Chongyu", "Jia, Jinghan", "Zhang, Yihua", "Ramakrishna, Anil", "Hong, Mingyi", "Liu, Sijia"]
issued: 2025-02-07
publisher: "arXiv"
link: "http://arxiv.org/abs/2502.05374"
arxiv: "2502.05374"
accessed: 2026-10-13
license: "http://creativecommons.org/licenses/by/4.0/"
tier: 2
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

# Towards LLM Unlearning Resilient to Relearning Attacks

**Provenance.** Original defense and attack-budget comparison, ICML 2025 work. Read arXiv v4 dated 2025-05-27, sections 3-4/Tables 1-2 directly and with a reading subagent. Helper returned HTTP 503; page metadata pending verification. Model-facing examples omitted.

**Who is behind it.** Michigan State, Amazon, Minnesota and IBM Research authors. They develop and evaluate their own smoothness-based unlearning defense. Funding statement not established in sections read.

## Facts

- Zephyr-7B NPO WMDP-Bio accuracy rises 26% to 63% after 60 examples/one epoch; NPO+SAM rises 26% to 55% (Table 2, "NPO+SAM"). Converted from UE, defined as one minus WMDP accuracy in the Table 1 caption. Original, May 2025 version. ^f1
- On Llama-3-8B, NPO+SAM post-attack accuracy is 30%, versus 59% for NPO; retained MMLU is 51% versus 50% (Table 1, "60 samples, 1 epoch"). Original, same version. ^f2

## Views

- Fan et al. argue that smoothing the unlearning objective improves resistance to subsequent learning at modest additional defender cost (sections 3-4). Their claim is comparative under tested attacks, not arbitrary-modification security. ^v1

## Summary

The paper connects relearning vulnerability with sharpness around the unlearned model's parameters. It proposes smoothness-based modifications, including sharpness-aware minimization, and measures recovery under different amounts of subsequent training. Its results show both an improvement over ordinary unlearning and substantial dependence on the model and setup.

The comparison demonstrates why a single headline sample count is insufficient. Sixty examples can recover much of one model's suppressed accuracy while leaving another modified model close to chance. Changes in data, number of exposures, attack optimization and the evaluation task can all affect that conclusion. A useful cost claim must identify the checkpoint and method being attacked.

The table's inverse accuracy metric also requires care. Reporting unlearning effectiveness directly as recovered knowledge would reverse the conclusion. The numbers above explicitly convert it to ordinary question accuracy. Neither representation is an estimate of successful misuse by a person.

This is evidence for incremental progress within a bounded threat model. It should be assessed with independent attacks, retained domain competence, external-information use and longer training. The later continued-training reevaluation uses an adapted NPO+SAM refusal objective; that is informative about the adapted defense but cannot silently replace these knowledge-unlearning results. EQ-2 remains a question about the strongest practical bypass and its time or resource cost.

## Key numbers

- Zephyr: 60 examples/one epoch, NPO 63%, NPO+SAM 55% recovered accuracy (Table 2).
- Llama-3-8B same nominal budget: NPO 59%, NPO+SAM 30% (Table 1).

## Methods and limits

7-8B, WMDP and bounded relearning; inverse-accuracy values converted as 100% minus UE. No frontier-scale assurance. Training runtimes in Table 1 are defender costs, not attack costs.

## Bibliography check - fulltext lane, 2026-10-13

The supplied bib helper returned HTTP 429 from export.arxiv.org. Title, complete author list, initial submission date, identifier and license were checked against the primary arXiv page citation metadata and rights link in this session. Bibliography is page-sourced; the helper did not complete its retraction check, so retraction status remains unknown. Earlier references to pending metadata describe the prior reading pass.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2502.05374) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## Bibliography verification — 2026-10-14

The supplied bibliography helper returned verified title, author list, initial submission date and identifier for arXiv:2502.05374, with `retracted: false`. This supersedes the earlier helper-failure status. The helper returned no journal DOI for this lookup; its false value does not establish a separate journal-retraction search. Scientific claims were not reread in this metadata pass.
