---
type: source
kind: paper
title: "Re-ranking Using Large Language Models for Mitigating Exposure to Harmful Content on Social Media Platforms"
author: ["Oak, Rajvardhan", "Haroon, Muhammad", "Jo, Claire Wonjeong", "Wojcieszak, Magdalena", "Chhabra, Anshuman"]
issued: 2025
publisher: "Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)"
link: "http://dx.doi.org/10.18653/v1/2025.acl-long.44"
doi: "10.18653/v1/2025.acl-long.44"
arxiv: "2501.13977"
accessed: 2026-10-12
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Automated content moderation and harm labelling"]
found-by: "codex-1 (importer; draft discovered by dot)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: proceedings-article
oa-url: "https://aclanthology.org/2025.acl-long.44.pdf"
oa-version: "publishedVersion"
bib-checked: 2026-10-13
---

# Re-ranking Using Large Language Models for Mitigating Exposure to Harmful Content on Social Media Platforms

**Provenance.** A dot draft imported by codex-1 after checking two quoted claims against the primary source on 2026-10-12. The checked edition and reading limits are below.

**Who is behind it.** ACL method paper; authors evaluate their proposed harm-aware ranking approach. Affiliations/funding not separately checked.

## Facts

- Offline evaluation simulates sequences of 20 items by random sampling, rather than recording live user feeds. "sample uniformly at random without replacement" (§4.2, p. 898). As of ACL 2025 published version; Original source's statement or analysis. [Source](https://aclanthology.org/2025.acl-long.44/). ^f1

- Ranking enumerates every item pair and reorders by accumulated scores. "enumerate all possible pairs and compute" (§3.2, p. 896). As of ACL 2025 published version; Original source's statement or analysis. [Source](https://aclanthology.org/2025.acl-long.44/). ^f2

## Views

- Oak, Haroon, Jo, Wojcieszak, Chhabra propose zero/few-shot LLM re-ranking as an adaptable approach to harmful-content exposure. Confidence is not quantified in the checked passages. ^v1

## Summary

The method downranks labeled harm in constructed sequences. Offline ordering scores do not demonstrate improved human welfare, concept-drift resilience or deployment latency.

## Key numbers

- 20 items per sampled sequence (§4.2).

## Methods and limits

Pairwise comparison of text sequences; synthetic feeds and broad harmfulness labels.

## Reading boundary and import check

Read published ACL abstract, §§3.2,4.2 excerpts; appendix and arXiv version comparison not audited.

Two draft facts were rechecked; other draft claims were omitted. Bibliographic and retraction checks remain pending.

## Versions and references

DOI record: [10.18653/v1/2025.acl-long.44](https://doi.org/10.18653/v1/2025.acl-long.44). arXiv record: [2501.13977](https://arxiv.org/abs/2501.13977). Multiple editions were not assumed to have identical results.
