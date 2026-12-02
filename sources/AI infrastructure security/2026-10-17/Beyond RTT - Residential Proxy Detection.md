---
type: source
kind: paper
title: "Beyond RTT: An Adversarially Robust Two-Tiered Approach For Residential Proxy Detection"
author: ["Ali, Temoor","Yoosuf, Shehel","Rabhi, Mouna","Al-Sabah, Mashael","Yun, Hao"]
issued: 2026
publisher: "Proceedings 2026 Network and Distributed System Security Symposium"
link: "http://dx.doi.org/10.14722/ndss.2026.242086"
doi: "10.14722/ndss.2026.242086"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Infrastructure attribution, contacts and physical dependencies"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
license: "NDSS permits noncommercial reproduction with notice and full citation"
---

# Beyond RTT: An Adversarially Robust Two-Tiered Approach For Residential Proxy Detection

**Provenance.** Found by following the measurement literature forward. Read the official [NDSS 2026 PDF](https://www.ndss-symposium.org/wp-content/uploads/2026-f2086-paper.pdf), particularly collection, adversarial results, server-side evaluation and limitations (§§IV–VIII/X). Bibliography verified with bib; the PDF title lowercases the word for, whereas DOI metadata capitalizes it.

**Who is behind it.** Qatar Computing Research Institute, Hamad Bin Khalifa University and National University of Singapore researchers; funded by QRDI Academic Research Grant ARG01-0525-230338. Bright Data is the measured service, not the reporting institution. The paper's language about immediate deployment is stronger than the scope of its geographically local, single-provider testbed.

## Facts

- Bright Data EarnApp v1.323.316 was studied using Android emulation and synthetic browsing, collecting around 900 GB across 696 two-hour captures from April 2024 to July 2025, with over 110,000 relayed connections (§IV-A, pp. 4–5): "15-month period". This is a traffic dataset, not a census of EarnApp users or residential IPs. ^f1
- In the authors' new dataset, a scheduling perturbation reduced their implementation of Huang et al.'s strongest prior classifier from about 99% recall to "8%" (§V, p. 8). This is a simulated adaptive-evasion experiment, not observation of a provider deploying that evasion in production. ^f2
- Their CorrTransform model achieved 99.62% F1 without attacks and 92.01% under scheduling alone; combining scheduling and packet reshaping lowered F1 to "77.24%" (§VII-B, p. 12). The abstract's above-92% language does not hold across all combined attacks. ^f3
- Server-side evaluation used 100 destination domains, 10,000 background connections and 1,643 relayed connections; the stated full test contained 2,000 background and 328 relayed connections (§VII-C, p. 13). It reported precision "98.76%", recall 98.15% and FPR 0.2%. No gateway-flow correlation is visible from this vantage. ^f4
- Table V (p. 13, visually checked) reports precision 96.07%, 93.65%, 83.33% and 71.42% as proxy/background ratios fall through 5%, 3%, 1% and 0.5%, at FPR "0.2" percent. The rarest set has only 10 proxy examples; its 100% recall is a small-sample result. ^f5
- The server-side experiment tests baseline separation/class imbalance, while analogous scheduling effects are expected rather than experimentally evaluated there (§VII-C, p. 12): "focus the server-side evaluation on baseline separability". As of this paper, server performance under the paper's full adaptive attack suite is not established. ^f6
- Subscriber IPs were absent at operated peers because requests arrived through gateways, and TLS remained end-to-end (§X, p. 14): "the subscriber IP is not visible to us". Original measurement boundary: recognizing proxy use is not recovering its upstream operator. ^f7

## Views

- Ali and colleagues favor traffic/flow correlation from an ISP vantage and a heavier model for difficult cases, arguing that relayed and gateway traffic retain architectural dependencies (§VI/VII). They acknowledge cross-provider validation and global network-condition tests remain future work (§VIII). ^v1

## Summary

This paper is especially valuable because it tests adaptive manipulation, separates ISP and destination-server visibility, and includes a later counterexample to its strongest headline. An ISP with visibility into the node's outgoing relay and gateway connections can correlate the two. A destination server sees only incoming sessions, so the strongest correlation-based results cannot be transferred to that vantage point.

The collection co-captures genuine proxy demand and synthetic browser traffic on the same emulated device/network, addressing a background-dataset mismatch in prior work. That control also limits realism: the background is simulated, the service is Bright Data only, and the geography is local. Baseline server classification is strong in the experiment, but precision declines with lower prevalence. It does not receive the same complete adaptive-evasion evaluation as ISP-side classification. In addition, the feature pipeline includes whole-connection duration, so references to features from the first 20 packets are not a demonstrated universal decision deadline.

The study does not measure a worldwide pool size, customer roster, deployment adoption or time to takedown. Claimed provider scale in its introduction is borrowed marketing/context, not its own census.

## Key numbers

- 900 GB over a 15-month collection span; more than 110,000 relay connections (f1).
- CorrTransform F1 99.62% baseline, 92.01% scheduling, 77.24% scheduling plus reshaping (f3).
- At 0.5% proxy/background ratio, 71.42% precision despite reported 100% recall and 0.2% FPR (f5).

## Methods and limits

Single service/version and local emulator, synthetic background, model retraining/concept drift, no cross-provider field deployment. Declared random 50/20/30 splitting in the server section does not transparently reconcile with all later counts. The rarer Table V sets are small resamples, not independent large production trials. Detection does not establish identity or willingness of the peer.
