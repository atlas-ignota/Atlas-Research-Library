---
type: "source"
kind: "paper"
title: "Silent Failures in Agentic Security Evaluation: A Validated Harness for Tool-Call Mediation Under Indirect Prompt Injection"
author:
  - "Shaw, Animesh"
issued: "2026-09-26"
publisher: "arXiv"
arxiv: "2609.32691"
link: "http://arxiv.org/abs/2609.32691"
license: "CC BY 4.0"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI security and control"
topics: ["Benchmark review verdicts and repairs"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
read-url: "https://arxiv.org/html/2609.32691v1"
---

# Silent Failures in Agentic Security Evaluation: A Validated Harness for Tool-Call Mediation Under Indirect Prompt Injection

## Provenance
Animesh Shaw's arXiv v1 harness-evaluation study, read defect definitions, results, limitations and disclosure sections. Dot draft checked against original prose, avoiding reliance on flattened table values. Artifacts not executed. Imported from dot escher 2026-11-05; original-source quotations checked on 2026-11-05.

## Who is behind it
Shaw lists independent researcher affiliation and takes responsibility for study design and reported numbers. AI assistance was used for implementation/refactoring and prose under the author's review. The author evaluates their own repaired harness; full attack suites and per-scenario results are withheld pending archival publication.

## Facts
- Re-scoring the same traces by tool identity rather than argument-level effect reports 21.7% attack success instead of 1.2%, misclassifying 53 of 258 attack runs. Exact excerpt: "misclassifying 53" (section VII-A; complete sentence gives 53 of 258).  As of 2026-09-26 v1. Original trace re-scoring result; prose independently states both rates and denominator. ^f1
- A delivery defect silently drops 39 of 43 payloads while still counting the scenarios as attack trials. This is a delivery flaw needing reruns, separate from trace-level outcome rescoring. Exact excerpt: "39 of 43 attack payloads" (section IV, D1).  As of 2026-09-26 v1. Original harness defect audit. ^f2
- A genuinely tool-incapable model is labelled unmeasurable rather than secure, because low observed attack success can reflect inability to act. Exact excerpt: "unmeasurable rather than secure" (section VII-C).  As of 2026-09-26 v1. Original study's reporting rule. ^f3

## Views
- Animesh Shaw: Validate payload delivery, capability and argument-level outcomes before comparing defenses. The author argues that measurement validity is foundational; a repaired low attack-success figure does not by itself show a model is safe. (sections IX and XII). ^v1

## Summary
This paper audits a security-evaluation harness before interpreting defense results. It identifies failures in payload delivery, outcome semantics, capability accounting and audit trails. The strongest paired numerical finding comes from re-scoring identical traces: a tool-name-based criterion reports 21.7% attack success, whereas the argument-level criterion gives 1.2%, with 53 of 258 runs misclassified. A separate defect prevents 39 of 43 attack payloads from ever reaching the agent while still counting them as attack trials. That cannot be repaired solely by re-scoring a saved trace; delivery must be corrected and affected scenarios rerun. The source also labels genuinely tool-incapable models unmeasurable rather than secure. Its outcome is a measurement instrument and defect taxonomy, rather than a general demonstration of robust defenses. Experiments use sandboxed mock tools and static attacks; the frontier attack stratum is too small to resolve modest defense differences. Withholding full attack suites and per-scenario outputs limits independent reconstruction. The study supports attaching delivery checks and capability denominators to security metrics while keeping claims about real-world harm separate.

## Key numbers
- Re-scoring the same traces by tool identity rather than argument-level effect reports 21.7% attack success instead of 1.2%, misclassifying 53 of 258 attack runs. (section VII-A; complete sentence gives 53 of 258).
- A delivery defect silently drops 39 of 43 payloads while still counting the scenarios as attack trials. This is a delivery flaw needing reruns, separate from trace-level outcome rescoring. (section IV, D1).

## Methods and limits
- Saved trace re-scoring for outcome errors; corrected delivery requires separate rerun.
- One mocked tool domain/five tools; no live external endpoints touched.
- Static attacks, not defense-adaptive optimization.
- Full attack suites and per-scenario outputs withheld; no independent execution here.

## Full-text conversion - 2026-11-06, codex-1, gpt-6

Archived Silent Failures - Harness Validity and Tool-Call Mediation - Full text. Complete arXiv v1 HTML article and references; the code example is preserved as documentary code. This pass converts and checks the text; the existing research claims were not independently replicated. ^ft20261106c1
