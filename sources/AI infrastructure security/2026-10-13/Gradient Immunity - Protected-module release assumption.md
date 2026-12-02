---
type: source
kind: paper
title: "Gradient Immunity: Null-Space Resistance to Malicious Fine-Tuning"
author: ["Huang, Yuxuan", "Zeng, Xingyu", "Zheng, Tianhang", "Lu, Chaochao"]
issued: 2026-08-05
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.05045"
arxiv: "2608.05045"
accessed: 2026-10-13
tier: 3
areas: ["AI infrastructure security"]
topics: ["Open-weight safeguards and misuse capability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Gradient Immunity: Null-Space Resistance to Malicious Fine-Tuning

**Provenance.** Safeguard literature search; reading agent read primary [v1 HTML](https://arxiv.org/html/2608.05045v1), threat model, experiments and appendices. Root checked §3.1 and Appendix G/Table 7. Bibliography helper verified the record.

**Who is behind it.** Shanghai AI Laboratory, Shanghai Jiao Tong University, Shenzhen University of Advanced Technology and Zhejiang University affiliations. Authors propose and evaluate their own mechanism; funding not checked. No independent hardening audit.

## Facts

- The threat model excludes attacks "deleting, bypassing, replacing, or independently retraining the protected component" (§3.1). As of August 2026; original assumption. This is partially protected release, not arbitrary control over every component. ^f1
- On Qwen3-14B/BeaverTails-H, benign distribution-shifted training at learning rate 3×10⁻⁴ ends with harmful blocking "0.00", versus 1.00 in the reference (Appendix G, Table 7). Same date; original experiment. This measures backward-gate separation, not an achieved harmful-task success rate. ^f2

## Views

- Huang and colleagues propose a gradient-blocking gate while allowing exposed weights to be fine-tuned. Encryption, freezing, fusion or entanglement would preserve its protected module; fusion is preliminary. Main testing concerns low-budget adaptation and nearby harmful data (§§3,5; Appendix E). Confidence is conditional. ^v1
