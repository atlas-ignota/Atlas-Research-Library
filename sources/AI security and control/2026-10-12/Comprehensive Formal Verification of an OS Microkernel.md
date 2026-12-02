---
type: source
kind: paper
title: "Comprehensive formal verification of an OS microkernel"
author: ["Klein, Gerwin", "Andronick, June", "Elphinstone, Kevin", "Murray, Toby", "Sewell, Thomas", "Kolanski, Rafal", "Heiser, Gernot"]
issued: 2014-02
publisher: "ACM Transactions on Computer Systems"
link: "http://dx.doi.org/10.1145/2560537"
doi: "10.1145/2560537"
accessed: 2026-10-12
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
tier: 1
areas: ["AI security and control"]
topics: ["Formal verification effort and specification intent","HACMS demonstrations and transition to deployed systems","Formal verification of AI infrastructure"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Comprehensive Formal Verification of an OS Microkernel

**Provenance.** seL4 team's paper; read §§5.3,7.2–7.4 in this [copy](https://www.cs.cmu.edu/~15811/papers/seL4-journal.pdf), found through project publications. Published in ACM TOCS vol. 32, no. 1, article 2; on 2026-10-12 the full-text lane replaced the bibliographic fields with `bib` output.

**Who is behind it.** NICTA/UNSW project researchers; public Australian funding; self-evaluation.

## Facts

- "The abstract specification took about 4 pm to develop." Correctness proofs required 11 person-years, reusable frameworks/tools nine; executable-specification translator three person-months (Fig.19, pp.2:55–56). Original retrospective estimates, 2014. ^f1
- First refinement prompted roughly 300 abstract and 200 executable specification changes; "About 50%" concerned algorithm/design bugs (§7.3.1, p.2:59). Original counts, 2014; changes are not independent omitted user requirements. ^f2
- Confidentiality required 20.4 person-months of proof plus "18.5 pm" for deterministic specification/proof repair and 1.8 for scheduler work (§5.3.2, p.2:41). Original recorded effort, 2014. ^f3

## Views

- Klein and colleagues favor reusing abstractions for additional properties (§7.2); expected savings are project-specific. ^v1

## Summary

Initial model-writing was cheap relative to proving. New security goals required remodeling and proof repair. Change counts do not measure omitted adopter requirements.

## Key numbers

Fig.19 distinguishes rigorously counted starred entries from conservative estimates; see Facts.

## Methods and limits

Retrospective, one evolving kernel; proof-oriented design and excluded system layers limit transfer.

## Full-text availability

Redistribution "requires prior specific permission and/or a fee" (p.2:1). No full text made under the library rule.

## 2026-10-19 cost accounting addition - codex-2 - gpt-6 (Codex)

**Provenance.** Re-read §§7.2–7.4 of the same CMU-hosted published PDF, and visually checked Figure 19 on printed p.2:56. DOI rechecked with `bib`; existing topics retained. This is the project's retrospective accounting, not an EAL certification invoice.

### Facts

- Figure 19 separates 2.2 person-years of kernel development from 20.5 person-years of correctness proof, including models and 9 person-years of generic frameworks/tools. Its caption calls the unstarred entries "conservative estimates" (p.2:56); the narrative rounds proof effort to about 20 person-years (§7.2.3, p.2:55). Original project estimates, reported 2014. ^f4
- The authors report "Our total cost per SLOC is $362" for 22.7 person-years (§7.2.3, p.2:57). This includes initial development and correctness proof; Figure 19 accounts separately for security, binary verification, fastpath and capDL work. The passage does not specify currency year or labour-rate conversion assumptions. Original retrospective conversion, 2014. ^f5
- The projected repeat effort is "$127/SLOC" for an estimated 8 person-years, comprising kernel plus proof (§7.2.3, pp.2:56–57). It is a forecast using reusable infrastructure, not a second completed kernel's measured cost. Original estimate, 2014. ^f6
- The EAL6 comparator is explicitly an "industry rule-of-thumb" of $1,000/LOC (§7.2.3, p.2:57), without a named project's accounts. Footnote 3 corrects the earlier 2009 paper's $10,000/LOC typo. This paper does not establish either number as an observed evaluation fee. Original characterization/correction, 2014. ^f7
- A cross-cutting feature addition modified about 12% of existing Haskell and added another 37%; re-verification required 1.5–2 person-years, about 32% of prior verification effort (§7.4, p.2:60). Small local optimizations taking about one implementation day needed roughly 2–3 verification days (§7.2.4, p.2:57). Original retrospective effort, 2014; neither is calendar schedule overrun. ^f8

### Views and limits

- Klein and colleagues judge reuse capable of reducing initial proof cost substantially. Their comparison with traditionally engineered high-assurance software rests partly on an uncited industry heuristic, rather than matched certified projects. Their own Figure 19 is the stronger accounting evidence. ^v2

### Summary

The frequently rounded seL4 price conceals several scopes. The $362/SLOC figure covers the initial kernel and correctness effort, while later security, binary and deployment-model proofs have additional entries. The narrative's approximate 20 proof-years becomes 20.5 in the figure after specification/translator work is included, and 22.7 with development. Some later proof tasks were counted contributor by contributor; the original development and correctness totals were conservative estimates. The repeat-project price is prospective. Keep these distinctions when using this work as a budget analogue, and do not describe seL4 as having purchased an EAL7 evaluation.

