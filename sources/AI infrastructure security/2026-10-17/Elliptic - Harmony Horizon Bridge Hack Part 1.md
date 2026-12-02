---
type: source
kind: report
title: "The Harmony Horizon Bridge Hack, Part 1: Following the Trail Through Tornado Cash and Railgun to North Korea"
author: ["Elliptic"]
issued: 2023
publisher: "Elliptic"
link: "https://www.elliptic.co/hubfs/Harmony%20Horizon%20Bridge%20Hack%20P1%20briefing%20note%20final.pdf"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Shared model custody and continuing runtime vetoes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The Harmony Horizon Bridge Hack, Part 1: Following the Trail Through Tornado Cash and Railgun to North Korea

**Provenance.** Blockchain-investigation vendor’s public report, found while checking Horizon’s signing threshold. The PDF redirects to the same path on hub.elliptic.co. Publication year appears on the cover; no exact issue date or individual byline found. One work, not separate notes for redirected copies.

**Who is behind it.** Elliptic sells blockchain analytics and screening tools. Its on-chain tracing is original vendor analysis; internal-Harmony compromise details repeat the operator. Loss and recovered-flow valuations are vendor estimates, dependent on prices and linkage heuristics. Final pages promote other Elliptic research/services.

## Facts

- The report describes security as "predicated on a 2-of-5 multi-signature wallet" and compromise of "at least two of the private keys" (p.5). As of publication in 2023; repeats the incident setup rather than direct host forensics. This conflicts with Harmony’s August wording of two of four; retain both accounts. ^f1
- Elliptic says its dollar conversion rates came from "Coingecko.com" (p.5). As of publication; original valuation-method disclosure. No table-derived total is imported because row/column alignment was not visually verified in this run. ^f2
- Its tracing uses timing/volume, address reuse and consolidation patterns to link mixer deposits and withdrawals (pp.7–10). The source itself warns it can "never be 100% certain of our results" (p.10). As of publication; original methodological admission. ^f3

## Views

- Elliptic attributes the hack to Lazarus from a conjunction of target characteristics, compromise approach, laundering patterns, timing and nonengagement with bounties (pp.17–19). Some indicators are circumstantial, and its operator-side mechanism is not independently forensically established here. Government attribution is a separate source. ^v1

## Summary

The report’s most relevant contribution to the custody question is its explicit two-of-five description and at-least-two-key compromise account. It is a useful published investigator source for that widely repeated threshold, but it does not resolve why the operator’s August summary says four keys. Its developer-phishing and server-access description repeats Harmony rather than establishing an independent set of host artifacts.

Most of the work concerns tracking stolen funds through Tornado Cash and Railgun and onward to exchanges. Elliptic explains the behavioral heuristics and validation checks supporting those links, while acknowledging that it cannot be certain. Those results are therefore vendor estimates rather than a complete accounting of recovered money or an independent determination of attacker identity. The report prices assets using CoinGecko and notes valuations can vary with the exchange-rate source. Numeric tables were not visually aligned in this run and are not imported into the note’s facts.

## Key numbers

- Two-of-five signing scheme; at least two compromised keys (p.5). These appear in prose.

## Methods and limits

Original on-chain tracing with probabilistic linkages; compromise narrative repeats Harmony. Year-only date. Table-derived monetary totals omitted pending visual verification. See [[FBI - Harmony Horizon Attribution January 2023]].
