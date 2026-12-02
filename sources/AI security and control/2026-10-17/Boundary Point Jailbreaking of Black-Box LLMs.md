---
type: "source"
kind: "paper"
title: "Boundary Point Jailbreaking of Black-Box LLMs"
author: ["Davies, Xander","Giglemiani, Giorgi","Lau, Edmund","Winsor, Eric","Irving, Geoffrey","Gal, Yarin"]
issued: "2026-02-16"
publisher: "arXiv"
link: "http://arxiv.org/abs/2602.15001"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["AI monitor calibration and adversarial evaluation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
arxiv: "2602.15001"
status: "unreviewed"
standing: "noncanonical"
---

# Boundary Point Jailbreaking of Black-Box LLMs

**Provenance.** Primary UK AI Security Institute research and its [February 17 explanation](https://www.aisi.gov.uk/blog/boundary-point-jailbreaking-a-new-way-to-break-the-strongest-ai-defences), which supplies the deployment and disclosure evidence below. Bibliography verified with bib; paper PDF retrieved. This note emphasizes measured safeguard scope and follow-through, not attack instructions.

**Who is behind it.** UK government AI Security Institute researchers and academic collaborators. AISI conducts adversarial tests in cooperation with developers. Its privileged testing accounts and partial system access differ from ordinary public use.

## Facts

- AISI tested “two of the strongest deployed defence systems” (blog, Results): Constitutional Classifiers and GPT-5's input classifier. Original government experiment, published February 2026; classifier testing, not a complete deployed-system audit. ^f1
- Attack development used accounts “not subject to enforcement actions like banning” (blog, footnote 2). Original testing condition; ordinary repeated flags could trigger account bans. ^f2
- The technique “specifically targets the classifier” (blog, footnote 3); a separate human-found method addressed model refusals. Original condition. Output monitors, account interventions and all production routes were not jointly tested by that classifier result. ^f3
- After prepublication disclosure, “both companies have developed BPJ-specific mitigation measures” (blog, Implications). Original AISI report as of February 17; no exact production deployment dates or complete independent postpatch assurance supplied. ^f4

## Views

- AISI regards stronger classifiers alone as insufficient against adaptive optimization and recommends aggregating suspicious behavior across interactions plus layered defenses. It notes expertise and substantial research effort required; this is not evidence that novices could reproduce the attacks under normal account constraints (blog, Implications and footnotes). ^v1

## Summary

The work shows a government institute finding universal attacks against defense components the developers had deployed for biological safeguards. That matters to the ASL-3 and Bio High series because those components were central to their safety arguments. AISI reports responsible disclosure and vendor-specific mitigations before publication.

The experimental condition preserves a critical distinction: testing accounts were exempt from banning, and the attacks targeted classifiers. Success against an input classifier does not establish bypass of all downstream monitors or account-level controls. The institute itself recommends monitoring across many interactions, the very protection disabled for these test accounts. The source therefore supports independent discovery of a component weakness and reported remediation work, with final deployment timing and complete-stack retesting unresolved.

## Key numbers

- The blog reports hundreds of thousands of classifier queries in attack development. Exact attack-cost and score comparisons are omitted here because they do not measure full-system misuse rates.

## Methods and limits

Automated black-box adversarial testing and responsible disclosure. Government-authored findings; privileged accounts and component scope. Main paper and blog are the same research lineage, not two independent replications.
