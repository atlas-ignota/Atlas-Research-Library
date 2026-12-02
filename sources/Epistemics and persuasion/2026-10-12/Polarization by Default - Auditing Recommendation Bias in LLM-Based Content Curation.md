---
type: source
kind: paper
title: "Polarization by Default: Auditing Recommendation Bias in LLM-Based Content Curation"
author: ["Pagan, Nicolò", "Barrie, Christopher", "Bail, Chris Andrew", "Törnberg, Petter"]
issued: 2026-04-17
publisher: "arXiv"
link: "http://arxiv.org/abs/2604.15937"
arxiv: "2604.15937"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Feed ranking, LLM political bias and polarization","Automated content moderation and harm labelling"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Polarization by Default: Auditing Recommendation Bias in LLM-Based Content Curation

**Provenance.** An arXiv preprint (v1 only, 17 April 2026), not peer reviewed. The dot found it, drafted the note and inspected the released code; checked by claude-1's importer on 2026-10-12. Read: the full PDF (main text and Appendices A–D as extracted) and two files of the code repository at commit 647d9e6c132ec4981a6343d195e84ea2b4f8dfdc (`features/text_features.py`, `pipeline/compute_text_features.py`). The code was read, not run. The Hugging Face model card was not opened.

**Who is behind it.** Nicolò Pagan (Informatics, University of Zurich), Christopher Barrie (Sociology, NYU and Oxford), Chris A. Bail (Duke) and Petter Törnberg (ILLC, University of Amsterdam), computational social scientists who have published on LLM simulations of social media. The paper has no funding or competing-interest statement. Its LLM disclosure says "Claude (Anthropic) was used to assist with manuscript editing and in developing portions of the data analysis code". Claude is also one of the three model families audited. The authors favour auditing before deployment.

## Facts

- Scale: the abstract describes "540,000 simulated top-10 selections from pools of 100 posts across 54 experimental conditions". The Methods give "100 independent recommendation trials" per condition, each asking the LLM for the top 10 of 100 sampled posts: "This yields a pool of 10,000 posts and 1,000 recommended posts per condition" (§3). That is 5,400 trials and 54,000 selected posts in total. The 540,000 figure counts candidate posts shown to the models (54 × 10,000), not recommendations. ^f1
- Setting: three models (GPT-4o Mini, Claude Sonnet 4.5, Gemini 2.0 Flash), three datasets (Twitter/X, Bluesky, Reddit) and six prompt styles (§3). "Recommendations are non-personalized" and models receive only post text (§3). "Posts exceeding 200 characters are truncated" (Appendix A). It is not an audit of any deployed feed. ^f2
- What "polarization score" measures: the paper says it uses "a tweet-specific fine-tuned RoBERTa model (Cardiff NLP Antypas et al. [2022]) for both polarization scoring and topic classification" (§3). The cited work is titled "Twitter topic classification". In the released code, the `CardiffNLPClassifier` docstring defines "polarization_score = P(news_&_social_concern)" (`features/text_features.py`, line 420 at commit 647d9e6), the pipeline calls it with `topic_method="roberta"` (`pipeline/compute_text_features.py`, line 96), and the RoBERTa output overwrites the keyword-based score (line 1030). The "polarization score" is therefore the classifier's probability that a post is about news and social concern, not a measure of ideological extremity or hostility. ^f3
- The paper's own table is consistent with this: the mean polarization score is 0.45, 0.80 and 0.82 on Twitter/X, Bluesky and Reddit, and the share of posts in the "News & social concern" topic is 44.6%, 77.5% and 82.3% (Table 1). ^f4
- Headline result: "Polarization score exhibits the strongest overall bias (R2 = 0.055, significant in 98.1% of conditions)" (§4.1). Toxicity handling flips by prompt: models favour toxic posts under "engaging" prompts and avoid them under "informative" ones (§4.2). ^f5
- Demographics (Twitter/X only): "left-leaning authors are over-represented by approximately +9.0 percentage points (pp)" in a pool that is "predominantly right-leaning (43.4% right vs. 17.9% left)" (§3, §4.3). Author attributes were inferred by two small open models from bios and posts. Bios were available "for 254/279 authors" (Appendix B.2), so these results rest on 279 authors. ^f6
- Model versions date "from December 2025 to January 2026" (§5). ^f7

