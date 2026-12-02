---
type: "source"
kind: "paper"
title: "SDCs in the Wild: Characterizing and Diagnosing SDC-defective GPUs in Production LLM Training (Operational Systems)"
author:
  - "Zheng, Wenxin"
  - "Wang, Wenxiao"
  - "Zhang, Yun"
  - "Han, Mingcong"
  - "Xu, Bin"
  - "Gu, Jinyu"
  - "Wei, Xingda"
  - "Chen, Haibo"
  - "Song, Zuquan"
  - "Liu, Gaohong"
  - "Nie, Yucheng"
  - "Nan, Zhe"
  - "Zheng, Zhuolin"
  - "Yu, Huan"
  - "Wang, Shuguang"
  - "Zhou, Ziming"
  - "Zhu, Hang"
  - "Xiao, Wencong"
  - "Liu, Xin"
issued: "2026-07"
publisher: "USENIX OSDI 2026"
pages: "1349-1367"
link: "https://www.usenix.org/system/files/osdi26-zheng.pdf"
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
read-url: "https://www.usenix.org/system/files/osdi26-zheng.pdf"
---

# SDCs in the Wild: Characterizing and Diagnosing SDC-defective GPUs in Production LLM Training (Operational Systems)

## Provenance
Original OSDI 2026 PDF and official presentation metadata, proceedings 13–15 July 2026, printed pp. 1349–1367. The timing passage was independently extracted from physical PDF p. 14 / printed p. 1361. Imported from the dot escher 2026-11-05 draft; primary-source check completed 5 November 2026.

## Who is behind it
Shanghai Jiao Tong University and ByteDance Seed researchers, with lead work during a ByteDance internship. Funding includes Shanghai 25511104100 and NSFC 62432010. Production diagnosis is operator-reported, with an interest in demonstrating their system’s usefulness.

## Facts
- Characterization examines "23 SDC-defective GPUs" (§1). Deployment reports 40 defective GPUs by submission (§6.1); the introduction instead says 40 incidents. Fleet exposure and observation window are unspecified. As of 2026-07. Original author-reported study. ^f1
- Training resumes "within one hour after" suspicious-group isolation; offline debugging takes under an hour (§6.3, p. 1361). This is not a one-hour bound from symptom: initial grouping can take hours (§1). As of 2026-07. Original author-reported study. ^f2
- Post-diagnostic verification repeatedly replays the triggering workload to confirm a defective GPU (§5.4), not repair. Advice is to "remove suspicious machines from the training path quickly" (§8). As of 2026-07. Original author-reported study. ^f3
- The fault model requires "at least one replay replica" to remain healthy; identical corruption across all replicas defeats consensus (§5.2, p. 1359). As of 2026-07. Original author-reported study. ^f4

## Views
- Zheng and colleagues recommend quickly removing suspicious machines from the training path and localizing defects with replay (§8). Their operational emphasis is isolation and resumed training, rather than proof of successful durable hardware repair. ^v1

## Summary
The production study characterizes twenty-three SDC-defective GPUs and develops replay-based diagnosis for faults that can evade ordinary diagnostics. Its deployment discussion reports forty defective GPUs by submission, while the introduction uses forty incidents. Those terms should not be silently merged into one reliability denominator. Fleet exposure and the complete observation window are not supplied with the reported counts. The source is valuable operational experience rather than an independently audited device-failure census.

Recovery timing begins after a particular step. Training resumes within one hour after a suspicious data-parallel group is isolated, and offline localization takes under an hour (§6.3). Initial grouping can take hours, so the result is not a one-hour symptom-to-recovery bound. Post-diagnostic verification repeatedly replays the triggering workload to confirm a defective GPU (§5.4). That establishes defect localization, not successful repair. The method relies on deterministic replay, accessible framework signatures and at least one healthy replay replica; identical corruption across replicas defeats that consensus, requiring fallbacks (§5.2). Recommendations to remove suspect machines prioritize continuity, but neither restart nor isolation proves checkpoint integrity or recurrence-free operation of repaired hardware. No post-repair success denominator or independent long-term retest was established in the inspected sections. The study thus separates practical service resumption from stronger hardware-restoration assurance.

## Key numbers
- 23 characterized SDC-defective GPUs; deployment section reports 40 defective GPUs, introduction says incidents (§§1, 6.1).
- Training resumes within 1 hour after suspicious-group isolation; initial grouping can take hours (§§1, 6.3).

## Methods and limits
Production operator study, characterization and replay diagnosis. Reference health and determinism are assumptions; identical-corruption cases have fallbacks rather than an asserted universal solution. No independent repair-success follow-up inspected.
