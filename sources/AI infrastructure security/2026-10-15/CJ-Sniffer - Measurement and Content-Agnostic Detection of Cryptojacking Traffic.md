---
type: "source"
kind: "paper"
title: "CJ-Sniffer: Measurement and Content-Agnostic Detection of Cryptojacking Traffic"
author: ["Feng, Yebo","Li, Jun","Sisodia, Devkishen"]
issued: "2022-10-26"
publisher: "Proceedings of the 25th International Symposium on Research in Attacks, Intrusions and Defenses"
doi: "10.1145/3545948.3545973"
link: "http://dx.doi.org/10.1145/3545948.3545973"
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
bib: "verified"
retracted: false
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-2"
written-by: "gpt-6"
status: "unreviewed"
standing: "noncanonical"
---

# CJ-Sniffer: Measurement and Content-Agnostic Detection of Cryptojacking Traffic

## Provenance
Primary RAID 2022 paper found through cryptojacking latency searches. Read the [author PDF](https://ix.cs.uoregon.edu/~lijun/pubs/pdfs/feng2022cryptojacking.pdf), especially §§1,5–6, Table 4 and Figure 18. DOI verified with the supplied helper. No full text made: the first-page notice requires permission "to post on servers or to redistribute to lists". Code and data were not rerun.

## Who is behind it
University of Oregon researchers evaluate their own network detector. Ripple partially supported the work through its University Blockchain Research Initiative; the paper says conclusions need not reflect Ripple's views. The detector is designed to preserve legitimate mining, so it attempts a harder classification than identifying all proof-of-work traffic.

## Facts
- To exceed 95% mining-detection accuracy, the test needs about 160 packets per unit; devices above 2,000 hashes/s generate these in 15 minutes (§5.2, "15 minutes"). Fifty-five minutes of traffic gave zero observed false negatives across the tested rates (Figures 12–14). Original 2022 experiment; this is collection time, not computation latency. ^f1
- Figure 18's 89 ms average for 200 packets is explicitly measured "after the data collection is completed" (§5.6.2). Original 2022 experiment on an i7-8700K/32 GB computer; it cannot replace the collection clock in f1. ^f2
- For distinguishing unauthorized from user-initiated mining, Table 4 reports recall 8.75% and FPR 1.67% at zero legitimate background load; at 50% load, recall is 95.51% and FPR 2.74%. The table varies "background processes" (§5.4). Original 2022 test; the unauthorized-mining stage is different from mining-versus-other-traffic classification. ^f3

## Views
- Feng and colleagues attribute unauthorized-mining discrimination to unstable hash rates caused by competition with legitimate work (§§3,5.4). They acknowledge that proxies, VPNs or Tor with obfuscation could bypass the detector (§6.1); this was future work, not a tested robustness result. No quantified general confidence is given. ^v1

## Summary
CJ-Sniffer uses gateway packet metadata. It first discards irrelevant connections, then identifies mining from inter-packet timing, then uses an LSTM to distinguish unauthorized mining from user-initiated mining. The paper's strong mining-detection headline therefore does not by itself establish reliable recognition of resource theft.

Two distinctions are central to using this as an AI warning analogy. First, the fast processing benchmark starts after enough traffic has accumulated. The evidence window can take many minutes, depending on device performance. Second, identifying a workload and identifying unauthorized use are separate tasks. On an idle victim, unauthorized mining can receive stable resources and resemble legitimate mining; the experiment's recall then collapses. This resembles the attribution problem for a rogue agent that runs the same inference workload as approved agents, though the paper does not test AI inference.

The study gives useful, conditional warning measurements but supplies no observed epidemic, coordinated response, or deadline for preventing irreversible harm. Faster packet processing would not solve sparse-traffic delays or ambiguous authorization.

## Key numbers
- About 160 packets; 15 min for tested high-rate devices; 55 min for zero observed mining misses across tested rates (§5.2; f1).
- Processing after collection: 89 ms at 200 packets (Figure 18/§5.6.2; f2).
- Unauthorized-mining recall/FPR: 8.75%/1.67% at idle; 95.51%/2.74% at 50% background load (Table 4; f3).

## Methods and limits
Real campus/lab background traffic and generated labeled mining traffic; timing models depend on proof-of-work protocols and workload priority/contention. The main mining and unauthorized-mining evaluations use different classes and denominators. No adaptive tunnel test, live self-spreading attack, measured shutdown time, or surviving-copy check. Paper notice restricts server redistribution; source link retained.
