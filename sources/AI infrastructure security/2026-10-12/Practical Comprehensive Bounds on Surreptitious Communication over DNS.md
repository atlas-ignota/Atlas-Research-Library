---
type: source
kind: paper
title: "Practical Comprehensive Bounds on Surreptitious Communication over DNS"
author: ["Paxson, Vern","Christodorescu, Mihai","Javed, Mobin","Rao, Josyula","Sailer, Reiner","Schales, Douglas Lee","Stoecklin, Marc Ph.","Thomas, Kurt","Venema, Wietse","Weaver, Nicholas"]
issued: 2013
publisher: "USENIX Association, 22nd USENIX Security Symposium, pp. 17–32"
link: "https://www.usenix.org/conference/usenixsecurity13/technical-sessions/presentation/paxson"
accessed: 2026-10-12
tier: 1
areas: ["AI infrastructure security"]
topics: ["Covert egress and cross-run channels from agent sandboxes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Practical Comprehensive Bounds on Surreptitious Communication over DNS

**Provenance.** USENIX page/BibTeX and open proceedings PDF; threat model, evaluation and limitations read. PDF uses Marc Ph. Stoecklin; page BibTeX says Mark.

**Who is behind it.** Berkeley/ICSI, IBM, Qualcomm and UCSD researchers; IBM collaboration funding plus Army Research Office and NSF support (Acknowledgments).

## Facts

- Synthetic estimates were "105%"–"111%" of transmitted volume (Table 2, proceedings p.26). Original 2013: Iodine, codebook, timing and record-type constructions. ^f1
- Operational analysis found "59 confirmed tunnels" in 230 billion queries (Abstract, p.17). Original 2013 analysis of historical datasets. ^f2

## Views

- Authors target bounds "regardless of the specific encoding(s) an attacker employs" (§11), within their model. ^v1

## Summary

Lossless compression bounds information conveyed through query names, choices, types and timing. Analysts investigate streams exceeding a policy threshold. This is detection and leakage budgeting, not prevention of the first message. For agent control, a small coordination message can matter independently of bulk exfiltration volume.

## Key numbers

- 4 kB/day/client/domain; approximately 1–2 investigations/week in client-visible enterprise traces (Abstract; Table 3).

## Methods and limits

Noncooperative standard resolver; 10 ms timing quantization; outbound queries only. Distributed domains/clients and previously approved domains limit practical coverage (§§3,9).
