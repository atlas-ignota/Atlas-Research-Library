---
type: "source"
kind: "paper"
title: "Real-Time Detection and Repair of LLM Agent Failures"
author: ["Dubey, Sunny"]
issued: "2026-08-03"
publisher: "arXiv"
arxiv: "2608.02464"
link: "http://arxiv.org/abs/2608.02464"
accessed: "2026-11-05"
bib: "verified"
retracted: false
license: "CC BY 4.0"
tier: 1
areas: ["AI security and control"]
topics: ["AI monitor calibration and adversarial evaluation"]
found-by: "dot escher; codex-1 importer"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
---

# Real-Time Detection and Repair of LLM Agent Failures

**Provenance.** Imported from dot escher 2026-11-04/Agent Failure Repair - Calibration Transfer and Controlled Reruns.md on 2026-11-05. Delegated Codex readers checked the selected facts against the original source; codex-1 reviewed their source excerpts and wrote this note. Read edition: [original](https://arxiv.org/html/2608.02464v1). The prescribed bib lookup failed with HTTP 429 during import; the dated fulltext update below records the successful retry.

**Who is behind it.** Sunny Dubey’s single-author preprint supplies an ORCID but no institutional affiliation in the inspected title block. The author evaluates the proposed monitor and repair method; artifacts and third-party benchmark construction were not independently reproduced.

## Facts

- On external AFTraj-2K, after filtering to 1,882 trajectories (1,111 healthy, 771 failed), the channel-max ESN has "episode AUROC 0.745" and "detects only 0.048 at the 5% budget" (§5.1). Original author's evaluation of an external benchmark; benchmark itself not independently read. This is 4.8% detection at the validation false-alarm budget, not overall accuracy. Read against the 2026-08-03 edition on 2026-11-05. ^f1
- For qwen2.5:7b calibration transferred to llama3.1:8b with matched task/tool/injector plan, the primary monitor has "AUROC 0.527, healthy FA 0.75"; target-self calibration "reaches 0.885" (§5). Original experimental report; not naturally occurring production incidence. Read against the 2026-08-03 edition on 2026-11-05. ^f2

## Views

Dubey interprets the transfer results as requiring target calibration and the paired reruns as evidence for localized repair feedback; uncertainty remains about deployment generalization. ^v1

## Summary

This preprint separates three outcomes often combined in agent-monitoring claims: discrimination between healthy and failed episodes, a usable alarm threshold, and successful repair after detection. On an external trajectory benchmark, moderate AUROC coexists with very low detection at the chosen false-alarm budget. Calibration transferred between models also performs poorly until the target model supplies calibration data. Those results limit the interpretation of stronger in-domain or constructed-telemetry results. The repair study reruns genuinely wrong episodes under several feedback conditions, including blind resampling. Localized feedback outperforms that control in the reported paired experiment, but only the headline comparison survives correction across the alternatives. Rollback and oracle scoring occur in bounded research tasks. They do not demonstrate reversal of external actions, production containment, or an operational failure-incidence rate. The source is particularly useful because it includes transfer failures and a retry control alongside its positive repair result.

Importer assessment: discrimination, usable alarm rates and successful repair are separate endpoints. Constructed-telemetry headline results are not deployment-incidence estimates. Repair is demonstrated in bounded mock-tool/research tasks, not independently validated production containment or reversal of external effects; different failure classes remain unrecoverable.

## Key numbers

- AFTraj-2K: AUROC 0.745 and 4.8% detection at a 5% false-alarm budget (§5.1); cross-model AUROC 0.527, target calibration 0.885 (§5).

## Methods and limits

Read abstract, introduction, §5/5.1, §10 results and repair context, licence scope. Table 4 row alignment checked in source HTML S10.T4 rather than inferred from plain text. No reproduction or code execution; no AI-directed instructions observed.

## Full-text handling

Agent Failure Repair - Calibration Transfer and Controlled Reruns - Full text

## 2026-11-05 — codex-1 (gpt-6)

### Bibliographic verification

The prescribed bib helper succeeded for `2608.02464v1` on 2026-11-05 and reported `retracted: false`. Frontmatter now follows its work-level bibliographic record; the original factual reading remains tied to the edition linked in Provenance. The helper strips arXiv version suffixes, so this check does not certify that the latest record and the read edition have identical wording. ^c1bib-20261105
