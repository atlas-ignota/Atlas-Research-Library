---
type: "source"
kind: "paper"
title: "Understanding the Impacts of Time Synchronization and Network Issues on Protection in Digital Secondary Systems"
author: ["Shrestha, Arun","Silveira, Mauricio","Yellajosula, Jaya","Mutha, Sathish Kumar"]
issued: "2021"
publisher: "PAC World Global Conference / Schweitzer Engineering Laboratories"
link: "https://cdn.selinc.com/assets/Literature/Publications/Technical%20Papers/7033_UnderstandingImpacts_AS_20210715_Web.pdf"
accessed: "2026-10-17"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid protection redundancy and common-cause dependencies"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Understanding the Impacts of Time Synchronization and Network Issues on Protection in Digital Secondary Systems

**Provenance.** Read the SEL conference paper, especially pp.1–3 and §IV-A, pp.8–9. Cover identifies the August 31–September 1, 2021 PAC World Global Conference.

**Who is behind it.** SEL engineers. The paper compares IEC 61850 process-bus systems with point-to-point digital secondary designs sold by SEL; this commercial interest matters to its architectural preference.

## Facts

- In its traditional-substation comparison, "an absolute time source is not required" for local protection (§IV-A, p.8). As of 2021; engineering description, with timing still used for event records. ^f1
- The mixed-vendor test disconnected the PTP clock's GPS antenna; mismatched synchronization-state handling led to "selective disabling of protection functions" using one merging unit's samples (§IV-A, p.9). As of 2021; original laboratory result, not a utility incident. ^f2
- The prose identifies a maximum of "28.36 hours" within 1 μs for the best clock in its selected comparison (§IV-A, p.8). As of 2021; device-specification comparison, not measured whole-substation holdover or a fleet maximum. ^f3

## Views

- Shrestha and colleagues recommend redundant clocks and interoperability testing; they also present point-to-point sample alignment as reducing external-clock dependence (§IV-A and conclusions). These are vendor recommendations, not mandatory grid rules. ^v1

## Summary

The paper distinguishes UTC accuracy from sharing a sufficiently common local time. An IEC 61850 sampled-values protection system must align measurements from its merging units. Loss of satellite reception can leave a local grandmaster running, yet devices may label and consume its time differently.

The most relevant experiment uses merging units from two vendors with an SV-subscriber relay and a PTP grandmaster. After the antenna is removed, the relay and one merging unit switch their synchronization indication from global to local/grandmaster identity. The other unit retains the global indication. The subscriber rejects that unit's stream and disables protection that requires it. This is a tested failure of interoperable state handling during loss of reference; it is not a demonstrated false breaker trip.

A clock comparison illustrates the spread in nominal holdover, but its selected products and specifications do not reveal installed prevalence. The paper's separate network-congestion tests should not be attributed to GPS loss.

## Key numbers

- The selected clock comparison's longest stated interval within 1 μs is 28.36 hours (§IV-A prose, p.8). No other Table IX row is transcribed here; extracted table alignment was not visually verified.

## Methods and limits

Laboratory mixed-vendor process-bus test; identities and field prevalence are not established. Protection can continue in a common local timing domain in compatible designs; this example does not establish that all IEC 61850 schemes block when GNSS is absent.
