---
type: source
kind: paper
title: "Game of Arrows: On the (In-)Security of Weight Obfuscation for On-Device TEE-Shielded LLM Partition Algorithms"
author: ["Wang, Pengli","Dong, Bingyou","Cai, Yifeng","Zhang, Zheng","Liu, Junlin","Xue, Huanran","Wu, Ye","Zhang, Yao","Zhang, Ziqi"]
issued: "2025-08"
publisher: "USENIX Association"
link: "https://www.usenix.org/conference/usenixsecurity25/presentation/wang-pengli"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Game of Arrows: On the (In-)Security of Weight Obfuscation for On-Device TEE-Shielded LLM Partition Algorithms

**Provenance.** USENIX Security2025 primary paper, pp.279–298, plus its official artifact appendix, pp.31–33. Found by tracing obfuscated-weight attacks. Venue bibliography, threat model, attack, results and cost appendix read. No DOI located. The appendix belongs to the same work.

**Who is behind it.** Peking University/UIUC researchers and ByteDance staff develop ARROWMATCH and a replacement defense ARROWCLOAK. The attack and its proposed remedy are assessed by the same team; no independent replication here.

## Facts

- The attacker has exposed obfuscated weights, model architecture, a public parent checkpoint, public data and victim query access; task data is "less than 1%" of the training set (§§3/7.1). Secret TEE contents remain unavailable. It assumes a victim derived from that public parent, not a fully secret from-scratch model. As of 2025; original setup. ^f1
- Tests cover BERT-Base, GPT2-Base, ViT-Base and "GPT2-XL has 1.5B parameters" (§7.1), on seven classification datasets. These are task-fine-tuned models; no frontier generative-LLM recovery is measured. As of 2025-08; original source. ^f2
- ARROWMATCH exploits direction similarity to recover permutations, then tunes vector lengths. The paper reports "over 99%" permutation recovery (§7.3), vector-length recovery above 98%, and task accuracy 1.67× its black-box baseline versus 1.70× for the white-box baseline (§7.2). These ratios describe accuracy, not runtime; position/length recovery is not proof of bit-identical restoration of every parameter. As of 2025-08; original source. ^f3
- Five evaluated defenses are "SOTER", TSQP, TransLinkGuard, Tempo and ShadowNet. CoreGuard/KV-Shield are discussed but not empirically tested (§7). Original evaluation scope. As of 2025-08; original source. ^f4
- The artifact specifies "2 × NVIDIA RTX A6000 GPUs (48G)" (§A.2.2, p.32) and an ARROWMATCH phase of "8 compute-hour" (§A.4.2). Expected per-model suites across multiple datasets: ViT2.5h, BERT1.7h, GPT2 2h and GPT2-XL1h. These are author reproduction estimates for a phase, not measured single-model GPU-hours. Original artifact disclosure. As of 2025-08; original source. ^f5
- The same appendix budgets30 compute-hours (appendix wording: "30 computehour") to prepare/fine-tune victims and 3 for evaluation. Thus the 8-hour phase is not the entire reproduction workflow (§A.4.2, pp.32–33). As of 2025-08; original source. ^f6

## Views

- Wang and colleagues argue that preserving vector directions under lightweight permutations/scalings leaves an exploitable link to public pretrained models. They propose ARROWCLOAK to hide directions; its security is assessed against their attacks, not a general proof. ^v1

## Summary

The paper directly tests whether exposed, obfuscated offloaded weights can be restored when a protected model is derived from a public checkpoint. Direction matching identifies original vectors despite permutation and scaling; a small labeled-data budget repairs remaining differences. It defeats five published schemes in the evaluated classification settings, leaving task accuracy close to the paper's unshielded white-box comparison.

The most useful cost disclosure is in the artifact appendix: approximately 8 compute-hours for the entire ARROWMATCH experiment phase on a two-A 6000 setup, with per-model multi-dataset suite estimates. This is substantially more concrete than an unqualified claim of cheap recovery, but it is not a measured per-victim attack budget and excludes preparation/evaluation phases. Access to a public ancestor and victim-derived labels must accompany every reuse of the result.

## Key numbers

- Largest evaluated model GPT2-XL1.5B; seven datasets.
- Under 1% task training data; above 99% permutation recovery (§7).
- Artifact attack phase8 compute-hours on 2 A 6000s; separate30-hour preparation/3-hour evaluation phases.

## Methods and limits

Authors' experiments on public-backbone derivatives. Official appendix read directly; no scripts executed. Later attacks on ARROWCLOAK should be kept distinct from attacks on the five earlier schemes. Full text wanted: paper/appendix retrieved, but an explicit republication license for the venue paper was not established.

## Versions and access

Author full paper: https://ziqi-zhang.github.io/files/SEC25-GameOfArrows.pdf .
Official appendix: https://www.usenix.org/system/files/usenixsecurity25-appendix-wang-pengli.pdf .
Related earlier attack: [[No Privacy Left Outside]].
