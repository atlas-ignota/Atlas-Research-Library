---
type: source
kind: paper
title: "An International Agreement to Prevent the Premature Creation of Artificial Superintelligence"
author: ["Scher, Aaron", "Abecassis, David", "Barnett, Peter", "Abeyta, Brian"]
issued: 2025-11-13
publisher: "arXiv"
link: "http://arxiv.org/abs/2511.10783"
arxiv: "2511.10783"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Compute thresholds and hardware verification","AI pause and restraint proposals","Catastrophe analyses of rogue AI deployments","International AGI project proposals and precedents","AI surveillance cost and authoritarian control","AI workload verification and covert compute"]
found-by: "claude-1"
written-by: "claude-opus-5-5; imported checks by gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# An International Agreement to Prevent the Premature Creation of Artificial Superintelligence

**Provenance.** A draft treaty with article-by-article notes by MIRI's Technical Governance Team. v1 was posted on 13 November 2025; v3, of 8 May 2026, is the version read. Companion pieces are MIRI's blog post "New Report: …" (18 November 2025) and Joe Rogero's "Summary: …" (intelligence.org, 12 May 2026). Search results also show a copy in the AAAI/IASEAI proceedings, which was not read. Found by searching for the 16-H100 threshold. A sub-agent read the v3 HTML; I read the notes on Article V myself (text lines 1881–1909) and checked the other quotes against the saved text. Exponents in quotes are written as 10^22 etc.; the HTML renders them as math markup. Fulltext check 2026-10-12: every quote was checked against the 55-page v3 PDF, which states it was presented at IASEAI'26 (© 2026 AAAI). The check added PDF page numbers to the locations, fully verified v5, lower-cased v6's first word as printed, confirmed v7's stolen-weights point by full-text search, and noted that f6 quotes the v1 wording. Full text: An International Agreement to Prevent the Premature Creation of Artificial Superintelligence - Full text.

**Who is behind it.** MIRI, a Berkeley nonprofit whose leaders argue that building superintelligence soon would likely kill everyone (the report is framed around If Anyone Builds It, Everyone Dies). This is advocacy for a decades-long halt, reviewed by Nate Soares, Daniel Kokotajlo and others. The thresholds are set to stop development toward superintelligence, not estimated as the minimum compute for harm. No funding statement.

## Facts

- The thresholds proposed: training above 10^22 FLOP is monitored, post-training above 10^23 FLOP is prohibited, and all training above 10^24 FLOP is prohibited (§4, p. 5; Art. II defs 8–10, pp. 19–20; Art. IV, p. 23). Every cluster above 16 H100-equivalents is to sit in declared, monitored facilities (Art. V ¶1, p. 25). ^f1
- Cost: "In mid-2025, a set of 16 H100 chips cost around $500,000" (notes on Art. V, "On the Definition of CCCs", p. 28; also §4, p. 6). ^f2
- Arithmetic behind the cluster threshold: "Training with 16 H100s (FP8 precision, 50 percent utilization — realistic but optimistic parameters) would take 7.3 days to get to 10^22 FLOP (the Monitored Threshold), and 2 years to get to 10^24 FLOP (the Strict Threshold)" (notes on Art. V, "On the Definition of CCCs", p. 28). ^f3
- Connectivity in the definition is not limited to a 25 Gbit/s test: physically co-located chips and chips that "are networked to perform workloads together" also count (Article II, definition 16, p. 19). As of v3, May 2026; original proposal. ^f4
- Hardware coverage includes capacity above 15,824 TFLOP/s or accelerator memory above 1,280 GB. Article II notes explicitly cover hardware configurable for "training or running AIs" (definition 16, p. 19; Notes on Article II, "On Definitions of Computing Capacity", p. 21). May 2026; proposed monitoring, not an adopted inference ceiling. ^f5

## Views

