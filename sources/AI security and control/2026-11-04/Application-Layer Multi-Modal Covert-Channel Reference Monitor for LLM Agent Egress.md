---
type: "source"
kind: "paper"
title: "An Application-Layer Multi-Modal Covert-Channel Reference Monitor for LLM Agent Egress"
author: ["Metere, Alfredo"]
issued: "2026-05-20"
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.20734"
doi: "10.48550/arXiv.2605.20734"
arxiv: "2605.20734"
accessed: "2026-11-04"
license: "arXiv perpetual non-exclusive license"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["Covert-channel capacity and assurance limits"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# An Application-Layer Multi-Modal Covert-Channel Reference Monitor for LLM Agent Egress

**Provenance.** Imported from dot escher 2026-11-04/Application-Layer Multi-Modal Covert-Channel Reference Monitor for LLM Agent Egress.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2605.20734v1).

**Who is behind it.** An Enclawed author evaluates his implementation.

## Facts

- The source states "auditing, not enforcing" (§6.2, discussion of Table3). Prose says noise injector, semantic scrambler and entropy scanner audit in default posture; detection in all tested trials does not imply disrupted channel. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "We report this as a bound" (§8, image mean-luma limitation discussion). Prose says default B=8 fixes per-image capacity at3bits, B=2 at1bit; expressly a bound rather than100% closure. No table-dependent inference used. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: The inspected passages support selected encoder tests and bounded residual channels under trusted-runtime assumptions, not general prevention of covert exfiltration or compromised-producer behavior. ^v1

## Summary

The implementation combines text and media egress defenses, but its default text posture audits several channels instead of enforcing disruption. The results must therefore distinguish successful detection from reduced communication capacity. For images, mean-luminance bucketing leaves a stated per-image capacity bound, with the default bucket count corresponding to three bits, rather than claiming complete channel closure. Signed-producer exemptions and host mediation further constrain what is covered. The inspected passages support selected encoder tests and bounded residual channels under trusted-runtime assumptions, not general prevention of covert exfiltration or compromised-producer behavior.

## Methods and limits

Read relevant text and selected result/table text, no artifacts, replication or visual table validation. Select prose claims for final note; trusted host and signed producer exemptions remain boundaries.
