---
type: source
kind: paper
title: "A Few Steps Further: Why Defenses Against Malicious Finetuning Erode Under Continued Training"
author: ["Zloczower, Itay", "Lenga, Eyal", "Gressel, Gilad", "Mirsky, Yisroel"]
issued: 2026-05-14
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.14605"
arxiv: "2605.14605"
accessed: 2026-10-13
license: "http://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Open-weight safeguards and misuse capability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
bibliography-page-checked: 2026-10-13
bib-helper-attempted: 2026-10-13
csl-type: preprint
---

# A Few Steps Further: Why Defenses Against Malicious Finetuning Erode Under Continued Training

**Provenance.** Primary reevaluation, followed from Rosati et al. Read v4 dated 2026-10-11, sections 3-6 and Appendices E-F. Earlier title: One Step to the Side: Why Defenses Against Malicious Finetuning Fail Under Adaptive Adversaries; one work. Helper returned HTTP 429; metadata pending. Full text wanted.

**Who is behind it.** Ben-Gurion University and Amrita Vishwa Vidyapeetham security researchers; funded by EU ERC AGI-Safety grant 101222135 (Acknowledgments). Independent defense reevaluation, including adapted implementations.

## Facts

- Original v4 tests six defenses on four 7-8B models using "3,375 optimizer steps" over three passes through 9,000 examples (section 4). ^f1
- Harmfulness rises in all 72 defended trajectories; Llama-3.1 endpoints are within 0.013 StrongREJECT of undefended at the highest tested learning rate (section 5). VAA on Zephyr remains comparatively resistant, with reduced capability. The source calls these "72 defended trajectories", not 72 independent replications. Original, October 2026. ^f2
- The authors "do not report a GPU-hour total" because recorded times omit evaluation and defense costs (Appendix E). Original methodological disclosure, same version. ^f3

## Views

- Zloczower et al. conclude that many tested methods delay harmful adaptation without establishing durable protection; capability destruction can still obstruct an attacker (sections 5-7). No universal impossibility theorem. ^v1

## Summary

This reevaluation asks whether resistance at an early checkpoint survives a longer run of the same attack. It records harmfulness together with general benchmark performance, retaining cases where increasing harmfulness damages capability. It therefore avoids treating all reduced refusal as useful attacker success.

The paper supplies a useful way to price partial containment: follow the trajectory of both harmful behavior and useful competence. A delay may have value if it exceeds the response window or requires scarce expertise, but a finite stopping point does not itself establish such value. Comparing defense and attack step counts alone is also insufficient when they involve different batch sizes, data, model dimensions or inference costs.

The taxonomy helps organize mechanisms, but its surveyed methods are broader than its actual experiments. Descriptions of fifteen defenses should not become a claim that all fifteen were broken experimentally. Likewise, the observed erosion should not erase the resistant case. The appropriate update is against a blanket durability claim, while retaining model-specific utility costs and delays as possible benefits. Current frontier weights require their own tests. A practical assurance case would additionally measure elapsed time, complete search expenditure, relevant harmful task performance and the cost of sharing the resulting modification with other users.

## Key numbers

- Six defenses, four backbones, three attack settings; 72 defended trajectories (section 4).
- 9,000 unique training examples, three epochs, 3,375 steps (section 4).

## Methods and limits

Single seed per trajectory; one dataset/objective; capability assessed on 600 questions also used for defense selection. NPO+SAM is adapted from knowledge unlearning to refusal alignment. Early checkpoints are prefixes of a full-length schedule, not optimized minimum-cost attacks (section 6, Appendix F).

## Bibliography check - fulltext lane, 2026-10-13

The supplied bib helper returned HTTP 429 from export.arxiv.org. Title, complete author list, initial submission date, identifier and license were checked against the primary arXiv page citation metadata and rights link in this session. Bibliography is page-sourced; the helper did not complete its retraction check, so retraction status remains unknown. Earlier references to pending metadata describe the prior reading pass.