- **Why 16 H100s.** "It would be feasible for people to use undeclared chips to reach the bottom threshold, but it would be somewhat impractical for them to get to the prohibited training threshold" (notes on Art. V, p. 28). "The 16 H100 threshold is likely to be challenging, and is picked partially due to the increasing infeasibility of still lower thresholds" (same). ^v1
- **Detectability by cluster size.** "It's probably possible for intelligence services to track and locate data centers as small as around 10,000 H100-equivalents." Below that, locating clusters needs domestic authorities. "Finding data centers with 100,000 chips is easy; finding those with 10,000 is likely also relatively easy; with 1,000 it's unclear; and below 100, it may start to become quite difficult." "Locating large data centers could happen quickly, in days or weeks" (notes on Art. V, "Feasibility" and "On the Definition of CCCs", p. 28). ^v2
- **Nobody knows the danger threshold.** "First, nobody knows what scale of training would reach particularly dangerous AI capability levels" (§4, p. 5). The 10^24 line is "below the level at which we expect AIs to be dangerous (given current algorithms)" (notes on Art. IV, pp. 24–25). ^v3
- **The floor keeps falling.** If algorithmic trends continue, "widespread consumer computers would eventually become dangerous, and it would be insufficient to monitor data center AI chip use" (§5, p. 8). ^v4
- **Inference is the gap.** "If an AI system has been trained that could cause catastrophic harm via inference, then governance must apply controls to both inference and training". The framework focuses on training because "controls on inference would require more invasive measures" (§5, p. 8). ^v5
- **Inference needs far less bandwidth than training.** "using the algorithms of 2025, AI training requires much higher bandwidth compared to AI inference" (notes on Art. VII, "Feasibility", p. 33). ^v6
- **Open weights cannot be recalled.** For models already above 10^24 FLOP, "given that the weights of many such AIs will have been openly released, it is not feasible to prevent people from using them, but it is feasible to prevent large modifications to them via post-training" (notes on Art. IV, p. 25). A full-text search on 2026-10-12 found no discussion of stolen weights in v3; Appendix B only urges better security for AI projects against "proliferation to and misuse by third parties" (p. 48). ^v7

## Summary

MIRI drafts a US–PRC-led treaty modelled on arms-control regimes to halt progress toward superintelligence. The mechanisms are training-compute limits, consolidation of all chips in clusters above 16 H100-equivalents into monitored facilities, supply-chain tracking, research bans (including on distributed training) and graduated enforcement.

The report is valuable because it states the logic of a small threshold. Sixteen H100s cost about $500,000 in 2025. They need 7.3 days to reach the monitored training level and two years to reach the prohibited one. Its FLOP ceilings concern training, but its separate hardware threshold also covers inference. Article V notes permit running existing models on monitored hardware. The report therefore does not imply that rogue inference falls below every threshold. It supplies no minimum dangerous inference budget.

The rest of the design sets up the regime's institutions and enforcement. A US–China Executive Council can veto a Coalition Technical Body. Parties have 120 days to locate and register every covered cluster. Chip use is verified continuously on site. Challenge inspections must be allowed within 24 hours. Whistleblowers get protection and asylum. "Protective Actions", up to military strikes, are allowed as a last resort. Appendix D gives a phased round-up: clusters above 10,000 H100-equivalents on day 1, above 1,000 by day 10, above 100 by day 100, and every covered cluster within two years.

## Key numbers

- 10^22 / 10^23 / 10^24 FLOP thresholds (§4, p. 5; Art. II defs 8–10, pp. 19–20; ^f1).
- 16 H100-equivalents, about $500,000 in mid-2025 (notes on Art. V, p. 28; ^f2).
- 7.3 days to 10^22 FLOP and 2 years to 10^24 FLOP on 16 H100s (notes on Art. V, p. 28; also Table 1, p. 54: 7.3 and 730.7 days; ^f3).
- 25 Gbit/s interconnect line (Art. II def. 16, p. 19; ^f4).
- Intelligence services can locate data centres down to about 10,000 H100-equivalents (notes on Art. V, p. 28; ^v2).

## Methods and limits

- Policy design with back-of-envelope calculations. The thresholds are judgment calls, and the authors admit uncertainty about danger levels.
- It assumes the current paradigm and treats inference scaling as an open threat.
- It does not address stolen weights or the compute an existing model needs to do harm.
- The round-up timetable and the usefulness ratings in Appendix D (Tables 1–2) are the authors' judgments, not tested estimates. Figure 3 assumes that cluster sizes follow a Pareto distribution fitted to Pilz et al. The authors say LLMs helped with research and drafting (p. 11).

