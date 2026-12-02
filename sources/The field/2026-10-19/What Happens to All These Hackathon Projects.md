---
type: source
kind: paper
title: "What Happens to All These Hackathon Projects?"
author: ["Nolte, Alexander","Chounta, Irene-Angelica","Herbsleb, James D."]
issued: 2020-10-14
publisher: "Proceedings of the ACM on Human-Computer Interaction"
link: "https://doi.org/10.1145/3415216"
doi: "10.1145/3415216"
accessed: 2026-10-19
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
tier: 2
areas: ["The field"]
topics: ["Evaluating research and talent programmes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# What Happens to All These Hackathon Projects?

**Provenance.** Author-hosted accepted paper read for introduction, methods, continuation results, discussion and limitations. Printed subtitle: Identifying Factors to Promote Hackathon Project Continuation. Found through hackathon evaluation searches. DOI helper verified the work and returned the shorter title above. [Open author PDF](https://alexandernolte.github.io/download/Nolte%20et%20al.%20(2020)%20What%20Happens%20to%20All%20These%20Hackathon%20Projects%20-%20Identifying%20Factors%20to%20Promote%20Hackathon%20Project%20Continuation.pdf).

**Who is behind it.** HCI/CSCW researchers at Tartu and Carnegie Mellon; acknowledges Sloan Foundation and European Regional Development Fund support. Archival research on Devpost/GitHub, separate from Apart. It examines technical project continuation, not research careers.

## Facts

- The methods report “73 hackathons”, 1,912 participants and 592 unique projects; events occurred April 11–May 11, 2018, with the Devpost snapshot collected May 11 (p.145:6, §3.2). Original archival dataset description. ^f1
- Commit-activity proportions are “35.30%” after the event, “17.06%” by day six and “3.55%” after five months (p.145:10, §3.5). These are technical activity measures for linked repositories, not fractions of participants working in the field. Original analysis. ^f2
- The descriptive section instead lists 23 non-collegiate and 55 collegiate events, totaling 78 rather than the methods' 73 (p.145:11, §4.1). The introduction rounds five-month continuation to about 5%, unlike §3.5's 3.55%. Original paper, unresolved discrepancies. Exact anchor: “55 events”. ^f3

## Views

- The authors argue that short and longer continuation have different correlates: preparation/prizes correlate with early activity, while skill match, diversity and reach ambitions correlate with longer continuation (§§4–6). Observational interpretation, not a demonstrated causal effect. ^v1

## Summary

This study links hackathon project and team records to subsequent GitHub activity, using logistic regression for early continuation and survival analysis for later activity. It offers a useful objective proxy that contrasts with participant intention or event satisfaction. Most linked projects show no continued commit activity, and measured activity decays sharply. However, code work can migrate to another repository or become private, while useful learning and networking can occur without project continuation. The analysis has neither career tracking nor a comparison group that identifies whether hackathon participation creates new researchers. Internal count and endpoint discrepancies require preserving the section-specific figures.

The authors interpret early polishing and longer development as potentially different activities. Their explanatory variables include preparation, team composition, perceived skills, project requirements, intentions and prizes. The finding that some correlates differ across time windows is more informative than treating any post-event commit as a lasting outcome. Still, these variables are measured through available platform records and cannot capture all prior relationships, resources or reasons for attending. The authors themselves call for experiments and qualitative follow-up. The study's appropriate contribution here is an evaluation framework and an observed pattern within its sample, rather than an estimate of the return to AI-safety field-building spending.

## Key numbers

- Methods: 73 events, 1,912 people, 592 projects (p.145:6); descriptive event categories total 78 (p.145:11).
- Continuation activity: 35.30% after event, 17.06% by day six, 3.55% after five months (§3.5, p.145:10).

## Methods and limits

- Public linked Devpost/GitHub coverage; mutable self-described skills; unobserved motivation and off-platform work; no identified causal relationships (§5.3, pp.145:19–20).
- Full text unavailable: the author PDF's permissions notice says “requires prior specific permission and/or a fee” for copying outside its limited permission (p.145:1). The helper's ACM policy URL is not a Creative Commons grant. No full reproduction made.
