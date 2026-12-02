---
type: source
kind: paper
title: "Measuring the Leakage and Exploitability of Authentication Secrets in Super-apps: The WeChat Case"
author:
  - Baskaran, Supraja
  - Zhao, Lianying
  - Mannan, Mohammad
  - Youssef, Amr
issued: 2023-10-16
publisher: Proceedings of the 26th International Symposium on Research in Attacks, Intrusions and Defenses
link: http://dx.doi.org/10.1145/3607199.3607236
doi: 10.1145/3607199.3607236
arxiv: "2307.09317"
accessed: 2026-11-05
tier: 2
areas:
  - AI infrastructure security
topics: ["Credential revocation and session survival"]
found-by: codex-1
written-by: gpt-6
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Measuring the Leakage and Exploitability of Authentication Secrets in Super-apps: The WeChat Case

## Provenance

RAID 2023 paper supplied by dot escher. Read temporal comparisons in §5.3, original PDF pp. 9–10, and first-page reuse notice. DOI metadata matches the read work; arXiv is another version, not independently read.

## Who is behind it

Supraja Baskaran, Mohammad Mannan and Amr Youssef list Concordia University; Lianying Zhao lists Carleton (printed Carlton in the PDF). The researchers performed their own historic credential-validity tests. No app, credential or production endpoint was accessed during this import.

## Versions and related records

- Read source: https://users.encs.concordia.ca/~mmannan/publications/Wechat-auth-RAID23.pdf.
- DOI: https://doi.org/10.1145/3607199.3607236.
- arXiv record: https://arxiv.org/abs/2307.09317.

## Facts

- Researchers revisited 100 randomly selected previously vulnerable mini-apps on January 24 and March 6, 2023. Four removed secrets from current source, yet old secrets remained "still valid" (§5.3, PDF p.9). Source cleanup did not revoke authority. As of revisits 2023-01-24 and 2023-03-06; wider retests March/July 2023. Original measurement study; no current secret validity is inferred. ^f1
- Nine removed source secrets and old credentials became invalid; overall 90/100 remained vulnerable, unchanged across both revisits (§5.3). Quote: "remained the same". Selected vulnerable cohort, not platform prevalence. As of revisits 2023-01-24 and 2023-03-06; wider retests March/July 2023. Original measurement study; no current secret validity is inferred. ^f2
- March 2023 retesting found 36,293/36,425 old secrets remained valid. July reports 18,332 and "valid secrets to 16.5%" (§5.3, PDF pp. 9–10). The apparently different denominators prevent treating the percentages as directly comparable remediation rates. As of revisits 2023-01-24 and 2023-03-06; wider retests March/July 2023. Original measurement study; no current secret validity is inferred. ^f3
- Researchers confirmed newly submitted hard-coded secrets were rejected, but this did not establish legacy cleanup (§5.3). Quote: "rejected during the audit phase". As of revisits 2023-01-24 and 2023-03-06; wider retests March/July 2023. Original measurement study; no current secret validity is inferred. ^f4

## Views

- The researchers distinguish new-submission enforcement from legacy mini-app remediation (§5.3): rejecting their newly submitted test app did not establish that old published apps had rotated their secrets. This is a historical measurement conclusion rather than a claim about today's platform. ^v1

## Summary

The paper studies authentication-secret leakage in mini-app ecosystems. Its temporal comparison revisits 100 randomly selected WeChat mini-apps that had previously exposed valid secrets. The researchers obtain current versions in January and March 2023. Four apps have removed the secret from visible source while the old value still generates an access token; nine have removed source secrets and the old values are invalid. Overall, 90 of the selected 100 remain vulnerable, with the same results at both revisits. This is a selected vulnerable cohort, not an estimate that 90% of all mini-apps are vulnerable.

A broader March retest finds valid old secrets for 36,293 of 36,425 previously identified apps. July results give 18,332 and 16.5%, apparently using a different denominator. Those percentages therefore cannot be compared directly as a remediation rate. The page break and running header interrupt the phrase about July percentages; the note quotes a contiguous excerpt instead.

The researchers also verify rejection of a newly submitted app containing a hard-coded secret. New-publication checks and removal of current source copies are thus different from revoking already exposed authentication authority. Credential validity establishes token acquisition in the study's tests, without proving every downstream operation, real attacker exploitation or current exposure.

## Key numbers

- 100-app previously vulnerable sample: 4 source removals with old secrets still valid; 9 removals with old secrets invalid; 90/100 still vulnerable (§5.3, PDF p. 9).
- March 2023: 36,293/36,425 old secrets valid; July: 18,332 and 16.5%, denominator apparently different (§5.3, PDF pp. 9–10).

## Methods and limits

Selected vulnerable sample and historical tests do not measure platform-wide/current prevalence. Token acquisition does not establish every downstream operation or actual exploitation. Full text unavailable for the read edition: its first-page notice says redistribution "requires prior specific permission and/or a fee" No open reuse licence from another edition was verified.
