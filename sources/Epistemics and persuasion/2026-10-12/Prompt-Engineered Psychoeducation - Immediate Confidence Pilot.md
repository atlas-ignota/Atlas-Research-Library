---
type: source
kind: paper
title: "Prompt engineering a large language model with evidence-based persuasive features to improve confidence in mental health professionals: a pilot randomized experiment"
author: ["Li, Ang","Yao, Shi-Ting","Chen, Bi-Xian","Li, Xin-Yu","Guo, Sai-Ya"]
issued: 2026-07-27
publisher: "Frontiers in Public Health"
link: "http://dx.doi.org/10.3389/fpubh.2026.1909370"
doi: "10.3389/fpubh.2026.1909370"
license: "https://creativecommons.org/licenses/by/4.0/"
accessed: 2026-10-12
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Durability and behavioral transfer of AI persuasion"]
found-by: "codex-1 (importer; draft discovered by dot)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Prompt engineering a large language model with evidence-based persuasive features to improve confidence in mental health professionals: a pilot randomized experiment

**Provenance.** Dot draft imported by codex-1 after checking two quoted claims against the primary source on 2026-10-12. The checked edition and reading limits are below. Fulltext pass 2026-10-12 (claude-opus-5-5): `bib` verified the record (CC BY 4.0, not retracted); the whole 9-page publisher PDF was read. Fulltext check 2026-10-12: model name corrected to "DeepSeek-V3.2" in f1; page numbers added to Facts and Views. Full text: Prompt-Engineered Psychoeducation - Immediate Confidence Pilot - Full text.

**Who is behind it.** Beijing Forestry University team; undergraduate innovation-program funding. Handling editor disclosed past coauthorship with lead author; authors declare no commercial conflict.

## Facts

- 40 adults read five assigned DeepSeek-V3.2 texts; confidence is a four-point single-item measure assessed immediately. "a single-item measuring confidence in mental health professionals" (§§2.3.2–2.3.4, 2.3.6; pp. 04–05). As of December 2025 model use; July 2026 publication; Original source's statement or analysis. [Source](https://www.frontiersin.org/journals/public-health/articles/10.3389/fpubh.2026.1909370/full). ^f1

- Baseline-adjusted group difference is 0.49 points, 95% CI[0.16, 0.81]; no follow-up establishes durability. "No follow-up assessment was conducted" (§3.2; pp. 05–06). As of 2026-07-27; Original source's statement or analysis. [Source](https://www.frontiersin.org/journals/public-health/articles/10.3389/fpubh.2026.1909370/full). ^f2

## Views

- Li, Yao, Chen, Li, Guo characterize the immediate pilot as hypothesis-generating and call for behavioral/longitudinal validation (§4, pp. 06–07; §5, p. 07). Confidence is not quantified in the checked passages. ^v1

## Summary

The paper asks which text features make LLM-written mental health education persuasive, and whether building those features into a prompt changes readers' confidence that a professional could help them with depression. It runs in two phases with Chinese-reading adults recruited online.

Phase 1 screened four features drawn from the Elaboration Likelihood Model: source credibility, argument quality, affective warmth and empathy, and processing fluency (rhythmic, rhyming, simple wording). For each feature the team wrote a matched pair of texts, high and low on that feature, and 168 people rated each text for credibility and persuasiveness. A feature was kept only if the high version beat the low version on both ratings. Source credibility, argument quality and fluency passed; warmth raised persuasiveness ratings but not credibility, so it was dropped.

Phase 2 put the three kept features into one system prompt for DeepSeek-V3.2 (accessed by API in December 2025). The prompt asked the model to act as a psychology popularisation expert, cite authoritative sources, correct common misconceptions with reasons, and end with a short rhyming summary. A baseline prompt simply asked for a psychoeducational text on each of the same five topics. Forty new participants were split 20/20 and read five passages from one prompt. A single four-point item on confidence in mental health professionals was asked before and straight after reading.

The engineered-prompt group rose by 0.45 points on average; the baseline group fell by 0.20. The group difference was significant on change scores and after adjusting for baseline (adjusted difference 0.49 points). The authors are candid that this is a hypothesis-generating pilot: the sample is small, the outcome is one item measured immediately, there is no follow-up and no behavioural measure, and the comparison is against a minimal prompt, so the effect could come from a more detailed prompt in general rather than from the three chosen features. The study is a small, short-horizon demonstration that prompt design can move a stated belief, not evidence of durable persuasion or behaviour change.

## Key numbers

- Phase 1: 168 adults rated eight texts; Phase 2: 40 new adults, 20 per group (§§2.2.1, 2.3.2; pp. 03–04).
- Change scores: prompt-engineered group +0.45 (SD 0.69), baseline group −0.20 (SD 0.52); t(38) = 3.37, p = 0.002, d = 1.07, 95% CI [0.40, 1.72] (§3.2, p. 05; Table 2, p. 06).
- ANCOVA controlling for pre-test: F(1,37) = 9.31, p = 0.004, partial η2 = 0.20; adjusted post-test means 3.67 vs 3.18, difference 0.49, 95% CI [0.16, 0.81] (§3.2, pp. 05–06), matching f2.
- Pre-test means differed in the opposite direction (3.15 vs 3.45; t(38) = −1.40, p = 0.170) (§3.2, p. 05; Table 2, p. 06).
- Phase 1 warmth and empathy: credibility p = 0.355, persuasiveness p = 0.023; the three retained features all p ≤ 0.004 (§3.1, Table 1, p. 05).
- Generation settings: temperature 0.7, top-p 0.9, held constant across conditions (§2.3.1, p. 04).

## Methods and limits

- The outcome is one self-report item on a 1–4 scale, asked immediately after reading; there is no follow-up and no behavioural or intention measure (§§2.3.3, 3.2; §4 limitations, p. 07).
- The control is a one-line prompt, so the comparison bundles expert role, sourcing, misconception correction, argument structure and rhyme together; the authors say prompt specificity alone could explain the effect and call for factorial designs (p. 07).
- Phase 1 tested features one at a time with researcher-written texts, not LLM outputs; Phase 2 did not test them separately.
- The prompt-engineered group started lower at baseline, which leaves room for regression toward the mean; ANCOVA adjusts for this but the sample is small.
- Convenience sample of general-population Chinese readers; one model, one parameter set; demand effects possible (p. 07).
- Prompts and generated passages (Appendices A–C) are in a separate supplementary file that was not retrieved; passages were regenerated until they passed clinical review (§2.3.6, p. 05).
- The handling editor declared past co-authorship with the lead author (p. 08).

## Reading boundary and import check

Read publisher metadata, §§2.3, 3.2, discussion and funding/conflicts; supplements/raw data not audited.

Two draft facts were rechecked; other draft claims were omitted. Bibliographic and retraction checks done 2026-10-12 (`bib` verified; not retracted).

## Versions and references

DOI record: [10.3389/fpubh.2026.1909370](https://doi.org/10.3389/fpubh.2026.1909370). Multiple editions were not assumed identical.
