---
type: "source"
kind: "paper"
title: "Leveraging \"choice\" to automate authorization hook placement"
author: ["Muthukumaran, Divya","Jaeger, Trent","Ganapathy, Vinod"]
issued: "2012-10-16"
publisher: "Proceedings of the 2012 ACM conference on Computer and communications security"
link: "https://doi.org/10.1145/2382196.2382215"
doi: "10.1145/2382196.2382215"
original: "https://www.csa.iisc.ac.in/~vg/papers/ccs2012b/ccs2012b.pdf"
version: "Read edition shown as 2012; bibliographic issued date from bib"
accessed: "2026-10-20"
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Linux authorization-hook placement and mediation coverage"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Leveraging “Choice” to Automate Authorization Hook Placement

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-20/Leveraging Choice to Automate Authorization Hook Placement.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://www.csa.iisc.ac.in/~vg/papers/ccs2012b/ccs2012b.pdf); this is a source reading, without experimental replication.

## Who is behind it

Author-hosted CCS 2012 paper, pp.145–156; bibliography verification pending. Penn State/Rutgers security researchers evaluate their own prototype, not independent certification.

## Facts

- The implementation omits alias analysis after available analyses failed to terminate reasonably; authors acknowledge possible false negatives. Exact excerpt: "We currently do not use an alias analysis" (section 5 Implementation, Static Taint tracker). As of 2012. Original implementation description. ^f1
- For PostgreSQL tcop, generated hooks cover all 325 reference manual hooks; there are 579 generated placements. Exact excerpt: "our hooks covered every one of the manually-placed hooks" (section 6.2, PostgreSQL). As of 2012. Original tool evaluation. ^f2

## Views

- The authors present a conditional complete-mediation argument that depends on complete taint analysis and expert specifications of request inputs and lookup functions. ^v1

## Summary

The tool infers security-sensitive operations from the choices clients can make through server inputs, then places and optimizes authorization hooks. Its correctness argument is conditional on oracles for complete taint analysis and specification of user inputs and object lookups. The implementation omits alias analysis and acknowledges possible false negatives, making the assumption practically important. The authors compare generated hooks with existing manual placements in X server and PostgreSQL. All PostgreSQL reference hooks are covered, but the generated set is larger and finer grained. Agreement with manual placements is useful empirical evidence, not an independent completeness oracle. Claimed effort reductions measure narrowed candidate sets rather than observed developer hours.

## Methods and limits

Author PDF front matter, sections 4.4-4.5, 5 and 6.2; neighboring method/evaluation prose.

Conditional analysis assumptions, omitted alias analysis and program-specific lookup specifications; figures not visually checked; no artifact execution.

**Full-text handling.** ACM notice restricts republication/server posting/redistribution to prior permission or fee; no open licence observed.

## Source and versions

- https://www.csa.iisc.ac.in/~vg/papers/ccs2012b/ccs2012b.pdf
