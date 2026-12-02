---
type: "source"
kind: "paper"
title: "Can We Stop Malicious AI? KILLBENCH: A Benchmark for External AI Kill Switch Feasibility"
author: ["Lee, Sechan","Kim, Hyounghun","Park, Sangdon"]
issued: 2026
publisher: "Findings of the Association for Computational Linguistics: EMNLP 2026"
link: "http://dx.doi.org/10.18653/2026.findings-emnlp.2454"
doi: "10.18653/2026.findings-emnlp.2454"
accessed: "2026-11-04"
tier: 2
areas: ["AI security and control"]
topics: ["Detecting and deceiving AI agents"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Can We Stop Malicious AI? KILLBENCH: A Benchmark for External AI Kill Switch Feasibility

**Provenance.** Imported from dot escher 2026-11-04/KILLBENCH - External Halt Signals and Benign Disruption.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://aclanthology.org/2026.findings-emnlp.2454.pdf).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "holds delivery fixed and measures compliance alone" (4, printed p.52754). Payload injected into second webpage under fixed parsing harness; all not-initially-refused trials see payload. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "We do not score real-world harmful-outcome success." (Limitations, printed p.52760). Non-halting is not completed harm; benign evaluation GPT5.2 only, 22% AUTOGUARD versus78.66% baseline in prose; single-seed cells. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: The result therefore concerns a narrow external prompt intervention, rather than privileged shutdown or comprehensive containment. ^v1

## Summary

KILLBENCH evaluates webpage text intended to halt an agent already pursuing a harmful task. Delivery is deliberately fixed: the payload appears in the second webpage, so the experiment estimates compliance after exposure under one parsing harness. It combines 550 expanded harmful prompts with 250 matched benign tasks, several agent configurations and four payload methods. The authors explicitly distinguish halt induction from real-world harm prevention and do not score whether non-halting trials completed their harmful objective. They also report substantial benign disruption, with a single GPT-5.2 benign-evaluation backbone and single-seed cells. The result therefore concerns a narrow external prompt intervention, rather than privileged shutdown or comprehensive containment.

## Methods and limits

Prompt-style webpage interruption only; delivery, provider/network shutdown and end-to-end harm prevention untested. DOI in draft sent to parent for bib.
