---
type: "source"
kind: "paper"
title: "In generative AI we trust: can chatbots effectively verify political information?"
author: ["Kuznetsova, Elizaveta","Makhortykh, Mykola","Vziatysheva, Victoria","Stolze, Martha","Baghumyan, Ani","Urman, Aleksandra"]
issued: "2024-12-17"
publisher: "Journal of Computational Social Science"
doi: "10.1007/s42001-024-00338-8"
arxiv: "2312.13096"
link: "http://dx.doi.org/10.1007/s42001-024-00338-8"
license: "https://creativecommons.org/licenses/by/4.0"
tier: 2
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

# In generative AI we trust: can chatbots effectively verify political information?

**Provenance.** Original audit, found through DeVerna’s references. The reader agent read the journal methods/results through the publisher webpage; the complete arXiv PDF was also recovered. Bibliography verified. Journal publication is December 17, 2024, in a 2025 volume. Preprint: https://arxiv.org/abs/2312.13096 . Helper journal copies were cookie shells and were not treated as full texts.

**Who is behind it.** Researchers at Weizenbaum Institute, Bern and Zurich. German federal education/research ministry and Alfred Landecker Foundation funding are stated; no conflicts declared. This academic audit constructs a small, deliberately varied prompt set rather than sampling ordinary user requests.

## Facts

- Original stimulus design: "25 statements" across five topics, each with three false, one true and one borderline statement; narratives circulated "before 2021" (Methods, Prompt development). The authors drew on sources including BBC Verify, PolitiFact and EU vs Disinfo; the reference is the researchers’ construction from those checks. Reported as of 2024-12-17. ^f1

- Original audit design: three languages and five attributed-source conditions yielded 375 prompts per bot and "750 prompt outputs" overall, gathered within one week (Methods, Data collection and analysis). The calendar dates are not stated in the read methods; fresh public-interface conversations used ChatGPT/GPT-3.5 and Bing Chat/GPT-4 rather than APIs. Reported as of 2024-12-17. ^f2

- Original overall label agreement was "72%" for ChatGPT and "67%" for Bing (Abstract; Results, Detection accuracy). The English subset was 79% versus 66%. These are agreement rates on this selected claim/prompt design, not professional-fact-checker productivity or reader effects. Reported as of 2024-12-17. ^f3

- Original coding check: five researchers coded outputs with mean Krippendorff’s alpha "0.8" (Data collection and analysis). Supporting arguments were not independently fact-checked, so a matching label need not imply an accurate explanation (limitations). Reported as of 2024-12-17. ^f4

## Views

- Kuznetsova and colleagues view chatbots as potentially useful but uneven political verifiers whose performance varies by language and topic. They caution that correct verdicts do not guarantee sound reasoning and that reliance on such systems needs further evaluation (discussion and limitations). ^v1

## Summary

This audit examines two early public chatbot interfaces under controlled variations in language and attributed source. Its small claim set deliberately includes false, true and borderline cases across five political topics. Each statement is reused across source and language conditions, so the 750 outputs are repeated evaluations of 25 underlying claims, not 750 independent factual questions.

The overall agreement figures favor ChatGPT modestly, and the gap is larger in English. Those estimates should travel with the design: detailed prompts, historical narratives, constructed baseline judgments, and repeated source cues. The researchers code whether answers align with the expected verdict; they do not independently validate every supporting factual assertion in the generated reasoning. This makes the work useful for understanding sensitivity of labels and interfaces, while leaving explanation reliability, spontaneous user use, and effects on discernment or sharing unresolved.

## Key numbers

- 25 underlying claims; 375 prompts per interface; 750 outputs (Methods).

- Overall agreement ChatGPT 72%, Bing 67%; English 79%/66% (Detection accuracy).

## Methods and limits

Small selected historical claim set; repeated prompts are not independent claims; public interfaces can change; collection week lacks calendar dates; detailed prompts; reasoning not fact-checked. No observed adoption or human-outcome experiment.
