---
type: source
kind: paper
title: "Can LLM Watermarks Robustly Prevent Unauthorized Knowledge Distillation?"
author: ["Pan, Leyi", "Liu, Aiwei", "Huang, Shiyu", "Lu, Yijian", "Hu, Xuming", "Wen, Lijie", "King, Irwin", "Yu, Philip S."]
issued: 2025
publisher: "Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)"
doi: "10.18653/v1/2025.acl-long.648"
link: "https://aclanthology.org/2025.acl-long.648/"
edition: "ACL 2025 published version, pp.13228–13251"
license: "CC BY 4.0"
tier: 1
accessed: 2026-10-17
areas: ["AI infrastructure security"]
topics: ["LLM fingerprinting, watermarking and lineage attribution"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Can LLM Watermarks Robustly Prevent Unauthorized Knowledge Distillation?

**Provenance.** Independently authored watermark attacks found through GINSEW citations. Read the published ACL paper, relevant methods/appendices and visually checked Tables 2–5. DOI helper verifies identity. This tests KGW and SynthID-Text variants, not DRW or GINSEW. Appendix G contains experimental instructions addressed to a data-generating LLM; those prompt/example boxes are omitted from the library text, with captions retained.

**Who is behind it.** Tsinghua, Zhipu AI, HKUST Guangzhou, CUHK and University of Illinois Chicago authors. Funding is China's Key Research and Development Program 2024YFB3309702. Authors design the attacks and evaluate them; none is an author of original DRW/GINSEW. Vendor affiliation and finite model/task coverage matter when generalizing.

## Facts

- GLM-4-9b-chat generates "200k QA pairs" for Llama-7b; Llama-3.2-1b is also tested (§4.1; Appendix C). That is the training-corpus size, not a verified count of teacher API requests, because a collection request can yield multiple pairs. Watermark neutralization compares original and trained student predictions; the attacker "does NOT need access" to the provider detector/API (§3.1). Original experiment, as of ACL 2025. ^f1
- Llama-7b distilled from KGW with context n=2 has median "watermark detection" p=4.12e−28 after 10,000 verification tokens; untargeted paraphrasing yields .00218, targeted paraphrasing .688, and watermark neutralization .0985 (Table 2, p.13234, visually checked). Higher p means weaker evidence in this test, not a universal proof of absence. Original independent attack measurement, 2025. ^f2
- In that KGW n=2 condition, direct-distilled ARC/TruthfulQA/MTBench are .4404/.4376/3.99; neutralization gives .4369/.4353/4.02 (Table 3, visually checked). The source summarizes "minor decreases (under 5%)" in some conditions and gains in others (§4.3). These are retained student capabilities, not legitimate-teacher-user costs. Original attack/utility measurements, 2025. ^f3
- Neutralization preprocessing is 3.6 hours and adds .0068 seconds/token at student inference, versus 31.8/37.1 hours for untargeted/targeted paraphrasing on eight H800 GPUs (Table 4, p.13236). The "Two Opposing Keys" experiment mixes 100,000 pairs from each deliberately complementary KGW teacher and produces p=.281/.719, versus 4.21e−28 single-source; mixing KGW and SynthID remains detectable at 5.64e−9/.00348 (Table 5). Multi-source mixing is not an account-rotation experiment. Original measurements, 2025. ^f4

## Views

- Pan and colleagues argue that the attacker can estimate an inherited statistical bias and reverse it at inference while retaining learned knowledge. They recommend more diverse watermark designs; their results do not establish that all watermark mechanisms or verification protocols fail. ^v1

## Summary

The study distinguishes removing watermarks from training responses from neutralizing an already inherited watermark during student inference. Its targeted paraphrasing and neutralization exploit biases learned by a local student, without access to the provider's secret detector. The latter retains most measured capability gains while weakening statistical attribution.

The main experiments use two n-gram watermark families and a fixed synthetic corpus. In the representative KGW condition, neutralization makes detection much weaker while ARC and TruthfulQA change by less than half a percentage point. This is evidence about evading attribution after useful extraction, not preventing extraction.

Additional experiments mix sources and keys. Deliberately opposing keys are an extreme construction; different watermark families do not cancel completely. Random-key mixtures weaken signals as the source count grows, but the study does not test whether accounts of one real service receive independent keys or can be linked by its monitoring.

## Key numbers

- 200,000 training QA pairs; exact teacher-call budget unreported (§4.1; f1).
- Representative median p 4.12e−28→.0985 after neutralization at 10,000 verification tokens (Table 2; f2).
- ARC .4404→.4369, TruthfulQA .4376→.4353, MTBench 3.99→4.02 (Table 3; f3).
- Neutralization adds .0068 seconds/token, after 3.6 hours preprocessing (Table 4; f4).

## Methods and limits

One teacher and two student models, primarily English tasks; main SynthID implementation is a distortionary variant, with further variants discussed in Appendix D. Detector-token budget is separate from collection calls. No separate legitimate-teacher quality series, production account split or direct DRW/GINSEW attack is supplied.
