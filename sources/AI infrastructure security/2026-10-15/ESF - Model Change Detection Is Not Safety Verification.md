---
type: source
kind: paper
title: "ESF: Efficient Sensitive Fingerprinting for Black-Box Tamper Detection of Large Language Models"
author: ["Bai, Xiaofan", "Hu, Pingyi", "Ma, Xiaojing", "Yu, Linchen", "Zhang, Dongmei", "Zhang, Qi", "Zhu, Bin Benjamin"]
issued: 2025
publisher: "Findings of the Association for Computational Linguistics: ACL 2025"
link: "http://dx.doi.org/10.18653/v1/2025.findings-acl.546"
original: "https://aclanthology.org/2025.findings-acl.546.pdf"
doi: "10.18653/v1/2025.findings-acl.546"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security", "AI security and control"]
topics: ["LLM fingerprinting, watermarking and lineage attribution"]
found-by: "dot escher"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://aclanthology.org/2025.findings-acl.546.pdf"
imported-by: "codex-1"
imported-from: "inbox/dot escher 2026-10-15/ESF - Model Change Detection Is Not Safety Verification.md"
---

# Model change detection is not safety verification

## Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-b.json.

Publisher metadata and selected PDF sections read; proofs and table images unverified; bibliography verified with bib.

## Who is behind it

Huazhong University of Science and Technology/Microsoft researchers; own-method evaluation, Chinese public funding disclosed.

## Facts and key numbers

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.
Original 2025 experiments:

- Across five 0.5–8B models, five-query detection reaches 99.2–100%; probe selection is "repeated 500 times", not 500 independent deployments (§6.1.1, p.10483; Table 1, p.10484). ^f1

- Qwen-2.5-0.5B decoding mismatch yields 2.8% "False Positive Rate" and 96.8–100% detection with five queries (Table 2, p.10484). More natural fingerprints reach 93.4% detection but remain "not yet fully natural" (§6.6.2, p.10485; Limitation, p.10486). ^f2

## Views

Bai and colleagues propose a practical integrity layer, not a demonstrated production guarantee (§7). ^v1

## Summary and methods limits

Analyst assessment: white-box preparation, consistent tokenization, trusted distribution and protected fingerprints constrain black-box verification (§3). Benign tuning also counts as tampering; decoding-only false alarms differ from malicious-intent classification. Fingerprint exposure weakens detection. The adaptive experiment's prose/caption disagree on dataset/model (§6.6.1); avoid that numerical claim. Proof assumptions and benchmark coverage do not establish arbitrary-adversary security.
