---
type: "source"
accessed: "2026-10-18"
areas: ["Epistemics and persuasion"]
topics: ["Scientific publishing integrity and correction"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "Delving into LLM-assisted writing in biomedical publications through excess vocabulary"
author: ["Kobak, Dmitry","González-Márquez, Rita","Horvát, Emőke-Ágnes","Lause, Jan"]
issued: "2025-07-04"
publisher: "Science Advances"
link: "http://dx.doi.org/10.1126/sciadv.adt3813"
doi: "10.1126/sciadv.adt3813"
arxiv: "2406.07016"
license: "arXiv v5: https://creativecommons.org/licenses/by-sa/4.0/"
tier: 1
---

# Delving into LLM-assisted writing in biomedical publications through excess vocabulary

**Provenance.** Read [arXiv v5 HTML](https://arxiv.org/html/2406.07016v5) and verified the downloaded v5 PDF as the same titled work; journal and arXiv metadata checked with bib. The arXiv first deposit was 2024-06-11; v5 is dated 2025-07-03, while its PDF title page and journal bib field give 2025-07-04. This is one evolving work. The HTML explicitly grants CC BY-SA 4.0 for v5; no licence is inferred from an older edition. Full text: LLM-assisted biomedical writing through excess vocabulary - Full text. Journal DOI is canonical; claims below were checked against v5.

## Who is behind it
Dmitry Kobak, Rita González-Márquez and Jan Lause, Hertie Institute for AI in Brain Health/University of Tübingen; Emőke-Ágnes Horvát, Northwestern. Support includes DFG KO6282/2-1, Hertie Foundation, IMPRS-IS, NSF CAREER IIS-1943506 and Dagstuhl seminar support. They introduce and assess their own excess-vocabulary method.

## Facts
- The analysis includes 15,103,888 complete English PubMed abstracts dated 2010–2024, drawn from the beginning-of-2025 baseline and filtered to 250–4,000 characters: "15 103 888 abstracts for analysis" (§4.1). Original corpus construction; not full-text articles or all PubMed records. ^f1
- The estimated lower bound for abstracts processed with LLMs in 2024 is 13.5%: "final estimate of the lower bound of LLM usage (13.5%)" (§2.2). Original excess-word analysis, averaging rare- and common-marker estimates; the unit is abstracts, not sentences, whole papers or fabricated studies. ^f2
- Authors annotated excess words while blinded to the year that produced them: "while being blinded to the year in which they were selected as excess words" (§4.4). Original method for separating stylistic from topical change; classification is still an author judgment. ^f3
- The method cannot separate direct assistance from humans adopting LLM-preferred vocabulary: "cannot distinguish word frequency increase due to direct LLM usage from word frequency increase due to people adopting LLM-preferred words" (Discussion, Interpretation and limitations). Original stated identification limit. ^f4

## Views
- Kobak and colleagues interpret abrupt excess stylistic vocabulary after ChatGPT as evidence of widespread LLM-assisted writing. They call 13.5% a lower bound because assistance without the markers goes undetected; this interpretation also depends on attributing the excess to LLM influence (Discussion). ^v1
- They warn that variation across countries, fields and journals may reflect differential editing of marker words or publication delays, rather than only adoption rates. They favor monitoring and reconsideration of scientific-writing policies, without treating detected writing assistance as misconduct (Discussion). ^v2

## Summary
This work estimates language-model influence through changes in the language of published biomedical abstracts. Instead of training a classifier on generated examples, it compares observed word frequencies with counterfactual frequencies extrapolated from earlier years. The authors examine which words show abrupt excess use and distinguish topical terms from stylistic vocabulary.

The 2010–2024 PubMed corpus contains over 15 million eligible English abstracts. Word annotations were made without knowing the year in which an excess appeared. The paper uses separate sets of rarer and common stylistic markers to estimate the minimum fraction of abstracts required to explain their observed excess, averaging the resulting estimates into a 13.5% lower bound for 2024.

The estimate concerns abstracts whose wording reflects the markers; it cannot count every use of an assistant. Authors may remove distinctive terms or use systems that do not produce them. Conversely, people may learn and use the same vocabulary without directly consulting a model. That ambiguity limits interpreting the estimated bound as a literal count of users. Differences in publication delay and editing practices also complicate comparisons between fields and countries.

This method complements Liang's mixture models but has a different unit and assumptions. Agreement that writing patterns changed does not make the numerical outputs interchangeable. Neither approach determines whether the underlying experiments occurred, whether results are correct or whether a paper was sold by a mill.

## Key numbers
- 15,103,888 English abstracts, 2010–2024, beginning-of-2025 PubMed baseline (§4.1; f1).
- Estimated 2024 abstract-level lower bound 13.5% (§2.2; f2).

## Methods and limits
Corpus-level excess vocabulary with counterfactual extrapolation; lexical influence and direct LLM use are not separable. Cleaning removes boilerplate and notice abstracts. No paper-level fraud labels, factual-accuracy audit or independent detector adjudication. The journal and preprint are versions of the same work.
