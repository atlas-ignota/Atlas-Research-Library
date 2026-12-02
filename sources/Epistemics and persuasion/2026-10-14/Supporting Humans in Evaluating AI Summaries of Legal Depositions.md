---
type: source
kind: paper
title: "Supporting Humans in Evaluating AI Summaries of Legal Depositions"
author: ["Farzi, Naghmeh","Dietz, Laura","Lewis, David D."]
issued: "2026-03-22"
publisher: "Proceedings of the 2026 Conference on Human Information Interaction and Retrieval"
link: "http://dx.doi.org/10.1145/3786304.3787923"
doi: "10.1145/3786304.3787923"
license: "arXiv header: CC BY-SA 4.0; embedded conference footnote: by"
accessed: 2026-10-14
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Human oversight of AI decisions and automation bias"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Supporting Humans in Evaluating AI Summaries of Legal Depositions

**Provenance.** Dot draft candidate checked against targeted primary-source passages and surrounding methods/limitations during the importer run; no inference that the entire work was independently reread. Reading scope: Read abstract, affiliations, §§3.3–3.4 and acknowledgments; prototype not run and no user study independently searched.

**Who is behind it.** Farzi and Dietz are University of New Hampshire researchers; Lewis is Nextpoint affiliated. Acknowledgments disclose a Nextpoint gift supporting this university-company collaboration. The paper presents their prototype rather than an independent commercial evaluation.

## Facts

- The prototype is preconfigured with "nine publicly available civil litigation deposition transcripts", averaging approximately 3,760 lines. (§3.4; as of 2026-01-21; original source). ^f1
- When the prototype flags factual discrepancies and suggests alternatives, the user "remains responsible for all edits". (§3.3; as of 2026-01-21; original source). ^f2

## Views

- Farzi and colleagues propose making nugget-based summary evaluation usable by reviewers through comparison and refinement workflows. The artifact claims are design proposals; better human accuracy or speed is not established by the checked text. ^v1

## Summary

The legal-deposition prototype assists a reviewer in checking an AI summary by organizing relevant pieces of information. The checked passages establish what assistance is offered and the boundaries of its evaluation. An interface that exposes evidence can make review easier without demonstrating that users detect important errors. Its immediate contribution is a design hypothesis; comparative reviewer performance and consequences in realistic legal work remain the stronger validation targets.

Farzi and colleagues propose making nugget-based summary evaluation usable by reviewers through comparison and refinement workflows. The artifact claims are design proposals; better human accuracy or speed is not established by the checked text.

Library assessment based on the imported draft and sampled checks: Relevant to making review actionable rather than merely displaying confidence. No user study establishes better error detection, time savings or reduced cognitive load. Automated fact extraction and alignment can themselves omit or distort evidence; matching a model-generated fact bank cannot certify transcript completeness.

A useful test would compare assisted and unassisted reviewers on planted and naturally occurring errors, including facts absent from both summary and fact bank. Measure residual error alongside speed and trust.

LLM-generated factual nugget bank and summary/nugget comparisons produce discrepancy indicators; users choose edits. The prototype uses public transcripts. Automated nugget extraction and alignment can themselves miss evidence; this concern is worker inference.

Read abstract, affiliations, §§3.3–3.4 and acknowledgments; prototype not run and no user study independently searched.

## Key numbers

- Nine transcripts, average approximately 3,760 lines (§3.4).

## Methods and limits

LLM-generated factual nugget bank and summary/nugget comparisons produce discrepancy indicators; users choose edits. The prototype uses public transcripts. Automated nugget extraction and alignment can themselves miss evidence; this concern is worker inference.

## Source check

Two quoted draft facts were checked against the primary text. Both checked draft quotations hold. DOI helper gives final issued 2026-03-22; source checked is arXiv v1 dated 2026-01-21. arXiv HTML header says CC BY-SA 4.0 while embedded conference footnote says by. Record the edition-specific header and do not silently claim an unambiguous final-publication license.

## Other versions and primary links

- [Primary version or supplement](https://arxiv.org/html/2601.15182v1)
