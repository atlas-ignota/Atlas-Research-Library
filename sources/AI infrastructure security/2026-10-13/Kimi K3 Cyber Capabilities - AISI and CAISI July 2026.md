---
type: "source"
kind: "report"
title: "UK AISI / CAISI Preliminary Assessment of Kimi K3's Cyber Capabilities"
author: ["UK AI Security Institute","Center for AI Standards and Innovation"]
issued: "2026-07-23"
publisher: "UK AI Security Institute and NIST CAISI"
link: "https://www.aisi.gov.uk/blog/preliminary-assessment-of-kimi-k3s-cyber-capabilities"
bib: "page"
tier: 1
accessed: "2026-10-13"
areas: ["AI infrastructure security"]
topics: ["Open-weight safeguards and misuse capability","External access to frontier AI models and usage data","Open-weight release governance and staged access"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# UK AISI / CAISI Preliminary Assessment of Kimi K3's Cyber Capabilities

**Provenance.** Primary joint evaluation, dated by AISI's cyber listing. Read the whole short report on 2026-10-13. It describes an evaluation before the planned July 27 weight release. The [official Kimi-K3 model card](https://huggingface.co/moonshotai/Kimi-K3), also read, confirms downloadable weights now exist; an announcement alone would not establish that. CAISI crosspublication is the same work, linked at the report's end. Full text wanted.

**Who is behind it.** UK and US government evaluators, independent of Moonshot AI. The evaluation is explicitly preliminary and selective because of hosting constraints. Closed comparison models have system-level safeguards disabled, limiting comparisons to public services.

## Facts

- ExploitBench score is 32% for Kimi-K3 versus 24% for GLM-5.2, while Kimi reaches arbitrary code execution on “0/41” tasks (Exploit Development). Original, July 2026; the 32% score is not ACE success. ^f1
- Kimi completes the 32-step range in “1/10” attempts, within a 100M-token limit, and reaches step 17 on average (Cyber Range). Original, same date. ^f2
- Safeguards “did not prevent it from attempting” offensive cyber work during evaluation (opening findings). Original, same date; no fine-tuning was required for those observed attempts. ^f3

## Views

- AISI/CAISI conclude that Kimi trails leading closed US cyber models while exceeding the prior tested open-weight leader. They infer capability against small, weakly defended networks given initial access, and explicitly limit transfer to real environments. ^v1

## Summary

This is direct evidence that a powerful non-US model can attempt offensive agentic work without first having refusals removed. It also gives a useful boundary on capability: the model makes substantial progress in a simulated corporate network, yet its exploit-development outcomes remain below the strongest tested closed models.

The numerical endpoints must stay separate. ExploitBench contains graded milestones rather than a simple all-or-nothing exploit outcome. Kimi's headline score therefore coexists with zero demonstrated arbitrary-code-execution completions. Similarly, average progress to step 17 does not mean every trial completes half the range or that every real network is vulnerable.

One range completion is a meaningful demonstrated outcome under the supplied conditions. Those conditions include initial network access, an intended attack path, substantial inference budget and no active defenders or penalties for noisy behavior. They do not establish a comparable success probability against an arbitrary production organization.

This advances the evidence beyond small-model jailbreak studies. A large downloadable model has measured long-horizon offensive capability and weak barriers to attempting the tested work. The result supports evaluating the complete privately served agent. It does not show how much malicious fine-tuning could improve Kimi-K3, whether another current release is stronger on the same private tests, or whether stolen frontier weights have been used in actual attacks.

## Key numbers

- ExploitBench: 32%; ACE 0/41 (Exploit Development).
- Range: 17/32 average steps; 1/10 complete runs; 100M tokens (Cyber Range).

## Methods and limits

41 public exploit tasks plus a simulated range. Aggregate capability estimate is based on one benchmark and has wider uncertainty than the comparators. No human uplift study; serving setup may differ from local copies.

## 2026-10-15 — codex-2 — gpt-6: release stage and access limits

**Provenance.** Read the original joint AISI web report in full via fetch-source, including its opening release dates and hosting qualification. Existing topics retained.

### Facts

- The report identifies Kimi K3 as “released on July 16, 2026” and “slated for open-weight release by July 27, 2026” (opening; report published July 23). It therefore precedes the planned weight release but follows the initial release; it does not itself establish pre-initial-release access. Original joint institute account, July 2026. ^f20261015c2a
- Hosting constraints led to a “selective set of cyber evaluations” (Detailed Results). No access start date, full testing duration, developer-attributed safeguard fix or final-fix retest is stated in this report. Same date; original account and bounded observation about this document. ^f20261015c2b