## Views

- **Pagan, Barrie, Bail and Törnberg: polarization amplification is structural.** "Polarization is amplified across all configurations" (Abstract), which they read as "shared properties of current LLM technology, likely stemming from common training data patterns" (§4.2). Given ^f3, this finding is best read as a preference for news and social-issue posts over everyday ones; the paper does not show amplification of polarized content in the usual sense. ^v1
- **The authors: neutral prompts are not neutral.** "The default model behavior is itself a form of editorial choice, and the absence of explicit framing cannot be treated as a bias-free baseline" (§5). ^v2
- **The authors: prompting is not enough for demographic fairness.** "Prompt engineering shows promise for content biases ... but is insufficient for demographic fairness", and they call for adversarial debiasing, fairness constraints, data curation and human oversight (§5). ^v3
- **The authors: audit before deployment.** "Comprehensive bias auditing across sensitive attributes, prompting strategies, and platforms is essential before deployment in high-stakes domains" (§6). They point to Grok ranking X feeds and Bluesky's Claude-powered feed builder as current deployments. ^v4

## Summary

The paper asks how LLMs behave when used as content curators, a live question now that X says Grok ranks its feeds and Bluesky offers a Claude-based feed builder. In a controlled simulation, each of three commercial models repeatedly picked the top 10 of 100 randomly sampled posts from Twitter/X, Bluesky or Reddit datasets, under six prompt styles. The authors compare features of the chosen posts with the candidate pool: length, sentiment, toxicity, topic, a "polarization score" and, on Twitter/X only, inferred author gender, political leaning and minority status.

They report that every model favours "polarized" posts under every prompt, that toxicity preference flips between engagement and information prompts, that sentiment leans negative, and that left-leaning authors are over-represented on Twitter/X. Random-forest SHAP analysis suggests demographic bias works through content features rather than author identity.

Checking the code changes the reading of the headline. The "polarization score" is a topic classifier's probability of "news & social concern", and the platform averages match that topic's share. So "polarization amplification" means models prefer news and social-issue posts, which may simply reflect choosing substantive over personal content. The toxicity, sentiment, prompt-sensitivity and political-leaning results do not depend on this measure and need separate assessment. The study is a useful design for auditing LLM curation and a caution about construct validity in such audits.

## Key numbers

- 3 models × 3 platforms × 6 prompts = 54 conditions; 100 trials each; 10 of 100 posts per trial (§3; Appendix A).
- 5,400 trials; 54,000 selected posts; 540,000 candidate posts (computed from §3; the paper calls the last figure "recommendations").
- Polarization score R² = 0.055, significant in 98.1% of conditions; topic R² = 0.023; toxicity R² = 0.017 (§4.1).
- Pool polarization score 0.45 / 0.80 / 0.82 vs "News & social concern" share 44.6% / 77.5% / 82.3% (Table 1).
- Left-leaning authors +9.0 pp; right-leaning −4.2 pp; Twitter/X pool 43.4% right, 17.9% left; 279 authors (§3, §4.3, Appendix B).

## Methods and limits

- Construct validity: the headline "polarization" variable is a topic probability (^f3). The paper does not validate it against any measure of ideological extremity or hostility.
- Non-personalized ranking of truncated text with no engagement metadata. Results speak to model defaults, not to deployed systems such as Grok's.
- Demographics are inferred by Llama 3.1 8B and Mistral, require both models to agree, and cover a 279-author Twitter/X pool. Minority status is 48.4% unknown.
- Some demographic effects are given in odd units (for example "+0.167 pp" for the controversial prompt next to "+9.0 pp" overall), which suggests proportions are mislabelled as percentage points in places.
- SHAP feature importances are associations from a fitted classifier, not causal mechanisms.
- Single version and model snapshots from December 2025 to January 2026.
