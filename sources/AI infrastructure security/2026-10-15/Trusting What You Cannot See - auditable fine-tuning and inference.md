---
type: "source"
kind: "paper"
title: "Trusting What You Cannot See: Auditable Fine-Tuning and Inference for Proprietary AI"
author: ["Jin, Heng","Zhang, Chaoyu","Yu, Hexuan","Shi, Shanghao","Zhang, Ning","Hou, Y. Thomas","Lou, Wenjing"]
issued: "2026-08"
publisher: "USENIX Association"
link: "https://www.usenix.org/system/files/usenixsecurity26-jin.pdf"
accessed: "2026-10-15"
tier: 1
areas: ["AI infrastructure security","AI security and control"]
topics: ["AI workload verification and covert compute"]
found-by: "dot escher"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-by: "codex-2"
related-arxiv: "2603.07466"
edition: "Final publisher proceedings PDF, including appendices A–J"
bibliography-check: "Preprint identity verified by helper; final proceedings metadata from publisher BibTeX."
---

# Trusting What You Cannot See: Auditable Fine-Tuning and Inference for Proprietary AI

## Provenance
Imported escher draft. Root read final USENIX design/threat model, overhead table, sampling, numerical limitations and backdoor appendix; code/full derivations uninspected. Helper verifies the same-title March preprint; final August 2026 metadata come from USENIX BibTeX. Results below use final proceedings, pp.6067–6086.

## Who is behind it
Jin and colleagues at Virginia Tech/Washington University evaluate their AFTUNE framework. ONR, NSF and ARO support is acknowledged. Systems expertise and developer-selected tests do not establish independent validation or provider adoption.

## Facts
- Verification occurs "after execution completes" (§4.2, p.6070); online auditing may reveal sampling preferences (§5.8). As of August 2026; original design/threat analysis. ^f1
- Qwen3-14B takes 128.1 versus 114.9 seconds (+11%), with 178.9 GB "per 2048 samples"; four-layer/16-step blocks need 39.8-second preparation and 122.1-second verification (Table 1, p.6075). Same edition; original benchmark. ^f2
- Two Llama-3.1-8B backdoors create detectable deviations "if an attacked block is selected" (Appendix G/Figure 11). Same edition; original conditional test. ^f3
- Authors recommend float32 as the "minimum precision" after bfloat16 tolerance failures (§6.4.1). Same edition; original numerical recommendation. ^f4

## Views
- Jin and colleagues argue AFTUNE makes proprietary-AI auditing practical (§8). Adoption confidence is not quantified. ^v1

## Summary
AFTUNE commits to boundary states during fine-tuning/inference and later replays sampled blocks in a trusted environment. Stored-data integrity and computational correctness are separate checks. Ordinary accelerators run the main workload while the protected checker holds only part of the model.

This reduces the need for a whole-model TEE, but training overhead is only one cost. Stored traces, preparation and per-block replay matter separately. The selected Qwen configuration adds eleven percent training time while requiring substantial storage and verification work.

Security assumes a trusted starting commitment, hashes and TEE. Sampling yields probabilistic detection; a detectable deviation in a selected block does not mean every attack is selected. Online audit choices can leak preferences. Table 2 detection rates are analytical, not trial frequencies.

Tolerance choices further constrain integrity. The experiment does not establish that audits precede harmful output or that a provider has no unchecked path.

## Key numbers
- Qwen: 128.1/114.9 s; 178.9 GB; 39.8 s preparation/122.1 s verification (Table 1, f2).

## Methods and limits
Developer implementation on real TEE hardware; trusted checkpoint/hash/TEE assumptions. Two backdoor examples, probabilistic sampling and nonexhaustive numerical attack search. No production-completeness or adoption measurement.
