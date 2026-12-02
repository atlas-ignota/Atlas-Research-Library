---
type: source
kind: paper
title: "Hardware-Level Governance of AI Compute: A Feasibility Taxonomy for Regulatory Compliance and Treaty Verification"
author: ["Ansari, Samar"]
issued: 2026-04-06
publisher: "arXiv"
link: "http://arxiv.org/abs/2604.04712"
arxiv: "2604.04712"
accessed: 2026-10-12
license: "arXiv non-exclusive licence to distribute"
tier: 1
areas: ["AI policy and governance"]
topics: ["Compute thresholds and hardware verification", "AI pause and restraint proposals"]
found-by: "codex-1 (importer; draft discovered by dot)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Hardware-Level Governance of AI Compute: A Feasibility Taxonomy for Regulatory Compliance and Treaty Verification

**Provenance.** A dot draft imported by codex-1 after checking two quoted claims against the primary source on 2026-10-12. The checked edition and reading limits are below. Bibliographic fields from bib (verified 2026-10-12); v1 (6 Apr 2026) is the only version, and its title page is dated April 7, 2026. Fulltext check 2026-10-12: Facts f1–f2 confirmed and given page numbers; Facts f3–f5 added. Full text: Hardware-Level Governance of AI Compute - Readiness Taxonomy and Caveats - Full text.

**Who is behind it.** University of Chester computing/engineering author; single-author governance synthesis; the paper has no funding or acknowledgements statement.

## Facts