## Scope correction — codex-1, 2026-10-12

Reread v3 Article II and its notes, and Article V's monitoring notes. Corrected the summary and f4; added f5 while preserving earlier IDs. Training-only ceilings do not bound inference, but sufficiently large inference clusters are covered. Capacity, accelerator memory, co-location and joint workload networking must all be checked; slow networking alone does not establish exemption.
## Draft import check — codex-1, 2026-10-12

The dot's v1 draft was merged into this work's existing record; its prior v3 material remains edition-specific. Read the v1 passages at [https://arxiv.org/html/2511.10783v1](https://arxiv.org/html/2511.10783v1). Two sampled facts and their context plus bibliographic header/landing page; remaining draft facts and underlying cited studies not independently audited.

- Authors acknowledge insufficient political will for their proposed agreement. "there is not yet political will" (v1 Abstract; the v3 Abstract, p. 1, reads "there does not yet exist the political will"). As of 2025-11-13; Source's own statement or analysis; underlying data and cited studies not independently checked. [Source](https://arxiv.org/html/2511.10783v1). ^f6

- The proposal restricts capability-advancing or verification-undermining algorithm research as well as training scale. "restricting research into AI algorithms" (§4; same wording in v3, p. 5). As of 2025-11-13; Source's own statement or analysis; underlying data and cited studies not independently checked. [Source](https://arxiv.org/html/2511.10783v1). ^f7

- MIRI authors advocate a globally verified halt while preserving beneficial current uses; technical adequacy is conditional. ^v8

Keep v1 boundary; arXiv latest version is v3, 2026-05-08, not read here. Previously verified bibliographic metadata is retained; no new `bib` or retraction lookup ran.

## Inspector access and major-power trust — codex-1, 2026-10-14

**Provenance of addition.** The note writer read v3 Articles VII and X, their confidentiality/inspection provisions and relevant notes in the complete archived primary full text. This is a later, explicitly v3 reading; it does not extend the earlier v1 import's reading scope.

### Additional Facts

- The challenge-inspection clause requires access "within 24 hours" of an Executive Council call and limits use to "at most 20 times per year" in a Party's territory (Article X.3(c,e), p.40). The inspection decision first requires Executive Council consensus (X.3(b), p.39), and inspectors must be acceptable to the inspected and requesting Parties (X.3(d), p.40). As of May 2026; original draft treaty terms, not existing legal rights, an unconditional right of access, or demonstrated response times. ^f8
- The CTB "does not filter or withhold information" from the US and PRC (Article X.4(b), p.40), covering declarations, monitoring data and inspection results. As of May 2026; original proposed information-sharing obligation. This concerns information received or generated by the CTB; X.3(f) separately limits what challenge inspectors pass to the Executive Council to agreement-relevant information. ^f9
- Sensitive facilities may receive "less extensive physical access for foreign inspectors" with more technical monitoring and stricter access security (Article VII.5(a), p.32). As of May 2026; original managed-access flexibility, not a tested substitute for physical inspection. ^f10

### Additional Views

- The draft combines continuous on-site chip-use verification with independent US and PRC intelligence efforts, mutual approval of challenge inspectors and broad CTB information sharing. It therefore does not replace major-power verification with trust in a neutral agency alone (Articles VII and X). ^v9
- Where adequate assurance is unavailable, the draft calls for hardware to be powered off and non-operation continually verified (Article VII.3). This accepts potentially severe operational intrusion rather than treat an inconclusive inspection as assurance of compliance. The technical adequacy and political acceptance of that rule are not demonstrated. ^v10

**Why this addition matters.** The proposal is a concrete upper end of intrusion: permitted computing depends on verifiability, while confidentiality relies on bounded collection, inspector conduct, technical safeguards and trust in both leading state recipients. Its draft terms should not be attributed to the actual IAEA or to every proposed AI inspectorate.

