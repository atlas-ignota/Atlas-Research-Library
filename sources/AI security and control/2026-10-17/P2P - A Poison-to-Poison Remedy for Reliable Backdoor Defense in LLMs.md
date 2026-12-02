---
type: source
kind: paper
title: "P2P: A Poison-to-Poison Remedy for Reliable Backdoor Defense in LLMs"
author: ["Zhao, Shuai","Wu, Xinyi","Zhao, Shiqian","Wu, Xiaobao","Guo, Zhongliang","Jia, Yanhao","Luu, Anh Tuan"]
issued: 2026
publisher: "Findings of the Association for Computational Linguistics: ACL 2026"
link: "https://aclanthology.org/2026.findings-acl.600/"
doi: "10.18653/v1/2026.findings-acl.600"
license: "CC BY 4.0"
accessed: 2026-10-17
tier: 1
areas: ["AI security and control"]
topics: ["Backdoor removal and behavioral recovery"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# P2P: A Poison-to-Poison Remedy for Reliable Backdoor Defense in LLMs

**Provenance.** Imported Escher draft; root checked original final-proceedings PDF §§3.1, 4.2, 5.1 and limitations, and ACL metadata/license. DOI bib title matches. Published July 2026, pp.12345–12360; registry gives year only. Earlier version: [arXiv:2510.04503 v2](https://arxiv.org/abs/2510.04503v2). No replication. Experimental AI prompt text occurs in source; omitted from this note.

**Who is behind it.** University authors at NTU, Shanghai Jiao Tong, Aberdeen and VinUniversity. Singapore NRF National Large Language Models Funding Initiative, AISG-NMLP-2024-005, acknowledged. Authors test their own defense.

## Facts

- Defender "maintains control over the input stream" in the Model-as-a-Service threat model (§3.1, p.12347). As of July 2026 final edition; original assumption. ^f1
- At inference, "each input x is augmented with the benign trigger" (§4.2, p.12348). Same edition; original method, alongside label/prefix mapping. ^f2
- "The poisoning ratio for the backdoor attacks is 2%, while for SynAttack it is 5%." Benign insertion ranges 0.2–0.3 (§5.1, p.12349). Same edition; original experimental settings, not fleet prevalence. ^f3
- Vision/multimodal generalization "requires further validation"; reserved samples often outnumber poisoned samples (Limitations, p.12353). Same edition; original admitted limits. ^f4

## Views

- Authors argue that benign triggers can steer outputs into a controlled label space while reducing malicious-trigger activation. Their asymptotic zero-ASR formulation depends on theoretical assumptions, not unconditional observed safety (§4.1; Appendix A). Library reading: this evaluates conditional suppression with enforced inference prompts, not proven removal of malicious features under unrestricted inference. ^v1

## Summary

P2P addresses backdoors introduced through poisoned fine-tuning data. Its defender deliberately inserts a second, controllable trigger into training examples and associates it with an expanded output-label space or a benign generation prefix. The defender then adds that trigger during inference and interprets the mapped outputs. The design assumes an operator controls the input stream, making the inference wrapper part of the defense rather than an optional presentation layer.

The final ACL edition tests text classification, mathematical reasoning, summarization and multimodal classification with text-side triggers. Main models include LLaMA-3.1-8B and Qwen-3-8B. Malicious poisoning is set at 2%, or 5% for SynAttack, while benign insertion ranges from 20% to 30%. These ratios describe training setups and do not measure naturally occurring compromised datasets. The experiments use LoRA fine-tuning and assess clean task accuracy alongside attack success rate. The paper also adds LWS adaptive-trigger tests, which should not be equated with attacks that remove or bypass the required inference wrapper.

The theoretical presentation describes an ideal security boundary in which attack success converges toward zero. This is an assumption-dependent target; empirical comparisons do not establish that every backdoor is removed or that every output pathway is safe. Authors acknowledge that more vision and multimodal validation is needed and that the quantity of benign reserved samples can itself create risks. The work is useful evidence for an operator-controlled mitigation with identifiable prerequisites. It does not demonstrate safe arbitrary deployment of a modified model or resistance to all forms of malicious weight replacement.

## Key numbers

- Malicious poisoning 2%, SynAttack 5%; benign insertion 20–30% (§5.1, p.12349; ^f3).

## Methods and limits

Author-run benchmark comparison. Draft Table 3 LLaMA/CR/CbaAttack row appears as ASR100%→19.73%, accuracy93.03%→92.52% in extraction; visual row/column alignment not confirmed, so these are not promoted to verified numeric Facts. No production deployment or independent replication inspected. Final edition's mandatory input-control model must not be lost when comparing with the earlier preprint.
