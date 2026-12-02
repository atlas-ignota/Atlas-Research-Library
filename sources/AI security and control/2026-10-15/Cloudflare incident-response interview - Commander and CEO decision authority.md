---
type: source
kind: webpage
title: "Behind the Scenes: Incident Response at Cloudflare"
author: ["Engates, John","Graham-Cumming, John"]
issued: 2023-12-08
publisher: "Cloudflare TV"
link: "https://cloudflare.tv/event/behind-the-scenes-incident-response-at-cloudflare/3vVjY0vq"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control"]
topics: ["Emergency provider interventions and customer authorization"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Behind the Scenes: Incident Response at Cloudflare

**Provenance.** Read the beginning of the beta transcript and the Log4j-response/decision passage. The page labels original airing December 8, 2023, 15:00–15:30 EST; some spoken references are older, so treat that as the displayed airing date rather than a independently verified recording date. Found while tracing who ordered free-tier WAF protection.

**Who is behind it.** Cloudflare host John Engates interviews CTO John Graham-Cumming about their employer's practices. First-person institutional account and corporate communication; transcript is marked beta and speakers are not labeled sentence by sentence.

## Facts
- Graham-Cumming describes an "on-call incident commander" who can declare an incident through chat operations; any employee can also call one (opening incident-definition exchange). As of displayed airing; original participant account of internal process. ^f1
- In the Log4j discussion, Engates attributes all-customer expansion to "Matthew making the determination" and explicitly includes "people that were on free plans" (transcript passage following the WAF-rule slides). As of displayed airing; named participant's retrospective account of the internal decision. The surrounding discussion identifies CEO Matthew Prince. ^f2

## Views
- Graham-Cumming emphasizes rapid coordination and public explanation when a shared provider's scale puts customer operations at risk. The discussion treats broad protection as a responsibility, with no quantified safety/benefit estimate or customer-consent assessment. ^v1

## Summary
This source separates incident activation from a substantive scope decision. The on-call commander and any employee can bring an event into the response process; the Log4j extension to free customers is attributed to the CEO. Those facts do not establish a formal approval matrix for every WAF rule, but they identify actual people/roles more clearly than a statement that the company responded.

The expansion changes filtering in the provider's own proxy infrastructure for existing customer traffic. It does not document individual domain-owner approvals, an executed emergency mandate or a right to log into unrelated customer machines. The interview also discusses sanitizing logs to prevent forwarding malicious payloads, underlining that provider-side handling can have downstream consequences.

This is retrospective narrative, not a signed instruction or timestamped ticket. No request-to-decision or decision-to-last-data-center interval is supplied. Its account of internal decision ownership should be combined with the contemporaneous release timeline and the separate terms template, while preserving each source's evidentiary limits.

## Key numbers
- Displayed 30-minute airing slot December 8, 2023; no Log4j fleet-propagation measurement.

## Methods and limits
Selected transcript passages, not an independent recording transcription. Beta transcript/date ambiguity; internal command permissions and customer terms were not audited. Authority to declare an incident is not evidence of unrestricted authority to alter every customer's deployment.
