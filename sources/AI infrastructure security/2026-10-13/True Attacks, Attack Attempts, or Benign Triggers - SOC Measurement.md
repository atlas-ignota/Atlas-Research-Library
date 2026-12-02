---
type: source
kind: paper
title: "True Attacks, Attack Attempts, or Benign Triggers? An Empirical Measurement of Network Alerts in a Security Operations Center"
author: ["Yang, Limin", "Chen, Zhi", "Wang, Chenkai", "Zhang, Zhenning", "Booma, Sushruth", "Cao, Phuong", "Adam, Constantin", "Withers, Alexander", "Kalbarczyk, Zbigniew", "Iyer, Ravishankar K.", "Wang, Gang"]
issued: 2024
publisher: "USENIX Association"
link: "https://www.usenix.org/conference/usenixsecurity24/presentation/yang-limin"
accessed: 2026-10-13
tier: 1
areas: ["AI infrastructure security"]
topics: ["Detection to verified stop in AI agent incidents","Cyber intrusion discovery and response-time measurements"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# True Attacks, Attack Attempts, or Benign Triggers?

**Provenance.** Academic analysis of NCSA operational records, found by a delegated empirical-response search. Parent read methods, case timeline, timing analysis, Appendix A and acknowledgments in the [author PDF](https://gangw.cs.illinois.edu/ncsa24.pdf); [publisher PDF](https://www.usenix.org/system/files/usenixsecurity24-yang-limin.pdf) is the same work. Proceedings pp.1525–1542.

**Who is behind it.** UIUC/NCSA and IBM researchers, including the studied SOC's operators. NSF, IBM–Illinois and Nokia support. Original operational research, with operator participation and single-site selection; independent of a vendor's advertised response service, but not an outside audit.

## Facts

- On November 10, 2021, “The first alert was sent at 03:44 AM” (§4, p.1529). Original network log/forensic reconstruction following a Postgres compromise at 03:42. ^f1
- At 07:11 an analyst “immediately blocked access to and from the victim host D” (same). Original reported enforcement. Subtracting the timestamps gives **3 hours 27 minutes from alert to host network isolation**; wider Postgres restrictions followed around 18:00. ^f2
- The corpus contains 115,617,526 network alerts and 227 documented successful attacks; 96 attacks have both start/discovery dates, 63 discovered the same day (§§3/5; Appendix A, p.1541, Figure 15). Quote anchor: “63/96”. Original 2002–2022 records; pre-2011 discovery delays exceeded 300 days. ^f3

## Views

- Yang and colleagues attribute delays partly to staffing and alert noise; off-hours discovery patterns support an association, not intentional attacker scheduling or a causal estimate (§§5/8). ^v1

## Summary

This is the closest retained academic source to the requested clock. Its case narrative distinguishes an automatically generated warning from an analyst recognizing the incident and enforcing a block. The interval is calculated from those two documented milestones; the authors do not present it as a service-level target or population percentile.

The observation establishes that a real compromised research host could continue interacting with the network after warnings existed. It does not establish how quickly a covert model deployment would be found. A malicious process can be quieter than the scanning behavior that made this host visible. Network isolation also has a narrower boundary than removal: it can prevent communication without demonstrating that local computation has ended or all credentials and descendants have been revoked.

The paper's larger timing analysis uses discovery and investigation completion. Those endpoints should remain separate in any synthesis. A long forensic investigation may follow successful early isolation; conversely, a closed ticket need not prove durable containment. The single illustrated isolation interval is therefore useful evidence of an actual enforcement delay, while the corpus supplies context about discovery and analyst workload. A future compute study should add process termination, scheduler release, identity rejection and a recurrence observation window to the recorded milestones.

## Key numbers

- §4, p.1529: 03:44 alert; 07:11 isolation; derived 207 minutes (^f1–^f2).
- §5, p.1530: **28** post-2016 cases with investigation timestamps; mean **53.2 days**, maximum **253 days**. These are investigation durations, not containment tails.
- Appendix A: same-day discovery 63/96; historical discovery delays over 300 days (^f3).

## Methods and limits

Zeek alerts span two periods during April 2018–July 2022; only eleven confirmed attacks overlap. Reports supply earliest compromise-associated activity, discovery and investigation end, without a general containment field. No alert-to-isolation distribution, GPU-specific sample, independent stop verification or unresolved-intrusion denominator.

## 2026-10-16 — codex-1 — gpt-6: raw alert base rates are not human misses

**Provenance.** Read primary §§6–7/Table3–4 through the parallel reader; the existing note and full text remain the canonical work. Table cells were checked against their row/column headings and accompanying prose.

### Facts

- The December2020–July2022 period contains14,429,534 alerts/578days, or "24,965" per day (Table3, p.1531). Known true-attack alerts are1,114/.01%; attempts27.37%, benign triggers48.91%, unknown23.72% (Table4/§6.2, p.1532). Original historical alert corpus, published2024. These are generator outputs, not the queue actually inspected by analysts. ^rare26-f1
- Four of eleven confirmed incidents overlapping the retained logs had no Zeek alert: "four attacks where Zeek alerts were not triggered" (§7.1, p.1536). This measures detector coverage failure, not a human triage miss. Per-alert human time was not measured in inspected results. Original historical incidents, published2024. ^rare26-f2

**Transfer limit.** Do not label99.99% of alerts false positives: failed attacks and unknown alerts are distinct. A low raw known-attack base rate and huge volume cannot establish human recall without independently labeled reviewed and unreviewed cases.
