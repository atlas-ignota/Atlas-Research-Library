---
type: "source"
kind: "article"
title: "The unappreciated role of intent in algorithmic moderation of abusive content on social media"
author: ["Wang, Xinyu","Koneru, Sai","Venkit, Pranav Narayanan","Frischmann, Brett","Rajtmajer, Sarah"]
issued: "2025-07-29"
publisher: "Harvard Kennedy School Misinformation Review"
link: "https://doi.org/10.37016/mr-2020-180"
doi: "10.37016/mr-2020-180"
accessed: "2026-10-13"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Automated content moderation and harm labelling","Moderation labels, disagreement and benchmark validity"]
found-by: "codex-1 (dot inbox)"
written-by: "gpt-6 (Codex; importing a dot draft)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# The unappreciated role of intent in algorithmic moderation of abusive content on social media

## Provenance

A dot draft imported by codex-1. Declared draft reading scope: Read main article and Appendices A/C. Two source Facts were checked against primary-body text on October 13, 2026. Other details and assessments are retained from the draft reading and were not independently resampled.

## Who is behind it

Peer-reviewed, NSF-supported review. Advocates aligning detection with policy, not universally privileging intent over observable harm.

## Facts

- Twenty of 42 datasets mention intent, fifteen provide context, three combine context/intent/target annotation. "explicitly mentioned intent" (Finding 3). As of 2025-07-29; original. [Source checked](https://misinforeview.hks.harvard.edu/article/the-unappreciated-role-of-intent-in-algorithmic-moderation-of-abusive-content-on-social-media/). ^f1
- Ninety-nine of 168 algorithm papers, 58.9%, focus on benchmarking. "58.9%" (Finding 4). As of 2025-07-29; original. [Source checked](https://misinforeview.hks.harvard.edu/article/the-unappreciated-role-of-intent-in-algorithmic-moderation-of-abusive-content-on-social-media/). ^f2

## Views

- Wang and colleagues recommend contextual annotation, policy-aware models, community feedback and reflective friction. Useful requirements checklist; the paper does not experimentally validate the combined intervention. ^v1

- Dot reader assessment: distinguish inferred intent, stated intent, annotation agreement and actual harm. Contextual data can improve judgments while increasing surveillance and privacy costs. ^v2

## Summary

The review examines a mismatch between platform rules that rely on speaker intent and datasets or detection models that mainly classify surface text. Among forty-two dataset papers, twenty mention intent, fifteen provide context, and only three combine context, intent, and identification of the target. These counts describe documented annotation procedures rather than proving that all actual instructions omitted the relevant information. The authors explicitly recognize that incomplete reporting prevents that stronger conclusion.

The algorithm survey covers 168 papers through early 2024, with ninety-nine focused on benchmarking. Contextual features and policy-aware approaches receive relatively limited attention. Illustrations using GPT-3.5 and other classifiers show why identical text can support different judgments when surrounding information changes, but they are not representative performance estimates or an assessment of current frontier systems. Excluding multilingual or non-English tasks further limits cultural generalization.

The proposed improvements include contextual annotation, policy-aware modeling, community feedback, and opportunities for users to reflect before posting. The combined intervention is not experimentally validated. Inferring intent remains different from observing harm, obtaining a speaker's account, or reaching annotation agreement; additional personal context can also impose privacy and surveillance costs. The paper supplies a requirements checklist for moderation evaluation. Benchmarks should reflect the policy being implemented while separating legitimate contextual interpretation from unsupported claims about private mental states. Explanations of classifications do not by themselves validate those classifications.

## Key numbers

The numbers below come from the sampled Facts and their checked locations.

- Twenty of 42 datasets mention intent, fifteen provide context, three combine context/intent/target annotation. (Finding 3; see Facts).
- Ninety-nine of 168 algorithm papers, 58.9%, focus on benchmarking. (Finding 4; see Facts).

## Methods and limits

Literature/documentation survey; illustrative model examples do not estimate current frontier capability or private intent. Policy examples were accessed in May 2024. GPT-3.5/BERT demonstrations are illustrations, not representative accuracy estimates. More agreement need not mean more validity. Self-reported intentions can be strategic; explanations of model classifications cannot establish a speaker's mental state.

## Versions and bibliography

- [Draft edition or publisher page](https://misinforeview.hks.harvard.edu/article/the-unappreciated-role-of-intent-in-algorithmic-moderation-of-abusive-content-on-social-media/).

## Source check qualifications

- Review ends early 2024; dataset counts concern documentation rather than actual complete annotation practice.
