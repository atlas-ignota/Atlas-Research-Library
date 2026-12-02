---
type: "source"
kind: "report"
title: "Detecting Early Worm Propagation through Packet Matching"
author: ["Chen, Xuan","Heidemann, John"]
issued: "2004"
publisher: "USC/Information Sciences Institute"
report-number: "ISI-TR-2004-585"
link: "https://ant.isi.edu/~johnh/PAPERS/Chen04a.pdf"
bib: "page"
retracted: false
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Botnet and malware takedowns"]
found-by: "codex-2"
written-by: "gpt-6"
status: "unreviewed"
standing: "noncanonical"
---

# Detecting Early Worm Propagation through Packet Matching

## Provenance
Primary DEWP technical report located through worm-detection citation searches. Read the [author PDF](https://ant.isi.edu/~johnh/PAPERS/Chen04a.pdf), particularly §§3–6; author [bibliography page](https://ant.isi.edu/~johnh/PAPERS/Chen04b.html) verifies identity, date and report number. No DOI or arXiv ID appears on that record. The PDF is the February 2004 report, not a measured modern cloud deployment.

## Who is behind it
USC Information Sciences Institute researchers develop and evaluate their own router design. The report acknowledges DARPA support via SPAWAR and NSF's CONSER project. Relevant networking expertise; its quantitative findings are simulation results and trace playback, not an independently deployed defense.

## Facts
- Fully deployed DEWP with one-second checking detects a simulated random-scanning worm in "4.8 seconds", with median one infected host (§6.2, p.7). Detection delay starts at the first probe entering the protected network (§6.1). Original February 2004 simulation; not time since the global outbreak began. ^f1
- For locally scanning worms, mean detection remains roughly 4–5 seconds, but final vulnerable-host infection rises from 9% at a 0.0625-second checking interval to "100%" at one second (§6.4/Figure 10, pp.9–11). Access-router-only protection allows every vulnerable local host to be compromised within ten seconds (§6.3, p.9). Original 2004 simulation: similar alarms coexist with very different containment outcomes. ^f2
- The false-positive check uses "three one-hour" background traces from a USC/ISI 100 Mbps link on August 21, 2002; synthetic worm traffic is added (§6.6, p.10). No false positives were observed with both detection stages and the reported default threshold. More sensitive settings flag legitimate Web/DNS and FTP traffic. Original 2004 replay experiment; three hours do not establish a universally negligible FPR. ^f3
- The simulation explicitly says "ignore the notiﬁcation delay" among routers (§4, p.4). It also does not model the removal/cure function for infected hosts (§6.1, p.7). Original February 2004 design assumptions; results concern preventing infections through filtering, not eradicating already infected copies. ^f4

## Views
- Chen and Heidemann recommend broad placement and very short reaction intervals for local-scanning worms (§§6.3–6.4). The recommendation follows the topology sensitivity of their simulation; they call for real mixed-traffic and deployed tests (§6.6). No confidence is assigned for generalization to real ISPs. ^v1

## Summary
DEWP matches destination ports on incoming and outgoing traffic, then looks for rapid growth in distinct outbound destinations. It filters traffic to the inferred worm port and assumes routers can distribute the alert. The simulation combines packet-level behavior inside a protected network with an aggregate model of the wider Internet.

Random scans usually leave the local network, so edge filtering protects most local hosts. Local scans find nearby targets quickly and can overwhelm a deployment that has approximately the same reported detection delay. The interval between internal checks and the detector's network placement both change the number of offspring that escape.

The favorable false-alarm observation has limited exposure and known parameter sensitivity. Blocking an implicated destination port may also interrupt legitimate service even when worm detection is correct. The assumed instantaneous alert distribution further favors containment. This is a concrete historical example of testing detection against a propagation clock, but it supplies no rogue-AI deadline, modern authorization procedure, or verified survivor count.

## Key numbers
- Random scanning: 4.8 s detection, median one infection at full deployment and T=1 s (§6.2; f1).
- Local scanning: 9% versus 100% infected as T changes from 0.0625 s to 1 s, with similar 4–5 s alarm means (Figure 10; f2).
- False-alarm baseline: three one-hour traces; no observed false positives at default threshold (§6.6; f3).

## Methods and limits
Hybrid simulation with selected topology, vulnerable-host proportion and scan policy; no real worm/background trace available. Does not model active adaptive attackers, investigation, router-notification delay, cleaning, independent inference or verified extinction. The text uses δ for the threshold in §4 but β in §6.6; no attempt made to silently reconcile this notation.
