---
type: source
kind: paper
title: "Cloudy with a Chance of Cyberattacks: Dangling Resources Abuse on Cloud Platforms"
author:
  - Frieß, Jens
  - Gattermayer, Tobias
  - Gelernter, Nethanel
  - Schulmann, Haya
  - Waidner, Michael
issued: 2024-03-28
publisher: arXiv
link: http://arxiv.org/abs/2403.19368
arxiv: "2403.19368"
accessed: 2026-11-06
license: No reuse licence or restrictive notice located in inspected proceedings PDF; open official USENIX edition.
tier: 2
areas:
  - AI infrastructure security
  - Cyber and infrastructure resilience
topics: ["Abuse reporting and provider response"]
found-by: codex-1
written-by: gpt-6
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Cloudy with a Chance of Cyberattacks: Dangling Resources Abuse on Cloud Platforms

## Provenance

Official NSDI 2024 proceedings PDF, found in the dot draft and read for methods, abuse counts and duration definition. The verified arXiv record identifies the same work, first submitted 28 March 2024. Read proceedings edition: https://www.usenix.org/system/files/nsdi24-friess.pdf. No affected resource, credential or endpoint was tested.

Read edition: [https://www.usenix.org/system/files/nsdi24-friess.pdf](https://www.usenix.org/system/files/nsdi24-friess.pdf).

## Who is behind it

ATHENE, TU Darmstadt, Fraunhofer SIT, Goethe University and IONIX. Funded by German federal/state ATHENE support and DFG SFB1119 (p.1988). IONIX security-vendor participation is relevant; reported measurements are authors’ own observational study.

## Facts

- Monitoring from January 2020 samples a selected cloud-pointing FQDN dataset on a "weekly basis", growing from 1,508,273 to 3,101,992 records over three years. The sampled sectors/popular domains do not represent all retired cloud resources. (p.1978; 3.1, p.1980). As of 2024; original author research/account. ^f1
- Section 3.2 reports 17,698 "unique, abused FQDNs" and 218 TLDs, while the abstract gives 20,904 hijacked-resource instances and the introduction 219 TLDs. These denominators/counts are not reconciled here. (3.2, p.1981; abstract p.1977; introduction p.1978). As of 2024; original author research/account. ^f2
- More than one-third of measured abuse intervals exceed "65 days". Duration runs from first abuse-classified HTML to a corrective owner DNS-record timestamp, limited by weekly sampling; it does not measure complete cleanup or exact release-to-reassignment time. (4.4 Abuse Duration, p.1983). As of 2024; original author research/account. ^f3
- Authors say over 300 notified organizations "confirmed the abuse". The inspected study gives no quantified post-notification cleanup, revocation or recurrence-free rate. (3.2, p.1981). As of 2024; original author research/account. ^f4

## Views

- Frieß and colleagues recommend purging dangling DNS records and reducing reusable-name exposure, alongside monitoring. These are proposed interventions, not experimentally established correction rates; selection and content-classification bias also limit prevalence inference. ^v1

## Summary

The study follows dangling DNS references to cloud resources and identifies actual attacker reuse through repeated content collection and classification. Its dataset is assembled from selected government, major-company, university and popular-domain records, then monitored weekly for more than three years. This supports an observational account of abuse on that dataset rather than a random estimate of all cloud-resource retirement failures.

The paper gives different resource-count units: 17,698 unique abused FQDNs in the methods/results versus 20,904 hijacked-resource instances in the abstract; TLD totals also differ (§3.2 and abstract/introduction). These figures are retained separately. More than one-third of measured abuse intervals exceed 65 days, but the start is first recognized abusive content and the endpoint is owner DNS correction (§4.4). Sampling cadence and the endpoint definition prevent interpreting this as exact takeover latency or verified comprehensive cleanup.

Authors report abuse confirmations from over 300 notified organizations (§3.2). The source does not give a post-notification closure denominator or an independently verified revocation/recurrence-free result. Proposed DNS and resource-name defenses therefore remain recommendations in this account, distinct from the observed existence and persistence of abuse.

## Key numbers

- 1,508,273 to 3,101,992 monitored records over three years (p.1978).
- 17,698 unique abused FQDNs (§3.2) versus 20,904 hijacked instances (abstract); more than one-third measured intervals exceed 65 days (§4.4).

## Methods and limits

- Selected sectors/popularity lists and content-based classification limit prevalence and timing precision.
- DNS correction does not prove revoked credentials, eliminated traffic dependencies or comprehensive resource retirement.
