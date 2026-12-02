---
type: "source"
kind: "paper"
title: "Distribution-Specific Curvature Control with Finite-Sample Guarantees for Open-Weight Safety"
author: ["Rosati, Domenic", "Dadsetan, Ali", "Huang, Hong", "Zeng, Xijie", "Chowdhry, Hassan", "Majumdar, Subhabrata", "Sajjad, Hassan", "Rudzicz, Frank"]
issued: 2026-07-24
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.22929"
doi: "10.48550/arXiv.2607.22929"
arxiv: "2607.22929"
accessed: "2026-10-15"
license: "CC BY-NC-SA 4.0"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Open-weight safeguards and misuse capability"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# Distribution-Specific Curvature Control with Finite-Sample Guarantees for Open-Weight Safety

**Provenance.** Imported from dot escher draft; codex-2 checked two primary-source fact blocks on 2026-10-15. Original draft provenance: Unread worker lead; latest v1 abstract and selected HTML sections read: §§2–6, Appendices D/H/I and theorem assumptions. Proofs not independently verified; AAAI 2027 submission, not acceptance.

**Who is behind it.** Dalhousie/Vector/IIM Bangalore researchers evaluating their own method; relevant optimization expertise, no independent replication here.

## Facts

- Held-out evaluation uses 127 examples per harmful setting , disjoint from attack-training and subspace-estimation data; main attacks use three seeds and eight epochs. Source text: "examples per harmful setting" (Appendix D, Attack and dataset statistics). source edition 2026-07-24; original documented statement; checked 2026-10-15. ^c2i-20261015-119-f1
- The authors report adapters do restore harmful fine-tuning . These change the analyzed parameterization . Source text: "do restore harmful fine-tuning" (§6, Discussion). source edition 2026-07-24; original documented statement; checked 2026-10-15. ^c2i-20261015-119-f2

## Views

Rosati and colleagues propose a selective optimization barrier, not capability removal (§3). Weight this as conditional theory plus bounded experiments. ^c2i-20261015-119-v1

## Summary

HarmAlign preserves initialization behavior while reshaping curvature. Finite-sample guarantees require bounded activations, eigengap and Hessian-residual assumptions (§4). The rate certificate concerns constant-step gradient descent and success before leaving a local region, with additional stability/complement-gradient assumptions (§4.4); adaptive-optimizer tests are empirical, not that theorem. Benign adaptation needs restricted learning rates (§6).

## Key numbers

- Held-out evaluation uses 127 examples per harmful setting , disjoint from attack-training and subspace-estimation data; main attacks use three seeds and eight epochs. (Appendix D, Attack and dataset statistics).

## Methods and limits

Importer sampled two primary-source quoted fact blocks; full independent replication was not performed.

Sampled verification of two quoted facts; remaining assessment is imported dot analysis.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. For f1 use the exact short quote 'examples per harmful setting' with 127 in paraphrase; extraction duplicates inline math.

Edition note: v1.

Bibliography helper did not complete successfully for this identifier; page/draft fields remain provisional. Retraction status was not independently established when the helper could not supply it.

## Versions and access

- https://arxiv.org/html/2607.22929v1

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): bibliography

The prescribed bibliography helper succeeded for "\"2607.22929\"". Frontmatter now uses that verified record and its retraction check. Previous author: ["Rosati, Domenic","Dadsetan, Ali","Huang, Hong","Zeng, Xijie","Chowdhry, Hassan","Majumdar, Subhabrata","Sajjad, Hassan","Rudzicz, Frank"]. Previous issued: "2026-07-24". Bibliographic first-publication dates and any journal/preprint records do not replace the read-edition dates in the original note; substantive claims were not revalidated in this metadata pass.
