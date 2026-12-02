---
type: "source"
kind: "report"
title: "FBI Warns of Scammers Impersonating the IC3"
author: ["Federal Bureau of Investigation"]
issued: "2026-07-20"
publisher: "FBI Internet Crime Complaint Center"
link: "https://www.ic3.gov/PSA/2026/PSA260720"
report-number: "I-072026-PSA"
accessed: "2026-10-12"
tier: 2
areas: ["AI security and control"]
topics: ["Compromised incident-response channels and identity trust"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# FBI Warns of Scammers Impersonating the IC3

**Provenance.** Main/delegated readers checked the original FBI alert. It identifies itself as an update to [April 18, 2025 alert](https://www.ic3.gov/PSA/2025/PSA250418); earlier edition not read.

**Who is behind it.** Government complaint-collection agency reporting fraud patterns. Unnamed complainants; no incident count or independent video analysis published.

## Facts

- After a victim announces an intended FBI report, a fake agent contacts them and sends "a link to update the submitted IC3 report" (How the Scam Works, Scheme 1; July 2026). Original complaint-derived pattern, not proof that the genuine complaint system was breached. ^f1
- A separately described variant uses "AI-generated videos depicting a senior FBI leader" to direct complaints to a spoofed site (Scheme 2; July 20, 2026). Original agency account; do not combine the two variants into one victim's story. ^f2

## Views

- FBI recommends directly reaching the genuine government site and verifying its address; warns that IC3 has no social-media presence (Tips to Protect Yourself). Guidance, no reported takedown or adoption outcome. ^v1

## Summary

The alert describes interference with reporting and recovery after a fraud victim begins to seek help. One variant substitutes a fake agent and reporting link. Another uses synthetic senior-official video to promote a spoofed complaint site. Neither establishes compromise of the genuine FBI channel.

**Library inference.** Incident response extends beyond a corporate war room. Victims must also decide which external institutions and recovery services to trust. An attacker can exploit that transition by presenting apparent official authority just when the victim is attempting to leave the original fraud.

This is a closer analogue to response deception than a generic payment-fraud story because the claimed role is part of the recovery and reporting process. It remains a different setting from enterprise cyber containment. The victims are individuals, the objective is revictimization and the advisory does not describe an organization surrendering a containment decision to a synthetic executive.

The separate variants are important. Temporal targeting after an announced complaint shows one kind of response awareness. A deepfake official promoting a false site shows another kind of authority forgery. The source does not prove that the same attacker combined both against the same person, or that the fake official appeared interactively.

This supports extending channel-verification exercises to external responders and complaint portals. Measuring whether victims reach the intended institution would be more informative than measuring whether they can visually spot a fake. That proposed evaluation is an inference, not an effectiveness finding in the alert.

## Key numbers

- Two separately described variants, not two quantified cases; no denominator or loss estimate.

## Methods and limits

Complaint-derived advisory, with broad explanatory text. No proof of genuine-system intrusion, enterprise IR impersonation or a real-time synthetic call.
