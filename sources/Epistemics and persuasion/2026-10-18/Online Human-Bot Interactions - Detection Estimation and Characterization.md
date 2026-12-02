---
type: "source"
kind: "paper"
title: "Online Human-Bot Interactions: Detection, Estimation, and Characterization"
author: ["Varol, Onur","Ferrara, Emilio","Davis, Clayton A.","Menczer, Filippo","Flammini, Alessandro"]
issued: "2017-05-03"
publisher: "Proceedings of the International AAAI Conference on Web and Social Media"
link: "http://dx.doi.org/10.1609/icwsm.v11i1.14871"
doi: "10.1609/icwsm.v11i1.14871"
arxiv: "1703.03107"
bib: "verified"
tier: 1
accessed: "2026-10-18"
areas: ["Epistemics and persuasion"]
topics: ["Social bot prevalence and detection"]
found-by: "codex-2"
written-by: "gpt-6.1-sol"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Online Human-Bot Interactions: Detection, Estimation, and Characterization

**Provenance.** Original ICWSM paper, found through the requested prevalence estimate. Read publisher PDF's data, annotations, prevalence and limitations sections. DOI verified with bib; author byline restores Clayton A. Davis's middle initial, omitted by lookup. [Publisher](https://ojs.aaai.org/index.php/ICWSM/article/view/14871); [preprint](https://arxiv.org/abs/1703.03107) is another edition of this work.

**Who is behind it.** Varol, Ferrara, Davis, Menczer and Flammini work in computational social science at Indiana University/USC and developed the bot detector. This is independent of Twitter, but detector developers evaluating their own method have an intellectual stake in its validity.

## Facts
- Estimated "between 9% and 15% of active Twitter accounts" are bots (abstract, p. 280). Original model-derived range, not a confidence interval or all-account census; observations are from 2015. ^f1
- Collection used a stream of approximately 10% of public tweets over "3 months starting in October 2015" (p. 283). English-profile-language accounts needed at least 200 lifetime tweets and 90 in the window; approximately 14 million qualified. Original sample. ^f2
- Manual labeling of 3,000 accounts used 300 per score decile; annotation agreement was moderate (Cohen's kappa 0.41, p. 283). The paper reports "3000 accounts". Original validation, not platform ground truth. ^f3

## Views
- The authors interpret older honeypot-only training as a conservative 9% estimate and newer annotations as reaching 15%, while warning that sophisticated and hybrid accounts remain difficult to label (p. 284). Confidence depends on training/definition, not just sampling noise. ^v1

## Summary
The detector combines 1,150 public content, metadata, timing and network features in supervised models. Prevalence changes with training data and accuracy-maximizing thresholds (pp. 281–284). The often-repeated 9–15% range applies to unusually active English posting accounts. Passive, low-activity and non-English accounts are not represented by that estimate; translating it into a count of all platform users would exceed the study.

## Key numbers
- 9–15% in approximately 14 million selected active accounts; three-month 2015 window; 3,000 hand annotations (f1–f3).

## Methods and limits
