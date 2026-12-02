---
type: source
kind: paper
title: "Predicting Return-to-Manual Performance in Lower- and Higher-Degree Automation"
author: ["Griffiths, Natalie", "Bowden, Vanessa K.", "Wee, Serena", "Loft, Shayne"]
issued: 2025-02-27
publisher: "Human Factors: The Journal of the Human Factors and Ergonomics Society"
link: "https://doi.org/10.1177/00187208251323101"
doi: "10.1177/00187208251323101"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control"]
topics: ["Automation transparency and manual fallback"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Predicting Return-to-Manual Performance in Lower- and Higher-Degree Automation

**Provenance.**
- A peer-reviewed article in *Human Factors*, published online on 27 February 2025 and printed in the September 2025 issue (vol. 67, no. 9, pp. 877–896). The article states a CC BY 4.0 licence, and `bib` agrees. The draft's note that aggregators disagree on the licence does not apply to the publisher's own statement.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer used `fetch-source` to read the full text from Europe PMC (PMC12329155, full-text XML), including Tables 1 and 5, the limitations, and the funding and conflict statements. All three of the draft's quotes were checked and all held. The model tables (Tables 3–4) were read only in part, and the appendices with model equations were not read.
- Lowered from tier 1 to 2: a single laboratory study with students that partly fails to replicate its predecessor.

**Who is behind it.**
- Natalie Griffiths ("currently a human factors specialist at Jacobs"; PhD from UWA in 2024), Vanessa K. Bowden, Serena Wee and Shayne Loft, all affiliated with the University of Western Australia (UWA) (Author Biographies).
- Funding: "This research was supported by an Australian Research Council (ARC) Discovery Grant (DP160100575) awarded to Loft, and an ARC Future Fellowship (FT190100812) awarded to Loft." Conflicts: "The author(s) declared no potential conflicts of interest".
- The study tests the same group's earlier claim (Griffiths et al., 2022) and reports that much of it did not replicate.

## Facts

- **Design.** 204 undergraduates, "with 102 assigned to the lower DOA and 102 to the higher DOA condition" (Method, Participants). In simulated air traffic control, the lower degree of automation (DOA) highlighted possible conflicts and the higher DOA resolved them automatically. For both, the automation "responded correctly to 24 conflicts (80% reliability), with participants required to manually intervene to six automation failures" (Current Study). There were three 30-minute automated scenarios. ^f1
- **Recovery by automation level.** "There was no difference in RTM accuracy between the higher and lower DOA conditions" (.76 lower vs .81 higher, p = .14). Participants "had slower RTM RT in the higher DOA condition" (102.6 s vs 90.5 s, d = .46). The lower DOA produced more conflict false alarms (.29 vs .17) (Results; Table 1). RTM means return to manual; RT means response time. ^f2
- **State measures.** The task paused every 3 minutes for 1–10 self-ratings of workload, fatigue, trust and engagement. "only 20% of the windows preceded automation failure" (Operator state measures). The within-person predictor is the mean of the two windows before a failure, minus the participant's mean across all 30 windows (Data Analyses). The baseline therefore includes ratings made after the failure. ^f3
- **Associations, pooled across DOA.** Each unit increase in self-relative workload made participants "1.75 times less likely" to resolve a missed conflict. Self-relative fatigue gave 1.40 and higher-than-sample fatigue 1.13. Each unit increase in self-relative trust made them 1.36 times more likely (Results, Workload; Fatigue; Trust in automation). DOA did not moderate these relationships (Discussion). ^f4
- **Replication failure.** For higher DOA, "the findings of Griffiths et al. (2022) of the predictive relationships between trust (H2) and fatigue (H4) on RTM performance were not replicated". Workload, null in 2022, now predicted accuracy (Results, Predictive Validity of Operator States for Each DOA). ^f5
- **No situation-awareness measure.** "One notable measure of cognitive state not included here is SA" (Limitations). ^f6

## Views

- **The authors: states predict, inconsistently.** "Variation in operator state measures of workload, fatigue, and trust can predict RTM performance. However, given some identified inconsistency in which states are predictive across studies, further research is needed." (Abstract, Conclusions.) ^v1
- **The authors: adaptive systems.** "Adaptive work systems could be designed to respond to vulnerable operator states to minimise RTM performance decrements" (Abstract, Applications). They concede that self-report "may not be feasible in operational settings" (Limitations). ^v2
- **The authors: the 2022 trust result looks wrong in hindsight.** The earlier finding that rising trust slowed recovery "in retrospect, was counterintuitive". The new result, that rising trust improves accuracy, fits the view that trust reflects calibrated prediction of the automation (Discussion, Lower Degree Automation). ^v3

## Summary

The study asks whether moment-to-moment self-reports of workload, fatigue, trust and engagement can predict how well an operator recovers when automation silently fails, and whether the answer depends on how much the automation does. Students supervised simulated airspace with either a highlighting aid or an automatic conflict resolver. Each aid missed 6 of 30 conflicts, which the participant then had to catch by hand.

As in earlier work, the higher degree of automation slowed recovery by about 12 seconds, though it did not reduce the share of failures caught. The lower degree of automation produced more false alarms. Across both conditions, failures were less likely to be caught after a participant's workload or fatigue rose above their own average, and after fatigue was above the sample average. Failures were more likely to be caught after trust rose above the participant's own average. The relationships did not differ by automation level. The higher-automation arm, designed to replicate the group's 2022 study, did not reproduce the earlier trust and fatigue effects, and a workload effect the earlier study had not found appeared.

The study is a modest, honestly reported data point on the idea of adapting AI autonomy to the overseer's state. The associations are real but unstable across studies. They come from intrusive self-reports, and they have not been turned into a tested intervention or validated on held-out data. The finding that recovery was slower, but not less accurate, under higher automation is a reminder that timing and success are separate measures of human fallback.

## Key numbers

- 204 participants (102 per condition) and six automation failures each, with 80% reliability (Method; Current Study).
- Recovery accuracy .76 (lower DOA) vs .81 (higher DOA), p = .14. Recovery time 90.5 s vs 102.6 s, d = .46 (Table 1; Results).
- Conflict false-alarm rate .29 vs .17 (Table 1).
- Trust higher with higher DOA, d = .95 (Results).
- Pooled odds-style effects: workload (self) 1.75 times less likely, fatigue (self) 1.40, fatigue (sample) 1.13, trust (self) 1.36 times more likely (Results).

## Methods and limits

- **Participants and task.** Novice undergraduates in a simplified simulator, plus a separate one-hour discrimination task beforehand (Procedure).
- **Repeated failures.** Six failures per person may teach scepticism. Compare [[The Impact of Lower Degree Automation Reliability on Higher Degree Automation Failure Detection in Simulated Air Traffic Control]], which uses a single failure for this reason.
- **Intrusive probes.** Self-report probes paused the task every 3 minutes.
- **Associations only.** The study reports in-sample hierarchical models fitted separately for each state. No held-out prediction test and no adaptive intervention are reported.
- **Baseline includes later ratings.** The within-person baseline uses ratings from the whole session, including those after each failure.
- **No situation-awareness measure.** Situation awareness was not measured. The authors also note that the full return to manual is simpler than real transitions (Limitations).
