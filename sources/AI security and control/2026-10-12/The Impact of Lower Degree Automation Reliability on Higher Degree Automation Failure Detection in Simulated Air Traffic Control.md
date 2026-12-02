---
type: source
kind: paper
title: "The Impact of Lower Degree Automation Reliability on Higher Degree Automation Failure Detection in Simulated Air Traffic Control"
author: ["Bowden, Vanessa K.", "Gegoff, Isabella", "Kilpatrick, Philippe J.", "Loft, Shayne"]
issued: 2025-04-21
publisher: "Human Factors: The Journal of the Human Factors and Ergonomics Society"
link: "https://doi.org/10.1177/00187208251335536"
doi: "10.1177/00187208251335536"
accessed: 2026-10-12
license: "CC BY-NC 4.0"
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

# The Impact of Lower Degree Automation Reliability on Higher Degree Automation Failure Detection in Simulated Air Traffic Control

**Provenance.**
- A peer-reviewed article in *Human Factors*, published online on 21 April 2025 and printed in the November 2025 issue (vol. 67, no. 11, pp. 1121–1135).
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer used `fetch-source` to read the full text from Europe PMC (PMC12515260, full-text XML), including Tables 1–3 and the funding and conflict statements. All three of the draft's quotes were checked and all held.
- Lowered from tier 1 to 2: a single laboratory experiment with students and one failure event per participant.

**Who is behind it.**
- Vanessa K. Bowden (senior lecturer), Isabella Gegoff (PhD student) and Shayne Loft (professor) are at the University of Western Australia. Philippe J. Kilpatrick "currently works as a senior human performance specialist for AirServices Australia" (Author Biographies).
- Funding: "This research was supported by Australian Research Council Discovery Grant DP160100575 awarded to Loft from the Australian Research Council, and Future Fellowship FT190100812 awarded to Loft from the Australian Research Council." Conflicts: "The author(s) declared no potential conflicts of interest".

## Facts

- **Design.** 192 undergraduates were randomly allocated to four conditions (n = 48 each). Each completed one 30-minute manual and one 30-minute automated air-traffic-control scenario. "Automation failed only once" (Introduction, The Current Study), on the ninth conflict, 26 min 20 s into the automated scenario (Conditions). The failure was an omission: lower-degree automation (DOA) failed to highlight the conflicting pair, and higher-DOA failed to resolve it. ^f1
- **The four conditions.** In L<sub>F</sub>, only highlighting was provided, and it failed. In H<sub>F</sub>, only automatic resolution was provided, and it failed. LH<sub>F</sub> had both, with only resolution failing. L<sub>F</sub>H<sub>F</sub> had both, with both failing (Table 1). ^f2
- **Misses on the failure event.** Five of 48 missed it in H<sub>F</sub> (.10), 25 of 48 in L<sub>F</sub> (.52), 1 of 48 in LH<sub>F</sub> (.02) and 12 of 48 in L<sub>F</sub>H<sub>F</sub> (.25) (Table 2, "Failure event miss rate"). L<sub>F</sub> vs H<sub>F</sub>: χ² = 19.4, p < .001. LH<sub>F</sub> vs H<sub>F</sub>: p = .092. L<sub>F</sub>H<sub>F</sub> vs H<sub>F</sub>: p = .061 (Failure Event Performance). ^f3
- **Speed and false alarms.** When highlighting stayed reliable, participants were "faster to intervene to the failure" than with resolution alone (mean difference 23.6 s, d = .68). Response times exist only for those who did not miss (Failure Event Performance). Highlighting also brought more false alarms on near-misses (+.09 for LH<sub>F</sub> and +.10 for L<sub>F</sub>, compared with H<sub>F</sub>) (Near-Miss False Alarms). ^f4
- **Highlighting helps when it works.** Within L<sub>F</sub>, reliable highlighting cut the miss rate on other conflicts by .04 and response time by 10.0 s compared with manual work (All Other Conflicts). ^f5
- **No subjective explanation.** Workload, task disengagement and trust did not differ by condition. In L<sub>F</sub>H<sub>F</sub>, trust in highlighting was lower than trust in resolution (Questionnaires). ^f6

