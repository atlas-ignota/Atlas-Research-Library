---
type: "source"
kind: "paper"
title: "Catch-22: Uncovering Compromised Hosts using SSH Public Keys"
author: ["Munteanu, Cristian","Smaragdakis, Georgios","Feldmann, Anja","Fiebig, Tobias"]
issued: "2025-08"
publisher: "USENIX Association"
link: "https://www.usenix.org/system/files/usenixsecurity25-munteanu.pdf"
accessed: "2026-10-15"
license: "unknown"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Verifying a threat is gone after eviction or eradication"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
container-title: "34th USENIX Security Symposium"
page: "861–878"
isbn: "978-1-939133-52-6"
edition: "Final proceedings paper, 18 numbered pages plus conference cover"
reviewed-url: "https://www.usenix.org/system/files/usenixsecurity25-munteanu.pdf"
---

# Catch-22: Uncovering Compromised Hosts using SSH Public Keys

## Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Final proceedings main text read; artifact appendix checked.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://www.usenix.org/system/files/usenixsecurity25-munteanu.pdf>), [original](<https://gsmaragd.github.io/publications/USENIXSec2025-SSH/USENIXSec2025-SSH.pdf>).

## Who is behind it
MPI/Delft researchers; Bitdefender intelligence; European Commission funding.

## Facts
- April–July 2024 measurements used 52 known malicious keys and three account names. Validation covered four SSH families and "two consenting ASes"; remote measurements stopped before authentication completed (§§3.1–3.6,4.3). As of 2026-10-15 reading; original source account. ^c2i1209-12-f1
- Main-port observations yielded 22,938 key instances and 16,753 host-key-distinct servers, with possible "host key collisions" (§5.1). As of 2026-10-15 reading; original source account. ^c2i1209-12-f2
- One full IPv4 sweep across all three accounts on one port required "37 days"; IPv6 required 9–10 days, not infection-to-alert measurements (§4.2). As of 2026-10-15 reading; original source account. ^c2i1209-12-f3
- Automated Shadowserver/CSIRT notifications operated. One core-router investigation began, but "no information was communicated back" about its status (§§3.7,5.5). As of 2026-10-15 reading; original source account. ^c2i1209-12-f4

## Methods and limits
Canary filtering and incomplete measurements restrict coverage. Recognized attacker keys do not establish active malicious execution; the paper explicitly identifies a positive Git-hosting case without platform compromise (§5.3).

## Views
Authors advocate proactive detection (§7). This supports externally observable persistence indicators, not their stronger cleanup summary without outcome feedback. ^c2i1209-12-v1

## Summary

Catch-22 detects known attacker SSH keys without possessing private keys or completing login. It uses public-key authentication responses to test whether a key is authorized for an account, validated in controlled environments and then applied at Internet scale. The results distinguish installed-key instances from host-key-distinct servers. Continuous notification through operational partners is real, but the reported core-router investigation provides no feedback establishing completed eradication.

## Key numbers

- 22,938 malicious-key instances; 16,753 host-key-distinct servers on port 22 (§5.1).
- Full IPv 4 sweep: 37 days; IPv 6: 9–10 days (§4.2).
- 52 keys and three usernames in scanning setup (§4.2).

## Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at §3.3 and §5.1. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.

