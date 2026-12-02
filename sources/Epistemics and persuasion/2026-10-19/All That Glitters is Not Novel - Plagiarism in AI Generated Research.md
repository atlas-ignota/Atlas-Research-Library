---
type: source
kind: paper
title: "All That Glitters is Not Novel: Plagiarism in AI Generated Research"
author: ["Gupta, Tarun", "Pruthi, Danish"]
issued: 2025
publisher: "Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)"
link: "https://aclanthology.org/2025.acl-long.1249/"
doi: "10.18653/v1/2025.acl-long.1249"
accessed: 2026-10-19
license: "CC BY 4.0 (ACL Anthology)"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Validity of AI research and scientific taste evaluations"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# All That Glitters is Not Novel: Plagiarism in AI Generated Research

**Provenance.** ACL 2025 Outstanding Paper found while following critiques of the AI Scientist-v2 workshop result. Read publisher PDF's study design, findings, limitations and Appendix B case study; bib DOI verified against the correct title. Printed pagination is 25721–25738. Ian Foster's University of Chicago Lecture 12 slides repeat this case and are not independent evidence.

**Who is behind it.** Indian Institute of Science researchers. The acknowledgements name Adobe, Schmidt Sciences, NPCI, Kotak AI Center and Pratiksha Trust as sponsors of Pruthi's group. Independent of Sakana; explicitly skeptical expert-search design. The researchers' use of the label plagiarism and original authors' confirmations are reported judgments, not legal determinations or findings about intent.

## Facts

- The principal evaluation involves "13 experts" and "50 LLM-generated research documents" (§4.1, p. 25724): 36 newly generated proposals, four public proposal exemplars and ten AI Scientist-v1 papers. As of the 2025 study; original sample. The v2 workshop case is an additional Appendix B case, not one of these 50. ^f1
- For this selected sample, "24.0% of proposals with noticeable plagiarism" refers to similarity scores 4 or 5 after original-author checking (§1, p. 25722; rubric p. 25723). Including unconfirmed expert claims gives 36%. As of 2025; original expert-assessment result, not prevalence across accepted AI papers. ^f2
- Appendix B examines [[Compositional Regularization - AI-generated workshop manuscript]] and says its stated regularizer is identical to an ablation in [[Regularizing RNNs by Stabilizing Activations]]. The authors assign "3 or 4 on our evaluation scale" (p. 25733). As of 2025; original comparison. This straddles their score-4 plagiarism boundary and should not be silently upgraded to an unambiguous score 4. ^f3
- Gupta and Pruthi report that Krueger and Memisevic called the work "definitively not novel" and that "This similarity was not detected during the review process" (Appendix B, p. 25733). As of 2025; their account of private source-author confirmation and missed review, not independently authenticated correspondence. The cited original paper was read here for the narrow formula distinction. ^f4
- The study acknowledges that "4 instances" had source authors reduce an initial score by at least two points (§8, p. 25729). As of 2025; original validation adjustment, already reflected in confirmed results. ^f5

## Views

- Gupta and Pruthi argue that fluent reframing can conceal uncredited methodological reuse from novelty graders and literature-retrieval filters. They recommend explicit searches for candidate source papers rather than relying on surface novelty impressions (§§5–7). ^v1
- Their v2 criticism concerns the published mathematical description and missing attribution. It is not a code replication: Sakana's own audit says the implementation regularizes input embeddings, whereas Appendix B compares a hidden-state formula. That scope qualification is this reader's comparison of the two sources. ^v2

## Summary

This study asks evaluators to actively search for prior work behind AI-generated research documents. That differs from judging shuffled proposals for novelty without a suspicion-driven literature search. In a convenience sample of 50 documents, the authors report that 24% meet their score-4/5 definition of substantial uncredited reuse after checking with authors of candidate source papers (§1). The sample mixes proposals and complete papers; it is not a corpus of conference-accepted AI manuscripts.

Appendix B supplies a separate case directly relevant to real peer review. The AI Scientist-v2 compositional paper received favorable workshop scores, yet its stated penalty resembles the successive-hidden-state-difference ablation in Krueger and Memisevic. The critique assigns a similarity score of 3 or 4 and reports the prior authors' agreement that the contribution is not novel. It says this resemblance escaped both review and the system's checking. The original 2015/2016 work distinguishes this ablation from its preferred norm-stabilizer, an important technical distinction when tracing the allegation.

The paper also tests plagiarism detectors on deliberately constructed examples and argues retrieval of the relevant source is a major bottleneck. Its limitations include confirmation bias from adversarial instructions, evaluator choice of three proposals from five, and a limited expert sample. The comparison to human-paper rates uses claims extracted from old reviews, rather than a matched expert audit, so it cannot support a clean causal estimate of AI versus human plagiarism.

## Key numbers

- Thirteen experts, 50 documents; 24% source-author-confirmed score 4/5 cases (§§1, 4.1).
- Additional v2 case: similarity 3 or 4, not included in that headline denominator (Appendix B, p. 25733).

## Methods and limits

Expert convenience sampling; suspicion-driven search; source-author checks can correct ratings but are not a complete novelty oracle. No library rerun or private correspondence verification. Appendix B's novelty criticism should not be recast as evidence that numerical results were fabricated or that a formal publication was retracted.
