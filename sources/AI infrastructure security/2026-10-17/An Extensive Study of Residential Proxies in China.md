---
type: source
kind: paper
title: "An Extensive Study of Residential Proxies in China"
author: ["Yang, Mingshuo","Yu, Yunnan","Mi, Xianghang","Tang, Shujun","Guo, Shanqing","Li, Yilin","Zheng, Xiaofeng","Duan, Haixin"]
issued: 2022-11-07
publisher: "Proceedings of the 2022 ACM SIGSAC Conference on Computer and Communications Security"
link: "http://dx.doi.org/10.1145/3548606.3559377"
doi: "10.1145/3548606.3559377"
arxiv: "2209.06056"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Infrastructure attribution, contacts and physical dependencies"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# An Extensive Study of Residential Proxies in China

**Provenance.** Followed citations from later traffic/detection papers. Read the author-hosted [CCS PDF](https://xianghang.me/files/ccs2022_rpaas_china.pdf), especially §§3–6; bib verified the DOI. [arXiv 2209.06056](https://arxiv.org/abs/2209.06056) is another version of this work, not another independent study. No full text: the PDF's notice says “to post on servers or to redistribute to lists, requires prior specific permission and/or a fee.”

**Who is behind it.** Researchers at Shandong, Buffalo, USTC, Tsinghua and QI-ANXIN. A Chinese security-company partner supplies geographically concentrated passive DNS and threat telemetry, which limits comparisons with other countries. Some operator relationships are based on customer-service statements rather than ownership records.

## Facts

- The study collected "9,077,278" unique proxy IPs overall, including 4,661,934 in China (§4.1, pp. 7–8). This union combines 2021 infiltration/API data and historical passive DNS; it is not a same-day device count. ^f1
- The six-month April–October 2021 infiltration produced 8,176,522 backconnect IPs. Table 2, PDF p. 5, was visually checked against provider/RESIPs/period columns; exact values are quoted below. Counts overlap across services. ^f2

| Provider | Distinct backconnect IPs | Observation window in 2021 |
| --- | ---: | --- |
| PinYiYun | "2,983,867" | April 10–October 15 |
| IPIDEA | "1,375,064" | April 10–June 9 |
| JiGuang | "1,732,601" | April 10–October 15 |
| XiaoXiang | "1,513,640" | April 10–October 11 |
| FanQie | "4,453,184" | April 10–August 18 |

- Direct proxy collection added addresses exposed through provider APIs and passive DNS; the resulting direct-IP union was 3,240,550 (§4.1). Passive-DNS usage analysis spans June 1, 2015–January 3, 2022 (§4.1, p. 8). Quoted evidence for the method/time base: "2015-06-01". These addresses partly overlap the infiltration set. ^f3
- Around 91% of passive-DNS direct exits had service-specific first-to-last observation spans shorter than ten days, and 53% appeared and disappeared within a day (§4.2, p. 9): "91%". This is address-observation lifetime, not device disinfection or time to repair after enforcement. ^f4
- A random sample of one million Chinese exits active in 2021 had 80.05% associated with at least one malicious flow in the partner's telemetry; the foreign comparison was 0.28% (§5.1): "80.05%". The authors explicitly attribute much of the difference to Chinese telemetry coverage. IP association is not proof the proxy customer generated the malicious activity. ^f5

## Views

- The authors infer shared operation of PinYiYun, JiGuang and IPIDEA from overlapping address pools and customer-service conversations (§4.2). This is historically relevant to later IPIDEA consolidation claims, without proving the identity of every reseller. ^v1
- They associate the late-2021 fall in several observed pools with China's cryptocurrency-mining crackdown (§4.2), but present it as a possible explanation, not a causal takedown/recovery study. ^v2

## Summary

This study broadens coverage beyond previously studied Western-facing providers and distinguishes backconnect services from direct proxy endpoints exposed by APIs or DNS. It provides both contemporaneous infiltration and a longer passive-DNS history. Those channels yield a large union of unique addresses, while creating different observation windows and confidence levels. The five infiltration counts are measurements, not the providers' advertised capacities, and unequal windows and overlap prevent adding the rows as independent networks.

The passive-DNS lifetime finding is often generalized as a lifetime of Chinese proxies. Its direct evidence is narrower: the interval between first and last observed mappings for direct proxies, within the covered services and sensors. It does not measure infection duration. Likewise, the malicious-flow results associate public addresses with partner telemetry; geographic coverage, NAT and co-resident malware complicate claims about proxy customers. The study identifies long-running service infrastructure, short-lived address appearances and substantial pool overlap, but it does not establish a general rate of rebuilding after takedowns.

## Key numbers

- Overall 9,077,278 IPs; China 4,661,934; backconnect union 8,176,522; direct union 3,240,550 (f1–f3).
- Approximately 91% of direct-exit observation lifetimes below ten days; 53% within one day (f4).

## Methods and limits

Semantic website discovery, controlled infiltration, APIs, historical passive DNS and threat-intelligence joins. DNS noise and incomplete visibility remain possible. The paper has inconsistent intermediate website totals in different sections; this note does not use them as a longitudinal growth count.
