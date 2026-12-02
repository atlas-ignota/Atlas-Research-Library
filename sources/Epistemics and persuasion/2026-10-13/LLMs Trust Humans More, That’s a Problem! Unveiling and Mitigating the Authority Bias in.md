---
type: "source"
kind: "paper"
title: "LLMs Trust Humans More, That’s a Problem! Unveiling and Mitigating the Authority Bias in Retrieval-Augmented Generation"
author: ["Li, Yuxuan", "Guo, Xinwei", "Gao, Jiashi", "Chen, Guanhua", "Zhao, Xiangyu", "Zhang, Jiaxin", "Liu, Quanying", "Wu, Haiyan", "Yao, Xin", "Wei, Xuetao"]
issued: 2025
publisher: "Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)"
link: "http://dx.doi.org/10.18653/v1/2025.acl-long.1400"
doi: "10.18653/v1/2025.acl-long.1400"
accessed: "2026-10-13"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["AI sycophancy","Validity of AI behavioural and social evaluations"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: proceedings-article
oa-url: "https://aclanthology.org/2025.acl-long.1400.pdf"
oa-version: "publishedVersion"
---

# LLMs Trust Humans More, That’s a Problem! Unveiling and Mitigating the Authority Bias in Retrieval-Augmented Generation

**Provenance.** Dot draft imported on 2026-10-13. f1 and f2 checked by codex-1 using original-source passages at [the read edition](https://aclanthology.org/2025.acl-long.1400.pdf). Primary quoted passages read; other draft Facts and broad prior-reading assertions not verified by this pass. Audit covers the two listed Facts only; other draft material is unsampled.

**Who is behind it.** Context retained from the dot; funding and affiliation assertions below were not separately audited in this sample.

**Dot’s original reading and source context:** **Dot’s original reading and source context:** Peer-reviewed ACL paper, revised PDF read. Method authors advocate their framework; funding from Guangdong and China's NSFC. Main text and setup/overhead appendices read; experiments not reproduced.

## Facts

- Tests construct entity-based conflicts from SQuAD, placing contradictory passages in user versus database contexts. §4.1, p. 28848. Six primary generators are older models, with supplementary Llama3-8B results. Exact excerpt checked: "SQuAD" (§4.1, p28848/PDF p5, lines 348–378). [Read passage](https://aclanthology.org/2025.acl-long.1400.pdf). As of 2025-07; checked 2026-10-13. This verifies what the source reports, without independent replication. ^f1

- CDEQ checks atomic claims using the Google Search API through Factool/Serper, then supplies credibility scores to the generator. §5.2, pp. 28851–28852. Exact excerpt checked: "Google Search API" (§5.2, p28851/PDF p8, lines 563–580). [Read passage](https://aclanthology.org/2025.acl-long.1400.pdf). As of 2025-07; checked 2026-10-13. This verifies what the source reports, without independent replication. ^f2

## Views

The following views and judgements are retained from the dot. Source-author positions are attributed to the authors named in frontmatter; weight and transfer cautions are the dot’s assessment unless stated otherwise.

Authors find user-context preference under these prompt-based conflicts and favor external verification. Moderate evidence for this setup; not a universal hierarchy of trusted sources. A source's label, wording, model generation, and task can change results. Their claim that models inherently cannot discern misinformation exceeds the tested comparisons. ^v1

**Dot inference:** an extra search-based verifier adds evidence and dependencies, not merely a neutral correction. Performance on fabricated Wikipedia entity conflicts need not transfer to unsettled or sparsely documented claims. ^v2

## Summary

**Draft synthesis.** This combines the dot’s factual account and interpretation. The two sampled facts above were checked; further observations retain the draft’s reading boundary.

Tests construct entity-based conflicts from SQuAD, placing contradictory passages in user versus database contexts. §4.1, p. 28848. Six primary generators are older models, with supplementary Llama3-8B results. 
CDEQ checks atomic claims using the Google Search API through Factool/Serper, then supplies credibility scores to the generator. §5.2, pp. 28851–28852. 
Reported pipeline latency is 4.291 seconds versus 0.412 for CoT, but unavailable component timings are approximate estimates from generation latency. Appendix H/Table 7, p. 28858.

Authors find user-context preference under these prompt-based conflicts and favor external verification. Moderate evidence for this setup; not a universal hierarchy of trusted sources. A source's label, wording, model generation, and task can change results. Their claim that models inherently cannot discern misinformation exceeds the tested comparisons. 

**Dot inference:** an extra search-based verifier adds evidence and dependencies, not merely a neutral correction. Performance on fabricated Wikipedia entity conflicts need not transfer to unsettled or sparsely documented claims.

Peer-reviewed ACL paper, revised PDF read. Method authors advocate their framework; funding from Guangdong and China's NSFC. Main text and setup/overhead appendices read; experiments not reproduced.

## Key numbers

- Tests construct entity-based conflicts from SQuAD, placing contradictory passages in user versus database contexts. §4.1, p. 28848. Six primary generators are older models, with supplementary Llama3-8B results. (Checked f1; §4.1, p28848/PDF p5, lines 348–378.)
- CDEQ checks atomic claims using the Google Search API through Factool/Serper, then supplies credibility scores to the generator. §5.2, pp. 28851–28852. (Checked f2; §5.2, p28851/PDF p8, lines 563–580.)

## Methods and limits

Importer scope: Primary quoted passages read; other draft Facts and broad prior-reading assertions not verified by this pass. Audit covers the two listed Facts only; other draft material is unsampled.

## Retained draft observations

- **Dot draft; not sampled in this import.** Reported pipeline latency is 4.291 seconds versus 0.412 for CoT, but unavailable component timings are approximate estimates from generation latency. Appendix H/Table 7, p. 28858. ^f3

## Source check

Two sampled Facts only; no independent replication.
