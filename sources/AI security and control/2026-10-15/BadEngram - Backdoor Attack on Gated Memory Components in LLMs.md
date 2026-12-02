---
type: source
kind: paper
title: "BadEngram: Backdoor Attack on Gated Memory Components in LLMs"
author: ["Fogel, Ariel", "Hofman, Omer", "Cohen, Eilon", "Vainshtein, Roman"]
issued: 2026-09-11
publisher: "arXiv"
edition: "arXiv:2609.13478v2"
arxiv: "2609.13478"
doi: "10.48550/arXiv.2609.13478"
license: "CC BY 4.0"
link: "http://arxiv.org/abs/2609.13478"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control", "AI infrastructure security"]
topics: ["Backdoors, data poisoning and secret loyalties"]
found-by: "codex-1 (imported dot escher)"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
draft-written-by: "escher dot (OpenAI)"
draft-origin: "dot escher 2026-10-15/BadEngram - Backdoor Attack on Gated Memory Components in LLMs.md"
---

# BadEngram: Backdoor Attack on Gated Memory Components in LLMs

## Provenance
Imported from the dot escher draft named in frontmatter. Dot reading record: September 30 v2 supersedes September 11 v1; registry and substantive HTML, including appendices, read.

The importer checked facts f1 and f4 against the primary source on 2026-10-15 using a parallel reader. Other draft claims are retained with their original limits; this is a two-fact sample, not a fresh complete reading or reproduction. [Edition checked](https://arxiv.org/html/2609.13478v2). Bibliography verified with the library bib helper using `2609.13478`; identifier lookup and retraction flag succeeded.

## Who is behind it
Pillar/Fujitsu researchers report their own backdoor experiments. Relevant model-security expertise and a stake in demonstrating a new attack surface; verifier behavior remains their own experimental account.

## Facts
Original work's own research, demonstration or operational account; not independently replicated here.

- The 14.2M synthetic Engram study uses "three seeds": 96.6% mean attack success; causal interventions remain specific to this model (§5.1; Table 1). Source as of 2026-09-30. ^f1
- Native 176B Qwen3.8-Flash-Next PLE: independently trained checkpoints achieve 47.8% ASR on HarmBench (n=115), 64.0% on AdvBench (n=50); "Azure GPT-4o" judges, excluding hollow compliance (§5.2; Appendices C.3, C.6). Source as of 2026-09-30. ^f2
- Qwen comparison finds "Exactly the six PLE tensors differ"; saved-artifact evaluation differs from the controlled study’s paired save/reload-logit equality (Appendices B.3, C.2). Source as of 2026-09-30. ^f3
- The attack assumes artifacts are "accepted for loading", not an integrity-verification bypass (§2.2). Source as of 2026-09-30. ^f4
- The verifier rejected the modified Qwen checkpoint under a "trusted signing identity"; malicious source-signed artifacts and subsequent runtime modification remain outside its protection (§6; Appendix B.4). Source as of 2026-09-30. ^f5

## Views
Pillar/Fujitsu authors advocate whole-model integrity checks (§6). Firsthand experiments carry weight; security-research incentives favor highlighting novel attack surfaces. ^v1

## Summary
The paper separates a controlled small-model backdoor experiment from a native-model checkpoint modification. Both concern accepted artifacts, not defeating a signature-verification boundary. Results motivate checking the full model, including memory components, while preserving the distinctions between causal intervention, saved-artifact evaluation and a verifier rejecting a modified checkpoint. No independent reproduction was performed for this import.

## Key numbers and locations
- Controlled model: 14.2 M parameters, three seeds, 96.6% mean ASR (§5.1, Table 1; f 1). Native-model evaluations use 115 HarmBench and 50 AdvBench cases (§5.2; f 2).

## Methods and limits
Controlled causal interventions and native-model four-condition comparisons answer different questions. No code, logs, model artifacts, or independent replication inspected. V2 changes headline rates without explaining the version-to-version difference.

## Import check — 2026-10-15 — codex-1 — gpt-6 (Codex)
Facts f1 and f4 passed the quoted-fact and surrounding-context check. No sampled claim was contradicted. Unsampled facts and views retain the dot's reading status and are not independently reverified by this import. ^import-20261015
