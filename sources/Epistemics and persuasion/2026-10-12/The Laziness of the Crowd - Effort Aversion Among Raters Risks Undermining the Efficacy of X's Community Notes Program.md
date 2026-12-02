---
type: source
kind: paper
title: "The Laziness of the Crowd: Effort Aversion Among Raters Risks Undermining the Efficacy of X's Community Notes Program"
author: ["Wack, Morgan", "Warren, Patrick", "Alam, Mustafa"]
issued: 2026-03-11
publisher: "arXiv"
link: "http://arxiv.org/abs/2603.11120"
arxiv: "2603.11120"
accessed: 2026-10-12
license: "arXiv non-exclusive distribution license 1.0"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Crowd fact-checking participation, consensus and effects"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# The Laziness of the Crowd: Effort Aversion Among Raters Risks Undermining the Efficacy of X's Community Notes Program

**Provenance.** arXiv preprint, v1 only (submitted 11 March 2026; the PDF is dated 13 March 2026), cs.HC; not peer reviewed. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the main text and the appendix sections on respondent fixed effects, binning robustness and the LLM fact-check validation, and checked every quote kept. The preregistration (aspredicted.org/aj868h.pdf) and the replication materials were not opened.

**Who is behind it.** Morgan Wack (Department of Communication and Media Research, University of Zurich, and the Media Forensics Hub, Clemson University), and Patrick Warren and Mustafa Alam (John E. Walker Department of Economics and the Media Forensics Hub, Clemson). Wack co-authors two works the paper builds on (Jalbert and Wack 2026; Wack, Duskin and Hodel 2024). No funding or competing-interests statement appears in v1. The IRB number is given (#20251270) but the institution is anonymized. The authors argue for the effort-aversion reading and for design changes that follow from it.

## Facts

- Sample: posts from 1 January 2024 to 30 June 2025 with COVID-vaccine keywords on which a proposed note flagged the post as "Misinformed or Potentially Misleading". Posts were retrieved on 23 August 2025, "excluding deleted or protected posts". "This selection process yielded a final corpus of 2,865 unique posts"; after dropping posts that neither respondent rated as a vaccine claim, "this corpus was reduced to 2,250 posts" (Data and Empirical Approach). Original study. ^f1
- Difficulty was rated by survey respondents, not Community Notes raters: 382 US Prolific participants each rated 15 posts (two raters per post; 3,512 observations) on 5-point scales for believability and fact-check difficulty, shown without notes (Data). Agreement was low: "IRR was modest (ICC(1,1) = 0.075 for difficulty, 0.102 for believability)" (footnote 6). ^f2
- Main result: "Posts judged as most difficult to fact-check had only a 5.0% probability of receiving a note compared to 9.3% for those judged the easiest to fact-check". With controls for likes, reposts and followers, "fact-check difficulty significantly predicted note appearance (OR = 0.81, 95% CI [0.71, 0.91], p < .001)" (Results, H1). ^f3
- Disengagement, not disagreement: "Fact-check difficulty does not reduce the number of notes written (OLS: β = −0.003, p = .70)". But notes on harder posts "receive significantly fewer total ratings (β = −6.49, p = .004)", while "the decline in not-helpful ratings is not significant (β = −1.32, p = .15)" (Results, H2). ^f4
- Mediation: plausibility on its own is only "a marginally significant negative relationship (OR = 0.90, 95% CI [0.80, 1.01], p = .063)" with note success. Using Baron and Kenny steps and a Sobel test (Z = −2.86, p = .004), the authors report "approximately 48% of the total effect of plausibility on note failure mediated through perceived fact-check difficulty" (Results, H4). ^f5
- Size of the gap: "only 6.9% of flagged posts receive helpful notes overall", "ranging from 10.5% for easily-debunked falsehoods to 4.6% for claims that are both plausible and difficult to verify (n = 496, 22% of the sample)" (Results). A Cox model gives HR = 0.77 (95% CI 0.65 to 0.92). Among posts that do get a helpful note, difficulty does not predict speed (β = −0.08, p = .17) (Results). ^f6
- A borrowed effect size: applying Slaughter et al.'s 46% repost reduction, "eliminating the difficulty penalty would prevent approximately 58,000 additional reposts of hard-to-check potentially harmful misinformation in our sample alone" (Results). The 46% is from another study (Slaughter et al. 2025, PNAS), not estimated here. ^f7
- Not all flagged posts are false: a GPT-4.1 pipeline with web search (GPT-5 for low-confidence cases) judged 72.4% of posts false and 16.9% true, 7.2% uncertain and 3.6% non-factual (Appendix, LLM Fact-Check Validation). "GPT does not judge harder-to-check posts as more likely to be true (OR = 1.08, p = .17)" (Results). ^f8
- Stated limit: "our plausibility and difficulty ratings were collected from survey participants rather than actual Community Notes raters, who may differ systematically in motivation and expertise" (Discussion). ^f9

## Views

- **Wack, Warren and Alam: raters avoid effort.** "we interpret this pattern as consistent with an unwillingness among raters to invest the mental effort required to evaluate and rate notes for more plausible misinformation"; as a result "crowdsourced moderation may systematically fail to address the forms of plausible misinformation which are most likely to deceive" (Abstract). In the results they call the findings "descriptive regularities" that "are consistent with the cognitive laziness account". ^v1
- **The authors: route hard cases and pay for effort.** "platforms should implement hybrid routing systems that direct high-plausibility, low-engagement claims to professional fact-checkers", weight reputation gains by difficulty, and nudge high-reputation raters toward stalled notes. They add: "None of these solutions is straightforward" (Discussion). ^v2
- **The authors: the bias is probably larger elsewhere.** They treat vaccines as a least-likely test because the topic is salient. "The fact that difficulty penalty remains a significant predictor of note failure in this high-stakes environment suggests that the bias is likely even more pronounced in less contentious domains" (Discussion). This is untested. ^v3

## Summary

The paper asks whether Community Notes neglects the misinformation that is hardest to check. The authors took 2,250 vaccine-related posts that had a proposed note calling them misleading (January 2024 to June 2025). They asked 382 survey respondents how believable each post was and how hard it would be to fact-check.

Posts rated harder to check were less likely to end up with a displayed ("helpful") note: about 5% for the hardest against 9% for the easiest. Notes were written just as often on hard posts. The drop came from rating: notes on hard posts drew fewer ratings overall, without more "not helpful" ratings. Believable posts were also rated harder to check, and the believable-and-hard group received helpful notes at under half the rate of easy, implausible ones. The authors read this as effort aversion among volunteer raters. They propose routing such claims to professionals and rewarding harder rating work.

The study points to a specific blind spot in crowd fact-checking: plausible, hard-to-verify claims. AI note writers and AI-assisted raters might target that gap, or might widen it (see [[AI-written Community Notes]]). The evidence is observational and from one topic. Difficulty ratings come from survey respondents who agreed little, and the effort mechanism is inferred rather than measured. The data end before AI writers were admitted in September 2025.

## Key numbers

- 2,250 posts; 382 respondents; 3,512 judgments (Data).
- ICC(1,1) 0.075 for difficulty (footnote 6).
- Note success 5.0% (hardest) vs 9.3% (easiest); OR 0.81 per scale point (Results).
- 10.5% (easy) vs 4.6% (hard and plausible); overall 6.9% (Results).
- Total ratings β = −6.49 per difficulty point (Results).
- 48% of the plausibility effect mediated (Results).
- GPT verdicts: 72.4% false, 16.9% true (Appendix).

## Methods and limits

- Observational: difficulty was not manipulated, and the outcome is whether any proposed note reached helpful status.
- Difficulty and believability come from paid survey respondents, not Community Notes raters, with very low inter-rater agreement (ICC 0.075). The authors argue this attenuates effects; it also makes post-level difficulty noisy.
- The Baron–Kenny mediation assumes no unmeasured confounding between difficulty and rating volume, and the total effect it decomposes is itself only marginal (p = .063). Rater effort was never measured directly.
- The sample is posts that survived to August 2025 and had a proposed note; deleted, protected and never-noted posts are excluded.
- About one in six flagged posts was judged true by GPT, so the sample is not all misinformation. GPT verdicts are not expert adjudication.
- The 58,000-reposts figure transplants another study's effect size.
- One topic (COVID vaccines). The authors' claim that other domains are worse is an argument, not a result.
