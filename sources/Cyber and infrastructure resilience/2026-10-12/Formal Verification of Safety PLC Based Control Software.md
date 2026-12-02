---
type: "source"
kind: "paper"
title: "Formal Verification of Safety PLC Based Control Software"
author: ["Darvas, Dániel","Majzik, István","Blanco Viñuela, Enrique"]
issued: 2016
publisher: "Lecture Notes in Computer Science"
link: "http://dx.doi.org/10.1007/978-3-319-33693-0_32"
doi: "10.1007/978-3-319-33693-0_32"
license: "http://www.springer.com/tdm"
tier: 1
bib: verified
accessed: "2026-10-12"
areas: ["Cyber and infrastructure resilience"]
topics: ["Formal verification of industrial and embedded control software","Formal verification effort and specification intent"]
found-by: "codex-1"
written-by: "gpt-6 (Codex); full-text pass by claude-opus-5-5"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Formal Verification of Safety PLC Based Control Software

**Provenance.** Read [authors' manuscript](https://www.darvasd.hu/publications/iFM2016_DarvasEtAl_authorspdf.pdf), particularly §§1,3–4; publication DOI appears on its first page. CERN's SM18 magnet-test controller case, found through the ITER paper. `bib` was run on 2026-10-12: it verified title, authors, year and DOI, replaced the publisher with the series name "Lecture Notes in Computer Science" (the chapter appears in Integrated Formal Methods, iFM 2016, LNCS 9681), changed the link to its dx.doi.org form and added Springer's text-mining licence URL; the published chapter is not open access. On 2026-10-12 the full-text pass checked f1–f3 and v1 against the authors' manuscript PDF (15 pages); f1–f3 quotes, numbers and locations match; v1 overstated the comparison ("each found issues the other missed") and was corrected, because the methods were run in sequence (pattern checks first found 12 of 14 issues, equivalence then found the remaining 2), so the paper does not show that equivalence checking missed anything; Key numbers and Methods and limits were extended. The full text reproduces the authors' manuscript, not the Springer typeset chapter. Full text: Formal Verification of Safety PLC Based Control Software - Full text.

**Who is behind it.** CERN and Budapest University of Technology and Economics verification researchers reporting their own tool and safety-system project.

## Facts

- Verification found “14 issues” before on-site testing: four requirement misunderstandings, three functionality, five safety and two mixed issues (§4, pp.11–12). Original 2016 counts. ^f1
- The reported controller was “in production for 7 months” (§4, p.12), with no major observed safety-logic problem attributed to mistakes. Original 2016 operating experience; short, uncontrolled observation. ^f2
- The model came from about 9,500 IL instructions; pattern checks used 24 requirements and “43 minutes” total; equivalence took 538 seconds (Fig.6 and §4, pp.10–11). Original 2016 measurements, including transformation/reduction work; human specification effort excluded. ^f3

## Views

- Darvas and colleagues favor combining selected property checks with behavioral-equivalence checking. The pattern-based checks, run first, found 12 of the 14 issues; the equivalence check found the remaining 2, which the authors take to show the two methods "can complement each other" (§4, p.12). Their comparison is one industrial case with the methods run in sequence, not a head-to-head test or a general performance guarantee. ^v1

## Summary

This case connects formal checking to production use of a safety PLC. The team checked the critical safety logic of CERN's SM18 magnet-test facility with requirement patterns and equivalence to a formal specification. They also integrated repeated verification into the development workflow.

Library reading: the operational claim is particularly useful because many papers stop at a model or a prototype. Still, an observed period of operation is evidence of practical integration, not a quantified failure rate. The accepted artifact should identify which critical logic was checked and how the running PLC program corresponds to it.

The two checking styles address different questions. Selected safety properties can expose unacceptable behavior without specifying every correct response. Equivalence can cover a detailed specification more broadly, while leaving open whether that specification captures every relevant hazard. A pilot should therefore report both the property inventory and the domain review that established its adequacy.

The compute times are encouraging for frequent checks after edits. They do not measure the cost of clarifying requirements, building semantic translations or reviewing counterexamples. Those activities belong in a deployment budget.

For an adversarial plant, the surrounding argument must additionally establish who can modify the checked code, what inputs it trusts, how execution deadlines are met and what happens on hardware faults. The paper supplies a strong functional-safety precedent but no evaluated hostile-operator or network-attacker guarantee.

## Key numbers

- About 9,500 IL instructions; 24 property checks; 14 issues; 538 seconds for equivalence (pp.10–12, Fig.6).
- About 120,000 STr statements after translation; potential state space about 10^978 states before reduction (§4, p.10).
- Typical 150–170 s per requirement check; peak memory 2,926 MB (PLCverif) and 570 MB (nuXmv) (§4, pp.10–11).
- 12 of 14 issues found by pattern checks, 2 by equivalence; of the 10 functionality or safety issues, 4 could have been found by the usual testing and 6 practically could not (§4, p.12).

## Methods and limits

LD/IL translated to register-explicit ST models, property-preserving reductions, nuXmv and PLCspecif equivalence. The target excludes noncritical controller tasks; translation correctness is not fully proved (§1). IL instruction semantics were identified by testing real PLCs rather than taken from a formal vendor semantics (§3.1). Requirements were extracted by formal-methods experts, not the PLC developers (§4).
