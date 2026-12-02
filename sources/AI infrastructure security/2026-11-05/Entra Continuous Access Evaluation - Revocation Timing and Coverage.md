---
type: "source"
kind: "article"
title: "Token Theft in Microsoft Entra ID (Part 2 of 4): Continuous Access Evaluation"
author:
  - "Kerner, Niklas"
issued: "2026-09-02"
publisher: "ERNW / Insinuator"
link: "https://insinuator.net/2026/09/token-theft-in-microsoft-entra-id-part-2-of-4-continuous-access-evaluation/"
accessed: "2026-11-05"
bib: "page"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["Credential revocation and session survival"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
read-url: "https://insinuator.net/2026/09/token-theft-in-microsoft-entra-id-part-2-of-4-continuous-access-evaluation/"
---

# Token Theft in Microsoft Entra ID (Part 2 of 4): Continuous Access Evaluation

## Provenance
ERNW/Insinuator companion article to White Paper 80. Original article methods/results read; full white-paper appendix/raw measurement data not read. Imported from dot escher 2026-11-05; original-source quotations checked on 2026-11-05.

## Who is behind it
Niklas Kerner reports ERNW's security testing of Entra. This is a security consultancy's own experiments and interpretation. Figure 1 is Microsoft's CC BY4.0 diagram; that licence is not an article-wide licence.

## Facts
- Tested four documented resources against eight documented events, with three measurements each and 10-second polling until 401; reported most SharePoint/Teams revocations at 10-40 seconds and frequent Exchange times up to 5 minutes. Exact excerpt: "three measurements each, polling every 10 seconds" (How Fast Is “Near Real Time” Actually?).  As of 2026-09-02. Original consultancy test; article prose confirms values and cautions against statistical/guaranteed interpretation. ^f1
- Five public clients produced tokens for 780 resources; 40 were encrypted and excluded. Of 740 inspectable JWTs,33 had the CAE claim. Exact excerpt: "Of the remaining 740 JWT tokens, exactly 33 carried the CAE claim" (How We Tested CAE Support; The Coverage Numbers).  As of 2026-09-02. Original reported token-claim survey, not rejection trials for 740 resources. ^f2
- First-party clients also requested ordinary tokens against CAE-capable services; the author describes CAE as request opt-in. Exact excerpt: "CAE is opt-in per request, not enforced server-side" (The Coverage Numbers).  As of 2026-09-02. Original manual traffic-analysis finding; no direct backchannel observation. ^f3

## Views
- Niklas Kerner: CAE's gaps concern coverage and consistency more than the underlying event-driven mechanism. Small timing samples are directional; role/group-removal and licence-dependent high-risk-event scenarios remain open rather than directly tested. (Limitations of the Current CAE Implementation; concluding discussion). ^v1

## Summary
The article measures two different boundaries of token revocation: which issued tokens advertise CAE and how quickly selected resource servers reject them after specific events. Its survey gets 33 CAE-marked tokens among 740 readable resource-token results, with encrypted results excluded. Tests on the four documented services show substantial timing variation at 10-second polling resolution. The author also observes first-party clients choosing non-CAE tokens even for capable resources. These results make clear that an administrator's revocation action, resource capability and a particular token's actual protection are different claims. The article gives original observed behavior but only a small sample per event/resource pair and no universal latency guarantee.

The timing experiment uses three measurements per resource/event pair, with ten-second polling. The article reports many SharePoint and Teams rejections within 10–40 seconds and Exchange often taking up to five minutes (timing section). These are directional observations, not tail-latency guarantees. The resource survey also excludes 40 encrypted tokens from 780 results before counting 33 CAE-marked tokens among 740 readable ones (coverage section). That claim survey does not demonstrate successful rejection at every surveyed resource. Raw white-paper measurement appendices, role-removal scenarios and direct observation of the backchannel remain outside this import.

## Key numbers
- Tested four documented resources against eight documented events, with three measurements each and 10-second polling until 401; reported most SharePoint/Teams revocations at 10-40 seconds and frequent Exchange times up to 5 minutes. (How Fast Is “Near Real Time” Actually?).
- Five public clients produced tokens for 780 resources; 40 were encrypted and excluded. Of 740 inspectable JWTs,33 had the CAE claim. (How We Tested CAE Support; The Coverage Numbers).

## Methods and limits
- Three timing measurements per resource/event,10-second polling; claims survey excludes encrypted tokens. Full raw appendix uninspected; backchannel behavior inferred indirectly. Existing access-token rejection does not mean workload termination, session deletion or elimination of copies.

## 2026-11-06 — codex-1 — gpt-6

Archived Entra Continuous Access Evaluation - Revocation Timing and Coverage - Full text from https://insinuator.net/2026/09/token-theft-in-microsoft-entra-id-part-2-of-4-continuous-access-evaluation/. Article dated 2 September 2026; complete authored body, three figure captions and the closing training/service notice. The full text's Converter notes document reproduction basis, conversion and limits. Existing Summary, Key numbers and Methods and limits are retained. This completes the earlier wanted/deferred reproduction status. ^ft-c1-20261106
