---
type: "source"
kind: "paper"
title: "Hallucination Rates and Reference Accuracy of ChatGPT and Bard for Systematic Reviews: Comparative Analysis"
author: ["Chelli, Mikaël","Descamps, Jules","Lavoué, Vincent","Trojani, Christophe","Azar, Michel","Deckert, Marcel","Raynier, Jean-Luc","Clowez, Gilles","Boileau, Pascal","Ruetsch-Chelli, Caroline"]
issued: "2024-05-22"
publisher: "Journal of Medical Internet Research"
link: "https://doi.org/10.2196/53164"
doi: "10.2196/53164"
accessed: "2026-10-19"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Scientific literature retrieval and citation verification"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Hallucination Rates and Reference Accuracy of ChatGPT and Bard for Systematic Reviews: Comparative Analysis

**Provenance.** Original independent comparative article found through citation-audit searching. Read the publisher JATS copy, PMC11153973, especially abstract, Methods / Systematic Review on LLMs: Paper Retrieval and Results. [Publisher HTML](https://www.jmir.org/2024/1/e53164/). No substantive reliance on its secondary background claims.

**Who is behind it.** French clinical/orthopaedic researchers from Groupe Kantys, Hospital Lariboisière and Université Côte d'Azur. Their rotator-cuff expertise supports checking the retrieved literature. Mikaël Chelli discloses being cofounder and shareholder of EasyMedStat, the software used for analysis; this is distinct from a model-developer interest.

## Facts

- The study uses "11 systematic reviews" and "33 prompts to LLMs" (Results). Original 2023 model comparison published May 2024. The 471 analysed references include 109 human-review reference entries; **362 are model-generated**: 139 GPT-3.5, 119 GPT-4 and 104 Bard. ^f1
- The operational rule is "if any 2 of the following information were wrong: title, first author, or year of publication" (Methods / Systematic Review on LLMs: Paper Retrieval). Original classification; it is broader than a strict nonexistent-work definition and different from any single metadata error. ^f2
- The source reports "39.6% (55/139), 28.6% (34/119), and 91.4% (95/104)" for GPT-3.5, GPT-4 and Bard respectively (Results, hallucination-rate paragraph). Original returned-reference denominators under f2, not all prompts or all factual claims. ^f3
- "Bard did not return any result" for one of the 11 systematic-review requests (Results). Original nonresponse observation. That request adds no returned references to f3's denominator; the study does not provide a general abstention-calibration score. ^f4

## Views

- Chelli and colleagues recommend against using these tested systems as the primary or exclusive systematic-review search tool and advise validating generated references (Conclusions). This follows both hallucination and poor overlap with the human reference sets, not hallucination alone. ^v1

## Summary

The study tests whether language models can reproduce the papers selected by human systematic reviews of rotator-cuff interventions. It supplies comparable inclusion criteria to GPT-3.5, GPT-4 and Bard, then assesses whether their proposed references exist, match bibliographic fields, and occur in the human reference sets. Its hallucination definition requires errors in at least two of title, first author and publication year. That operational rule should travel with the percentages.

The result is a comparison of returned citations, not a proportion of failed review queries. GPT-4 has fewer classified hallucinations than GPT-3.5 in this experiment; Bard has many more, and fails to return results for one review. The headline 471-reference analysis includes the human comparator set, so it must not be described as 471 AI-generated references. Likewise, overlap with a systematic review's included studies measures retrieval performance rather than the existence of a publication.

Prompt selection is material: the authors try versions specifying a minimum number of papers and versions without that requirement, retaining whichever returns more results. This makes the reported sample a particular yield-oriented protocol, not an unbiased sample of possible answers. The model labels are July 2023 versions, even though the paper appeared in 2024. Its narrow clinical area, fixed historical reference sets and interface snapshots limit extrapolation to later retrieval-enabled assistants.

## Key numbers

- 109 comparator entries plus 362 generated references = 471 analysed entries (f1); three returned-reference hallucination fractions in f3; one Bard nonresponse (f4).

## Methods and limits

The paper names GPT-3.5 text-davinci-002-render-sha, July 19 version; GPT-4 gpt-4-32k-0314, July 19 version; and Bard PaLM 2.0, released July 13, 2023 (Methods / Comparison of LLMs Results). Preserve those labels as reported, without inferring an immutable backend identity. The July 27, 2023 date is the PubMed search date, not an explicitly reported date for every model call. Single specialty and selected prompts; no independent validation that every absent gold-set paper ought to have been retrieved.
