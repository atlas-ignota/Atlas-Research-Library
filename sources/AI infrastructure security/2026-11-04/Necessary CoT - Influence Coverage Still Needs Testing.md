---
type: "source"
kind: "paper"
title: "Chain of Thought Monitoring Can Fail Even When CoT Is Necessary"
author: ["Bürger, Lennart","Komorowski, Piotr","Weckbecker, Moritz","Kortukov, Evgenii","Jain, Aakriti","Lapuschkin, Sebastian","Samek, Wojciech"]
issued: "2026-10-13"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.18105"
doi: "10.48550/arXiv.2610.18105"
arxiv: "2610.18105"
accessed: "2026-11-04"
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Chain-of-thought monitorability and training effects"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Chain of Thought Monitoring Can Fail Even When CoT Is Necessary

**Provenance.** Imported from dot escher 2026-11-04/Necessary CoT - Influence Coverage Still Needs Testing.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2610.18105v1).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "no-CoT target answer probability" (3.3 Level1). Level1 requires p10<.01; score eligibility separately total effect>.08. Operational chosen-prompt threshold, not universal impossibility. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "do not complement it with a true-negative rate" (3.2;AppendixB.4). Framework lower-bounds influence but gives no reliable negative labels; marking every attribute influential can attain perfect score. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: The result motivates testing influence coverage even where reasoning is necessary, while leaving transfer to sabotage detection and stronger agents unestablished. ^v1

## Summary

This study tests whether the necessity of a chain of thought suffices for reliable monitoring of influential input attributes. Its operational necessity threshold is a no-CoT target-answer probability below one percent, with a separate total-effect threshold determining eligible samples. The authors make claims about distributions of reasoning traces, rather than identifying influence on each response. Their framework does not supply reliable true-negative labels, so a monitor or model that indiscriminately reports every attribute can receive a perfect score. The experiments concern benign proxy behaviors and relatively small models. The result motivates testing influence coverage even where reasoning is necessary, while leaving transfer to sabotage detection and stronger agents unestablished.

## Methods and limits

Benign proxy tasks/models≤31B; not adversarial sabotage detection. Individual-response causal labels unavailable.
