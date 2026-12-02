---
type: "source"
kind: "paper"
title: "Automatic placement of authorization hooks in the linux security modules framework"
author: ["Ganapathy, Vinod","Jaeger, Trent","Jha, Somesh"]
issued: "2005-11-07"
publisher: "Proceedings of the 12th ACM conference on Computer and communications security"
link: "https://doi.org/10.1145/1102120.1102164"
doi: "10.1145/1102120.1102164"
original: "https://pages.cs.wisc.edu/~vg/papers/ccs2005a/ccs2005a_html/"
version: "Read edition shown as 2005; bibliographic issued date from bib"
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

# Automatic Placement of Authorization Hooks in the Linux Security Modules Framework

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-20/Automatic Placement of Authorization Hooks in the Linux Security Modules Framework.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://pages.cs.wisc.edu/~vg/papers/ccs2005a/ccs2005a_html/); this is a source reading, without experimental replication.

## Who is behind it

Wisconsin/Penn State security researchers; ONR-supported, evaluating their own TAHOE prototype.

## Facts

- TAHOE recognizes kernel operations through manually written and refined code-pattern idioms. Exact excerpt: "writing idioms is an iterative, manual procedure" (section 3.2.2, Writing idioms). As of 2005. Original authors' methods. ^f1
- The socket evaluation covers 12 hooks placed at 12 reference locations; TAHOE identifies all these placements without false negatives. Exact excerpt: "12 socket hooks, which are placed at 12 locations" (section 4.1, Precision of Hook Placement). As of 2005. Original tool evaluation. ^f2

## Views

- The authors argue semantic analysis can assist hook placement while reducing the need for developers to reason jointly about kernel and policy code. ^v1

## Summary

TAHOE combines analysis of authorization-hook semantics with recognition of conceptual kernel operations, then places hooks to cover those operations. Recognition depends on kernel experts writing and refining code-pattern idioms. The experiment uses Linux 2.4.21 and treats existing SELinux hook placements as the reference. The socket portion identifies all twelve reference placements; extra authorization is still possible. This is constructive placement assistance under supplied operation definitions, rather than an independent proof that every security-sensitive operation was identified. The paper also leaves argument assignment and resource-instance identification partly manual. Its evidence concerns historical kernel mediation, not audit storage durability or current Linux behavior.

## Methods and limits

Author HTML title, methods sections 3.2.2 and 3.3, evaluation 4.1, end notes; selected surrounding passages.

Selected methods/evaluation prose checked; image tables and algorithms not visually verified. Reference placement is presumed correct. No artifact execution or modern-kernel evaluation.

**Full-text handling.** Tier 2; no article-specific reuse licence observed in HTML. Translator copyright is separate from article rights.

## Source and versions

- https://pages.cs.wisc.edu/~vg/papers/ccs2005a/ccs2005a_html/
