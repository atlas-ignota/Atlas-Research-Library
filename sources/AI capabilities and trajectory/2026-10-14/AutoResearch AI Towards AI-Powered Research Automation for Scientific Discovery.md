---
type: "source"
kind: "paper"
title: "AutoResearch AI: Towards AI-Powered Research Automation for Scientific Discovery"
author: ["Tie, Guiyao","Shi, Jiawen","Song, Dingjie","Huang, Yixiao","Sheng, Ziji","Zhou, Xueyang","Liu, Daizong","Zhou, Pan","Chen, Yongchao","Xu, Ran","He, Lifang","Wen, Qingsong","Li, Manling","Lu, Cong","Li, Shuai","Xie, Pengtao","Yuan, Yixuan","Meng, Rui","Xing, Lei","Sun, Lichao","Xiong, Caiming","Yu, Philip S.","Gao, Jianfeng"]
issued: "2026-05-22"
publisher: "arXiv"
link: "https://arxiv.org/html/2605.23204v1"
arxiv: "2605.23204"
accessed: 2026-10-14
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["AI agents for scientific research"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# AutoResearch AI: Towards AI-Powered Research Automation for Scientific Discovery

**Import provenance.** October 14 dot draft; two quoted facts checked against the linked primary source during this session. Reading scope: Pinnedv1introduction/autonomy definitions,evaluation framework andselected workflow discussion;underlying systems not independently audited.

**Provenance.** Survey preprint v1; autonomy definitions and evaluation distinctions checked; primary systems not audited.

**Who is behind it.** Academic/industry author team synthesizes the field and advocates a framework.

## Facts
- Autonomy levels describe control/responsibility, "not a universal ranking" of scientific desirability (§1; 2026-05-22v1; original definitions). ^f1
- L3 excludes "routine stepwise human verification"; integrated human-verified pipelines remain L2 under the authors' rule (§1; sameedition/date; original classification rule). ^f2

## Views
- Tie and colleagues distinguish workflow execution from novelty, validity, impact, reliability and provenance. ^v1

## Summary
The survey organizes research automation around who controls the workflow and who retains authority to verify and accept its output. It treats broad integrated pipelines conservatively when human verification remains structurally necessary. This definition helps prevent a long chain of automated tasks from being equated with autonomous scientific judgment. The framework also separates scientific-quality dimensions from the instruments used to assess them. Library inference: an agent can save substantial labor while remaining dependent on human acceptance, and a more autonomous system can still produce weak science. Neither a task score nor a proposed autonomy label identifies how much frontier research labor is actually substituted. That requires observations of work allocation, failures, retries and retained human decisions. Survey classifications additionally depend on what system papers disclose; absence of documented verification is not proof that none occurred. Conversely, a verification requirement need not imply that every intermediate operation is manually performed. For strategy work, separate execution time, decision authority, validity and downstream scientific contribution. A useful follow-up would inspect workflow logs and independent replication for a small set of systems, including attempts discarded before publication and the cost of expert review. The survey supplies vocabulary and evaluation hypotheses while leaving deployment prevalence and quantitative automation shares unresolved.

## Key numbers
- Five proposed autonomy levels andfive scientific-quality dimensions(§1/§4); definitions, not measurements.

## Methods and limits
- Selective survey; underlying system claims andempiricalautomation shareunverified.
