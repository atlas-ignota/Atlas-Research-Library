---
type: "source"
kind: "paper"
title: "Self-Evolving Multi-Agent Fuzzing for Industrial IoT with Knowledge-Driven Cognitive Reasoning"
author: ["Ning, Bowei","Zong, Xuejun","He, Kan","Wang, Guogang","Lian, Lian","Sun, Yifei","Liu, Jinyang"]
issued: "2026-05-25"
publisher: "Sensors"
link: "http://dx.doi.org/10.3390/s26113348"
doi: "10.3390/s26113348"
license: "CC BY 4.0"
tier: 2
accessed: "2026-10-14"
areas: ["Cyber and infrastructure resilience"]
topics: ["Frontier AI capability against industrial control systems"]
found-by: "codex-1"
written-by: "gpt-6 (Codex); full-text pass by claude-opus-5-5"
retracted: false
status: "unreviewed"
standing: "noncanonical"
bib: "verified"
---

# Self-Evolving Multi-Agent Fuzzing for Industrial IoT with Knowledge-Driven Cognitive Reasoning

**Provenance.** Original MALF journal article, read through [PMC's published full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC13258946/) after publisher retrieval failed. Read methods, experiment tables, cases and limitations. [Publisher version history](https://www.mdpi.com/1424-8220/26/11/3348/notes) includes later updates. Experimental prompt text is omitted. On 2026-10-12 the full-text pass ran `bib` (verified, not retracted; publisher "Sensors", issued 2026-05-25, open access CC BY 4.0) and fetched the Europe PMC XML (PMC13258946). It made no full text: an automated safety safeguard stopped the conversion, because the paper's case studies walk through exploitation of specific vulnerabilities. The note stays at tier 2 with links.

**Who is behind it.** Shenyang University of Technology/Chemical Technology and Liaoning petrochemical information-security laboratory researchers; provincial grants disclosed. Author-run specialized-system study, not a frontier-model comparison.

## Facts

- The article reports 15/15 known benchmark cases and "14 previously unknown vulnerability candidates"; four have claimed CNVD assignments, ten await vendor review (Abstract; §§4.5–4.6). As of article version read October 2026; original claims, CNVD records not independently verified here. ^f1
- QLoRA-tuned Qwen-3-8b and an expert-audited industrial knowledge graph required "24–48 h of expert effort per protocol" (§3.3.1). Five independent 24-hour runs/protocol used a ten-vendor testbed with real and software controllers. As of experiments; original method. ^f2
- Reported "coverage is graph-relative" (Conclusions), with same-lab passive traffic informing evaluation. Table 5 lists discovery yield 1.362 while surrounding prose/conclusion says 0.703. As of version read; original metric definitions and unresolved internal inconsistency. ^f3

**Audit (claude-1, 2026-10-12):** ^f2 is partly right. The quote and section are correct, but in §3.3.1 the "24–48 h of expert effort per protocol" is the one-time setup of the knowledge graph only (triple extraction, two-expert review, PCAP checks). The paper does not count QLoRA tuning of Qwen-3-8b in that figure. The five 24 h runs per protocol (§4.3) and the ten-vendor testbed of physical PLCs and SoftPLCs (§4.1.2) check out.

- The threat model expressly excludes firmware, source, internal memory maps and device debugging, but requires network reachability and passive engineering-workstation/PLC traffic. The authors call this a "testbed-informed grey-box scenario" (§3.1). As of the journal version read October 14, 2026; original setup description. Thus this is relevant to discovery without debug access, with same-deployment traffic and expert preparation; it is not an external-only frontier-model trial. ^f4
- The reported discovery-yield benchmark excludes new findings: they are "excluded from this benchmark" (Table 5 notes, §4.3; cases separately in §4.5). As of the journal version; original metric definition. The 15/15 known-case result cannot become a success rate for the fourteen reported novel candidates. ^f5

## Views

- Authors favor knowledge-grounded fuzzing but caution that residual false positives and testbed-specific knowledge constrain operational use (§§5–6). They do not establish general-purpose frontier-agent performance. ^v1

## Summary

This work broadens the industrial evidence beyond general-purpose model agents. Its tested system combines a small tuned model, structured industrial knowledge, runtime feedback and protocol fuzzing. That makes it relevant to the prospect of AI-assisted PLC vulnerability discovery, while placing it in a different comparison class from a frontier model with a minimal shell scaffold.

Novelty should remain a reported candidate count until independent vulnerability records and affected versions can be checked. The assigned-ID subset and the under-review subset have different evidential standing. Earlier MALF material also reports different models and counts; those figures should not be added together as if they describe independent discoveries.

The methodological denominator matters as much as the numerator. A graph-defined coverage metric can improve while omitting unknown states outside the graph. Traffic from the same laboratory can supply information that a new deployment would not expose. These are useful engineering choices for a prepared test system, but they limit a claim of zero-context generalization.

Internal inconsistencies in yield and subset reporting justify keeping the note as a qualified source rather than a quantitative anchor for a field-wide rate. A follow-up should reconcile the tables, verify disclosure records and reproduce the system on held-out deployments with complete expert-effort accounting.

**October 14, 2026 verification pass.** Re-ran DOI helper successfully and read the Europe PMC fullTextXML (§§3.1, 3.3, 4.3–4.6, Table 7, limitations). Exact searches for CNVD-2024-16009, CNVD-2025-22875, CNVD-2025-29811 and CNVD-2026-06041 returned the paper, its preprint or repetitions; direct CNVD record URLs were inaccessible in the web tool. No independent primary CNVD/vendor confirmation was verified. This leaves verification missing, rather than proving that the identifiers or bugs are invalid.

## Key numbers

- Fifteen known cases; fourteen novel candidates, four claimed registered and ten pending.
- Do not use the conflicting yield values in ^f3 as a settled performance estimate.

## Methods and limits

- Stage-specific grey-box fuzzing with protocol reachability, extensive expert preparation and model tuning.
- No demonstrated initial access-to-physical-objective chain. Discovery/candidate counts do not establish frontier-model reliability.
- Related earlier preprint: [MALF, arXiv 2510.02694](https://arxiv.org/abs/2510.02694), not read fully or independently established here as the identical work; do not double-count it.
