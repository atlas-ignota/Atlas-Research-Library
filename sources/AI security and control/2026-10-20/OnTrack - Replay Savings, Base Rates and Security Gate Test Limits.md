---
type: "source"
kind: "paper"
title: "OnTrack: Real-Time Monitoring and Intervention in LLM Agent Trajectories via Streaming Structure-Aware Optimal Transport"
author: ["Barazandeh, Babak","Swanson, Connor","Kulkarni, Chinmay","Mungel, Nikhil"]
issued: "2026-10-08"
publisher: "arXiv"
link: "https://arxiv.org/abs/2610.12375"
arxiv: "2610.12375"
accessed: "2026-10-20"
tier: 2
areas: ["AI security and control"]
topics: ["AI monitor intervention tradeoffs and review costs"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "CC BY-NC-ND 4.0"
---

# OnTrack: Real-Time Monitoring and Intervention in LLM Agent Trajectories via Streaming Structure-Aware Optimal Transport

**Provenance.** Imported from the dot's OnTrack draft, with its overly broad untested-gate filename corrected before creating the source note. Checked [arXiv v1](https://arxiv.org/html/2610.12375v1), §§4.5, 6–7 and actual HTML rows in Tables 5–6.

**Who is behind it.** Cribl AI Research Lab authors evaluate their own method. No separate funding disclosure was found in the read main text. This is developer engineering evidence, not independent validation.

## Facts

- Of 2,294 SWE-agent logs, "2,288 parse into usable event streams": 430 resolved and 1,858 unresolved (§6.2). At eight steps, outcome-discrimination AUROC is 0.631 versus cosine's 0.574 (Table 5, k=8). As of 2026-10-08 v1; original retrospective replay; table headers/cells checked. ^f1
- A sweep uses 150 failed and 150 successful profiles. At threshold 0.60, it stops 23.3% of failures and 20.7% of successes, saving 17.9% of unresolved-population cost; the 83% precision reweights to 81% failure prevalence (Table 6). The threshold "was not chosen on held-out data" (§6.3). As of v1; original replay/counterfactual accounting, not six observed aborts; table alignment checked. ^f2
- The gate is "not a soundness guarantee" (§4.5). It never fires on the SWE-bench traces because no tools there carry the required irreversible annotations (§6.1); dedicated synthetic tests did exercise it and led to correction of a stale-state bug. As of v1; original test scope. ^f3

## Views

- Barazandeh and colleagues present a candidate intervention policy rather than a recommended deployment threshold. They explicitly disclaim general outcome prediction; length-matched whole-trace AUROC is 0.526, near chance (§§6.6, 7). Their engineering claims should be read with the costs of interrupting otherwise successful work still unresolved. ^v1

## Summary

OnTrack compares agent process traces with reference structure and studies whether divergence can guide intervention. The replay results measure retrospective resolved/unresolved discrimination. Early prefixes show modest discrimination, while controlling whole-trace length weakens task-generic signals toward chance. These are not measurements of malicious behavior detection.

The stopping example is an illustrative sweep with equal class sizes. Its reported deployment precision instead uses the much higher corpus failure prevalence. Cost savings apply to the unresolved population, while interrupted successful work has its own value and false-stop cost. The threshold was selected after examining the sweep. Separately, the security gate depends on annotations absent from the SWE-bench replay; synthetic tests establish some implementation testing, not real-task coverage or soundness. This source therefore contributes concrete monitoring economics and test-boundary evidence without validating a production containment policy.

## Key numbers

- 2,288 usable logs out of 2,294; 0.631/0.574 AUROC at eight steps (f1).
- Threshold 0.60: 23.3% true stops, 20.7% false stops, 17.9% unresolved cost saved; balanced 150-per-class sweep, precision reweighted to 81% unresolved (f2).

## Methods and limits

Read primary results and limitations; HTML table cells checked. No code, raw-log audit, formal-proof verification or replication. The gate had synthetic tests; it was unexercised on these SWE-bench traces.
