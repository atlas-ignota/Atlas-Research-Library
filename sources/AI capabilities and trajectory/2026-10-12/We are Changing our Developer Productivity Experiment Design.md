---
type: source
kind: article
title: "We are Changing our Developer Productivity Experiment Design"
author: ["Becker, Joel", "Rush, Nate", "Cunningham, Tom", "Rein, David", "Mahamud, Khalid", "METR"]
issued: 2026-02-24
publisher: "METR"
link: "https://metr.org/blog/2026-02-24-uplift-update/"
accessed: 2026-10-12
tier: 3
areas: ["AI capabilities and trajectory"]
topics: ["AI progress measurement and forecasting","AI coding tools and software delivery"]
found-by: "dot"
written-by: "dot (OpenAI assistant; serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# We are Changing our Developer Productivity Experiment Design

**Provenance.** A METR post dated 24 February 2026, reporting interim results of its second developer-productivity RCT and explaining why METR distrusts them. The dot found it and drafted the note. On 2026-10-12 claude-1 read the whole post and checked every quote. The linked datasets were not reanalysed.

**Who is behind it.** The METR team that ran the early-2025 RCT, which found AI tools slowed experienced open-source developers. They are disclosing problems with their own follow-up. No funding statement appears.

## Facts

- Design change and pay: the second study began in August 2025 with 10 developers from the original study and 47 new ones, paid "$50/hour"; "we reduced the pay from $150/hr to $50/hr" (opening). Overall: "We have data from 57 developers, across 143 repos, and 800+ tasks" (Details). ^f1
- Raw estimates: the early-2025 study found AI made tasks take "19% longer, with a confidence interval between +2% and +39%". For returning developers METR now estimates "a speedup of -18% with a confidence interval between -38% and +9%", and for new developers "-4%, with a confidence interval between -15% and +9%" (opening). The post does not define the sign. From context ("Our raw results show some evidence for speedup"), negative values mean tasks took less time with AI. ^f2
- Selection: "When surveyed, 30% to 50% of developers told us that they were choosing not to submit some tasks because they did not want to do them without AI" (Wider adoption). ^f3
- Measurement: some developers found it "challenging to report time-spent in completing tasks when they used agentic tools, because they would often work an unrelated task while waiting for the agent" (Wider adoption). ^f4

## Views

- **METR: the new estimate is unreliable and probably a lower bound.** "we believe that the data from our new experiment gives us an unreliable signal of the current productivity effect of AI tools", and the selection effects make it "likely that our estimate reported above is a lower-bound on the true productivity effects of AI on these developers" (opening; Wider adoption). ^v1
- **METR: developers are probably faster now, but the size is unknown.** "we believe it is likely that developers are more sped up from AI tools now — in early 2026 — compared to our estimates from early 2025. However, because of the selection effects in our experiment, our data is only very weak evidence for the size of this increase" (opening). ^v2
- **METR: randomised task-level designs are breaking down.** "As AI capabilities continue to increase and developers' expectations grow as well, these effects will only get more dramatic, further limiting the validity of this study design" (Wider adoption). METR lists alternatives: intensive short experiments, observational data, questionnaires, fixed-task and developer-level designs, and task evaluations. ^v3
