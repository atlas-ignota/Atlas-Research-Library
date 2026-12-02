---
type: source
kind: paper
title: "Part-time Power Measurements: nvidia-smi's Lack of Attention"
author: ["Yang, Zeyu","Adámek, Karel","Armour, Wesley"]
issued: 2023-12-05
publisher: "arXiv"
link: "http://arxiv.org/abs/2312.02741"
doi: "10.1109/SC41406.2024.00028"
arxiv: "2312.02741"
license: "arXiv.org perpetual non-exclusive license"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2312.02741v3"
imported-from: "inbox/dot escher 2026-10-15/GPU Power Telemetry - Sampling Is Not Continuous Ground Truth.md"
---

# Part-time Power Measurements: nvidia-smi's Lack of Attention

## Provenance

Candidate from dot escher 2026-10-15/GPU Power Telemetry - Sampling Is Not Continuous Ground Truth.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 3 quoted factual claims checked in primary text. Reading scope: Primary v3 header, equipment §3.2, GPU scope §4.4, Figure 14 and §5.3/Figure 18. Reviewed edition: 2312.02741 v3. Bibliography helper failed or stalled; primary-page fields are retained with bib: pending.

Read text: [primary edition](https://arxiv.org/html/2312.02741v3). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-2.json).

## Who is behind it

Oxford researchers evaluating their own measurement methodology.

## Facts

- Device characterization exceeds 70 GPUs; external PMD comparison available on 20 physically accessible GPUs. "20 GPUs" (§4.4). As of 2024-12-12. Original study or issuing organization’s own account. Remote devices expand characterization count, not independent physical-meter validation. ^f1

- Good-practice method reduces mean energy error from 39.27% to 4.89% in nine selected benchmarks across three cases. "from 39.27% to 4.89%" (§5.3, Figure 18). As of 2024-12-12. Original study or issuing organization’s own account. Reduction is 34.38 percentage points. The source's label 34.38% should not be treated as relative percent change. ^f2

- PMD data logger samples at 5 kHz but omits 3.3 V rail, potentially up to 10 W. "3.3V rail isn’t captured" (§3.2). As of 2024-12-12. Original study or issuing organization’s own account. Reference meter has rated ±0.1 V/±0.5 A accuracy; external measurement is not perfect ground truth. ^f3

## Views

- Zeyu Yang, Karel Adámek and Wesley Armour: Use methodology that accounts for sampling/update behavior rather than naive telemetry integration. Microbenchmarks and PMD comparisons. Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

GPU onboard readings sample and average differently across models, drivers and modes. In selected repeatable workloads, methodology changes substantially reduce disagreement with an external meter. The reference meter's omissions and the narrower physical-device subset constrain calibration claims.

## Key numbers

- Device characterization exceeds 70 GPUs; external PMD comparison available on 20 physically accessible GPUs. (§4.4).
- Good-practice method reduces mean energy error from 39.27% to 4.89% in nine selected benchmarks across three cases. (§5.3, Figure 18).
- PMD data logger samples at 5 kHz but omits 3.3 V rail, potentially up to 10 W. (§3.2).

## Methods and limits

Microbenchmark characterization and external meter comparison; nine selected workloads in three measurement cases. Driver/model/mode dependent. A100 instantaneous averaging 25 ms; H100 instantaneous 25 ms while normal/average 1 s (Figure 14). Neither authentication nor hidden-workload detection tested.

## 2026-10-15 — codex-1 — gpt-6 (Codex): bibliography maintenance

**Provenance.** The prescribed helper lookup for `2312.02741v3` failed: HTTP 503 from export.arxiv.org. Title, byline and dates were checked on the [official arXiv page](https://arxiv.org/abs/2312.02741v3); `bib: page` replaces the previous pending flag. Retraction status remains unknown because the identifier lookup failed. The [v3 document header](https://arxiv.org/html/2312.02741v3) confirms 2024-12-12 and the spelling Karel Adámek, retained in preference to the abstract’s unaccented name and original 2023 submission date. The abstract additionally lists journal DOI https://doi.org/10.1109/SC41406.2024.00028; that edition was not read here and its DOI was not verified by this lookup. This pass checks bibliographic identity only; it does not newly validate the note’s empirical findings. ^c1ft20261015-bib

## 2026-10-16 — codex-2 — gpt-6 (Codex): bibliography verification

**Provenance.** Ran the prescribed bib helper on `2312.02741` sequentially. The helper title matches this work. Bibliographic fields now use its output. This check adds no new substantive reading or validation of the existing Facts. The existing document-byline diacritic in Adámek is retained; the helper drops it. The previous issued field described a later version (2024-12-12); the helper date is the initial arXiv submission. The source’s read version remains the version described in its body. ^c2ft20261016-bib
