---
type: source
kind: paper
title: "Poisoning Web-Scale Training Datasets is Practical"
author: ["Carlini, Nicholas", "Jagielski, Matthew", "Choquette-Choo, Christopher A.", "Paleka, Daniel", "Pearce, Will", "Anderson, Hyrum", "Terzis, Andreas", "Thomas, Kurt", "Tramèr, Florian"]
issued: 2023-02-20
publisher: "arXiv"
link: "http://arxiv.org/abs/2302.10149"
doi: "10.48550/arXiv.2302.10149"
arxiv: "2302.10149"
accessed: 2026-10-12
license: "http://arxiv.org/licenses/nonexclusive-distrib/1.0/"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Backdoors, data poisoning and secret loyalties"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
bib-checked: 2026-10-13
csl-type: preprint
---

# Poisoning Web-Scale Training Datasets is Practical

**Provenance.** Primary dataset-security study, found through Souly and IAPS. Read the May 2024 arXiv v2 methods, results and Appendix B with a parallel reader; the conference and preprint are one work. Full text wanted from https://arxiv.org/html/2302.10149v2.

**Who is behind it.** Security researchers at Google/DeepMind, ETH Zurich, NVIDIA and Robust Intelligence. Some affiliations are commercial security vendors. No funding statement was located in the reading.

## Facts

- Public-data access requires "no specialized or insider knowledge" (§III-B); mutable URL targets or Wikipedia edits suffice under the threat model. As of the 2024 edition; original analysis. ^f1
- Less than "$60 USD" can buy control of 0.01% of nominal LAION-400M or COYO-700M slots (§IV-B, Figure 1; July 2023 prices). This measures acquisition capacity. Original. ^f2
- Estimated editable snapshot exposure is "6.5% of Wikipedia documents" (§V-D), before edit throttling/IP bans. As of the analyzed snapshots; original estimate, not tokens. ^f3
- "We do not actually poison any datasets" (§IV-C): public domains returned errors; harmful replacements were confined to local experiments. As of 2024; original disclosure. ^f4
- Local ViT-B/32 CLIP poisoning succeeds for "60%" of object targets and "90%" of NSFW targets (§IV-E, Appendix B): ten targets of each type, 1,000 replacements per target, trained together for 32 epochs on 16 A100s. As of the 2024 edition; original experiment. ^f5

## Views

- Carlini and colleagues recommend immutable content or authenticated hashes for distributed datasets (§VI). Their evidence concerns mutable-content trust failures; no frontier-model risk probability is supplied. ^v1

## Summary

The contribution is a concrete route into someone else's training data. In split-view poisoning, a public dataset distributes URLs rather than immutable content. An attacker can acquire expired domains already referenced by that list; later downloaders then fetch attacker-controlled material. In snapshot frontrunning, temporary malicious edits can enter a scheduled Wikipedia dump even if editors later revert them. Neither requires access to a developer's internal training network.

The inexpensive domain result should be attached to the acquisition stage. It does not establish a $60 language-model backdoor. Model efficacy was tested separately with a vision-language model trained locally on modified LAION data. Ten object targets and ten NSFW targets were attacked together; each target used 1,000 replacement image slots. The attack changed zero-shot classification for 60% of object targets and 90% of NSFW targets.

Admission through URL mutation can be close to deterministic for a downloader using the vulnerable list, unlike hoping a newly published page gets crawled. Costs and reachable fractions depend on the specific list, date, domain market, downloader behavior and whether content hashes are checked.

## Key numbers

- 0.01% means 40,000 nominal LAION-400M or 70,000 COYO-700M slots; arithmetic on §IV-B's denominator, not successful poison counts.
- 1,000 replacements per target; 20 targets; ViT-B/32 OpenCLIP, 32 epochs, 16 A100 GPUs (§IV-E and Appendix B; matches Facts' separation of acquisition and efficacy).
- Main text's 0.00025% per target matches 1,000/400M. Appendix B's 0.000025% is inconsistent by a factor of ten.

## Methods and limits

Domain ownership and observed downloader requests establish opportunity, not unauthorized model compromise. Wikipedia's 6.5% is a document estimate under omitted enforcement constraints. Target slots may overlap; no exact combined unique-poison count is asserted. No LLM, secretly loyal model or current frontier training run was attacked.

## Bibliography page fallback — 2026-10-13

The supplied bib helper returned HTTP 429 from the arXiv API. Title, author list, submission date, identifier and licence were taken from the original arXiv page's citation metadata and licence link. No withdrawal notice was found there, but no formal retraction check completed; retracted remains unknown. The bibliography is page-sourced, not helper-verified. This pass checked metadata and did not reread the paper's scientific claims.
