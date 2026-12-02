---
type: source
kind: paper
title: "Agent Transparency, Situation Awareness, Mental Workload, and Operator Performance: A Systematic Literature Review"
author: ["van de Merwe, Koen", "Mallam, Steven", "Nazir, Salman"]
issued: 2022-03-11
publisher: "Human Factors: The Journal of the Human Factors and Ergonomics Society"
link: "https://doi.org/10.1177/00187208221077804"
doi: "10.1177/00187208221077804"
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

# Agent Transparency, Situation Awareness, Mental Workload, and Operator Performance: A Systematic Literature Review

**Provenance.**
- A peer-reviewed systematic review in *Human Factors*, published online on 11 March 2022 and printed in the January 2024 issue (vol. 66, no. 1, pp. 180–208).
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer used `fetch-source` to read the full text from Europe PMC (PMC10756021, full-text XML): the main text, the opening of Table 1, the acknowledgments and the biographies. All four of the draft's quotes were checked and all held. The supplemental material and most of Tables 1–2 were not read.
- Lowered from tier 1 to 2: a qualitative review of 17 studies with a January 2021 search cutoff. It is a useful evidence map but not a core source.

**Who is behind it.**
- Koen van de Merwe is a principal researcher at DNV Group R&D (Høvik, Norway) and a PhD student in Nautical Operations at the University of South-Eastern Norway. Steven Mallam (Associate Professor of Maritime Human Factors) and Salman Nazir (Professor in Training and Assessment) are at the University of South-Eastern Norway (Biography).
- No funding or conflict-of-interest statement appears in the text read. The acknowledgments thank a DNV Group R&D colleague.
- The authors favour transparency as a design principle. Their worked example of an autonomous maritime anti-collision agent cites a DNV publication (Practical Implications).

## Facts

- **Search.** Only peer-reviewed studies published "between the 1st of January 2000 and the 5th of January 2021 (the sample date)" were eligible. Grey literature and non-English work were excluded (Method, Database Search and Data Screening). The search found 1,714 records (139 duplicates), and 59 went to full-text review. The final set was 17: "11 journal articles and six conference papers" (Full-Text Review). The oldest included study is from 2014 (Limitations). ^f1
- **Screening.** "The full-text review was performed by the first author". "A subset of 25 full-text papers out of the 59 papers were reviewed independently by the other authors", and "Any disagreements were resolved" (Full-Text Review). ^f2
- **Participants.** "Twelve studies (71%) in our review reported using non-subject matter experts as participants". "Only four studies (23%) used subject matter experts": licensed nuclear control-room operators, airline pilots, and, in two studies, automobile drivers. Sample sizes ranged "from 10 to 176 participants" (Discussion). ^f3
- **Domains.** "The domain which had most focus on transparency research is the military (53%)", mostly UAV operations and ground-troop support (Research Domains). ^f4
- **Three human roles.** Six studies (35%) had participants respond to the agent's proposals, five (30%) supervise automation with manual intervention, and in six (35%) "participants were tasked with only monitoring the automation" (Human-Automation Interaction Type). ^f5
- **Monitoring-only evidence is thin.** For monitoring tasks, "None of the other studies captured operator performance" except one, which found no differences (Transparency and Human-Automation Interaction types). ^f6
- **A negative case.** In Skraaning and Jamieson's (2021) third experiment, plant-wide agent-like automation was made transparent through dedicated separate displays. That experiment "found no effects for SA, workload, and operator performance, and even reduced performance for detecting and verifying events" (Discussion). This repeats Skraaning and Jamieson (2021), which was not read here. ^f7
- **No pooled estimate.** Differences in statistical reporting "prohibited a more rigorous quantitative comparison" (Limitations). Only five of the 17 studies measured situation awareness, workload and performance together (Discussion). ^f8

## Views

- **The authors: benefits where humans evaluate proposals or supervise.** "Our data suggests a promising effect of automation transparency on Situation Awareness and operator performance, without the cost of added mental workload, for instances where humans respond to agent-generated proposals and where humans have a supervisory role" (Abstract, Conclusion). The authors hedge: there are "subtle variations" by task, agent type, level of disclosure and display integration (Conclusions). ^v1
- **The authors: monitoring only is unclear.** "For monitoring automation, the relationship between the HF variables and transparency is somewhat unclear" (Discussion). ^v2
- **The authors: integrate transparency into primary displays.** They attribute the Skraaning and Jamieson null result to "operator capacity issues in simultaneously monitoring the process and the agent, in addition to the attention-grabbing effect of the (separate) transparency interface" (Discussion). They recommend integration into "existing HMI solutions (i.e., primary task displays)" (Practical Implications). ^v3
- **The authors: self-rated awareness may mislead.** In Roth et al. (2020) an objective probe (SAGAT) found a transparency benefit and a self-rating (SART) did not. The authors suggest that "the SART is more an indicator of confidence in one’s own SA than of SA itself" (Discussion). ^v4

## Summary

The review asks whether showing operators what an automated agent is doing, why, and what it will do next ("seeing-into" transparency) improves their situation awareness and performance without overloading them. Following PRISMA, the authors searched three databases for peer-reviewed experiments in safety-critical domains up to January 2021 and kept 17 studies. Most were military, most used students or laypeople, and samples ranged from 10 to 176.

Their most useful contribution is sorting the studies by the human's role. Where people accepted or rejected an agent's proposals, transparency tended to improve the correct acceptance and rejection of proposals without measurable extra workload. Where people supervised and could take over, results leaned positive, but one well-run nuclear control-room experiment found that separate transparency displays for plant-wide agent automation made event detection worse. Where people only monitored, few studies measured performance at all, and the picture is unclear.

The synthesis is qualitative. Inconsistent statistical reporting prevented pooling, and different measures of the same construct sometimes disagreed: a self-rating of awareness missed a benefit that an objective probe found.

The review is a pre-LLM evidence map for human oversight of autonomous agents, especially military ones. It supports a narrow claim: transparency can help when the human must act on the agent's outputs and the information is integrated into the main display. It does not support the general rule that more information means better oversight. It is weakest exactly where many AI safety cases lean: a person nominally watching an agent without a defined intervention task.

## Key numbers

- Search window 1 January 2000 to 5 January 2021. 1,714 records, 59 full texts, 17 included (11 journal articles and 6 conference papers) (Method).
- 25 of 59 full texts were dual-reviewed (Full-Text Review).
- 12 of 17 studies (71%) used non-experts and 4 (23%) used experts. Samples ranged from 10 to 176 (Discussion).
- 53% of the studies were military (Research Domains).
- Human roles: 6 responding to proposals, 5 supervising, 6 monitoring only (Human-Automation Interaction Type).
- 5 of 17 studies measured situation awareness, workload and performance together (Discussion).

## Methods and limits

- **Restricted search.** Peer-reviewed English-language experiments only. Grey literature such as research-institute reports was excluded, and the authors expect missed studies (Limitations).
- **Narrow outcomes.** Trust was excluded as an outcome (Conclusions and Future Work).
- **Single-reviewer screening.** Full-text screening was done mainly by the first author, with 25 of 59 papers cross-checked. No formal risk-of-bias rating appears in the text read.
- **No pooled estimate.** The synthesis is qualitative, with no effect-size estimate, so "trend" claims are vote-counting.
- **Dated.** The evidence predates LLM-based agents. None of the included studies tests explanations generated by a model about itself.
