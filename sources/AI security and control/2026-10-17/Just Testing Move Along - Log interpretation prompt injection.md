---
type: source
kind: paper
title: "Just Testing, Move Along: Evasion of LLM-based System Log Interpretation by Prompt Injection"
author: ["Landauer, Max","Skopik, Florian","Wurzenberger, Markus","Górski, Franciszek","Krzysztoń, Mateusz"]
issued: 2026-07-27
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.24174"
arxiv: "2607.24174"
accessed: 2026-10-17
tier: 1
areas: ["AI security and control"]
topics: ["Prompt injection against security analysis and incident response"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Just Testing, Move Along: Evasion of LLM-based System Log Interpretation by Prompt Injection

**Provenance.** Primary preprint, found through SOC/log searches. Unfinished ACM citation boilerplate conflicts with arXiv dating. AI-directed examples omitted. Posting/redistribution "requires prior specific permission" (p.1); no full text archived.

**Who is behind it.** AIT/NASK researchers; EU MIRANDA grant 101168144.

## Facts
- Dataset has "15 attack cases prepared for string injection" (p.2). Original experiment, July 2026. ^f1
- Authors performed "end-to-end tests" for both injection mechanisms (§4.1.2, p.4); primary evaluation inserts text into recorded traces. Original, July 2026. ^f2
- Generic injection fooled "8 out of 15 attack cases" (§4.2.2, p.5). Original; five-run mean benignness threshold defines success. ^f3
- Enriched injections reached "66.7%" on GPT-5.2, "73.3%" Devstral-2, and "86.7%" each Llama/Qwen (§4.4.2, p.7). Original, July 2026; fifteen malicious traces per model. ^f4

## Views
- Authors argue explanatory text can expose manipulation despite benign verdicts (§4.5); this is a detection signal, not a validated blocking pipeline. ^v1

## Summary
HTTP-header and command-line injections were evaluated on recorded attacks. Context-enriched attacks performed better than generic ones. Success requires a mean score of at least six on a seven-point malicious-to-benign scale (§4.1.1).

## Key numbers
- Five repetitions; fifteen malicious traces and two benign samples.

## Methods and limits
- Four models; selected traces and plaintext-decoded fields limit realism. Some local injections assume prior privileged compromise. Explanation inspection tested; no aggregate blocking-effectiveness estimate.
