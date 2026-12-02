---
type: "source"
kind: "paper"
title: "The $N-k$ Problem in Power Grids: New Models, Formulations, and Numerical Experiments"
author: ["Bienstock, Daniel","Verma, Abhinav"]
issued: "2010-01"
publisher: "SIAM Journal on Optimization"
link: "https://doi.org/10.1137/08073562X"
doi: "10.1137/08073562x"
arxiv: "0912.5233"
accessed: "2026-10-17"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid interdiction models and physical-attack estimates"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# The $N-k$ Problem in Power Grids: New Models, Formulations, and Numerical Experiments

**Provenance.** Found from the assigned citation; read the [arXiv extended version v2](https://arxiv.org/pdf/0912.5233v2), dated December 2009, and the [author-hosted extended manuscript](https://www.columbia.edu/~dano/papers/extnmk.pdf), dated May 2008. DOI metadata verified. The separate arXiv bibliographic helper returned HTTP429; DOI identity and paper byline matched. Results below refer to the extended versions, not an independently read final SIAM typesetting.

**Who is behind it.** Columbia University researchers Bienstock and Verma; funding acknowledged from NSF-0521741 and DE-SC000267. This is computational optimization research, with capacities deliberately adjusted to construct difficult test instances, rather than an empirical national-grid outage forecast.

## Facts

- **N counts lines.** "the number of lines" (Introduction, arXiv PDF p.1). The discrete model removes lines while an operator selects generators, redispatches and curtails demand. Failure means inability to meet a chosen throughput threshold; no whole-substation count is inferred. Original definition, as of 2009–2010. ^f1
- **Small-k benchmark results.** Table1 (PDF p.21), visually checked, shows that three line losses can force throughput below0.75 in a modified IEEE57-bus model, five below0.60 and six below0.50. Quote identifying the table's unit: "Attack cardinality". Table2's modified IEEE118-bus case shows two losses successful at threshold0.92, three at0.90/0.88 and four at0.84; four are unsuccessful at0.80/0.75. These are threshold tests, not exact blackout sizes. Original results, as of the read manuscript. ^f2
- **Artificial capacity settings.** Capacities were scaled "more diﬃcult" (§2.4.1, PDF p.20). IEEE57/118 cases use 78/186 arcs and4/17 generators; synthetic49/98-node examples supplement them (§2.4.1, p.19). Original experimental design, as of 2009. ^f3
- **No restoration clock.** The authors distinguish multistage blackout models from "the static models" (§1.0.1, p.2). Neither component repair duration nor customer-restoration trajectory is specified in the reported static threshold experiments. Original scope, as of 2009. ^f4

## Views

- Bienstock and Verma explain the tradeoff between more faithful AC physics and tractable combinatorial search (§1.0.4, pp.4–5). Their DC approximation supports analysis of hidden combinations but they explicitly acknowledge limitations outside normal operating conditions. No confidence interval or national count threshold is offered. ^v1

## Summary

The paper develops a mixed-integer formulation for finding minimum-cardinality line failures that defeat every allowed operator response, plus a separate continuous model that stresses line parameters and measures overload. Its central achievement is computational: searching combinations more effectively than enumeration. The continuous model is not a discrete count of destroyed sites.

The threshold results in Facts f2 are illustrative and depend on modified benchmark capacities. Their meaning is served-demand fraction after an optimized response, not duration or geography. Repairs, blackstart, crews and long-term recovery are absent. Consequently, these experiments establish neither a multi-substation national threshold nor a prolonged blackout duration.

## Key numbers

- Three/five/six lines versus0.75/0.60/0.50 throughput thresholds: Table1, p.21.
- IEEE118: two/three/four lines versus0.92/0.90/0.84 thresholds: Table2, p.21.

## Methods and limits

Table2 must be checked visually: the paragraph on p.20 claims a successful four-line attack in its0.75 example, whereas the table labels that cell F (failure), in both read extended manuscripts. This note uses the table and flags the inconsistency; final journal reconciliation remains open. DC power flow omits reactive/voltage phenomena, and the experiments emphasize computational difficulty. The discrete model's optimized redispatch is not a simulation of real-time operator behavior.
