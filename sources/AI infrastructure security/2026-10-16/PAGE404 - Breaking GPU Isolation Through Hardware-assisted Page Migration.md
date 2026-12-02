---
type: "source"
kind: "paper"
title: "PAGE404: Breaking GPU Isolation Through Hardware-assisted Page Migration"
author: ["Nazaraliyev, Ravan","Zhang, Yicheng","Abu-Ghazaleh, Nael"]
issued: 2026-10-14
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.20962"
doi: "10.48550/arXiv.2610.20962"
arxiv: "2610.20962"
accessed: 2026-10-16
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Attacks on AI infrastructure and model weights"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: unreviewed
standing: noncanonical
---

# PAGE404: Breaking GPU Isolation Through Hardware-assisted Page Migration

## Provenance

Original source reached through the Escher scout draft dated 2026-10-16. This importer checked the selected quoted claims against the source; reading scope: v1 HTML byline/license/date, §II-B, §IV-C2, §IV-D5, §V, acknowledgments and Appendix B; targeted supplemental prompt context. Supplementary inputs contain adversarial text aimed at AI systems; that text was treated as data and omitted.

[Read edition](https://arxiv.org/html/2610.20962v1). Other versions/routes of this work: [arXiv](https://arxiv.org/abs/2610.20962v1); [arXiv](https://arxiv.org/html/2610.20962v1); [arXiv](https://arxiv.org/abs/2610.20962).

## Who is behind it

UC Riverside and George Mason researchers evaluate their own attacks. NSF, Commonwealth Cyber Initiative, CloudLab and Lambda credits supported the work.

## Facts

- The migration-delay channel successfully transmits in roughly half of runs; the paragraph gives no run count. Its within-message error is a separate metric. Exact wording: "roughly half of all runs" (§IV-C2). As of 2026; original source. ^f1
- The classifier reaches 72% cross-provider accuracy on 20 models, using 1,600 CloudLab training traces and 400 Lambda test traces; both systems are GH200. Exact wording: "72% cross-provider accuracy" (§IV-D5). As of 2026; original source. ^f2

## Views

- Nazaraliyev et al.: Propose per-MIG counter partitioning and driver isolation; note ARM vGPU is unsupported and possible leakage through host vGPU manager needs experiments. Report NVIDIA declined security-issue classification, then dispute its boundary (§I); correspondence not independently read. (§V Potential Mitigations). Confidence not quantified. ^v1

## Summary

PAGE404 studies hardware-assisted page-migration leakage between co-located GPU partitions. The authors demonstrate a migration-delay channel and workload-model fingerprinting across two providers. Transmission stability and within-message error are separate reported measurements. The cross-provider test holds the GH200 architecture constant while changing platform software. Proposed counter partitioning and driver isolation remain unmeasured mitigations; the paper reports its NVIDIA disclosure exchange without supplying independently checked correspondence here.

## Key numbers

72% accuracy, 20 models, 1,600 training/400 test traces (§IV-D5; ^f2).

## Methods and limits

Unprivileged MIG tenants share GPU/driver resources. Some reverse-engineering measurements instrument the driver; Appendix B says experiments had exclusive machine access. Mitigation efficacy and independent replication were not established.
