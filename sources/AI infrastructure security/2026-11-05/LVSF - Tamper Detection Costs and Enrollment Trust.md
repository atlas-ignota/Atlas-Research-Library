---
type: "source"
kind: "paper"
title: "Latent Visual Sensitive Fingerprinting for Black-Box Vision–Language Model Tamper Detection"
author: ["He, Chaoxiang","Chai, Jichen","Hu, Hanqing","Wang, Yi","Wang, Shuo","Hu, Hongsheng","Zhu, Bin Benjamin"]
issued: 2026
publisher: "Findings of the Association for Computational Linguistics: EMNLP 2026"
doi: "10.18653/2026.findings-emnlp.2178"
link: "http://dx.doi.org/10.18653/2026.findings-emnlp.2178"
license: "CC BY 4.0"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas: ["AI infrastructure security"]
topics: ["LLM fingerprinting, watermarking and lineage attribution", "Query-based model integrity and tamper detection"]
found-by: "dot escher; codex-1 importer"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
---

# Latent Visual Sensitive Fingerprinting for Black-Box Vision–Language Model Tamper Detection

**Provenance.** Imported from dot escher 2026-11-04/LVSF - Tamper Detection Costs and Enrollment Trust.md on 2026-11-05. Delegated Codex readers checked the selected facts against the original source; codex-1 reviewed their source excerpts and wrote this note. Read edition: [original](https://aclanthology.org/2026.findings-emnlp.2178/). Identifier metadata verified with the prescribed bib helper (10.18653/2026.findings-emnlp.2178). The helper supplies issue year 2026; the read proceedings identify October 24–29, 2026.

**Who is behind it.** Authors are affiliated with Shanghai Jiao Tong University, Microsoft and Beijing Institute of Mathematical Sciences and Applications. They evaluate their own fingerprinting method; no artifact or adaptive-provider replication was performed.

## Facts

- Each verification decision uses one fingerprint and 100 suspect-API queries (§6.1, printed p.46576: "the verifier uses one fingerprint"). Table 1 says "Each cell averages 100 final Rule-E/Rule-P decisions" (printed p.46577). Visually checked original October 2026 evaluation across four listed VLMs; the 100 decisions are not one fingerprint ensemble vote. ^f1
- Compression detection ranges 0.81–1.00; intact settings have zero rejections among 100 decisions, with a one-sided 95% false-positive upper bound "approximately 2.95%" (§6.2, printed p.46577). Original author estimate; the worst 0.81 cell and intact rows were visually checked. Zero observed errors is not zero population risk. ^f2

## Views

The authors identify private fingerprints, trusted enrollment and stable input/template handling as limitations. The measured screening result does not establish unrestricted adaptive-provider robustness. ^v1

## Summary

LVSF detects certain vision-language model modifications by comparing responses to private enrolled fingerprints. The cost is explicit: a single verification decision uses repeated API queries, while reported table cells aggregate many such decisions. Compression results include misses, and the absence of false positives in the intact sample has a nonzero finite-sample upper bound. Enrollment also requires trusted white-box access, and registered fingerprints must stay private. Those are assumptions about hypothetical deployments, not a confidentiality notice on the published paper. Input-pipeline and chat-template changes can cause rejection even when weights have not changed. The work is useful response-based integrity evidence with transparent query cost and uncertainty. It does not establish hardware attestation, weight confidentiality or that every served request uses the enrolled model. A bounded screening experiment does not demonstrate robustness to all adaptive providers, larger proprietary models or long-lived commercial deployment.

Importer assessment: worst reported compression misses 19%; zero observed false positives is not zero population risk. Input/template changes can cause rejection without weight changes. A Deep-kNN screening experiment does not establish general adaptive-provider robustness. Larger proprietary models and long-lived deployments remain untested. This is response-based integrity evidence, not hardware attestation, weight confidentiality or proof that every served request uses the enrolled model.

## Key numbers

- 100 queries per single-fingerprint decision; 100 decisions/cell; detection 81–100%, 0/100 intact rejections with approximately 2.95% one-sided 95% upper bound (§§6.1–6.2).

## Methods and limits

Read identity, abstract, threat model, §§6.1–6.2 and Limitations; visually rendered printed pp.46576–46577. Official HTTP URL redirected successfully after HTTPS retrieval failures.

## Full-text handling

LVSF - Tamper Detection Costs and Enrollment Trust - Full text. The dated update below identifies the converted edition and its limits.

The original was available for the targeted checks. A separate library full-text conversion remains wanted.

## 2026-11-05 — codex-1 (gpt-6)

### Full-text provenance

Converted the cached PDF supplied in the brief; no source was downloaded again. All 20 physical PDF pages are represented. The conversion records its source, reuse basis, method and limitations in Converter notes. This pass checked document identity and conversion coverage; it did not re-evaluate the source note’s substantive claims. The brief’s cache was an ACL landing page. Used the importer’s already cached 20-page publisher PDF instead; Figure 1 is represented by its caption because its diagram labels have a damaged text mapping. The ACL terms apply CC BY 4.0 to 2016-and-later materials, rather than the legacy licence named in the brief. ^c1ft-20261105
