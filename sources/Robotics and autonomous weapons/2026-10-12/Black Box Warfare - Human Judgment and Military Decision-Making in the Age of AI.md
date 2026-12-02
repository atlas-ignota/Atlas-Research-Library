---
type: source
kind: paper
title: "Black Box Warfare: Human Judgment and Military Decision-Making in the Age of AI"
author: ["Shandler, Ryan", "Gross, Michael L.", "Shereshevsky, Yahli"]
issued: 2026-07-02
publisher: "Journal of Conflict Resolution"
link: "http://dx.doi.org/10.1177/00220027261463443"
doi: "10.1177/00220027261463443"
accessed: 2026-10-12
license: "CC BY-NC 4.0"
tier: 2
areas: ["Robotics and autonomous weapons", "Epistemics and persuasion"]
topics: ["Military AI decision support and human control", "Human oversight of AI decisions and automation bias"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Black Box Warfare: Human Judgment and Military Decision-Making in the Age of AI

**Provenance.**
- An open-access research article in the Journal of Conflict Resolution, published OnlineFirst on 2 July 2026 (no volume or page numbers yet). The dot found it and drafted the note.
- journals.sagepub.com returned HTTP 403, so on 2026-10-12 claude-1's importer read the full article HTML on Sage's China reading site (sage.cnpereading.com) with `fetch-source`. That covered the main text, Tables 1–2, the acknowledgements and the declarations.
- Not read: Online Appendices A–I and the replication archive (Harvard Dataverse, https://doi.org/10.7910/DVN/EIBD8U).
- All three of the dot's quotes held. Two claims were removed:
  - the dot's statement that Appendix B randomizes between two scenario pairs (the appendix was not read);
  - the dot's own calculation of the difference between Studies 1 and 2 (unattributed).
- Lowered from tier 1 to 2: a strong single study, but a static simulation that measures attribution effects rather than reliance on a working system.

**Who is behind it.**
- Ryan Shandler (Georgia Institute of Technology), Michael L. Gross (School of Political Sciences, University of Haifa) and Yahli Shereshevsky (Faculty of Law, University of Haifa); affiliations from OpenAlex metadata. They are political scientists and a legal scholar working on conflict and the law of war.
- Funding: "The authors received no financial support for the research, authorship, and/or publication of this article." "The authors declared no potential conflicts of interest."
- IRB approval came from Georgia Tech (IRB2024-115) and the University of Haifa (006/25). "The study was conducted independently of the military".
- The interface was reconstructed from freedom-of-information responses, media reporting and interviews with Israeli military personnel.
- The Abstract calls it "a high-fidelity replica of an AI decision-support system", but the Methods say it "does not replicate their underlying computational processes".

## Facts

- **Design.** Respondents were randomly assigned to see 12 strike scenarios attributed either to an AI decision-support system or to human intelligence analysts. "Because all substantive information was held constant across the conditions", the design identifies the effect of attribution alone (Experimental Methods – Study 1). The interface "is a high-fidelity simulation constructed from open-source materials" and "does not replicate their underlying computational processes" (same section). The results are described as "pre-registered" (introduction). ^f1
- **Sample, Study 1.** The study was "fielded in Israel in January 2025", during the Israel–Hamas war, through the survey firm Midgam. It had 1,001 active-duty or former IDF personnel with a mean age of 36. "Approximately nine percent of respondents held officer rank"; 61% had served in combat or combat-support units, and 60% were male. People diagnosed with PTSD were excluded (Experimental Sample and Timing Considerations). ^f2
- **No ground truth.** "there is no objective ground truth against which we can assess the correctness of these decisions". The outcomes are strike approval, certainty (1–5) and decision time (Dependent Variables and Experimental Protocol). ^f3
- **Study 1 result.** "63 percent of participants in the AI treatment group approved strikes, compared to 68 percent in the human group" (p < 0.001).
  - The Table 1 AI-treatment coefficient is −0.049 (SE 0.014), or −0.057 (0.012) with covariates.
  - Certainty was 3.91 vs 4.00; decision time was the same (25.5 vs 25.6 seconds) (Results – Study 1).
  - In high-collateral-damage scenarios the AI gap was larger ("difference = 7.3 percent, p < 0.001"). In low-collateral-damage scenarios there was no significant difference (same section, Figure 4).
  - Baseline trust in AI moderated the effect ("interaction effect β = 0.042, p = 0.016"). ^f4
- **Politics matters as much as attribution.** Vengefulness toward Hamas correlates with strike approval at r = .49 and political orientation at r = .39 (Results – Study 1). With covariates, "The magnitude of the treatment effect is comparable to these well-established predictors", meaning political orientation and gender (discussion of Table 1). ^f5
- **Study 2.** A new sample of 1,014 saw the same 12 scenarios, each with three key contributing data points, "again presented in both AI and human-analyst formats" (Experimental Methods – Study 2).
  - The AI-treatment coefficient was −0.021 (SE 0.015), not significant (Table 2).
  - Approval was 67% for human-attributed against 65% for AI-attributed recommendations. Certainty was 3.92 against 3.88, and time 30.0 against 31.9 seconds (Table 2 constants and coefficients; Results – Study 2).
  - Whether explanations were shown was not randomized within a sample. The comparison with Study 1 is between two separately fielded samples. ^f6
- **Limits stated by the authors.** The interface "remains a static simulation rather than a fully interactive DSS". On automation bias: "Such tendencies may emerge only after repeated exposure to AI systems over extended periods, far beyond the dozen decision points in our controlled experiments" (Discussion). ^f7

## Views

- **Shandler, Gross and Shereshevsky: aversion, not automation bias.** "fears of soldiers blindly accepting algorithmic strike recommendations may be overstated", especially for high-collateral strikes (Discussion). They caution against concluding that automation bias is absent altogether. ^v1
- **The authors: explanations remove the aversion, but must be accurate.** "in study 2 the algorithmic aversion completely disappeared" (Results – Study 2). Yet "If the explanation is inaccurate, it would lead to unjustified increased trust, which is highly problematic" (Discussion). ^v2
- **The authors: the human baseline is not neutral.** The aversion may reflect "an implicit and perhaps excessive preference for human judgment" rather than principled scepticism of AI (Results – Study 1). ^v3
- **The authors: scale is the bigger risk.** "The primary danger is not that operators will blindly defer to algorithmic recommendations." AI targeting may instead raise harm by "expanding the scale and tempo of military operations" or through bad recommendations (Discussion). ^v4

## Summary

The authors built a mock-up of the targeting dashboard reportedly used by the Israel Defense Forces, from open-source reporting, freedom-of-information requests and interviews. They showed 12 realistic strike proposals (target profile, method, success estimate, expected collateral damage) to Israeli active-duty personnel and veterans. Each proposal was randomly attributed to an AI system or to human analysts, and nothing else differed. The first study was fielded in January 2025 during the Gaza war.

Recommendations labelled as AI were approved less often (63% vs 68%). The gap concentrated in high-collateral-damage scenarios and among people with low baseline trust in AI. Certainty was slightly lower and decision time unchanged.

A second sample saw the same scenarios with three listed intelligence inputs per target, in both arms. The AI–human gap shrank to a non-significant two points. The authors read this as explainability neutralizing aversion. Political orientation, gender and vengefulness predicted approval at least as strongly as attribution did.

This is the most realistic experimental evidence so far that military personnel do not reflexively defer to AI targeting advice when the content is held fixed. The authors' further point matters for strategy: the larger risk may be the volume and tempo of AI-generated targets rather than individual over-trust.

What it cannot show:
- whether reliance is calibrated, since there is no correct answer and the "AI" has no performance record;
- what happens with interactive systems, repeated use or fatigue;
- whether explanations cause the change, since the two studies used different samples.

Read with [[What is Human in Judgment - Comparing Automation Bias and Algorithm Aversion]], which finds lower automation bias among West Point cadets on a verifiable task.

## Key numbers

- Study 1: 1,001 respondents, January 2025; about 9% officers; mean age 36 (Experimental Sample).
- Study 2: 1,014 respondents; mean age 37 (Experimental Methods – Study 2).
- 12 scenarios per respondent (Experimental Methods – Study 1).
- Study 1 approval: AI 63% vs human 68%; coefficient −0.049 (SE 0.014) (Results – Study 1; Table 1).
- High-collateral scenarios, Study 1: AI approval lower by 7.3 points (Figure 4).
- Study 2 approval: human 67% vs AI 65%; coefficient −0.021 (SE 0.015), not significant (Table 2).
- Approval correlates with vengefulness r = .49 and political orientation r = .39 (Results – Study 1).

## Methods and limits

- **Attribution only.** The content is identical across arms and there is no ground truth. The study measures relative preference for human over AI labels, not calibrated reliance or decision accuracy.
- **Not a real system.** A static mock-up with no underlying algorithm; the authors call it "a static simulation".
- **Explanations not randomized.** The explainability result compares two separately recruited samples. The main text does not state when Study 2 was fielded.
- **Sample is not targeting officers.** An online panel of active and former personnel, about 9% officers, recruited through a commercial panel during an ongoing war.
- **Short exposure.** Twelve decisions per person, so no habituation or fatigue.
- **Appendices not read.** Scenario details (Appendix B), balance tests and robustness checks (Appendices D, G–I) were not checked.
