---
type: "source"
kind: "paper"
title: "Revocation Statuses on the Internet"
author: ["Korzhitskii, Nikita","Carlsson, Niklas"]
issued: "2021-02-08"
publisher: "arXiv"
container-title: "arXiv; paper presented at PAM 2021"
doi: "10.48550/arXiv.2102.04288"
arxiv: "2102.04288"
page: "1–9"
link: "http://arxiv.org/abs/2102.04288"
edition: "arXiv v3 author edition; not the publisher's proceedings text"
accessed: "2026-10-15"
tier: 1
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
read-edition-link: "https://arxiv.org/abs/2102.04288v3"
---

# Revocation Statuses on the Internet

## Provenance

Dot Escher draft sampled against arXiv v3 (April 7, 2022), §§3–4 and Table 1. Registry metadata describes the February 8, 2021 first submission. PAM 2021 is a related published edition; it was not substituted for the read PDF.

## Who is behind it

Linköping University researchers report their own OCSP measurements. Their historical cohort is not a test of every current browser or CA.

## Facts

- Researchers followed 1,077,390 revoked certificates, including 773,128 mass-revoked by Let’s Encrypt, for a nominal "100 days" (§§3–4.1, Table 1, pp.2–3). Original source; as of 2021-02-08. ^f1

- All sampled Let’s Encrypt revocation statuses changed "within 3 days" after expiry; nine of 26 other CAs almost always retained revoked status throughout follow-up (§4.2, pp.4–5). Original source; as of 2021-02-08. ^f2

## Views

- Library assessment: independent incident verification benefits from retaining contemporaneous status evidence. Live queries alone may be insufficient for later reconstruction. ^v1

## Summary

The study tracks whether revocation status remains observable after certificate expiry. Some authorities drop it quickly, while others preserve it for much longer. This affects retrospective accountability: a later query may not reproduce the evidence a responder saw at the time. Expired certificates no longer need the same forward-use validation, so a disappearing revocation entry should not be interpreted as restored authority. Sampling cadence, selected expiry cohorts and changes after publication limit a claim of completeness or current universal behavior.

## Key numbers

1,077,390 revoked certificates, including 773,128 mass-revoked Let’s Encrypt certificates (Table 1; f1); sampled Let’s Encrypt statuses changed within three days of expiry (§4.2; f2).

## Methods and limits

2020 expiry cohort, nominal twelve-hour queries and 100-day follow-up; the source describes interruptions and slower sampling. No current client-enforcement trial was verified.
