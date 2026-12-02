---
type: "source"
kind: "paper"
title: "Token Arena: A Continuous Benchmark Unifying Energy and Cognition in AI Inference"
author: ["Gao, Yuxuan","Wang, Megan","Yu, Yi Ling"]
issued: "2026-05-01"
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.00300"
arxiv: "2605.00300"
accessed: "2026-10-16"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Decentralized GPU capacity and utilization evidence"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Token Arena: A Continuous Benchmark Unifying Energy and Cognition in AI Inference

**Provenance.** Original 14-page preprint read in relevant methods, provider-coverage and limitations sections. Bibliographic helper verified arXiv 2605.00300 against this title. Found while searching for independent measurements; full PDF saved in downloads.

**Who is behind it.** Authors list Penn, Columbia and OpenMeshAI affiliations (p.1). OpenMesh offers routing/orchestration, a commercial interest relevant to endpoint comparisons. No independent replication was checked.

## Facts

- Table 6 (p.11) and §4.1 (p.5) list “Phala, io.net, Akash” as three decentralized providers within a claimed 78-endpoint benchmark. Original study coverage claim, May 2026. No individual model/accelerator mapping or result is given for these three in the inspected paper. ^f1
- Limitations says “Joules per token is computed, not metered.” (§7, p.8). The energy model uses vendor utilization where available, otherwise an assumed 70% (§3.4 continuation, p.5). These are not measured GPU rental/duty-cycle figures. ^f2
- The paper names “registry/endpoints.json” as its full mapping (§8/Appendix A.3/E), but no downloadable repository/artifact link was located in the PDF, arXiv page or authors’ research page in this session. This records a retrieval gap, not proof the artifact does not exist. ^f3

## Views

- The authors advocate endpoint-specific evaluation. Their stated decentralized coverage cannot independently establish which large model ran on Akash or io.net without the missing mapping/results. ^v1
