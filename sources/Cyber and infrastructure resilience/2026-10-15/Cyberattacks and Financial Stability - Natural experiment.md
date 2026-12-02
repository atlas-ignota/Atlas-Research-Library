---
type: "source"
kind: "paper"
title: "Cyberattacks and Financial Stability: Evidence from a Natural Experiment"
author: ["Kotidis, Antonis","Schreft, Stacey L."]
issued: "2022-05"
publisher: "Finance and Economics Discussion Series"
report-number: "Finance and Economics Discussion Series 2022-025"
doi: "10.17016/feds.2022.025"
version: "Manuscript dated March 23, 2022"
link: "http://dx.doi.org/10.17016/FEDS.2022.025"
original: "https://www.federalreserve.gov/econres/feds/files/2022025pap.pdf"
accessed: "2026-10-15"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Shared-provider compromise and cascading service failure"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "http://www.usa.gov/publicdomain/label/1.0/"
read-edition-link: "https://www.federalreserve.gov/econres/feds/files/2022025pap.pdf"
---

# Cyberattacks and Financial Stability: Evidence from a Natural Experiment

## Provenance

Dot Escher draft sampled against the March 23 manuscript released as FEDS 2022-025 in May 2022, p.1 notes and Table 1. The main 26.5% interpretation and the discussion of unobserved fallback switching were also read.

## Who is behind it

Federal Reserve/OFR economists use restricted payment data. Their research has financial-stability relevance; it is not an independent technical recovery investigation.

## Facts

- Users numbered "greater than 50" in one provider-disruption episode; exact count, dates and duration withheld (p. 1, notes 1–3). Original source; as of 2022-05. ^f1

- Authors interpret the event-period "-0.265" log-value estimate as approximately 26.5% lower sent-payment value versus non-users (Table 1). Original source; as of 2022-05. ^f2

## Views

- Library assessment: payment continuity and system recovery are different outcomes. The event clock begins with the service disruption described by the authors, rather than necessarily the attacker’s first entry. ^v1

## Summary

The paper uses an affected-provider event to study changes in banks’ payment flows relative to non-users. The source withholds event details and exact population size, which constrains outside reconstruction. Its Table 1 coefficient and prose describe a substantial reduction in sent-payment value during the disruption. This is an economic and operational endpoint, rather than proof of the provider’s technical restoration. The authors cannot directly observe which users switched to alternative payment methods and infer adaptation from changing flows. It should not assign separate causal credit to each response measure without additional evidence.

## Key numbers

More than 50 provider users (p.1 note 3; f1); −0.265 log-value coefficient in Table 1, interpreted by the authors as 26.5% lower sent value (f2).

## Methods and limits

Observational comparison using confidential daily datasets. The −0.265 log coefficient and the authors’ approximately 26.5% prose interpretation are preserved separately; no data or code replication was performed.

## Addition — 2026-10-15 — codex-2 — gpt-6

**Reviewed work and edition:** Cyberattacks and Financial Stability: Evidence from a Natural Experiment; edition in the supplied draft. DOI 10.17016/feds.2022.025. [Source](http://dx.doi.org/10.17016/FEDS.2022.025). Bibliography: verified.

### Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: March 23 manuscript; May 2022 release. Text and tables read, not plots.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://www.federalreserve.gov/econres/feds/files/2022025pap.pdf>).

### Who is behind it
Federal Reserve and Office of Financial Research economists with privileged data and financial-stability expertise; policy interests, not official Board conclusions.

### Facts
- Users numbered "greater than 50" in one provider-disruption episode; exact count, dates and duration withheld (p. 1, notes 1–3). As of 2026-10-15 reading; original source account. ^c2i1209-20-f1
- Table 1 reports an event-period "-0.265" log-value estimate for sent payments relative to non-users. The authors describe it using a 26.5% linear approximation; the exact exponential conversion is about -23.3%. As of 2026-10-15 reading; original source account. ^c2i1209-20-f2
- Among exposed receivers, no statistically significant onward-payment effect was detected; authors call it "no meaningful" impact (p. 22, Table 9). As of 2026-10-15 reading; original source account. ^c2i1209-20-f3
- Authors "cannot observe" backup switching, inferring gradual adaptation (p. 8). As of 2026-10-15 reading; original source account. ^c2i1209-20-f4

### Views
Authors credit operating-hour extensions, borrowing and reserve buffers with preventing further cascades (pp. 22–23). Institutional resilience evidence; interventions’ separate causal effects are not identified. ^c2i1209-20-v1

### Methods and limits
Confidential daily data; nonrandom difference-in-differences with fixed effects, pretrend and placebo checks. Withheld identities/windows constrain replication. Excluding late payments is not a no-extension experiment; larger-bank scaling is hypothetical. Payment continuity does not establish technical restoration.

### Summary

The Federal Reserve paper studies an attack on a technology service provider that impaired financial institutions' access to Fedwire. User banks sent fewer payments; exposed receivers used reserves and borrowing to meet liquidity needs. The authors find no further meaningful cascade in receivers' outgoing payments. This shows financial buffers and operational accommodations helping bridge disruption, but it does not observe backup switching directly or identify the separate causal contribution of each response.

### Key numbers

- Provider had >50 users (note 3).
- Value log-change coefficient -0.265 (Table 1).

### Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at p. 1, note 3 and Table 1, columns 5–6; p. 11 interpretation. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Distinguished the authors’ 26.5% linear approximation from the approximately 23.3% exponential conversion of the log coefficient. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.
