---
type: source
kind: paper
title: "SIGMA: Secure GPT Inference with Function Secret Sharing"
author: ["Gupta, Kanav", "Jawalkar, Neha", "Mukherjee, Ananta", "Chandran, Nishanth", "Gupta, Divya", "Panwar, Ashish", "Sharma, Rahul"]
issued: 2024-10
publisher: "Proceedings on Privacy Enhancing Technologies"
link: "http://dx.doi.org/10.56553/popets-2024-0107"
doi: "10.56553/popets-2024-0107"
accessed: 2026-10-15
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Shared model custody and continuing runtime vetoes"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
edition: "Final PoPETs 2024(4), pp.61–79"
---

# SIGMA: Secure GPT Inference with Function Secret Sharing

## Provenance
Read the final open-access proceedings PDF, focusing on introduction, threat model, implementation/evaluation and real-world/preprocessing appendices; cryptographic proofs were not independently checked. Located through parallel reading of practical MPC alternatives. Bibliographic fields verified with the DOI helper. PDF tables were checked using extracted page text and layout; screenshot requests returned no image through this tool interface. SIGMA - Secure transformer inference costs and custody assumptions - Full text preserves the licensed paper.

## Who is behind it
Microsoft Research systems/cryptography researchers, with Kanav Gupta and Neha Jawalkar affiliated with Maryland and the Indian Institute of Science; their work was done at Microsoft Research (p.61). The team reports its own protocol proofs and benchmarks. No deployment with state adversaries, independent national custodians or frontier-model training is described.

## Facts
- SIGMA provides two-party inference using preprocessing from a "trusted dealer"; security covers a "semi-honest static probabilistic polynomial time" adversary corrupting either party (§2.2, p.63). As of final 2024 edition; original threat-model statement. ^f1
- Llama2-13B inference takes 37.59 s with 18.90 GB communication in Table 5 (p.72). The task uses input sequences of length 128 (§7.0.1, p.71), and "Preprocessing costs are not included" (§7.2, p.72). As of 2024; original benchmark, not a completed conversational response or end-to-end provisioning time. ^f2
- For that model, Table 9 lists 419.01 GB of FSS keys, 40.57 s dealer generation, 356.61 s key transfer and 37.59 s online execution (Appendix L, p.79: "Key size"). As of 2024; original separate offline/online accounting. ^f3
- The main test uses two machines with A6000 GPUs, 1 TB RAM each, 9.4 Gbps LAN and 0.05 ms ping (§7.0.3, p.71). On a WAN of "305 Mbits per second" and 60 ms ping, Llama2-13B's online time is 8.34 minutes (Appendix J/Table 7, p.79). As of 2024; original configurations and reported measurement. ^f4

## Views
- The authors argue function secret sharing plus GPU acceleration makes private transformer inference substantially more practical; the largest model outgrows their CrypTen GPU baseline's memory, so its speedup is not a measured ratio against that baseline (Tables 3,5). ^v1
- Library inference: secure computation is an implemented alternative to central plaintext inference, with material preprocessing and network costs. SIGMA's original provider-client setting starts with a provider holding its model; preventing any country from ever holding complete project weights would require a different custody/training arrangement. Passive security and a trusted dealer do not demonstrate safety against malicious host-state behavior. ^v2

## Summary
SIGMA accelerates two-party private inference using function secret sharing, lookup-based nonlinear operations and GPUs. It extends secure transformer inference to Llama2-13B while retaining accuracy close to plaintext on the evaluated tasks.

Its headline runtime is the online phase. The largest-model example additionally generates and transfers hundreds of gigabytes of preprocessing keys. The WAN result shows why a very low-latency local benchmark cannot be transferred directly to geographically separated custodians. The study establishes useful cryptographic computation and cost points, not continuous national vetoes, malicious-adversary protection or project-scale pretraining.

## Key numbers
- Llama2-13B: 37.59 s/18.90 GB online; input length 128 (§7.0.1; Table 5).
- Llama2-13B preprocessing: 419.01 GB; 40.57 s generation +356.61 s transfer (Table 9).
- WAN online: 8.34 min at 305 Mbps/60 ms (Appendix J, Table 7).
- Two A6000 GPUs, one per machine; each machine has 1 TB RAM (§7.0.3).

## Methods and limits
The security model is passive and static with a trusted preprocessing dealer. The main benchmark is next-word prediction, not multi-turn service or training. Table 4's Llama2-13B Lambada accuracy is 72.99% versus 73.14% plaintext, not exact equivalence. Model extraction through permitted outputs is explicitly outside secure-inference protection (Appendix A.3). The paper is a historical cost point, not a claim that thirteen billion parameters is today's MPC ceiling.
