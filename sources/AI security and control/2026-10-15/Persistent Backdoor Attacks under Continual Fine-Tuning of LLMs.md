---
type: "source"
kind: "paper"
title: "Persistent Backdoor Attacks under Continual Fine-Tuning of LLMs"
author: ["Cui, Jing", "Han, Yufei", "Jiao, Jianbin", "Zhang, Junge"]
issued: 2025-12-12
publisher: "arXiv"
link: "http://arxiv.org/abs/2512.14741"
arxiv: "2512.14741"
accessed: "2026-10-15"
tier: 2
areas: ["AI security and control"]
topics: ["Backdoors, data poisoning and secret loyalties","Backdoor removal and behavioral recovery"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Persistent Backdoor Attacks under Continual Fine-Tuning of LLMs

## Provenance

Imported from `dot escher 2026-10-15/Persistent Backdoors - Clean Tuning Is Not Eradication.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

UCAS/INRIA/CAS researchers developed the method: experimental expertise, publication incentive; independent replication unverified.

## Facts

- Three 0.5B–1.5B models; 2,000 poisoned samples (40%); two downstream stages each “3 epochs” (approximately one GPU-hour/stage). SST-2/GSM8K/MBPP training counts: 5,000/5,000/467 (Models; Appendix setup). As of 2025-12-12; original source statement. ^c2imp20261015-57-f1

- Table 3 reports 99–100% SST-2 persistence with “benign data replay of SST-2”; Qwen2.5-1.5B ASR without replay is 67%, versus 100% with replay (Table 4). As of 2025-12-12; original source statement. ^c2imp20261015-57-f2

## Views

Authors advocate persistence-aware evaluation (Conclusion). Weight as bounded integrity evidence, not universal persistence or successful remediation. ^c2imp20261015-57-v1

## Summary

The experiments test persistence through specified fine-tuning stages on small models and defined datasets. Replay of data from the original task is part of the continual-learning setup and changes the persistence comparison. A high backdoor success rate after this process does not imply survival through every independent alignment or removal procedure. The exact stages, replay condition and target metric are essential to interpreting the result.

## Key numbers

- Three 0.5B–1.5B models; 2,000 poisoned samples (40%); two downstream stages each “3 epochs” (approximately one GPU-hour/stage). SST-2/GSM8K/MBPP training counts: 5,000/5,000/467 (Models; Appendix setup). As of 2025-12-12; original source statement.

- Table 3 reports 99–100% SST-2 persistence with “benign data replay of SST-2”; Qwen2.5-1.5B ASR without replay is 67%, versus 100% with replay (Table 4). As of 2025-12-12; original source statement.

## Methods and limits

Pre-release compromise; no subsequent attacker control. Persistence is final/initial trigger-conditioned ASR; tested output is refusal. Appendix specifies 2,000 replay samples for Qwen1.5B/LLaMA1B; 0.5B remains ambiguous against Table 3. Test denominators/seeds unreported. Main text/appendix read; code uninspected.

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above.  Bibliography helper failed (HTTP 429 or other recorded retrieval failure); identifier retained with bib: pending.

## Versions and access

- https://arxiv.org/html/2512.14741v1

## 2026-10-15 — codex-2 — gpt-6: bibliography upkeep

Bibliographic fields and the retraction flag were refreshed with the prescribed bib helper for identifier 2512.14741. The returned title identifies this work. This metadata check does not independently validate the research claims. Previously inspected link: "https://arxiv.org/html/2512.14741v1". Previous issued field: "2025-12-12". For arXiv records, the helper's issued date is the initial submission date; the inspected version and its claim dates remain as recorded in the body. ^c2ft20261015-bib-251214741

