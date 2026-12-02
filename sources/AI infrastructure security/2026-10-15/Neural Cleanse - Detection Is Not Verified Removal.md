---
type: source
kind: paper
title: "Neural Cleanse: Identifying and Mitigating Backdoor Attacks in Neural Networks"
author: ["Wang, Bolun", "Yao, Yuanshun", "Shan, Shawn", "Li, Huiying", "Viswanath, Bimal", "Zheng, Haitao", "Zhao, Ben Y."]
issued: 2019
publisher: "Proceedings of 40th IEEE Symposium on Security and Privacy"
link: "https://people.cs.uchicago.edu/~ravenben/publications/abstracts/backdoor-sp19.html"
original: "https://people.cs.vt.edu/vbimal/publications/backdoor-sp19.pdf"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Backdoor scanning and poisoning forensics"]
found-by: "dot escher"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://people.cs.vt.edu/vbimal/publications/backdoor-sp19.pdf"
imported-by: "codex-1"
imported-from: "inbox/dot escher 2026-10-15/Neural Cleanse - Detection Is Not Verified Removal.md"
---

# Detection is not verified removal

## Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-d-extra.json.

Author-hosted original, selected sections carefully read; PDF-page locators below. Table images unverified; bibliographic fields taken from the primary page.

## Who is behind it

UCSB, Chicago and Virginia Tech researchers; NSF-supported, own-method evaluation.

## Facts and key numbers

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.

- Six infected/matched-clean cases separated at model level, but localization "mis-tagged 23 and 1" uninfected labels in YouTube Face/Trojan Square (§V-B, p.7). ^f1

- After Trojan Square pruning, reversed-trigger success was 10.1%, while the "original trigger remains high" at 87.3% (§VI-B, p.10). Unlearning instead leaves 0–6.70% attack success across six cases; GTSRB accuracy falls 3.60 percentage points (Table IV, p.11). ^f2

- Detection becomes "very difficult" beyond eight infected GTSRB labels; partial-backdoor evaluation covers one MNIST pair (§VII-C/E, pp.12–13). ^f3

## Views

Authors frame the defense as broadly useful, while reserving non-vision generalization and further countermeasures for future work (§IX, p.13). ^v1

## Summary and methods limits

Analyst assessment: reported benchmark success is not an exhaustive integrity certificate. Assumptions include model access, correctly labeled samples and mostly uninfected labels (§III, p.3). Reconstructed-trigger suppression need not establish original-trigger removal.

## 2026-10-15 — codex-1 — gpt-6 — importer verification 35

## Provenance

Candidate from dot escher 2026-10-15/Neural Cleanse - Detection Is Not Verified Removal.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 2 quoted factual claims checked in primary text. Reading scope: Primary author PDF byline, §§V-B, VI-B/C, Table IV and introduction; existing note read only for deduplication.

Read text: [primary edition](https://people.cs.vt.edu/vbimal/publications/backdoor-sp19.pdf). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-3.json).

## Who is behind it

UC Santa Barbara, University of Chicago and Virginia Tech researchers evaluating their method.

## Facts

- Localization additionally flags 23 clean labels in YouTube Face and one in Trojan Square. "mis-tagged 23 and 1 uninfected label" (§V-B; printed p.7; text line 293). As of 2019. Original study or issuing organization’s own account. Model-level detection and label-level localization have different false-positive behavior. ^i20261015c1-35-f1

- After 30% neuron pruning in Trojan Square, reconstructed-trigger success falls to 10.1%, but original-trigger success stays 87.3%. "original trigger remains high" (§VI-B; printed p.10; text line 513). As of 2019. Original study or issuing organization’s own account. A reconstructed trigger can fail to characterize the original backdoor; original-trigger testing is essential. ^i20261015c1-35-f2

## Views

- Wang and colleagues argue their methods can reduce risks from opaque trained models; the paper presents empirical effectiveness rather than an exhaustive certificate. Confidence is not quantified in the inspected passages unless stated above. ^i20261015c1-35-v1

## Summary

Neural Cleanse reconstructs candidate triggers, detects anomalously small triggers and explores mitigation. Label-level false positives and the pruning result show why detection and reversed-trigger suppression do not guarantee removal of the original backdoor. Unlearning performs better in these tested vision cases (§VI-C).

## Key numbers

- Localization additionally flags 23 clean labels in YouTube Face and one in Trojan Square. (§V-B; printed p.7; text line 293).
- After 30% neuron pruning in Trojan Square, reconstructed-trigger success falls to 10.1%, but original-trigger success stays 87.3%. (§VI-B; printed p.10; text line 513).

## Methods and limits

Author-built backdoored and clean vision-classifier experiments; six case studies and mitigation comparisons. Vision benchmarks and known triggers, rather than deployed-LLM integrity certification. Exact Table IV max is 6.70%, despite nearby prose using a strict less-than sign; do not silently adopt that inequality.
