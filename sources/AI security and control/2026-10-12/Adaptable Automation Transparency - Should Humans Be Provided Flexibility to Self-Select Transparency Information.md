---
type: source
kind: paper
title: "Adaptable Automation Transparency: Should Humans Be Provided Flexibility to Self-Select Transparency Information?"
author: ["Tatasciore, Monica", "Bennett, Laura", "Bowden, Vanessa K.", "Bell, Jason", "Visser, Troy A. W.", "McAnally, Ken", "McCarley, Jason S.", "Thompson, Matthew B.", "Shanahan, Christopher", "Morris, Robert", "Loft, Shayne"]
issued: 2025-06-15
publisher: "Human Factors: The Journal of the Human Factors and Ergonomics Society"
link: "https://doi.org/10.1177/00187208251349269"
doi: "10.1177/00187208251349269"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control", "Robotics and autonomous weapons"]
topics: ["Automation transparency and manual fallback"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Adaptable Automation Transparency: Should Humans Be Provided Flexibility to Self-Select Transparency Information?

**Provenance.**
- A peer-reviewed journal article in *Human Factors*, published online on 15 June 2025 and printed in the January 2026 issue (vol. 68, no. 1, pp. 5–27). The dot's date of 16 June is corrected to the date `bib` gives.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer used `fetch-source` to read the full text from Europe PMC (PMC12698872, full-text XML), including the funding and conflict-of-interest statements. All four of the draft's quotes were checked and all held. The supplementary materials were not read.

**Who is behind it.**
- Eleven authors. Most are psychologists at the University of Western Australia (UWA): Tatasciore is a postdoctoral research associate and Loft a professor. Others are at the University of Queensland, Oregon State University and Murdoch University. Two work at Australia's Defence Science and Technology Group (DSTG): Shanahan is a research scientist, and Morris is an air liaison officer and Royal Australian Air Force squadron leader (Author Biographies).
- Funding: "This research was primarily supported by a grant from the Office of Naval Research – Global (N629092212002) awarded to Loft, Visser, Bell, McCarley, & McNalley. Loft was also supported by an Australian Research Council Future Fellowship (FT190100812)." Conflicts: "The authors declared no potential conflicts of interest with respect to the research, authorship, and/or publication of this article."
- The lab is testing its own uninhabited-vehicle (UV) task, which it describes as "of interest in the current study and to Defence" (Introduction). The pooled analysis covers only the lab's own experiments. The authors publish a null result and say why.

## Facts

- **Design.** There were two experiments, with 73 and 88 undergraduates, each completing 150 trials in which they picked one of two uninhabited vehicles for a mission on a Recommender's advice. "The Recommender was 80% reliable, advising the incorrect UV as Plan A on 20% of trials" (Experiment 1, Uninhabited Vehicle Management Task). Fixed low, fixed high and adaptable (self-selected) transparency were compared within subjects. Original data. ^f1
- **Deliberate harmless errors.** "On 10% of the ‘reliable’ trials, the Recommender advised the correct UV as Plan A but still made one of the above errors." These trials were included "to discourage participants from immediately selecting Plan B as soon as they noticed any error made by the Recommender" (Experiment 1, Uninhabited Vehicle Management Task). Seeing an error in the aid's workings therefore did not by itself mean the advice was wrong. ^f2
- **Little use of the detailed view.** The detailed view had no clutter or time cost, yet participants selected it "on only 39% of trials in Experiment 1 and 43% in Experiment 2" (General Discussion). Twelve participants in Experiment 1 (16.4%) and 21 in Experiment 2 (23.9%) never selected it (Adaptable Transparency Selection sections). In Experiment 1 it was chosen for missions rated harder in advance (mean difficulty 5.54 vs 3.86, p < .001). Decision risk did not change selection. ^f3
- **Main result.** "Overall, then, we found no reliable evidence that adaptable transparency improved the accuracy of automation use." The only reliable adaptable-transparency effect was that "perceived trust in automation was higher with adaptable compared to fixed low transparency in Experiment 2" (General Discussion). In Experiment 1, perceived workload was higher in the adaptable block. ^f4
- **Fixed displays did not replicate.** "fixed high transparency failed to significantly improve the accuracy of automation use (sensitivity) or other outcome variables in either experiment compared to fixed low transparency" (Limitations and Conclusions). In Experiment 2 the sensitivity omnibus test gave p = .07. Fixed high beat fixed low only in the last block (d = .60). ^f5
- **More agreement, not better rejection.** In Experiment 1, participants were "more biased toward agreeing with automated advice" with fixed high (c = −.48) and adaptable (c = −.42) than with fixed low transparency (c = −.30) (Experiment 1 Results, Response Bias). Correct-rejection rates were numerically highest with fixed low (Table 2). ^f6
- **Pooled analysis of the lab's six experiments.** A random-effects pooling of four earlier studies and the two new experiments found that the high display "has led to significantly more accurate automation use (hit rate and sensitivity, but not correct rejection rate), faster correct decisions, lower perceived workload, and higher perceived trust and usability". The sensitivity gain "has been driven by improved hit rates rather than improved correct rejection rates", alongside increased bias toward agreeing (Aggregated Analysis section, Figure 8). One of the pooled studies is [[Calibrating Reliance on Automated Advice - Transparency and Trust Calibration Feedback]]. ^f7

## Views

- **The authors: metacognition may limit self-selection.** "It is possible that participants in the current study did not have sufficient meta-cognitive skills/capacity to accurately monitor and estimate task trial difficulty or their own performance capabilities". They propose testing a per-trial difficulty metric to guide selection. They are tentative: "we hesitate to conclude that high transparency was under-selected" (General Discussion). ^v1
- **The authors: why Experiment 1 failed.** The authors suggest that a pre-decision surveillance phase and the intermixing of low and high displays may have weakened the fixed-transparency benefit. They label this "One potential explanation" and call for eye-tracking to study strategy (Experiment 1 Discussion). ^v2
- **The authors: publish null results.** "It is crucial that such null findings are published to avoid the potential ‘file drawer’ problem", and aggregated analyses "should include all results obtained, not just the positive cases" (Limitations and Conclusions). ^v3

## Summary

The study asks whether letting operators choose how much of an automated aid's reasoning they see ("adaptable transparency") improves how well they accept correct advice and reject incorrect advice. Students chose which of two uncrewed vehicles should run each simulated mission, advised by a Recommender that was wrong on one trial in five. The low-transparency display showed only how the aid weighted vehicle capabilities. The high-transparency display also showed which vehicle it rated better on each capability and how it computed the scores, so its mistakes (a missed or miscalculated environmental factor) were visible. Some correct recommendations also carried visible but inconsequential errors, so spotting an error did not settle whether the advice was wrong.

Given a free choice, participants asked for the detailed view on only about two missions in five, more often on missions they rated harder, even though it cost them nothing. Choosing did not help: in neither experiment did adaptable transparency beat either fixed display on accuracy. Nor did the fixed high display significantly improve sensitivity in either experiment, which contradicts the lab's earlier studies. Experiment 2 changed the design to match that earlier work and moved the fixed-display results back toward it, though not to overall significance.

The authors then pooled six of their own experiments with this task. On average, the high display raised hit rates (accepting correct advice), sensitivity, speed, trust and usability, and lowered workload. It did not improve the rejection of wrong advice, and it increased the tendency to agree with the aid.

The paper is a careful negative result on a plausible oversight design: on-demand explanation did not make human overseers better at catching an aid's errors. It also adds to the evidence that richer explanations mostly raise agreement rather than error rejection. The limits are one lab's student samples, a simple two-option task with 80%-reliable advice and feedback after every trial, and no test with generative-AI explanations.

## Key numbers

- 73 participants (Experiment 1) and 88 (Experiment 2), 150 trials each, about 2.5 hours per session (Participants and Procedure sections).
- The Recommender was 80% reliable. On 10% of reliable trials it made a visible but inconsequential error (Experiment 1 task).
- The detailed view was selected on 39% (Experiment 1) and 43% (Experiment 2) of missions, 41% on average (General Discussion; Abstract).
- Experiment 2 sensitivity (d′) was 2.26 for fixed low, 2.48 for fixed high and 2.41 for adaptable; omnibus p = .07 (Table 5; Experiment 2 Results).
- Experiment 1 response bias (c) was −.30 for fixed low, −.48 for fixed high and −.42 for adaptable (Response Bias).
- The pooled analysis covered six experiments from the same lab and paradigm, with a random-effects model (Figure 8).

## Methods and limits

- **Participants.** Novice undergraduates whose skill "did not reach plateau" (Limitations). Experts may use adaptable displays differently.
- **Task.** One lab and one simplified two-option task with fixed 80% reliability and feedback after every mission (Uninhabited Vehicle Management Task). The authors note that it lacks the "information complexity and multi-tasking requirements of real UV management".
- **Design differences.** The two experiments differ in several design features (surveillance phase, intermixed vs blocked displays, decision-risk manipulation, workload measure). In Experiment 1 the adaptable block had 50 trials against 100 in the fixed block.
- **Selection confounded with difficulty.** The authors could not test whether choosing the detailed view improved accuracy on those trials, because it was chosen on harder trials (General Discussion).
- **Pooled analysis.** It pools only this lab's own studies of one paradigm. It is not an independent meta-analysis.
- **Explanation type.** The explanations are exact displays of the aid's own calculation. Whether the results carry over to generated rationales, which may not reflect the underlying computation, is untested.
