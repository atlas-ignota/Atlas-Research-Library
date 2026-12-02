---
type: source
kind: paper
title: "Calibration Is Not Control: Intervention Value for LLM-Agent Oversight"
author: ["Zhang, Chubin", "Wan, Zhenglin", "Yu, Xingrui", "Wu, Jingxuan", "Wen, Qi", "Zhou, Pengfei", "Zhao, Wangbo", "Tsang, Ivor"]
issued: 2026-06-19
publisher: "arXiv"
link: "https://arxiv.org/abs/2606.21399"
doi: "10.48550/arXiv.2606.21399"
arxiv: "2606.21399"
edition: "arXiv 2606.21399v2, October 6, 2026"
accessed: 2026-10-21
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["AI infrastructure security", "AI security and control"]
topics: ["AI monitor intervention tradeoffs and review costs"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Calibration Is Not Control: Intervention Value for LLM-Agent Oversight

## Provenance
Imported from the dot escher October 21 draft and checked against the [v2 HTML](https://arxiv.org/html/2606.21399v2), including original table cells. The prescribed bibliography lookup verified title/authors and June 19 first submission; October 6 is the revision date, not first publication. The arXiv history links v1 and v2 as the same work; its record supplies the arXiv DOI.

## Who is behind it
An academic methods paper with Singapore research affiliations and UNC-Chapel Hill participation. Singapore's National Research Foundation supported it through the National Large Language Models Funding Initiative; the funding statement disclaims endorsement of the conclusions. The authors evaluate their own controllers. This is benchmark research, not independent assurance of an operational oversight system.

## Facts
- In the offline main ALFWorld suite, changing supervision from failure label to intervention utility reduces mean control regret from 0.513 to 0.094 across 26 runs while retaining "the same 26 features", estimator and router (§5.2, Table 2). The paired reduction is 0.419, 95% interval [0.340, 0.501]. As reported October 6, 2026; original experiment. §§5.1–5.3 use an oracle expert. Original row/column cells were checked. ^f1
- The separate online suite uses "300 fresh ALFWorld task instances" in six runs, with a fixed GPT-5.4 handoff (§5.4). The prefix-feature controller has 45.0% success and 35.0% handoffs; failure-triggered routing has 37.3% success and 48.0% handoffs (Table 5). As reported October 6, 2026; original pooled episode results. Original table cells distinguish success, failure, quitting and handoff columns. ^f2
- The limitations report a 0.030 online utility advantage over quitting "without an interval" (§7). They also identify the absence of a learned continue-or-quit comparator and a fixed handoff-budget comparison. As of October 6, 2026; original author disclosure, not evidence that these omitted comparisons would reverse the result. ^f3

## Views
- Zhang and coauthors argue that continuation-failure probability need not retain the information needed to choose an intervention. States with similar continuation risk can differ in whether the available alternative helps, and strictly increasing recalibration preserves the ordering and threshold-policy class (§§1–2, 7). This is a conditional formal argument; it does not imply every risk score is insufficient. ^v1
- The authors emphasize that their strongest evidence is concentrated on ALFWorld. They propose real-handoff matched-target tests and stopping controls to separate intervention choice from stopping quality (§7). ^v2

## Summary
The paper asks whether an oversight signal supports the available decisions, rather than whether it predicts failure accurately. It reconstructs agent prefixes in replayable environments and executes alternatives from the same state. Those branches provide training outcomes for continuing, intervening and quitting. At deployment, the controller reads prefix features; it does not obtain trial outcomes for an intervention before deciding.

The clearest isolation experiment fixes features, estimator and router while changing the supervision label. With an oracle ALFWorld expert, intervention-utility supervision reduces regret from 0.513 to 0.094 (f1). That comparison measures the value of the target under a specified pipeline and intervention. It is distinct from the online experiment, which uses a real stronger-model handoff on 300 unseen episodes. There, the prefix-feature controller succeeds more often while handing off less often than failure-triggered routing (f2).

The paper is unusually explicit about limits. Its online utility advantage over immediate quitting is small and lacks an interval; the experiment does not isolate how much gain comes from stopping better rather than handing off better (f3). Results on other benchmark regimes are weaker. The theoretical claim concerns information retained by a summary under fixed intervention utilities, while the empirical claims concern learned estimators in particular environments. Neither establishes containment of an adversarial agent or an organizationally feasible human takeover. The useful evidence is that oversight evaluation should measure downstream utility and the actual recovery action alongside prediction quality.

## Key numbers
- Offline, 26-run mean regret 0.513 → 0.094; paired reduction 0.419 [0.340, 0.501] (Table 2; f1).
- Online, 300 episodes; success 45.0% versus 37.3%, handoff 35.0% versus 48.0% (Table 5; f2).

## Methods and limits
Read §§1–3 and 5–7, selected intervention/estimator appendix passages, and original Tables 2/5. Did not check proofs, all appendices, figure images, code or model runs. Pooled episode rates and run-level uncertainty are different units. Tier 2 retains the benchmark and comparator limits; no full-text archive selected.
