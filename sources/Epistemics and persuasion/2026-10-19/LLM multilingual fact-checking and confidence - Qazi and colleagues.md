---
type: "source"
kind: "paper"
title: "Large language models show Dunning-Kruger-like effects in multilingual fact-checking"
author: ["Qazi, Ihsan Ayyub","Khan, Zohaib","Ghani, Abdullah","Raza, Agha Ali","Qazi, Zafar Ayyub","Sajjad, Wassay","Ali, Ayesha","Javaid, Asher","Sohail, Muhammad Abdullah","Azeemi, Abdul Hameed"]
issued: "2026-02-25"
publisher: "Scientific Reports"
doi: "10.1038/s41598-026-39046-w"
arxiv: "2509.08803"
link: "http://dx.doi.org/10.1038/s41598-026-39046-w"
license: "https://creativecommons.org/licenses/by-nc-nd/4.0"
tier: 1
bib: "verified"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["AI-assisted fact-checking: performance and deployment"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Large language models show Dunning-Kruger-like effects in multilingual fact-checking

**Provenance.** Primary benchmark found through newer Grok studies’ citations. Journal and arXiv bibliographies verified. The journal helper returned a cookie page; substantive reading uses arXiv v1, Scaling Truth: The Confidence Paradox in AI Fact-Checking (September 10, 2025), HTML and PDF. Facts below are expressly about that preprint edition, not an assertion that every result is unchanged in the journal version.

**Who is behind it.** The byline identifies a multi-author research team, with LUMS affiliations visible in the preprint. It evaluates multiple vendors rather than a product of its own. Funding/conflict details were not established from the passages read. The Dunning–Kruger analogy is the authors’ interpretation of a performance/abstention pattern, not evidence of a model’s human-like self-awareness.

## Facts

- Original preprint dataset: "2,967 false and 2,033 true claims", 5,000 total, from 174 professional fact-check publishers in 47 languages, spanning March 2009–June 2023 (§2.1). Intermediate professional ratings were excluded; this is a selected binary reference. Reported as of 2025-09-10 (preprint v1). ^f1

- Original model evaluation compares nine LLMs, three conversational prompts and a structured fact-checking prompt; o1-preview receives only the structured prompt (§2.1–2.2). The limitations specify evaluation "without external augmentation" (§3); this is not an audit of search-enabled public Grok answers. Reported as of 2025-09-10 (preprint v1). ^f2

- Original structured-prompt result: o1-preview has "selective accuracy (84%)" and "certainty rate (72%)" (§2.3, accompanying Fig. 4 discussion in HTML). Selective accuracy includes only definitive true/false answers; certainty rate is the fraction answered definitively, not a confidence probability. The separately reported abstention-friendly score is 88%. Reported as of 2025-09-10 (preprint v1). ^f3

## Views

- Qazi and colleagues argue that more capable models often withhold judgment more appropriately, while smaller models can be more definitive and less correct. They also identify geographic and linguistic performance disparities and caution against reading a single global score as equitable reliability (§§2.3–3). ^v1

## Summary

The preprint broadens professional-reference fact-checking beyond English PolitiFact claims. It gathers binary-labeled claims from many fact-check publishers and evaluates several models under both ordinary conversational requests and a more structured checking prompt. It reports both correctness among definitive answers and how often models decline to decide. These metrics expose a tradeoff hidden by an unqualified accuracy headline: a model can look highly accurate on the subset it answers while leaving many claims unresolved.

The structured-prompt o1-preview result illustrates this distinction: 84% selective accuracy accompanies 72% definitive coverage, while a separate abstention-friendly score reaches 88%. Those numbers cannot be compared directly with six-label exact accuracy or with a public chatbot’s live verification rate. Publisher selection, discarded intermediate ratings, language mix and claim age all shape the test. The study does not establish the correctness of present Grok replies, their adoption frequency, or any effect on human discernment. The retained preprint and later renamed journal article are versions of one work.

## Key numbers

- 5,000 claims; 174 publishers; 47 languages; 2,967 false/2,033 true (§2.1).

- o1-preview: 84% selective accuracy, 72% definitive coverage, 88% abstention-friendly score (§2.3).

## Methods and limits

Facts refer to arXiv v1; journal body was not recovered. Binary professional-label mapping excludes ambiguous cases; old claims can overlap training material; different prompts/model coverage; no external retrieval. Accuracy, abstention and geographic coverage are separate endpoints. HTML and PDF section numbering around the o1 discussion should be checked before comparing to the final journal edition.
