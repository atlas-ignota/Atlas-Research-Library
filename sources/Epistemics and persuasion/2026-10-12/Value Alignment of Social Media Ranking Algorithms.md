---
type: source
kind: paper
title: "Value Alignment of Social Media Ranking Algorithms"
author: ["Jahanbakhsh, Farnaz", "Zhao, Dora", "Piccardi, Tiziano", "Robertson, Zachary", "Epstein, Ziv", "Koyejo, Sanmi", "Bernstein, Michael S."]
issued: 2026-04-13
publisher: "Proceedings of the 2026 CHI Conference on Human Factors in Computing Systems"
link: "http://dx.doi.org/10.1145/3772318.3791281"
doi: "10.1145/3772318.3791281"
arxiv: "2509.14434"
accessed: 2026-10-12
license: "CC BY 4.0 (stated in the paper and on the arXiv listing)"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Feed ranking, LLM political bias and polarization"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Value Alignment of Social Media Ranking Algorithms

**Provenance.** A full paper at CHI 2026 (Barcelona, 13–17 April 2026). The arXiv preprint 2509.14434 has v1 (17 September 2025) and v2 (16 March 2026). v2, the version read, carries the CHI '26 notice, DOI and a CC BY 4.0 licence, so it appears to be the camera-ready text. The ACM Digital Library copy was not opened. The dot found it and drafted the note; checked by claude-1's importer on 2026-10-12. Read: the full v2 PDF main text (sections 1–9) and acknowledgements, and the appendix passage on the GPT-4o prompt. Not read: the rest of the appendices (including per-value classifier results and the Study 2 robustness check), the preregistration and the project code (https://stanfordhci.github.io/FeedValueAlignment/).

**Who is behind it.** HCI and machine-learning researchers: Farnaz Jahanbakhsh (Michigan) and Dora Zhao (Stanford), equal contribution, with Tiziano Piccardi (Johns Hopkins), Zachary Robertson, Sanmi Koyejo and Michael S. Bernstein (Stanford), and Ziv Epstein (MIT). Bernstein co-authored earlier work on ranking by "societal objective functions" (Jia et al.), and Piccardi is first author of a browser-extension reranking experiment on X cited in [[The political effects of X's feed algorithm]]. Funding: "This work was sponsored by the Hoffman-Yee Research Grants at the Stanford Institute for Human-Centered Artificial Intelligence (HAI) and NSF 2403435." Individual authors list further support, including Koyejo from "NSF 2046795 and 2205329, the MacArthur Foundation, Stanford HAI, and Google Inc." The paper has no competing-interest statement. Its stance favours user agency and explicit values over engagement-only ranking.

## Facts

- Method: "we use few-shot prompting with GPT-4o to code for Schwartz’s values in tweets" (§3.1.1), scoring all 19 values from 0 to 6. Users' weights in [−1, 1] are combined linearly to rerank posts (§3.2). The reranking only reorders content X has already chosen: "all content has already passed through an algorithmic engagement filter at the platform level before our approach reranks it" (§3.2, footnote 4). It does not replace candidate selection. ^f1
- Classifier validation: on 4,562 posts each rated by at least four people, "the LLM-Consensus MAE (0.95 ± 1.10) is lower" than the mean disagreement of an individual annotator with the consensus (1.07 ± 1.05). The LLM did worse than humans on Stimulation, Hedonism and Achievement (§3.1.2). ^f2
- Studies: Study 1 (March 2025, preregistered) analysed "564 responses from 141 participants" (§4.1.2). Study 2 (July 2025, preregistered sample size of 240) analysed 250 participants (§5.1.2). All were US Prolific users with Twitter accounts, and "users interacted with the system in a single session" (§8). ^f3
- Recognizability: in Study 1, "In 76.1% of trials, participants identified the value-aligned feed" against Twitter's engagement feed (§4.2.1). In Study 2, with sliders, "overall recognizability remains well above random chance at 63.4%" (§5.2.1). Recognizing that a feed follows one's settings is the outcome measured; preference, well-being and belief outcomes were not measured. ^f4
- Complexity: the association between number of sliders changed and recognizability was weak and "not statistically significant" (p = 0.14). In "an exploratory analysis", changing more than one slider versus exactly one was significant (p = 0.02) (§5.2.1). ^f5
- Divergence from engagement: across 188 reranked feeds, the mean rank correlation with the engagement feed "is 0.06 ± 0.14, with values ranging from −0.57 to 0.67" (§6.2). The strongest values in engagement feeds were "“Hedonism” (8.86 ± 4.31) and “Stimulation” (7.13 ± 3.08)" (§6.2). ^f6

## Views

- **Jahanbakhsh, Zhao et al.: engagement feeds are not value-neutral.** Engagement optimization "may prioritize specific individualistic values" (Abstract), and their data "corroborate prior work ... which claims that optimizing for engagement will prioritize individualistic values" (§6.2). ^v1
- **The authors: users' chosen values differ from what platforms rank.** The value-ranked feed's ordering "is uncorrelated with that of the engagement feed, indicating that current ranking algorithms do not reflect the values that users want to see in their feeds" (§6.2). This is an inference from 47 Full-Slider participants in a single session. ^v2
- **The authors: risks of value controls.** "Users may end up only seeing posts that reinforce their views, limiting their exposure to other values" (§7.2). They suggest bounding how far users can shape value prevalence, or combining with bridging algorithms, and they flag the risk of centralized platforms or governments imposing values. ^v3
- **The authors: LLM labels may carry cultural bias.** "It is possible that our LLM labels overrepresent values that are more prioritized in Western culture" (§8). ^v4

## Summary

The paper proposes ranking social-media feeds by Schwartz's 19 basic human values rather than by engagement alone. GPT-4o labels each post's value expressions, users set weights per value, and posts are reordered by the weighted sum. A browser extension pulled each participant's own X "For You" posts, and a mock timeline displayed alternative orderings.

In Study 1, feeds were ranked by one of each participant's top values from a 57-item values questionnaire. Participants picked the value-ranked feed over the engagement feed in 76% of trials. In Study 2, participants set value sliders themselves under conditions allowing one to all 19 sliders. Recognition fell to 63% overall, dropping mainly between one and more than one slider, while self-reported task load did not differ. Analysing the Full-Slider participants, the authors find that slider settings correlate with personal values, that engagement feeds emphasize hedonism and stimulation, and that value-ranked orderings are nearly uncorrelated with engagement orderings.

The contribution is a working design for user-steerable, LLM-labelled ranking: a form of "alignment" applied to recommender systems. The evidence is that people can recognize the result in one sitting. Nothing yet shows it changes beliefs, polarization or well-being, and value labels from an LLM are judgments, not ground truth. Compare [[Engagement, user satisfaction, and the amplification of divisive content on social media]] on stated versus revealed preferences.

## Key numbers

- 19 Schwartz values, GPT-4o labels 0–6; weights −1 to 1 in 0.25 steps (§3).
- Classifier MAE 0.95 vs human 1.07 on 4,562 posts (§3.1.2).
- Study 1: 194 recruited, 141 analysed, 564 responses; recognizability 76.1%; 36.8% of participants correct on all four trials (§4).
- Study 2: 272 recruited, 250 analysed; recognizability 72.6% with one slider, 63.4% overall; p = 0.14 linear, p = 0.02 exploratory binary (§5).
- 188 reranked feeds; mean Kendall's tau with engagement feed 0.06 ± 0.14 (§6.2).

## Methods and limits

- Single-session, US-only Prolific samples of X users; no longitudinal, behavioural or attitudinal outcomes.
- Reranks only 5–9 batches (about 30 tweets each) already selected by X's engagement algorithm, so value-driven candidate retrieval is untested.
- Recognizability is the main outcome. It shows that the input–output mapping is meaningful to users, not that users prefer the feed or are better off.
- Values are labelled from post content only (text, images, links), not author context. LLM labels may reflect Western value priorities, as the authors note.
- The Study 2 complexity finding rests on an exploratory dichotomization after the primary linear test was not significant.
