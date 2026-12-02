---
type: source
kind: paper
title: "Release the Hounds! Automated Inference and Empirical Security Evaluation of Field-Deployed PLCs Using Active Network Data"
author: ["Pickren, Ryan", "Chhotaray, Animesh", "Li, Frank", "Zonouz, Saman", "Beyah, Raheem"]
issued: 2024-12-02
publisher: "Proceedings of the 2024 on ACM SIGSAC Conference on Computer and Communications Security"
link: "http://dx.doi.org/10.1145/3658644.3690195"
doi: "10.1145/3658644.3690195"
accessed: 2026-10-14
license: "https://creativecommons.org/licenses/by-nc/4.0/"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Exposed industrial devices and owner notification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Release the Hounds! Automated Inference and Empirical Security Evaluation of Field-Deployed PLCs Using Active Network Data

**Provenance.** Primary CCS 2024 paper, found while following PLC owner-notification research forward from Sasaki 2022. Read the author-hosted 19-page proceedings PDF, particularly §§4–6 and the validation appendices. DOI metadata and retraction status came from `bib` on 2026-10-14. The helper gives the issue date above; the PDF separately dates the conference October 14–18, 2024. Full text: Release the Hounds - PLC discovery and one-month notification outcomes - Full text.

**Who is behind it.** Five Georgia Tech researchers in computer security, industrial control security and Internet measurement. They evaluate their own discovery system, PLCHound, and their own outreach; no independent notification evaluation. Georgia Tech's Office of Information Technology conducted the emails, and the researchers co-authored an advisory with WAGO. Their aim is broader and more accurate discovery of exposed industrial assets. Funding was not stated in the read PDF. Institutional and vendor involvement may improve notification credibility but does not establish owner receipt or causation.

## Facts

- At a follow-up scan, "34.3% of the contacted IP addresses no longer exposed a PLC device." (§6.2, PDF p. 13). Original campaign result, as of this 2024 paper; notification dates and the raw number of contacted addresses are not supplied. The unit is contacted public IP addresses and the endpoint is PLC exposure disappearing, not verified firmware repair. ^f1
- The scan occurred "one month after the outreach" (§6.2, PDF p. 13). Original timing statement, as of the paper; this is not an exact 30-day clock from confirmed responsible-owner receipt. No 90-day outcome is reported. ^f2
- Contact information came from "IPInfo" and disclosure emails were sent through the local Office of Information Technology (§6.2, PDF p. 13). Original method, as of the paper; no delivery, acknowledgement or responsible-owner reach rate is reported. ^f3
- One WAGO discovery run found "7,042" currently online hosts (§5.2, PDF p. 9). Original discovery result, as of the paper. Section 4, PDF p. 5, defines hosts as public-IP middleboxes; multiple PLCs can sit behind one address. This discovery count is not stated to be the notification denominator. ^f4
- The authors report a lower-bound true-positive rate of "98.67%" for the WAGO discovery dataset (§5.2, PDF p. 9; Appendix C, PDF pp. 16–18). Original evaluation, as of the paper: 94 of 7,042 hosts remain inconclusive after examining suspicious queries and hosts. This evaluates discovery precision, not follow-up sensitivity or repair verification. ^f5
- "95.88%" of identified WAGO PLCs exposed HTTP or HTTPS, which the authors classify as enabling the listed WAGO vulnerabilities (§5.3, PDF p. 11; Table 2, PDF p. 12). Original exposure analysis, as of the paper; vulnerability status is inferred from services and product assumptions rather than exploitation of each live controller. It is not a figure for all vendors or all installed PLCs. ^f6

## Views

- Pickren and colleagues argue that cross-protocol signatures reveal vulnerable devices missed by searches confined to traditional ICS ports. Their reasoning is that modern PLCs expose web, SSH and other IT services, often on nonstandard ports (§§2.2, 5.3). They present discovery experiments but do not quantify recall against a complete ground truth. ^v1
- The authors interpret post-outreach disappearance as encouraging but explicitly cannot definitively attribute end-user actions to the notifications (§6.2). They provide no confidence interval or controlled treatment effect for the 34.3% result. ^v2
- The authors recommend modern network isolation covering all PLC-originating services rather than relying on blocked ICS ports (§5.3). Their evidence supports the existence of overlooked exposures; they do not test a deployed defensive architecture or its maintenance burden. ^v3

## Summary

PLCHound expands simple device searches into signatures covering multiple network protocols, configurations and firmware generations. The evaluated implementation queries Censys's already collected scan data. It extracts useful phrases, clusters and filters banners, then synthesizes further queries. This can reveal a PLC through its administrative web interface even when an industrial protocol is blocked. The WAGO evaluation found 7,042 online hosts with the initial EIP seed, and later seed experiments produced slightly different populations. Public IP addresses can represent more than one controller, so these are not an inventory of individually identified physical PLCs.

The notification result is the closest PLC-specific one-month endpoint found in this research pass. The researchers collected contacts with IPInfo and arranged a large email campaign through Georgia Tech OIT. A scan one month afterward no longer detected a PLC at 34.3% of contacted addresses. The publication does not disclose the raw notification denominator, the outreach dates, how many messages were delivered, or how many reached a responsible operator. Its discovery population therefore cannot safely be substituted for the contacted population.

The endpoint also differs from a repaired device. A controller could have been isolated, moved to another IP address, switched off, or made undetectable while still exposing nondescript services. Section 6.1 acknowledges that these services can evade PLCHound. There is no untreated comparison group, and the authors acknowledge that they cannot attribute actions to their campaign. Consequently, 34.3% is an observed address-level exposure reduction after outreach, not the fraction of vulnerable PLCs fixed within 30 days of their owners being told. The paper reports no 90-day outcome, device-level firmware verification or sustained-remediation measure. It provides a useful benchmark for a future evaluation that adds confirmed receipt, persistent device identity and explicit protection checks.

## Key numbers

- 34.3% of contacted addresses no longer exposed a PLC one month after outreach (§6.2, PDF p. 13; f1–f3). Raw contacted count and uncertainty interval absent.
- 7,042 hosts in the main WAGO discovery run (§5.2, PDF p. 9; f4), distinct from an unspecified notification population.
- 98.67% reported lower-bound WAGO true-positive rate; 94 inconclusive hosts (§5.2 and Appendix C; f5).
- 95.88% HTTP/HTTPS exposure in the identified WAGO population (§5.3 and Table 2; f6), not a verified post-notification repair rate.

## Methods and limits

- This is a discovery-system evaluation with an outreach paragraph, not a randomized notification trial or survival analysis.
- Censys caching and scan frequency affect apparent populations (§5.2, PDF p. 10). No specific notification follow-up scan schedule, IP-churn correction, receipt clock, or long-term reappearance test is described in §6.2.
- Multiple PLCs and PLC-adjacent devices can share a host; §6.1 includes add-ons and local HMIs and does not automatically exclude honeypots.
- A negative signature match cannot prove all PLC services are inaccessible. The method misses devices exposing only generic banners (§6.1, PDF p. 12).
- Discovery precision is a different quantity from remediation validity. Do not treat the 98.67% accuracy claim as validation of the 34.3% endpoint.

## Versions

[Author-hosted proceedings PDF](https://faculty.cc.gatech.edu/~frankli/papers/PLCHound_CCS24.pdf). The PDF links an [extended-version page](https://ryanpickren.com/plchound), which could not be retrieved in this pass; no separate note was created. A later university news account is not a new outcome cohort.
