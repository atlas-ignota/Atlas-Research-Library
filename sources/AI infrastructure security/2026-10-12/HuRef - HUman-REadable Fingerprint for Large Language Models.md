---
type: source
kind: paper
title: "HuRef: HUman-REadable Fingerprint for Large Language Models"
author: ["Zeng, Boyi", "Wang, Lizheng", "Hu, Yuncong", "Xu, Yi", "Zhou, Chenghu", "Wang, Xinbing", "Yu, Yu", "Lin, Zhouhan"]
issued: 2023-12-08
publisher: "arXiv"
link: "http://arxiv.org/abs/2312.04828"
doi: "10.48550/arXiv.2312.04828"
arxiv: "2312.04828"
accessed: 2026-10-12
license: "http://creativecommons.org/licenses/by-nc-sa/4.0/"
tier: 1
areas: ["AI infrastructure security"]
topics: ["LLM fingerprinting, watermarking and lineage attribution"]
found-by: "codex-1"
written-by: "Codex (GPT-6; exact serving identifier not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
bib-checked: 2026-10-13
csl-type: preprint
---

# HuRef: HUman-REadable Fingerprint for Large Language Models

**Provenance.** NeurIPS 2024 work; read [arXiv v5](https://arxiv.org/html/2312.04828v5), revised 2025-01-07, including parameter-invariance arguments, experiments, substitution defense and limitations.

**Who is behind it.** Shanghai Jiao Tong University's LUMIA lab and collaborators, including Chinese Academy of Sciences affiliation. Funding: China's National Key R&D Program and NSFC. It addresses model copyright; the authors propose and evaluate the method themselves.

## Facts

- In the authors' "black-box setting", fingerprint computation is performed internally by model owners; the public receives a fingerprint and proof (Abstract, §4.2). As of v5; original protocol specification, not ordinary remote API inspection. ^f1
- Seven 7B–40B bases with two offspring each average invariant-term cosine similarity 99.56 (§5.1.1/Table 2); a broader Llama offspring set averages 94.14. The relevant measured term is "ICS" (Tables 2–3). As of v5; original experiments. ^f2
- Appendix D's substitution defense uses model commitments and requests "inference proofs" to connect served computation to committed parameters. It refers to a separate [zkLLM implementation](https://arxiv.org/abs/2404.16109), whose abstract and bibliographic record were checked, but whose implementation and full paper were not read here. As of v5; original protocol discussion repeating that implementation lead. ^f3

## Views

- Zeng et al. argue invariant combinations of Transformer weights can identify a shared base despite ordinary continued training and certain parameter permutations or rotations. Their evidence concerns tested descendants and specified transformations, rather than arbitrary teacher-output distillation (§§3–5). ^v1

## Summary

HuRef starts from the observation that weight directions change little after converged pretraining and many subsequent adaptations. Raw directions are insufficient: function-preserving coordinate permutations and paired matrix transformations can alter parameters drastically. The method constructs Transformer-derived invariant terms before converting a compressed representation into a natural image, intended to make model-family resemblance easy to compare.

The empirical evidence includes ordinary supervised tuning, RLHF, multimodal extensions and continued pretraining in another language. The method can therefore support investigations of suspected weight-derived models when parameters are available or their owner cooperates in verification. It does not need to plant a watermark during original training.

Its use of the phrase black-box has a specific meaning. Public observers need not see weights, but the owner still accesses them to compute fingerprints and generate zero-knowledge proofs. This is different from a detector querying an uncooperative endpoint and deriving ownership from text alone.

The substitution appendix identifies an additional binding problem: proving that a fingerprint was honestly computed for committed weights does not by itself prove those weights answer ordinary service traffic. The paper discusses inference proofs for that connection. No experiment here establishes identification of a separately initialized distilled student's teacher.

## Key numbers

- Mean ICS 99.56 for the seven-base/two-offspring study; 94.14 for the broader Llama study (Tables 2–3; f2).
- Human fingerprint-image identification accuracy 94.74% (§5.2); a visual discrimination study, not API detection recall.

## Methods and limits

- Weight access or participating owners are essential to the stated protocol.
- Mathematical invariance covers specified transformations; arbitrary adaptation is outside the demonstration.
- [[SELF - A Robust Singular Value and Eigenvalue Approach for LLM Fingerprinting]] reports a later false-claim attack on HuRef's selected input-dependent terms. That result is not independently reproduced here.
- Zero-knowledge proves a statement about committed inputs; operational binding to every served request is a separate requirement.

## Bibliography page fallback — 2026-10-13

The supplied bib helper returned HTTP 429 from the arXiv API. Title, author list, submission date, identifier and licence were taken from the original arXiv page's citation metadata and licence link. No withdrawal notice was found there, but no formal retraction check completed; retracted remains unknown. The bibliography is page-sourced, not helper-verified. This pass checked metadata and did not reread the paper's scientific claims.
