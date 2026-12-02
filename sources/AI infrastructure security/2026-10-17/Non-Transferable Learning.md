---
type: source
kind: paper
title: "Non-Transferable Learning: A New Approach for Model Ownership Verification and Applicability Authorization"
author: ["Wang, Lixu","Xu, Shichao","Xu, Ruiqi","Wang, Xiao","Zhu, Qi"]
issued: "2021-06-13"
publisher: "arXiv"
link: "https://arxiv.org/abs/2106.06916"
arxiv: "2106.06916"
license: "CC0 1.0"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Non-Transferable Learning: A New Approach for Model Ownership Verification and Applicability Authorization

**Provenance.** Original ICLR2022 paper, read as arXiv v2 dated 27 February2022. Found from the assignment and followed to TransNTL and NTLBench. Bib verified the arXiv title, authors and initial posting date; the ICLR edition and preprint are one work. Reading covered method, applicability authorization, evaluation and removal-attack appendix.

**Who is behind it.** Northwestern researchers; acknowledgments list NSF/ONR and awards or support from Facebook, Google, PlatON and GM. The authors propose and evaluate their own IP-protection method. Domain generalization and copyright verification are the central settings; do not import a cryptographic-key guarantee.

## Facts

- NTL trains normal source-domain performance while suppressing target-domain generalization. The applicability scheme authorizes inputs carrying a patch, but "the unforgeability and uniqueness of the patch are not the main consideration of this work" (§3.3, p.7). As of the inspected v2; original design scope. ^f1
- The models are "VGG-11" for digit datasets, VGG13 for CIFAR10/STL10, and ResNet50/VGG19 for VisDA (§4, p.7). Experiments use ImageNet initialization and TITANRTX hardware; no LLM-scale test is reported. Original experiments. As of 2022-02-27; original source. ^f2
- In MNIST-M→MNIST, unauthorized-domain accuracy falls from 97.0% to 11.7% (exact source wording: "from 97.0% to 11.7%") (§4.1, p.7). This is a measured domain restriction, not destruction of all useful inference; source performance remains useful. Original result As of 2022-02-27. ^f3
- The original removal evaluation uses "200 epochs" and 30% of the original training data for several fine-tuning attacks (Appendix B.3, p.20). Other tests include overwriting the watermark on 1/15 of the training set and pruning70% of parameters. These chiefly assess ownership-watermark removal, a different endpoint from making a stolen model universally useless. As of 2022-02-27; original source. ^f4
- Applicability authorization is incomplete even before later attacks: Table 4, p.9 gives "42.7" percent for patched unauthorized MNIST inputs in the MNIST-M-authorized setting, versus 90.6% authorized accuracy and 19.2% mean on the other domains. Row/column alignment visually checked during this session. As of 2022-02-27; original source. ^f5

## Views

- Wang and colleagues propose non-transferability as both proactive usage restriction and a basis for ownership verification. Their reasoning is that ordinary models learn transferable representations, so deliberately maximizing cross-domain discrepancy can withhold generalization outside an authorized distribution (§§1–3). ^v1

## Summary

NTL modifies the training objective to retain useful source-domain classification while producing poor target-domain performance. For applicability authorization, a patch distinguishes authorized inputs. This is behavioral access control tied to a distribution marker, rather than encrypted weight storage or a hardware root.

The paper establishes the feasibility of suppressing selected target tasks at vision-model scale and tests several removal methods. However, its watermark-removal tests should not be treated as a full adaptive attack against applicability authorization: they have different success criteria, and the authors explicitly leave patch unforgeability outside the main contribution. Later white-box recovery is documented in [[Your Transferability Barrier is Fragile]] and independently compared across methods in [[Toward Robust Non-Transferable Learning]].

## Key numbers

- MNIST-M→MNIST target accuracy 97.0→11.7% (§4.1).
- Original fine-tuning removal tests:30% original data,200 epochs (Appendix B.3).
- One unauthorized patched-input endpoint remains42.7% (Table 4).

## Methods and limits

Original small vision benchmarks with known source/target distributions. No measured successful adaptive recovery cost in this work and no total attack GPU-hours. Its input patch and domain restriction are not a demonstration that weights copied without a secret cannot be adapted.

## Versions and access

ICLR2022 / arXiv2106.06916v2 are one work. Non-Transferable Learning - Full text reproduces the inspected openly licensed preprint.
