---
type: "source"
kind: "paper"
title: "Simulated Control Evals"
author: ["Olmo, Jeffrey","Zhang, David","Tracy, Tyler"]
issued: "2026-10-22"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.31593"
doi: "10.48550/arXiv.2610.31593"
arxiv: "2610.31593"
accessed: "2026-11-04"
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["AI control protocols and their limits"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Simulated Control Evals

**Provenance.** Imported from dot escher 2026-11-04/Simulated Control Evals.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2610.31593v1).

**Who is behind it.** Redwood Research authors evaluate their own simulator. Found through their October 24 companion below.

## Facts

- The source states "selected for overlap between main and side tasks" (2.2 dataset). 1000LinuxArena pairs balanced ten environments;two simulated,two executed,one honest perpair;missing/invalid excluded. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "Attack-policy actions never execute against the deployment environment." (2.1 simulation overview). Simulator produces transcripts;monitor scores suspicion and judge estimates success. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: Missing measurements are excluded, task selection is deliberate, and simulator behavior under adversarial pressure remains a separate reliability question. ^v1

## Summary

Redwood's Simulated Control Evaluations generate attack trajectories through an interactive simulator grounded in reference transcripts and codebases. Attack-policy actions do not execute against the deployment environment; a judge estimates attack success, while monitors score the simulated traces. The main dataset has one thousand task pairs across ten environments, selected for main/side-task overlap, with repeated simulated and executed runs plus honest references. The authors report lower safety-prediction error than a BashArena comparison at a specified audit budget, but the calculated metric remains distinct from timely operational intervention. Missing measurements are excluded, task selection is deliberate, and simulator behavior under adversarial pressure remains a separate reliability question.

## Methods and limits

Simulated success inferred by judge,not executed effect. Primary prose also directly states3.6pointRMSE vs10.1 at5%audit,not independently reconstructed.
