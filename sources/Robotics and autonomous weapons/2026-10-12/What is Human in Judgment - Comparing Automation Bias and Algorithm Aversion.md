---
type: source
kind: paper
title: "What is Human in Judgment? Comparing Automation Bias and Algorithm Aversion Between the United States Military Academy and the General Public"
author: ["Kahn, Lauren", "Horowitz, Michael C.", "Samotin, Laura Resnick"]
issued: 2026-04-06
publisher: "arXiv"
link: "http://arxiv.org/abs/2604.04333"
arxiv: "2604.04333"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["Robotics and autonomous weapons", "Epistemics and persuasion"]
topics: ["Human oversight of AI decisions and automation bias", "Military AI decision support and human control"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# What is Human in Judgment? Comparing Automation Bias and Algorithm Aversion Between the United States Military Academy and the General Public

**Provenance.**
- An arXiv preprint (cs.CY): v1 on 6 April 2026 and v2 on 5 May 2026. The v2 PDF's title page is dated "May 7, 2026". No journal version was found.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the v2 PDF main text in full (§§1–5) with `fetch-source`. The supplemental materials (tables A.1–A.7, survey items) and the figures were not read.
- All four of the dot's quotes held. The dot also reported an internal "August 24" date in the HTML versions; the importer read only the PDF, so that is left out.
- Lowered from tier 1 to 2: a preprint comparing two non-randomized cohorts surveyed three years apart.

**Who is behind it.**
- Lauren Kahn (Center for Security and Emerging Technology, Georgetown University), Michael C. Horowitz (University of Pennsylvania) and Laura Resnick Samotin (United States Military Academy). They are political scientists working on military AI.
- One author is at the academy whose training the paper credits.
- The civilian comparison reuses Horowitz and Kahn's own earlier survey (2024, International Studies Quarterly).
- Cadets were recruited by their course director with course bonus points (§3).
- No funding or competing-interest statement was found.
- The framing is policy-oriented, and the paper ends on the hopeful note that training can reduce bias.

## Facts

- **Cadet sample.** "Out of the 529 cadets contacted via email to participate in the study, 236 (44.6%) completed the survey" (§3). The survey was fielded in May 2025 to students of SS307, a mandatory course, with bonus points "totaling 0.1% of available points in the course" (§3). ^f1
- **Civilian comparison.** It is a subset of Horowitz and Kahn's (2024) 9,000-adult survey in nine countries, restricted to people who attended university and were aged 25 or under. "The resulting demographically aligned sample of the general public consisted of 702 respondents" (§3). "The original survey was conducted in 2022, with the West Point survey conducted in 2025" (§3). The authors repeat their own earlier dataset for this arm. ^f2
- **Task.** An aircraft friend-or-foe identification task.
  - Five practice trials came with feedback, then ten timed scenarios (10 or 7 seconds, partial or full obscuration).
  - After each initial call, a recommendation was attributed to an AI or a human analyst. It was described either as having "undergone extensive testing and training" or as "still undergoing testing and being trained to identify airplanes under these conditions".
  - Whether the advice was correct was randomized, "yielding nine total conditions" with a no-advice control (§3.1).
  - The advisor's reliability is a verbal label; no real model is involved. ^f3
- **The cohorts differ.** Cadets were 72% male against 43% in the comparison group. They also scored higher on practice-round accuracy (0.77 vs 0.52; Tables 1–2), on the AI Background Index (0.41 vs 0.25) and on STEM education (§4.2). ^f4
- **Switching.** Cadets showed "lower baseline switching behavior at nearly half the rate (0.065 vs. 0.116)". "cadets switched nearly twice as often in high-confidence conditions (0.085) compared to low-confidence conditions (0.046)", while AI and human attribution barely differed (0.065 vs 0.061) (§4.3). ^f5
- **Automation bias and aversion (Table 3, §4.4).**
  - The general public "followed incorrect advice in 9% of trials" (143 of 1,592 trials), while cadets "did so in only 3.9% of trials" (20 of 516).
  - On rejecting correct advice, "algorithm aversion rates were similar across samples and did not differ significantly" (45.1% vs 44.4%).
  - Both rates in Table 3 are computed over the same trial count: easier rounds in which participants received an AI treatment that contradicted their initial identification. They are not rates per participant. ^f6
- **Regression (Table 4, §4.5).** The regression is restricted to easy-round trials with incorrect AI advice: 870 observations, standard errors "clustered at the participant level". The West Point coefficient is −0.937 (SE 0.371). Adjusted predicted probabilities of automation bias are "mean: 8.3%, 95% confidence interval: [4.4%, 12.1%]" for cadets against "mean: 18.2%, 95% confidence interval: [15.0%, 21.3%]" for the public. ^f7
- **Stated measurement limits.** Only "errors of commission" are measured; omission errors could not be assessed. The aversion measure "cannot fully distinguish active distrust of the system from other reasons for nonswitching, such as general confidence in one’s initial answer" (§4.4). ^f8

## Views

- **Kahn, Horowitz and Resnick Samotin: cadets are better calibrated.** "West Point cadets are less prone to cognitive distortion than members of the general public" (Abstract). On the cause, they say the cadets' training and decision-making education "appear to make appropriate use more likely, though we cannot definitively prove that within the confines of this paper" (§1). ^v1
- **The authors: training can mitigate bias.** The results give "some initial evidence that, with training and habituation, those responsible for using AI in the military domain can apply it in a safe and effective way" (§5). ^v2
- **The authors: the 2022–2025 gap does not matter.** They argue the cohorts are comparable because the task is static and public AI knowledge changed little: "Thus, there are not any systematic biases that mean we cannot compare the samples" (§3). They also concede that some of the cadets' higher AI scores are "undoubtedly due to the greater exposure to AI tools" since 2022 (§4.2). ^v3
- **The authors: the two biases need separate fixes.** "reducing one does not automatically diminish the other" (§5). Organizational risk remains: "If standard operating procedures, for example, instruct military personnel to trust AI algorithms more than their accuracy warrants, it could lead to adverse results as well" (§5). ^v4

## Summary

The paper asks whether future US Army officers over-trust AI decision aids. 236 West Point cadets in a mandatory international-relations course took a timed aircraft-identification survey experiment in May 2025. After each call they received advice labelled as from an AI or a human analyst, described as well tested or still in testing, and randomly correct or incorrect. Their behaviour is compared with 702 university-educated under-25s drawn from a nine-country survey the authors ran in 2022.

Cadets changed their answers less often overall. Their switching responded to the advisor's stated testing level rather than to whether it was called AI or human. On easy rounds where they could verify the answer, cadets followed incorrect AI advice in 3.9% of trials against 9.0% for the public. After adjustment, the predicted probability was 8.3% against 18.2%. Both groups rejected correct advice at about the same, much higher, rate (about 45%).

The authors read this as evidence that military education and AI exposure produce better-calibrated trust, while conceding that they cannot show the training caused it. They also find that whatever reduces automation bias did not reduce aversion.

This is a useful counterweight to blanket claims that military users will over-trust AI. But it is a comparison of two self-selected cohorts surveyed three years apart, differing in gender, STEM background, AI familiarity and baseline task skill. The task is low-stakes and stylized, and "reliability" is a verbal cue. The evidence is cohort-level, not evidence that any curriculum works. Read with [[Black Box Warfare - Human Judgment and Military Decision-Making in the Age of AI]], which finds algorithmic aversion among Israeli military personnel in a richer targeting simulation.

## Key numbers

- 236 of 529 cadets responded (44.6%), May 2025; 702 matched public respondents from a 2022 nine-country survey (§3).
- Ten scenarios per respondent; nine conditions (§3.1).
- Baseline switching: 0.065 cadets vs 0.116 public (§4.3).
- Cadet switching: 0.085 under high confidence vs 0.046 under low confidence (§4.3).
- Followed incorrect advice: 9.0% (143/1,592 trials) public vs 3.9% (20/516) cadets; χ² = 13.54 (Table 3).
- Rejected correct advice: 45.1% vs 44.4%, not significant (Table 3).
- Logit: 870 observations; adjusted probability of automation bias 18.2% vs 8.3% (Table 4, §4.5).
- Practice accuracy: 0.77 cadets vs 0.52 public; share male: 72% vs 43% (Tables 1–2, §4.1).

## Methods and limits

- **No randomization of cohort.** Military training is not randomized. The groups differ in country mix (nine countries vs US cadets), survey year (2022 vs 2025), selection into West Point, gender, STEM share, AI background and practice accuracy. The regression controls for several of these but not for country or period.
- **Response and incentives.** The response rate was 44.6%, with course bonus points offered by the course director.
- **Stylized task.** Aircraft silhouettes under time pressure, with no real stakes. Advisor reliability is a sentence, not experienced accuracy.
- **Narrow measures.** Only commission errors are measured. "Aversion" cannot be separated from confidence in one's own answer.
- **Trial-level tests.** Table 3's χ² tests are on trial counts; only the Table 4 regression clusters by participant. The authors say respondent-level aggregation gives consistent results, but that analysis is in the supplement, which was not read.
- **Interested authors.** One author is at the US Military Academy, and the comparison arm is the authors' own earlier survey.
- **Preprint.** Not peer reviewed.
