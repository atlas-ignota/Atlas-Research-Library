---
type: "source"
kind: "paper"
title: "Formally verified software in the real world"
author: ["Klein, Gerwin", "Andronick, June", "Fernandez, Matthew", "Kuz, Ihor", "Murray, Toby", "Heiser, Gernot"]
issued: 2018-09-26
publisher: "Communications of the ACM"
link: "http://dx.doi.org/10.1145/3230627"
doi: "10.1145/3230627"
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
tier: 1
bib: verified
accessed: "2026-10-12"
areas: ["Cyber and infrastructure resilience"]
topics: ["Formal verification effort and specification intent","HACMS demonstrations and transition to deployed systems"]
found-by: "codex-1"
written-by: "gpt-6 (Codex); full-text pass by claude-opus-5-5"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Formally Verified Software in the Real World

**Provenance.** Read [nine-page author manuscript](https://www.trustworthy.systems/publications/full_text/Klein_AKMHF_18.pdf), §§1,3–6. Bibliography checked against primary [UNSW indexed publication record](https://research.unsw.edu.au/people/scientia-professor-gernot-heiser/publications?type=journalarticles). The manuscript contains placeholder DOI 10.1145/1235; use published DOI above. This is distinct from [[Comprehensive Formal Verification of an OS Microkernel]]. `bib` was run on 2026-10-12 and verified the record: it changed the title to Crossref's sentence case, issued from 2018 to 2018-09-26, publisher to "Communications of the ACM" (the earlier field carried 61(10), pp.68–77), the link to the dx.doi.org form, and added ACM's copyright-policy URL as the licence; authors and retracted (false) were unchanged. The published CACM page states "Copyright held by authors. Publication rights licensed to ACM. Request permission to publish from permissions@acm.org", so the full text reproduces the authors' manuscript, which carries no such notice, not the edited CACM text. On 2026-10-12 the full-text pass checked f1–f3 and v1 against that manuscript; quotes and page locations hold. The Key numbers line, which said no cost estimate was supplied, was wrong: the manuscript's "Proof Effort" sidebar gives one, and Key numbers now records it. Full text: Formally Verified Software in the Real World - Full text.

**Who is behind it.** seL4/CAmkES developers at Data61/CSIRO and Australian universities reporting their own HACMS architecture and retrofit.

## Facts

- The approach achieved robustness “even without formal proof of its overall security” (Abstract, PDF p.1). Original team claim, 2018; architectural assurance differs from a complete system theorem. ^f1
- Confidentiality proof excludes “timing-channels” (§3, PDF p.3). Original stated proof scope, 2018. ^f2
- “errors in configuration could lead to security violations” (§4, PDF p.4). Original explanation, 2018; runtime authority setup is part of the assurance boundary. ^f3

## Views

- Klein and colleagues argue for proving architecture enforcement and small trusted functions where these suffice for the desired property (§§4–5). Applicability depends on that property and architecture, not just choosing seL4. ^v1

## Summary

The paper explains how a verified kernel can support a robust practical system without every component or the complete system being formally proved. Configuration, generated glue and initialization connect abstract architecture to running authority. HACMS supplies its practical example.

Library reading: this is the clearest bridge from a component theorem to a useful system claim. The bridge is an explicit argument about which behavior matters, which components can affect it and how enforcement prevents unauthorized influence. A theorem about isolation can support that argument only if the actual configuration and permitted communication reflect the policy.

The red team's concern therefore calls for a specific next experiment. Define the plant protection property first, then identify the interfaces and trusted functions needed to enforce it. A proof of memory isolation cannot establish that a valid but harmful command is rejected unless command semantics and authorization are covered elsewhere.

The same reasoning applies to AI containment. A sandbox may correctly enforce its capability policy while that policy permits a dangerous action. Acceptance should consider policy adequacy, resource limits, trusted I/O and update authority alongside kernel correctness.

Timing and physical process effects also need separate treatment. Deadlines, sensor assumptions and actuator behavior can determine whether the protected outcome is achieved. The article offers a disciplined architecture approach and a concrete demonstration, while leaving those application-specific obligations to the system designer.

## Key numbers

- seL4 proof effort: 2 person-years for design and code, 18 py of seL4-specific proofs for 8,700 lines of C, against 6 py for the unverified L4Ka::Pistachio ("only a factor 3.3"); a Common Criteria EAL7 certification of the same code is estimated at more than 45.9 py, so verification is "more than a factor of 2.3 cheaper" (Sidebar: Proof Effort, PDF p.8). §3 (PDF p.3) gives seL4 as "10,000 lines of C code".
- For a system that fits the HACMS approach, the proof effort "is reduced to person weeks instead of years" (Sidebar, PDF p.8). This is the authors' assertion; no per-system figure is reported.
- A system of this size has "tens of thousands of kernel objects and capabilities" (§4, PDF p.4). The ULB was baseline-compromised by the Red Team in 2013 and attacked in flight in February 2017 (§1, PDF p.1).

## Methods and limits

Architecture-level security reasoning, seL4 theorems, CAmkES generation/proofs and selected trusted components. Hardware, side channels, policy adequacy and unverified trusted code remain relevant. By the authors' account, the link to the high-level security analysis "currently remains informal", the generated-code proofs cover only one RPC connector, and the initialiser proof holds for a model of the initialiser, not its implementation (§§5.2, 7, PDF pp.5, 7).

## 2026-10-19 proof-cost comparator addition - codex-2 - gpt-6 (Codex)

**Provenance.** Re-read the [author manuscript](https://www.trustworthy.systems/publications/full_text/Klein_AKMHF_18.pdf), Sidebar: Proof Effort (PDF p.8). DOI reverified with `bib`; existing topics retained.

### Facts

- The sidebar's EAL7 figure explicitly uses the "estimation method by Colbert and Boehm" (PDF p.8): more than 45.9 person-years for 8,700 lines of C. It calculates from [Colbert and Boehm's 2008 work](https://citeseerx.ist.psu.edu/document?doi=f7e0bf2d5fe57ae2a825509580d0a7bf03360178&repid=rep1&type=pdf), which this run could locate through search but could not download (404). This is a modeled counterfactual, not an observed EAL7 evaluation. As of 2018. ^f4
- The same sidebar reports 2 development person-years plus 18 person-years of seL4-specific proofs for 8,700 C lines, and compares 6 person-years for unverified Pistachio (PDF p.8). Its phrase "seL4-specific proofs" excludes reusable infrastructure. Original authors' retrospective comparison, 2018; scope differs from the 2014 paper's initial correctness/tooling cost. ^f5

### Views and limits

- The authors' claim of being more than 2.3 times cheaper compares their own proof effort with an estimated EAL7 route. It cannot establish savings from a controlled certification project comparison. ^v2

