---
type: source
kind: paper
title: "AI Code Sandboxes: A Comparative Security Study. Part 1 of 2 -- Engine-Level Properties (Attack Surface, Leakage, Stackability, CVE History, Patch Cadence, Fuzzing)"
author: ["Andronchik, George", "Lokhmakov, Pavel"]
issued: 2026-06-07
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.08433"
arxiv: "2606.08433"
doi: "10.48550/arXiv.2606.08433"
license: "http://creativecommons.org/licenses/by/4.0/"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security"]
topics: ["Testing AI-agent sandboxes and host integration boundaries"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# AI Code Sandboxes: A Comparative Security Study. Part 1 of 2 -- Engine-Level Properties (Attack Surface, Leakage, Stackability, CVE History, Patch Cadence, Fuzzing)

## Provenance

Primary abstract/byline and HTML §§2.4–2.5 read, with architectural context. arXiv v1 submitted 7 June; internal title page is dated 24 May 2026. bib helper failed twice (HTTP 503, then 429), so page-derived fields are retained as pending. DOI shown by arXiv: 10.48550/arXiv.2606.08433. Whole-paper claims outside the reading scope were not independently checked.

## Who is behind it

Researchers affiliated on the page with fellows.tech and orbitalab.dev compare products and engine classes. No peer-review or independent replication status was established here. Their CVE classification is an analytical choice, not a vendor’s statement that an exploit worked.

## Facts

- The authors use a 24-month window ending 20 May 2026 and six information channels. Exact source text: "2024-05-20 → 2026-05-20" (2.4.1). As of 2026-06-07; original source statement, not independently reproduced. ^f1

- They explicitly say coordinated disclosure makes near-zero public-disclosure-to-release latency a dataset artifact. Exact source text: "not a
project-quality signal" (2.4.6). As of 2026-06-07; original source statement, not independently reproduced. ^f2

- They acknowledge neither 2026 Firecracker advisory demonstrates full host RCE. Exact source text: "Neither is a demonstrated
full RCE on host" (2.4.5). As of 2026-06-07; original source statement, not independently reproduced. ^f3

## Views

- The authors prioritize downstream pin/update policy over release-day latency and warn that zero published CVEs can reflect little testing. Their ordering is descriptive, without a quantified cross-engine expected flaw rate. ^v1

## Summary

This is a directly relevant measurement framework and citation lead. It separates engine classes, disclosed bug categories and downstream patch pins, and correctly warns that coordinated release timing can create misleading zero-day patch statistics. The paper itself disclaims demonstrated host RCE for those advisories. Its windowed counts are not annual full-escape rates, and its cited G-Fuzz results concern a customized gVisor derivative.

## Key numbers

Twenty-four-month observation window (f1). Downstream lag and SLOC/star measures were not independently remeasured.

## Methods and limits

No paid-escape ledger, monitored-production trial or normalized forward-looking flaw rate. Table values were not used here because classification boundaries matter more than flattened totals. Page-derived bibliographic metadata remains pending helper verification.
