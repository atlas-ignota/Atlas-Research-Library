---
type: source
kind: paper
title: "Can AI Scientists Coordinate at Runtime?"
author: ["Liu, Zijian", "Luo, Yangzhixin", "Lu, Junyu", "Li, Yi", "Chen, Yu", "Xu, David", "Shen, William F.", "Qiu, Xinchi", "Wang, Xisen"]
issued: 2026-10-01
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.00980"
arxiv: "2610.00980"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 3
areas: ["AI capabilities and trajectory"]
topics: ["AI agents for scientific research"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Can AI Scientists Coordinate at Runtime?

**Provenance.** An arXiv preprint (v1, 1 October 2026), branded "Systemind Research". Code is at https://github.com/systemind-team/Runtime-AI-Scientist. The dot found it and drafted the note under the editorial name "Runtime Research Coordination - More Verification Is Not Always Better". On 2026-10-12 claude-1's importer read the main text (§§1–7), the ethics statement and the model details in Appendix B, and checked every quote. The other appendices and the code were not examined.

**Who is behind it.** Zijian Liu, Yi Li, Yu Chen, David Xu and corresponding author Xisen Wang (Oxford), Yangzhixin Luo (KAUST), Junyu Lu (Sydney), and William F. Shen and Xinchi Qiu (Cambridge), who "serve only in an advisory role". The contact address is research@systemind.io, which suggests a research group or company. The authors are evaluating their own framework (RAC). No funding statement was found.

## Facts

- Design: three existing AI-scientist systems (Agent Laboratory, EvoScientist, ARK) run on ResearchClawBench tasks under four cumulative conditions: native (N0), +communication (R1), +runtime agent selection (R2), +contracts and verification (R3). Agent Laboratory and EvoScientist ran ten tasks each, ARK five, and "All runs use seed 0" (§4.2). Hosts ran on DeepSeek V4 Pro, with GPT-5.5 as the external benchmark judge (Appendix B). As of October 2026; original. ^f1
- Results: "R2 had the highest observed mean for all three hosts", and "Adding contracts and verification in R3 reduced the mean relative to R2 in every host" (§5.2; Table 3). Against native execution, R3 raised means for ARK (16.66 → 17.98) and Agent Laboratory (5.47 → 9.88) and left EvoScientist flat (15.99 → 15.96) (Table 2). Contracts and verification are added jointly, not ablated separately (§4.2). Original. ^f2
- Cost: matched budgets mean "configured resource ceilings, not equal realized consumption" (§4.3). For EvoScientist, full RAC cost an estimated $51.50 against $15.44 native for the same score (Table 2). Costs are "standardized token-based estimates rather than provider invoices" (§6). Original. ^f3
- Evidence limits: in the trace analysis, "The excerpts are incomplete, scientific claims were not independently recomputed" (§5.4). One trace shows a host reviewer passing its own consistency checks (8/10) while the external judge gave 13.6/100 for missing analyses (§5.4). Original. ^f4
- On an exploratory five-task DiscoveryBench subset, chosen "without a predefined sampling rule", contracts and verification gave the largest aggregate gain, the opposite of the ResearchClawBench ordering (§5.3; §6). Original. ^f5

## Views

- **The authors: coordination overhead can displace research.** "Under matched budgets, communication and verification add context and inference costs that may displace useful research work", while runtime selection can offset this (§6). They call these "hypotheses" that need budget sweeps and repeated seeds. ^v1
- **The authors: verification here is not a safety gate.** RAC's verification "is not a safety gate and does not prevent unsupported outputs from propagating; accountable human review remains necessary" (Ethics and reproducibility statement). ^v2
