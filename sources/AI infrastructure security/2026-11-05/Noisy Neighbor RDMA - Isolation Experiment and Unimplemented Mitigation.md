---
type: "source"
kind: "paper"
title: "Noisy Neighbor: Exploiting RDMA for Resource Exhaustion Attacks in Containerized Clouds"
author:
  - "Kim, Gunwoo"
  - "Park, Taejune"
  - "Kim, Jinwoo"
issued: "2025-10-14"
publisher: "arXiv"
arxiv: "2510.12629"
link: "https://arxiv.org/abs/2510.12629"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["Attacks on AI infrastructure and model weights"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
read-url: "https://arxiv.org/html/2510.12629v1"
---

# Noisy Neighbor: Exploiting RDMA for Resource Exhaustion Attacks in Containerized Clouds

## Provenance
Exact arXiv 2510.12629v1 HTML, 14 October 2025. No actual ARR or redistribution prohibition was found; repository distribution terms do not justify unavailable full-text status. Imported from the dot escher 2026-11-05 draft; primary-source check completed 5 November 2026.

## Who is behind it
Gunwoo Kim, Taejune Park and Jinwoo Kim, Kwangwoon University/Chonnam National University. Funded by Korean NRF/MSIT RS-2024-00457937. Researchers demonstrate a laboratory resource-exhaustion mechanism and advocate a mitigation that remains conceptual.

## Facts
- The threat model places an attacker container on a different physical machine and an attacker-controlled decoy beside the victim. Both use assigned SR-IOV virtual functions in the "same L3 domain" (§3.1). Demonstrated interference is performance disruption, not unauthorized access to victim memory. As of 2025-10-14. Original author-reported study. ^f1
- Two BlueField-3 servers with Docker/RoCEv2 form the testbed (§4.1). Despite tested QoS throttling, authors report "73.4% performance degradation compared to the baseline" for victim containers (§5.2). A selected laboratory condition, not a deployment-wide failure rate. As of 2025-10-14. Original author-reported study. ^f2
- HT-Verbs mitigation is conceptual: "we plan to implement a prototype of HT-Verbs" (§7). No validated remediation, fixed version, field deployment or independent retest is established. As of 2025-10-14. Original author-reported study. ^f3

## Views
- Kim and colleagues argue that bandwidth QoS alone does not isolate shared RDMA device resources and propose HT-Verbs as a defense. They explicitly plan a future prototype, so the proposal is not validated remediation (§7). ^v1

## Summary
The paper studies resource-exhaustion interference in containerized RDMA clouds. Its adversary arrangement is specific: an attacker container starts on a different physical machine, while an attacker-controlled decoy co-resides with the victim. Both use assigned SR-IOV virtual functions and share the same L3 domain (§3.1). The demonstrated endpoint is performance disruption through permitted operations, not unauthorized access to victim memory. This placement and hardware context must be preserved when considering relevance to shared compute.

The testbed has two BlueField-3 servers using Docker and RoCEv2. In a selected QoS experiment, the authors report 73.4% degradation for victim containers relative to baseline despite bandwidth throttling (§§4.1, 5.2). The number is not a deployment-wide failure prevalence or an observed AI-training incident. Their proposed HT-Verbs defense is left for future implementation, with no fixed version, field deployment or demonstrated retest (§7). The paper also contains unresolved technical inconsistencies: its background describes UC as omitting one-sided operations while a later section discusses UC WRITE. The amplification account mixes ratio and byte descriptions, so those figures are not adopted as validated arithmetic. Repetition counts and confidence intervals are not established by the inspected passages. The study is useful as a scoped availability concern, with generality to other fabrics and successful mitigation still open.

## Key numbers
- 2 BlueField-3 servers; selected QoS experiment reports 73.4% degradation (§§4.1, 5.2).

## Methods and limits
Two-server laboratory experiment on RoCEv2/SR-IOV. Do not transfer the finding directly to InfiniBand, weight compromise or a production failure rate. Unvalidated amplification figures are omitted.
