---
type: "source"
kind: "paper"
title: "An Empirical Study on the Effectiveness of Security Code Review"
author: ["Edmundson, Anne", "Holtkamp, Brian", "Rivera, Emanuel", "Finifter, Matthew", "Mettler, Adrian", "Wagner, David"]
issued: "2013"
publisher: "Lecture Notes in Computer Science / ESSoS"
link: "https://doi.org/10.1007/978-3-642-36563-8_14"
doi: "10.1007/978-3-642-36563-8_14"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Human security review, rare threats and warning decisions"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# An Empirical Study on the Effectiveness of Security Code Review

**Provenance.** Found through primary security-review experiments. Read [author-hosted paper](https://people.eecs.berkeley.edu/~daw/papers/coderev-essos13.pdf), especially §§3–4. Parallel reader checked page-specific table layout and parent checked quoted results. DOI verified; chapter pp.197–212, references below use manuscript pages1–16.

**Who is behind it.** Academic security researchers at Cornell, Houston–Downtown, Puerto Rico Polytechnic and Berkeley. TRUST/NSF, AFOSR and graduate fellowship support acknowledged. Subjects are thirty paid oDesk web developers, not a random specialist-auditor population.

## Facts

- Each reviewer examined one PHP application of "approximately 3500 lines of code" (§3.4, p.5), with seven scored vulnerabilities: four XSS, two SQL injections and application-wide CSRF. Some vulnerabilities were inserted/forward-ported; one XSS was discovered by participants (§§3.1/4.1). Every application reviewed was vulnerable (100% application-level prevalence). Original 2013 experiment. ^f1
- Mean found count was 2.33/7, SD1.67: "2.33" (§4.2, p.8). Derived mean recall is about33.3%, misses66.7%; nobody found more than five. This is recall of seven known vulnerabilities, not every actual defect. Original 2013 result. ^f2
- Reviewers were "told to spend 12 hours" (§3.4, p.5), at $20/hour; actual hours and compliance with manual-only review could not be verified (§3.6). Twelve hours is an assigned application budget, not measured time per item. Original 2013 protocol. ^f3

## Views

- Edmundson and colleagues favor multiple reviewers; resampling their thirty subjects suggests about ten reviewers for an80% chance of finding all seven and fifteen for95% (§4.5). This is a simulation conditional on one app/sample, not an observed independent rotation treatment. ^v1

## Summary

Even a security-focused review with a nominal multi-hour budget leaves many known flaws undiscovered. The code-understanding task resembles semantic auditing more closely than baggage-image search, but all reviewed items are positive and reviewers know they are looking for vulnerabilities. Discovered flaws are correlated across reviewers. The result therefore challenges a perfect-review assumption without supplying the error probability for a rare, adversarial AI action stream.

## Key numbers

- Thirty reviewers; seven known flaws in roughly3,500LOC; average2.33 found (pp.5,8).
- Assigned12hours/application; actual latency unknown (pp.5–6).

## Methods and limits

Single anonymized CMS version, freelancers, unobserved effort and tool use, partial all-defect ground truth. Vulnerabilities per line are density, not independently sampled target prevalence. Simulated multi-review benefits should not be treated as measured resistance to an adaptive adversary.
