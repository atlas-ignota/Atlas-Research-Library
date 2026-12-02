---
type: source
kind: standard
title: "Device Blocking and Data Sharing Recommended Practice, Version 3.0"
author: ["GSM Association"]
issued: 2026-04-23
publisher: "GSMA"
link: "https://devicecheck.gsma.com/fs45/FS.45_v3.0"
report-number: "FS.45, Version 3.0"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Product recalls and safety-stop implementation"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Device Blocking and Data Sharing Recommended Practice, Version 3.0

**Provenance.** Publicly accessible original GSMA recommended practice; found through stolen-device blacklist searches and read relevant pp.1,3–10. Full text not copied: p.1 says "Access to and distribution of this document is restricted to the persons permitted by the security classification." It also restricts onward disclosure without approval, despite its “Non-Confidential” classification.

**Who is behind it.** Mobile-industry association operating the Device Registry and representing operators and ecosystem businesses. It describes preferred conduct and its own service architecture. It explicitly says these provisions are not legally binding (p.3); “shall” does not establish actual implementation or legal force.

## Facts

- IMEI blocking is network access control: "Blocking does not extend to other networks and technologies, such as Wi-Fi" (§1.2, p.4). As of 2026-04-23; original technical scope. Remote locate/lock/wipe is expressly outside this document. ^f1
- Operators authenticate the reporting subscriber and verify the IMEI against legitimate traffic "within 30 days of the report" (§5.9, p.8); a report is accepted "without requiring a police report" (§5.8). As of the 2026 practice; original recommended process, not measured compliance. ^f2
- Local insertion is targeted "within one hour" (§5.11, p.8); entries remain at least three years unless recovery is reported (§5.13). As of the recommendation; targets and retention policy, not observed latency or actual disable counts. ^f3
- Shared blocking should not be used "to gain commercial advantage or inflict damage to any other party" or "to resolve commercial disputes" (§6.8, p.9). As of the recommendation; original explicit anti-abuse rule. ^f4
- Removal authority stays with the contributor: "only that CNO can remove that entry" (§6.15, p.9). If several contributors flag an IMEI, all must remove their respective records before it clears. As of 2026-04-23; original described registry authority. ^f5
- Imported records may be rejected for evidence of "error", "malicious intent", or suspected duplication (§6.12, p.9). Escalation for another contributor's error is reserved for "exceptional circumstances" (§6.16). As of the practice; original safeguard/appeal design, not its success rate. ^f6

## Views

- GSMA favors consistent broad inter-operator data sharing, timely updates and treating lost/stolen reports alike. Its deterrence argument depends on making devices worthless in resale markets; no outcome study is supplied here. ^v1

## Summary

FS.45 describes a distributed administrative enforcement mechanism. A network operator checks a device identity against its equipment registry and denies cellular access if it is blocked. Contributions can flow through GSMA's global registry to other participating operators. This is narrower than rendering all device functions unusable: Wi-Fi remains outside the mechanism, and separate device-level remote lock/wipe systems are not specified.

The recommended process accepts subscriber loss/theft reports without a police report, but calls for identity authentication, comparison with legitimate subscriber traffic in the previous thirty days and checks for duplicate IMEIs that could affect innocent users. It sets a one-hour local insertion target, hourly exchanges with the global registry and a one-hour local removal target after registry notification. None is an empirical guarantee.

Authority is asymmetric. Contributors add records, receiving operators enforce shared records, and only the inserting contributor can remove its own entry. Multiple outstanding records require multiple removals. An operator can escalate suspected errors by another contributor, but the default is to send the customer back to the source from which the device was acquired. The recommendations explicitly prohibit commercial-dispute and harmful blocking, and allow rejecting suspicious imported entries.

These provisions reveal recognized failure modes and proposed safeguards, not how often malicious records occur or how reliably victims regain service. GSMA makes the document nonbinding, so implementation, coverage and handling of cross-border errors require separate evidence. Its contribution is a concrete map of who can initiate, transmit, enforce and reverse denial, together with the exact limit of what cellular blocking controls.

## Key numbers

- Thirty-day traffic check, one-hour local add/remove targets, hourly global exchange; minimum three-year retention absent recovery (§§5–6).

## Methods and limits

- Nonbinding industry recommendations. No invocation volume, compliance audit, wrongful-block rate or successful-bypass series. Publication/distribution notice prevents a library full text.