## Views

- **The authors: highlighting changes how people monitor.** "Our preferred explanation for poorer automation failure detection with lower-DOA (L F ) compared to higher-DOA (H F ) is that the provision of lower-DOA fundamentally changed the strategy that participants used to monitor automation, leading participants to rely on aircraft highlighting to direct their attention" (Discussion). They rule out workload, disengagement, trust and attention capture by other highlighted aircraft as explanations. No eye-tracking or other attention measure was recorded, so the strategy account is an inference. ^v1
- **The authors: combining layers cuts both ways.** Combined presentation "could be beneficial when higher-DOA fails but lower-DOA remains reliable", but "both DOA components failing simultaneously (L F H F ) led to poorer failure detection compared to higher-DOA alone" (Future Directions and Conclusions). Designers "should carefully consider, as a function of specific task context, how different combinations of DOA presentation are likely to impact human monitoring strategies and recovery from automation failure" (same section). ^v2
- **The authors: one failure is more realistic.** "repeated failures likely artificially increase human skepticism of automation". They accept "reduced statistical power" as the trade-off (Introduction, The Current Study). ^v3

## Summary

The study tests whether a simple supporting automation layer helps people catch the failure of a more capable layer above it, and what happens when both fail together. In simulated en-route air traffic control, a lower-degree aid highlighted aircraft pairs at the same altitude on crossing paths (true conflicts and near-misses alike). A higher-degree aid resolved conflicts automatically. Each participant faced exactly one automation failure late in a 30-minute scenario.

With highlighting alone, half the participants missed the unhighlighted conflict, five times the miss rate with automatic resolution alone. This reverses the usual finding that higher automation makes failures harder to catch. With both aids and only the resolver failing, the still-working highlight drew attention to the unresolved pair. Participants then intervened about 24 seconds faster and missed it less often, though the miss-rate difference was not significant. When both aids failed together, a quarter missed it, more than with the resolver alone (p = .061).

The authors argue that highlighting reorganised how people scanned the display: they came to rely on the highlight to tell them where to look. A helpful cue therefore becomes a shared blind spot when it fails at the same time as the system it was meant to check. Workload, boredom and trust did not explain the pattern.

This is controlled evidence that layered automation does not give independent protection when the human's attention depends on one of the layers. Correlated failure between an AI system and its monitoring aid can leave oversight worse than having no aid. The result comes from novices in a short, simplified simulation, with one binary outcome per person and only omission failures. The authors note that errors of commission may be harder to catch.

## Key numbers

- 192 participants, 48 per condition. One failure event per participant, in a 30-minute scenario (Method; Conditions).
- Failure-event miss rates: H<sub>F</sub> .10 (5/48), L<sub>F</sub> .52 (25/48), LH<sub>F</sub> .02 (1/48), L<sub>F</sub>H<sub>F</sub> .25 (12/48) (Table 2).
- LH<sub>F</sub> intervened 23.6 s faster than H<sub>F</sub> (d = .68) (Failure Event Performance).
- Near-miss false alarms were +.09 for LH<sub>F</sub> and +.10 for L<sub>F</sub>, compared with H<sub>F</sub> (Near-Miss False Alarms).

## Methods and limits

- **Low power.** One binary failure outcome per person and 48 per cell. Two of the three key comparisons are non-significant (p = .092 and .061); the authors stress practical effect sizes.
- **Participants and task.** Novice undergraduates in a simplified simulator (fixed speeds, one-way routes) and a session of about 2.5 hours.
- **Omission only.** Only omission failures were tested. The authors name commission errors (false highlights, wrong interventions) as future work (Future Directions).
- **No attention measure.** The attention-strategy account rests on elimination of alternatives, not on gaze data.
- **Built-in correlation.** The correlated failure in L<sub>F</sub>H<sub>F</sub> is imposed by the experimenters. A combined condition in which only highlighting fails was "not possible to include" (Conditions).