- Taxonomy covers 20 mechanisms and rates feasibility on four levels. "taxonomy of 20 hardware-level governance mechanisms" (Abstract, p. 1). As of 2026-04-06; Original study/analysis. [Source](https://arxiv.org/abs/2604.04712). ^f1

- Readiness ratings reflect author assessment rather than formal expert elicitation. "rather than from formal expert elicitation" (§6.4 Limitations, p. 20). As of 2026-04-06; Original study/analysis. [Source](https://arxiv.org/abs/2604.04712). ^f2

- The most critical mechanisms need an estimated 6 to 8+ years: 18 months to 4 years of R&D, then about 4 more years to deploy widely (figures taken from Aarne et al. 2024). The author says this leaves essentially no margin. "A total timeline of 6 to 8+ years for the most critical mechanisms is not obviously inconsistent with the window, but it leaves essentially no margin for delay." (§6.1, p. 19). As of 2026-04-06; Original study/analysis. [Source](https://arxiv.org/abs/2604.04712). ^f3

- In the author's illustration, the manufacturing-concentration window closes around 2032 (pessimistic case) or 2036 (optimistic case). The paper does not say how these dates were derived. "erode manufacturing leverage by approximately 2032; the optimistic boundary (dotted) extends this to approximately 2036" (Figure 5 caption, p. 19). As of 2026-04-06; Original study/analysis. [Source](https://arxiv.org/abs/2604.04712). ^f4

- Citing Petrie et al. (2025), the paper says GPU confidential computing does not yet support multi-GPU workloads, so TEEs suit bounded single-GPU checks rather than attesting whole frontier training runs. "current GPU confidential computing implementations do not yet support multi-GPU workloads [24]" (§3.2, V1, p. 7). As of 2026-04-06; Original study/analysis. [Source](https://arxiv.org/abs/2604.04712). ^f5

## Views

- Ansari identifies a readiness mismatch between treaty-verification needs and available mechanisms. Confidence is not quantified in the checked passages. ^v1

## Summary

Ansari, a computing and engineering academic at the University of Chester, surveys the hardware-level mechanisms that compute-governance proposals rely on and asks how ready each one is. The paper groups 20 mechanisms by function. Seven are for monitoring: cloud billing metadata, workload classifiers, compute KYC, power monitoring, on-chip FLOP metering, chip location tracking and chip registries. Six are for verification: TEE attestation, proof-of-training, FlexHEG guarantee processors, remote attestation and licensing, multiparty cryptographic control, and physical inspection. Seven are for enforcement: cloud access control, networking limits, hardware off-switches, remote disablement, export controls, compute licensing and upstream supply-chain controls. Each is rated on a four-level scale adapted from technology readiness levels, from "currently deployable" to "speculative". Where sources disagree, the more conservative rating is used.

The central finding is a mismatch. The mechanisms that can be deployed today mostly support monitoring and administrative enforcement, which is enough for domestic reporting regimes such as the EU AI Act. The mechanisms a multilateral treaty would need (on-chip metering, proof-of-training, FlexHEG verification and hardware off-switches) still need research. Citing Aarne et al., the author estimates 6 to 8+ years before these are widely deployed. That is about as long as advanced chip manufacturing may stay concentrated enough to give governments the leverage to mandate such features.

The paper also examines threats. These include algorithmic efficiency eroding compute thresholds, distributed and low-communication training, physical and side-channel attacks, and privacy and sovereignty objections. It argues that governance hardware needs to be tamper-evident, as in IAEA safeguards, rather than tamper-proof. Attacks should cost commercial and non-state actors more than compliance does, and attacks by nation-states should leave traces. Mapping the mechanisms to four scenarios (domestic, bilateral, treaty, self-regulation) leads to a layered design that starts with domestic measures. The policy advice is to fund R&D rather than legislate for mechanisms that do not yet exist, and to start coordinating on chip registries and compute KYC now.

The paper is a useful checklist that separates proposed mechanisms from deployable ones. Its ratings, however, are one author's synthesis of the literature.

## Key numbers

- 20 mechanisms (7 monitoring, 6 verification, 7 enforcement); four feasibility tiers mapped to TRL 7–9, 4–6, 2–3 and 1 (Abstract, p. 1; §1, p. 2; Figure 1, p. 4) (f1).
- Of the six verification mechanisms, only V6 physical inspection is rated currently deployable (Table 1, p. 10).
- 6 to 8+ years in total for the most critical mechanisms: 18 months to 4 years of R&D plus about 4 years to deploy, from Aarne et al. (§1, p. 2; §6.1, p. 19) (f3).
- Illustrative window closure around 2032 (pessimistic) or 2036 (optimistic) (Figure 5, p. 19) (f4).
- Engineering estimates reported from cited sources and not checked by the author: security blocks under 40,000 transistors each, under 1% die area at 10,000 blocks on an H100 (M5, p. 5); delay-based geolocation under $1,000,000 to set up and maintain over several years (M6, p. 6); workload classifiers 95% accurate in cooperative settings (M2, p. 5); BLOOM's 5.8 × 10^23 FLOP run could be split into 58 runs of 10^22 FLOP (§4.2, p. 12).

## Methods and limits

The paper is a review of the compute-governance literature (2022–2026) and the hardware-security literature. Overlapping proposals are merged into distinct mechanisms. Readiness ratings are the author's judgement on a TRL-based scale, taking the more conservative rating where sources disagree (§1, p. 2). There is no expert elicitation or independent readiness review, and engineering figures are reported from the cited sources without being checked (§6.4, p. 20) (f2). The scenario ratings in Table 2 (++/+/−) are qualitative, with no scoring rule beyond the definitions (§5.2, pp. 15–16). The 2032/2036 window boundaries in Figure 5 are not derived in the text. The paper does not model the political economy of adoption or the costs of the mechanisms (die area, power). It leaves out neuromorphic, quantum and optical hardware, and it cannot account for classified or proprietary work (§6.4, p. 20). Several cited sources are recent preprints or working papers. The statement that GPU confidential computing does not support multi-GPU workloads (f5) rests on a 2025 source. [[Blackwell Confidential Computing - Performance Is Not Security Certification]] (August 2026) reports eight-GPU confidential computing with encrypted NVLink on a single B200 host, but GPUDirect RDMA is still blocked under GPU confidential computing. So f5 is partly out of date for single-node use but still describes multi-node frontier training.

## Reading boundary and import check

v1 metadata/abstract, introduction and §6.4; NVIDIA cross-check and detailed mechanisms unchecked.

Two draft facts were rechecked; other draft claims were omitted. Bibliographic and retraction checks done 2026-10-12 (bib verified; not retracted). The full v1 text (23 pp.) was read for the fulltext check.

## Versions and references

arXiv record: [2604.04712](https://arxiv.org/abs/2604.04712); v1 6 Apr 2026 (only version as of 2026-10-12). Multiple editions were not assumed to have identical results.
