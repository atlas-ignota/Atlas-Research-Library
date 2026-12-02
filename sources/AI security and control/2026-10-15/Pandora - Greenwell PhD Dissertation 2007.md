---
type: source
kind: report
title: "Pandora: An Approach to Analyzing Safety-Related Digital-System Failures"
author: ["Greenwell, William S."]
issued: 2007-05
publisher: "University of Virginia, School of Engineering and Applied Science (PhD dissertation)"
link: "http://www.cs.virginia.edu/~jck/publications/greenwell_diss.pdf"
archived: "https://web.archive.org/web/20100725235806/http://www.cs.virginia.edu/~jck/publications/greenwell_diss.pdf"
accessed: 2026-10-15
tier: 1
areas: ["AI security and control"]
topics: ["Engineering assurance cases for AI safety","AI assistance for assurance cases and hazard analysis"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Pandora: An Approach to Analyzing Safety-Related Digital-System Failures (Greenwell, PhD dissertation, May 2007)

**Provenance.** William S. Greenwell's completed PhD dissertation at the University of Virginia, dated May 2007 on its title page and approval sheet (some bibliographies give January 2007 or August 2006). Read in full text for Chapter 7, the abstract, Chapter 8 and Appendices C–D, from the Internet Archive's 25 July 2010 capture of the advisor's PDF. The live UVA URL returned HTTP 403. Found by following the lead in logs/codex-1.md (2026-10-14). There is no DOI, so the fields come from the title page (`bib: page`). The full text could not be made in this session because the conversion script was refused; the archived URL above works with `fetch-source`.

**Versions.** The April 2005 dissertation proposal is a separate document with the same title: [[Pandora - Safety-Argument Fallacy Experiment Proposal]]. The taxonomy itself and the natural-flaw survey in Chapter 5 were published as [[A Taxonomy of Fallacies in System Safety Arguments]] (ISSC 2006). No separate journal or conference paper reporting the Chapter 7 experiment was found in this pass.

**Who is behind it.** Greenwell was a UVA computer-science doctoral student. His advisor was John C. Knight, and C. Michael Holloway of NASA Langley was an informal co-adviser. The work was "funded in part by NASA Langley Research Center under grant number NAG-1-02103" (Acknowledgments, p. vii). The study evaluates the author's own taxonomy. Holloway co-developed the taxonomy, administered two of the three trials, wrote seeded Argument #2 and sat on the three-person panel that set the "correct" answers. The author scored all responses blind to group (§7.2.3). The author is frank about limitations, and much of what follows comes from his own threats-to-validity sections.

## Facts

- The completed experiment had 20 participants: "a controlled study involving twenty computer-science graduate students, engineers, and safety professionals" (Abstract, p. v). The study ran June–July 2006 in three trials, at UVA, NASA Langley and the FAA-hosted 2006 National Software and Complex Electronic Hardware (SCEH) Standardization Conference (§7.2, pp. 103–104; §7.2.3, p. 110). Original source. ^f1
- The design was "a double-blind, posttest-only control group design" (§7.2, p. 103). Participants were randomly assigned. The treatment group's packet also contained the 33-fallacy taxonomy, with instructions to read it first (§7.2.1, pp. 106–107). Table 7.1 (p. 104): 28 enrolled, 20 completed, 8 dropped out (29%). By site, UVA 11 enrolled and 9 completed, NASA Langley 12 and 8, SCEH 5 and 3. Ten completers were in each group (Table 7.10, p. 126). Original. ^f2
- The participants were mixed. At UVA, "six were computer-science graduate students, two were computer-science professors, and one was a computer-science researcher" (p. 104). At NASA Langley, "six identified themselves as engineers or scientists, one as a project manager", and one worked in mission assurance (p. 105). At SCEH, "two were systems engineers, and the third was a Ph.D. student" (p. 105). Table 7.8 (p. 123) lists 7 graduate students (3 control, 4 treatment) and 10 participants whose work is safety-related (6 control, 4 treatment). Original. ^f3
- Fallacies were planted in only two of the five arguments. For those two, "Any fallacies in the draft were either expunged or noted, and then new fallacies were injected into the argument" (§7.2.2, p. 108). "Arguments #1 and #2 were developed with this method, each of which contained four claims" (p. 109). Arguments #3–#5 were third-party arguments "sampled and incorporated into the survey with as few revisions as possible" (p. 109): Kelly's GSN conversion of the Jaguar XK8 electronic-throttle case, Storey's model chemical-plant assessment, and Kelly's GSN conversion of Adelard's nuclear trip-system case (p. 107). Original. ^f4
- Reviewers judged each claim in isolation, by answering yes or no to "Assume the evidence is true. Is the evidence sufficient to convince you that the claim is also true?" (p. 108). They worked at home and had a week (pp. 110–111). The "correct" answers came from expert consensus: "a panel of three software safety researchers consisting of the two experimenters and Kelly Hayhurst … convened to achieve a consensus, which was used as the baseline" (p. 114). "Of the 44 claims that the participants were asked to consider, only eight were considered to be valid according to the baseline responses" (§7.4.3, p. 125). Original. ^f5
- Main results, control vs treatment means (Table 7.2, p. 114). Accuracy (share of claims judged the same way as the baseline): Arg. 1 0.65 vs 0.68, Arg. 2 0.73 vs 0.88, Arg. 3 0.73 vs 0.76, Arg. 4 0.67 vs 0.79, Arg. 5 0.58 vs 0.62. Acceptance (share of claims accepted): Arg. 1 0.35 vs 0.33, Arg. 2 0.20 vs 0.13, Arg. 3 0.25 vs 0.21, Arg. 4 0.41 vs 0.28, Arg. 5 0.49 vs 0.32. Original. ^f6
- Only one difference reached significance: "the difference in accuracy rates between the control and treatment groups was significant only for Argument #2, and the differences in acceptance rates were not statistically significant for any of the arguments" (§7.3.4, p. 120). For Arg. 2, p = 0.03 (Table 7.6). Ten t-tests were run at α = 0.05, without correction for multiple comparisons. The author notes that 0.5 false positives would be expected by chance (§7.4.8, p. 129). Original. ^f7
- **The dissertation does not compare professionals with students.** No result is broken down by occupation, degree or site. The occupation table (Table 7.8) is used only to check that the two groups were balanced: "A greater proportion of participants in the control group reported that their work concerns safety-related systems, which might have affected the performance of the control group" (p. 122). The only remark about students concerns external validity: "The student participants in this experiment were each enrolled in a graduate computer-science program and would possess qualifications similar to those of a junior software engineer" (§7.4.9, p. 129). The per-participant data in Appendix D is keyed by control number, with no occupation attached (pp. 218–226). So a student–professional comparison cannot be rebuilt from the published tables. Original. ^f8
- The instrument had a defect. In the UVA trial, some premises read "It is assumed that…". "six of the nine participants in the trial rejected claims that were supported in this manner" (§7.4.5, p. 126). The wording was fixed for the later trials. When the affected claims are dropped, Arg. 3's control vs treatment accuracy becomes 0.60 vs 0.83 (Table 7.12, p. 128). The author treats this with skepticism because four of seven claims were discarded. Original. ^f9
- The author names the realism gap himself: "In practice, safety arguments are evaluated as whole entities—not by treating their claims in isolation—and reviewers are experts who are knowledgeable about the systems in question" (§7.4.9, p. 130). Reading the taxonomy "was not enforced, and so it is possible that some group members completed the survey without receiving the treatment" (§8.3.4, p. 143). Original. ^f10
- In the separate MSAW case study (Chapter 6), the author alone applied Pandora to five accidents. "in each case the Pandora analysis identified all the defects in the safety rationale for MSAW that the NTSB listed in its official findings", qualified by "the risk of hindsight bias" (§6.6, p. 99). Original. ^f11

## Views

- Greenwell concludes that the experiment, "while statistically inconclusive, suggests that the fallacy taxonomy assists the detection of fallacies in safety arguments" (Abstract and §8.4, p. 144). He attributes the lack of significance mainly to sample size (§7.5, p. 131). He judges that "additional refinement to the taxonomy or the manner in which individuals are trained to apply it might be necessary before it is suitable for commercial use" (§8.1.2, p. 136). Low-to-moderate confidence, stated by the author. ^v1
- For future trials Greenwell recommends classroom training instead of self-study, "a shorter format … consisting of one or two arguments with a more even ratio of valid to invalid claims", and, with a larger sample, assessment of "the entire argument as a whole in order to better reflect a real-world assessment" (§8.3.4, pp. 143–144). ^v2
- Greenwell argues that the small differences in background between groups favored the control group "in each case", so selection may have biased results *against* the taxonomy (§7.4.1, p. 124). ^v3

## Summary

Chapter 7 of Greenwell's dissertation is the completed form of the seeded-fallacy experiment proposed in 2005. Twenty volunteers were randomized into control and treatment groups, and only the treatment group received the safety-argument fallacy taxonomy. The volunteers were 7 computer-science graduate students plus professors, researchers, NASA engineers and scientists, a project manager, and systems engineers from an FAA-hosted conference. Each judged 44 claims across five short safety arguments (air traffic management, two nuclear trip systems, an automotive throttle and a chemical plant). For each claim they said whether its stated evidence, assumed true, was sufficient. Fallacies were deliberately injected only into the two 4-claim arguments written for the study (#1 and #2). The other three were adapted from published model cases, and the expert panel found most of their claims fallacious too. Overall, only 8 of 44 claims were judged valid.

On every argument the treatment group was nominally more accurate and accepted fewer claims. Only one difference was significant: Argument #2 accuracy, 0.73 vs 0.88, p = 0.03, among ten uncorrected tests. Read as detection of planted fallacies, the results show substantial misses even with the taxonomy. In the two seeded arguments, every claim was fallacious by the panel's baseline (Appendix D, Table D.1, baseline row, as extracted). Yet the control group accepted on average 35% and 20% of those claims, and the treatment group 33% and 13%. This is a derived reading, not a statistic the author reports as a miss rate. Responses were scored per claim with the evidence assumed true, so the task measures recognizing an inference gap, not judging evidence or reviewing a whole case.

On the question of professionals versus students: **the study reports no comparison.** Participant background was collected only to check group balance. The control group had more safety-related professionals (6 of 10 vs 4 of 10) and more logic or philosophy training. The author argues this imbalance, if anything, worked against the taxonomy.

## Key numbers

- 20 completers out of 28 enrolled; 7 graduate students, 10 safety-related occupations (Tables 7.1, 7.8; pp. 104, 123). See ^f2, ^f3.
- 44 claims across 5 arguments; fallacies injected into 2 arguments (8 claims); 8 of 44 claims valid per the expert baseline (pp. 107–109, 125). See ^f4, ^f5.
- Accuracy, control vs treatment: 0.65/0.68, 0.73/0.88, 0.73/0.76, 0.67/0.79, 0.58/0.62 (Table 7.2, p. 114). See ^f6.
- 1 of 10 tests significant (Arg. 2 accuracy, p = 0.03) (Table 7.6, p. 120). See ^f7.

## Methods and limits

- n = 10 per group. Volunteers were unpaid and self-selected, and the trials were take-home and unsupervised. The three trials used different formats (paper vs email), and the instrument defect affected only the first. ([[#^f2]]; [[#^f9]]).
- The ground truth is the consensus of three researchers, two of whom were the experimenters. Since 36 of 44 claims were "fallacious", a reviewer who rejected everything would score about 0.82 accuracy. The task's base rate is far from a real safety case, and accuracy mixes misses with false alarms.
- Claims were judged in isolation, with evidence assumed true, by mostly non-domain reviewers. This is not regulatory or independent-assessor review of a whole case ([[#^f10]]).
- There is no breakdown by student vs professional and no per-fallacy-type detection rates. Open-ended "why not" answers were collected but not analyzed quantitatively in Chapter 7.
