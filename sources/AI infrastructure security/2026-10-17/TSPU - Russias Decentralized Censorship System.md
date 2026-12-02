---
type: source
kind: paper
title: "TSPU: Russia’s Decentralized Censorship System"
author: ["Xue, Diwen", "Mixon-Baca, Benjamin", "ValdikSS", "Ablove, Anna", "Kujath, Beau", "Crandall, Jedidiah R.", "Ensafi, Roya"]
issued: 2022-10-25
publisher: "Proceedings of the 22nd ACM Internet Measurement Conference"
link: "https://doi.org/10.1145/3517745.3561461"
doi: "10.1145/3517745.3561461"
accessed: 2026-10-17
license: "bib reports CC BY 4.0; retrieved author PDF has narrower terms"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Internet shutdown execution and residual connectivity"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# TSPU: Russia’s Decentralized Censorship System

**Provenance.** Read [authors' PDF](https://censoredplanet.org/assets/tspu-imc22.pdf), especially §§1–2, 5.1, 5.3, 7.2–7.3, 8 and acknowledgments. Found by following the IMC 2021 attribution to TSPU. DOI verified; helper's shortened title supplemented from the PDF. The retrieved edition says “For all other uses, contact the owner/author(s).”; no full text made from it despite the publisher-version CC BY metadata.

**Who is behind it.** Michigan and Arizona State/Breakpointing Bad researchers plus ValdikSS. NSF grants and DRL support disclosed in acknowledgments. They develop censorship measurements and circumvention; devices are identified behaviorally, not through manufacturer inspection.

## Facts
- On 26 April 2022 the researchers selected 4,005,138 public IP:port endpoints from Censys, across the ten most common open ports (§7.2). Of endpoints tested, “1,013,600 (25.31%)” in 650 ASes had the selected TSPU-like fragmentation behavior (§7.3). Original endpoint-sample measurement; **25.31% is not a share of Russian users, Telegram traffic or Twitter traffic blocked**. The authors explicitly call their results “likely lower bounds”. ^f1
- TSPU modifies or drops traffic in-path and uses SNI-, IP- and QUIC-based triggers (§5.1). The article describes February–March 2022 Twitter/Facebook throttling at about “600-700 bytes per second” before switching to resets on 4 March. Original observations; this later event is distinct from the March 2021 cap. ^f2
- Some earlier client-side evasions had been “mitigated” by 2022 (§8): random TTL-limited prefacing no longer sufficed, while certain fragmentation and handshake variants still worked. Server-side evasions could fail with upstream-only filtering or concurrent DNS blocking. Original controlled tests, 2022; no guarantee of current effectiveness. ^f3

## Views
- The authors warn that centrally administered devices near users let the government change censorship without waiting for each ISP's own implementation. They regard evasion weaknesses as patchable if devices have enough memory and computation (§8), while not knowing their actual provisioning. ^v1

## Summary
The follow-up study distinguishes the new centrally controlled TSPU equipment from each ISP's older blocking system. Controlled tests identify packet-level behavior; a characteristic fragmentation-queue limit then enables remote fingerprinting. That method detects more than a million public endpoints with TSPU-like behavior and locates filtering close to destinations. The deployment sample supports pervasive installation, while excluding several important cases: devices behind NAT, upstream-only devices, interference from other middleboxes, and endpoints outside the ten sampled ports.

This is useful corroboration of the TSPU explanation in the 2021 Twitter paper. It should not be projected backward into a measured 2021 national coverage percentage. Its 2022 censorship mechanisms and much lower temporary cap are also a different event. The circumvention section documents both surviving weaknesses and adaptation by the censor, including limits on changes made solely by a service operator.

## Key numbers
- 1,013,600/4,005,138 sampled public endpoints (25.31%), in 650 ASes; §§7.2–7.3.
- About 600–700 bytes/s in the separate February–March 2022 hard-throttling episode; §5.1.

## Methods and limits
Behavioral attribution and a selected public-endpoint sample. Misses filtering behind NAT or visible only upstream; presence of a device is different from a given service being blocked. The source's legislative and equipment-supply history is documentary background, not the original statute or procurement record.
