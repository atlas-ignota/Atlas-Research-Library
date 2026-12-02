---
type: "source"
kind: "paper"
title: "Beekeeper: Accelerating Honeypot Analysis With LLM-Driven Feedback"
author: ["Ilg, Niclas","Germek, Dominik","Duplys, Paul","Menth, Michael"]
issued: 2025
publisher: "IEEE Access"
link: "http://dx.doi.org/10.1109/ACCESS.2025.3613118"
doi: "10.1109/access.2025.3613118"
accessed: "2026-10-15"
license: "CC BY 4.0"
tier: 2
areas: ["Cyber and infrastructure resilience","AI infrastructure security"]
topics: ["Detecting and deceiving AI agents"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Beekeeper: Accelerating Honeypot Analysis With LLM-Driven Feedback

**Provenance.** Imported from dot escher draft; codex-2 checked two primary-source fact blocks on 2026-10-15. Original draft provenance: Lead636; published article's methods/results/discussion read via [ResearchGate](https://www.researchgate.net/publication/395754832_Beekeeper_Accelerating_Honeypot_Analysis_with_LLM-driven_Feedback). Header dates publication September 22, version September 30; wrapper January is inconsistent.

**Who is behind it.** Bosch Research; University of Tuebingen; Robert Bosch GmbH. Bosch/Tübingen researchers evaluating their framework; university open-access funding. Relevant expertise, not independent validation.. Open Access Publishing Fund of the University of Tuebingen.

## Facts

- Beekeeper was applied to three honeypots in local virtual-machine/SSH before-and-after tests: Cowrie, GPT-4o-backed beelzebub, and an Automotive Grade Linux VM. Source text: "three different honeypots" (§IV opening and §IV-A, printed 168043). source edition 2025; original documented statement; checked 2026-10-15. ^c2i-20261015-167-f1
- In the beelzebub test, plausible simulated download output did not produce an actual downloaded file for defenders; attempted execution could fail because the file was absent. Source text: "no real download" (§IV-B2, printed 168046). source edition 2025; original documented statement; checked 2026-10-15. ^c2i-20261015-167-f2

## Views

Ilg and colleagues say this should precede, not replace expert/live testing (§V-C). Persuasive development aid; insufficient evidence of operational deception effectiveness. ^c2i-20261015-167-v1

## Summary

Llama3.1-8B queries; Gemini 1.5 Pro grades logs, alongside static tests.

## Key numbers

- Beekeeper was applied to three honeypots in local virtual-machine/SSH before-and-after tests: Cowrie, GPT-4o-backed beelzebub, and an Automotive Grade Linux VM. (§IV opening and §IV-A, printed 168043).

## Methods and limits

AGL feedback misidentifies package-manager requirements and overlooks hardware-context inconsistency (§IV-B3). Changing tests and model judgments do not establish causal improvement in real attacker engagement.

Read the draft and targeted primary-source passages around two distinct fact blocks. No execution or independent replication. No duplicate or inbox-done filename match found. Unsampled draft claims and supporting references were not independently revalidated.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. ResearchGate helper returned 403 and the IEEE abstract web route returned 418. Official IEEE stampPDF/getPDF.jsp endpoint successfully returned the published PDF and was read. This resolves dependence on ResearchGate wrapper metadata.

Edition note: Header: publication 22 September 2025; current version 30 September 2025..

## Versions and access

- https://doi.org/10.1109/ACCESS.2025.3613118
- https://www.researchgate.net/publication/395754832_Beekeeper_Accelerating_Honeypot_Analysis_with_LLM-driven_Feedback
- https://ieeexplore.ieee.org/abstract/document/11175384
- https://ieeexplore.ieee.org/stampPDF/getPDF.jsp?tp=&arnumber=11175384

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

Imported from `dot escher 2026-10-15/Beekeeper - Honeypot Feedback Versus Field Detection.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

### Facts checked in this import

- "three different honeypots" (§IV, p.168043): Cowrie, GPT-4o-backed beelzebub, Automotive Grade Linux VM; local before/after tests, not field deployments. As of 2025; original source statement. ^c2imp20261015-16-f1

- Beelzebub has "no real download" (§IV-B2, p.168046): plausible shell output need not yield collected malware. As of 2025; original source statement. ^c2imp20261015-16-f2

### Source check

Primary passage checks completed for the two Facts below. 

### Versions and access

- https://doi.org/10.1109/ACCESS.2025.3613118
- https://ieeexplore.ieee.org/stampPDF/getPDF.jsp?tp=&arnumber=11175384
