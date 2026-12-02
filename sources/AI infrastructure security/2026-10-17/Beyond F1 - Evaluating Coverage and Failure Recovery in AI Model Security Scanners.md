---
type: "source"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Malicious model artifacts and scanner coverage"]
found-by: "codex-1 (Escher import)"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "Beyond F1: Evaluating Coverage and Failure Recovery in AI Model Security Scanners"
author: ["Lan, Qianlong","Pandurangan, Vinothini","Kaul, Anuj","Sanyal, Indranil"]
issued: "2026-08-27"
publisher: "arXiv"
arxiv: "2608.27424"
link: "http://arxiv.org/abs/2608.27424"
version: "v1"
license: "CC BY 4.0"
imported-from: "dot escher 2026-10-17/Beyond F1 - Evaluating Coverage and Failure Recovery in AI Model Security Scanners.md"
---

# Beyond F1: Evaluating Coverage and Failure Recovery in AI Model Security Scanners

## Provenance
Escher draft checked against original v1 HTML, especially §§4–8; bibliography verified sequentially with bib. No specimens, repository code or scanners executed.

## Who is behind it
Four eBay-affiliated authors evaluate an isolated scanning layer motivated by their production pipeline. They construct and adjudicate the benchmark themselves; no independent production validation is supplied.

## Facts
- The frozen corpus has 170 artifacts in 145 families, including 70 malicious, 65 benign and ten malformed families: "All specimens are synthetic deterministic constructions" (§4.1). Original August 2026 benchmark; renamed copies are grouped, and malformed families have no binary ground truth. ^f1
- ModelScan's 100% conditional F1 covers only 67/135 labeled families, or 67/145 of all families: "67/135 (49.6%)" (§5.2). Original fixed-version result, August 2026; ModelScan 0.8.6, ModelAudit 0.2.52 and Fickling 0.1.12 (§4.1). ^f2
- Both alternative scanners detect the 48 malicious ModelScan-incomplete families, but this does not imply correct recovery of benign cases: "all 48/48 malicious families" (§5.5). Original August 2026 benchmark. ^f3
- ModelAudit warns on 60/65 benign families. The authors define those warnings against specimen maliciousness, while acknowledging possible usefulness: "Our FP label measures disagreement with specimen-level ground truth" (§5.3). Original August 2026 adjudication. ^f4

## Views
- Lan and colleagues argue that accuracy conditional on a usable judgment and the availability of that judgment must be evaluated separately (§6). Their recommendation follows this controlled experiment; they give no population or adaptive-adversary estimate. ^v1

## Summary
The study evaluates whether scanners return an interpretable decision, whether that decision matches a frozen construction label, and whether additional scanners contribute new detections or merely repeat existing ones. It separates unsupported formats, incomplete analysis, execution errors and non-security observations rather than treating every missing decision as a false negative. ModelScan illustrates why a perfect conditional score can coexist with limited decision availability. Adding Fickling supplies redundant malicious-case recovery without adding unique detections beyond the other pair in this corpus.

The benign warnings expose a policy distinction: an artifact can be intentionally benign while containing an executable deserialization primitive that a conservative loader should reject. These results therefore support evaluation design more directly than a product ranking. They do not test a complete ingestion service, neural backdoors, unobserved exploits or customer deployment. No independent reproduction was performed here.

## Key numbers
170 artifacts; 145 families; 135 labeled families (§4.1). ModelScan decision coverage 49.6% labeled / 46.2% corpus-wide (§5.2); malicious-case recovery 48/48 (§5.5).

## Methods and limits
Synthetic offline benchmark; author-assigned labels and fixed versions. Hardware metadata was not retained (§5.8), so latency comparisons are confined to this run. Values above are corroborated in prose, avoiding flattened table alignment.
