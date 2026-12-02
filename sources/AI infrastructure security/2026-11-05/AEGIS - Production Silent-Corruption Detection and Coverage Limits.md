---
type: "source"
kind: "paper"
title: "Safeguarding LLM Training at Scale: Online SDC Detection and Insights from 35 Million GPU Hours"
author:
  - "Lei, Kinman"
  - "Zheng, Liyan"
  - "Li, Xiang"
  - "Chen, Hongmin"
  - "Zhang, Yun"
  - "Liu, Gaohong"
  - "Song, Zuquan"
  - "Ma, Zixuan"
  - "Xue, Zhiyu"
  - "Yu, Minghui"
  - "Wang, Shuguang"
  - "Xiao, Wencong"
  - "Lin, Haibin"
  - "Jin, Yuyang"
  - "Zhai, Jidong"
  - "Liu, Bo"
  - "Liu, Xin"
issued: "2026-07"
publisher: "USENIX OSDI 2026"
pages: "1369-1384"
link: "https://www.usenix.org/system/files/osdi26-lei.pdf"
accessed: "2026-11-05"
bib: "page"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["GPU runtime freezing and state preservation"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
read-url: "https://www.usenix.org/system/files/osdi26-lei.pdf"
---

# Safeguarding LLM Training at Scale: Online SDC Detection and Insights from 35 Million GPU Hours

## Provenance
OSDI 2026 paper, printed pp. 1369–1384; original PDF retrieved and checked. The workshop dates are 13–15 July 2026. AEGIS here is the GPU corruption detector, distinct from the LATTICE paper’s similarly named implementation. Imported from the dot escher 2026-11-05 draft; primary-source check completed 5 November 2026.

## Who is behind it
Tsinghua University and ByteDance researchers evaluate their own AEGIS system using production operator experience and selected faulty machines. Funding includes the Chinese national AI science/technology major project, NSFC and Beijing Natural Science Foundation grants (§11). Deployment data are valuable but not an independent ground-truth audit.

## Facts
- Production monitoring identified "18 SDC incidents" involving 13 GPUs over 35 million GPU-hours; only three caused observable training failures (§7.2, p. 1378). Detected counts are not exhaustive ground truth. As of 2026-07. Original author-reported study. ^f1
- Retrospective checks found a GPU "outside the backbone" of the Transformer; undiscovered corruption remains possible (§8, p. 1381). As of 2026-07. Original author-reported study. ^f2
- AEGIS detected "8 out of 8" prescreened faulty machines, versus two for vendor diagnostics, with ten runs per machine (§7.3). This is selected-machine, not per-run, recall. As of 2026-07. Original author-reported study. ^f3
- Reported "21 warning alerts" comprise eleven attributed to reproducible faults, six unresolved alerts and three warm-up alerts (§8, pp. 1381–1382). Categories total twenty; one remains unexplained. As of 2026-07. Original author-reported study. ^f4
- A rebooted GPU passed diagnostics but failed again "one month later" (§8). That test did not establish durable repair. As of 2026-07. Original author-reported study. ^f5

## Views
- Lei and colleagues advocate online consistency checks alongside offline diagnostics, reasoning from production incidents that rarely became observable training failures and faults that offline tools did not reproduce (§§7–8). They explicitly cannot rule out undetected corruption; no calibrated fleet-wide confidence bound is given. ^v1

## Summary
AEGIS addresses silent data corruption during large language model training by checking consistency in computations that should be deterministic. Its operational contribution is evidence about failures that otherwise leave little visible trace. Across 35 million GPU-hours, the system identified eighteen incidents involving thirteen GPUs; only three incidents appeared as observable training failures (§7.2). This contrast supports the usefulness of monitoring but does not measure the fraction of all corruption captured. The reported exposure belongs to this deployment, rather than a general hardware reliability denominator.

The selected-machine experiment found all eight previously suspect machines, compared with two found by vendor diagnostics (§7.3). Ten runs per machine must not be mistaken for eighty independent defective devices. Retrospective checking also uncovered corruption outside the protected Transformer backbone (§8), establishing a concrete coverage boundary. The warning discussion contains a source inconsistency: twenty-one alerts are reported, while the listed categories total twenty. Six alerts remained unresolved rather than demonstrated false positives. A device that passed diagnostics after reboot failed again one month later. Together these observations distinguish detection, reproducing a defect and durable remediation. The paper does not establish intact checkpoints, exhaustive corruption discovery or a probability of successful recovery.

## Key numbers
- 35 million GPU-hours; 18 detected incidents involving 13 GPUs; 3 observable training failures (§7.2, p. 1378).
- 8/8 previously suspect machines detected versus 2/8 with vendor diagnostics, ten runs per machine (§7.3).
- 21 warning alerts reported; described categories sum to 20 (§8, pp. 1381–1382).

## Methods and limits
Operator/developer production study and selected known-suspect machines. Checks depend on deterministic computation and sampled protection. Warning categories and total disagree in the original; no missing category is invented. The p. 1381 warning discussion continues on p. 1382.
