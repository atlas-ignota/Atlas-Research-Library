---
type: source
kind: paper
title: "Resident Evil: Understanding Residential IP Proxy as a Dark Service"
author: ["Mi, Xianghang","Feng, Xuan","Liao, Xiaojing","Liu, Baojun","Wang, XiaoFeng","Qian, Feng","Li, Zhou","Alrwais, Sumayah","Sun, Limin","Liu, Ying"]
issued: 2019-05
publisher: "2019 IEEE Symposium on Security and Privacy (SP)"
link: "http://dx.doi.org/10.1109/SP.2019.00011"
doi: "10.1109/sp.2019.00011"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Residential proxy networks and measurement limits"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Resident Evil: Understanding Residential IP Proxy as a Dark Service

**Provenance.** Found from the requested title, then read the conference-hosted PDF's main text, pp. 1185–1197, including methodology and caveats. DOI verified with bib. Open reading route: [conference PDF](https://conferences.computer.org/sp/pdfs/sp/2019/ResidentEvilUnderstandingResidentialIPProxyasa.pdf); [historical project address](https://rpaas.site/) was cited as its companion; see the current-content warning below. No public full-text copy was made: the available edition is copyrighted under license to IEEE and a republication grant was not established in this run; the source remains important, but no full reproduction is available.

**Who is behind it.** University security/network researchers at Indiana, Tsinghua, King Saud and the Chinese Academy of Sciences, with an unnamed industry partner supplying PUP traffic. Funding acknowledged from NSF, U.S. Army Research Office, NSFC and CERNET. The anonymous partner limits independent inspection; the paper distinguishes observed IPs from inferred compromised hosts.

## Facts

- The original experiment collected "6,183,876" distinct proxy IP addresses through 62 million requests (§III-A, p. 1188). **2017 cumulative addresses across five purchased services**, not simultaneously available exits or unique devices. Table I lists service-specific collection between July 6 and November 24; nearby prose starts the overall jobs June 6. The paper also calls this a four-month span; these date descriptions are not fully consistent. ^f1
- Table VIII, p. 1195, gives cumulative per-service IPs below. Each row's provider and #RESIP column was checked in the rendered PDF. The pools overlap and collection windows differ; IAPS has no separate row in this table. ^f2

| Service | Measured distinct IP addresses, 2017 | Exact table value |
| --- | ---: | --- |
| Proxies Online | 1,257,418 | "1,257,418" |
| Geosurf | 432,975 | "432,975" |
| ProxyRack | 857,178 | "857,178" |
| Luminati | 4,033,418 | "4,033,418" |

- Luminati's marketing claimed "30 million IPs"; researchers observed about four million through 16 million probes (§V-A, p. 1195). As of the 2017 study; marketed inventory and measured sampled inventory remain separate. ^f3
- Researchers classified 95.22% of observed addresses as residential and found "2.20%" reported by at least one studied blacklist (§III-B/IV-A, pp. 1189/1192). Classification and blacklist coverage, not a clean-device or malicious-user rate. ^f4
- For 90% of measured proxy IPs, relay duration was short, described as "870 seconds" (§IV-A, p. 1192). The mean 22-day blacklist delay concerns only addresses observed before blacklisting in the blacklisted subset; it is not the mean lifetime of every proxy. ^f5
- Luminati requested photo ID and a video chat during purchase, whereas IAPS "conducts no background check" (§V-C, pp. 1196–1197). Same-hour pool overlap and Hola relaying support the authors' inference that IAPS resold Luminati access. Historical observed onboarding difference, not a current audit. ^f6
- Host profiling identified "237,029" IoT-associated addresses among 547,497 with device/vendor identification, from 728,528 responding addresses (§III-C/IV-B, pp. 1190/1192). The compromised-device interpretation is an inference; NAT can expose a gateway rather than the actual relay device. ^f7

## Views

- Mi and colleagues infer that some devices were recruited through compromise and that resellers can undermine an upstream provider's customer vetting (§IV-B/V-C). They acknowledge limited identification coverage and that traffic from a proxy-carrying PUP can include the PUP's other functions (§III-E). ^v1
- They propose identifying gateways and following proxy-to-gateway communication, alongside destination/behavior features, as future detection routes (§VI). These are suggestions, not a validated traffic classifier or operator-attribution system. ^v2

## Summary

The study buys access to five services, sends labeled traffic to controlled web and DNS servers, and combines observed exit IPs with Whois/DNS classification, rapid host fingerprinting, passive DNS and a partner's unwanted-program logs. It establishes a substantial measured exit inventory while documenting how weakly that inventory maps to unique physical hosts. The four measured provider rows overlap; their sum is not the global union. The paper itself warns that address churn inflates any interpretation as a host count.

Blacklists covered few sampled exits, and most measured relay periods were brief. Yet the infrastructure was not invisible: gateway domains, unusual port patterns, PUP records and shared relay programs exposed relationships between services. The purchaser-side ID check at Luminati coexisted with apparent resale through IAPS, illustrating that one provider's direct onboarding experience need not describe all routes into its pool. None of the study's website/traffic categories identifies the legal person paying for a session. Its attribution of malicious activity is constrained by the partner's selected PUP logs and the small responding fraction of the observed IPs.

## Key numbers

- 6,183,876 cumulative IPs; 62 million probes; four provider totals in f2.
- 95.22% classifier-labeled residential; 2.20% on studied blacklists; 90% short relay times of about 870 seconds (f4–f5).
- 237,029 IoT-associated IPs within the fingerprintable subset, not all exits (f7).

## Methods and limits

2017 selected providers; dynamic IP assignment, NAT, unequal purchase windows and shared/resold pools prevent treating totals as simultaneous or uniquely infected devices. The 2021 mobile and 2024 traffic papers explicitly improve separation of actual relaying from other app traffic. No takedown/recovery experiment.

## 2026-10-17 — codex-2 — gpt-6

Full-text unavailable: no reusable edition was established. The conference PDF says “© 2019, Xianghang Mi. Under license to IEEE.” (first page); the coauthor-hosted preprint is readable at https://www-users.cse.umn.edu/~fengqian/paper/rpaas_sp19.pdf but supplies no explicit redistribution grant. These are versions of this same work. The historical project URL https://rpaas.site/ currently serves unrelated commercial content, so it does not verify a dataset or reuse licence as of 2026-10-17. ^ft-c2-20261017-3
