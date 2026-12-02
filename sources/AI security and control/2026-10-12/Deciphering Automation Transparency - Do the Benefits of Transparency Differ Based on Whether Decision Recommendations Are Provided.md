---
type: source
kind: paper
title: "Deciphering Automation Transparency: Do the Benefits of Transparency Differ Based on Whether Decision Recommendations Are Provided?"
author: ["Gegoff, Isabella", "Tatasciore, Monica", "Bowden, Vanessa K.", "Loft, Shayne"]
issued: 2025-02-03
publisher: "Human Factors: The Journal of the Human Factors and Ergonomics Society"
link: "https://doi.org/10.1177/00187208251318465"
doi: "10.1177/00187208251318465"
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

# Deciphering Automation Transparency: Do the Benefits of Transparency Differ Based on Whether Decision Recommendations Are Provided?

**Provenance.**
- A peer-reviewed article in *Human Factors*, published online on 3 February 2025 and printed in the August 2025 issue (vol. 67, no. 8, pp. 776–794).
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer used `fetch-source` to read the full text from Europe PMC (PMC12231875, full-text XML), including the funding and conflict statements. All four of the draft's quotes were checked and all held. The draft cited page numbers, but the text read has no page markers, so section names are used instead. Supplemental Materials 1–2 (signal-detection measures, order effects) were not read.
- Lowered from tier 1 to 2: a single laboratory experiment with students.

**Who is behind it.**
- All four authors are at the University of Western Australia (UWA) School of Psychological Science. Gegoff is a PhD and master's student, Tatasciore a postdoctoral research associate, Bowden a senior lecturer and Loft a professor (Author Biographies).
- Funding: "This research was supported by an Australian Research Council Future Fellowship (FT190100812) awarded to Loft." Conflicts: "The author(s) declared no potential conflicts of interest".
- The information displays were "informed via consultation with subject matter experts at the Australian Defense Science and Technology Group" (The Current Study). The lab built the uninhabited-vehicle (UV) task and studies it repeatedly; see [[Adaptable Automation Transparency - Should Humans Be Provided Flexibility to Self-Select Transparency Information]].

## Facts

- **Design.** "One hundred and forty-two students" were randomly assigned to no (n = 46), medium (n = 48) or high (n = 48) additional information. Whether the system gave a recommendation was varied within subjects, over 120 trials (Method, Participants; Uninhabited Vehicle Management Task). ^f1
- **Accuracy of the aid.** The correct UV was recommended on 82.5% of trials. The displayed information was accurate on 65%. On 17.5% it was inaccurate but the recommendation was still correct, and on 17.5% the inaccuracy led to a wrong recommendation (Table 2). Half of all information errors were therefore harmless to the recommendation, by design, "to minimize participants selecting the alternative UV when they detected any type of information error" (Decision Recommendation). ^f2
- **Recommendations helped.** Selection accuracy was higher with recommendations (.89) than without (.85), F(1,139) = 27.0, p < .001. Correct decisions were faster with recommendations (16.1 s vs 17.4 s). For accuracy there was no information × recommendation interaction: "no interaction, F (2,139) = 1.30, p = .28" (Results, UV Selection Accuracy; Correct Decision Time). ^f3
- **Planned comparisons.** With recommendations, accuracy was higher when additional information was present (.91) than absent (t(140) = 2.76, p = .01, d = .50). Without recommendations there was no difference (Results, UV Selection Accuracy). The authors run these comparisons despite the non-significant interaction, as an a priori replication check (Data Analysis and Statistics). ^f4
- **Checking the information.** Participants were "better able to discriminate whether information was accurate when recommendations were not provided ( M = .94, SD = .06) compared to provided ( M = .93, SD = .07)", p = .04 (Results, Information Accuracy Discrimination). ^f5
- **Time cost.** "Participants made slower correct decisions when additional information was present" (mean 17.8 s) than when it was absent (14.2 s), t(140) = 3.77, p < .001. High information was faster than medium (15.7 s vs 19.9 s) and lowered workload relative to medium (Results, Correct Decision Time; Workload). High information also raised trust relative to medium (Trust). ^f6

## Views

- **The authors: scrutiny drops when advice is given.** "Individuals scrutinized additional information more when not provided decision recommendations, potentially indicating a higher expected value of processing that information." But "additional information only improved performance when accompanied by recommendations to support decisions" (Abstract, Conclusion). ^v1
- **The authors: keep explanation and recommendation together.** "it may still prove advantageous to provide additional information with decision recommendations (i.e., transparency) to support decision making" (Limitations and Conclusions). The authors also report "no support for our core prediction that the benefit of additional information would be greater when no recommendations were provided" (Discussion). ^v2
- **The authors: display design matters more than amount.** High information beat medium on speed and workload "likely because our high additional information design, despite presenting more information, allowed for efficient information processing by using simple graphical symbols" (Discussion). ^v3

## Summary

Earlier transparency studies always bundled the explanation with a recommendation. This experiment separates the two. Students chose which of two uncrewed vehicles should run simulated missions. Between subjects they saw no, medium or high "additional information" about how the system scored the vehicles. Within subjects, the system either recommended a vehicle or did not. The information was sometimes wrong, and half of those errors did not change the right answer, so spotting an error was not enough to reject the recommendation.

Recommendations made choices more accurate and faster. The extra information slowed decisions overall, although the richer, symbol-based "high" display was faster and less taxing than the "medium" one. When no recommendation was given, participants were slightly better at judging whether the information itself was accurate (.94 vs .93), which the authors read as closer scrutiny. Planned comparisons showed the information improved vehicle choice only when a recommendation was also present. The formal interaction test was not significant, however, so the study does not establish that the benefit truly differs between the two conditions.

The useful point is that checking an AI's reasoning and making the right final decision are different outcomes, and they can move in different directions. A recommendation reduces scrutiny of the underlying information slightly but still improves decisions. The evidence is narrow: novices, a 2.5-hour laboratory session, feedback after every trial, and an aid whose explanation exactly reflects its computation.

## Key numbers

- 142 students recruited (46 / 48 / 48 across information conditions), 120 trials each, a 2.5-hour session (Method; Procedure).
- Aid accuracy: correct recommendation on 82.5% of trials, accurate information on 65% (Table 2).
- Selection accuracy .85 without and .89 with recommendations. The information × recommendation interaction gave p = .28 (Results).
- Information-accuracy discrimination .94 without and .93 with recommendations, p = .04 (Results).
- Correct decision time 14.2 s with no information and 17.8 s with information; 19.9 s for medium and 15.7 s for high (Results).

## Methods and limits

- **Exclusions do not match the degrees of freedom.** The Results say data were excluded from three participants: "two careless responders in the no additional information condition" and "one participant from the medium additional information condition". Yet the ANOVAs report F(2,139), the present-versus-absent tests t(140), and the medium-versus-high tests t(94). These degrees of freedom fit the full 142 (46/48/48) rather than 139. It is unclear whether the exclusions were applied.
- **Inference rests on planned tests.** The "only with recommendations" conclusion comes from planned simple comparisons, not from a significant interaction.
- **Participants and feedback.** Novice students. The authors flag that immediate feedback after each trial "may have influenced task outcomes" (Limitations and Conclusions).
- **Explanation type.** The explanations are exact displays of the system's calculation. Generated rationales that may not reflect the underlying computation are not tested.
- **Unread supplements.** Supplemental analyses (signal detection, order effects) were not read.
