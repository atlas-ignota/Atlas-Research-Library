---
type: source
kind: paper
title: "The Risk of Racial Bias in Hate Speech Detection"
author: ["Sap, Maarten","Card, Dallas","Gabriel, Saadia","Choi, Yejin","Smith, Noah A."]
issued: 2019
publisher: "Proceedings of the 57th Annual Meeting of the Association for Computational Linguistics"
link: "http://dx.doi.org/10.18653/v1/P19-1163"
doi: "10.18653/v1/p19-1163"
accessed: 2026-10-12
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Automated content moderation and harm labelling","Moderation labels, disagreement and benchmark validity"]
found-by: "codex-1 (importer; draft discovered by dot)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# The Risk of Racial Bias in Hate Speech Detection

**Provenance.** A dot draft imported by codex-1 after checking two quoted claims against the primary source on 2026-10-12. The checked edition and reading limits are below. Fulltext check 2026-10-12: both quotes and their page locations confirmed against the ACL Anthology PDF; facts f3 and f4 added; the licence (CC BY 4.0) is taken from the ACL Anthology's statement for post-2016 papers, as bib returned none. Full text: The Risk of Racial Bias in Hate Speech Detection - Full text.

**Who is behind it.** University of Washington, CMU and Allen Institute researchers; explicit concern about dialect-related harms. Funding: "in part supported by NSF grant IIS-1714566" (Acknowledgments, p. 1672).

## Facts

- AAE is used as a race proxy; its dialect detector rests on geolocated tweets and census data, not confirmed individual identities. "common among, but not unique to" (§2, p. 1669). As of 2019 study; Original source's statement or analysis. [Source](https://aclanthology.org/P19-1163/). ^f1

- Davidson-corpus-trained model's offensive false-positive rate is 46.3% for AAE versus 9.0% for White-aligned examples. "per-class rates of false positives" (Figure 2, p. 1670). As of 2019 study; Original source's statement or analysis. [Source](https://aclanthology.org/P19-1163/). ^f2

- Inferred AAE dialect correlates with the "offensive" label in DWMW17 (r = 0.42) and the "abusive" label in FDCL18 (r = 0.35) (Table 1 and §3.1, pp. 1669–1670). [Source](https://aclanthology.org/P19-1163/). ^f3

- In an MTurk experiment on 1,351 tweets, priming annotators with dialect or likely race lowered the mean "offensive to anyone" rating of AAE tweets from 0.55 (control) to 0.44 in both priming conditions (§4, p. 1671). The worker pool was 75% self-reported White. [Source](https://aclanthology.org/P19-1163/). ^f4

## Views

- Sap, Card, Gabriel, Choi, Smith attribute disparities partly to annotation insensitivity and encourage dialect/context awareness (Abstract, p. 1668; Conclusion, p. 1672). Confidence is not quantified in the checked passages. ^v1

## Summary

Historical classifier labels and errors differ across dialect groups. These disparities warrant context-sensitive auditing; dialect predictions do not establish a writer's race.

This short ACL 2019 paper argues that hate speech datasets carry racial bias because annotators do not account for dialect, and that models trained on them pass the bias on. The authors use African American English (AAE), inferred by a lexical topic model (Blodgett et al., 2016), as a proxy for race, and note that AAE is "common among, but not unique to" African Americans.

First, in two widely used crowdsourced Twitter corpora (DWMW17, about 25K tweets; FDCL18, about 100K), the probability that a tweet is AAE correlates with the "offensive" and "abusive" labels. Second, simple BiLSTM-attention classifiers trained on those corpora have much higher false-positive rates on AAE tweets: the DWMW17 model marks almost half of non-offensive AAE tweets as offensive, against 9% for White-aligned tweets. Applied to two outside corpora, the models label AAE tweets more than twice as often as offensive or abusive, and tweets by self-identified African American users 1.5 times as often as offensive. An appendix finds similar correlations in Perspective API toxicity scores and in a third dataset (WH16), though that dataset's sampling is heavily skewed.

Third, a small MTurk experiment shows that telling annotators a tweet's dialect, or the author's likely race, makes them significantly less likely to rate AAE tweets as offensive to anyone; race priming also lowered ratings of offensiveness to the annotators themselves. The authors conclude that text alone does not decide offensiveness. They call for attention to dialect and speaker identity when building and labelling toxic-language datasets. The paper is an early demonstration that "neutral" toxicity labels can encode dialect bias. It concerns 2019-era classifiers and datasets, not current moderation systems.

## Key numbers

- Davidson-corpus-trained model's offensive false-positive rate is 46.3% for AAE versus 9.0% for White-aligned examples. (Figure 2, p. 1670).
- Correlation of inferred AAE with labels: offensive r = 0.42 (DWMW17), abusive r = 0.35 (FDCL18) (Table 1, p. 1669).
- On DEMOGRAPHIC16, AAE tweets "more than twice as likely" to be labelled offensive or abusive; on USERLEVELRACE18, tweets by African American authors 1.5 times more likely to be labelled offensive (§3.2, p. 1671).
- Priming: mean offensive-to-anyone rating 0.55 (control) versus 0.44 (dialect) and 0.44 (race); 1,351 tweets, five annotations each (§4, p. 1671).
- Annotator agreement: 76% pairwise, κ = 0.48 (offensive to anyone); 74%, κ = 0.30 (offensive to self) (§4, p. 1671).

## Methods and limits

Proxy dialect assignment and false positives against existing annotations; errors are not observed platform removals.

Race is not observed for most tweets: dialect comes from a lexical model trained on geolocated tweets and census data, and only USERLEVELRACE18 has self-reported race. The analysis assumes a priori that the average tweet is not more toxic in one dialect (footnote 5, p. 1670). The classifiers are simple 2019 BiLSTM models, and the bias measures are false-positive rates against the datasets' own crowd labels, which are themselves the object of criticism. The priming experiment is small, its worker pool was 75% White, and the authors flag social-desirability effects (p. 1671). The WH16 replication is weak because a few users wrote most of its racist and sexist tweets (§A.3, p. 1676).

## Reading boundary and import check

Read PDF title/affiliations, §2 and Figure 2/results; controlled-annotation study/data/code not audited. On 2026-10-12 the whole paper (pp. 1668–1678, with appendix and the annotation study) was read for the full text; data and code were not audited.

Two draft facts were rechecked; other draft claims were omitted. Bibliographic and retraction checks done 2026-10-12: bib verified, not retracted.

## Versions and references

DOI record: [10.18653/v1/P19-1163](https://doi.org/10.18653/v1/P19-1163). Multiple editions were not assumed to have identical results.
