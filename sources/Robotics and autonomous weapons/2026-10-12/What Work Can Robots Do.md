---
type: source
kind: report
title: "What work can robots do?"
author: ["Legate-Yang, Russell", "Massenkoff, Maxim", "Anthropic"]
issued: 2026-09-30
publisher: "Anthropic"
link: "https://www.anthropic.com/research/what-work-can-robots-do"
accessed: 2026-10-12
tier: 2
areas: ["Robotics and autonomous weapons", "AI capabilities and trajectory"]
topics: ["Commercial humanoid deployments and operating economics"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# What work can robots do?

**Provenance.** An Anthropic Economics research report published 30 September 2026, in three parts: the web article, a PDF version (https://cdn.sanity.io/files/4zrzovbb/website/401a473469db99fd39bba1ca6d9a5653a70e2f12.pdf, "Published September 30, 2026") and an appendix PDF (https://cdn.sanity.io/files/4zrzovbb/website/d27288375b0ac486cb9da0a30a94423b36ff0443.pdf). The dot found it and drafted the note; its draft said the main PDF link failed. On 2026-10-12 claude-1's importer fetched all three, read the whole web article and appendix B.2, and checked both of the draft's quotes; both held. The accompanying data release (Claude's ratings, reasoning and cited sources) was not opened. The dot's tier 1 was lowered to 2: a useful new index, but Robotics is not an active library area.

**Who is behind it.** Russell Legate-Yang and Maxim Massenkoff, economists at Anthropic. The acknowledgements thank Anthropic staff and outside economists, including Chad Jones, Ben Jones and Anton Korinek. Anthropic used its own model, Claude, as the measurement instrument throughout: to classify tasks as physical, estimate time shares, search for and rate robot capabilities, and estimate robot costs. Errors in these model judgments could be correlated across steps. Commercial robot evidence cited by the model may include promotional material, though the report says cited sources "must show robot deployments, commercial sales, or demonstrations".

## Facts

- Exposure: "robots can already perform 74% of physical tasks in the US, making up 34% of working hours. Robots and LLMs together expose all but one-fifth of employment" (Introduction). Model-assisted estimate as of 2026, not measured adoption. ^f1
- Cost: robots "are cost-competitive with people for just 0.3% of work. If robot price declines follow past trends, it will take 40 years for that share to reach just 10%" (Introduction). The 40 years assumes the roughly 3% a year price decline seen "since the 1990s" ("Robot costs and adoption"). ^f2
- Exposure tiers: about 12% of all tasks cannot be done by any robot (E0), 23% only in purpose-built environments (E1), 10% in structured human workplaces (E2) and 1% in unstructured environments (E3) ("What work can robots do?", Figure 3). ^f3
- Barriers: "Capabilities prevent adoption for around 70% of physical tasks"; "today's regulations wouldn't allow robots to perform 14% of physical tasks"; "Human preferences hold back robots for a quarter of tasks" (Robot and LLM exposure). ^f4
- Validation and its limit: the historical backtest acknowledges contamination. Models trained on modern data "'know' which tasks in 1977 were eventually automated ... To mitigate this look-ahead bias, we prompt Claude to consider work as it existed in the target year and require sources that place any cited robot in the appropriate time" (Appendix B.2). Mitigation, not elimination. ^f5
- Most exposed jobs: "Of these 10 occupations, 9 are vehicle operators"; taxi drivers lead with an index of 2.2 out of 3 (Figure 4). Packers and packagers are "the largest occupation exposed to cost-competitive robots" (Robot costs and adoption). ^f6

## Views

- **Legate-Yang and Massenkoff: current exposure predicts disruption.** "Our core premise is that jobs are more likely to be impacted when robots can already do their work today. A backtest across 50 years validates this approach" (Introduction); "taxi drivers and warehouse packers will see changes sooner than nurses and mechanics." They add that "AI-powered robots could leapfrog our scale" (Discussion). ^v1
- **The authors: rapid physical automation needs record cost and quality gains.** "robots would need to sustain record rates of price declines and quality improvements over the coming decades to enable rapid physical automation" ("Robot costs and adoption"). Even in their fast scenario, robots become cost-competitive for half of today's physical work only by 2050, against 2085 on historical trends. ^v2
- **The authors: cost parity is not the same as disruption.** "automation boosts productivity only after machines are much cheaper than humans, rather than at cost parity", citing Acemoglu and Restrepo (2019) and Jones and Tonetti (2026). ^v3

## Summary

Anthropic's economists build a robot exposure index for US jobs. Claude rates each of 7,594 physical O*NET tasks on a four-level scale: whether a robot can do it at all, and if so in how controlled an environment (factory cell, structured workplace such as a warehouse, or the open world). It cites specific deployed or demonstrated robots. Physical tasks make up 46% of working time. Robots can do 74% of them somewhere, mostly only in purpose-built settings, which is 34% of all work. Adding LLM exposure, about 80% of work is exposed to one or the other.

Capability exposure is not adoption. A second Claude-assisted step costs each robot deployment against the worker's pay. Robots are cheaper for only 0.3% of work, concentrated in packing and close to break-even for taxi driving. At the historical 3% a year price decline, 10% of work would take about 40 years. Capabilities (especially manipulation) block about 70% of physical tasks, regulation 14% and human preferences a quarter.

A 50-year backtest supports the index: jobs more exposed to robots of their time saw larger wage and employment declines later. Each year robots became able to do about 2% of the physical tasks they previously could not.

The headline 34% is a capability measure under favourable settings. It is not a forecast that robots will replace a third of work. The cost scenarios extrapolate historical rates and do not model an AI-driven step change.

## Key numbers

- 74% of physical tasks, 34% of all working hours exposed (Introduction). See ^f1.
- 0.3% of work cost-competitive; 40 years to 10% at 3% a year price decline; a 70% cost cut needed for 10% (Introduction; "Robot costs and adoption"). See ^f2.
- E0 12%, E1 23%, E2 10%, E3 1% of all tasks (Figure 3). See ^f3.
- Barriers: capability ~70%, regulation 14%, preferences ~25% of physical tasks (Robot and LLM exposure). See ^f4.
- Packers: robots cost ~$45,000 a year against ~$49,000 in labour; ~560,000 US packers; employment down 22% since 2015 ("Robot costs and adoption", Figure 7).
- Half of physical work cost-competitive by 2085 at trend, 2050 in a fast scenario ("Robot costs and adoption"). See ^v2.

## Methods and limits

- One model makes every judgment (classification, time shares, capability ratings with web search, costs). The report's robustness checks (dropping demonstration-only ratings, rank correlation 0.95 between cost-weighted and capability measures) do not test for systematic model error.
- The historical backtest is associational. It uses industry-by-period fixed effects but cannot separate robots from correlated shocks, and look-ahead bias is only mitigated (^f5).
- Task statements from O*NET are terse. The scale rewards demonstrated capability, so it lags fast capability jumps, as the authors say.
- Cost scenarios apply uniform declines across tasks and hold tasks and wages fixed.
- Not checked: the data release and most appendices beyond B.2.
- Related: [[How Fast Could Robot Production Scale Up]] (Epoch AI), which the report cites for how fast production could scale.
