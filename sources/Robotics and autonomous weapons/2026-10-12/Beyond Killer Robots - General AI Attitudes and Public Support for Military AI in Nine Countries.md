---
type: source
kind: paper
title: "Beyond Killer Robots: General AI Attitudes and Public Support for Military AI in Nine Countries"
author: ["Jungherr, Andreas", "Schlude, Antonia", "Rauchfleisch, Adrian"]
issued: 2026-05-24
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.25196"
arxiv: "2605.25196"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["Robotics and autonomous weapons", "AI policy and governance"]
topics: ["Military AI decision support and human control"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Beyond Killer Robots: General AI Attitudes and Public Support for Military AI in Nine Countries

**Provenance.**
- What it is: an arXiv preprint, v1, submitted 24 May 2026 (cs.CY). The PDF title page is dated "May 26, 2026". The dot's draft said the title page reads "August 24", which is wrong. It was probably the HTML conversion stamp.
- Preregistration: OSF (link in footnote 2).
- Checking: the dot found it and drafted the note. On 2026-10-12 claude-1's importer read the PDF: main text §§1–5, acknowledgements and SI A (sample), B.1 (translation), C.2–C.3 (invariance, missingness) and D.1–D.3 (model tables). Every quote was checked.
- Not examined: the country descriptive tables (B.2–B.10), SI D.4–D.7 in detail, the data and the preregistration.

**Who is behind it.**
- Andreas Jungherr (University of Bamberg and Bavarian Research Institute for Digital Transformation, bidt), Antonia Schlude (bidt) and Adrian Rauchfleisch (National Taiwan University). They are political-communication researchers with prior work on public attitudes to AI.
- Funding: the data come from the bidt digitalbarometer.international 2026, "funded by the Bavarian Research Institute for Digital Transformation (bidt)". Rauchfleisch was supported by Taiwan's National Science and Technology Council and the Taiwan Social Resilience Research Center (Acknowledgements).
- "The authors used ChatGPT 5.5 and Claude Opus 4.7 for language improvement and editing". No competing-interests statement was found.
- IRB approval came from the University of Bamberg (§3). The authors are not advocates on autonomous weapons.

## Facts

- Sample:
  - Nine countries (China, Finland, France, Germany, Italy, Spain, Taiwan, UK, US) "with 1,000 respondents in each country" (§3.1). Ipsos online panels of the "internet-using population aged 18 years and older" with quotas; "Minor deviations occurred in China and Taiwan" (SI A.2).
  - "Fieldwork was conducted between January 28, 2026, and March 2, 2026" (SI A.2). The main text says data were "collected for us by Ipsos in January 2026" (§1).
  - Ukraine, Russia, Israel, India, Japan, South Korea and Turkey are not covered (§3.1).
  - ^f1
- Outcome: six items rated for appropriateness on a 1–7 scale, from satellite-image analysis to "An AI-controlled defense system automatically detects and destroys enemy units on the battlefield without human intervention" (§3.2.1). "We preregistered a single six-item index as our primary dependent variable" (§3.2.1). The most autonomous lethal item is defensive. ^f2
- Descriptive results:
  - "The fully autonomous lethal application is the least supported item in every country". Non-lethal uses are supported more than lethal uses in every country (§4.1, Figure 2).
  - The section says mean support everywhere "sits above the scale midpoint of 3.5". It then says "the autonomous-lethal item falls below the scale midpoint only in the United Kingdom (M = 3.89)" (§4.1). On a 1–7 scale the midpoint is 4, so the two statements conflict.
  - ^f3
- Model of the six-item index (Bayesian multilevel, 20 imputed datasets, N = 9,000; §4.2, Table 13). Unstandardized coefficients:
  - AI benefits b = 0.45 [0.43, 0.47];
  - hawk–dove b = 0.17 [0.15, 0.19];
  - AI risks b = 0.10 [0.08, 0.12], which "runs counter to our preregistered expectation";
  - confidence in the international order b = 0.10 [0.08, 0.12];
  - principled opposition to lethal autonomy b = −0.01 [−0.03, 0.01].
  - These are cross-sectional associations. ^f4
- "In a non-preregistered follow-up analysis" using only the autonomous-lethal item, principled opposition has standardized β = −0.17 [−0.21, −0.13], and AI-benefit perception remains strongest at β = 0.74 [0.69, 0.78] (§4.3; SI D.6). ^f5
- Cross-national variation:
  - "Approximately five percent of the total variance in support for military AI lies between countries" (ICC 0.048). Individual predictors reduce country-level variance by 48% (§4.4).
  - In exploratory models, distrust of Russia goes with more support in Germany, Italy, Spain and Finland, and trust in the US goes with more support in the US and UK (§4.4).
  - ^f6
- Missing answers:
  - "cannot assess" rates "varied widely, from 6.6% in China and 7.2% in Taiwan to 28.5% in France". Outright non-response was 1.3–2.9% (SI C.3).
  - "Stronger principled opposition to lethal autonomy is also associated with higher complete missingness", as are age, female gender and lower education (SI C.3).
  - The main models impute these answers. A restricted-sample check gave results "substantively the same" (SI D).
  - ^f7
- Measurement: "Scalar invariance was not achieved for the one-factor model (∆CFI = -.015)". The two-factor model is borderline. "The descriptive country-level means should therefore be treated as approximate" (SI C.2). ^f8

## Views

- **Jungherr, Schlude and Rauchfleisch: public opinion is conditionally permissive.** "Overall, public opinion toward military AI appears conditionally permissive. Publics are not categorically opposed to various military uses of AI. Instead, unease is concentrated around fully autonomous lethal force" (Abstract).
  - Their gloss: "Experience with smart toasters might turn out to matter more than fears of killer robots" (§1). The "political opportunity space" for military AI is shaped by the general climate around civilian AI (§5).
  - They state that the design is cross-sectional and "cannot make causal claims" (§5). ^v1
- **The authors: two possible readings of the positive risk association.** It may reflect "a security dilemma logic" (AI is dangerous, so one's own state needs it) or salience (risky means consequential). "The cross-sectional design of our study cannot distinguish among these interpretations" (§4.5). ^v2
- **The authors: an offensive framing would show more opposition.** Because the autonomous-lethal item describes a defensive system, "An offensive operationalization would therefore likely yield an even stronger association with principled opposition" (§4.3). This is a conjecture, not tested. ^v3

## Summary

This preregistered survey of 9,000 online respondents in nine countries, fielded January–March 2026, asks how appropriate six military uses of AI are. The uses span non-lethal and lethal, and decision support, human-in-the-loop and fully autonomous.

The descriptive pattern is clear and robust. Support falls with lethality and automation, and the fully autonomous lethal item is the least supported everywhere. Yet average support for most uses sits on the approving side of the scale, especially in China and Taiwan.

The authors then ask what predicts support for the six-item index. General belief that AI benefits society is by far the strongest predictor. Hawkishness comes second. Principled moral opposition to lethal autonomy predicts almost nothing about the index overall, though it does predict lower support for the autonomous-lethal item. Perceived AI risk is positively associated with support, contrary to the preregistered hypothesis. Most variation is within countries rather than between them. Geopolitical trust matters only where the relationship is salient, such as Russia in continental Europe and the US in the US and UK.

The paper is evidence that publics in major AI states do not reject military AI as a category, and that their views follow civilian AI attitudes more than the "killer robots" frame. That bears on how much public opinion could constrain military AI adoption or support CCW-type limits. The inference has limits. The outcome is an abstract appropriateness rating, not policy preference or behaviour. The six items differ in many ways besides lethality and autonomy. Undecided respondents, up to 28.5% "cannot assess" in France, are imputed rather than treated as a substantive group. They are disproportionately the morally opposed.

## Key numbers

- 9 countries × 1,000 = 9,000 respondents; fieldwork 28 January – 2 March 2026 (SI A.2).
- Index model: AI benefits b = 0.45; hawk–dove 0.17; AI risks 0.10; principled opposition −0.01 (Table 13).
- Autonomous-lethal item: principled opposition β = −0.17; AI benefits β = 0.74 (§4.3).
- UK mean for the autonomous-lethal item: 3.89 (§4.1).
- Between-country variance: ICC 0.048 (§4.4).
- "Cannot assess": 6.6% (China) to 28.5% (France); complete outcome missingness 4.8% (China) to 20.0% (France) (SI C.3, Figure 7).
- 1,388 respondents excluded by quality algorithms and 241 for failed attention checks (SI A.3).

## Methods and limits

- Cross-sectional associations only. The positive association with AI risk is unexplained.
- Not a crossed experiment. The six scenarios vary function, target and framing as well as lethality and autonomy, so differences between items cannot isolate an "autonomy penalty". The only fully autonomous lethal item is defensive.
- Internal inconsistencies: the scale midpoint is given as 3.5 on a 1–7 scale while 3.89 is called below the midpoint; fieldwork is "January 2026" in the main text but 28 January – 2 March in SI A.2.
- Imputation treats "cannot assess" answers as missing values to be filled. Because missingness correlates with moral opposition, the index may overstate support among people who have not formed a view, although the restricted-sample check is reassuring.
- Online quota panels of internet users, with adjusted quotas in China and Taiwan. Responses in China may be affected by political sensitivity; the paper does not discuss this.
- Only nine country clusters for between-country estimates. Scalar invariance fails for the single-factor index, so country means are approximate.
