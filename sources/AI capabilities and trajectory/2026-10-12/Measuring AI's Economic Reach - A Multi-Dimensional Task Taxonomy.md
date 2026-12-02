---
type: source
kind: paper
title: "Measuring AI’s Economic Reach: A Multi-Dimensional Task Taxonomy"
author: ["Parshall, Daniel", "Lopez-Luzuriaga, Andrea"]
issued: 2026-03
publisher: "The George Washington University, Center for Economic Research"
link: "https://www2.gwu.edu/~forcpgm/2026-005.pdf"
report-number: "Working Paper No. 2026-005"
accessed: 2026-10-12
tier: 3
areas: ["AI capabilities and trajectory"]
topics: ["AI and R&D productivity"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Measuring AI’s Economic Reach: A Multi-Dimensional Task Taxonomy

**Provenance.**
- A working paper in the George Washington University Center for Economic Research series (No. 2026-005, March 2026). It has not been peer reviewed.
- The same paper and a replication package are posted at https://canaryinstitute.ai/research/task-exposure/. There is no DOI.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read §§1–8 in full and checked every quote. Appendices B–D and the replication code were not read.
- The paper says it "was itself produced with substantial AI assistance at every stage from literature review through statistical analysis to prose drafting" (§6.1).

**Who is behind it.**
- Daniel Parshall is at the Canary Institute. Its website describes Parshall as a former physicist and data scientist who founded the institute in 2026. The institute describes itself as "dedicated to ensuring that the development of advanced artificial intelligence proceeds safely and in the public interest" and says "The Institute's governance structure is being formalized in 2026."
- Andrea Lopez-Luzuriaga is at the GWU Center for Economic Research.
- There is no funding statement or acknowledgement.
- The paper's stance is that capability is advancing fast. For example, it extrapolates METR time horizons to a full work week by 2027 (see v3). This fits the institute's AI-risk focus.
- The tasks were classified with Anthropic, OpenAI and Google models.

## Facts

- **Method.** The paper classifies "23,850 task-activity pairs across 923 occupations, classified via multi-model LLM consensus: Claude Sonnet 4.6, GPT-5-mini, Gemini 3 Flash" (Abstract). Every task is scored on one question: "What would it take for AI to cut the time a worker spends on this task by at least 50%?" (§2.1). The three axes are cognitive complexity (C), deployment difficulty (D) and regulatory restrictions (R). ^f1
- **Headline share.** "40.2% of U.S. economy-weighted labor time falls in tasks that are within current AI cognitive reach (C≤2, up to and including contextual judgment), require no physical infrastructure (D0), and face no professional or statutory regulatory barrier (R < 2)" (Abstract). Labour time is not observed. It is modelled from O*NET task ratings that "convert to time-allocation weights", multiplied by BLS employment (§5.1). This is modelled exposure, not measured time savings or jobs. Table 8 attaches timelines: about 1 year for this 40.2% tier and about 3–5 years for 65.3%. ^f2
- **Stability is not accuracy.** "Pairwise agreement after consensus averaged 90.8% overall" on "a 420-task calibration set", up from 75.0% before consensus (§3.5). In the consensus round, models read each other's reasoning before reclassifying (§3.3). The authors concede that consensus "guards against idiosyncratic errors but not against systematic biases shared across models trained on similar data" (§7.1). ^f3
- **Validation is not fully independent.** §4 says the four validation datasets "were not used in the classification process". But the classification prompt for each occupation includes "licensing status from Carollo’s (2025) occupational licensure dataset" (§3.2), and §4.2 then validates the regulatory axis against Carollo. The comparison with Eloundou et al. "achieves 81.1% agreement with GPT-4’s task-level ratings" (§4.1), so it is checked against another model's labels, not human ratings. ^f4
- **Regulation covers little labour time.** Of economy-weighted labour time, 80.4% is at R0–R1, 11.5% at R2 (professional standards), 8.0% at R3 (statute) and 0.1% at R4 (moral agency) (Table 7). ^f5

## Views

- **Parshall and Lopez-Luzuriaga: regulation is not the main brake.** "The binding constraints for the vast majority of the economy are cognitive complexity (C) and physical deployment difficulty (D), not regulation", so licensure reform "would unlock only a small marginal increment of task automation" (§5.2). This rests on the model-assigned R levels. §4.2 gives their recall against statutory licensure as "approximately 50%" in one passage and as 0.70 ("precision 0.88, recall 0.70") in another, and does not reconcile the two. ^v1
- **The authors: three speeds of change.** "capability advances faster than deployment, which advances faster than regulation, creating a growing adoption gap that is institutional rather than technical" (§6.4). ^v2
- **The authors: a full-week AI horizon by 2027.** Extrapolating METR's 80%-success time horizon, it reaches a 40-hour week by "mid-2027 at the post-2024 doubling rate, or late 2027 at the more conservative post-2023 rate" (§6.1). They add caveats: METR's tasks are mostly software, machine-learning and cybersecurity work, and the doubling rate may not hold. ^v3
- **The authors: their estimates are conservative.** They call the framing "deliberately conservative" (§1). They argue that out-of-date O*NET task descriptions make their method "a conservative choice that likely understates the AI-accessible task space" (§7.1). ^v4
