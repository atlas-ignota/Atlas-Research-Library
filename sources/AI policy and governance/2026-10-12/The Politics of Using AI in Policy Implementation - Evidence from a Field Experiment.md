---
type: source
kind: paper
title: "The Politics of Using AI in Policy Implementation: Evidence from a Field Experiment"
author: ["Margalit, Yotam", "Raviv, Shir"]
issued: 2026
publisher: "British Journal of Political Science"
link: "http://dx.doi.org/10.1017/S0007123425101282"
doi: "10.1017/s0007123425101282"
accessed: 2026-10-12
license: "CC BY-NC 4.0"
tier: 2
areas: ["AI policy and governance", "Epistemics and persuasion"]
topics: ["AI adoption in government"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# The Politics of Using AI in Policy Implementation: Evidence from a Field Experiment

**Provenance.** A peer-reviewed open-access article in the British Journal of Political Science, vol. 56, e13, pp. 1–23. It was received 9 January 2025, accepted 11 December 2025, and published online 10 March 2026 (Cambridge article page; `bib` gives the year only). Replication data are on Harvard Dataverse (https://doi.org/10.7910/DVN/E54HQW). The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole publisher PDF (from the `oa-url`) and checked every quote. The supplementary information (SI tables cited below) and the replication data were not read. Locations are section headings.

**Who is behind it.**
- Yotam Margalit: Tel Aviv University and King's College London.
- Shir Raviv: Tel Aviv University; corresponding author.
- Funding: "This work was supported by the Edmond and Lily Safra Center for Ethics", plus an ISF grant (1888/22) to Margalit.
- Competing interests: "None to disclose."
- IRB-approved and pre-registered for the main analyses.
- The design used deception (identical tasks under different labels; a follow-up from an ostensibly different requester), followed by a debrief.
- The authors' normative stance favours democratic public input into AI governance.

## Facts

- Design: "We invited 2,375 American workers to perform paid tasks" on Amazon Mechanical Turk (MTurk) and tracked them over three survey waves. The pre-treatment survey ran "In February 2023". "Among the participants who were invited to perform further tasks, 1,502 completed" the post-treatment survey (Experimental Design; Sample). ^f1
- The design crossed three treatments:
  - a human or algorithmic "boss" assigning the task;
  - assignment to the preferred or the less-preferred task;
  - task content: positive AI information, negative AI information, or placebo fashion information.

  Whatever the label, "the eventual task they were assigned to carry out was exactly the same one" (Experience with ADM). The follow-up came "4–7 days after carrying out the task" (Exposure to information about AI). ^f2
- No effect of experience on attitudes: "the coefficient of ADM is consistently very small and below statistical significance, ranging from 0.001 (t = 0.065) to 0.010 (t = 1.351)" (Effects of Experience on Attitudes; Table 1). ADM is algorithmic decision-making. ^f3
- Experience did change behaviour. Workers assigned by an algorithm "were less satisfied with their assignment (p < 0.001), put less effort into performing the task (p < 0.05), and were significantly less likely to correctly classify the comments (p < 0.1)" (Effects of Experience on Attitudes). ^f4
- Information effect: compared with fashion information, workers given positive AI information "moved 0.043 to 0.045 points along the standardized scale towards supporting the use of the technology in public policy decision making", measured days later (Effects of Information on Attitudes). ^f5
- By domain: positive information made workers "12 percentage points more likely to support the use of AI for deciding where to increase enforcement (p < 0.01)". Negative information made them "8 percentage points less likely" (p < 0.05), relative to no AI information. Footnote 18: "This analysis was not pre-registered." In punishment domains such as parole and restraining orders, the information "had little effect" (Effects of Information on Attitudes). ^f6
- Sample context: "only 15 per cent of participants were familiar with ChatGPT". The baseline showed "no significant difference in attitudes towards AI policy between Democrat and Republican workers" (Data and Measures; Effects of Information on Attitudes). ^f7
- Attrition: non-completers were assigned either their baseline score or their immediate post-exposure score. The authors report "our main findings are robust to these different assumptions" (Effects of Information on Attitudes; Table SI-10, not read). ^f8

## Views

- **Margalit and Raviv: public input on AI can be informed.** "The results highlight the promise of incorporating public input into AI governance" (Abstract). Their reason is that attitudes moved in the direction of the information, even against prior dispositions, and not merely with personal experience. ^v1
- **The authors: the window may close.** "These findings point to an opportunity – perhaps only a temporary one – to create a broad coalition that spans across the political spectrum". "the period of openness to information and to meaningful updating of views may be fleeting", because AI regulation could become politicised like climate change or vaccines (Discussion). ^v2
- **The authors: not easily manipulated.** The shifts were "limited and mostly concentrated in certain policy domains"; "it is not the case that their attitudes on this topic are easily swayed and manipulable" (Effects of Information on Attitudes). ^v3

## Summary

The experiment asks what drives public attitudes toward governments using AI to make implementation decisions such as policing, parole, food stamps and shelters. Is it personal experience with algorithmic decision-making, or information about AI's implications?

In February 2023 about 1,500 US MTurk workers were randomly hired and assigned to tasks by either an algorithm or a named HR person, and given either their preferred or their less-preferred task. They then rated expert comments that were positive about AI, negative about AI, or about fashion. Days later an apparently unrelated survey measured support for algorithmic decision-making across eight policy domains.

Experience with an algorithmic boss changed behaviour (lower satisfaction, effort and accuracy) but not policy attitudes. Information did change attitudes, in the direction of its content and even against prior dispositions. Positive information had the stronger effect. The shifts were small overall, largest for resource-allocation and enforcement-placement decisions, and near zero for punishment of individuals.

The authors read this as support for meaningful public input into AI governance, and as a warning that the current non-partisan openness may not last. The most relevant point is about persuasion: short exposure to expert claims about AI moved policy attitudes for days, regardless of prior view.

## Key numbers

- 2,375 invited; 1,502 completed the post-treatment survey; February 2023 baseline; follow-up 4–7 days after the task (Experimental Design; Sample).
- ADM effect on the attitude index: 0.001 to 0.010, not significant (Table 1).
- Positive AI information: +0.043 to +0.045 on the standardised scale (Effects of Information on Attitudes).
- Enforcement placement: +12 percentage points (positive information) and −8 percentage points (negative information), from a non-pre-registered analysis (Effects of Information on Attitudes, n. 18).
- Manipulation check: over 73% in the algorithm condition identified the algorithm as decision maker, against 10% in the human condition (Effects of Experience on Attitudes).

## Methods and limits

- MTurk workers, not a representative sample. The authors say baseline views "closely mirror" national surveys but do not show that here. Very active workers were excluded.
- Low stakes: a $1 versus $3 task. Each "boss" made a single decision. Information came from 2018 Pew expert comments, before ChatGPT was widely known.
- Outcomes are self-reported attitudes measured within about ten days. Nothing measures persistence beyond that or behaviour toward real policy.
- The headline domain effects come from an analysis that was not pre-registered.
- The attrition bounds use specific imputation assumptions, not worst-case bounds.
- A null result for experience in this setting does not show that experience never matters. The authors themselves suggest the effect may be task-specific (Discussion).
