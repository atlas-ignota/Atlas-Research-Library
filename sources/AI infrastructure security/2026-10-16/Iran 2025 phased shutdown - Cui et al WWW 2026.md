---
type: source
kind: paper
title: "Characterizing Iran’s Phased National Internet Shutdown in 2025: A Progressive and Distributed Action"
author: ["Cui, Shibo","Liu, Mingxuan","Liu, Baojun","Duan, Haixin","Li, Ruixuan","Lu, Chaoyi","Zhang, Jin","Wang, Zhicheng","Bai, Jinghua"]
issued: 2026
publisher: "Proceedings of the ACM Web Conference 2026"
link: "https://www.liumx.net/publications/WWW26-Internet_Shutdown.pdf"
doi: "10.1145/3774904.3792699"
license: "CC BY 4.0"
accessed: 2026-10-16
tier: 1
areas: ["AI infrastructure security"]
topics: ["Internet shutdown execution and residual connectivity"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Characterizing Iran’s Phased National Internet Shutdown in 2025: A Progressive and Distributed Action

**Provenance.** Read author-hosted WWW 2026 paper's methods, main findings and limits, discovered while following Iran measurement reports. DOI is printed in the document, but the required bibliographic helper returned HTTP 404 from doi.org; fields therefore come from the paper (bib: page); DOI-registry verification remains unresolved. Public dataset: [Zenodo 17236149](https://doi.org/10.5281/zenodo.17236149), not independently audited.

**Who is behind it.** Tsinghua University/BNRist, Zhongguancun Laboratory and Qi An Xin researchers. HUNTER is Qi An Xin's commercial scanning platform; the authors include platform-affiliated contributors. Original external service scans, not an in-country user survey or operator disclosure.

## Facts
- June 2025 dataset contains 8,650,874 service observations covering 490 ASes, 192 service types and 6,130 ports (§3.1). Original HUNTER data; repeated observations/services are not unique users or machines. Source wording: "8,650,874". ^f1
- Of the top 100 ASes, representing 93.67% of observed services, 98 were affected in the national-shutdown phase (§4.3, pp.5–6). Original classification. Affected means service activity fell over 10% against baseline, not that every host or the whole AS disconnected. Source wording: "98 ASes". ^f2
- Of the top 50 service types, representing 99.77% of observations, "49/50" had deficits "exceeding 85%" in the national phase; GTP remained largely unaffected (§4.3, pp.6–7). Original external service counts, not national traffic share or measured domestic mobile usability. ^f3
- Arvancloud AS205585 was unaffected in this measure; authors attribute this to anycast and over 40 global points of presence (§4.3). This does not establish connected users or endpoints physically inside Iran. Source wording: "over 40". ^f4
- Study identifies preliminary decline June 18 06:30 UTC and sharp national decline at 12:50; recovery phase runs June 21 02:00 to June 25 (§4.2). Original service-series timing, not an authenticated command or full application-restoration timestamp. Source wording: "12:50". ^f5
- Recovery classification leaves 61 top ASes affected, nine partial and 30 normal (§4.3). Threshold changes during recovery: affected above 30% deficit; partial 10–30%. Original labels do not mean 61 ASes wholly dark. Source wording: "61 remained". ^f6

## Views
- Asynchronous starts, recovery and reblocking lead authors to infer a "distributed enforcement layer" (§4.4, p.7). This qualifies claims of uniform instantaneous implementation; it remains an inference from external observations. ^v1
- Authors hypothesize earlier localized interruptions were deliberate drills (§4.2); no order establishing that intent is supplied. Likewise, preserving GTP for internal management/state communications is an inferred purpose. ^v2

## Summary
The paper supplies a service-specific measurement perspective beyond routing and aggregate HTTP traffic. HUNTER's scan results are grouped into ten-minute intervals and compared with a dynamic healthy baseline. Progressive escalation appears both across ASes and across services. Aggregate national recovery can therefore coexist with continuing restrictions for many service classes.

These findings bear especially on completeness claims. A large count of affected ASes is weaker than a count of wholly unreachable ASes, and a deficit of externally observed services does not measure disconnected population. Anycast can produce apparently surviving Iranian address space from abroad. Nevertheless, broad deficits in most service categories, with staggered operator timing and incomplete restoration, are direct observations that constrain simpler single-switch accounts.

## Key numbers
- 98/100 top ASes affected; not 98% of all Iranian networks completely dark (f2).
- 49/50 leading service types, with greater than 85% activity deficits (f3).

## Methods and limits
Over 400 external scanning sites; ten-minute bins; three-day adaptive baseline excluding already detected shutdown intervals; approximately 10% detection threshold. Service Blocked Ratio is one minus observed service activity divided by baseline. It captures deficits regardless of cause, so the name does not independently prove state blocking. Randomized scanning and stable scan bandwidth support comparability but do not make the data a population census. External viewpoint cannot directly measure NIN access. Reported numbers here come from prose, rather than flattened tables. Scan timestamps and public restrictions do not establish order-to-compliance latency.

## 2026-10-16 — codex-2 — gpt-6 — Bibliography retry

The required DOI helper was rerun for 10.1145/3774904.3792699 and again returned HTTP 404 from doi.org. Refetched the author-hosted PDF and checked its opening title, complete byline and printed citation/DOI. The document agrees with the existing bibliographic fields; changed bib from pending to page under the full-text role fallback, without representing this as registry verification. Retraction status was not newly verified by the failed helper.
