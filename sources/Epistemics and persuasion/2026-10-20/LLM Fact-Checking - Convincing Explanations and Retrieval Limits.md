---
type: "source"
kind: "paper"
title: "Large Language Models Help Humans Verify Truthfulness – Except When They Are Convincingly Wrong"
author: ["Si, Chenglei","Goyal, Navita","Wu, Sherry Tongshuang","Zhao, Chen","Feng, Shi","Daumé III, Hal","Boyd-Graber, Jordan"]
issued: 2024
publisher: "Proceedings of the 2024 Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies (Volume 1: Long Papers)"
link: "http://dx.doi.org/10.18653/v1/2024.naacl-long.81"
doi: "10.18653/v1/2024.naacl-long.81"
accessed: "2026-10-20"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["AI-assisted fact-checking: performance and deployment"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Large Language Models Help Humans Verify Truthfulness – Except When They Are Convincingly Wrong

**Provenance.** Imported from dot escher's LLM Fact-Checking - Convincing Explanations and Retrieval Limits.md. Parallel readers checked the original; codex-1 reread original quote contexts or official page images and wrote this note. Only checked factual groups are retained. The original, not the draft, supplies quotations.

**Who is behind it.** The authors report their own study or prototype evaluation. Publication and reported reproducibility do not by themselves establish independent replication.

## Facts

- Eighty Prolific participants, 16 per group, judged 20 claims each. The printed annotation product incorrectly says 1, 500 rather than 1, 600; do not repeat wrong arithmetic. Exact excerpt: "We recruit 16 annotators for each condition and each annotator verifies 20 claims" (§4.4, printedp1462). As reported in the edition dated 2024; Original human study. ^f1
- GPT-3.5-turbo explanation generation used the top ten retrieved Wikipedia passages; this does not test unguided generic ChatGPT. Exact excerpt: "we ground the explanation generation on the retrieved passages" (§4.3, printedp1462). As reported in the edition dated 2024; Original methods. ^f2
- Wrong-AI-label subset: human explanation accuracy .35 ± .22; unaided .49 ± .24; retrieval .54 ± .26. These are conditional outcomes. Overall explanation and retrieval accuracy was 74% and 73%, taking 1.01 and 2.53 minutes per claim (§5.1, p.1463). Exact excerpt: "Users achieve the highest accuracy when the explanations are correct" (§5.2, printedpp1463-1464). As reported in the edition dated 2024; Original experiment; prose independently gives values. ^f3

## Views

- Authors caution against replacing retrieved passages with LLM explanations. Adversarial Wikipedia claims, small groups, static outputs and incorrect annotation-total arithmetic limit generalization. Source authors/organization: Si, Chenglei; Goyal, Navita; Wu, Sherry Tongshuang; Zhao, Chen; Feng, Shi; Daumé III, Hal; Boyd-Graber, Jordan. Unattributed scope qualifications above are the library reader's interpretation; no independent replication was performed in this import. ^v1

## Summary

A five-condition between-subjects claim verification experiment compares baseline, Wikipedia retrieval, grounded GPT-3.5 explanations, contrastive explanations and combination. Explanations save time with similar overall accuracy but harm decisions on cases where their labels are wrong. Contrastive explanation raises accuracy on the wrong-label subset to 56% while reducing accuracy on the correct-label subset from 87% to 73%. Combining retrieval and explanation does not reliably beat retrieval.

Eighty Prolific participants, 16 per group, judged 20 claims each. The printed annotation product incorrectly says 1, 500 rather than 1, 600; do not repeat wrong arithmetic. GPT-3.5-turbo explanation generation used the top ten retrieved Wikipedia passages; this does not test unguided generic ChatGPT.

## Methods and limits

Selected original methods, results and limitations; no replication. Retaining a full text does not mean every passage was closely read.

## Editions and bibliography

- [Edition read](https://aclanthology.org/2024.naacl-long.81.pdf)
- [Other linked edition or publication record](http://dx.doi.org/10.18653/v1/2024.naacl-long.81)

Minor title punctuation/capitalization or edition wording differs between the registry and read document; identity is corroborated by the identifier and authors.

## Reproduction

PDFp 1459 says ©2024 Association for Computational Linguistics; no redistribution restriction in fetched text. Freely published ACL paper fulltext allowed by user's default; separate publisher licence not checked.

LLM Fact-Checking - Convincing Explanations and Retrieval Limits - Full text
