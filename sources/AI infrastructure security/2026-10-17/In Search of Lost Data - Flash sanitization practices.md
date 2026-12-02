---
type: source
accessed: "2026-10-17"
areas: ["AI infrastructure security"]
topics: ["Secure deletion, key retirement and recovery tests"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "In Search of Lost Data: A Study of Flash Sanitization Practices"
author: ["Schneider, Janine","Lautner, Immanuel","Moussa, Denise","Wolf, Julian","Scheler, Nicole","Freiling, Felix","Haasnoot, Jaap","Henseler, Hans","Malik, Simon","Morgenstern, Holger","Westman, Martin"]
issued: "2025-05-20"
publisher: "arXiv"
link: "http://arxiv.org/abs/2505.14067"
arxiv: "2505.14067"
tier: 2
---

# In Search of Lost Data: flash sanitization practices

**Provenance.** Read the arXiv v1 PDF, especially acquisition, analysis and results §§4–5. Helper verifies the 2025-05-20 deposit. Same work appeared at [DFRWS EU 2021](https://dfrws.org/wp-content/uploads/2021/03/In-Search-of-Lost-Data-A-Study-of-Flash-Sanitization-Practices.pdf); its direct helper fetch returned 403. The arXiv footer confusingly combines 2021 and 2024 conference dates; neither is the 2018 acquisition date. University record identifies the original conference as 2021. No separate note for the repost.

**Who is behind it.** FAU, Leiden and Albstadt-Sigmaringen forensic researchers plus MSAB, a commercial forensic company. FAU used teaching funds for its purchases. Student analysts and multiple groups conducted the work; MSAB supplied one batch. This is forensic research, not a modern datacenter SSD census.

## Facts

- FAU ordered 500 low-cost promotional USB drives in August–September 2018, received September–November; other groups acquired batches too (§4.2, p.5). Purchases emphasized the "cheapest of the cheapest" market (§3.1, p.4). Original selection design. ^f1
- Of 650 included drives, 614 were analyzed and 75 held recoverable nontrivial user data (§5.1, p.6/Table 1): "75 USB drives contained non-trivial user data". Original actual recovery, not 75 prior owners or 75 distinct devices from the original equipment fleet. ^f2
- Two positive drives contained the same test pictures, which authors exclude as recycling evidence: "at least 73 out of the 650" were inferred to use recycled chips (§5.1, p.6). Original inference; 75 recovered-data drives and 73 recycling-attributed drives answer different questions. ^f3
- Recoveries included private images and speech recordings, plus system artifacts indicating prior uses such as Android, smart TVs and printers (§5.2, pp.6–7). The list includes "Source code" (p.6). Original recoveries; previous-device classes are partly inferred from artifacts, not a documented custody chain. ^f4

## Views

- Authors warn that files on supposedly new media can predate purchase, complicating forensic attribution. They expect higher-price markets may differ and explicitly leave that investigation to future work (§§5.5–6). No tested downstream criminal harm or probability for enterprise SSDs is supplied. ^v1

## Summary

This study extends the disposal problem to recycled chips embedded in new products. Imaging and file carving found user remnants on 75 of 614 analyzed promotional USB drives. Two positives appeared to reflect testing rather than prior device use, so the recycling inference differs from the recovery count.

The findings show why a new enclosure or product label does not itself prove the underlying storage was sanitized. They do not show equivalent failure rates for cloud drives, managed accelerator hardware, or high-end SSDs. Collection was mostly in 2018, with incomplete work excluded by December 2020; the 2025 arXiv upload is not a new 2025 market survey.

## Key numbers

- 650 included; 614 analyzed; 75 data-positive; at least 73 recycling-inferred (p.6).
- FAU 500 ordered in 2018; a separate incompletely analyzed 600-drive Albstadt collection was excluded (§4.2).

## Methods and limits

Forensic images, hashing, multiple file carvers and manual false-positive removal. Excluded/missing images and failed devices change the denominator; suppliers are clustered. No known date for original equipment disposal, no measured disposal-to-recovery delay, and no verified resulting misuse.
