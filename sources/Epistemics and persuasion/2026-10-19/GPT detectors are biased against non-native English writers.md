---
type: source
kind: paper
title: GPT detectors are biased against non-native English writers
author:
  - Liang, Weixin
  - Yuksekgonul, Mert
  - Mao, Yining
  - Wu, Eric
  - Zou, James
issued: 2023
publisher: Patterns
link: http://dx.doi.org/10.1016/j.patter.2023.100779
doi: 10.1016/j.patter.2023.100779
arxiv: "2304.02819"
license: https://creativecommons.org/licenses/by-nc-nd/4.0/
tier: 1
bib: verified
accessed: 2026-10-19
areas:
  - Epistemics and persuasion
topics: ["AI text detector evaluation and deployment"]
found-by: codex-1
written-by: gpt-6
retracted: false
status: unreviewed
standing: noncanonical
---

# GPT detectors are biased against non-native English writers

**Provenance.** Read the published Patterns opinion/summary through Europe PMC's publisher JATS (PMC10382961), plus the nine-page arXiv v3 empirical paper dated 10 July 2023. Found by targeted Liang search. Journal DOI verified by bib, which prints July 2023 and a text-mining licence; the actual published JATS explicitly grants CC BY-NC-ND 4.0. The preprint is the same work, not an independent replication. Full text archives the licensed journal edition: GPT detectors are biased against non-native English writers - Full text.

**Who is behind it.** Stanford computer-science/electrical-engineering/biomedical-data-science researchers led by James Zou. The journal includes author expertise in trustworthy AI, NLP and statistically rigorous machine learning. Zou acknowledges NSF, NIH, Silicon Valley Foundation and Chan-Zuckerberg Initiative support; the authors declare no competing interests. This is an outside detector test, with a strong cautionary stance on educational deployment.

## Facts

- The journal reports "91 TOEFL" essays from a Chinese forum and "88 US eighth-grade essays" from the Hewlett Foundation ASAP dataset (section GPT detectors exhibit bias against non-native English authors). Original experiment; as of March 2023 detector access. The preprint says TOEFL examples date to 2020 or earlier. This is a particular essay comparison, not a representative sample of all non-native speakers. ^f1
- Seven detectors averaged "61.3%" false positives on the 91 human TOEFL essays; "19.8%" were flagged unanimously and "97.8%" by at least one detector (same journal section). As of the March 2023 snapshots; original measurements. These are respectively the average across detectors, intersection and union, not one detector with 97.8% FPR. Native eighth-grade essays were much less often flagged. ^f2
- The empirical preprint gives "61.22%" and a native-essay average of "5.19%" (arXiv v3 p. 2, Results). As of the same experimental family; original measurements. Preserve its edition rather than silently replacing the journal's 61.3% with extra decimal places. ^f3
- After vocabulary enrichment, the journal's TOEFL average falls from 61.3% to "11.6%"; its "49.7%" decrease is 49.7 percentage points, not a relative reduction (Mitigating bias section). The arXiv v3 p. 2 instead reports 61.22% to 11.77%, a 49.45-point difference. These edited passages now contain AI intervention, so this endpoint is a detector-output change under rewriting, not human-only FPR ground truth. ^f4
- The tested products were Originality.AI, AI Writing Check/Quill, Sapling, OpenAI's Hugging Face GPT-2 detector, Crossplag, GPTZero and ZeroGPT, accessed "March 15, 2023" (arXiv v3 p. 8, Materials and Methods). GPT-3.5 generation used its March 14 version (p. 9). Turnitin and Pangram were not tested. ^f5
- The evasion experiment generated 31 valid Common App essays after filtering refusals and 145 scientific abstracts from Stanford CS224n titles; abstracts were prompted at "about 120 words" (arXiv v3 pp. 2, 8–9). Essay/TOEFL observed length distributions are not reported in the read methods. The journal reports sharply lower detection after literary/technical self-editing but does not provide a single universal FNR (Bypassing section; Figure 2). ^f6

## Views

- Liang and colleagues attribute the observed bias partly to limited lexical variation and low perplexity, supported by vocabulary interventions and a separate ICLR abstract analysis. They caution against using these detectors to assess non-native students and recommend diverse, intended-domain evaluation (journal Discussion). These mechanisms and recommendations are author interpretations, not evidence that every detector architecture or later version necessarily shares the measured bias. ^v1

## Summary

This study is the main empirical source for the claim that AI-text detection can disproportionately accuse non-native English writers. Its strongest direct observation compares two specific human essay collections: 91 Chinese-forum TOEFL examples versus 88 US eighth-grade ASAP essays. Seven March 2023 products flag the TOEFL texts much more frequently. The journal's 61.3% is a mean over detectors, while its 97.8% means that at least one detector flags a text; conflating them substantially exaggerates any individual product's measured rate.

Vocabulary changes also shift detector outputs. Enriching TOEFL language lowers flags, while simplifying native essays raises them. Separate GPT-3.5 experiments show that self-editing makes generated admission essays and scientific abstracts harder to detect. These interventions support sensitivity to linguistic style; they do not make edited texts purely human or establish all future detectors' performance. The preprint and journal provide slightly different numerical summaries, recorded separately above.

## Key numbers

- 91 TOEFL / 88 native eighth-grade essays; seven detectors (f1–f2).
- Journal mean TOEFL FPR 61.3%; union 97.8%; unanimous 19.8% (f2).
- 31 generated admission essays and 145 generated abstracts, with abstracts prompted at roughly 120 words (f6).

## Methods and limits

- Small, non-matched corpora confound language background with age, writing task and source selection. No universal non-native-speaker rate follows.
- Most tested backbones were GPT-2-era; the preprint explicitly calls this a pilot and asks for larger/diverse studies and newer-model tests (arXiv v3 p. 3).
- Use the exact March 2023 tools and edition; this is not a direct test of Turnitin, Pangram or June 2026 GPTZero/Originality models.
