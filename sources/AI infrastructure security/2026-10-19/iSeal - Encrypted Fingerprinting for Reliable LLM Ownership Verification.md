---
type: "source"
kind: "paper"
title: "iSeal: Encrypted Fingerprinting for Reliable LLM Ownership Verification"
author: ["Xiong, Zixun","Wu, Gaoyi","Yu, Qingyang","Ma, Mingyu Derek","Yao, Lingfeng","Pan, Miao","Du, Xiaojiang","Wang, Hao"]
issued: "2026-03-14"
publisher: "Proceedings of the AAAI Conference on Artificial Intelligence"
link: "http://dx.doi.org/10.1609/aaai.v40i42.40909"
doi: "10.1609/aaai.v40i42.40909"
arxiv: "2511.08905"
accessed: "2026-10-19"
tier: 2
areas: ["AI infrastructure security"]
topics: ["LLM fingerprinting, watermarking and lineage attribution"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# iSeal: Encrypted Fingerprinting for Reliable LLM Ownership Verification

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/iSeal - Encrypted Fingerprinting for Reliable LLM Ownership Verification.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: arXiv v3 2026-03-19; publisher AAAI-26 article published 2026-03-14.

**Who is behind it.** Publisher lists Stevens Institute of Technology (Xiong/Wu/Yu/Du/Wang), Genentech (Ma), University of Houston (Yao/Pan). Authors evaluate their own fingerprint design. Acknowledgements name NSF grants and AWS Cloud Credit for Research support.

## Facts

- Threshold accuracy is evaluated on 100 base and 100 fingerprinted samples. Exact excerpt: "100 samples fed into the base model and another 100 samples" (5.3, Sensitivity Analysis on the Ownership Verification Threshold). As of 2026-03-19 v3. Original author evaluation. ^f1
- Default ownership verification uses one plaintext sample. Exact excerpt: "we use a single plaintext sample by default" (Appendix C Experiment Settings). As of 2026-03-19 v3. Original stated experimental configuration. ^f2

## Views

- Xiong and colleagues propose encrypted fingerprinting for LLM ownership verification. Their tested ownership signal and model modifications should not be interpreted as prevention of copying or as a validated general cryptographic security level. ^v1

## Summary

iSeal evaluates an ownership-verification method with a threshold study using base and fingerprinted samples, and a default configuration that uses one plaintext sample for verification. The article has a published AAAI edition and a later expanded arXiv revision; the sampled technical reading is of the latter. The source also reports an unlearning robustness table whose row and header alignment was checked in the original HTML, although this note retains only the two directly sampled configuration facts. A separate arithmetic inconsistency matters for interpretation: the appendix equates a power of sixteen with a larger power of two than the arithmetic supports. The note preserves that discrepancy as a limitation instead of silently accepting a claimed security level. No code, deployment, independent replication or complete key-management analysis was checked. Ownership evidence is distinct from practical protection against extraction or unauthorized model use.

## Key numbers

- Threshold accuracy is evaluated on 100 base and 100 fingerprinted samples. (see [[#^f1]]).

## Methods and limits

Read publisher metadata plus v3 title/license, threat model, experimental/sample-setting, keyspace and acknowledgements passages; verified Table 11 original HTML row/cell structure. No code, proceedings PDF or full figure verification.

The original Appendix C equates 16^32 with 2^256, while 16^32 = 2^128 by direct arithmetic; the keyspace/security-level claim is not accepted as validated.

## Source and versions

- https://arxiv.org/html/2511.08905v3
- https://ojs.aaai.org/index.php/AAAI/article/view/40909
