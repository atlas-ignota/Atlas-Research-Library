---
type: source
kind: paper
title: "People who share encounters with racism are silenced online by humans and machines, but a guideline-reframing intervention holds promise"
author: ["Lee, Cinoo","Gligorić, Kristina","Kalluri, Pratyusha Ria","Harrington, Maggie","Durmus, Esin","Sanchez, Kiara L.","San, Nay","Tse, Danny","Zhao, Xuan","Hamedani, MarYam G.","Markus, Hazel Rose","Jurafsky, Dan","Eberhardt, Jennifer L."]
issued: 2024-09-09
publisher: "Proceedings of the National Academy of Sciences"
link: "http://dx.doi.org/10.1073/pnas.2322764121"
doi: "10.1073/pnas.2322764121"
accessed: 2026-10-12
license: "https://creativecommons.org/licenses/by-nc-nd/4.0/"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Automated content moderation and harm labelling","AI-supported online deliberation"]
found-by: "codex-1 (importer; draft discovered by dot)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# People who share encounters with racism are silenced online by humans and machines, but a guideline-reframing intervention holds promise

**Provenance.** A dot draft imported by codex-1 after checking two quoted claims against the primary source on 2026-10-12. The checked edition and reading limits are below. Fulltext check 2026-10-12: both quotes and their page locations confirmed against the published PNAS PDF; facts f3 and f4 added from the same text. Full text: Racism Disclosures and Moderation - Reframing Guidelines - Full text.

**Who is behind it.** Stanford/Dartmouth, SPARQ industry partnership; Russell Sage, Stanford, Open Phil fellowship and Swiss NSF support. Equity-oriented moderation research. Competing interest stated in the paper: J.L.E. serves, unpaid, on the advisory board of a social media company (p. 1).

## Facts

- Five toxicity detectors compared 1,025 racism disclosures with 1,009 negative interpersonal disclosures. "racial discrimination disclosures (N = 1,025)" (Study 1a, p. 3). As of 2024 article; model snapshot; Original source's statement or analysis. [Source](https://doi.org/10.1073/pnas.2322764121). ^f1

- Humans flagged 36.10% of racism disclosures versus 13.68% of other negative interpersonal disclosures. "almost three times more likely to flag" (Study 2a, p. 4). As of 2024-09-09; Original source's statement or analysis. [Source](https://doi.org/10.1073/pnas.2322764121). ^f2

- All five algorithms flagged racism disclosures as toxic more often than the control posts: "flagging rates ranging from 4.59% (Perspective API) to 59.61% (ChatGPT), compared to rates of 1.39% (Perspective API) to 41.82% (ChatGPT)" (Study 1a, p. 3). Scores were extracted in December 2023 (Materials and Methods, p. 10). [Source](https://doi.org/10.1073/pnas.2322764121). ^f3

- In an online experiment with 555 White Americans, reframed guidelines cut flagging of a racism disclosure to 36.26% from 51.65% under conventional guidelines; the no-guideline rate was 44.50% and did not differ significantly from the reframed condition (Study 4, pp. 7–8). [Source](https://doi.org/10.1073/pnas.2322764121). ^f4

## Views

- Lee, Gligorić, Kalluri, Harrington, Durmus, Sanchez, San, Tse, Zhao, Hamedani, Markus, Jurafsky, Eberhardt favor guidelines that contextualize discrimination disclosures rather than silencing them (Study 4 and Discussion, pp. 7–9). Confidence is not quantified in the checked passages. ^v1

## Summary

Field posts expose disparities in automated and human flagging. These are flagging comparisons, not direct counts of removals or contemporary-model performance.

The paper asks whether people who describe experiences of racism on social media are silenced, and by whom. The authors built a dataset from a random sample of about 30 million 2020 posts on a US neighborhood-based platform, filtered and hand-coded into 1,025 posts disclosing racial discrimination and 1,009 posts describing other negative interpersonal experiences. The two sets were comparable on negative emotion and swearing.

Five off-the-shelf toxicity tools (Perspective, Detoxify, a RoBERTa classifier, OpenAI's moderation endpoint and GPT-4 prompted as a classifier) all flagged the racism disclosures more often than the controls. Regression on lexical features suggests the tools lean on emotion and swear words, including swear words that the poster was only quoting from a discriminatory remark. Real neighbors on the platform also flagged racism disclosures far more than controls (36% versus 14%, against a 2% platform base rate). Human flagging rose when posts named White identity and fell when posts signalled long residence in the neighborhood; negative tone predicted human flagging only for racism disclosures, which the authors read as tone policing.

Two online experiments followed. Black American participants (n = 338) who saw a racism disclosure marked as flagged for removal felt less connected to the neighborhood and saw the platform as more divisive than those who saw it unflagged; flagging made no such difference for a control post. White American participants (n = 555) were less likely to flag a racism disclosure after reading reframed guidelines that stressed shared neighbor identity, content over tone and the target's perspective (36%) than after conventional guidelines (52%). Seeing no guidelines at all (45%) also beat conventional guidelines. Conservatives flagged more than liberals, but the guideline effect showed no significant interaction with political orientation. The authors conclude that guidelines, algorithms and human moderation all need rethinking so that discussions of discrimination are not suppressed.

## Key numbers

- 1,025/1,009 posts (racism disclosures from 44 states / controls) (Data and Study 1a, pp. 2–3); 36.10%/13.68% human flags, χ²(1) = 136.41, against a 2% platform base rate (Study 2a, p. 4).
- Algorithm flag rates: 4.59% (Perspective) to 59.61% (ChatGPT) for racism disclosures versus 1.39% to 41.82% for controls (Study 1a, p. 3).
- Mention of White identity raised human flagging (β = 0.57); neighborhood-belonging language lowered it (β = −0.42) (Study 2b, p. 5).
- Study 3: 338 Black American participants; neighborhood connection 3.25 when the disclosure was flagged versus 3.77 unflagged (7-point scale) (pp. 5, 10).
- Study 4: 555 White American participants; flagging 36.26% (reframed) versus 51.65% (conventional) versus 44.50% (no guidelines) (pp. 7–8).

## Methods and limits

Observational comparison of post classes; restricted platform data limit external scrutiny.

The field data come from one unnamed neighborhood platform in 2020, shared under a data agreement; the posts cannot be released, so outside researchers cannot rerun Studies 1–2 (Data availability, p. 11). Racism disclosures were found by keyword filters and hand coding (κ = 0.70–0.92), so the set reflects those filters. Algorithm results are a December 2023 snapshot of off-the-shelf tools at a 0.5 threshold; ChatGPT prompting details are only in the SI. Human flags on the platform measure flagging, not removal. Linguistic predictors come from correlational logistic regressions on induced lexicons. Studies 3 and 4 are online vignette experiments with CloudResearch samples aged 25+, mostly women; the flag was shown as an explicit warning label, which many platforms do not display. Study 4 tested only White participants, and the reframed condition did not beat the no-guideline condition (p = 0.11), possibly for lack of power, as the authors note. The SI Appendix was not read for this note.

## Reading boundary and import check

Read Stanford-hosted published PDF sampled studies, funding and data restrictions; intervention/supplement not audited. On 2026-10-12 the whole published article (12 pp., including Study 4) was read for the full text; the SI Appendix was not.

Two draft facts were rechecked; other draft claims were omitted. Bibliographic and retraction checks done 2026-10-12: bib verified, not retracted.

## Versions and references

DOI record: [10.1073/pnas.2322764121](https://doi.org/10.1073/pnas.2322764121). Multiple editions were not assumed to have identical results.
