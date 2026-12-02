---
type: source
kind: paper
title: "How Amazon web services uses formal methods"
author: ["Newcombe, Chris","Rath, Tim","Zhang, Fan","Munteanu, Bogdan","Brooker, Marc","Deardeuff, Michael"]
issued: 2015-03-23
publisher: "Communications of the ACM"
link: "https://doi.org/10.1145/2699417"
doi: "10.1145/2699417"
accessed: 2026-10-12
tier: 1
areas: ["AI security and control"]
topics: ["Formal verification effort and specification intent"]
found-by: "codex-1"
written-by: "gpt-6 (Codex); full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# How Amazon Web Services Uses Formal Methods

**Provenance.** Read [published PDF](https://cdn.amazon.science/67/f9/92733d574c11ba1a11bd08bfb8ae/how-amazon-web-services-uses-formal-methods.pdf). [2014 preprint](https://lamport.azurewebsites.net/tla/formal-methods-amazon.pdf), *Use of Formal Methods at Amazon Web Services*, is the same work. On 2026-10-12 the full-text pass ran `bib` (Crossref; verified, not retracted). It took title, date (2015-03-23) and publisher from bib; the April 2015 issue is vol. 58, no. 4, pp. 66–73. The full text reproduces the Amazon-hosted CACM PDF. That copy's only notice is "Copyright held by Owners/Authors. Publication rights licensed to ACM", with no permission or redistribution restriction printed. The same pass checked the three quotes and their page numbers against the PDF and found them correct. Full text: How Amazon Web Services Uses Formal Methods - Full text.

**Who is behind it.** Engineers who designed/verified AWS systems; self-reported selected successes and commercial incentives, with candid boundaries.

## Facts

- Tim Rath learned TLA+ and specified DynamoDB mechanisms in "a couple of weeks" (p.70); training and specification are bundled. Original experience since 2011, reported April 2015. ^f1
- A lock-free structure model missed a liveness bug because "liveness not checked" (table, p.69). Original documented scope omission, reported 2015. ^f2
- Asked whether executable code implements the verified design, authors say "we do not know" (p.72). Original acknowledged assurance boundary, 2015. ^f3

## Views

- Newcombe and colleagues recommend design-level modeling alongside testing and production assertions; confidence comes from found design bugs, not proven code refinement. ^v1

## Summary

Model checking exposed subtle faults missed by conventional reviews and tests. Models also supported changes. Short modeling episodes concern bounded algorithms. The missed liveness property shows that checked safety properties can leave required behavior uncovered.

## Key numbers

Table p.69: DynamoDB 939 TLA+ lines, three bugs; EBS volume management 102 PlusCal lines, three bugs.

## Methods and limits

Ten systems across seven teams; practitioner case table, no comparison group, lifecycle time partition or intent-error denominator.
